### zKAIP

O programa consiste em um sistema de comunicação em grupos entre diferentes usuários.

A interação entre os usuários ocorrerá por meio de grupos de conversa, que podem ser criados a partir do conhecimento prévio do ID de um outro usuário. Esses grupos permitem a adição de novos membros (por parte do criador do grupo) ao longo do tempo; um usuário adicionado não pode ver as mensagens anteriormente enviadas, mas pode enviar e receber mensagens do grupo a partir do momento em que foi adicionado.

Cada peer pode participar de múltiplos grupos simultaneamente, acessando o histórico de mensagens e podendo enviar novas mensagens em tempo real.

Os grupos que um peer participa serão salvos ao fechar o programa para que o peer possa se reconectar ao entrar novamente.

--- Proposta - 09/04 ---

# Chat P2P em Grupos — Wiki

## Descrição

Sistema de chat em grupos onde usuários se comunicam diretamente entre si (sem servidor central). Grupos são criados a partir do ID de outro usuário. O criador pode adicionar membros ao longo do tempo; membros novos não veem mensagens anteriores. Cada peer pode estar em múltiplos grupos simultaneamente. Os grupos são salvos localmente e restaurados na reconexão.

---

## Arquitetura

- **Modelo:** P2P não estruturado (Cap. 2.4.2). Peers simétricos, sem coordenador central.
- **Descoberta de peers:** feita pelo conhecimento prévio do `host:porta` de outro peer, não por broadcast.
- **Middleware:** o próprio dispatcher de mensagens implementado cumpre esse papel (Cap. 2.2) — não faz sentido usar middleware externo.

Camadas internas de cada nó:
- UI / linha de comando
- Gerenciador de grupos (criação, membros, histórico, persistência)
- Dispatcher de mensagens (roteamento por grupo, relógio de Lamport)
- Gerenciador de conexões (pool TCP, heartbeat)
- Transporte TCP (framing 4 bytes + JSON)

---

## Comunicação

- **Protocolo:** TCP persistente. Conexões ficam abertas enquanto os peers estão online.
- **Estilo:** assíncrono — quem envia não bloqueia esperando resposta.
- **Framing:** prefixo de 4 bytes com o tamanho da mensagem, seguido do JSON em UTF-8 (necessário porque TCP não preserva fronteiras de mensagem).
- **Ordenação:** relógio de Lamport em cada mensagem (Cap. 5.2). Ao enviar: `clock++`. Ao receber: `clock = max(local, recebido) + 1`.

Tipos de mensagem: `HANDSHAKE`, `HEARTBEAT`, `HEARTBEAT_ACK`, `CREATE_GROUP`, `ADD_MEMBER`, `LEAVE_GROUP`, `CHAT_MSG`, `MSG_SYNC_REQ`, `MSG_SYNC_RES`, `FILE_OFFER`, `FILE_ACK`, `FILE_DATA`.

---

## Nomeação

- **Recursos nomeados:** usuários, grupos e mensagens.
- **Esquema:** plano — UUIDs (Cap. 6.2). Não há necessidade de hierarquia.
- **Resolução de nomes:** tabela local `Map<peerId, host:porta>` (Cap. 6.2.1), populada no handshake e atualizada via `ADD_MEMBER`.

---

## Processos

- **Threads:** sim. Cada conexão TCP tem thread de leitura dedicada e fila de escrita.
- **Stateful ou stateless:** stateful. O peer mantém conexões abertas, relógio atual, histórico por grupo e lista de membros online. `MSG_SYNC_REQ/RES` é o mecanismo de recuperação de estado após desconexão (Cap. 3.4).
- **Virtualização:** não se aplica. Para testes, múltiplas instâncias locais em portas distintas resolvem o problema sem overhead extra.

---

## Persistência local

- `data/peer.json` — ID e porta do peer (gerado uma vez)
- `data/groups.json` — grupos e membros
- `data/messages/{groupId}.json` — histórico por grupo (usado no sync de reconexão)

---

## Testes

- **Unitários (JUnit):** `LamportClock`, `StorageManager`, `MessageDispatcher` — sem dependência de rede.
- **Integração:** 3 instâncias locais em portas diferentes, orquestradas via `ProcessBuilder`. Cenários: ordenação de mensagens por Lamport, sync após desconexão, adição de membro e reconexão entre peers.