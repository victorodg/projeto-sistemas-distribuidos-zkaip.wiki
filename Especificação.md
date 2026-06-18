## Arquitetura

O aplicativo será implementado como um peer to peer não estruturado, visto que os nós de peers online serão conectados arbitrariamente, dependendo dos grupos que o peer faz parte e de quem está nos grupos que o peer faz parte.

- **Modelo:** P2P não estruturado. Peers simétricos, sem coordenador central.
- **Descoberta de peers:** feita pelo conhecimento prévio do `host:porta` de outro peer
- **Middleware:** concluímos que não faz sentido usar middleware externo.


## Comunicação

Utilizaremos o protocolo TCP para a troca de mensagens e arquivos porque é um protocolo seguro e assegura que as mensagens não chegarão fora de ordem.

- **Protocolo:** TCP persistente. Conexões ficam abertas enquanto os peers estão online.
- **Estilo:** assíncrono — quem envia não bloqueia esperando resposta.
- **Framing:** prefixo de 4 bytes com o tamanho da mensagem, seguido do JSON em UTF-8 (necessário porque TCP não preserva fronteiras de mensagem).
- **Ordenação:** relógio de Lamport em cada mensagem. Ao enviar: `clock++`. Ao receber: `clock = max(local, recebido) + 1`.

Tipos de mensagem: `HANDSHAKE`, `HEARTBEAT`, `HEARTBEAT_ACK`, `CREATE_GROUP`, `ADD_MEMBER`, `LEAVE_GROUP`, `CHAT_MSG`, `MSG_SYNC_REQ`, `MSG_SYNC_RES`, `FILE_OFFER`, `FILE_ACK`, `FILE_DATA`. (sujeito a mudanças conforme formos implementando o sistema)


## Nomeação

- **Recursos nomeados:** usuários, grupos e mensagens.
- **Esquema:** plano — UUIDs (Cap. 6.2). Não há necessidade de hierarquia.
- **Resolução de nomes:** tabela local `Map<peerId, host:porta>` (Cap. 6.2.1), populada no handshake e atualizada via `ADD_MEMBER`.


## Processos

- **Threads:** sim. Cada conexão TCP tem thread de leitura dedicada e fila de escrita.
- **Stateful ou stateless:** stateful. O peer mantém conexões abertas, relógio atual, histórico por grupo e lista de membros online. `MSG_SYNC_REQ/RES` é o mecanismo de recuperação de estado após desconexão (Cap. 3.4).
- **Virtualização:** não se aplica. Para testes, múltiplas instâncias locais em portas distintas resolvem o problema sem overhead extra.


## Persistência local

- `data/peer.json` — ID e porta do peer (gerado uma vez)
- `data/groups.json` — grupos e membros
- `data/messages/{groupId}.json` — histórico por grupo (usado no sync de reconexão)


## Testes

- **Unitários (JUnit):** `LamportClock`, `StorageManager`, `MessageDispatcher` — sem dependência de rede.
- **Integração:** 3 instâncias locais em portas diferentes, orquestradas via `ProcessBuilder`. Cenários: ordenação de mensagens por Lamport, sync após desconexão, adição de membro e reconexão entre peers.


## Replicação e Consistência

O estado dos grupos e e histórico de mensagens serão replicados.
Modelo de consistência: consistência sequencial (já temos isso com o relógio de Lamport).
Faremos uma distribuição dinâmica das cópias. Cada peer que pertence a um grupo guarda uma cópia completa das mensagens e estados daquele grupo. Quando um novo membro é adicionado, ele não recebe o histórico (por definição do projeto) mas passa a ser uma nova réplica a partir daquele momento. Quando um peer fecha o programa, uma réplica some.
Protocolo de consistência: replicação ativa, implementada por nós. Quando um peer envia CHAT_MSG, todos os membros do grupo armazenam localmente. O MSG_SYNC_REQ/RES cobre o caso de quem estava offline.
(Talvez pensar em algum tipo de "pruning"???)


## Tolerância a falhas

- Para seu projeto, é mais importante disponibilidade ou confiabilidade?
- Quais tipos de falha deseja-se tolerar? (crash, omissão, temporal, resposta, bizantina)
- Quantos processos falhantes serão suportados?
- Qual estratégia para detectar falhas?
- Qual protocolo utilizar?
- Quais as consequências do teorema CAP para o projeto?
- Como recuperar da falha?