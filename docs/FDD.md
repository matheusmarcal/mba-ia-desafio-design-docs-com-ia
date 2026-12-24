# FDD: Sistema de Webhooks de Notificação de Pedidos

**Versão:** 1.0  
**Data:** 2026-12-24  
**Responsável:** Matheus Marçal

Este documento detalha **como construir** a feature. A proposta de arquitetura está no [RFC](RFC.md), e o motivo de cada decisão, nos [ADRs](adrs/).

## Como ler este documento

- **Decidido:** itens com citação, como `[09:42] Diego`, vêm da reunião em [`TRANSCRICAO.md`](../TRANSCRICAO.md).
- **Proposta (P-NN):** a reunião deixou uma lacuna, e este FDD sugere como preenchê-la. **Não é decisão do time** e depende de validação.
- **(a criar):** o arquivo ainda não existe no repositório.

### Propostas pendentes de validação

| ID | Lacuna | Proposta | Quem valida |
| --- | --- | --- | --- |
| P-01 | Vários webhooks para o mesmo status | Uma linha na outbox por webhook interessado, cada uma com seu `X-Event-Id` | Diego, Bruno |
| P-02 | Ordem durante retentativas | Não segurar os eventos seguintes e documentar a exceção | Diego, Marcos |
| P-03 | Assinatura durante a rotação | Enviar duas assinaturas em `X-Signature` por 24 horas | Sofia |
| P-04 | O que conta como sucesso | Só `2xx`. Qualquer outra resposta é falha e vai para retry | Diego |
| P-05 | Payload acima de 64KB | Não enviar, registrar na DLQ e manter a mudança de status | Sofia, Larissa |
| P-06 | URL sem `https` | Verificar no service e devolver `WEBHOOK_INVALID_URL` | Bruno, Sofia |
| P-07 | Efeito do replay | Reativar a mesma linha da outbox, com o mesmo `X-Event-Id`. O ciclo de retry recomeça, mas a numeração dos envios no histórico continua | Diego |
| P-08 | Eventos presos em `PROCESSING` | Verificar no começo de cada ciclo e tratar como falha, sujeita a retry. A tentativa é contada na reserva | Diego |
| P-09 | Webhook inativo ou removido | Inativo retém os eventos pendentes; removido apaga eventos e histórico | Marcos, Bruno |
| P-10 | Proteção da secret em repouso | Cifrar com AES-256-GCM, com chave em `WEBHOOK_SECRET_ENCRYPTION_KEY`. A troca dessa chave ainda precisa de procedimento (FDD-RISCO-09) | Sofia |
| P-11 | Tamanho da resposta guardada | Ler e guardar no máximo 2KB do corpo da resposta, descartando o resto sem carregá-lo na memória | Sofia, Marcos |
| P-12 | Métricas e tracing sem stack no projeto | Derivar métricas e alertas de logs do Pino e correlacionar por `eventId`, sem spans | Diego |
| P-13 | Forma de envio do lote | Enviar um evento por vez, em lotes de até 20. É simples e segue a ordem de criação, mas um cliente lento atrasa os demais (FDD-RISCO-02) | Diego |
| P-14 | Nova rotação durante as 24 horas de transição | Recusar com `WEBHOOK_ROTATION_IN_PROGRESS`, para não invalidar antes da hora a secret ainda em uso | Sofia |

### Perguntas ao time

Estes pontos surgiram ao simular a implementação contra o código. A reunião não tratou deles, e este FDD **não propõe resposta**.

| ID | Situação | Pergunta | Quem responde |
| --- | --- | --- | --- |
| FDD-Q-01 | Eventos em retry são mais antigos e passam na frente dos novos. Um cliente fora do ar com 100 eventos vencidos pode bloquear os demais por cerca de 17 minutos | Como impedir que um cliente monopolize o worker? | Diego |
| FDD-Q-02 | `changeStatus` lê o pedido e o atualiza só por `id`, sem trava. Duas requisições simultâneas podem fazer a mesma transição, baixar o estoque duas vezes e gerar dois eventos com `event_id` diferentes | Corrigir essa concorrência, que já existe no código, antes de lançar os webhooks? | Bruno, Larissa |
| FDD-Q-03 | A mesma URL pode ser cadastrada mais de uma vez e receber tudo em dobro. Cada webhook também soma uma inserção à transação do pedido | Bloquear URL repetida? Definir um máximo por customer? | Marcos, Bruno |
| FDD-Q-04 | Um webhook reativado dispara de uma vez os eventos retidos (P-09). O replay de um webhook inativo devolve `202`, mas nada é enviado | Eventos retidos expiram? O replay deve ser recusado? | Marcos, Diego |
| FDD-Q-05 | O índice `(status, createdAt)` não cobre `nextAttemptAt`. Com muitos eventos aguardando retry, cada consulta percorre todos eles | Manter o índice citado em `[09:08] Diego` ou incluir `nextAttemptAt`? | Diego |

## 1. Contexto e motivação técnica

Clientes B2B consultam `GET /orders` repetidamente para descobrir mudanças de status (`[09:00] Marcos`). A feature troca essa consulta por notificações enviadas pelo OMS.

O ponto de partida é `OrderService.changeStatus`, em [`src/modules/orders/order.service.ts`](../src/modules/orders/order.service.ts), que já concentra toda mudança de status em um `prisma.$transaction`. A aplicação não tem outbox, worker ou cliente HTTP de saída.

**Atores:** usuários da API que representam os clientes (`[09:32] Marcos`), administradores do OMS, o worker e os endpoints dos clientes.

**Encaixe na arquitetura:** o projeto não tem um HLD. A visão geral que este FDD detalha está no [RFC](RFC.md#proposta-técnica).

### Suposições e restrições

| ID | Tipo | Descrição | Origem |
| --- | --- | --- | --- |
| FDD-SUP-01 | Suposição | Há um único worker em execução | `[09:12] Diego` |
| FDD-SUP-02 | Suposição | Usuários do OMS representam os clientes na API | `[09:32] Marcos` |
| FDD-SUP-03 | Suposição | Nenhum evento chega perto de 64KB | `[09:24] Diego` |
| FDD-SUP-04 | Restrição | Mesmo banco e mesma stack da API, sem infraestrutura nova | `[09:11] Diego`, `[09:07] Diego` |

## 2. Objetivos técnicos

| ID | Objetivo | Origem |
| --- | --- | --- |
| FDD-OBJ-01 | Registrar o evento na mesma transação da mudança de status | `[09:40] Bruno` |
| FDD-OBJ-02 | Iniciar o primeiro envio em menos de 10 segundos, em operação normal | `[09:02] Marcos` |
| FDD-OBJ-03 | Isolar a operação de pedidos de clientes lentos ou fora do ar | `[09:04] Bruno` |
| FDD-OBJ-04 | Entregar at-least-once, com identificador para deduplicação | `[09:26] Larissa` |
| FDD-OBJ-05 | Permitir que o cliente verifique origem e integridade | `[09:19] Sofia` |
| FDD-OBJ-06 | Reusar os padrões do projeto, sem infraestrutura nova | `[09:30] Larissa` |

## 3. Escopo e exclusões

**Incluído:** outbox, worker, retry, DLQ com replay, assinatura e rotação de secret, CRUD de webhooks e histórico de entregas.

**Excluído:**

- aviso por e-mail sobre webhooks com falha (`[09:37] Larissa`);
- painel visual (`[09:40] Larissa`);
- limite de envios por cliente, que ficou em observação (`[09:39] Larissa`);
- arquivamento de linhas entregues (`[09:08] Diego`);
- vários workers em paralelo (`[09:13] Diego`);
- webhooks de entrada (`[09:02] Marcos`).

A criação de um pedido também não gera evento, porque `OrderService.create` não passa por `changeStatus`.

## 4. Fluxos detalhados e diagramas

O caminho principal passa pelo FDD-FLUXO-01 e pelo FDD-FLUXO-02. Os demais tratam variações e exceções.

### FDD-FLUXO-01: Criação do evento na outbox

`changeStatus` chama `publishWebhookEvent(tx, order, fromStatus, toStatus)` (`[09:41] Bruno`) logo depois de `tx.orderStatusHistory.create`. A função:

1. Busca, com o `tx`, os webhooks ativos de `order.customerId`.
2. Mantém os que têm `toStatus` em `events`. Se não sobrar nenhum, encerra sem inserir (`[09:34] Bruno`).
3. Para cada webhook, gera um UUID e monta o payload com esse `event_id`.
4. Serializa com `JSON.stringify` e mede com `Buffer.byteLength`.
5. Até 65.536 bytes, insere a linha como `PENDING`.
6. Acima disso, insere como `FAILED`, cria a linha na DLQ com `WEBHOOK_PAYLOAD_TOO_LARGE` e registra um log de erro, **sem lançar exceção** (P-05).

Erros de banco não são capturados. Eles se propagam e desfazem a mudança de status, como decidido em `[09:40] Bruno`.

```ts
// src/modules/orders/order.service.ts, dentro da transação de changeStatus
await tx.orderStatusHistory.create({ /* sem mudanças */ });
await publishWebhookEvent(tx, order, from, to);
```

A função não faz chamadas de rede.

### FDD-FLUXO-02: Processamento pelo worker

O worker repete o ciclo abaixo, com pausa de 2 segundos (`[09:09] Diego`):

1. **Recupera envios interrompidos (P-08).** Com um único worker enviando um evento por vez, nenhuma linha deveria estar em `PROCESSING` no começo do ciclo. Se houver, o worker caiu durante o envio ou não conseguiu gravar o resultado. O caso é tratado como falha, com o código `WEBHOOK_DELIVERY_INTERRUPTED`, e segue as regras de retry.
2. Busca até 20 eventos com `status = PENDING`, `nextAttemptAt <= agora` e webhook ativo, em ordem de `createdAt`. A reunião pediu apenas "batch pequeno" (`[09:08] Diego`); o valor 20 é parte da P-13.
3. Para cada evento, um por vez (P-13):
   1. **Reserva:** muda de `PENDING` para `PROCESSING` com `updateMany` condicionado ao status, e **incrementa `attempts` na mesma operação**. Se nenhuma linha mudar, pula o evento.
   2. **Assinatura:** decifra a secret atual e calcula o HMAC sobre o payload gravado. Se `previousSecretExpiresAt` ainda não passou **neste momento**, assina também com a anterior (P-03). A verificação se repete a cada envio, inclusive nas retentativas.
   3. **Envio:** faz o `POST` com timeout de 10 segundos (`[09:42] Diego`).
   4. **Registro:** em uma transação, grava a linha em `webhook_deliveries` e atualiza o estado do evento.

Contar a tentativa na reserva garante que um evento capaz de derrubar o worker também esgote as retentativas e chegue à DLQ, em vez de causar quedas em ciclo.

```mermaid
sequenceDiagram
    participant W as Worker
    participant DB as MySQL
    participant C as Endpoint do cliente
    loop a cada 2 segundos
        W->>DB: busca eventos PENDING vencidos
        DB-->>W: lote ordenado por createdAt
        W->>DB: reserva o evento (PROCESSING)
        W->>C: POST assinado, timeout de 10s
        alt resposta 2xx
            C-->>W: 200
            W->>DB: entrega registrada, evento DELIVERED
        else falha
            C-->>W: 500, timeout ou erro de rede
            W->>DB: entrega registrada, nova tentativa agendada ou DLQ
        end
    end
```

Em `SIGINT` ou `SIGTERM`, o worker para de buscar eventos, conclui o envio em andamento e chama `prisma.$disconnect()`. O ambiente precisa conceder mais de 10 segundos para o encerramento.

### FDD-FLUXO-03: Retry

É falha qualquer resposta fora de `2xx`, inclusive redirecionamentos, que não são seguidos (P-04). Timeout, erro de rede e envio interrompido também são falhas.

Ao envio inicial seguem-se até 5 retentativas ([ADR-003](adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md)):

| Envios iniciados (`attempts`) | Próximo passo | Espera |
| --- | --- | --- |
| 1 | Retentativa 1 | 1 min |
| 2 | Retentativa 2 | 5 min |
| 3 | Retentativa 3 | 30 min |
| 4 | Retentativa 4 | 2 h |
| 5 | Retentativa 5 | 12 h |
| 6 | DLQ | não se aplica |

O evento volta para `PENDING`, com `nextAttemptAt = agora + espera`. `createdAt` não muda.

**Ordem (P-02):** eventos seguintes do mesmo pedido não esperam. Se `PAID` falhar e `PROCESSING` for entregue em seguida, o cliente receberá `PAID` depois. Para ordenar, ele deve usar o campo `timestamp` do corpo, que registra o momento da mudança.

### FDD-FLUXO-04: DLQ e replay

Quando o sexto envio falha, uma única transação grava a entrega, muda o evento para `FAILED` e cria a linha em `webhook_dead_letter`.

O replay (`[09:18] Diego`) também usa uma transação:

1. Busca a linha da DLQ. Se não existir, devolve `WEBHOOK_DEAD_LETTER_NOT_FOUND`.
2. Se `replayedAt` já estiver preenchido, devolve `WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED`.
3. Se o motivo for payload acima do limite, devolve `WEBHOOK_PAYLOAD_TOO_LARGE`, pois o conteúdo não muda.
4. Muda o evento para `PENDING`, com `attempts = 0` e `nextAttemptAt = agora` (P-07). A numeração em `webhook_deliveries` não recomeça: o primeiro envio após o replay é o 7 se os 6 anteriores falharam.
5. Preenche `replayedAt` e `replayedById`.

Depois do commit, registra em log quem executou o replay (`[09:36] Sofia`). Se o evento falhar de novo até o fim, uma nova linha é criada na DLQ.

### FDD-FLUXO-05: Rotação de secret

1. Se `previousSecretExpiresAt` ainda não passou, devolve `WEBHOOK_ROTATION_IN_PROGRESS` (P-14).
2. Gera uma nova secret.
3. Move a atual para `previousSecret`, com expiração em 24 horas (`[09:21] Sofia`).
4. Devolve a nova secret, uma única vez.

Sem o passo 1, uma segunda rotação descartaria a secret que o cliente talvez ainda use, contrariando as 24 horas decididas.

**Pergunta para a Sofia:** se uma secret vazar, ela continua válida até o fim da transição. Deve existir uma revogação imediata, separada da rotação?

### Modelo de dados

Quatro tabelas novas, a adicionar em [`prisma/schema.prisma`](../prisma/schema.prisma) por migration. Todas seguem o padrão de UUID em `Char(36)` (`[09:51] Larissa`).

#### `webhooks`

| Campo | Tipo | Observação |
| --- | --- | --- |
| `id` | UUID | Enviado em `X-Webhook-Id` |
| `customerId` | UUID | FK para `customers`, com índice |
| `url` | `VarChar(2048)` | Sempre `https` |
| `events` | `Json` | Lista de `OrderStatus` de interesse |
| `active` | `Boolean` | Padrão `true` |
| `secret` | `VarChar(255)` | Cifrada (P-10) |
| `previousSecret` | `VarChar(255)`, opcional | Válida até `previousSecretExpiresAt` |
| `previousSecretExpiresAt` | `DateTime`, opcional | Momento da rotação + 24h |
| `createdAt`, `updatedAt` | `DateTime` | |

#### `webhook_outbox`

| Campo | Tipo | Observação |
| --- | --- | --- |
| `id` | UUID | É o `event_id` e o `X-Event-Id` |
| `webhookId` | UUID | FK para `webhooks` (P-01) |
| `orderId` | UUID | **Sem FK**, pois `OrderService.delete` pode excluir um pedido cancelado com eventos pendentes |
| `payload` | `MediumText` | JSON já serializado |
| `status` | enum | `PENDING`, `PROCESSING`, `DELIVERED`, `FAILED` |
| `attempts` | `Int` | Envios iniciados no ciclo atual de retry, com padrão `0`. O replay zera |
| `nextAttemptAt` | `DateTime` | Padrão `now()` |
| `createdAt`, `updatedAt`, `deliveredAt` | `DateTime` | |

Índice: `(status, createdAt)`, conforme `[09:08] Diego`.

O payload é texto, e não `Json`, porque o MySQL normaliza colunas JSON e pode mudar a ordem das chaves. Como texto, os bytes assinados e enviados são os mesmos em todas as tentativas. O tipo `Text` comporta 65.535 bytes, um a menos que o limite de 64KB, daí o `MediumText`.

#### `webhook_deliveries`

Uma linha por tentativa, para atender ao histórico pedido em `[09:34] Marcos`.

| Campo | Tipo | Observação |
| --- | --- | --- |
| `id` | UUID | |
| `webhookId`, `eventId` | UUID | FKs para `webhooks` e `webhook_outbox` |
| `attempt` | `Int` | Número do envio, a partir de 1. É cumulativo e **continua após o replay** (P-07) |
| `success` | `Boolean` | |
| `responseStatus` | `Int`, opcional | Nulo em timeout ou erro de rede |
| `responseBody` | `Text`, opcional | Truncado em 2KB (P-11) |
| `errorCode` | `VarChar(64)`, opcional | Código da [matriz de erros](#matriz-de-erros-previstos) |
| `durationMs` | `Int` | |
| `createdAt` | `DateTime` | Índice `(webhookId, createdAt)` |

#### `webhook_dead_letter`

| Campo | Tipo | Observação |
| --- | --- | --- |
| `id` | UUID | Usado na rota de replay |
| `eventId`, `webhookId` | UUID | FKs para `webhook_outbox` e `webhooks` |
| `payload` | `MediumText` | Cópia do payload (`[09:18] Diego`) |
| `reason` | `VarChar(64)` | Código da falha final |
| `failedAt` | `DateTime` | |
| `replayedAt`, `replayedById` | opcionais | Quando e por quem foi reprocessado |

Todas as FKs acima usam `onDelete: Cascade` (P-09), inclusive as que apontam para `webhook_outbox` e a de `webhooks` para `customers`. Sem isso, remover um webhook com histórico falharia, e cadastrar um webhook passaria a impedir a exclusão de um customer sem pedidos, que hoje funciona.

#### Estados do evento

```mermaid
stateDiagram-v2
    [*] --> PENDING: inserido na outbox
    [*] --> FAILED: payload acima de 64KB (P-05)
    PENDING --> PROCESSING: worker reserva
    PROCESSING --> DELIVERED: resposta 2xx
    PROCESSING --> PENDING: falha com retentativa restante
    PROCESSING --> PENDING: envio interrompido (P-08)
    PROCESSING --> FAILED: retentativas esgotadas
    FAILED --> PENDING: replay por ADMIN
    DELIVERED --> [*]
```

Toda entrada em `FAILED` cria uma linha em `webhook_dead_letter` na mesma transação. A linha da outbox é mantida para que o replay a reative (P-07). Isso não polui a leitura da fila, objetivo da tabela separada (`[09:18] Diego`), porque o worker busca apenas `PENDING`, pelo índice de status.

### Parâmetros e valores padrão

Exceto pela chave de cifragem, são constantes do módulo de webhooks, e não variáveis de ambiente.

| Parâmetro | Valor padrão | Origem |
| --- | --- | --- |
| Intervalo do polling | 2 segundos | `[09:10] Larissa` |
| Eventos por lote | 20 | P-13 |
| Timeout por envio | 10 segundos | `[09:42] Diego` |
| Esperas entre tentativas | 1m, 5m, 30m, 2h e 12h | `[09:17] Larissa` |
| Tamanho máximo do payload | 64KB (65.536 bytes) | `[09:24] Larissa` |
| Validade da secret anterior | 24 horas | `[09:22] Sofia` |
| Corpo de resposta guardado | 2KB | P-11 |

## 5. Contratos públicos

### Convenções da API

- As rotas ficam sob `/api/v1`, prefixo definido em [`src/app.ts`](../src/app.ts).
- Todas exigem `Authorization: Bearer <token>`. O replay exige também role `ADMIN`.
- Requisições e respostas usam camelCase, como as rotas atuais. O **payload enviado ao cliente** usa snake_case (`[09:43] Diego`).
- Erros seguem o formato `{ "error": { "code", "message", "details" } }`.
- Toda rota pode devolver `400 VALIDATION_ERROR` e `401 UNAUTHORIZED`.

| ID | Método e rota | Origem |
| --- | --- | --- |
| FDD-CONTRATO-01 | `POST /api/v1/webhooks` | `[09:31] Marcos` |
| FDD-CONTRATO-02 | `GET /api/v1/webhooks?customerId=` | `[09:33] Bruno` |
| FDD-CONTRATO-03 | `PATCH /api/v1/webhooks/:id` | `[09:33] Bruno` |
| FDD-CONTRATO-04 | `DELETE /api/v1/webhooks/:id` | `[09:33] Bruno` |
| FDD-CONTRATO-05 | `POST /api/v1/webhooks/:id/rotate-secret` | `[09:21] Sofia` (o caminho é sugestão deste FDD) |
| FDD-CONTRATO-06 | `GET /api/v1/webhooks/:id/deliveries` | `[09:34] Marcos` |
| FDD-CONTRATO-07 | `POST /api/v1/admin/webhooks/dead-letter/:id/replay` | `[09:35] Diego` |
| FDD-CONTRATO-08 | `POST` para a URL do cliente | `[09:43] Diego`, `[09:44] Diego` |

### FDD-CONTRATO-01: Cadastrar webhook

**Requisição**

```http
POST /api/v1/webhooks HTTP/1.1
Authorization: Bearer <token>
Content-Type: application/json
```

O `customerId` vai no corpo, pois o JWT identifica o usuário, e não o customer (`[09:32] Larissa`).

```json
{
  "customerId": "6f1c1a52-3c0e-4a57-9d6e-0b8f5a2e7c11",
  "url": "https://integracao.cliente.example/webhooks/pedidos",
  "events": ["SHIPPED", "DELIVERED"]
}
```

`events` exige ao menos um `OrderStatus`. `PENDING` nunca gera evento, pois nenhuma transição em [`src/modules/orders/order.status.ts`](../src/modules/orders/order.status.ts) leva a ele.

**`201 Created`**

```json
{
  "id": "b7e0a9d4-52a1-4a0b-8f0c-3d1f6c9e2a75",
  "customerId": "6f1c1a52-3c0e-4a57-9d6e-0b8f5a2e7c11",
  "url": "https://integracao.cliente.example/webhooks/pedidos",
  "events": ["SHIPPED", "DELIVERED"],
  "active": true,
  "secret": "<64 caracteres hexadecimais>",
  "createdAt": "2026-10-05T14:00:00.000Z",
  "updatedAt": "2026-10-05T14:00:00.000Z"
}
```

A `secret` só aparece nesta resposta e na de rotação.

**Erros:** `400 WEBHOOK_INVALID_URL`, `404 WEBHOOK_CUSTOMER_NOT_FOUND`.

### FDD-CONTRATO-02: Listar webhooks de um customer

**Requisição**

```http
GET /api/v1/webhooks?customerId=6f1c1a52-3c0e-4a57-9d6e-0b8f5a2e7c11&page=1&pageSize=20 HTTP/1.1
Authorization: Bearer <token>
```

`customerId` é obrigatório. A paginação segue [`src/shared/http/response.ts`](../src/shared/http/response.ts).

**`200 OK`**

```json
{
  "data": [
    {
      "id": "b7e0a9d4-52a1-4a0b-8f0c-3d1f6c9e2a75",
      "customerId": "6f1c1a52-3c0e-4a57-9d6e-0b8f5a2e7c11",
      "url": "https://integracao.cliente.example/webhooks/pedidos",
      "events": ["SHIPPED", "DELIVERED"],
      "active": true,
      "createdAt": "2026-10-05T14:00:00.000Z",
      "updatedAt": "2026-10-05T14:00:00.000Z"
    }
  ],
  "pagination": { "page": 1, "pageSize": 20, "total": 1, "totalPages": 1 }
}
```

### FDD-CONTRATO-03: Editar webhook

**Requisição**

```http
PATCH /api/v1/webhooks/b7e0a9d4-52a1-4a0b-8f0c-3d1f6c9e2a75 HTTP/1.1
Authorization: Bearer <token>
Content-Type: application/json
```

Aceita `url`, `events` e `active`, todos opcionais. A nova URL vale também para eventos já pendentes. A nova lista de `events` vale só para as próximas mudanças de status.

```json
{ "events": ["PAID", "SHIPPED", "DELIVERED"], "active": true }
```

**`200 OK`**

```json
{
  "id": "b7e0a9d4-52a1-4a0b-8f0c-3d1f6c9e2a75",
  "customerId": "6f1c1a52-3c0e-4a57-9d6e-0b8f5a2e7c11",
  "url": "https://integracao.cliente.example/webhooks/pedidos",
  "events": ["PAID", "SHIPPED", "DELIVERED"],
  "active": true,
  "createdAt": "2026-10-05T14:00:00.000Z",
  "updatedAt": "2026-10-06T09:30:00.000Z"
}
```

**Erros:** `400 WEBHOOK_INVALID_URL`, `404 WEBHOOK_NOT_FOUND`.

### FDD-CONTRATO-04: Remover webhook

**Requisição**

```http
DELETE /api/v1/webhooks/b7e0a9d4-52a1-4a0b-8f0c-3d1f6c9e2a75 HTTP/1.1
Authorization: Bearer <token>
```

**`204 No Content`**, sem corpo. Remove também os eventos pendentes e o histórico (P-09). Para apenas pausar os envios, use `PATCH` com `"active": false`.

**Erros:** `404 WEBHOOK_NOT_FOUND`.

### FDD-CONTRATO-05: Rotacionar secret

**Requisição**

```http
POST /api/v1/webhooks/b7e0a9d4-52a1-4a0b-8f0c-3d1f6c9e2a75/rotate-secret HTTP/1.1
Authorization: Bearer <token>
```

A requisição não tem corpo.

**`200 OK`**

```json
{
  "id": "b7e0a9d4-52a1-4a0b-8f0c-3d1f6c9e2a75",
  "secret": "<64 caracteres hexadecimais>",
  "previousSecretExpiresAt": "2026-10-07T09:30:00.000Z"
}
```

**Erros:** `404 WEBHOOK_NOT_FOUND`, `409 WEBHOOK_ROTATION_IN_PROGRESS`.

### FDD-CONTRATO-06: Consultar histórico de entregas

**Requisição**

```http
GET /api/v1/webhooks/b7e0a9d4-52a1-4a0b-8f0c-3d1f6c9e2a75/deliveries?page=1&pageSize=100 HTTP/1.1
Authorization: Bearer <token>
```

Devolve as tentativas mais recentes primeiro. `pageSize` vai até 100, o que atende aos "últimos 100" pedidos em `[09:34] Marcos`.

**`200 OK`**

```json
{
  "data": [
    {
      "id": "0d9d4f3e-8a55-4f0e-9d0b-6b1f2f1d7c30",
      "eventId": "3a8f6c1e-7b2d-4e59-a1c4-95d0e7b3f826",
      "attempt": 1,
      "success": false,
      "responseStatus": 503,
      "responseBody": "Service Unavailable",
      "errorCode": "WEBHOOK_DELIVERY_HTTP_ERROR",
      "durationMs": 184,
      "payload": {
        "event_id": "3a8f6c1e-7b2d-4e59-a1c4-95d0e7b3f826",
        "event_type": "order.status_changed",
        "timestamp": "2026-10-06T10:15:00.000Z",
        "order_id": "c2b7e8f0-1d34-4c6a-8e92-7f5a3b9d0e14",
        "order_number": "ORD-000042",
        "customer_id": "6f1c1a52-3c0e-4a57-9d6e-0b8f5a2e7c11",
        "from_status": "PROCESSING",
        "to_status": "SHIPPED",
        "total_cents": 15990
      },
      "createdAt": "2026-10-06T10:15:01.200Z"
    }
  ],
  "pagination": { "page": 1, "pageSize": 100, "total": 1, "totalPages": 1 }
}
```

**Erros:** `404 WEBHOOK_NOT_FOUND`.

### FDD-CONTRATO-07: Reprocessar evento da DLQ

**Requisição**

```http
POST /api/v1/admin/webhooks/dead-letter/e41b7d92-6c08-4f3a-b5d7-28a9c0f61e53/replay HTTP/1.1
Authorization: Bearer <token>
```

A requisição não tem corpo. Exige role `ADMIN` (`[09:36] Larissa`).

**`202 Accepted`**: o evento voltou para a fila, mas ainda não foi enviado.

```json
{
  "deadLetterId": "e41b7d92-6c08-4f3a-b5d7-28a9c0f61e53",
  "eventId": "3a8f6c1e-7b2d-4e59-a1c4-95d0e7b3f826",
  "status": "PENDING",
  "replayedAt": "2026-10-07T08:00:00.000Z"
}
```

**Erros:** `403 FORBIDDEN`, `404 WEBHOOK_DEAD_LETTER_NOT_FOUND`, `409 WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED`, `422 WEBHOOK_PAYLOAD_TOO_LARGE`.

A reunião não previu uma rota para listar a DLQ. Nesta fase, o `id` vem do log `webhook_dead_lettered` ou de consulta ao banco.

### FDD-CONTRATO-08: Requisição enviada ao cliente

```http
POST /webhooks/pedidos HTTP/1.1
Host: integracao.cliente.example
Content-Type: application/json
X-Event-Id: 3a8f6c1e-7b2d-4e59-a1c4-95d0e7b3f826
X-Webhook-Id: b7e0a9d4-52a1-4a0b-8f0c-3d1f6c9e2a75
X-Timestamp: 2026-10-06T10:15:01.016Z
X-Signature: sha256=<hmac em hexadecimal>
```

```json
{
  "event_id": "3a8f6c1e-7b2d-4e59-a1c4-95d0e7b3f826",
  "event_type": "order.status_changed",
  "timestamp": "2026-10-06T10:15:00.000Z",
  "order_id": "c2b7e8f0-1d34-4c6a-8e92-7f5a3b9d0e14",
  "order_number": "ORD-000042",
  "customer_id": "6f1c1a52-3c0e-4a57-9d6e-0b8f5a2e7c11",
  "from_status": "PROCESSING",
  "to_status": "SHIPPED",
  "total_cents": 15990
}
```

**Resposta esperada do cliente:** qualquer `2xx`, com ou sem corpo.

```http
HTTP/1.1 200 OK
```

| Header | Semântica | Origem |
| --- | --- | --- |
| `X-Event-Id` | Igual ao `event_id` do corpo e constante em todas as tentativas | `[09:25] Diego` |
| `X-Webhook-Id` | Cadastro que originou o envio | `[09:44] Sofia` |
| `X-Timestamp` | Momento deste envio, que muda a cada tentativa. **Não é coberto pela assinatura** | `[09:44] Diego` |
| `X-Signature` | HMAC-SHA256 do corpo, com a secret do webhook | `[09:20] Sofia` |

**O que o cliente deve fazer:**

- Responder `2xx` em até 10 segundos. O corpo da resposta não altera o resultado.
- Calcular o HMAC sobre os **bytes recebidos**, antes de interpretar o JSON, e comparar em tempo constante.
- Aceitar a requisição se **qualquer** assinatura do header for válida. Durante a rotação (P-03), o formato é `X-Signature: sha256=<nova>,sha256=<anterior>`.
- Ignorar eventos já processados, usando o `event_id` do corpo, que é assinado. O header `X-Event-Id` tem o mesmo valor, mas não é assinado.
- Não confiar no `X-Timestamp` como prova contra replay. A assinatura cobre só o corpo (`[09:22] Sofia`), então um terceiro pode reenviar uma requisição com outro valor nesse header. O tema está em aberto no [RFC](RFC.md#questões-em-aberto) (RFC-QA-06).

Dois webhooks do mesmo customer recebem identificadores diferentes para a mesma mudança (P-01).

## 6. Erros, exceções e fallback

### Matriz de erros previstos

#### Respostas da API

| Código | HTTP | Quando ocorre |
| --- | --- | --- |
| `WEBHOOK_NOT_FOUND` | 404 | O webhook não existe |
| `WEBHOOK_CUSTOMER_NOT_FOUND` | 404 | O `customerId` do cadastro não existe |
| `WEBHOOK_INVALID_URL` | 400 | A URL não usa `https` (P-06) |
| `WEBHOOK_DEAD_LETTER_NOT_FOUND` | 404 | O registro da DLQ não existe |
| `WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED` | 409 | O registro já foi reprocessado |
| `WEBHOOK_ROTATION_IN_PROGRESS` | 409 | A secret anterior ainda está no período de 24 horas (P-14) |
| `WEBHOOK_PAYLOAD_TOO_LARGE` | 422 | Tentativa de replay de um payload acima de 64KB |

#### Falhas registradas pelo worker

Aparecem em `webhook_deliveries`, na DLQ e nos logs, e não como resposta HTTP. `WEBHOOK_PAYLOAD_TOO_LARGE` também é usado como motivo na DLQ.

| Código | Quando ocorre | Tratamento |
| --- | --- | --- |
| `WEBHOOK_DELIVERY_TIMEOUT` | Sem resposta em 10 segundos | Retry |
| `WEBHOOK_DELIVERY_HTTP_ERROR` | Resposta fora de `2xx` | Retry |
| `WEBHOOK_DELIVERY_NETWORK_ERROR` | Falha de DNS, conexão ou TLS | Retry |
| `WEBHOOK_DELIVERY_INTERRUPTED` | O worker caiu ou não gravou o resultado do envio (P-08) | Retry |
| `WEBHOOK_SECRET_REQUIRED` | Secret ausente ou impossível de decifrar | Retry, com log de erro |

`WEBHOOK_NOT_FOUND`, `WEBHOOK_INVALID_URL` e `WEBHOOK_SECRET_REQUIRED` foram citados em `[09:28] Bruno`; os demais seguem o mesmo prefixo. Como a secret é gerada por nós, `WEBHOOK_SECRET_REQUIRED` só faz sentido como falha interna.

### Estratégias de resiliência

| ID | Estratégia | Definição |
| --- | --- | --- |
| FDD-RES-01 | Timeout | 10 segundos por envio (`[09:42] Diego`). O resultado depende do status recebido nesse prazo. A leitura do corpo para em 2KB (P-11) ou no fim do prazo, sem mudar o resultado |
| FDD-RES-02 | Retry e backoff | 1m, 5m, 30m, 2h e 12h (`[09:17] Larissa`) |
| FDD-RES-03 | Fallback | DLQ com replay manual (`[09:18] Diego`) |
| FDD-RES-04 | Isolamento de processo | A queda da API não interrompe o worker, e vice-versa (`[09:11] Diego`) |
| FDD-RES-05 | Recuperação após interrupção | Eventos em `PROCESSING` são tratados como falha no começo de cada ciclo (P-08) |
| FDD-RES-06 | Isolamento de falhas no ciclo | Erro em um evento é registrado e não encerra o worker. Se o resultado não foi gravado, o próximo ciclo recupera o evento |

A recuperação após interrupção pode repetir um envio já recebido pelo cliente, o que é coerente com a garantia at-least-once.

A reunião não discutiu circuit breaker. A FDD-Q-01 trata do problema que ele resolveria.

### Política de fallback

- **Cliente indisponível:** o evento segue as retentativas e, depois, vai para a DLQ. Não há canal alternativo, pois o e-mail ficou fora desta fase (`[09:37] Larissa`).
- **Evento na DLQ:** só volta a ser enviado por replay manual (`[09:18] Diego`).
- **Worker parado:** os eventos se acumulam na outbox e são enviados quando ele volta.
- **Falha ao gravar na outbox:** não há fallback. A mudança de status é desfeita (`[09:40] Bruno`).

### Invariantes

| ID | Invariante | Origem |
| --- | --- | --- |
| FDD-INV-01 | Toda mudança de status commitada grava, na mesma transação, um evento para cada webhook ativo e interessado. Nenhum evento é gravado sem a mudança | `[09:06] Diego` |
| FDD-INV-02 | O payload e o `event_id` não mudam depois da inserção | `[09:52] Larissa`, `[09:25] Diego` |
| FDD-INV-03 | Nenhuma chamada HTTP ocorre dentro da transação do pedido | `[09:04] Bruno` |
| FDD-INV-04 | Todo evento em `FAILED` tem registro na DLQ | `[09:18] Diego` |
| FDD-INV-05 | Um webhook tem no máximo duas secrets válidas ao mesmo tempo | `[09:21] Sofia` |

## 7. Observabilidade

O projeto tem Pino, mas nenhuma stack de métricas ou tracing. A reunião decidiu não adicionar nada novo para logs (`[09:29] Bruno`), e a P-12 estende esse critério a métricas e tracing.

### Logs

O worker usa `logger.child({ component: 'webhook-worker' })` para se diferenciar da API.

| Evento | Nível | Campos |
| --- | --- | --- |
| `webhook_event_published` | info | `eventId`, `webhookId`, `orderId`, `toStatus` |
| `webhook_delivery_succeeded` | info | `eventId`, `webhookId`, `attempt`, `responseStatus`, `durationMs`, `lagMs` |
| `webhook_delivery_failed` | warn | os mesmos, com `errorCode` e `nextAttemptAt` |
| `webhook_dead_lettered` | error | `eventId`, `webhookId`, `deadLetterId`, `reason` |
| `webhook_dead_letter_replayed` | info | `deadLetterId`, `eventId`, `userId` |
| `webhook_created`, `webhook_deleted` | info | `webhookId`, `customerId`, `userId` |
| `webhook_updated` | info | `webhookId`, `customerId`, `userId`, `changedFields` (só os nomes) |
| `webhook_secret_rotated` | info | `webhookId`, `customerId`, `userId` |
| `webhook_worker_cycle` | debug | `fetched`, `dueCount`, `oldestDueAgeMs` |

`webhook_event_published` é emitido dentro da transação e pode aparecer mesmo que ela sofra rollback. A outbox é a fonte da verdade. Secrets, assinaturas e payloads **nunca** vão para os logs.

### Métricas

| Métrica | Fonte | O que indica |
| --- | --- | --- |
| Latência até o primeiro envio | `lagMs` com `attempt = 1` | Cumprimento da meta de 10 segundos |
| Taxa de sucesso por webhook | Logs de entrega | Cliente com problema |
| Duração das chamadas | `durationMs` | Cliente lento |
| Eventos vencidos e espera do mais antigo | `dueCount` e `oldestDueAgeMs` | Worker sobrecarregado |
| Tempo desde o último ciclo | Ausência de `webhook_worker_cycle` | Worker parado |
| Entradas na DLQ | `webhook_dead_lettered` | Falhas permanentes |
| Envios por webhook por minuto | Logs de entrega | Insumo para decidir sobre limite de envios (`[09:39] Larissa`) |

**`lagMs`** é o tempo entre o `createdAt` da outbox e o início do envio. Só `attempt = 1` entra na métrica de latência. Como a numeração não recomeça no replay, reenvios manuais não a distorcem.

**Evento vencido** é o que está em `PENDING`, com `nextAttemptAt` no passado e webhook ativo. A espera é contada a partir de `nextAttemptAt`. Eventos aguardando retentativa ou de webhooks inativos ficam de fora, pois podem esperar horas com o worker saudável.

`webhook_worker_cycle` precisa de nível `debug`. Para usar suas métricas em produção com `LOG_LEVEL=info`, emita-o como `info` uma vez por minuto.

### Tracing

O `eventId` é a chave de correlação: aparece na outbox, nas entregas, na DLQ, nos logs e no `X-Event-Id` recebido pelo cliente. O `orderId` liga o evento ao histórico do pedido.

O `requestId` criado em [`src/middlewares/request-logger.middleware.ts`](../src/middlewares/request-logger.middleware.ts) não chega ao `OrderService`. Propagá-lo até a outbox exigiria mudar a assinatura de `changeStatus` e fica fora desta fase.

Não há spans do OpenTelemetry nesta fase. Os logs cumprem esse papel, com uma etapa equivalente a cada span:

| Etapa | Log correspondente | Duração |
| --- | --- | --- |
| Publicação do evento | `webhook_event_published` | Não medida |
| Envio ao cliente | `webhook_delivery_succeeded` ou `webhook_delivery_failed` | `durationMs` |
| Replay | `webhook_dead_letter_replayed` | Não medida |

**Amostragem:** nenhuma. Todo envio é registrado, pois cada um pode ser alvo de investigação.

### Alertas e painel mínimo

Os limites são sugestões iniciais e fazem parte da P-12.

| ID | Alerta | Condição | O que indica |
| --- | --- | --- | --- |
| FDD-ALERTA-01 | Worker parado | `webhook_worker_cycle` ausente por 5 minutos | Envios interrompidos |
| FDD-ALERTA-02 | Fila atrasada | `oldestDueAgeMs` acima de 10 segundos | Meta de latência em risco (`[09:02] Marcos`) |
| FDD-ALERTA-03 | Falha definitiva | Qualquer `webhook_dead_lettered` | Cliente precisa de atenção |

O painel mínimo mostra a latência do primeiro envio, a taxa de sucesso por webhook, os eventos vencidos e as entradas na DLQ. É um painel operacional interno, diferente do painel para clientes, que está fora do escopo.

## 8. Dependências e compatibilidade

| Componente | Versão mínima | Observações |
| --- | --- | --- |
| Node.js | 20 | Exigida em `package.json`. Fornece `fetch` e `node:crypto` |
| MySQL | 8.0 | Versão do [`docker-compose.yml`](../docker-compose.yml) |
| Prisma | 5.22.0 | Já instalado |
| Zod | 3.23.8 | Já instalado |
| Pino | 9.5.0 | Já instalado |
| uuid | 11.0.3 | Já instalado |

As versões das bibliotecas são as fixadas hoje no projeto, e não um mínimo testado.

### Garantias e cuidados

- **Bibliotecas:** nenhuma nova. O envio usa o `fetch` nativo, a assinatura usa `node:crypto` e os identificadores usam `uuid`, já instalado. O projeto exige Node 20 ou superior.
- **Banco:** a migration só cria tabelas e não altera dados existentes.
- **API:** nenhuma rota atual muda de contrato.
- **Build:** `tsconfig.build.json` já inclui `src/**/*.ts`, então `src/worker.ts` (a criar) será compilado para `dist/worker.js`.
- **Ordem de deploy:** variável `WEBHOOK_SECRET_ENCRYPTION_KEY`, migration, API e worker. Sem a variável, `env.ts` encerra o processo, e **a API inteira não sobe**. Entre a API e o worker, os eventos apenas se acumulam.
- **Instância única:** o deploy do worker não deve sobrepor duas instâncias. A segunda devolveria para a fila os eventos que a primeira está enviando.
- **Equipe:** a revisão de segurança da Sofia precisa de pelo menos dois dias úteis antes do deploy (`[09:46] Sofia`).

## 9. Critérios de aceite técnicos

| ID | Critério |
| --- | --- |
| FDD-CA-01 | Com um webhook interessado, `changeStatus` cria uma linha `PENDING` na outbox |
| FDD-CA-02 | Sem webhook interessado, nenhuma linha é criada |
| FDD-CA-03 | Se a inserção na outbox falhar, status, estoque e histórico não mudam |
| FDD-CA-04 | Se a mudança de status falhar, como em estoque insuficiente, nenhum evento é criado |
| FDD-CA-05 | Com o worker ocioso, o primeiro envio começa em menos de 10 segundos |
| FDD-CA-06 | Uma resposta em mais de 10 segundos conta como falha |
| FDD-CA-07 | As esperas são 1m, 5m, 30m, 2h e 12h, e o sexto envio com falha leva à DLQ |
| FDD-CA-08 | Todas as tentativas têm o mesmo corpo e o mesmo `X-Event-Id` |
| FDD-CA-09 | A assinatura confere com o HMAC calculado de forma independente sobre o corpo recebido |
| FDD-CA-10 | Após a rotação, as duas secrets validam por 24 horas; depois, só a nova |
| FDD-CA-11 | O replay devolve `403` para `OPERATOR` e, para `ADMIN`, registra o usuário |
| FDD-CA-12 | URL com `http` devolve `400 WEBHOOK_INVALID_URL` |
| FDD-CA-13 | A secret não aparece em listagens, edições ou logs. O teste captura a saída do logger durante cadastro, edição, rotação e envio |
| FDD-CA-14 | Um payload acima de 64KB vai para a DLQ, e o status do pedido muda normalmente |
| FDD-CA-15 | Os testes existentes em [`tests/orders.test.ts`](../tests/orders.test.ts) continuam passando |
| FDD-CA-16 | Uma nova rotação dentro das 24 horas devolve `409`, e as duas secrets vigentes continuam válidas |
| FDD-CA-17 | Se o worker cair durante o envio ou não gravar o resultado, o evento volta para retry no ciclo seguinte, com a tentativa contada |
| FDD-CA-18 | Uma resposta muito maior que 2KB não aumenta o uso de memória na mesma proporção, e só 2KB são guardados |
| FDD-CA-19 | Após um replay, a numeração dos envios continua, e a métrica de latência não muda |

Os testes usam Vitest com banco real, como os atuais. O processador deve receber a função de envio e o relógio como parâmetros, para que os testes simulem respostas e esperas sem rede nem pausas reais. [`tests/setup.ts`](../tests/setup.ts) precisa limpar as novas tabelas.

## 10. Riscos e mitigação

Probabilidade, impacto e contingência são avaliações deste documento.

| ID | Risco | Probabilidade | Impacto | Mitigação | Plano de contingência |
| --- | --- | --- | --- | --- | --- |
| FDD-RISCO-01 | Defeito em `publishWebhookEvent` impede mudanças de status | Baixa | Alto | Função pequena, sem rede, coberta por FDD-CA-01 a 04 | Suspender o deploy ou reverter a versão. Os pedidos voltam ao fluxo anterior |
| FDD-RISCO-02 | Cliente lento ou fora do ar atrasa os demais. Um lote de 20 pode levar 200 segundos, e os eventos em retry, por serem mais antigos, passam na frente. Com 100 vencidos, o bloqueio chega a cerca de 17 minutos | Média | Alto | Acompanhar `oldestDueAgeMs`. A solução depende da resposta à FDD-Q-01 | Desativar o webhook do cliente lento, o que retém seus eventos |
| FDD-RISCO-03 | Worker parado sem ninguém perceber | Média | Alto | Alerta FDD-ALERTA-01. Um worker parado não emite métricas, então a ausência do log é o sinal | Reiniciar o worker. Os eventos acumulados são enviados |
| FDD-RISCO-04 | Vazamento de secret | Baixa | Alto | Secret por endpoint, rotação, cifragem e ocultação nos logs | Rotacionar a secret. A revogação imediata depende da Sofia |
| FDD-RISCO-05 | Usuário autenticado age sobre webhooks de outro customer. Além de alterar o cadastro, ele pode rotacionar a secret, **recebê-la na resposta** e forjar notificações; trocar a URL e desviar dados de pedidos; e ler payloads no histórico | Média | Alto | A reunião aceitou qualquer role autenticada por enquanto (`[09:37] Sofia`), mas sem discutir esses efeitos. Registrar `userId` nas alterações ajuda a investigar, não a impedir. **A Sofia deve confirmar se o risco é aceitável no lançamento** | Desativar o webhook, rotacionar a secret e investigar pelo `userId` |
| FDD-RISCO-06 | Requisição reenviada por terceiro com `X-Timestamp` alterado | Baixa | Médio | Deduplicação por `event_id`, que faz parte do corpo assinado. Assinar o timestamp continua em aberto no RFC | Orientar o cliente a rejeitar `event_id` repetido |
| FDD-RISCO-07 | URL cadastrada aponta para a rede interna. Como o histórico guarda até 2KB da resposta (P-11), quem cadastra a URL poderia **ler respostas de serviços internos** | Baixa | Alto | Não foi discutido na reunião. A exigência de `https` e a recusa de redirecionamentos reduzem o risco, mas não o eliminam. **A Sofia deve decidir** se bloqueamos endereços internos e se o corpo da resposta deve ser guardado | Desativar o webhook e apagar as respostas guardadas |
| FDD-RISCO-08 | Crescimento contínuo da outbox e das entregas | Alta | Médio | Índices desde o início. O arquivamento é trabalho futuro (`[09:08] Diego`) | Apagar entregas antigas, com aprovação do time |
| FDD-RISCO-09 | Vazamento ou perda da chave de cifragem (P-10) expõe ou inutiliza todas as secrets | Baixa | Alto | Não há procedimento de troca definido. **A Sofia deve definir** como guardar a chave e como cifrar de novo as secrets existentes | Gerar nova chave e nova secret para todos os webhooks, com aviso aos clientes |
| FDD-RISCO-10 | Requisições simultâneas geram a mesma transição duas vezes, com eventos que o cliente não consegue deduplicar | Baixa | Alto | Problema já existente em `changeStatus`. Depende da resposta à FDD-Q-02 | Corrigir o pedido e o estoque manualmente e avisar o cliente |

## 11. Integração com o sistema existente

### Arquivos existentes

| ID | Arquivo | Mudança |
| --- | --- | --- |
| FDD-INT-01 | [`src/modules/orders/order.service.ts`](../src/modules/orders/order.service.ts) | `changeStatus` chama `publishWebhookEvent` com o `tx` atual, após gravar o histórico. O construtor não muda (`[09:41] Diego`) |
| FDD-INT-02 | [`prisma/schema.prisma`](../prisma/schema.prisma) | Quatro models, um enum e a relação inversa em `Customer` |
| FDD-INT-03 | [`src/shared/errors/http-errors.ts`](../src/shared/errors/http-errors.ts) | Sem alteração. As classes do módulo estendem as bases, como descrito abaixo |
| FDD-INT-04 | [`src/middlewares/error.middleware.ts`](../src/middlewares/error.middleware.ts) | Sem alteração. Já converte qualquer `AppError` (`[09:29] Bruno`) |
| FDD-INT-05 | [`src/middlewares/auth.middleware.ts`](../src/middlewares/auth.middleware.ts) | Sem alteração. `authenticate` em todas as rotas e `requireRole('ADMIN')` no replay |
| FDD-INT-06 | [`src/app.ts`](../src/app.ts) | `buildControllers` monta repository, service e controller de webhooks |
| FDD-INT-07 | [`src/routes/index.ts`](../src/routes/index.ts) | Registra `/webhooks` e `/admin/webhooks` e inclui o controller no tipo `Controllers` |
| FDD-INT-08 | [`src/shared/logger/index.ts`](../src/shared/logger/index.ts) | Acrescenta `secret`, `previousSecret`, `*.secret` e `*.previousSecret` a `redactPaths`. O padrão com `*` cobre um único nível, então o módulo também **nunca registra o objeto webhook inteiro**, apenas os campos da tabela de logs |
| FDD-INT-09 | [`src/config/env.ts`](../src/config/env.ts) e [`.env.example`](../.env.example) | Acrescenta `WEBHOOK_SECRET_ENCRYPTION_KEY` (P-10), também necessária no ambiente de testes. O worker precisará ainda de `JWT_SECRET`, exigido na carga do arquivo |
| FDD-INT-10 | [`src/config/database.ts`](../src/config/database.ts) | Sem alteração. O worker importa o `prisma`, que é uma instância própria em outro processo (`[09:30] Bruno`) |
| FDD-INT-11 | [`package.json`](../package.json) | Scripts `worker` (`[09:11] Larissa`) e `worker:dev` |

### Arquivos novos (a criar)

```text
src/worker.ts                              entrypoint, no modelo de src/server.ts
src/modules/webhooks/
├── webhook.controller.ts
├── webhook.service.ts
├── webhook.repository.ts
├── webhook.routes.ts                      rotas de configuração e de admin
├── webhook.schemas.ts
├── webhook.errors.ts                      classes com prefixo WEBHOOK_
├── webhook.publisher.ts                   publishWebhookEvent
├── webhook.processor.ts                   ciclo, envio, retry e DLQ
└── webhook.signature.ts                   HMAC, geração e cifragem de secrets
```

### Classes de erro

`NotFoundError` e `ValidationError` têm códigos fixos, então não servem para os códigos `WEBHOOK_*`. As classes novas estendem bases que aceitam código, como já faz `InsufficientStockError`:

```ts
export class WebhookNotFoundError extends AppError {
  constructor() {
    super('Webhook not found', 404, 'WEBHOOK_NOT_FOUND');
  }
}

export class WebhookInvalidUrlError extends BadRequestError {
  constructor() {
    super('Webhook URL must use https', 'WEBHOOK_INVALID_URL');
  }
}
```

### Chave de cifragem e formato da secret

Detalhes da P-10, pendentes da validação da Sofia:

- **Variável:** `WEBHOOK_SECRET_ENCRYPTION_KEY`, com 32 bytes em base64, validada em `env.ts`.
- **Valor na coluna:** `v1:<iv>:<tag>:<texto cifrado>`, com as três partes em base64 e um IV novo a cada gravação. Cabe em `VarChar(255)`.
- **Prefixo `v1`:** identifica a chave usada e deixa espaço para uma troca futura (FDD-RISCO-09).

### Scripts do worker

Seguem o par `dev` e `start` já existente:

```json
{
  "worker:dev": "tsx watch --env-file=.env src/worker.ts",
  "worker": "node --env-file=.env dist/worker.js"
}
```

### Validação da URL

O schema Zod verifica se `url` é uma URL válida, e o service verifica o `https` (P-06). A divisão é necessária porque [`src/middlewares/validate.middleware.ts`](../src/middlewares/validate.middleware.ts) converte toda falha de schema em `VALIDATION_ERROR`. **Esse ponto difere da fala da Sofia, que previa a regra no Zod (`[09:23] Sofia`).** Se o time preferir seguir a fala, o código devolvido será `VALIDATION_ERROR`.

### Rotas de admin

A ordem dos middlewares repete a de [`src/modules/users/user.routes.ts`](../src/modules/users/user.routes.ts): `authenticate`, `requireRole('ADMIN')`, `validate` e controller.
