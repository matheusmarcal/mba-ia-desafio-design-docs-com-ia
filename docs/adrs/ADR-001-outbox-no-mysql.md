# ADR-001: Outbox transacional no MySQL

**Data:** 2026-12-24 (registro). A data da reunião não consta na transcrição.  
**ADRs relacionados:** [ADR-002](ADR-002-worker-em-processo-separado-com-polling.md), [ADR-007](ADR-007-snapshot-do-payload-na-insercao.md)

## Status

Aceito. Decidido na reunião técnica (`[09:08] Larissa`) e confirmado no resumo final (`[09:48] Larissa`).

**Participantes da decisão:** Larissa, Diego e Bruno.

## Contexto

Três clientes B2B pediram para ser notificados quando o status dos seus pedidos muda (`[09:00] Marcos`). A aplicação não tem hoje nenhum mecanismo de eventos, filas ou notificação externa.

A mudança de status acontece em `OrderService.changeStatus`, em [`src/modules/orders/order.service.ts`](../../src/modules/orders/order.service.ts). O método abre um `prisma.$transaction` que valida a transição, ajusta o estoque quando necessário, atualiza `orders` e insere em `order_status_history`.

Duas forças orientam a decisão:

- A transação já é pesada, e um cliente lento ou fora do ar não pode travá-la nem forçar seu rollback (`[09:04] Bruno`).
- Não pode haver caso de o status mudar e o evento não sair (`[09:40] Bruno`).

## Decisão

Registrar o evento em uma tabela `webhook_outbox`, no MySQL existente, **dentro da mesma transação** que muda o status do pedido (`[09:06] Diego`). Um worker separado lê a tabela e faz as chamadas HTTP ([ADR-002](ADR-002-worker-em-processo-separado-com-polling.md)).

- **Atomicidade:** se a inserção na outbox falhar, a mudança de status sofre rollback (`[09:40] Bruno`).
- **Ponto de integração:** `changeStatus` chama uma função `publishWebhookEvent(tx, order, fromStatus, toStatus)`, que recebe o client da transação atual (`[09:41] Bruno`).
- **Filtro na inserção:** se nenhum webhook do customer quer aquele status, nenhuma linha é inserida (`[09:34] Bruno`).
- **Estados do evento:** pendente, processando, falhou e entregue, com índice no status e em `created_at` (`[09:08] Diego`).
- **Identificador:** UUID, como no resto do projeto (`[09:51] Larissa`). É o padrão `@id @default(uuid()) @db.Char(36)` das entidades em [`prisma/schema.prisma`](../../prisma/schema.prisma).

## Alternativas Consideradas

### Chamada HTTP síncrona em `changeStatus`

Dispensaria tabela e worker. Foi descartada porque um cliente lento travaria mudanças de status, e um cliente fora do ar obrigaria a escolher entre perder o evento e desfazer a mudança (`[09:04] Bruno`, `[09:06] Diego`).

### Redis Streams ou fila dedicada

Evitaria usar o banco transacional como fila. Foi descartada porque exigiria subir e operar mais infraestrutura, o que é overengineering para um time pequeno (`[09:07] Larissa`, `[09:07] Diego`).

### Injetar o repository de webhooks no `OrderService`

Seguiria a injeção por construtor já usada no projeto. Foi preterida em favor de uma função que recebe o `tx`, sem injetar o repository inteiro (`[09:41] Bruno`, `[09:41] Diego`).

## Consequências

### Positivas

- O evento existe se, e somente se, a mudança de status foi commitada.
- A indisponibilidade do cliente não afeta a operação de pedidos.
- Nenhuma infraestrutura nova: o MySQL já está em uso.

### Negativas

- A transação de `changeStatus` ganha uma leitura (webhooks interessados) e uma escrita. Um defeito na publicação do evento passa a impedir a mudança de status.
- O banco transacional também recebe a carga de fila: escrita por evento e leitura periódica pelo worker.
- A tabela cresce continuamente. O arquivamento de linhas entregues, estimado em 30 dias, ficou fora do escopo desta feature (`[09:08] Diego`).

### Trade-off

Aceitamos mais trabalho na transação e no MySQL em troca de consistência entre pedido e evento, sem operar um broker.

## Referências

- [Transcrição da reunião](../../TRANSCRICAO.md)
- [`src/modules/orders/order.service.ts`](../../src/modules/orders/order.service.ts)
- [`prisma/schema.prisma`](../../prisma/schema.prisma)
- Lacunas desta decisão tratadas no [FDD](../FDD.md#propostas-pendentes-de-validação): P-01
