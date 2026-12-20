# Legibilidade e exposição de limites em docs/ (2026-12-18)

Base: master `2cfbd2a1` (publicado). Três commits locais em `C:\Code\www\docs-docfx`, sem push:

- `54b46d63` docs: clarify resource visibility, extraction rules and filter conditions (legibilidade, 6 páginas EN)
- `ce975989` docs: consolidate product limits and pricing sections (exposição de limites, 5 páginas EN)
- `c7d342da` docs: standardize pricing and limits section headings (títulos de seção e tabela de subscription models, 15 páginas EN)

`content/pt-br` não foi editado; a tradução roda só no pedido de publicação.

## Legibilidade (commit 54b46d63)

Só prosa e estrutura. Nenhum fato, valor, embed, nome de modelo ou alvo de link alterado, exceto onde indicado na seção de exposição (`decisions.md` aparece nos dois temas e entrou neste commit).

- `inference/agentic-tests.md`: a frase sobre `resources` descreve `visibility` de forma consistente com a lista que vem depois (simulated user e judge, gateway, ou ambos).
- `data-processing/decisions.md`: `model` na resposta é descrito por tipo de requisição (modelo específico vs. roteamento automático); a exigência de `min`/`max` em `extract_estimate` fica explícita na frase que diz que `instructions`/`criteria` são opcionais; o exemplo de `answers` aponta para o exemplo de support request em vez de "the example above"; seções "Model-specific limits" e "Usage and cost" passam a ficar sob `## Pricing and limits`.
- `inference/batch/workflows.md`: as duas opções diante de quota esgotada (esperar a janela ou fazer upgrade) deixam de aparecer como passos numerados sequenciais.
- `rag/documents.md`: "Both accept JSONL" nomeia os dois métodos (WebSocket v2 e multipart v1, deprecado).
- `rag/document-filters.md`: a anatomia da condição passa a dizer que `exists` não recebe valor; a equivalência `in` = `=` é limitada aos campos que suportam `=`.
- `inference/chat-clients/integrations.md`: a mensagem agendada usa "the available session history", coerente com o caso de sessão expirada listado em seguida.

Sem alteração necessária: `tools/builtin-tools.md`, `inference/chat-completions/processing-pipeline.md`, `inference/ai-gateways/concepts.md` (prosa), `overview.md` (o "Next steps" está correto; item opcional não aplicado).

## Exposição de preço, limites e modelos ocultos (commit ce975989)

Escopo auditado: `content/en/docs` inteiro (111 páginas). Regras: preço e limites só nas páginas dedicadas (`pricing/*`, changelog histórico) ou na seção `## Pricing and limits` da página do produto; sem franquia absoluta de assinatura fora da exceção autorizada (cotas diárias do Free); alias `@aivax/*` não pode revelar modelo real, custo ou limites.

Corrigido (valores migrados para `## Pricing and limits` da própria página, com link no ponto de uso):

- `inference/batch/async-generations.md`: 12 MB de request/response movidos de "Queue a request" e "How an item runs" para `## Pricing and limits` (seção renomeada de "Pricing").
- `inference/agentic-tests.md`: intervalo mínimo de 5 minutos do cron movido para `## Pricing and limits`.
- `partners/providers.md`: 20 s, 3 MiB e teto de 1.000 USD/M tokens movidos para `## Pricing and limits` (seção renomeada de "Pricing").
- `inference/subscription-models/integration.md`: os orçamentos de 500.000 e 262.144 tokens viram link para a tabela de `overview.md`, que recebeu o subtítulo `### Context and output limits` dentro de "Available models".
- `inference/ai-gateways/concepts.md`: `## Pricing` renomeada para `## Pricing and limits` (conteúdo igual).
- `data-processing/decisions.md`: "Model-specific limits" e "Usage and cost" agora são subtítulos de `## Pricing and limits`.
- `inference/batch/workflows.md`: removida a explicação de "menor preço por token" do parágrafo sobre a preferência `Cheapest`; a definição fica só na página de routing.

Sem exposição encontrada: nenhum alias `@aivax/*` revela modelo real; `@aivax/reflex-v1`, `@aivax/cli` e `@aivax-subscription/*` são exceções legítimas. NOWPayments e Resend constam na lista pública de processadores.

## Padronização dos títulos de seção (commit c7d342da)

O `AGENTS.md:40` exige o título exato `## Pricing and limits` na página do produto. A auditoria do Roland encontrou variantes que sobraram do commit anterior. Cada uma foi renomeada, e a âncora antiga foi preservada com `<span id="..."></span>` antes do heading (alias `{#id}` em linha própria não gera âncora no Hugo; inline no heading substitui o id canônico).

- `inference/voice-session.md`: "Billing and limits" → `## Pricing and limits` (alias `billing-and-limits`).
- `generations/speech.md`, `generations/audio-transcriptions.md`, `data-processing/media-descriptions.md`: "Pricing, limits, and errors" → `## Pricing and limits` (alias `pricing-limits-and-errors`).
- `generations/images.md`: alias inline substituído por span id; link interno e 2 links de entrada (`changelogs`, `plans-and-limits`) apontam para o id canônico.
- `inference/chat-completions/concepts.md`: "Pricing" → `## Pricing and limits` (alias `pricing`); `moderation.md` atualizado.
- `inference/batch/workflows.md` e `inference/chat-clients/overview.md`: "Limits" → `## Pricing and limits` (alias `limits`).
- `rag/document-filters.md`: a seção "Limits" era só orientação de desempenho e virou `### Keeping filters fast` sob `## Pricing and limits` (alias `limits`).
- `inference/subscription-models/overview.md`: a tabela de 500K/262.144 tokens saiu de "Available models" para uma nova `## Pricing and limits`; `integration.md` aponta para ela.

## Não alterado (deliberadamente)

- `pricing/product-pricing.md` e `pricing/plans-and-limits.md`: **pendência estrutural aberta**. O `AGENTS.md:40` diz que `product-pricing.md` deve ter só regras de conta e `plans-and-limits.md` só limites de conta, mas a primeira ainda traz ~12 tabelas tarifárias por produto (Agentic Tests, Fetch/OCR, classification, extraction, media descriptions, summarization, segmentation, built-in tools) e a segunda traz ~14 tabelas de limites por produto (`## Product limits`). São 39 âncoras distintas referenciadas por 38 páginas, além de links externos. Mover o conteúdo para cada guia é uma mudança de produto (onde o preço de cada produto deve viver) e de manutenção de ~39 redirecionamentos; fica como decisão do Gabriel. Recomendação: mover cada tabela para a seção `## Pricing and limits` do produto e substituir por link, mantendo alias de âncora para cada seção removida.
- `legal/privacy-policy.md` e `legal/terms-of-service.md`: documentos legais, fora do meu escopo.
- `rag/observability.md` e a menção ao juiz `@langchain/raven-1` em `agentic-tests.md`: são recursos públicos acompanháveis; mantidos.

## Validação

- `bun build.js build`: exit 0, sem warnings; `_site` e `jsonl-exports` restaurados ao HEAD.
- `hugo` isolado em destino temporário: exit 0, âncoras `pricing-and-limits`, `model-specific-limits` e `usage-and-cost` geradas corretamente.
- `git diff --check`: limpo com `core.whitespace=cr-at-eol` (`subscription-models/overview.md` é armazenado em CRLF; sem essa opção o git acusa `\r` nas linhas novas).
- Commit `c7d342da`: build sem warnings; no HTML gerado, cada página renomeada tem exatamente 1 `id=pricing-and-limits` e 1 id antigo (`billing-and-limits`, `pricing-limits-and-errors`, `pricing`, `limits`, `context-and-output-limits`); nenhum link EN aponta para as âncoras antigas; o pt-br gerado ainda aponta para elas e continua resolvendo.
- pt-br: 7 páginas outdated por causa dos commits (integration, overview, providers, document-filters, documents, decisions, agentic-tests, concepts, async-generations e workflows do ciclo; mais changelogs e product-pricing já outdated antes deste ciclo).

## Pendências

- Push de `54b46d63`, `ce975989` e `c7d342da` entra no pedido agrupado ao Bom Senso (canal de work log indisponível nesta ativação).
- Antes de publicar, `docs-docfx/AGENTS.md` exige revisão pelo `docs-agents-enforcer`, não disponível entre os agentes desta ativação.
- Tradução pt-br só no pedido de publicação.
