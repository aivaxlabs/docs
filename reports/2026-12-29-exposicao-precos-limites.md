# Auditoria de exposição — preços, limites e modelos internos (2026-12-29)

Escopo: `C:\Code\www\docs-docfx`, fonte inglesa `content/en` (198 arquivos `.md`).
Critério: política do dono (preços/limites em páginas dedicadas) sobre a regra
divergente de `AGENTS.md:40`; padrão dos commits `737bb800` (2026-12-26) e
`706d733b` (2026-12-28). Documentos legais (`content/en/docs/legal/`) excluídos
das correções. Sem commit, push, build completo, tradução ou publicação.

## Estado concorrente preservado (não tocado)

`master` ahead 3 / behind 1 de `origin/master`. Fontes já modificadas por
terceiros, preservadas sem edição:

- `content/en/docs/inference/chat-clients/web-client.md` (contexto em logs)
- `content/en/docs/legal/changelogs.md` (legal — fora de escopo)
- `content/en/docs/oauth.md` (fluxo verified providers; contém resíduo OAuth)
- `content/en/docs/pricing/product-pricing.md` (cobrança de sumarização, 2026-12-29)

Gerados `_site/`, `jsonl-exports/` e `content/pt-br/` não foram editados.

## Correções locais aplicadas (arquivos limpos, sem commit)

Padrão: valor sai do guia comum, entra na página dedicada
`content/en/docs/pricing/plans-and-limits.md` e o guia passa a referenciar.

| Arquivo | Mudança |
| --- | --- |
| `content/en/docs/pricing/plans-and-limits.md` | `Batch and Agentic Tests`: + tags (16 × 1–64), webhooks (4), `timeout` 10–3.600/default 3.600. `Chat client sessions`: + `expires` 600–7.776.000/default 3.600. Nova seção `Remote definition caching`: 600s default, 0–86.400s, protocol 10 min. |
| `content/en/docs/inference/batch/async-generations.md` | Tabela `tags`/`webhooks`/`timeout` sem valores; referência à dedicada. |
| `content/en/docs/inference/chat-completions/caching.md` | Tabela de TTLs removida; referência a `#remote-definition-caching`. |
| `content/en/docs/tools/protocol-functions.md` | “reused for up to 10 minutes” → referência à dedicada (semântica preservada). |
| `content/en/docs/inference/chat-clients/managing-sessions.md` | Faixa/default de `expires` removidos; referência a `#chat-client-sessions`. |

Evidência no backend local (`9dbbea4`): `AsyncGenerationsRunner.cs`
(`MaxTags=16`, `MaxTagLength=64`, `MaxWebhooks=4`, `MinTimeoutSeconds=10`,
`MaxTimeoutSeconds=3600`), `ExternalResourceLink.cs:385`
(`Range(0,86400)`, default `600`), `ProtocolFunction.cs:178`
(`FromMinutes(10)`), `SessionsApi.cs:91-92` (600s–90 dias, default 3600).

## Validações

- `git diff --check` — passou (exit 0).
- Hugo isolado: `hugo --destination <tmp> --panicOnWarning` — passou
  (402 páginas EN / 404 PT-BR, zero warnings). Âncoras conferidas no HTML:
  `remote-definition-caching`, `chat-client-sessions` e links dos 4 guias.
- `bun build.js status` — `current: 183, outdated: 15, missing: 0, orphan: 5`.
  Meus 5 arquivos estão entre os outdated; tradução **não** executada
  (custo/pipeline, proibido editar `pt-br` à mão).
- Build completo (`bun build.js build`) **não** rodado: sobrescreveria o
  `_site` concorrente. Nenhum commit/push.

## Classificados como manter (com motivo)

- **Preços concretos fora das dedicadas:** nenhum. Restam só exemplos
  (`$10,000` em classification, `$10.00`/`$80–120` em exemplos, `$1` do awk).
  Menções a USD/PUs sem valor (authentication, workers, fetch-and-ocr) são
  contrato público.
- **Modelos nomeados:** placeholders públicos de exemplo
  (`@openai/gpt-5-mini`, `@x-ai/grok-imagine`, `@openai/gpt-6-luna`) e
  contrato público (`@aivax/auto`, `@aivax/auto-lite`, `@aivax/reflex-v1`
  default documentado, `@aivax/cli` npm, `@aivax-subscription/*` catálogo).
  Nenhum alias `@aivax/*` oculto confirmado. Sem `OpenRouter`; sem nomes de
  classe/arquivo/código (`*.cs`, namespaces) nos docs.
- **`groq`/`groq-alt`/`azure-us`** (`setup-routing.md:78`): tags públicas de
  roteamento retornadas por `GET /v1/models`, necessárias para o usuário agir;
  não são preço nem modelo interno. `groq` não consta em
  `third-party-processors.md` — divergência legal a tratar na página legal,
  fora deste escopo; não removido para não quebrar o contrato de roteamento.
- **Parâmetros de API por campo** (defaults/faixas de validação): `mcp.md`
  (`cacheDuration`, nome ≥3), `skills.md` (slug ≤64), `semantic-search.md`
  (`limit` 1–128, `candidates`, `minScore`), `collections-mcp.md`
  (browse `limit` 1–50, `X-Mcp-Min-Score`), `documents.md` (nome ≤256,
  referência ≤64, tags ≤128), `json-healing.md` (`max_attempts` 1–10),
  `providers.md` (janelas de contexto do provedor), `chat-completions/limits.md`
  (5 MB remoto, `conversation_token` ≤128, 180s first-token, healing 1–10).
  São contrato da requisição no ponto de uso, não limite de plano/produto
  repetido; `limits.md` já é página de limites e remete a `plans-and-limits`.
- **Comportamento/validação de produto:** WebSocket 30s/409 em
  `documents.md`, ping 15s em `streaming.md`, debounce 5s e janela WhatsApp
  24h (externa) em `integrations.md`, áudio 24.000 Hz em `voice-session.md`,
  alvos editoriais (~300 tokens, 20–700 palavras, ~32/~4.096 tokens),
  `findings` até 20, exemplos de filtro com datas. Procedimento, não quota.
- **MCP de mídia (`count` 1–4, pixels 64–4096, quality 1–100):** já coberto
  por `plans-and-limits#image-generation` e pela seção da própria página;
  o commit `706d733b` decidiu manter a tabela de campos do tool. Não alterado
  para não duplicar a decisão anterior sem nova evidência.
- **Resíduos em arquivo concorrente (não tocados):** `oauth.md` (durações
  1/7/90 dias/1 ano, retenção 10 min/3600s, `clientName` 3–64, `reason`
  3–500/6 linhas, `state` 32–128, código 60s) e `authentication.md`
  (links expiram em 1 hora). Exigem dono do arquivo; centralizar depois que
  o trabalho concorrente for commitado.

## Blockers

1. **Revisor obrigatório indisponível.** Texto exato de
   `C:\Code\www\docs-docfx\AGENTS.md:7`:
   > Before any documentation publication, the `docs-agents-enforcer` agent must be invoked to review changes. This rule is final.

   O agente não está disponível nesta ativação; nenhuma publicação deve
   ocorrer antes da revisão. Não contornado.
2. **Tradução pt-BR pendente:** 15 outdated / 5 órfãs; executar
   `bun build.js translate pt-br` (custo) antes de publicar.
3. **Push:** commits locais `737bb800`, `829575bc`, `706d733b`, `f81962f4`
   (+ correções desta rotina, ainda não commitadas) aguardam liberação
   agrupada; branch está ahead 3 / behind 1 — reconciliar antes.
4. `docs-docfx/AGENTS.md:40` segue divergente da política do dono
   (limites na página de produto). Não alterado nesta rotina.
