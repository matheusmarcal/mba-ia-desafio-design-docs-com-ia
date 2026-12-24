# ADR-003: Retry com backoff exponencial e DLQ em tabela separada

**Data:** 2026-12-24 (registro). A data da reunião não consta na transcrição.  
**ADRs relacionados:** [ADR-001](ADR-001-outbox-no-mysql.md), [ADR-002](ADR-002-worker-em-processo-separado-com-polling.md), [ADR-005](ADR-005-entrega-at-least-once-com-x-event-id.md)

## Status

Aceito. Política de retry decidida em `[09:17] Larissa`. DLQ em tabela separada e replay confirmados no resumo final (`[09:48] Larissa`).

**Participantes da decisão:** Larissa, Diego, Bruno, Marcos e Sofia.

## Contexto

O endpoint do cliente pode estar fora do ar ou lento. Uma chamada sem resposta em 10 segundos é tratada como falha e vai para retry (`[09:42] Diego`).

A política precisa cobrir indisponibilidades reais, e já houve cliente com duas horas de manutenção planejada (`[09:16] Diego`). Também não pode deixar eventos pendurados para sempre se o cliente sumir (`[09:15] Diego`).

## Decisão

Adotar **5 tentativas com backoff de 1m, 5m, 30m, 2h e 12h** (`[09:17] Larissa`). Esgotadas as tentativas, o evento vai para uma **dead letter queue em tabela própria**.

- **Tabela:** `webhook_dead_letter`, com payload, motivo da falha e timestamp (`[09:18] Diego`).
- **Reprocessamento:** manual, por `POST /admin/webhooks/dead-letter/:id/replay`, que recoloca o evento na outbox como pendente (`[09:18] Diego`).
- **Acesso:** o replay exige role `ADMIN`, com o `requireRole` existente (`[09:36] Larissa`), e registra em log quem o executou (`[09:36] Sofia`).

### Interpretação da contagem

A reunião fala em "5 tentativas" e lista cinco intervalos. Este ADR interpreta a política como **um envio inicial seguido de até 5 retentativas**, uma após cada intervalo:

| Retentativa | Espera após a falha anterior | Acumulado desde a primeira falha |
| --- | --- | --- |
| 1 | 1 min | 1 min |
| 2 | 5 min | 6 min |
| 3 | 30 min | 36 min |
| 4 | 2 h | 2 h 36 min |
| 5 | 12 h | 14 h 36 min |

É a leitura compatível com "quase 15 horas entre primeira falha e última tentativa" (`[09:17] Diego`). Se o envio inicial contasse entre as 5, o intervalo de 12h nunca seria usado e a janela cairia para 2 h 36 min. **Esta é a leitura adotada em todo o pacote de documentos.**

## Alternativas Consideradas

### Três tentativas

Desistiria mais cedo. Foi descartada porque uma indisponibilidade de uma manhã esgotaria as tentativas em cerca de 30 minutos (`[09:16] Bruno`, `[09:16] Diego`).

### Retry indefinido com backoff

Nunca desistiria de um evento. Foi descartado porque eventos de um cliente que sumiu ficariam pendurados para sempre (`[09:15] Diego`).

### Marcar como "failed" na própria outbox

Dispensaria uma segunda tabela. Foi preterido porque a tabela separada mantém limpa a leitura da outbox e preserva evidência para debug e reprocessamento (`[09:17] Larissa`, `[09:18] Diego`).

## Consequências

### Positivas

- Indisponibilidades de algumas horas são absorvidas sem intervenção.
- Todo evento chega a um estado final: entregue ou na DLQ.
- Falhas permanentes ficam registradas e podem ser reprocessadas.

### Negativas

- Um evento pode chegar mais de 14 horas depois da mudança de status.
- Como os intervalos crescem, um cliente que volta logo após a quarta retentativa ainda espera até 12 horas.
- O reprocessamento depende de ação manual. O aviso por e-mail ao cliente ficou fora desta fase (`[09:37] Larissa`), então ele não é notificado de que seu webhook está falhando.
- São duas tabelas para manter, e a passagem da outbox para a DLQ precisa ser atômica.

### Trade-off

Aceitamos entregas tardias e reprocessamento manual em troca de um limite claro para cada evento e de cobertura para indisponibilidades longas.

## Referências

- [Transcrição da reunião](../../TRANSCRICAO.md)
- [`src/middlewares/auth.middleware.ts`](../../src/middlewares/auth.middleware.ts)
- Lacunas desta decisão tratadas no [FDD](../FDD.md#propostas-pendentes-de-validação): P-04 e P-07
