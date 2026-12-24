# Da Reunião ao Documento: Design Docs Gerados por IA

Pacote de design docs do **Sistema de Webhooks de Notificação de Pedidos**, produzido com IA a partir da transcrição de uma reunião técnica e do código de um Order Management System (OMS).

O enunciado completo está no [repositório base do desafio](https://github.com/devfullcycle/mba-ia-desafio-design-docs-com-ia).

## Sobre o desafio

Uma empresa decidiu, em uma call de cerca de 55 minutos, como avisar clientes B2B sobre mudanças de status dos pedidos. O único registro é a [transcrição](TRANSCRICAO.md). A tarefa era transformar essa conversa em documentação que permita ao time começar a implementar: PRD, RFC, FDD, ADRs e um tracker que liga cada item à sua origem.

A dificuldade está menos em escrever e mais em filtrar. A reunião mistura decisões, ideias descartadas, itens adiados e lacunas que ninguém percebeu. Cada afirmação precisava ter origem na transcrição ou no código, sem alterar a aplicação.

## Ferramentas de IA utilizadas

| Ferramenta | Papel |
| --- | --- |
| **Claude Code** (modelo Claude Opus 5.6) | Leu a transcrição e o código, redigiu os documentos, fez as revisões críticas e criou scripts temporários de verificação |

Os scripts conferiram citações, links, tabelas e a cobertura do tracker. Eles não fazem parte da entrega.

## Workflow adotado

A IA produziu uma etapa por vez e apresentou o resultado com os pontos duvidosos. Eu decidia se a etapa seguinte começava e com quais premissas.

1. **Contextualização:** leitura do enunciado, da transcrição inteira e dos arquivos do código ligados à feature.
2. **ADRs:** as seis decisões principais e o snapshot do payload, decidido nos minutos finais da call.
3. **RFC:** proposta, alternativas descartadas e questões em aberto, apoiadas nos ADRs.
4. **FDD:** fluxos, contratos, erros e integração com o código.
5. **PRD:** consolidação em nível de produto.
6. **Tracker:** mapeamento dos itens, com validação automática das fontes.
7. **Revisão crítica:** duas revisões dirigidas, primeiro só com a lista de achados e depois com as correções.
8. **README:** este registro.
9. **Checklist final:** conferência dos critérios de aceite do enunciado, um a um, sobre a versão publicada.
10. **Revisão de implementação:** leitura do FDD contra o código, simulando retry, evento duplicado e queda do worker.
11. **Formato do curso:** comparação com os modelos de PRD, FDD e ADR das aulas e adequação dos documentos.

Três regras valeram para todos os documentos:

- **Citar a origem** no próprio texto, no formato `[hh:mm] Nome`.
- **Separar decisão de proposta.** O que a reunião não definiu aparece no FDD como proposta pendente (P-01 a P-14), com o responsável por validar.
- **Marcar o que é análise.** No tracker, conclusões nossas têm o tipo "(derivado)".

## Prompts customizados

Os três primeiros prompts foram rascunhados pela própria IA, e eu os adotei sem alterações. O terceiro foi escrito a meu pedido, com base no que a IA conhecia do meu perfil. O quarto é meu, como enviei.

**1. Revisão de segurança no papel de uma participante da reunião**

```text
Revise PRD, RFC e FDD como a Sofia, engenheira de segurança. Aponte só falhas
concretas em HMAC, rotação de secret, permissões e dados expostos. Para cada uma,
cite o trecho e diga se vem da reunião ou de uma proposta P-NN. Não corrija ainda.
```

**2. Revisão de consistência entre os documentos**

```text
Compare os documentos entre si e com TRANSCRICAO.md. Liste contradições, conteúdo
repetido no documento errado e afirmações sem origem. Mostre os trechos lado a lado
e proponha a correção mínima para cada caso.
```

**3. Revisão do FDD por quem vai implementar**

```text
leia o FDD como se você fosse o dev que vai pegar essa feature amanhã. eu já
trabalho com microsserviços de webhook, então não precisa explicar conceito.

quero saber onde eu travaria: o que falta definir, o que está ambíguo e o que
quebraria em produção com retry, evento duplicado e worker reiniciando.

confere contra o código real (order.service.ts, schema.prisma, env.ts) e não só
contra o texto. para cada ponto, me diga o trecho, o que aconteceria na prática e
se é erro do documento ou decisão que o time ainda precisa tomar.

não inventa requisito que não veio da reunião. lista primeiro, corrige só depois
que eu aprovar.
```

**4. Pergunta direta sobre a entrega**

```text
o que foi desenvolvido atendeu todos os requisitos do desafio?
```

A resposta à quarta separou o que estava conferido do que não dava para garantir e levou à checklist final.

Três escolhas tornaram os prompts de revisão úteis: um ponto de vista definido, a exigência de citar o trecho e a separação entre achar e corrigir. Com a lista em mãos, deu para distinguir o que era erro do documento do que era decisão do time.

## Iterações e ajustes

Foram **seis ciclos principais**: a redação com revisão a cada etapa, a revisão crítica com 15 achados, a rodada de correções, a checklist final, a revisão de implementação, com 11 achados, e a adequação ao formato do curso. Os ajustes mais relevantes foram:

| Problema | Como apareceu | Ajuste |
| --- | --- | --- |
| **Contagem de tentativas ambígua.** A reunião fala em 5 tentativas, mas lista 5 intervalos | Redação do ADR-003 | Aprovei a leitura de 1 envio mais 5 retentativas, a única compatível com as "quase 15 horas" citadas. O ADR explica o motivo |
| **Chaves estrangeiras incompletas no FDD.** Remover um webhook ou um customer poderia falhar | Releitura do FDD pela IA | A regra de remoção em cascata passou a cobrir todas as FKs |
| **Rotação de secret contrariava a reunião.** Uma segunda rotação invalidava antes das 24 horas a secret ainda em uso | Revisão de segurança | A nova rotação é recusada nesse período (P-14, pendente) |
| **Risco subestimado.** O FDD dizia que um usuário poderia "alterar" webhooks de outro cliente | Revisão de segurança | O texto agora mostra que ele poderia obter a secret, desviar dados e ler payloads |
| **Alerta do worker com defeito.** Dispararia com eventos apenas aguardando retry | Revisão de consistência | A métrica passou a contar só eventos vencidos |
| **O mesmo alerta não detectaria um worker parado**, que não emite métricas | Rodada de correções | O sinal passou a ser a ausência do log de ciclo |
| **Escolha técnica sem marcação.** O envio em sequência parecia decisão da reunião | Revisão de consistência | Virou a proposta P-13 |
| **Contratos incompletos.** Só dois endpoints mostravam requisição e resposta, embora a contagem de endpoints passasse | Checklist final | Todos ganharam exemplo de requisição, com a resposta correspondente |
| **Evento preso.** Se o worker não gravasse o resultado de um envio, o evento só voltaria à fila no próximo reinício | Revisão de implementação | A recuperação ocorre a cada ciclo, e a tentativa é contada antes do envio |
| **Replay distorcia a métrica de latência** e repetia a numeração no histórico | Revisão de implementação | A numeração dos envios passou a ser contínua |
| **Concorrência já existente no código.** Duas requisições simultâneas podem gerar eventos impossíveis de deduplicar | Revisão de implementação | Registrada como pergunta ao time, pois o código não pode ser alterado |
| **Formato diferente do ensinado no curso.** O PRD resumia cada requisito em uma linha, e PRD e FDD não tinham plano de contingência | Enviei os modelos das aulas para comparação | PRD e FDD seguem os modelos. Os ADRs mantêm as seções do enunciado e ganharam data, relações e referências |

Na adequação, o que a reunião não definiu não foi inventado. Prioridades, probabilidades e contingências aparecem como avaliação do documento, e a meta de disponibilidade, como não definida.

O padrão se repetiu: a primeira versão parecia completa, e os scripts passavam. Os problemas de conteúdo só apareceram na releitura crítica.

### O que continua em aberto

- As propostas **P-01 a P-14** dependem de validação do time.
- As perguntas **FDD-Q-01 a FDD-Q-05** ainda não têm resposta proposta.
- Quatro temas pedem decisão da Sofia: acesso ao CRUD no lançamento, URLs que apontem para a rede interna, troca da chave de cifragem e revogação imediata de uma secret vazada.
- A **meta de disponibilidade** não foi definida na reunião.
- O desenho não foi implementado nem testado, pois a entrega é só documental.

## Como navegar a entrega

Ordem sugerida de leitura:

1. [`docs/PRD.md`](docs/PRD.md): por que a feature existe e o que ela entrega.
2. [`docs/RFC.md`](docs/RFC.md): a proposta técnica, as alternativas e as questões em aberto.
3. [`docs/adrs/`](docs/adrs/): o motivo de cada decisão.
   - [ADR-001: Outbox transacional no MySQL](docs/adrs/ADR-001-outbox-no-mysql.md)
   - [ADR-002: Worker em processo separado com polling](docs/adrs/ADR-002-worker-em-processo-separado-com-polling.md)
   - [ADR-003: Retry com backoff exponencial e DLQ](docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md)
   - [ADR-004: HMAC-SHA256 com secret por endpoint](docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md)
   - [ADR-005: Entrega at-least-once com `X-Event-Id`](docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md)
   - [ADR-006: Reuso dos padrões existentes](docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md)
   - [ADR-007: Snapshot do payload na inserção](docs/adrs/ADR-007-snapshot-do-payload-na-insercao.md)
4. [`docs/FDD.md`](docs/FDD.md): como construir, em detalhe.
5. [`docs/TRACKER.md`](docs/TRACKER.md): de onde veio cada item. Serve melhor como consulta.

Para uma leitura rápida, comece pelo resumo do [RFC](docs/RFC.md) e pelas [propostas pendentes](docs/FDD.md#propostas-pendentes-de-validação) do FDD.
