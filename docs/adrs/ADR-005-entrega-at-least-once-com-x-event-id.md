# ADR-005: Entrega at-least-once com deduplicação por `X-Event-Id`

## Status

Aceito. Decidido na reunião técnica (`[09:26] Larissa`) e confirmado no resumo final (`[09:48] Larissa`).

**Participantes da decisão:** Larissa, Diego, Sofia, Bruno e Marcos.

## Contexto

Com retry ([ADR-003](ADR-003-retry-com-backoff-exponencial-e-dlq.md)), o mesmo evento pode chegar mais de uma vez. Por exemplo, o cliente processa a requisição, mas responde depois do timeout de 10 segundos: para o worker houve falha, e o evento será reenviado.

O worker também pode cair entre receber a resposta e marcar o evento como entregue. É preciso definir qual garantia oferecemos e como o cliente reconhece uma repetição (`[09:24] Diego`, `[09:25] Bruno`).

## Decisão

Garantir entrega **at-least-once** e identificar cada evento com um UUID no header **`X-Event-Id`**. A deduplicação é responsabilidade do cliente (`[09:25] Diego`, `[09:26] Larissa`).

- O UUID é gerado quando o evento entra na outbox e é único por evento (`[09:25] Diego`).
- O mesmo valor aparece no corpo como `event_id` (`[09:43] Diego`).
- As retentativas mantêm o identificador, condição necessária para a deduplicação funcionar.
- A regra será documentada com destaque no portal do desenvolvedor (`[09:26] Marcos`).

A garantia vale dentro da política de retry. Um evento que esgota as tentativas vai para a DLQ e só volta a ser enviado por replay manual.

## Alternativas Consideradas

### Exactly-once

Livraria o cliente de deduplicar. Foi descartada porque exigiria coordenação dos dois lados e seria muito mais complexa. At-least-once com identificador é a prática citada de Stripe e GitHub e atende à grande maioria dos casos (`[09:25] Diego`).

### At-most-once, sem retry

Alternativa plausível, não debatida na reunião. Evitaria duplicatas, mas perderia eventos sempre que o cliente estivesse indisponível, o que contraria a política de retry decidida.

## Consequências

### Positivas

- Falhas temporárias não causam perda silenciosa de eventos.
- O worker não precisa de coordenação distribuída com o cliente.
- O identificador permite rastrear um evento da outbox até o log do cliente.

### Negativas

- A responsabilidade de deduplicar passa para o cliente, ponto levantado pela Sofia (`[09:25] Sofia`).
- Um cliente que ignore o `X-Event-Id` pode processar a mesma mudança duas vezes.
- O suporte e a documentação precisam deixar claro que duplicatas são esperadas.

### Trade-off

Aceitamos duplicatas e trabalho adicional para o cliente em troca de uma entrega confiável e simples de operar.

## Pontos a detalhar no FDD

Não foram discutidos na reunião:

- **Replay da DLQ:** falta confirmar que o `X-Event-Id` original é preservado, para que o cliente reconheça um evento já processado.
- **Vários webhooks do mesmo cliente:** falta definir se o mesmo evento usa um único `X-Event-Id` em todos eles. O header `X-Webhook-Id` (`[09:44] Sofia`) identifica o cadastro que recebeu o envio.
