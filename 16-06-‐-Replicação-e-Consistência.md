Perguntas para discussão:
- Haverá replicação no projeto? SIM
  - Quais dados e/ou entidades serão replicadas?
    -> O estado dos grupos e as mensagens.
  - Qual modelo de consistência adotado?
    -> Consistência causal. Já temos isso com o relógio de Lamport.
  - Como distribuir as cópias? Estático ou dinâmico?
    -> Dinâmico. Cada peer que pertence a um grupo guarda uma cópia completa das mensagens daquele grupo. Quando um novo membro é adicionado, ele não recebe o histórico (por definição do projeto) mas passa a ser uma nova réplica a partir daquele momento. Quando um peer sai, uma réplica some.
  - Qual protocolo de consistência? Implementar ou usar uma biblioteca?
    -> Replicação ativa. Implementada por nós. Quando um peer envia CHAT_MSG, todos os membros do grupo armazenam localmente. O MSG_SYNC_REQ/RES cobre o caso de quem estava offline.