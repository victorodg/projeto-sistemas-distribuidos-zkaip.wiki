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

Disponibilidade. Em um sistema de chat, é preferível que os peers consigam continuar enviando e recebendo mensagens mesmo que outros membros do grupo estejam offline

- Quais tipos de falha deseja-se tolerar? (crash, omissão, temporal, resposta, bizantina)

Crash: sim — é o caso principal. Peer cai e volta depois.
Omissão: parcialmente — o TCP já retrasmite pacotes perdidos. Omissões na camada de aplicação (peer offline no momento do envio) são cobertas pelo sync na reconexão.
Temporal: sim — heartbeat com timeout detecta peers que pararam de responder.
Resposta e Bizantina: não. Assumimos que os peers são honestos. Detectar comportamento malicioso estaria fora do escopo.

- Quantos processos falhantes serão suportados?

o sistema só para completamente se todos os peers de um grupo estiverem offline ao mesmo tempo, o que é o comportamento esperado de qualquer chat.

- Qual estratégia para detectar falhas?

Heartbeat com timeout. Cada peer envia HEARTBEAT periodicamente para todas as conexões abertas e espera HEARTBEAT_ACK dentro de um intervalo. Se não responder após algumas tentativas, o peer é marcado como offline. Quando a conexão TCP cai abruptamente (crash), o IOException na thread de leitura já detecta imediatamente.

- Qual protocolo utilizar? (SRM, raft, commit distribuído, 2pc, ...)

Detecção: heartbeat + timeout
Recuperação: MSG_SYNC_REQ / MSG_SYNC_RES na reconexão

- Quais as consequências do teorema CAP para o projeto?

O projeto escolhe AP: disponibilidade (peers continuam operando durante a partição) sobre consistência forte (durante uma partição, dois subgrupos podem divergir no histórico). Quando a partição se resolve e os peers se reconectam, o MSG_SYNC_REQ/RES converge os estados. Isso é exatamente o modelo de consistência eventual que já foi adotado.

- Como recuperar da falha?

Peer volta online: lê groups.json do disco, reconecta aos membros do grupo, envia MSG_SYNC_REQ com o último clock conhecido, recebe as mensagens perdidas via MSG_SYNC_RES e as exibe ordenadas por Lamport.
Conexão TCP cai abruptamente: a thread de leitura captura o IOException, marca o peer como offline, e uma thread de reconexão tenta reestabelecer a conexão periodicamente.