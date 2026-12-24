# ADR-004: Autenticação HMAC-SHA256 com secret por endpoint

**Data:** 2026-12-24 (registro). A data da reunião não consta na transcrição.  
**ADRs relacionados:** [ADR-005](ADR-005-entrega-at-least-once-com-x-event-id.md), [ADR-006](ADR-006-reuso-dos-padroes-existentes-do-projeto.md)

## Status

Aceito. Decidido na reunião técnica (`[09:22] Sofia`) e confirmado no resumo final (`[09:48] Larissa`). O código de HMAC e de geração de secret passará por revisão de segurança da Sofia antes do deploy (`[09:46] Sofia`).

**Participantes da decisão:** Sofia, Larissa, Diego e Bruno.

## Contexto

Os webhooks enviam dados de pedidos para endpoints fora da nossa infraestrutura. O cliente precisa validar que a requisição veio de nós e que o payload não foi adulterado (`[09:19] Sofia`).

Vazamentos de secret são um risco concreto: um cliente já expôs a sua em log de aplicação (`[09:22] Diego`).

A autenticação existente, em [`src/middlewares/auth.middleware.ts`](../../src/middlewares/auth.middleware.ts), valida JWT em requisições que **chegam** à API. Não há mecanismo para assinar requisições que **saem** dela.

## Decisão

Assinar o corpo de cada requisição com **HMAC-SHA256**, usando uma **secret exclusiva de cada endpoint de webhook**, e enviar a assinatura no header `X-Signature` (`[09:20] Sofia`, `[09:21] Sofia`, `[09:44] Diego`).

- **Geração:** a secret é criada por nós e devolvida na criação do webhook (`[09:31] Marcos`).
- **Rotação:** o cliente pode pedir uma nova secret pela API. A anterior continua válida por 24 horas e depois expira (`[09:21] Sofia`).

## Alternativas Consideradas

### Secret global da plataforma

Seria mais simples de guardar e operar. Foi descartada porque um único vazamento comprometeria todos os clientes (`[09:21] Sofia`).

### Rotação com invalidação imediata

Alternativa plausível, não debatida como opção na reunião. Encerraria na hora o uso de uma secret vazada, mas quebraria a validação do cliente até ele atualizar seus sistemas. A decisão por 24 horas em paralelo existe para dar esse tempo de migração (`[09:21] Sofia`).

## Consequências

### Positivas

- O cliente consegue verificar a origem e a integridade do corpo.
- O vazamento de uma secret afeta um único endpoint.
- HMAC-SHA256 é padrão de mercado, com bibliotecas disponíveis para os clientes (`[09:20] Sofia`).
- A rotação não exige interrupção da integração.

### Negativas

- Para assinar, o sistema precisa recuperar o valor da secret. Não basta guardar um hash, como se faz com senhas, então o armazenamento exige proteção própria.
- Durante o grace period, uma secret vazada continua válida por até 24 horas.
- Cada cliente precisa implementar a verificação corretamente.
- A lista de campos ocultados em [`src/shared/logger/index.ts`](../../src/shared/logger/index.ts) cobre senhas e tokens, mas não secrets. Sem ajuste ou cuidado no código, elas podem aparecer nos nossos logs.

### Trade-off

Aceitamos gerenciar uma secret por endpoint, com duas válidas durante a rotação, em troca de isolar vazamentos e permitir migração sem parada.

## Referências

- [Transcrição da reunião](../../TRANSCRICAO.md)
- [`src/middlewares/auth.middleware.ts`](../../src/middlewares/auth.middleware.ts)
- [`src/shared/logger/index.ts`](../../src/shared/logger/index.ts)
- Lacunas desta decisão tratadas no [FDD](../FDD.md#propostas-pendentes-de-validação): P-03, P-10 e P-14
- `X-Timestamp` fora da assinatura e outras dúvidas de segurança: [questões em aberto do RFC](../RFC.md#questões-em-aberto)
