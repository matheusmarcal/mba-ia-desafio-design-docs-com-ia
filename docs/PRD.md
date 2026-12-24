# PRD: Sistema de Webhooks de Notificação de Pedidos

Este documento define **por que** a feature existe e **o que** ela precisa entregar. A abordagem técnica está no [RFC](RFC.md), as decisões, nos [ADRs](adrs/), e a especificação de implementação, no [FDD](FDD.md).

Citações como `[09:02] Marcos` apontam para a reunião em [`TRANSCRICAO.md`](../TRANSCRICAO.md).

## Resumo e contexto da feature

O Order Management System (OMS) passará a avisar os sistemas dos clientes B2B sempre que o status de um pedido mudar. O cliente cadastra uma URL, escolhe os status que quer acompanhar e recebe uma notificação assinada a cada mudança.

A demanda veio de um pedido formal de três clientes: Atlas Comercial, MaxDistribuição e Nova Cargo (`[09:00] Marcos`). A comunicação é só de saída: o OMS envia e os clientes recebem (`[09:02] Marcos`).

## Problema e motivação

Hoje, a única forma de saber se um pedido mudou é consultar `GET /orders` de tempos em tempos. Isso torna a integração lenta e cara para os clientes (`[09:00] Marcos`).

Há também um risco comercial: a Atlas indicou que pode migrar para um concorrente se a entrega não ocorrer até o fim do trimestre (`[09:00] Marcos`). A data esperada por ela é o fim de novembro (`[09:45] Marcos`).

## Público-alvo e cenários de uso

| Público | Necessidade |
| --- | --- |
| **Clientes B2B e suas equipes de integração** | Saber das mudanças sem consultas repetidas, confiar na origem da notificação e investigar falhas |
| **Administradores do OMS** | Reenviar notificações que falharam em definitivo |

Os clientes usam a API diretamente, com usuários do OMS que os representam (`[09:32] Marcos`).

**Cenário 1: acompanhar a expedição.** Um cliente quer saber apenas quando seus pedidos são enviados e entregues. Ele cadastra um webhook para `SHIPPED` e `DELIVERED` e não recebe os demais status (`[09:33] Marcos`).

**Cenário 2: manutenção no cliente.** O sistema do cliente fica duas horas fora do ar, situação que já ocorreu (`[09:16] Diego`). As notificações são reenviadas automaticamente e chegam depois da volta.

**Cenário 3: investigar uma falha.** O cliente não encontra uma notificação. Ele consulta o histórico e vê o resultado de cada tentativa, a resposta do seu servidor e o tempo gasto (`[09:34] Marcos`).

**Cenário 4: secret exposta.** Um cliente descobre que sua secret vazou em um log, como já aconteceu (`[09:22] Diego`). Ele pede uma nova pela API e tem 24 horas para atualizar seus sistemas.

**Cenário 5: falha definitiva.** As tentativas se esgotam. Depois que o cliente corrige o problema, um administrador reenvia a notificação (`[09:18] Diego`).

## Objetivos e métricas de sucesso

| ID | Objetivo | Métrica | Meta | Origem |
| --- | --- | --- | --- | --- |
| PRD-OBJ-01 | Notificar em tempo real, na definição dos clientes | Tempo entre a mudança de status e o início do primeiro envio, em operação normal | **Menos de 10 segundos** | `[09:02] Marcos` |
| PRD-OBJ-02 | Não perder mudanças de status | Mudanças com webhook interessado que ficaram sem evento registrado | **Zero** | `[09:40] Bruno` |
| PRD-OBJ-03 | Atender aos clientes que fizeram o pedido | Clientes solicitantes com webhook ativo | **3 de 3** | Derivada de `[09:00] Marcos` |
| PRD-OBJ-04 | Cumprir o prazo comercial | Data de entrega | **Fim de novembro, em até 3 sprints** | `[09:45] Marcos`, `[09:47] Larissa` |
| PRD-OBJ-05 | Reduzir as consultas repetidas | Volume de `GET /orders` dos três clientes, antes e depois | **A definir** | `[09:00] Marcos` |

**Operação normal** significa worker em execução, sem eventos acumulados e sem clientes lentos ocupando os envios. A ressalva é deste documento: na reunião, Marcos disse apenas "abaixo de 10 segundos".

A reunião não fixou uma meta para o PRD-OBJ-05. Recomendamos medir o volume atual antes do lançamento, para que Marcos defina o valor.

## Escopo

### Incluso

- Cadastro, listagem, edição e remoção de webhooks pela API.
- Escolha dos status que cada webhook recebe.
- Notificação assinada a cada mudança de status.
- Reenvio automático em caso de falha e reenvio manual por administrador.
- Troca de secret com período de transição.
- Consulta ao histórico de entregas.

### Fora de escopo

| ID | Item | Situação | Origem |
| --- | --- | --- | --- |
| PRD-FE-01 | E-mail ao cliente quando o webhook falha repetidamente | Adiado, talvez para a próxima fase | `[09:37] Larissa` |
| PRD-FE-02 | Painel visual de webhooks | Descartado nesta fase; projeto separado do time de frontend | `[09:40] Larissa` |
| PRD-FE-03 | Limite de envios por cliente | Em observação, para decidir depois | `[09:39] Larissa` |
| PRD-FE-04 | Webhooks de entrada, do cliente para o OMS | Não solicitado | `[09:02] Marcos` |
| PRD-FE-05 | Garantia de ordem global entre pedidos | Não solicitada pelos clientes | `[09:14] Marcos` |
| PRD-FE-06 | Arquivamento de notificações antigas | Fora desta feature | `[09:08] Diego` |

## Requisitos funcionais

| ID | Requisito | Origem |
| --- | --- | --- |
| PRD-FR-01 | O cliente pode cadastrar um webhook informando URL, customer e lista de status | `[09:31] Marcos`, `[09:32] Larissa` |
| PRD-FR-02 | O sistema gera a secret do webhook e a devolve na criação | `[09:31] Marcos` |
| PRD-FR-03 | O cliente pode listar os webhooks de um customer | `[09:33] Bruno` |
| PRD-FR-04 | O cliente pode editar um webhook | `[09:33] Bruno` |
| PRD-FR-05 | O cliente pode remover um webhook | `[09:33] Bruno` |
| PRD-FR-06 | Cada webhook recebe apenas os status que escolheu | `[09:33] Marcos` |
| PRD-FR-07 | Toda mudança de status de um pedido notifica os webhooks ativos e interessados daquele customer | `[09:00] Marcos`, `[09:34] Bruno` |
| PRD-FR-08 | A notificação identifica o evento, o pedido, o customer, o status anterior e o novo, o momento da mudança e o valor total. Não inclui os itens | `[09:43] Diego` |
| PRD-FR-09 | Notificações com falha são reenviadas automaticamente, com até 5 retentativas em intervalos crescentes | `[09:17] Larissa`, com a contagem interpretada no [ADR-003](adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md) |
| PRD-FR-10 | Notificações que esgotam as tentativas são guardadas com o motivo da falha | `[09:18] Diego` |
| PRD-FR-11 | Um administrador pode reenviar uma notificação guardada, e a ação registra quem a executou | `[09:18] Diego`, `[09:36] Sofia` |
| PRD-FR-12 | O cliente pode consultar as últimas 100 tentativas de entrega de um webhook, com resultado, conteúdo, resposta e tempo de resposta | `[09:34] Marcos` |
| PRD-FR-13 | O cliente pode trocar a secret pela API, e a anterior continua válida por 24 horas | `[09:21] Sofia` |

## Requisitos não funcionais

| ID | Categoria | Requisito | Origem |
| --- | --- | --- | --- |
| PRD-NFR-01 | Desempenho | O primeiro envio começa em menos de 10 segundos, em operação normal | `[09:02] Marcos` |
| PRD-NFR-02 | Consistência | A mudança de status e o registro do evento ocorrem juntos ou não ocorrem | `[09:40] Bruno` |
| PRD-NFR-03 | Isolamento | Um cliente lento ou fora do ar não afeta a operação de pedidos | `[09:04] Bruno` |
| PRD-NFR-04 | Confiabilidade | A entrega é at-least-once: pode haver repetição, e cada evento tem um identificador único | `[09:26] Larissa` |
| PRD-NFR-05 | Confiabilidade | O sistema espera a resposta do cliente por até 10 segundos | `[09:42] Diego` |
| PRD-NFR-06 | Segurança | Toda notificação é assinada com HMAC-SHA256, com uma secret por webhook | `[09:22] Sofia` |
| PRD-NFR-07 | Segurança | Só são aceitas URLs `https` | `[09:23] Sofia` |
| PRD-NFR-08 | Segurança | O reenvio manual exige role `ADMIN`; as demais operações aceitam qualquer usuário autenticado, por enquanto | `[09:36] Larissa`, `[09:37] Sofia` |
| PRD-NFR-09 | Limite | Notificações acima de 64KB não são enviadas e geram erro | `[09:24] Larissa` |
| PRD-NFR-10 | Ordem | A ordem é mantida por pedido, enquanto houver um único processo de envio | `[09:13] Larissa` |
| PRD-NFR-11 | Manutenção | A feature segue os padrões do projeto e não exige infraestrutura nova | `[09:30] Larissa`, `[09:07] Diego` |

O [FDD](FDD.md#propostas-pendentes-de-validação) propõe uma exceção ao PRD-NFR-10: durante retentativas, um evento posterior do mesmo pedido pode chegar antes (P-02, pendente de validação).

## Decisões e trade-offs principais

| Decisão | O que ganhamos | O que aceitamos | Detalhes |
| --- | --- | --- | --- |
| Registrar o evento junto com a mudança de status | Nenhuma mudança fica sem evento | Mais trabalho na operação de pedidos | [ADR-001](adrs/ADR-001-outbox-no-mysql.md) |
| Verificar eventos novos a cada 2 segundos | Simplicidade, dentro da meta de 10 segundos | Pequeno atraso e vazão limitada | [ADR-002](adrs/ADR-002-worker-em-processo-separado-com-polling.md) |
| Limitar as retentativas a 5, em cerca de 15 horas | Cobertura para falhas longas, sem eventos eternos | Notificações podem chegar horas depois | [ADR-003](adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md) |
| Uma secret por webhook | Um vazamento afeta um só cadastro | Mais secrets para gerenciar | [ADR-004](adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md) |
| Permitir repetições, com identificador único | Entrega confiável e simples | O cliente precisa descartar duplicatas | [ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md) |
| Seguir os padrões atuais do projeto | Consistência e nenhuma biblioteca nova | Adaptações para um processo que não é HTTP | [ADR-006](adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md) |
| Enviar o retrato do pedido no momento da mudança | Notificação fiel ao que ocorreu | O pedido pode já ter mudado quando ela chega | [ADR-007](adrs/ADR-007-snapshot-do-payload-na-insercao.md) |

## Dependências

| ID | Dependência | Responsável | Origem |
| --- | --- | --- | --- |
| PRD-DEP-01 | Revisão de segurança, com pelo menos dois dias úteis antes do deploy | Sofia | `[09:46] Sofia` |
| PRD-DEP-02 | Revisão do design antes do início da codificação | Larissa, Bruno e Diego | `[09:50] Larissa` |
| PRD-DEP-03 | Documentação de integração no portal do desenvolvedor | Marcos | `[09:26] Marcos`, `[09:40] Marcos` |
| PRD-DEP-04 | Confirmação do prazo com a Atlas | Marcos | `[09:47] Marcos` |
| PRD-DEP-05 | Implementação, pelos clientes, do endpoint, da verificação da assinatura e do descarte de duplicatas | Clientes B2B | `[09:19] Sofia`, `[09:25] Diego` |
| PRD-DEP-06 | Validação das propostas pendentes do FDD (P-01 a P-14) | Revisores indicados no FDD | [FDD](FDD.md#propostas-pendentes-de-validação) |

## Riscos e mitigação

Probabilidade e impacto são avaliações deste documento. A reunião não os classificou.

| ID | Risco | Probabilidade | Impacto | Mitigação |
| --- | --- | --- | --- | --- |
| PRD-RISCO-01 | Atraso na entrega leva a Atlas para um concorrente | Média | Alto | Manter o escopo fechado e reservar a revisão de segurança desde o início |
| PRD-RISCO-02 | Cliente não descarta duplicatas e processa a mesma mudança duas vezes | Média | Médio | Destacar a regra no portal do desenvolvedor (`[09:26] Marcos`) |
| PRD-RISCO-03 | Cliente não percebe que seu webhook está falhando, pois não há aviso por e-mail | Média | Alto | Oferecer o histórico de entregas e o reenvio manual; reavaliar o e-mail na próxima fase |
| PRD-RISCO-04 | Um usuário age sobre webhooks de outro cliente, pois o acesso não é restrito por customer. Ele poderia desviar dados de pedidos ou forjar notificações | Média | Alto | Acesso amplo aceito por enquanto (`[09:37] Sofia`). Confirmar na revisão de segurança se isso é aceitável no lançamento |
| PRD-RISCO-05 | Um cliente lento atrasa as notificações dos demais | Média | Alto | Limitar a espera a 10 segundos (`[09:42] Diego`) e acompanhar o tempo até o primeiro envio |
| PRD-RISCO-06 | Muitas mudanças em pouco tempo sobrecarregam o sistema do cliente | Baixa | Médio | Observar o volume por webhook e decidir sobre um limite (`[09:39] Larissa`) |

## Critérios de aceitação

| ID | Critério | Requisitos |
| --- | --- | --- |
| PRD-CA-01 | Um cliente cadastra um webhook e recebe a secret na resposta | FR-01, FR-02 |
| PRD-CA-02 | Um webhook para `SHIPPED` e `DELIVERED` não recebe outros status | FR-06, FR-07 |
| PRD-CA-03 | O primeiro envio começa em menos de 10 segundos após a mudança, em operação normal | NFR-01 |
| PRD-CA-04 | O cliente confirma a origem da notificação com sua secret, e um conteúdo adulterado é rejeitado na verificação | NFR-06 |
| PRD-CA-05 | Com o cliente fora do ar por duas horas, as notificações chegam após a volta, sem ação manual | FR-09 |
| PRD-CA-06 | Com o cliente fora do ar, os pedidos continuam mudando de status normalmente | NFR-03 |
| PRD-CA-07 | Após a última retentativa, a notificação fica guardada, e só um `ADMIN` consegue reenviá-la | FR-10, FR-11, NFR-08 |
| PRD-CA-08 | O histórico mostra resultado, conteúdo, resposta e tempo de cada tentativa de entrega | FR-12 |
| PRD-CA-09 | Após a troca, a secret anterior continua válida por 24 horas e depois deixa de valer | FR-13 |
| PRD-CA-10 | O cadastro com URL `http` é recusado | NFR-07 |
| PRD-CA-11 | A listagem, a edição e a remoção refletem no comportamento dos próximos envios | FR-03, FR-04, FR-05 |

Os critérios técnicos detalhados estão no [FDD](FDD.md#critérios-de-aceite-técnicos).

## Estratégia de testes e validação

- **Testes de integração:** cobrem a API e a relação entre mudança de status e evento, com Vitest e banco real, como em [`tests/orders.test.ts`](../tests/orders.test.ts).
- **Testes de ponta a ponta:** cobrem da mudança de status ao recebimento, em um endpoint simulado. Já estão previstos na estimativa (`[09:46] Larissa`).
- **Testes de falha:** simulam cliente lento, fora do ar e com resposta de erro, além do esgotamento das tentativas.
- **Regressão:** os testes atuais de pedidos continuam passando.
- **Revisão de segurança:** a Sofia avalia assinatura e geração de secret antes do deploy (`[09:46] Sofia`).
- **Validação após o lançamento:** acompanhar as métricas de sucesso com os três clientes solicitantes.
