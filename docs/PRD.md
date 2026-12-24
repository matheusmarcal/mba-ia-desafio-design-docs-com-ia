# PRD: Order Management System, Sistema de Webhooks de Notificação de Pedidos

**Versão:** 1.0  
**Data:** 2026-12-24  
**Responsável:** Matheus Marçal

Este documento define **por que** a feature existe e **o que** ela precisa entregar. A abordagem técnica está no [RFC](RFC.md), as decisões, nos [ADRs](adrs/), e a especificação de implementação, no [FDD](FDD.md).

Citações como `[09:02] Marcos` apontam para a reunião em [`TRANSCRICAO.md`](../TRANSCRICAO.md).

## Resumo e contexto da feature

O Order Management System (OMS) passará a avisar os sistemas dos clientes B2B sempre que o status de um pedido mudar. O cliente cadastra uma URL, escolhe os status que quer acompanhar e recebe uma notificação assinada a cada mudança.

A demanda veio de um pedido formal de três clientes: Atlas Comercial, MaxDistribuição e Nova Cargo (`[09:00] Marcos`). A comunicação é só de saída: o OMS envia e os clientes recebem (`[09:02] Marcos`).

## Problema e motivação

Hoje, a única forma de saber se um pedido mudou é consultar `GET /orders` de tempos em tempos. Isso torna a integração lenta e cara para os clientes (`[09:00] Marcos`).

Há também um risco comercial: a Atlas indicou que pode migrar para um concorrente se a entrega não ocorrer até o fim do trimestre (`[09:00] Marcos`). A data esperada por ela é o fim de novembro (`[09:45] Marcos`).

### Problemas priorizados

| ID | Problema | Impacto | Prioridade | Origem |
| --- | --- | --- | --- | --- |
| PRD-PROB-01 | Clientes consultam `GET /orders` repetidamente para descobrir mudanças | Integração lenta e cara para eles | Alta | `[09:00] Marcos` |
| PRD-PROB-02 | A falta de notificação ameaça a permanência da Atlas | Perda de um cliente B2B | Alta | `[09:00] Marcos` |

A prioridade é avaliação deste documento.

### Onde a feature será implantada

No OMS existente, uma API em Node.js e TypeScript com MySQL. A feature acrescenta um módulo à API e um processo separado para os envios (`[09:11] Diego`, `[09:27] Bruno`).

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

As prioridades são avaliação deste documento, pois a reunião não as definiu. **Alta** indica o que é necessário para notificar com as garantias decididas. **Média** indica o que apoia a gestão e a investigação.

Os códigos de erro estão detalhados no [FDD](FDD.md#matriz-de-erros-previstos).

### PRD-FR-01: Cadastrar webhook

O cliente cadastra um webhook informando URL, customer e lista de status.

**Fluxo principal**

- O cliente envia URL, `customerId` e os status de interesse.
- O sistema valida os dados e confirma que o customer existe.
- O webhook é criado ativo e devolvido na resposta.

**Fluxos alternativos e exceções**

- A lista precisa ter ao menos um status.

**Erros previstos**

- URL sem `https`: `WEBHOOK_INVALID_URL`.
- Customer inexistente: `WEBHOOK_CUSTOMER_NOT_FOUND`.

**Prioridade:** Alta  
**Origem:** `[09:31] Marcos`, `[09:32] Larissa`

### PRD-FR-02: Gerar a secret

O sistema gera a secret do webhook e a devolve na criação.

**Fluxo principal**

- Durante o cadastro, o sistema gera uma secret exclusiva.
- A secret aparece na resposta, uma única vez.

**Fluxos alternativos e exceções**

- Se o cliente perder a secret, precisa pedir uma nova (PRD-FR-13).

**Erros previstos**

- Nenhum erro próprio.

**Prioridade:** Alta  
**Origem:** `[09:31] Marcos`

### PRD-FR-03: Listar webhooks

O cliente lista os webhooks de um customer.

**Fluxo principal**

- O cliente informa o `customerId`.
- O sistema devolve os webhooks em páginas, sem as secrets.

**Fluxos alternativos e exceções**

- Sem webhooks cadastrados, a lista vem vazia.

**Erros previstos**

- `customerId` ausente ou inválido: `VALIDATION_ERROR`.

**Prioridade:** Média  
**Origem:** `[09:33] Bruno`

### PRD-FR-04: Editar webhook

O cliente altera URL, status de interesse ou situação de um webhook.

**Fluxo principal**

- O cliente envia só os campos que mudam.
- O sistema valida e devolve o webhook atualizado.

**Fluxos alternativos e exceções**

- A nova lista de status vale para as próximas mudanças.
- Um webhook inativo retém os eventos pendentes (P-09, pendente de validação).

**Erros previstos**

- Webhook inexistente: `WEBHOOK_NOT_FOUND`.
- URL sem `https`: `WEBHOOK_INVALID_URL`.

**Prioridade:** Média  
**Origem:** `[09:33] Bruno`

### PRD-FR-05: Remover webhook

O cliente remove um webhook.

**Fluxo principal**

- O cliente pede a remoção.
- O webhook deixa de receber notificações.

**Fluxos alternativos e exceções**

- Eventos pendentes e histórico também são apagados (P-09, pendente de validação).

**Erros previstos**

- Webhook inexistente: `WEBHOOK_NOT_FOUND`.

**Prioridade:** Média  
**Origem:** `[09:33] Bruno`

### PRD-FR-06: Filtrar por status

Cada webhook recebe apenas os status que escolheu.

**Fluxo principal**

- Um pedido muda de status.
- O sistema seleciona os webhooks do customer que querem aquele status.

**Fluxos alternativos e exceções**

- Se nenhum webhook quiser o status, nada é registrado (`[09:34] Bruno`).

**Erros previstos**

- Nenhum erro visível ao cliente.

**Prioridade:** Alta  
**Origem:** `[09:33] Marcos`

### PRD-FR-07: Notificar a mudança de status

Toda mudança de status notifica os webhooks ativos e interessados daquele customer.

**Fluxo principal**

- O status do pedido muda, e o evento é registrado junto.
- O sistema envia a notificação assinada.
- O cliente responde com sucesso, e a entrega é registrada.

**Fluxos alternativos e exceções**

- A criação de um pedido não notifica, pois não é uma mudança de status.
- O mesmo evento pode chegar mais de uma vez (`[09:24] Diego`).

**Erros previstos**

- Falha ao registrar o evento: a mudança de status é desfeita (`[09:40] Bruno`).
- Falha no envio: segue o PRD-FR-09.

**Prioridade:** Alta  
**Origem:** `[09:00] Marcos`, `[09:34] Bruno`

### PRD-FR-08: Conteúdo da notificação

A notificação identifica o evento, o pedido, o customer, o status anterior e o novo, o momento da mudança e o valor total.

**Fluxo principal**

- O conteúdo é montado quando o status muda.
- Todas as tentativas enviam o mesmo conteúdo (`[09:52] Larissa`).

**Fluxos alternativos e exceções**

- Os itens do pedido não são enviados. Quem precisar consulta `GET /orders/:id`.

**Erros previstos**

- Conteúdo acima de 64KB: não é enviado e gera erro (`[09:24] Larissa`).

**Prioridade:** Alta  
**Origem:** `[09:43] Diego`

### PRD-FR-09: Reenviar automaticamente

Notificações com falha são reenviadas, com até 5 retentativas em intervalos crescentes.

**Fluxo principal**

- O envio falha.
- O sistema agenda a próxima tentativa.
- O processo se repete até o sucesso ou o fim das retentativas.

**Fluxos alternativos e exceções**

- Um evento posterior do mesmo pedido pode chegar antes (P-02, pendente de validação).

**Erros previstos**

- Sem resposta em 10 segundos: conta como falha (`[09:42] Diego`).

**Prioridade:** Alta  
**Origem:** `[09:17] Larissa`, com a contagem interpretada no [ADR-003](adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md)

### PRD-FR-10: Guardar notificações esgotadas

Notificações que esgotam as tentativas são guardadas com o motivo da falha.

**Fluxo principal**

- A última retentativa falha.
- A notificação é guardada com conteúdo, motivo e momento da falha.

**Fluxos alternativos e exceções**

- O cliente não é avisado por e-mail nesta fase (`[09:37] Larissa`).

**Erros previstos**

- Nenhum erro próprio.

**Prioridade:** Alta  
**Origem:** `[09:18] Diego`

### PRD-FR-11: Reenviar manualmente

Um administrador reenvia uma notificação guardada, e a ação registra quem a executou.

**Fluxo principal**

- O administrador escolhe a notificação.
- O sistema a recoloca na fila e registra o autor.

**Fluxos alternativos e exceções**

- Se falhar de novo, ela volta a ser guardada.

**Erros previstos**

- Usuário sem role `ADMIN`: `FORBIDDEN`.
- Notificação inexistente: `WEBHOOK_DEAD_LETTER_NOT_FOUND`.
- Já reenviada: `WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED`.

**Prioridade:** Média  
**Origem:** `[09:18] Diego`, `[09:36] Sofia`

### PRD-FR-12: Consultar o histórico

O cliente consulta as últimas 100 tentativas de entrega de um webhook, com resultado, conteúdo, resposta e tempo de resposta.

**Fluxo principal**

- O cliente informa o webhook.
- O sistema devolve as tentativas, da mais recente para a mais antiga.

**Fluxos alternativos e exceções**

- Sem envios, a lista vem vazia.

**Erros previstos**

- Webhook inexistente: `WEBHOOK_NOT_FOUND`.

**Prioridade:** Média  
**Origem:** `[09:34] Marcos`

### PRD-FR-13: Trocar a secret

O cliente troca a secret pela API, e a anterior continua válida por 24 horas.

**Fluxo principal**

- O cliente pede uma nova secret.
- O sistema a devolve, uma única vez.
- Durante 24 horas, as duas valem; depois, só a nova.

**Fluxos alternativos e exceções**

- Uma nova troca dentro das 24 horas é recusada (P-14, pendente de validação).

**Erros previstos**

- Webhook inexistente: `WEBHOOK_NOT_FOUND`.
- Troca em andamento: `WEBHOOK_ROTATION_IN_PROGRESS`.

**Prioridade:** Alta  
**Origem:** `[09:21] Sofia`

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
| PRD-NFR-12 | Disponibilidade | **Não definida na reunião.** A única decisão relacionada é que reiniciar a API não interrompe os envios. Falta o time definir uma meta | `[09:11] Diego` |
| PRD-NFR-13 | Observabilidade | Os registros usam o logger existente, e todo reenvio manual registra o autor | `[09:29] Bruno`, `[09:36] Sofia` |

A reunião não tratou de requisitos de compliance, e a feature não tem interface visual, então acessibilidade não se aplica.

O [FDD](FDD.md#propostas-pendentes-de-validação) propõe uma exceção ao PRD-NFR-10: durante retentativas, um evento posterior do mesmo pedido pode chegar antes (P-02, pendente de validação).

## Arquitetura e abordagem

**Abordagem:** o evento é registrado no banco junto com a mudança de status. Um processo separado lê os eventos e envia as notificações (`[09:06] Diego`). A proposta completa está no [RFC](RFC.md).

**Componentes**

- Módulo de webhooks na API: cadastro, histórico e reenvio manual.
- Tabelas no MySQL existente: configurações, eventos, entregas e falhas definitivas.
- Worker: processo que envia as notificações e controla as retentativas.

**Integrações**

- Módulo de pedidos do OMS, onde ocorre a mudança de status (`[09:40] Bruno`).
- Endpoints HTTPS dos clientes, que recebem as notificações (`[09:23] Sofia`).

## Decisões e trade-offs principais

| Decisão | Justificativa | Trade-off | Detalhes |
| --- | --- | --- | --- |
| Registrar o evento junto com a mudança de status | Nenhuma mudança fica sem evento | Mais trabalho na operação de pedidos | [ADR-001](adrs/ADR-001-outbox-no-mysql.md) |
| Verificar eventos novos a cada 2 segundos | Simplicidade, dentro da meta de 10 segundos | Pequeno atraso e vazão limitada | [ADR-002](adrs/ADR-002-worker-em-processo-separado-com-polling.md) |
| Limitar as retentativas a 5, em cerca de 15 horas | Cobertura para falhas longas, sem eventos eternos | Notificações podem chegar horas depois | [ADR-003](adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md) |
| Uma secret por webhook | Um vazamento afeta um só cadastro | Mais secrets para gerenciar | [ADR-004](adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md) |
| Permitir repetições, com identificador único | Entrega confiável e simples | O cliente precisa descartar duplicatas | [ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md) |
| Seguir os padrões atuais do projeto | Consistência e nenhuma biblioteca nova | Adaptações para um processo que não é HTTP | [ADR-006](adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md) |
| Enviar o retrato do pedido no momento da mudança | Notificação fiel ao que ocorreu | O pedido pode já ter mudado quando ela chega | [ADR-007](adrs/ADR-007-snapshot-do-payload-na-insercao.md) |

## Dependências

| ID | Tipo | Dependência | Responsável | Origem |
| --- | --- | --- | --- | --- |
| PRD-DEP-01 | Organizacional | Revisão de segurança, com pelo menos dois dias úteis antes do deploy | Sofia | `[09:46] Sofia` |
| PRD-DEP-02 | Organizacional | Revisão do design antes do início da codificação | Larissa, Bruno e Diego | `[09:50] Larissa` |
| PRD-DEP-03 | Organizacional | Documentação de integração no portal do desenvolvedor | Marcos | `[09:26] Marcos`, `[09:40] Marcos` |
| PRD-DEP-04 | Organizacional | Confirmação do prazo com a Atlas | Marcos | `[09:47] Marcos` |
| PRD-DEP-05 | Externa | Implementação, pelos clientes, do endpoint, da verificação da assinatura e do descarte de duplicatas | Clientes B2B | `[09:19] Sofia`, `[09:25] Diego` |
| PRD-DEP-06 | Organizacional | Validação das propostas pendentes do FDD (P-01 a P-14) | Revisores indicados no FDD | [FDD](FDD.md#propostas-pendentes-de-validação) |

Do lado técnico, nada externo ao projeto é necessário: a feature usa o banco e as bibliotecas já instalados (`[09:07] Diego`, `[09:29] Bruno`).

## Riscos e mitigação

Probabilidade, impacto e plano de contingência são avaliações deste documento. A reunião não os definiu.

| ID | Risco | Probabilidade | Impacto | Mitigação | Plano de contingência |
| --- | --- | --- | --- | --- | --- |
| PRD-RISCO-01 | Atraso na entrega leva a Atlas para um concorrente | Média | Alto | Manter o escopo fechado e reservar a revisão de segurança desde o início | Negociar com a Atlas uma entrega parcial, com cadastro e envio primeiro |
| PRD-RISCO-02 | Cliente não descarta duplicatas e processa a mesma mudança duas vezes | Média | Médio | Destacar a regra no portal do desenvolvedor (`[09:26] Marcos`) | Orientar o cliente e usar o histórico para identificar os eventos repetidos |
| PRD-RISCO-03 | Cliente não percebe que seu webhook está falhando, pois não há aviso por e-mail | Média | Alto | Oferecer o histórico de entregas e o reenvio manual; reavaliar o e-mail na próxima fase | Contatar o cliente ao ver entradas na lista de falhas definitivas e reenviar após a correção |
| PRD-RISCO-04 | Um usuário age sobre webhooks de outro cliente, pois o acesso não é restrito por customer. Ele poderia desviar dados de pedidos ou forjar notificações | Média | Alto | Acesso amplo aceito por enquanto (`[09:37] Sofia`). Confirmar na revisão de segurança se isso é aceitável no lançamento | Desativar o webhook afetado, trocar a secret e identificar o autor pelos registros |
| PRD-RISCO-05 | Um cliente lento atrasa as notificações dos demais | Média | Alto | Limitar a espera a 10 segundos (`[09:42] Diego`) e acompanhar o tempo até o primeiro envio | Desativar temporariamente o webhook do cliente lento |
| PRD-RISCO-06 | Muitas mudanças em pouco tempo sobrecarregam o sistema do cliente | Baixa | Médio | Observar o volume por webhook e decidir sobre um limite (`[09:39] Larissa`) | Desativar temporariamente o webhook, em acordo com o cliente |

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

Os critérios técnicos detalhados estão no [FDD](FDD.md#9-critérios-de-aceite-técnicos).

## Estratégia de testes e validação

### Tipos de teste obrigatórios

- **Unitários:** cálculo das retentativas, assinatura e filtro de status.
- **Integração:** API e relação entre mudança de status e evento, com Vitest e banco real, como em [`tests/orders.test.ts`](../tests/orders.test.ts).
- **Ponta a ponta:** da mudança de status ao recebimento, em um endpoint simulado. Já previstos na estimativa (`[09:46] Larissa`).
- **Falha:** cliente lento, fora do ar e com resposta de erro, além do esgotamento das tentativas.
- **Segurança:** assinatura, permissões e ausência da secret em listagens e registros.
- **Regressão:** os testes atuais de pedidos continuam passando.

### Estratégia de validação

- A Sofia revisa a assinatura e a geração de secret antes do deploy (`[09:46] Sofia`).
- Após o lançamento, as métricas de sucesso são acompanhadas com os três clientes solicitantes.
