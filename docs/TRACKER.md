# Tracker de Rastreabilidade

Este documento liga cada item do pacote à sua origem: uma fala em [`TRANSCRICAO.md`](../TRANSCRICAO.md) ou um arquivo do código.

## Como ler

- **Localização:** traz `[hh:mm] Nome` para a transcrição e o caminho do arquivo para o código. Quando há mais de uma fala, elas são separadas por ponto e vírgula.
- **Tipo com "(derivado)":** o item é uma conclusão da nossa análise. A localização mostra a fala ou o arquivo que a **motivou**, e não uma afirmação literal.
- **Tipo "Proposta pendente":** P-01 a P-14 preenchem lacunas da reunião e **não são decisões do time**. A localização mostra onde a lacuna aparece. Os responsáveis pela validação estão no [FDD](FDD.md#propostas-pendentes-de-validação).
- **IDs:** PRD, RFC e FDD mostram seus IDs no próprio texto. Alguns itens sem ID no texto recebem um só aqui e são reconhecidos pelo resumo: `RFC-PROP`, `FDD-EXC`, `FDD-DADOS`, `FDD-HEADER`, `FDD-ERRO`, `FDD-OBS`, `FDD-DEP`, `FDD-INT-12`, `FDD-INT-13` e os sufixos `ALT`, `CON` e `INT` dos ADRs.

## Resumo

| Medida | Valor |
| --- | --- |
| Linhas | 247 |
| Fonte `TRANSCRICAO` | 221 (89%) |
| Fonte `CODIGO` | 26 (11%) |
| Itens derivados | 49 |
| Propostas pendentes | 14 |

## PRD

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
| --- | --- | --- | --- | --- | --- |
| PRD-OBJ-01 | docs/PRD.md | Objetivo | Primeiro envio em menos de 10 segundos | TRANSCRICAO | [09:02] Marcos |
| PRD-OBJ-02 | docs/PRD.md | Objetivo | Nenhuma mudança de status sem evento registrado | TRANSCRICAO | [09:40] Bruno |
| PRD-OBJ-03 | docs/PRD.md | Objetivo (derivado) | 3 de 3 clientes solicitantes com webhook ativo | TRANSCRICAO | [09:00] Marcos |
| PRD-OBJ-04 | docs/PRD.md | Objetivo | Entrega até o fim de novembro, em até 3 sprints | TRANSCRICAO | [09:45] Marcos; [09:47] Larissa |
| PRD-OBJ-05 | docs/PRD.md | Objetivo | Reduzir as consultas repetidas a `GET /orders` (meta a definir) | TRANSCRICAO | [09:00] Marcos |
| PRD-PROB-01 | docs/PRD.md | Problema | Clientes consultam `GET /orders` repetidamente | TRANSCRICAO | [09:00] Marcos |
| PRD-PROB-02 | docs/PRD.md | Problema | Falta de notificação ameaça a permanência da Atlas | TRANSCRICAO | [09:00] Marcos |
| PRD-FE-01 | docs/PRD.md | Fora de escopo | Aviso por e-mail sobre falhas | TRANSCRICAO | [09:37] Larissa |
| PRD-FE-02 | docs/PRD.md | Fora de escopo | Painel visual | TRANSCRICAO | [09:40] Larissa |
| PRD-FE-03 | docs/PRD.md | Fora de escopo | Limite de envios por cliente | TRANSCRICAO | [09:39] Larissa |
| PRD-FE-04 | docs/PRD.md | Fora de escopo | Webhooks de entrada | TRANSCRICAO | [09:02] Marcos |
| PRD-FE-05 | docs/PRD.md | Fora de escopo | Ordem global entre pedidos | TRANSCRICAO | [09:14] Marcos |
| PRD-FE-06 | docs/PRD.md | Fora de escopo | Arquivamento de notificações antigas | TRANSCRICAO | [09:08] Diego |
| PRD-FR-01 | docs/PRD.md | Requisito Funcional | Cadastrar webhook com URL, customer e lista de status | TRANSCRICAO | [09:31] Marcos; [09:32] Larissa |
| PRD-FR-02 | docs/PRD.md | Requisito Funcional | Gerar a secret e devolvê-la na criação | TRANSCRICAO | [09:31] Marcos |
| PRD-FR-03 | docs/PRD.md | Requisito Funcional | Listar webhooks de um customer | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-04 | docs/PRD.md | Requisito Funcional | Editar webhook | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-05 | docs/PRD.md | Requisito Funcional | Remover webhook | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-06 | docs/PRD.md | Requisito Funcional | Receber apenas os status escolhidos | TRANSCRICAO | [09:33] Marcos |
| PRD-FR-07 | docs/PRD.md | Requisito Funcional | Notificar webhooks interessados a cada mudança de status | TRANSCRICAO | [09:00] Marcos; [09:34] Bruno |
| PRD-FR-08 | docs/PRD.md | Requisito Funcional | Conteúdo da notificação, sem os itens do pedido | TRANSCRICAO | [09:43] Diego |
| PRD-FR-09 | docs/PRD.md | Requisito Funcional | Reenvio automático, com até 5 retentativas (contagem interpretada no ADR-003) | TRANSCRICAO | [09:17] Larissa; [09:17] Diego |
| PRD-FR-10 | docs/PRD.md | Requisito Funcional | Guardar notificações esgotadas com o motivo da falha | TRANSCRICAO | [09:18] Diego |
| PRD-FR-11 | docs/PRD.md | Requisito Funcional | Reenvio manual por administrador, com registro do autor | TRANSCRICAO | [09:18] Diego; [09:36] Sofia |
| PRD-FR-12 | docs/PRD.md | Requisito Funcional | Consultar as últimas 100 tentativas de entrega | TRANSCRICAO | [09:34] Marcos |
| PRD-FR-13 | docs/PRD.md | Requisito Funcional | Trocar a secret, com a anterior válida por 24 horas | TRANSCRICAO | [09:21] Sofia |
| PRD-NFR-01 | docs/PRD.md | Requisito Não Funcional | Latência abaixo de 10 segundos | TRANSCRICAO | [09:02] Marcos |
| PRD-NFR-02 | docs/PRD.md | Requisito Não Funcional | Atomicidade entre mudança de status e evento | TRANSCRICAO | [09:40] Bruno |
| PRD-NFR-03 | docs/PRD.md | Requisito Não Funcional | Cliente lento não afeta a operação de pedidos | TRANSCRICAO | [09:04] Bruno |
| PRD-NFR-04 | docs/PRD.md | Requisito Não Funcional | Entrega at-least-once com identificador único | TRANSCRICAO | [09:26] Larissa |
| PRD-NFR-05 | docs/PRD.md | Requisito Não Funcional | Espera de até 10 segundos pela resposta | TRANSCRICAO | [09:42] Diego |
| PRD-NFR-06 | docs/PRD.md | Requisito Não Funcional | Assinatura HMAC-SHA256 com secret por webhook | TRANSCRICAO | [09:22] Sofia |
| PRD-NFR-07 | docs/PRD.md | Requisito Não Funcional | Apenas URLs `https` | TRANSCRICAO | [09:23] Sofia |
| PRD-NFR-08 | docs/PRD.md | Requisito Não Funcional | Replay exige `ADMIN`; CRUD aceita qualquer role autenticada | TRANSCRICAO | [09:36] Larissa; [09:37] Sofia |
| PRD-NFR-09 | docs/PRD.md | Requisito Não Funcional | Limite de 64KB, com erro se ultrapassado | TRANSCRICAO | [09:24] Larissa |
| PRD-NFR-10 | docs/PRD.md | Restrição | Ordem por pedido, enquanto houver um único worker | TRANSCRICAO | [09:13] Larissa |
| PRD-NFR-11 | docs/PRD.md | Restrição | Padrões do projeto e nenhuma infraestrutura nova | TRANSCRICAO | [09:30] Larissa; [09:07] Diego |
| PRD-NFR-12 | docs/PRD.md | Requisito Não Funcional (derivado) | Disponibilidade sem meta definida; reiniciar a API não interrompe os envios | TRANSCRICAO | [09:11] Diego |
| PRD-NFR-13 | docs/PRD.md | Requisito Não Funcional | Registros no logger existente e autor do reenvio manual | TRANSCRICAO | [09:29] Bruno; [09:36] Sofia |
| PRD-DEP-01 | docs/PRD.md | Dependência | Dois dias úteis para a revisão de segurança | TRANSCRICAO | [09:46] Sofia |
| PRD-DEP-02 | docs/PRD.md | Dependência | Revisão do design antes da codificação | TRANSCRICAO | [09:50] Larissa |
| PRD-DEP-03 | docs/PRD.md | Dependência | Documentação no portal do desenvolvedor | TRANSCRICAO | [09:26] Marcos; [09:40] Marcos |
| PRD-DEP-04 | docs/PRD.md | Dependência | Confirmação do prazo com a Atlas | TRANSCRICAO | [09:47] Marcos |
| PRD-DEP-05 | docs/PRD.md | Dependência | Clientes validam a assinatura e descartam duplicatas | TRANSCRICAO | [09:19] Sofia; [09:25] Diego |
| PRD-DEP-06 | docs/PRD.md | Dependência (derivado) | Validação das propostas P-01 a P-14 | TRANSCRICAO | [09:50] Larissa |
| PRD-RISCO-01 | docs/PRD.md | Risco | Atraso leva a Atlas para um concorrente | TRANSCRICAO | [09:00] Marcos |
| PRD-RISCO-02 | docs/PRD.md | Risco | Cliente não descarta duplicatas | TRANSCRICAO | [09:25] Sofia |
| PRD-RISCO-03 | docs/PRD.md | Risco (derivado) | Cliente não percebe que o webhook falha | TRANSCRICAO | [09:37] Marcos |
| PRD-RISCO-04 | docs/PRD.md | Risco (derivado) | Usuário age sobre webhooks de outro cliente | TRANSCRICAO | [09:37] Sofia |
| PRD-RISCO-05 | docs/PRD.md | Risco (derivado) | Cliente lento atrasa os demais | TRANSCRICAO | [09:42] Diego |
| PRD-RISCO-06 | docs/PRD.md | Risco | Muitas notificações em pouco tempo sobrecarregam o cliente | TRANSCRICAO | [09:38] Diego |
| PRD-CA-01 | docs/PRD.md | Critério de Aceite | Cadastro devolve a secret | TRANSCRICAO | [09:31] Marcos |
| PRD-CA-02 | docs/PRD.md | Critério de Aceite | Webhook recebe só os status escolhidos | TRANSCRICAO | [09:33] Marcos |
| PRD-CA-03 | docs/PRD.md | Critério de Aceite | Primeiro envio em menos de 10 segundos | TRANSCRICAO | [09:02] Marcos |
| PRD-CA-04 | docs/PRD.md | Critério de Aceite | Cliente confirma origem e integridade | TRANSCRICAO | [09:19] Sofia |
| PRD-CA-05 | docs/PRD.md | Critério de Aceite | Entrega após duas horas de indisponibilidade | TRANSCRICAO | [09:16] Diego |
| PRD-CA-06 | docs/PRD.md | Critério de Aceite | Pedidos mudam de status com o cliente fora do ar | TRANSCRICAO | [09:04] Bruno |
| PRD-CA-07 | docs/PRD.md | Critério de Aceite | Só `ADMIN` reenvia notificações esgotadas | TRANSCRICAO | [09:36] Sofia |
| PRD-CA-08 | docs/PRD.md | Critério de Aceite | Histórico com resultado, conteúdo, resposta e tempo | TRANSCRICAO | [09:34] Marcos |
| PRD-CA-09 | docs/PRD.md | Critério de Aceite | Secret anterior expira após 24 horas | TRANSCRICAO | [09:21] Sofia |
| PRD-CA-10 | docs/PRD.md | Critério de Aceite | URL `http` recusada | TRANSCRICAO | [09:23] Sofia |
| PRD-CA-11 | docs/PRD.md | Critério de Aceite | Listagem, edição e remoção valem para os próximos envios | TRANSCRICAO | [09:33] Bruno |

## RFC

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
| --- | --- | --- | --- | --- | --- |
| RFC-PROP-01 | docs/RFC.md | Decisão | Captura do evento na mesma transação da mudança de status | TRANSCRICAO | [09:06] Diego |
| RFC-PROP-02 | docs/RFC.md | Decisão | Entrega por worker separado, com polling de 2 segundos | TRANSCRICAO | [09:10] Larissa |
| RFC-PROP-03 | docs/RFC.md | Decisão | Retentativas com backoff e, depois, DLQ | TRANSCRICAO | [09:17] Larissa; [09:18] Diego |
| RFC-PROP-04 | docs/RFC.md | Decisão | Garantia at-least-once com `X-Event-Id` | TRANSCRICAO | [09:26] Larissa |
| RFC-PROP-05 | docs/RFC.md | Decisão | Assinatura HMAC-SHA256 e rotação de secret | TRANSCRICAO | [09:22] Sofia |
| RFC-PROP-06 | docs/RFC.md | Decisão | Gestão de webhooks e histórico pela API | TRANSCRICAO | [09:33] Bruno; [09:34] Marcos |
| RFC-ALT-01 | docs/RFC.md | Alternativa descartada | Envio síncrono na mudança de status | TRANSCRICAO | [09:04] Bruno |
| RFC-ALT-02 | docs/RFC.md | Alternativa descartada | Redis Streams ou similar | TRANSCRICAO | [09:07] Larissa; [09:07] Diego |
| RFC-ALT-03 | docs/RFC.md | Alternativa descartada | Trigger no banco para acionar o worker | TRANSCRICAO | [09:09] Diego |
| RFC-ALT-04 | docs/RFC.md | Alternativa descartada | Entrega exactly-once | TRANSCRICAO | [09:25] Diego |
| RFC-QA-01 | docs/RFC.md | Questão em aberto | Limite de envios por cliente | TRANSCRICAO | [09:38] Diego; [09:39] Larissa |
| RFC-QA-02 | docs/RFC.md | Questão em aberto | Permissões do CRUD de webhooks | TRANSCRICAO | [09:37] Sofia |
| RFC-QA-03 | docs/RFC.md | Questão em aberto | Escala para vários workers | TRANSCRICAO | [09:13] Diego |
| RFC-QA-04 | docs/RFC.md | Questão em aberto (derivado) | Ordem durante retentativas | TRANSCRICAO | [09:12] Diego |
| RFC-QA-05 | docs/RFC.md | Questão em aberto (derivado) | Assinatura durante a rotação | TRANSCRICAO | [09:21] Sofia |
| RFC-QA-06 | docs/RFC.md | Questão em aberto (derivado) | Proteção contra replay com o timestamp fora da assinatura | TRANSCRICAO | [09:44] Diego; [09:22] Sofia |
| RFC-RISCO-01 | docs/RFC.md | Risco | Defeito no registro do evento impede mudanças de status | TRANSCRICAO | [09:40] Bruno |
| RFC-RISCO-02 | docs/RFC.md | Risco (derivado) | Cliente lento atrasa os demais | TRANSCRICAO | [09:42] Diego |
| RFC-RISCO-03 | docs/RFC.md | Risco (derivado) | Worker parado acumula eventos | TRANSCRICAO | [09:11] Diego |
| RFC-RISCO-04 | docs/RFC.md | Risco | Falha em HMAC ou no tratamento de secrets | TRANSCRICAO | [09:46] Sofia |
| RFC-RISCO-05 | docs/RFC.md | Risco | Atraso na entrega para a Atlas | TRANSCRICAO | [09:45] Marcos |

## ADRs

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
| --- | --- | --- | --- | --- | --- |
| ADR-001 | docs/adrs/ADR-001-outbox-no-mysql.md | Decisão | Outbox transacional no MySQL | TRANSCRICAO | [09:08] Larissa; [09:06] Diego |
| ADR-001-ALT-01 | docs/adrs/ADR-001-outbox-no-mysql.md | Alternativa descartada | Chamada HTTP síncrona em `changeStatus` | TRANSCRICAO | [09:04] Bruno |
| ADR-001-ALT-02 | docs/adrs/ADR-001-outbox-no-mysql.md | Alternativa descartada | Redis Streams ou fila dedicada | TRANSCRICAO | [09:07] Larissa; [09:07] Diego |
| ADR-001-ALT-03 | docs/adrs/ADR-001-outbox-no-mysql.md | Alternativa descartada | Injetar o repository de webhooks no `OrderService` | TRANSCRICAO | [09:41] Bruno; [09:41] Diego |
| ADR-002 | docs/adrs/ADR-002-worker-em-processo-separado-com-polling.md | Decisão | Worker em processo separado, com polling de 2 segundos | TRANSCRICAO | [09:10] Larissa; [09:11] Diego |
| ADR-002-ALT-01 | docs/adrs/ADR-002-worker-em-processo-separado-com-polling.md | Alternativa descartada | Trigger no banco | TRANSCRICAO | [09:09] Diego |
| ADR-002-ALT-02 | docs/adrs/ADR-002-worker-em-processo-separado-com-polling.md | Alternativa descartada | Worker dentro do processo da API | TRANSCRICAO | [09:11] Diego |
| ADR-002-ALT-03 | docs/adrs/ADR-002-worker-em-processo-separado-com-polling.md | Alternativa adiada | Vários workers em paralelo | TRANSCRICAO | [09:12] Diego; [09:13] Diego |
| ADR-002-CON-01 | docs/adrs/ADR-002-worker-em-processo-separado-com-polling.md | Restrição | Carga da configuração exige `JWT_SECRET` também no worker | CODIGO | `src/config/env.ts` |
| ADR-003 | docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md | Decisão | 5 retentativas com backoff e DLQ em tabela própria | TRANSCRICAO | [09:17] Larissa; [09:18] Diego |
| ADR-003-INT-01 | docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md | Interpretação (derivado) | 1 envio inicial mais 5 retentativas, em cerca de 15 horas | TRANSCRICAO | [09:17] Diego |
| ADR-003-ALT-01 | docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md | Alternativa descartada | Três tentativas | TRANSCRICAO | [09:16] Bruno; [09:16] Diego |
| ADR-003-ALT-02 | docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md | Alternativa descartada | Retry indefinido | TRANSCRICAO | [09:15] Diego |
| ADR-003-ALT-03 | docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md | Alternativa descartada | Marcar como "failed" na própria outbox | TRANSCRICAO | [09:17] Larissa; [09:18] Diego |
| ADR-004 | docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md | Decisão | HMAC-SHA256 com secret por endpoint e rotação de 24 horas | TRANSCRICAO | [09:22] Sofia |
| ADR-004-ALT-01 | docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md | Alternativa descartada | Secret global da plataforma | TRANSCRICAO | [09:21] Sofia |
| ADR-004-ALT-02 | docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md | Alternativa plausível (derivado) | Rotação com invalidação imediata | TRANSCRICAO | [09:21] Sofia |
| ADR-004-CON-01 | docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md | Trade-off | Logger atual não oculta secrets | CODIGO | `src/shared/logger/index.ts` |
| ADR-005 | docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md | Decisão | Entrega at-least-once com `X-Event-Id` | TRANSCRICAO | [09:26] Larissa; [09:25] Diego |
| ADR-005-ALT-01 | docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md | Alternativa descartada | Exactly-once | TRANSCRICAO | [09:25] Diego |
| ADR-005-ALT-02 | docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md | Alternativa plausível (derivado) | At-most-once, sem retry | TRANSCRICAO | [09:24] Diego |
| ADR-005-CON-01 | docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md | Trade-off | Deduplicação passa para o cliente | TRANSCRICAO | [09:25] Sofia |
| ADR-006 | docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md | Decisão | Reuso dos padrões existentes do projeto | TRANSCRICAO | [09:30] Larissa |
| ADR-006-ALT-01 | docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md | Alternativa descartada | Compartilhar o `PrismaClient` entre API e worker | TRANSCRICAO | [09:29] Diego; [09:30] Bruno |
| ADR-006-ALT-02 | docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md | Alternativa plausível (derivado) | Módulo com estrutura e bibliotecas próprias | TRANSCRICAO | [09:30] Larissa |
| ADR-006-CON-01 | docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md | Trade-off | `NotFoundError` e `ValidationError` têm códigos fixos | CODIGO | `src/shared/errors/http-errors.ts` |
| ADR-006-CON-02 | docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md | Trade-off | JWT não tem vínculo com um customer | CODIGO | `src/middlewares/auth.middleware.ts` |
| ADR-007 | docs/adrs/ADR-007-snapshot-do-payload-na-insercao.md | Decisão | Snapshot do payload na inserção da outbox | TRANSCRICAO | [09:52] Larissa; [09:52] Diego; [09:52] Bruno |
| ADR-007-ALT-01 | docs/adrs/ADR-007-snapshot-do-payload-na-insercao.md | Alternativa descartada | Guardar o `order_id` e renderizar no envio | TRANSCRICAO | [09:51] Bruno; [09:52] Larissa |
| ADR-007-ALT-02 | docs/adrs/ADR-007-snapshot-do-payload-na-insercao.md | Alternativa descartada | Incluir os itens do pedido no payload | TRANSCRICAO | [09:43] Diego; [09:44] Bruno |
| ADR-007-CON-01 | docs/adrs/ADR-007-snapshot-do-payload-na-insercao.md | Restrição | Pedido cancelado pode ser excluído antes do envio | CODIGO | `src/modules/orders/order.service.ts` |

## FDD

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
| --- | --- | --- | --- | --- | --- |
| P-01 | docs/FDD.md | Proposta pendente | Uma linha na outbox por webhook interessado | TRANSCRICAO | [09:25] Diego; [09:33] Bruno |
| P-02 | docs/FDD.md | Proposta pendente | Não segurar eventos seguintes durante retentativas | TRANSCRICAO | [09:12] Diego |
| P-03 | docs/FDD.md | Proposta pendente | Duas assinaturas durante a rotação | TRANSCRICAO | [09:21] Sofia |
| P-04 | docs/FDD.md | Proposta pendente | Só `2xx` conta como sucesso | TRANSCRICAO | [09:42] Diego |
| P-05 | docs/FDD.md | Proposta pendente | Payload acima de 64KB vai para a DLQ sem desfazer o status | TRANSCRICAO | [09:24] Larissa; [09:40] Bruno |
| P-06 | docs/FDD.md | Proposta pendente | Verificar `https` no service | TRANSCRICAO | [09:23] Sofia; [09:28] Bruno |
| P-07 | docs/FDD.md | Proposta pendente | Replay mantém o `X-Event-Id`, reinicia o retry e continua a numeração | TRANSCRICAO | [09:18] Diego |
| P-08 | docs/FDD.md | Proposta pendente | Tratar eventos presos em `PROCESSING` como falha a cada ciclo | TRANSCRICAO | [09:08] Diego |
| P-09 | docs/FDD.md | Proposta pendente | Efeitos de desativar e de remover um webhook | TRANSCRICAO | [09:21] Bruno; [09:33] Bruno |
| P-10 | docs/FDD.md | Proposta pendente | Cifrar a secret em repouso | TRANSCRICAO | [09:20] Sofia |
| P-11 | docs/FDD.md | Proposta pendente | Ler e guardar no máximo 2KB da resposta do cliente | TRANSCRICAO | [09:34] Marcos |
| P-12 | docs/FDD.md | Proposta pendente | Métricas, alertas e tracing a partir dos logs do Pino | CODIGO | `src/shared/logger/index.ts` |
| P-13 | docs/FDD.md | Proposta pendente | Enviar um evento por vez, em lotes de até 20 | TRANSCRICAO | [09:08] Diego; [09:12] Diego |
| P-14 | docs/FDD.md | Proposta pendente | Recusar nova rotação durante as 24 horas de transição | TRANSCRICAO | [09:21] Sofia |
| FDD-Q-01 | docs/FDD.md | Questão em aberto (derivado) | Como impedir que um cliente monopolize o worker | TRANSCRICAO | [09:12] Diego |
| FDD-Q-02 | docs/FDD.md | Questão em aberto (derivado) | Concorrência já existente em `changeStatus` | CODIGO | `src/modules/orders/order.service.ts` |
| FDD-Q-03 | docs/FDD.md | Questão em aberto (derivado) | URL repetida e máximo de webhooks por customer | TRANSCRICAO | [09:31] Marcos |
| FDD-Q-04 | docs/FDD.md | Questão em aberto (derivado) | Eventos retidos e replay de webhook inativo | TRANSCRICAO | [09:21] Bruno; [09:18] Diego |
| FDD-Q-05 | docs/FDD.md | Questão em aberto (derivado) | Índice da outbox sem `nextAttemptAt` | TRANSCRICAO | [09:08] Diego |
| FDD-SUP-01 | docs/FDD.md | Suposição | Um único worker em execução | TRANSCRICAO | [09:12] Diego |
| FDD-SUP-02 | docs/FDD.md | Suposição | Usuários do OMS representam os clientes na API | TRANSCRICAO | [09:32] Marcos |
| FDD-SUP-03 | docs/FDD.md | Suposição | Nenhum evento chega perto de 64KB | TRANSCRICAO | [09:24] Diego |
| FDD-SUP-04 | docs/FDD.md | Restrição | Mesmo banco e mesma stack, sem infraestrutura nova | TRANSCRICAO | [09:11] Diego; [09:07] Diego |
| FDD-OBJ-01 | docs/FDD.md | Objetivo técnico | Evento na mesma transação da mudança de status | TRANSCRICAO | [09:40] Bruno |
| FDD-OBJ-02 | docs/FDD.md | Objetivo técnico | Primeiro envio em menos de 10 segundos | TRANSCRICAO | [09:02] Marcos |
| FDD-OBJ-03 | docs/FDD.md | Objetivo técnico | Isolar a operação de pedidos dos clientes | TRANSCRICAO | [09:04] Bruno |
| FDD-OBJ-04 | docs/FDD.md | Objetivo técnico | Entrega at-least-once com identificador | TRANSCRICAO | [09:26] Larissa |
| FDD-OBJ-05 | docs/FDD.md | Objetivo técnico | Verificação de origem e integridade | TRANSCRICAO | [09:19] Sofia |
| FDD-OBJ-06 | docs/FDD.md | Objetivo técnico | Reuso dos padrões do projeto | TRANSCRICAO | [09:30] Larissa |
| FDD-EXC-01 | docs/FDD.md | Fora de escopo | Aviso por e-mail | TRANSCRICAO | [09:37] Larissa |
| FDD-EXC-02 | docs/FDD.md | Fora de escopo | Painel visual | TRANSCRICAO | [09:40] Larissa |
| FDD-EXC-03 | docs/FDD.md | Fora de escopo | Limite de envios por cliente | TRANSCRICAO | [09:39] Larissa |
| FDD-EXC-04 | docs/FDD.md | Fora de escopo | Arquivamento de linhas entregues | TRANSCRICAO | [09:08] Diego |
| FDD-EXC-05 | docs/FDD.md | Fora de escopo | Vários workers em paralelo | TRANSCRICAO | [09:13] Diego |
| FDD-EXC-06 | docs/FDD.md | Fora de escopo | Webhooks de entrada | TRANSCRICAO | [09:02] Marcos |
| FDD-EXC-07 | docs/FDD.md | Restrição | Criação de pedido não gera evento | CODIGO | `src/modules/orders/order.service.ts` |
| FDD-DADOS-01 | docs/FDD.md | Modelo de dados | Tabela `webhooks` | TRANSCRICAO | [09:21] Bruno |
| FDD-DADOS-02 | docs/FDD.md | Modelo de dados | Tabela `webhook_outbox`, com índice em status e criação | TRANSCRICAO | [09:06] Diego; [09:08] Diego |
| FDD-DADOS-03 | docs/FDD.md | Modelo de dados | Tabela `webhook_deliveries` | TRANSCRICAO | [09:34] Marcos |
| FDD-DADOS-04 | docs/FDD.md | Modelo de dados | Tabela `webhook_dead_letter` | TRANSCRICAO | [09:18] Diego |
| FDD-DADOS-05 | docs/FDD.md | Restrição | UUID como identificador | TRANSCRICAO | [09:51] Larissa |
| FDD-FLUXO-01 | docs/FDD.md | Fluxo | Criação do evento na outbox | TRANSCRICAO | [09:40] Bruno; [09:41] Bruno |
| FDD-FLUXO-02 | docs/FDD.md | Fluxo | Processamento pelo worker | TRANSCRICAO | [09:09] Diego |
| FDD-FLUXO-03 | docs/FDD.md | Fluxo | Retry com backoff | TRANSCRICAO | [09:17] Diego |
| FDD-FLUXO-04 | docs/FDD.md | Fluxo | DLQ e replay | TRANSCRICAO | [09:18] Diego |
| FDD-FLUXO-05 | docs/FDD.md | Fluxo | Rotação de secret | TRANSCRICAO | [09:21] Sofia |
| FDD-CONTRATO-01 | docs/FDD.md | Contrato | `POST /webhooks` | TRANSCRICAO | [09:31] Marcos; [09:32] Larissa |
| FDD-CONTRATO-02 | docs/FDD.md | Contrato | `GET /webhooks` | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-03 | docs/FDD.md | Contrato | `PATCH /webhooks/:id` | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-04 | docs/FDD.md | Contrato | `DELETE /webhooks/:id` | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-05 | docs/FDD.md | Contrato | `POST /webhooks/:id/rotate-secret` | TRANSCRICAO | [09:21] Sofia |
| FDD-CONTRATO-06 | docs/FDD.md | Contrato | `GET /webhooks/:id/deliveries` | TRANSCRICAO | [09:34] Marcos |
| FDD-CONTRATO-07 | docs/FDD.md | Contrato | `POST /admin/webhooks/dead-letter/:id/replay` | TRANSCRICAO | [09:35] Diego |
| FDD-CONTRATO-08 | docs/FDD.md | Contrato | Requisição enviada ao cliente | TRANSCRICAO | [09:43] Diego; [09:44] Diego |
| FDD-HEADER-01 | docs/FDD.md | Contrato | `X-Event-Id` | TRANSCRICAO | [09:25] Diego |
| FDD-HEADER-02 | docs/FDD.md | Contrato | `X-Webhook-Id` | TRANSCRICAO | [09:44] Sofia |
| FDD-HEADER-03 | docs/FDD.md | Contrato | `X-Timestamp` | TRANSCRICAO | [09:44] Diego |
| FDD-HEADER-04 | docs/FDD.md | Contrato | `X-Signature` | TRANSCRICAO | [09:20] Sofia |
| FDD-ERRO-01 | docs/FDD.md | Código de erro | `WEBHOOK_NOT_FOUND` | TRANSCRICAO | [09:28] Bruno |
| FDD-ERRO-02 | docs/FDD.md | Código de erro (derivado) | `WEBHOOK_CUSTOMER_NOT_FOUND` | TRANSCRICAO | [09:32] Larissa |
| FDD-ERRO-03 | docs/FDD.md | Código de erro | `WEBHOOK_INVALID_URL` | TRANSCRICAO | [09:28] Bruno |
| FDD-ERRO-04 | docs/FDD.md | Código de erro (derivado) | `WEBHOOK_DEAD_LETTER_NOT_FOUND` | TRANSCRICAO | [09:18] Diego |
| FDD-ERRO-05 | docs/FDD.md | Código de erro (derivado) | `WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED` | TRANSCRICAO | [09:18] Diego |
| FDD-ERRO-06 | docs/FDD.md | Código de erro (derivado) | `WEBHOOK_PAYLOAD_TOO_LARGE` | TRANSCRICAO | [09:24] Larissa |
| FDD-ERRO-07 | docs/FDD.md | Código de erro (derivado) | `WEBHOOK_DELIVERY_TIMEOUT` | TRANSCRICAO | [09:42] Diego |
| FDD-ERRO-08 | docs/FDD.md | Código de erro (derivado) | `WEBHOOK_DELIVERY_HTTP_ERROR` | TRANSCRICAO | [09:15] Diego |
| FDD-ERRO-09 | docs/FDD.md | Código de erro (derivado) | `WEBHOOK_DELIVERY_NETWORK_ERROR` | TRANSCRICAO | [09:14] Larissa |
| FDD-ERRO-10 | docs/FDD.md | Código de erro | `WEBHOOK_SECRET_REQUIRED` | TRANSCRICAO | [09:28] Bruno |
| FDD-ERRO-11 | docs/FDD.md | Código de erro (derivado) | `WEBHOOK_ROTATION_IN_PROGRESS` | TRANSCRICAO | [09:21] Sofia |
| FDD-ERRO-12 | docs/FDD.md | Código de erro (derivado) | `WEBHOOK_DELIVERY_INTERRUPTED` | TRANSCRICAO | [09:08] Diego |
| FDD-RES-01 | docs/FDD.md | Resiliência | Timeout de 10 segundos | TRANSCRICAO | [09:42] Diego |
| FDD-RES-02 | docs/FDD.md | Resiliência | Backoff de 1m, 5m, 30m, 2h e 12h | TRANSCRICAO | [09:17] Larissa |
| FDD-RES-03 | docs/FDD.md | Resiliência | DLQ com replay manual | TRANSCRICAO | [09:18] Diego |
| FDD-RES-04 | docs/FDD.md | Resiliência | API e worker em processos separados | TRANSCRICAO | [09:11] Diego |
| FDD-RES-05 | docs/FDD.md | Resiliência (derivado) | Recuperação de envios interrompidos | TRANSCRICAO | [09:08] Diego |
| FDD-RES-06 | docs/FDD.md | Resiliência (derivado) | Erro em um evento não encerra o worker | TRANSCRICAO | [09:11] Diego |
| FDD-INV-01 | docs/FDD.md | Invariante | Evento e mudança de status gravados juntos | TRANSCRICAO | [09:06] Diego |
| FDD-INV-02 | docs/FDD.md | Invariante | Payload e `event_id` imutáveis | TRANSCRICAO | [09:52] Larissa; [09:25] Diego |
| FDD-INV-03 | docs/FDD.md | Invariante | Nenhuma chamada HTTP dentro da transação do pedido | TRANSCRICAO | [09:04] Bruno |
| FDD-INV-04 | docs/FDD.md | Invariante | Todo evento em `FAILED` tem registro na DLQ | TRANSCRICAO | [09:18] Diego |
| FDD-INV-05 | docs/FDD.md | Invariante | No máximo duas secrets válidas por webhook | TRANSCRICAO | [09:21] Sofia |
| FDD-ALERTA-01 | docs/FDD.md | Observabilidade (derivado) | Alerta de worker parado | TRANSCRICAO | [09:11] Diego |
| FDD-ALERTA-02 | docs/FDD.md | Observabilidade (derivado) | Alerta de fila atrasada | TRANSCRICAO | [09:02] Marcos |
| FDD-ALERTA-03 | docs/FDD.md | Observabilidade (derivado) | Alerta de falha definitiva | TRANSCRICAO | [09:18] Diego |
| FDD-OBS-01 | docs/FDD.md | Observabilidade | Logs com Pino, sem biblioteca nova | TRANSCRICAO | [09:29] Bruno |
| FDD-OBS-02 | docs/FDD.md | Observabilidade | Registro de quem executou o replay | TRANSCRICAO | [09:36] Sofia |
| FDD-OBS-03 | docs/FDD.md | Observabilidade (derivado) | Envios por webhook por minuto | TRANSCRICAO | [09:39] Larissa |
| FDD-OBS-04 | docs/FDD.md | Observabilidade (derivado) | Correlação por `eventId`, pois o `requestId` não chega ao service | CODIGO | `src/middlewares/request-logger.middleware.ts` |
| FDD-INT-01 | docs/FDD.md | Integração | `changeStatus` chama `publishWebhookEvent` | CODIGO | `src/modules/orders/order.service.ts` |
| FDD-INT-02 | docs/FDD.md | Integração | Quatro models novos e um enum | CODIGO | `prisma/schema.prisma` |
| FDD-INT-03 | docs/FDD.md | Integração | Classes de erro estendem as bases existentes | CODIGO | `src/shared/errors/http-errors.ts` |
| FDD-INT-04 | docs/FDD.md | Integração | Error middleware reaproveitado sem mudança | CODIGO | `src/middlewares/error.middleware.ts` |
| FDD-INT-05 | docs/FDD.md | Integração | `authenticate` e `requireRole('ADMIN')` | CODIGO | `src/middlewares/auth.middleware.ts` |
| FDD-INT-06 | docs/FDD.md | Integração | Montagem do módulo em `buildControllers` | CODIGO | `src/app.ts` |
| FDD-INT-07 | docs/FDD.md | Integração | Registro das rotas | CODIGO | `src/routes/index.ts` |
| FDD-INT-08 | docs/FDD.md | Integração | Ocultação de secrets nos logs | CODIGO | `src/shared/logger/index.ts` |
| FDD-INT-09 | docs/FDD.md | Integração | Chave de cifragem na configuração | CODIGO | `src/config/env.ts` |
| FDD-INT-10 | docs/FDD.md | Integração | `PrismaClient` próprio no processo do worker | CODIGO | `src/config/database.ts` |
| FDD-INT-11 | docs/FDD.md | Integração | Scripts `worker` e `worker:dev` | CODIGO | `package.json` |
| FDD-INT-12 | docs/FDD.md | Integração | Validação de URL dividida entre schema e service | CODIGO | `src/middlewares/validate.middleware.ts` |
| FDD-INT-13 | docs/FDD.md | Integração | Ordem dos middlewares nas rotas de admin | CODIGO | `src/modules/users/user.routes.ts` |
| FDD-DEP-01 | docs/FDD.md | Dependência | Node 20 ou superior e nenhuma biblioteca nova | CODIGO | `package.json` |
| FDD-DEP-02 | docs/FDD.md | Dependência | Build já compila `src/worker.ts` (a criar) | CODIGO | `tsconfig.build.json` |
| FDD-DEP-03 | docs/FDD.md | Dependência | Revisão de segurança antes do deploy | TRANSCRICAO | [09:46] Sofia |
| FDD-CA-01 | docs/FDD.md | Critério de Aceite | Webhook interessado gera linha `PENDING` | TRANSCRICAO | [09:40] Bruno |
| FDD-CA-02 | docs/FDD.md | Critério de Aceite | Sem interessado, nenhuma linha é criada | TRANSCRICAO | [09:34] Bruno |
| FDD-CA-03 | docs/FDD.md | Critério de Aceite | Falha na outbox desfaz a mudança de status | TRANSCRICAO | [09:40] Bruno |
| FDD-CA-04 | docs/FDD.md | Critério de Aceite | Falha na mudança de status não gera evento | TRANSCRICAO | [09:06] Diego |
| FDD-CA-05 | docs/FDD.md | Critério de Aceite | Primeiro envio em menos de 10 segundos | TRANSCRICAO | [09:02] Marcos |
| FDD-CA-06 | docs/FDD.md | Critério de Aceite | Resposta após 10 segundos conta como falha | TRANSCRICAO | [09:42] Diego |
| FDD-CA-07 | docs/FDD.md | Critério de Aceite | Esperas do backoff e passagem à DLQ | TRANSCRICAO | [09:17] Larissa |
| FDD-CA-08 | docs/FDD.md | Critério de Aceite | Mesmo corpo e identificador em todas as tentativas | TRANSCRICAO | [09:52] Larissa; [09:25] Diego |
| FDD-CA-09 | docs/FDD.md | Critério de Aceite | Assinatura conferida de forma independente | TRANSCRICAO | [09:22] Sofia |
| FDD-CA-10 | docs/FDD.md | Critério de Aceite | Duas secrets válidas por 24 horas | TRANSCRICAO | [09:21] Sofia |
| FDD-CA-11 | docs/FDD.md | Critério de Aceite | Replay restrito a `ADMIN` e registrado | TRANSCRICAO | [09:36] Sofia |
| FDD-CA-12 | docs/FDD.md | Critério de Aceite | URL `http` recusada | TRANSCRICAO | [09:23] Sofia |
| FDD-CA-13 | docs/FDD.md | Critério de Aceite (derivado) | Secret ausente de listagens, edições e logs | TRANSCRICAO | [09:22] Diego |
| FDD-CA-14 | docs/FDD.md | Critério de Aceite (derivado) | Payload acima de 64KB não impede a mudança de status | TRANSCRICAO | [09:24] Larissa |
| FDD-CA-15 | docs/FDD.md | Critério de Aceite | Testes atuais de pedidos continuam passando | CODIGO | `tests/orders.test.ts` |
| FDD-CA-16 | docs/FDD.md | Critério de Aceite (derivado) | Nova rotação dentro das 24 horas é recusada | TRANSCRICAO | [09:21] Sofia |
| FDD-CA-17 | docs/FDD.md | Critério de Aceite (derivado) | Envio interrompido volta para retry, com a tentativa contada | TRANSCRICAO | [09:08] Diego |
| FDD-CA-18 | docs/FDD.md | Critério de Aceite (derivado) | Resposta grande não esgota a memória do worker | TRANSCRICAO | [09:34] Marcos |
| FDD-CA-19 | docs/FDD.md | Critério de Aceite (derivado) | Numeração dos envios continua após o replay | TRANSCRICAO | [09:18] Diego |
| FDD-RISCO-01 | docs/FDD.md | Risco | Defeito na publicação impede mudanças de status | TRANSCRICAO | [09:40] Bruno |
| FDD-RISCO-02 | docs/FDD.md | Risco (derivado) | Cliente lento atrasa os demais | TRANSCRICAO | [09:12] Diego; [09:42] Diego |
| FDD-RISCO-03 | docs/FDD.md | Risco (derivado) | Worker parado sem ninguém perceber | TRANSCRICAO | [09:11] Diego |
| FDD-RISCO-04 | docs/FDD.md | Risco | Vazamento de secret | TRANSCRICAO | [09:21] Sofia; [09:22] Diego |
| FDD-RISCO-05 | docs/FDD.md | Risco (derivado) | Usuário obtém secret, desvia dados ou lê payloads de outro customer | TRANSCRICAO | [09:37] Sofia |
| FDD-RISCO-06 | docs/FDD.md | Risco (derivado) | Requisição reenviada com timestamp alterado | TRANSCRICAO | [09:44] Diego |
| FDD-RISCO-07 | docs/FDD.md | Risco (derivado) | URL aponta para a rede interna e o histórico expõe a resposta | TRANSCRICAO | [09:31] Marcos; [09:34] Marcos |
| FDD-RISCO-08 | docs/FDD.md | Risco | Crescimento contínuo das tabelas | TRANSCRICAO | [09:07] Bruno; [09:08] Diego |
| FDD-RISCO-09 | docs/FDD.md | Risco (derivado) | Vazamento ou perda da chave de cifragem | TRANSCRICAO | [09:20] Sofia |
| FDD-RISCO-10 | docs/FDD.md | Risco (derivado) | Requisições simultâneas geram a mesma transição duas vezes | CODIGO | `src/modules/orders/order.service.ts` |
