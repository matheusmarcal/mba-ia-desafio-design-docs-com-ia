# ADR-002: Worker em processo separado com polling de 2 segundos

**Data:** 2026-12-24 (registro). A data da reunião não consta na transcrição.  
**ADRs relacionados:** [ADR-001](ADR-001-outbox-no-mysql.md), [ADR-003](ADR-003-retry-com-backoff-exponencial-e-dlq.md)

## Status

Aceito. Decidido na reunião técnica (`[09:10] Larissa`) e confirmado no resumo final (`[09:48] Larissa`).

**Participantes da decisão:** Larissa, Diego, Bruno e Marcos.

## Contexto

Os eventos gravados na outbox ([ADR-001](ADR-001-outbox-no-mysql.md)) precisam ser lidos e enviados por HTTP. Para os clientes, qualquer atraso abaixo de 10 segundos já conta como tempo real (`[09:02] Marcos`).

A aplicação tem um único entrypoint, [`src/server.ts`](../../src/server.ts), que sobe a API e trata `SIGINT` e `SIGTERM`. O banco é MySQL, que não tem um mecanismo nativo de aviso a processos externos como o `NOTIFY/LISTEN` do Postgres (`[09:09] Diego`).

## Decisão

Criar um worker que consulta a outbox **a cada 2 segundos** e roda em **processo separado** da API.

- **Ciclo:** buscar um lote pequeno dos eventos pendentes mais antigos, processar e marcar o resultado (`[09:08] Diego`, `[09:09] Diego`).
- **Entrypoint:** novo arquivo `src/worker.ts` (a criar), iniciado por `npm run worker` (`[09:11] Larissa`).
- **Lógica de processamento:** fica no módulo de webhooks, em `webhook.worker.ts` ou `webhook.processor.ts`, a criar (`[09:28] Bruno`).
- **Banco:** mesma `DATABASE_URL`, com instância própria de `PrismaClient` (`[09:30] Bruno`). A função `createPrismaClient`, em [`src/config/database.ts`](../../src/config/database.ts), já permite isso.
- **Concorrência:** um único worker, que processa em ordem de `created_at` (`[09:12] Diego`).

**Limitação conhecida:** não há garantia de ordenação global. A ordem vale apenas por `order_id` e enquanto houver um único worker (`[09:13] Larissa`).

## Alternativas Consideradas

### Trigger no banco

Seria mais reativo que o polling. Foi descartado porque um trigger do MySQL só executa SQL. Avisar o worker exigiria improvisos, como escrever em arquivo ou chamar um endpoint (`[09:09] Diego`).

### Worker dentro do processo da API

Evitaria um segundo processo para operar. Foi descartado porque um reinício da API derrubaria também o worker (`[09:11] Diego`).

### Vários workers em paralelo

Aumentaria a vazão, mas perderia a garantia de ordem. Foi adiado: se for preciso escalar, as opções citadas são particionar por `order_id` ou usar lock pessimista (`[09:12] Diego`, `[09:13] Diego`).

## Consequências

### Positivas

- O polling acrescenta até cerca de 2 segundos de espera, dentro do limite de 10 segundos.
- API e worker reiniciam de forma independente.
- A solução usa a mesma stack e o mesmo banco.

### Negativas

- Há consultas ao banco a cada 2 segundos, mesmo sem eventos.
- A carga da configuração, em [`src/config/env.ts`](../../src/config/env.ts), exige `JWT_SECRET` também no worker, que não usa essa variável.
- Surge um segundo processo para implantar, monitorar e encerrar corretamente.
- O worker único limita a vazão e é um ponto único de falha: parado, os eventos se acumulam na outbox, mas não se perdem.
- Se os envios forem sequenciais, como propõe o [FDD](../FDD.md#propostas-pendentes-de-validação) (P-13), clientes lentos atrasam os demais, pois cada chamada pode levar até 10 segundos (`[09:42] Diego`). Nesse cenário, a meta de latência pode não ser cumprida.

### Trade-off

Aceitamos latência de até um ciclo e vazão limitada em troca de simplicidade operacional e ordem por pedido.

## Referências

- [Transcrição da reunião](../../TRANSCRICAO.md)
- [`src/server.ts`](../../src/server.ts)
- [`src/config/database.ts`](../../src/config/database.ts)
- [`src/config/env.ts`](../../src/config/env.ts)
- Lacunas desta decisão tratadas no [FDD](../FDD.md#propostas-pendentes-de-validação): P-02, P-08 e P-13
