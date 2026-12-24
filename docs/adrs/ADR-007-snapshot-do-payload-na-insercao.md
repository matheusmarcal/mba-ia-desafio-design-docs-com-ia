# ADR-007: Snapshot do payload na inserção da outbox

**Data:** 2026-12-24 (registro). A data da reunião não consta na transcrição.  
**ADRs relacionados:** [ADR-001](ADR-001-outbox-no-mysql.md), [ADR-003](ADR-003-retry-com-backoff-exponencial-e-dlq.md)

## Status

Aceito. Decidido no fim da reunião técnica (`[09:52] Larissa`, `[09:52] Diego`, `[09:52] Bruno`), depois da saída de Marcos e Sofia.

**Participantes da decisão:** Larissa, Diego e Bruno.

## Contexto

Entre a mudança de status e o envio podem passar segundos ou, com os retries do [ADR-003](ADR-003-retry-com-backoff-exponencial-e-dlq.md), mais de 14 horas. Nesse intervalo, o pedido pode mudar de novo.

Bruno perguntou se a outbox deveria guardar o payload pronto ou apenas o `order_id`, com renderização na hora do envio (`[09:51] Bruno`).

## Decisão

Guardar na `webhook_outbox` o **payload já renderizado no momento da inserção**, dentro da transação do [ADR-001](ADR-001-outbox-no-mysql.md). O evento reflete o pedido no instante em que o status mudou (`[09:52] Larissa`).

O payload é JSON e enxuto, com a identificação do evento, a mudança de status e os campos básicos do pedido (`[09:43] Diego`). A lista de campos está no [contrato do FDD](../FDD.md#fdd-contrato-08-requisição-enviada-ao-cliente).

Os itens não são enviados. Quem precisar de detalhes consulta `GET /orders/:id` (`[09:43] Diego`).

## Alternativas Consideradas

### Guardar o `order_id` e renderizar no envio

Ocuparia menos espaço e enviaria sempre dados atuais. Foi descartada porque o evento poderia descrever um estado posterior ao da mudança que o originou (`[09:52] Larissa`).

O código reforça o argumento: `OrderService.delete`, em [`src/modules/orders/order.service.ts`](../../src/modules/orders/order.service.ts), permite excluir pedidos cancelados. Se isso ocorresse antes do envio, não haveria pedido para renderizar.

### Incluir os itens do pedido no payload

Pouparia uma consulta ao cliente. Foi descartada para não inflar o payload (`[09:43] Diego`, `[09:44] Bruno`).

## Consequências

### Positivas

- Cada evento é um registro fiel da mudança, mesmo quando entregue horas depois.
- Todas as tentativas enviam o mesmo conteúdo.
- O worker não precisa consultar o pedido para enviar.

### Negativas

- A outbox e a DLQ ocupam mais espaço, com dados que já existem em `orders`.
- Uma correção no formato do payload não alcança eventos já gravados.
- O cliente pode receber um estado que já não é o atual. Uma consulta a `GET /orders/:id` pode divergir do evento.

### Trade-off

Aceitamos duplicar dados em troca de eventos imutáveis e fiéis ao momento da mudança.

## Referências

- [Transcrição da reunião](../../TRANSCRICAO.md)
- [`src/modules/orders/order.service.ts`](../../src/modules/orders/order.service.ts)
- Lacunas desta decisão tratadas no [FDD](../FDD.md#propostas-pendentes-de-validação): P-05
