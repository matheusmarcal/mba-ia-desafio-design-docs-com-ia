# RFC: Sistema de Webhooks de Notificação de Pedidos

| Campo | Valor |
| --- | --- |
| **Autor** | Matheus Marçal |
| **Status** | Em revisão |
| **Data** | 2026-12-24 (elaboração deste RFC). A data da reunião não consta na transcrição |
| **Revisores** | Larissa (Tech Lead), Marcos (Product Manager), Bruno (Engenheiro Pleno, Pedidos), Diego (Engenheiro Sênior, Plataforma), Sofia (Engenheira de Segurança) |
| **Origem** | Reunião técnica registrada em [`TRANSCRICAO.md`](../TRANSCRICAO.md) |

## Resumo executivo (TL;DR)

Propomos notificar clientes B2B por webhook sempre que o status de um pedido mudar. O evento é gravado em uma outbox no MySQL, na mesma transação da mudança de status. Um worker em processo separado consulta essa tabela a cada 2 segundos e faz o envio por HTTP.

A entrega é at-least-once. Após uma falha, há até 5 retentativas em cerca de 15 horas, e depois o evento vai para uma dead letter queue (DLQ). Cada requisição é assinada com HMAC-SHA256, usando uma secret própria de cada endpoint.

A solução não exige infraestrutura nova. A estimativa é de três sprints, com a revisão de segurança incluída (`[09:47] Larissa`).

**O que pedimos aos revisores:** validar a proposta e se posicionar sobre as [questões em aberto](#questões-em-aberto).

## Contexto e problema

Atlas Comercial, MaxDistribuição e Nova Cargo pediram formalmente para serem notificadas quando o status dos seus pedidos muda. Hoje elas consultam `GET /orders` de tempos em tempos, o que torna a integração lenta e cara. A Atlas sinalizou que pode migrar para um concorrente se não houver entrega até o fim do trimestre (`[09:00] Marcos`).

Para esses clientes, um atraso abaixo de 10 segundos já conta como tempo real (`[09:02] Marcos`). O fluxo é apenas de saída: eles querem receber notificações, não enviar (`[09:02] Marcos`).

O OMS não tem hoje eventos, filas ou notificação externa. A mudança de status já é uma transação pesada, que atualiza o pedido, o histórico e, em algumas transições, o estoque. A solução precisa atender a duas exigências:

- um cliente lento ou fora do ar não pode afetar a operação de pedidos (`[09:04] Bruno`);
- um status não pode mudar sem que o evento correspondente seja registrado (`[09:40] Bruno`).

## Proposta técnica

```mermaid
flowchart LR
    A[Mudança de status] -->|mesma transação| B[(Outbox no MySQL)]
    B -->|polling de 2s| C[Worker]
    C -->|HTTPS com HMAC| D[Endpoint do cliente]
    C -->|retentativas esgotadas| E[(DLQ)]
    E -->|replay manual por ADMIN| B
```

**Captura do evento.** A mudança de status e o registro do evento são confirmados ou desfeitos juntos. Só há registro quando algum webhook do cliente quer aquele status (`[09:34] Bruno`). O payload é gravado pronto e retrata o pedido no momento da mudança ([ADR-001](adrs/ADR-001-outbox-no-mysql.md), [ADR-007](adrs/ADR-007-snapshot-do-payload-na-insercao.md)).

**Entrega.** Um único worker, em processo separado da API, busca os eventos pendentes mais antigos e os envia. O polling de 2 segundos cabe na meta de 10 segundos. A ordem vale por pedido, e apenas enquanto houver um só worker ([ADR-002](adrs/ADR-002-worker-em-processo-separado-com-polling.md)).

**Falhas.** Ao envio inicial seguem-se até 5 retentativas, com intervalos de 1m, 5m, 30m, 2h e 12h. Esgotadas, o evento vai para a DLQ, de onde um administrador pode reenviá-lo ([ADR-003](adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md)).

**Garantia.** O cliente pode receber o mesmo evento mais de uma vez e deduplica pelo identificador único enviado em `X-Event-Id` ([ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md)).

**Segurança.** A assinatura permite ao cliente verificar a origem e a integridade do corpo. A secret pode ser rotacionada, e a anterior vale por mais 24 horas ([ADR-004](adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md)). Só são aceitas URLs `https` (`[09:23] Sofia`).

**Gestão pela API.** Os clientes cadastram, listam, editam e removem webhooks, escolhem os status de interesse e consultam o histórico de entregas (`[09:33] Bruno`, `[09:34] Marcos`). O domínio entra como um módulo igual aos existentes ([ADR-006](adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md)).

**Fora desta fase:** aviso por e-mail sobre webhooks com falha (`[09:37] Larissa`) e painel visual (`[09:40] Larissa`).

Contratos, modelo de dados e fluxos detalhados ficam no [FDD](FDD.md).

## Alternativas consideradas

| ID | Alternativa | O que oferecia | Por que foi descartada |
| --- | --- | --- | --- |
| RFC-ALT-01 | **Envio síncrono na mudança de status** | Menos componentes, sem outbox nem worker | Um cliente lento travaria a operação, e um cliente fora do ar forçaria a escolha entre perder o evento e desfazer a mudança (`[09:04] Bruno`) |
| RFC-ALT-02 | **Redis Streams ou similar** | Fila dedicada, sem carga adicional no MySQL | Mais infraestrutura para um time pequeno operar, considerada overengineering (`[09:07] Larissa`, `[09:07] Diego`) |
| RFC-ALT-03 | **Trigger no banco para acionar o worker** | Reação mais rápida que o polling | Trigger no MySQL não notifica processos externos e exigiria improvisos (`[09:09] Diego`) |
| RFC-ALT-04 | **Entrega exactly-once** | Cliente sem necessidade de deduplicar | Exige coordenação dos dois lados e é muito mais complexa (`[09:25] Diego`) |

Alternativas de alcance menor, como 3 tentativas ou uma secret global, estão nos respectivos ADRs.

## Questões em aberto

### Adiadas na reunião

1. **RFC-QA-01: Limite de envios por cliente.** Um cliente com 50 mudanças em um minuto receberia 50 chamadas. Ficou decidido observar e decidir depois (`[09:38] Diego`, `[09:39] Larissa`). Falta definir qual sinal levaria à implementação.
2. **RFC-QA-02: Permissões do CRUD de webhooks.** Por enquanto, qualquer role autenticada pode usá-lo (`[09:37] Sofia`). Porém, o JWT não identifica um customer, então um usuário poderia agir sobre webhooks de outro cliente: obter uma nova secret e forjar notificações, ou trocar a URL e desviar dados de pedidos. O risco é aceitável no lançamento?
3. **RFC-QA-03: Escala para vários workers.** Particionar por `order_id` e usar lock pessimista foram citados, sem escolha (`[09:13] Diego`).

### Identificadas na elaboração deste RFC

Estes pontos não foram discutidos na reunião:

4. **RFC-QA-04: Ordem durante retentativas.** Enquanto um evento aguarda nova tentativa, o seguinte do mesmo pedido pode ser entregue antes. Devemos segurar os seguintes ou documentar essa exceção? O FDD propõe documentar ([P-02](FDD.md#propostas-pendentes-de-validação)).
5. **RFC-QA-05: Assinatura durante a rotação.** Como o cliente validará as requisições nas 24 horas em que duas secrets são válidas? O FDD propõe enviar duas assinaturas ([P-03](FDD.md#propostas-pendentes-de-validação)).
6. **RFC-QA-06: Proteção contra replay.** O `X-Timestamp` ajuda o cliente a detectar reenvios maliciosos (`[09:44] Diego`), mas a assinatura cobre só o corpo (`[09:22] Sofia`). Devemos assinar também o timestamp?

As questões RFC-QA-02, 05 e 06 dependem principalmente da Sofia. A RFC-QA-04 depende do Diego e do Bruno.

## Impacto e riscos

**Impacto.** A mudança mais sensível no código atual é na transação de mudança de status (`[09:40] Bruno`). Na operação, passa a existir um segundo processo para implantar e monitorar. Para os clientes, há o trabalho de validar a assinatura e deduplicar eventos, que será documentado no portal do desenvolvedor (`[09:26] Marcos`).

| ID | Risco | Consequência | Mitigação |
| --- | --- | --- | --- |
| RFC-RISCO-01 | Defeito no registro do evento | Mudanças de status deixam de funcionar, pois a transação é única | Manter o registro mínimo e cobri-lo com testes de ponta a ponta (`[09:46] Larissa`) |
| RFC-RISCO-02 | Cliente lento atrasa os demais no worker único | Entregas acima da meta de 10 segundos | Timeout de 10 segundos por chamada (`[09:42] Diego`) e acompanhamento do atraso da fila |
| RFC-RISCO-03 | Worker parado | Eventos se acumulam sem envio, mas não se perdem | Alertar quando o worker deixa de registrar atividade |
| RFC-RISCO-04 | Falha em HMAC ou no tratamento de secrets | Requisições forjadas ou secrets expostas | Reservar pelo menos dois dias úteis para a revisão da Sofia antes do deploy (`[09:46] Sofia`) |
| RFC-RISCO-05 | Atraso na entrega | Perda da Atlas, que espera a feature para o fim de novembro (`[09:45] Marcos`) | Manter e-mail e painel fora do escopo desta fase |

## Decisões relacionadas

- [ADR-001: Outbox transacional no MySQL](adrs/ADR-001-outbox-no-mysql.md)
- [ADR-002: Worker em processo separado com polling de 2 segundos](adrs/ADR-002-worker-em-processo-separado-com-polling.md)
- [ADR-003: Retry com backoff exponencial e DLQ em tabela separada](adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md)
- [ADR-004: Autenticação HMAC-SHA256 com secret por endpoint](adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md)
- [ADR-005: Entrega at-least-once com deduplicação por `X-Event-Id`](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md)
- [ADR-006: Reuso dos padrões existentes do projeto](adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md)
- [ADR-007: Snapshot do payload na inserção da outbox](adrs/ADR-007-snapshot-do-payload-na-insercao.md)
