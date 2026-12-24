# ADR-006: Reuso dos padrões existentes do projeto

**Data:** 2026-12-24 (registro). A data da reunião não consta na transcrição.  
**ADRs relacionados:** [ADR-002](ADR-002-worker-em-processo-separado-com-polling.md), [ADR-004](ADR-004-hmac-sha256-com-secret-por-endpoint.md)

## Status

Aceito. Decidido na reunião técnica (`[09:30] Larissa`) e confirmado no resumo final (`[09:48] Larissa`).

**Participantes da decisão:** Larissa, Bruno, Diego e Sofia.

## Contexto

A codebase tem convenções consistentes, e a feature adiciona um domínio novo e um segundo processo. Sem uma decisão explícita, o módulo de webhooks poderia introduzir estrutura, erros ou logs próprios.

| Padrão | Onde está |
| --- | --- |
| Módulo com controller, service, repository, routes e schemas | [`src/modules/orders/`](../../src/modules/orders/), [`src/modules/customers/`](../../src/modules/customers/) |
| Montagem das dependências e das rotas | [`src/app.ts`](../../src/app.ts), [`src/routes/index.ts`](../../src/routes/index.ts) |
| `AppError` e classes específicas com código em maiúsculas | [`src/shared/errors/http-errors.ts`](../../src/shared/errors/http-errors.ts) |
| Tratamento centralizado de `AppError`, Zod e Prisma | [`src/middlewares/error.middleware.ts`](../../src/middlewares/error.middleware.ts) |
| Validação de entrada com schemas Zod | [`src/middlewares/validate.middleware.ts`](../../src/middlewares/validate.middleware.ts) |
| `authenticate` e `requireRole` | [`src/middlewares/auth.middleware.ts`](../../src/middlewares/auth.middleware.ts) |
| Logger Pino | [`src/shared/logger/index.ts`](../../src/shared/logger/index.ts) |

## Decisão

Implementar webhooks como **um módulo igual aos outros**, com reuso máximo do que já existe (`[09:30] Larissa`).

- **Estrutura:** `src/modules/webhooks/` (a criar), com controller, service, repository, routes e schemas (`[09:27] Bruno`).
- **Erros:** classes baseadas em `AppError`, com prefixo `WEBHOOK_` em todos os códigos do módulo, como `WEBHOOK_NOT_FOUND` (`[09:28] Bruno`, `[09:29] Larissa`).
- **Tratamento de erros:** o middleware atual, sem alteração (`[09:29] Bruno`).
- **Logs:** Pino, sem biblioteca nova (`[09:29] Bruno`).
- **Autorização:** `requireRole('ADMIN')` no replay da DLQ (`[09:36] Larissa`), como já é feito em [`src/modules/users/user.routes.ts`](../../src/modules/users/user.routes.ts). O CRUD de configuração aceita qualquer role autenticada, por enquanto (`[09:37] Sofia`).

## Alternativas Consideradas

### Compartilhar a instância de `PrismaClient` entre API e worker

Foi levantada como dúvida e descartada: o client é por processo. O worker reusa a configuração e a `DATABASE_URL`, mas cria sua própria instância (`[09:29] Diego`, `[09:30] Bruno`).

### Módulo com estrutura e bibliotecas próprias

Alternativa plausível, não debatida na reunião. Daria liberdade para adotar ferramentas específicas de mensageria, mas criaria um segundo conjunto de convenções para um time pequeno manter.

## Consequências

### Positivas

- Quem já conhece os módulos atuais consegue navegar e revisar o novo.
- As respostas de erro mantêm o formato `{ error: { code, message, details } }`.
- Nenhuma dependência nova é necessária para erros, logs ou validação.

### Negativas

- As convenções foram feitas para requisições HTTP. O error middleware não atua no worker, que precisa tratar e registrar suas próprias falhas.
- `NotFoundError` e `ValidationError` têm códigos fixos (`NOT_FOUND` e `VALIDATION_ERROR`). Para usar o prefixo `WEBHOOK_`, o módulo precisa de classes próprias.
- O logger identifica todo registro como `order-management-api`. Sem um campo adicional, os logs da API e do worker se confundem.
- O JWT traz `id`, `email` e `role`, mas nenhum vínculo com um customer. Com o CRUD aberto a qualquer role, um usuário autenticado pode gerenciar webhooks de qualquer customer. O endurecimento ficou para depois (`[09:37] Sofia`).

### Trade-off

Aceitamos adaptar o worker e os erros a convenções pensadas para a API em troca de consistência e menor custo de manutenção.

## Referências

- [Transcrição da reunião](../../TRANSCRICAO.md)
- [`src/shared/errors/http-errors.ts`](../../src/shared/errors/http-errors.ts)
- [`src/middlewares/error.middleware.ts`](../../src/middlewares/error.middleware.ts)
- [`src/middlewares/auth.middleware.ts`](../../src/middlewares/auth.middleware.ts)
- [`src/shared/logger/index.ts`](../../src/shared/logger/index.ts)
- Lacunas desta decisão tratadas no [FDD](../FDD.md#propostas-pendentes-de-validação): P-06
