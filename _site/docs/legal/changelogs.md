Source: https://docs.aivax.net/docs/legal/changelogs.html

# Changelogs

Changes to AIVAX products, services, and the public API.

This page lists the changes from the last 14 days. Older entries are kept in the [changelog archive](https://github.com/aivaxlabs/docs/blob/master/archive/changelogs.md).

## Upcoming changes

Announced changes that take effect on a future date and may require action.

- **Subscription models — Qwen 3.8 Max removed on January 4th, 2027.** `@aivax-subscription/qwen3.8-max` will be removed from the subscription catalog after that date, so switch to `@aivax-subscription/qwen4-max` (same monthly quota) or another [subscription model](https://docs.aivax.net/docs/inference/subscription-models/overview.md). Requests and saved gateways naming `@qwen/qwen3.8-max` are unaffected because the regular model remains available at balance rates.

## Saturday, January 2nd, 2027

Changes:

- **AI gateways — Optional tool-call JSON validation.** The account preference `validateToolCalls` (disabled by default) validates JSON arguments of tools that declare a JSON schema, healing malformed arguments first. Arguments that remain invalid are returned to the model as an error tool result to retry. Calls to undeclared tools, or tools without a declared JSON schema, are always forwarded unchanged even when enabled. See [Tool call JSON validation](https://docs.aivax.net/docs/inference/ai-gateways/concepts.md#tool-call-json-validation).

## Friday, January 1st, 2027

Breaking changes:

- **Shell — Unified `tool` command.** Tools moved into the virtual shell no longer become individual commands; invoke them through `tool <name>`, such as `tool my_tool -d '{"query": "..."}'`, pipe JSON to `tool <name>`, or call `tool <name>` directly when it takes no arguments. Update saved prompts and shell scripts to the new syntax; run `tool --help` to list the available tools and `tool <name> --help` to see a tool's argument schema. See [Shell sandboxing](https://docs.aivax.net/docs/tools/shell.md#adapting-tools-for-shell).

Fixes:

- **Chat clients — Unsupported files on Telegram and Evolution API.** When `uploadUnsupportedFiles` is enabled on the chat client, unsupported non-PDF documents sent through Telegram or Evolution API are passed to the model as a downloadable link. Without it, the assistant replies that the format is not supported and asks for text, an image, audio, or a PDF.

Changes:

- **Subscription models — Volume router.** `@aivax-subscription/volume` automatically selects the subscription model that currently delivers the highest monthly token volume for your plan’s quota, and uses the same monthly quota as other subscription models. See [Subscription models](https://docs.aivax.net/docs/inference/subscription-models/overview.md).
- **Decisions — Raven 1 pricing.** `@langchain/raven-1` now bills input tokens at US$0.001875 per million; output tokens remain free. See [Semantic Decisions](https://docs.aivax.net/docs/data-processing/decisions.md).
- **Decisions — Model fallback for missing endpoints.** When the provider reports that a decision model endpoint is unavailable (HTTP 404), the request is served by another compatible model, and billing follows the model that answers. Naming a specific model otherwise keeps automatic fallback disabled. See [Semantic Decisions](https://docs.aivax.net/docs/data-processing/decisions.md).
- **Account — Notification preferences.** Use the unsubscribe link in an optional notification e-mail to turn off all optional alerts in the console and by e-mail without signing in. Security, billing and essential account messages stay enabled; you can turn individual alerts back on under **Account → Notifications**.
- **Console — Announcements.** Announcements can include one image and action buttons in the console and by e-mail.

## Thursday, December 31st, 2026

Fixes:

- **AIVAX Coder — Missing readings.** The [model table](https://coder.aivax.net/#models) marks the last available reading with an asterisk when a new one is missing. In the 48-hour charts, **≈** marks a previous reading held until the next measurement.

Changes:

- **AIVAX Coder — Intelligence scores.** Sort the [model table](https://coder.aivax.net/#models) by Intelligence to compare overall [LiveBench 2.0 scores](https://docs.aivax.net/docs/inference/ai-gateways/models-and-gateway-names.md#benchmark-quality-metrics) where available.

- **AIVAX Coder — Monthly estimates.** The [model table](https://coder.aivax.net/#models) shows context windows and estimates monthly requests, tokens and equivalent catalog credits.

- **AIVAX Coder — 30-day peaks.** The [Lite and Plus cards](https://coder.aivax.net/#plans) each show the three highest estimated catalog values for the monthly quota over the past 30 days, and the Lite receipt shows five. The cards also list concurrent request limits and clarify that context windows vary by model.

## Wednesday, December 30th, 2026

Breaking changes:

- **Models — Legacy names retired early.** Requests, gateways and workflows using retired model names or routing aliases no longer redirect to replacements, ahead of the previously announced January 15th, 2027 deadline. Replace `@upstage/solar-mini4.5-preview` with `@upstage/solar-mini4.5`, `@qwen/qwen3.8-27b-abliterated` with `@huihui/qwen3.8-27b-abliterated`, and other retired names with a current [catalog model](https://docs.aivax.net/docs/inference/ai-gateways/models-and-gateway-names.md).

- **Subscription models — Qwen 3.8 Max announced for removal on January 4th, 2027.** `@aivax-subscription/qwen3.8-max` is deprecated and will be removed after that date; switch to `@aivax-subscription/qwen4-max` or another [subscription model](https://docs.aivax.net/docs/inference/subscription-models/overview.md) before then.

Fixes:

- **Chat completions — Prompt caching.** Usage reports include cached input tokens reported by the provider, including those from streamed DeepSeek responses. Models with a [prompt cache rate](https://docs.aivax.net/docs/inference/chat-completions/caching.md#prompt-caching) bill those tokens at that rate.

- **Decisions — Automatic routing.** With `@aivax/auto` or `@aivax/auto-lite`, another compatible model can process input that one model rejects. See [Decisions](https://docs.aivax.net/docs/data-processing/decisions.md).

- **Models — Benchmark rankings.** Model benchmarks in Discover now include every catalog model measured in the LiveBench edition shown by AIVAX, including newly released variants such as Kimi K3.2 Flash. See [Benchmark quality metrics](https://docs.aivax.net/docs/inference/ai-gateways/models-and-gateway-names.md#benchmark-quality-metrics).

- **Usage and limits — Cached input totals.** The [monthly subscription breakdown](https://docs.aivax.net/docs/pricing/plans-and-limits.md#monthly-subscription-model-quota) sums reported cached input tokens for each model, even when some requests lack cache counts. A dash means no requests for that model reported a count.

- **Subscription models — Temporary unavailability.** Requests to [subscription models](https://docs.aivax.net/docs/inference/subscription-models/overview.md) can still succeed during temporary availability issues. AIVAX does not restart a partially generated stream.

Changes:

- **Models — Gemini Helium renamed.** Use `@google/gemini-4-helium` in requests and saved [gateway configurations](https://docs.aivax.net/docs/inference/ai-gateways/models-and-gateway-names.md). The previous name `@google/gemini-helium` still resolves to the same model.

- **Console and API — Resource tags.** [Tag and filter](https://docs.aivax.net/docs/overview.md#organize-resources-with-tags) AI Gateways, RAG collections, chat clients, sessions, and skills. Their API lists support optional pagination and keep the existing response format when you omit `page`, `per-page`, and `tags`.

- **Billing — Refunds in invoice history.** In Analytics → Invoices, [refunded payments](https://docs.aivax.net/docs/pricing/product-pricing.md#refunds-in-invoice-history) show the **Refunded** status, the amount returned and the refund date alongside the original amount.

- **Subscription models — Kimi K3.2 Flash.** Use `@aivax-subscription/kimi-k3.2-flash` with your [subscription quota](https://docs.aivax.net/docs/inference/subscription-models/overview.md). It shares the quota with the other subscription models; see [Subscription models](https://docs.aivax.net/docs/inference/subscription-models/overview.md).

- **Models — Benchmark metrics in the model catalog.** `GET /api/v1/information/models.json` now includes `qualityMetrics` (LiveBench intelligence, time, cost, and output-token measurements) and `qualityMetricsReleaseDate` for models with complete benchmark results, so applications can read the same scores shown in console Model benchmarks. See [Benchmark quality metrics](https://docs.aivax.net/docs/inference/ai-gateways/models-and-gateway-names.md#benchmark-quality-metrics).

## Tuesday, December 29th, 2026

Changes:

- **AIVAX Coder — Balanced route metrics.** The [model table](https://coder.aivax.net/#models) uses each model’s current Balanced route for throughput, latency, uptime, estimated monthly tokens and catalog equivalence. The charts still show historical observations across routes.
- **Account — Security alerts do not suspend accounts.** AIVAX continues to send e-mail alerts and console notifications for unusual logins, API key use, and consumption spikes. These alerts no longer suspend your account; [review any activity you do not recognize](https://docs.aivax.net/docs/authentication.md#security-alerts).
- **OAuth — Secure code exchange for verified providers.** Registered providers can exchange a single-use code on their server within 60 seconds instead of receiving an access token in the redirect. With permission and user consent, they can request additional protected account information through `AccountRole`, which reports `isAdmin` without granting administrative access; see [OAuth](https://docs.aivax.net/docs/oauth.md#verified-providers-exchange-a-code-for-the-token).

## Monday, December 28th, 2026

Breaking changes:

- **Chat clients — Prompt context in conversation logs.** When conversation logging is enabled, [Send Prompt `context`](https://docs.aivax.net/docs/inference/chat-clients/web-client.md#add-disposable-context-to-the-last-user-message) now appears in Conversations and exports, even with `commit: false`. Omit or redact data that must stay out of logs; session history still excludes `context`.

Fixes:

- **Batch — Saved results.** Completed items keep their output and confidence score if a [batch workflow](https://docs.aivax.net/docs/inference/batch/workflows.md) takes longer to finish because of a temporary service error.
- **RAG — Search terms.** For v1 [semantic searches](https://docs.aivax.net/docs/rag/semantic-search.md) and answer generation, an invalid `terms` field type returns `400 Bad Request`. Send a string or an array of strings.
- **Account — CAPTCHA verification.** During registration and [OAuth authorization](https://docs.aivax.net/docs/oauth.md), a temporary verification outage returns `503 Service Unavailable`. Try again later.
- **Inference — Response errors.** If the model service sends malformed JSON, [chat completions](https://docs.aivax.net/docs/inference/chat-completions/streaming.md) report a service error in an open stream or return `503 Service Unavailable` before the response starts.

## Sunday, December 27th, 2026

Breaking changes:

- **Billing — Credit top-up link limit.** Each account can now create up to 3 credit top-up links per hour, shared across payment methods, instead of 3 per minute and 10 every 2 hours. Requests above the limit return `429 Too Many Requests`; wait before creating another link instead of retrying in a loop. See [Credit top-ups](https://docs.aivax.net/docs/pricing/product-pricing.md#credit-top-ups).

Fixes:

- **RAG — Search delays.** [Semantic searches](https://docs.aivax.net/docs/rag/semantic-search.md) complete faster. [Reflex reranking](https://docs.aivax.net/docs/rag/reflex.md) and [summarization](https://docs.aivax.net/docs/data-processing/summarization.md) continue when a supporting service is unavailable.

Changes:

- **Account — Security alerts.** AIVAX sends an e-mail alert and a console notification when it detects a login or API key use from an unusual country, or an unusual spike in consumption. If you do not recognize the activity, revoke the affected API keys, reset the login key, and contact support; see [Security alerts](https://docs.aivax.net/docs/authentication.md#security-alerts).
- **Subscription models — Pareto routing.** [Pareto High and Low](https://docs.aivax.net/docs/inference/subscription-models/overview.md) now rank only variants with complete results in the selected LiveBench edition. This can change which model handles a request without changing your gateway settings.
- **Models — Discover.** Compare models by intelligence, time, cost and output tokens per task in [Discover](https://console.aivax.net/dashboard/models). You can also browse the latest text, audio, image and decision models and check available discounts.

## Saturday, December 26th, 2026

Breaking changes:

- **Models — Removed models.** The following models are no longer offered for new selections: `@unbiased/pareto-26.10`, `@unbiased/pareto-26.9`, `@meituan/longcat-2.0`, `@minimax/m2`, `@minimax/m2.1`, `@nex-agi/nex-n2.6`, `@nex-agi/nex-n2.5-pro`, `@nex-agi/nex-n2.5-mini`, `@thinkingmachines/inkling-small`, `@z-ai/glm-5-turbo`, `@tencent/hy3`, `@tencent/hy4-preview`, `@moonshotai/kimi-k2`, `@moonshotai/kimi-k2-thinking`, `@qwen/qwen3.8-flash-next`, `@qwen/qwen3-next-80b-a3b-think`, `@inclusionai/ling-3.0-flash-vl`, `@upstage/solar-mini4`, `@x-ai/grok-build-0.1`, Inception Mercury 2, 2.5 and 3, MiMo-V2.5 and V2.5 Pro, o3, o3-mini, o4-mini, Gemini 2.5 Pro, Gemini 2.5 Flash and Step 5 Preview. The routing aliases `@model-router/pareto:latest` and `@model-router/mercury:latest` were also removed from the catalog. Existing gateways and workflows that still name a removed model or alias keep resolving to a current successor until January 15th, 2027; after that date they stop resolving. Point gateways at a current model from the [model catalog](https://docs.aivax.net/docs/inference/ai-gateways/models-and-gateway-names.md) before then.
- **Models — Ember-1 and Savant 1.4 deprecated.** `@fireworks/ember-1` and `@subq/savant-1.4` are deprecated and no longer offered by default. For Savant, use `@subq/savant-1.5`.
- **Semantic decisions — Removed models.** `@liquid/d1`, `@liquid/d1.1`, `@liquid/d1.2-ultra`, `@nace-ai/drex-v1.5`, `@nace-ai/drex-max`, `@nace-ai/drex-v2.0` and `@inception/mercury-decide` are no longer offered as decision models. Existing selections keep resolving to a current successor until January 15th, 2027.

Fixes:

- **Transcription — Whisper Large v3 Turbo price.** `@openai/whisper-large-v3-turbo` is now billed at $0.012/hour.

Changes:

- **Models — New text models.** You can select `@moonshotai/kimi-k3.2-flash`, `@meta/muse-ember-1.1`, `@thinkingmachines/inkling-2-small`, `@inclusionai/ling-3.2-flash` and `@inclusionai/ling-3.2-air` by [model name](https://docs.aivax.net/docs/inference/ai-gateways/models-and-gateway-names.md).
- **Models — Reasoning effort options.** Claude Sonnet 5.5 and Fable 5.1 no longer offer the `none` effort level, GLM 5.2 now offers the full effort list including `minimal` and `none`, Beam 1.0 no longer offers `minimal`, and Ember-1 now offers `none`.
- **Image models — New models and corrected prices.** `@sourceful/riverflow-v2.7-pro`, `@meta/muse-image-2` and `@openmoss/moss-image` are available, and prices for several existing image models have been corrected. See [Image generation pricing](https://docs.aivax.net/docs/pricing/product-pricing.md).
- **Transcription — New models.** Inworld STT 1.5, Voxtral Small and Mini Transcribe 3.1, Azure LLM Speech, Parakeet Ultra and Muse Voice Transcribe 1.0 are available.
- **Text to speech — New models.** Inworld TTS 2, Inworld TTS 2 Flash, Chatterbox Multilingual and Chatterbox Turbo are available as gateway audio sources.
- **Reranking — Voyage Rerank 2.5.** `@voyageai/rerank-2.5` and `@voyageai/rerank-2.5-lite` are available.
- **Semantic decisions — New model and broader image support.** `@subquadratic/subq-snap-1.3` is available, and several decision models now accept image input.

## Friday, December 25th, 2026

Changes:

- **Subscriptions — Plan availability.** Subscription plans now report an `availability` value in `GET /api/v1/subscriptions` and `GET /api/v1/information/plans.json`: `AllowPurchases` accepts new subscriptions and renewals, `AllowRenewals` only renews existing subscriptions, and `NotRenewable` ends the subscription at the end of the paid cycle and returns the account to Free. See [Subscription renewal](https://docs.aivax.net/docs/pricing/product-pricing.md#subscription-renewal).

## Thursday, December 24th, 2026

Breaking changes:

- **Subscription models — Context and output limits.** Limits now vary by model, and some requests may be rejected or produce shorter output. Check the [model catalog](https://console.aivax.net/dashboard/models) and adjust request sizes; Pareto limits can change with the selected model. See [Subscription models](https://docs.aivax.net/docs/inference/subscription-models/overview.md#context-and-output-limits).

Fixes:

- **Inference — Balanced routing.** [`Balanced`](https://docs.aivax.net/docs/inference/routing/setup-routing.md) considers price and provider performance when selecting a route.

Changes:

- **Models — HY4.1 Flash.** Use `@tencent/hy4.1-flash` for an open-weight multimodal reasoning model with a 1M-token context window, image input, and reasoning that can be turned on or off. Routing uses the available providers for the model; see [Providers](https://docs.aivax.net/docs/inference/providers.md).
- **Models — GLM 5.4 Abliterated.** Use `@z-ai/glm-5.4-abliterated` for an unrestricted variant of GLM 5.4 with the `Uncensored` capability. Check the model's available providers before use, and read [Abliterated models](https://docs.aivax.net/docs/inference/providers.md#abliterated-models) before sending data.

## Wednesday, December 23rd, 2026

Breaking changes:

- **Inference — Standardized error codes.** For recognized failures, `error.code` and `error.type` can differ from the original provider values in HTTP responses and streams. Switch to [AIVAX error codes](https://docs.aivax.net/docs/inference/chat-completions/troubleshooting.md#error-codes) such as `context_length_exceeded` and keep a fallback for unrecognized errors.

Fixes:

- **Inference — Provider availability.** Provider availability can affect the selected route and its price, including with `Cheapest`. See [Provider routing](https://docs.aivax.net/docs/inference/routing/setup-routing.md).

- **Semantic decisions — Flash model name.** `@perplexity/pplx-decider-flash` resolves to the current Flash model, matching its versioned alias.

Changes:

- **Inference — GPT-OSS endpoint selection.** On `@openai/gpt-oss-120b` and `@openai/gpt-oss-20b`, `groq` still matches both endpoints. Use `groq-alt` to [select only the alternate endpoint](https://docs.aivax.net/docs/inference/routing/setup-routing.md#override-routing-per-request).
- **Inference — Provider routing preferences.** Changes in latency, throughput, and availability can affect which provider handles your request. See [provider routing](https://docs.aivax.net/docs/inference/routing/setup-routing.md).

## Tuesday, December 22nd, 2026

Breaking changes:

- **Inference — Lower concurrent generation limits.** Each account now has a separate concurrent generation limit for Global, BYOK and [subscription models](https://docs.aivax.net/docs/inference/subscription-models/overview.md): the subscription limit drops from 12, 64 and 256 to 6, 8 and 12 on Pro, Max and Ultimate, and unverified Free accounts drop from 5 and 10 to 3 Global and 4 BYOK. Reduce the parallelism of your agents and workers to the new limits, because requests above them wait and then fail with `429 Too Many Requests`. See [Concurrent generation limits](https://docs.aivax.net/docs/pricing/plans-and-limits.md#concurrent-generation-limits).
- **Models — Claude routing aliases.** `@model-router/claude:frontier` now selects Opus 5.6 and `@model-router/claude:mid` selects Sonnet 5.6. To stay on 5.5, [specify the model name](https://docs.aivax.net/docs/inference/ai-gateways/models-and-gateway-names.md) `@anthropic/claude-5.5-opus` or `@anthropic/claude-5.5-sonnet` respectively.
- **Models — Qwen 3.8 27B abliterated renamed.** The model is now listed as `@huihui/qwen3.8-27b-abliterated`. Requests and gateways that use the previous name `@qwen/qwen3.8-27b-abliterated` keep working until January 15th, 2027; see [Models and gateway names](https://docs.aivax.net/docs/inference/ai-gateways/models-and-gateway-names.md).

Fixes:

- **Console — Notification formatting.** Administrative notifications written in Markdown now keep their formatting in the dashboard and in the e-mail: paragraphs separated by a blank line, emphasis, lists and links.

Changes:

- **Inference — Higher concurrent generation limits on Ultimate.** Ultimate now runs up to 250 Global and 1,000 BYOK generations at once, up from 80 and 250. See [Concurrent generation limits](https://docs.aivax.net/docs/pricing/plans-and-limits.md#concurrent-generation-limits).
- **Models — New text models.** You can select `@anthropic/claude-5.6-opus`, `@anthropic/claude-5.6-sonnet`, `@subq/savant-1.5` and `@prime-intellect/intellect-4` by [model name](https://docs.aivax.net/docs/inference/ai-gateways/models-and-gateway-names.md).

## Monday, December 21st, 2026

Fixes:

- **Gateways — Invalid Unicode in tool results.** If an [MCP tool](https://docs.aivax.net/docs/tools/mcp.md) returns an incomplete Unicode character, your account logs identify the server and tool so you can check the response.
- **Subscriptions — Delayed usage updates.** Your [coding plan allowance](https://docs.aivax.net/docs/pricing/coding-plans.md) reflects confirmed usage even when usage reports arrive late.

Changes:

- **AIVAX Coder — Model comparisons.** The [models table](https://coder.aivax.net/#models) now shows current estimates for equivalence and monthly tokens. Throughput, time to first token and hourly uptime show the 99th percentile over the past six hours.

## Sunday, December 20th, 2026

Breaking changes:

- **RAG — Duplicate document names.** Multipart JSONL uploads (v1) return HTTP 400 if a file repeats a `docId`. [Use one line per document](https://docs.aivax.net/docs/rag/documents.md#batch-import) and give distinct documents different names.
- **Chat Completions — Context errors.** For context overflow, HTTP and streamed errors preserve the provider's rejection message and any original `type` and `code` fields; check both fields for `context_too_large` or `context_length_exceeded` before automatically shortening a conversation. See [Troubleshooting](https://docs.aivax.net/docs/inference/chat-completions/troubleshooting.md).

Changes:

- **Coder — Model metrics.** The [models table](https://coder.aivax.net/#models) uses the last seven days for median time to first token, median tokens per second and plan equivalence. Uptime still covers the last 24 hours.
- **Subscription models — Claude Haiku 5.5 Preview.** Claude Haiku 5.5 uses your shared subscription quota. AIVAX may remove Preview models without prior notice. See [Subscription models](https://docs.aivax.net/docs/inference/subscription-models/overview.md#availability).
- **Inference — More Grand Anak routes.** For supported models, you can select additional token-priced routes using `allowed_providers`. See [Provider routing](https://docs.aivax.net/docs/inference/routing/setup-routing.md).

## Saturday, December 19th, 2026

Breaking changes:

- **Models — Google budget alias.** `@model-router/google:budget` now selects Gemini Helium instead of Gemini 4 Hydrogen. Specify `@google/gemini-4-hydrogen` to keep the previous model and its pricing. See [Models and gateway names](https://docs.aivax.net/docs/inference/ai-gateways/models-and-gateway-names.md).
- **Subscriptions — Monthly billing dates.** New paid subscriptions are charged for a full month and renew one month after payment confirmation. If you already subscribe, check **My account → Subscription → Next renewal** instead of assuming a first-of-month charge. See [Subscription renewal](https://docs.aivax.net/docs/pricing/product-pricing.md#subscription-renewal).

Fixes:

- **Chat Completions — Final finish reasons.** The final `finish_reason` reflects the provider's reason in both streamed and non-streamed responses, including `length` and `content_filter` when supplied; the existing fallback is used when no reason is provided. See [Streaming](https://docs.aivax.net/docs/inference/chat-completions/streaming.md).

Changes:

- **Model routing — Abliterated models.** Some offers now use a routing tag prefixed with `openproviders.` in the model catalog. Existing [allowed-provider lists](https://docs.aivax.net/docs/inference/routing/setup-routing.md) still accept the previous tag.
- **Models — Gemini Helium and Muse Glimmer 1.5.** Use `@google/gemini-helium` for text, image, audio, video and file input with a 1M-token context window; use `@meta/muse-glimmer-1.5` for the open-weight 30B model with text, image and video input and a 1M-token context window. Current provider prices and availability are shown per route; see [Models and gateway names](https://docs.aivax.net/docs/inference/ai-gateways/models-and-gateway-names.md).

## Friday, December 18th, 2026

Breaking changes:

- **AIVAX Partners — Subscription commissions.** For newly confirmed payments, including previously pending invoices, the eligible amount per invoice is capped at $10 for Pro, $40 for Max, and $100 for Ultimate. Coder Lite and Coder Plus remain uncapped. Use [the eligible amount](https://docs.aivax.net/docs/partners/partners.md#subscription-commissions) (`commissionBaseUsd`) instead of the full subtotal to calculate commissions.

Fixes:

- **RAG — Search delays.** [Semantic searches](https://docs.aivax.net/docs/rag/semantic-search.md) can recover automatically when generating a query embedding takes too long.
- **Chat Completions — Interrupted responses.** Requests to subscription models can recover automatically from some interruptions before you receive any output. See [Interrupted responses](https://docs.aivax.net/docs/inference/chat-completions/troubleshooting.md#interrupted-responses).
- **Subscription models — Monthly quota.** When a request uses a model more than once, your [monthly quota](https://docs.aivax.net/docs/inference/subscription-models/overview.md#pricing-and-limits) reflects the combined usage. Your account balance is unaffected.

Changes:

- **Billing — Usage pricing.** No plan-based additions apply to usage charges across any plan. Payment processing fees, taxes, subscription charges, and any applicable top-up service fee continue to apply; see [Product pricing](https://docs.aivax.net/docs/pricing/product-pricing.md).
- **RAG — Search result summaries.** Set `includeSummary: true` on `POST /api/v2/query` to receive a [page summary](https://docs.aivax.net/docs/rag/semantic-search.md#page-summaries) focused on your search terms in `data.summary`. Each generated summary is billed separately.
- **Privacy — Optional ad measurement.** If you previously accepted analytics, you can review the updated [cookie settings](https://aivax.net/#cookie-settings) before the OpenAI Pixel measures visits, registrations and new subscriptions. You can decline without losing access to AIVAX.
- **Billing — Cryptocurrency top-ups.** When available, choose **Crypto** in **Add credits** to add $10.00 or more without charging a saved card. For new [crypto top-ups](https://docs.aivax.net/docs/pricing/product-pricing.md#credit-top-ups), you pay NOWPayments processing and network fees on top of the AIVAX invoice.

## Thursday, December 17th, 2026

Breaking changes:
- **Free — Hourly input token limit.** Integrated models now allow 40 million input tokens per hour on Free and 100 million per hour on [Verified Free](https://docs.aivax.net/docs/pricing/plans-and-limits.md#verified-accounts). If you reach the hourly limit, wait for earlier requests to leave the hourly window before retrying.
- **Decisions — Jev latest alias.** `@typesafe/jev:latest` now selects Jev 1.16, which supports image input and bounding-box questions. Use `@typesafe/jev-1.14` to pin the previous version. See [Semantic Decisions](https://docs.aivax.net/docs/data-processing/decisions.md).
- **Subscription models — Distinct Pareto models.** [Pareto Low](https://docs.aivax.net/docs/inference/subscription-models/overview.md) selects first, and Pareto High must use a different model. If only one model qualifies, High is unavailable; retry later or use a subscription model ID that supports your request.
- **Decisions — Gemini Decision alias.** `@google/gemini-decision:latest` now selects Gemini Decision 2. Use `@google/gemini-decision-1` to keep the previous version; see [Semantic Decisions](https://docs.aivax.net/docs/data-processing/decisions.md).

Changes:

- **Inference — Higher input token limits.** Pro, Max and both [coding plans](https://docs.aivax.net/docs/pricing/coding-plans.md) support more input tokens per minute on integrated models. See [Plans and limits](https://docs.aivax.net/docs/pricing/plans-and-limits.md#account-limits).
- **Model Gateway — Labs and Providers.** Browse text models by creator or inference provider, compare input and output prices per million tokens, and open [model details](https://docs.aivax.net/docs/inference/ai-gateways/models-and-gateway-names.md) from either list. The public Get Model Profiles endpoint provides descriptions, headquarters countries and links to official sites and policies when available.
- **Models — Mistral 5 Nano and Flash.** The catalog now includes both multimodal reasoning models, both with image input. Current provider prices and availability are shown per route; see [Models and gateway names](https://docs.aivax.net/docs/inference/ai-gateways/models-and-gateway-names.md).

## Wednesday, December 16th, 2026

Breaking changes:

- **Subscriptions — Failed renewals.** If a renewal payment fails, subscription models stop accepting requests immediately and normal rates apply to OCR, RAG embeddings and Reflex reranking during the grace period. [Pay the renewal invoice or change plans](https://docs.aivax.net/docs/pricing/product-pricing.md#subscription-renewal) to use the quotas included in your plan.
- **Decisions — Latest aliases select newer models.** `@liquid/d:latest`, `@nace-ai/drex:latest`, `@perplexity/pplx-decider:latest`, and `@perplexity/pplx-decider-flash:latest` now select their respective newer models, with different pricing and capabilities. Pin a canonical model name to keep a specific version; see [Semantic Decisions](https://docs.aivax.net/docs/data-processing/decisions.md).
- **Models — Solar Mini 4.5 stable name.** Use `@upstage/solar-mini4.5` instead of `@upstage/solar-mini4.5-preview`. The previous name remains available until January 15th, 2027; see [Models and gateway names](https://docs.aivax.net/docs/inference/ai-gateways/models-and-gateway-names.md).
- **Decisions — Drex Max pricing and deprecation.** Input pricing for `@nace-ai/drex-max` increases from US$0.06 to US$0.12 per million tokens, and the model is deprecated. Review pricing and migrate to a suitable model; Drex Max v2 supports text only and is not a replacement for image inputs. See [Semantic Decisions](https://docs.aivax.net/docs/data-processing/decisions.md).
- **Models — Direct GPT OSS pricing.** Direct route prices per million input/output/cached input tokens increase from US$0.15/0.60/0.075 to US$0.33/0.71/0.17 for GPT OSS 120B, and from US$0.075/0.30/0.037 to US$0.17/0.36/0.09 for GPT OSS 20B. Review your route and budget or choose another model; see [Models and gateway names](https://docs.aivax.net/docs/inference/ai-gateways/models-and-gateway-names.md).
- **Reranking — Voyage context limits.** The context limit for Voyage Rerank 3 and 3 Lite decreases from 32,768 to 32,000 tokens. Shorten inputs that exceed the new limit; see [Reranking](https://docs.aivax.net/docs/rag/reranking.md).

Fixes:

- **Conversations — Separate reasoning.** The timeline shows reasoning stored in assistant messages separately from answers and tool calls. See [Chat Completions](https://docs.aivax.net/docs/inference/chat-completions/concepts.md).
- **Chat Completions — Streaming token counts.** The final chunk includes available usage data when a response ends with tool calls. These tokens count toward applicable public API key limits. See [Chat Completions](https://docs.aivax.net/docs/inference/chat-completions/concepts.md).
- **Models — Capabilities and lifecycle metadata.** Corrected model capabilities, reasoning-effort options, release dates and preview or deprecation labels; see [Models and gateway names](https://docs.aivax.net/docs/inference/ai-gateways/models-and-gateway-names.md).
- **Reranking — Model information.** Cohere route price ranges and Jina per-document limits are now described correctly; see [Reranking](https://docs.aivax.net/docs/rag/reranking.md).

Changes:

- **Agentic Tests — Optional fast profile.** Choose the opt-in, text-only `fast` profile for evaluations; its judge returns a concise numeric summary in `reasoning` while preserving the existing score and outcome contract. See [Agentic Tests](https://docs.aivax.net/docs/inference/agentic-tests.md#evaluation-settings).
- **Billing — Welcome credit by plan.** The [one-time credit](https://docs.aivax.net/docs/pricing/product-pricing.md#subscription-welcome-credit) for your first paid subscription is now US$0.05 for Coder Lite and US$0.50 for Coder Plus. It remains US$1.00 for Pro, Max and Ultimate.
- **Subscriptions — Daily usage charts.** In **Usage and limits**, compare daily token counts by model and track the percentage of your [monthly quota](https://docs.aivax.net/docs/pricing/plans-and-limits.md#monthly-subscription-model-quota) used through each day of the current cycle.
- **Conversations — Timeline view.** The timeline replaces Chat mode in the conversation inspector and renders messages as you scroll. To search the entire record, use **Export as JSON**. See [Chat Completions](https://docs.aivax.net/docs/inference/chat-completions/concepts.md).
- **Models — Qwen 3.8 Flash Next.** Use `@qwen/qwen3.8-flash-next` for text, image and video inputs in [Chat Completions](https://docs.aivax.net/docs/inference/chat-completions/concepts.md).
- **Decisions — Agent evaluation and multimodal inputs.** Use `@langchain/raven-1` to evaluate agent runs or `@google/gemini-decision-2` for text, images, audio, video and documents. Liquid d1.3 also accepts images; see [Semantic Decisions](https://docs.aivax.net/docs/data-processing/decisions.md).
- **Decisions — New models and free options.** Added Liquid d1.3 and d1.3 Ultra, Nace Drex Max v2, Cloudflare Clef 2, Ant Digital LingDT Decision Fast 1.0, Baseten Groundhog 1, Microsoft Decision 1.1, Perplexity Decider v1.3 and Flash v1.3, and Baseten Mammoth 1. The Ant Digital and Perplexity options have zero base token prices; an account balance is still required. See [Semantic Decisions](https://docs.aivax.net/docs/data-processing/decisions.md).
- **Decisions — More media options.** Added documented image, audio, video or document support to selected models. See [Semantic Decisions](https://docs.aivax.net/docs/data-processing/decisions.md).
- **Decisions — Extraction and bounding boxes.** Use supported models to extract structured values or locate objects in images, including normalized box coordinates. See [Semantic Decisions](https://docs.aivax.net/docs/data-processing/decisions.md).
- **Reranking — Amazon Rerank 1.0.** Use `@amazon/rerank-v1` for text reranking with up to 1,000 documents per request; see [Reranking](https://docs.aivax.net/docs/rag/reranking.md).

## Tuesday, December 15th, 2026

Fixes:

- **Text inference — Cancellation and first output.** Chat Completions, Responses, and Messages cancel pending generation when AIVAX detects a client disconnect. Keep-alives do not extend the [180-second limit for the first model output](https://docs.aivax.net/docs/inference/chat-completions/streaming.md#pricing-and-limits).

## Monday, December 14th, 2026

Fixes:

- **Subscription models — Throughput.** Performance estimates in [AIVAX Coder](https://coder.aivax.net/#models) reflect recent model performance; billing and quota usage are unaffected.

Changes:

- **Console — Usage and limits in Account.** View your current plan, balance, storage and subscription usage in the Usage and limits tab of your account. The previous Usage page now opens that tab. See [Plans and limits](https://docs.aivax.net/docs/pricing/plans-and-limits.md).
- **AIVAX Coder — 48-hour model history.** Expand a model in the [comparison table](https://coder.aivax.net/#models) to compare throughput, latency, failed availability checks and savings for the selected plan over the last 48 hours. The charts mark [estimated values](https://docs.aivax.net/docs/inference/subscription-models/overview.md) with **≈**.
- **Chat Completions — Collection search and virtual Bash.** With a private API key, you can [search collections with `knowledge`](https://docs.aivax.net/docs/inference/chat-completions/processing-pipeline.md#rag) and [enable virtual Bash with `sandboxing`](https://docs.aivax.net/docs/tools/shell.md#enable-virtual-bash-for-one-request) for a single request, with or without an AI Gateway. Collection search requires `RagRead` permission.
- **Subscription models — DeepSeek V4.1 Flash 1214.** Use `@aivax-subscription/deepseek-v4.1-flash-1214` with your [subscription quota](https://docs.aivax.net/docs/inference/subscription-models/overview.md). The 1017 version remains available under its existing ID.
- **Models — DeepSeek V4.1 Flash 1214.** `@model-router/deepseek:latest` and `@model-router/deepseek:budget` now select `@deepseek/deepseek-v4.1-flash-1214` for [chat completions](https://docs.aivax.net/docs/inference/chat-completions/concepts.md). To keep the previous version and its pricing, specify `@deepseek/deepseek-v4.1-flash-1017`.
- **Models — DeepSeek V4.1 Flash 1214 Abliterated.** The catalog lists `@deepseek/deepseek-v4.1-flash-1214-abliterated` separately with the `Uncensored` capability. Check for an available [provider route](https://docs.aivax.net/docs/inference/routing/special-providers.md) before sending requests.
- **RAG — WebSocket import validation.** [JSONL imports](https://docs.aivax.net/docs/rag/documents.md#batch-import) can report document creation errors when a block reaches 300 nonblank lines or when you send `END`, rather than after each message. Use `progress.committed` to track saved lines and wait for `completed` before treating the import as successful.

## Sunday, December 13th, 2026

Fixes:

- **Accounts — Registration confirmation.** The console shows the [login key instructions](https://docs.aivax.net/docs/authentication.md#console-sign-in) only after the service confirms registration.
- **Models — Discount badges.** The [console catalog](https://console.aivax.net/dashboard/models) and model picker show the smallest available discount. The Relay badge compares the lowest Relay output price with the model’s base output price.

Changes:

- **Privacy — Account email delivery.** In addition to Brevo, Despacho and Resend may process your email address and message content to deliver sign-in links, account recovery emails and notifications. See [Data Processors](https://docs.aivax.net/docs/legal/third-party-processors.md).
- **Privacy — Optional analytics.** You can accept, reject or change analytics for the website, documentation and console registration in [Cookie settings](https://aivax.net/#cookie-settings). See the [privacy policy](https://docs.aivax.net/docs/legal/privacy-policy.md).

## Saturday, December 12th, 2026

Fixes:

- **Subscriptions — Upgrade credit.** Whether you or your partner changes your plan, the upgrade price credits the unused portion of each subscription payment in the current month, including earlier upgrades. See [Product pricing](https://docs.aivax.net/docs/pricing/product-pricing.md).
- **Billing — Payment confirmation.** Credit top-ups and one-time invoices paid near checkout expiry can still be confirmed if the payment notification is delayed. The checkout deadline stays the same. See [Product pricing](https://docs.aivax.net/docs/pricing/product-pricing.md).
- **Partners — Report dates.** Portfolio reports and client usage show the selected date range from the first load, with the past week selected by default. See [Partners](https://docs.aivax.net/docs/partners/partners.md).

Changes:

- **Models — Nex N2.5 Mini is deprecated.** If your requests or gateways use `@nex-agi/nex-n2.5-mini`, switch to an active model that supports your workload.

## Friday, December 11th, 2026

Breaking changes:

- **Billing — Unpaid invoices in account history.** Your invoice history shows unpaid invoices only for the first three days after creation; paid invoices remain visible. If an unpaid invoice is no longer listed, contact support before paying or retrying the payment.

Fixes:

- **Billing — Token price tiers.** For models with input-size pricing tiers, each model call with reported token usage is priced by its own input size, including when tools trigger multiple calls in one generation.

Changes:

- **Models — GPT-6.3 Astra.** Use `@openai/gpt-6.3-astra` for text, image, and file input with a 1,050,000-token context window. The `@model-router/openai:frontier` alias now selects GPT-6.3 Astra; use `@openai/gpt-6.2-astra` to stay on the previous version. See [Models and gateway names](https://docs.aivax.net/docs/inference/ai-gateways/models-and-gateway-names.md).

- **Billing — Payment details and exchange rate.** New checkout links identify what you are paying for and show the USD-to-BRL exchange rate used for the charge. See [Taxes on payments](https://docs.aivax.net/docs/pricing/product-pricing.md#taxes-on-payments).

- **Models — Abliterated variants.** The catalog lists the following variants with the `Uncensored` capability: `@z-ai/glm-5.3-abliterated`, `@z-ai/glm-5.3-flash-abliterated`, `@moonshotai/kimi-k3.1-pro-abliterated`, `@deepseek/deepseek-v4.1-flash-abliterated`, `@qwen/qwen4-45b-abliterated`, and `@huihui/qwen3.8-27b-abliterated`. Check each model's available providers before use, and select [Special routing](https://docs.aivax.net/docs/inference/routing/special-providers.md) if it lists only special providers.

- **Data processing — Translation and instruction refinement models.** [Translation](https://docs.aivax.net/docs/data-processing/translations.md) and [Instruction Refinement](https://docs.aivax.net/docs/data-processing/instruction-refinement.md) use a new set of models, so wording and suggestions may differ. The API formats stay the same, and charges still depend on the model and tokens used.

## Thursday, December 10th, 2026

Breaking changes:

- **Models — Pareto subscription routing.** The offer behind each alias can change, so supported inputs and settings may change with it; if your integration requires a specific capability, use a model ID that supports it instead of the alias. Both aliases can favor better value for the same quota based on observed response times and model quality. See [Subscription models](https://docs.aivax.net/docs/inference/subscription-models/overview.md).

- **Model catalog — Legacy free flag and rate-limit group removed.** The model catalog no longer includes `flags.isFree` or `rateLimitGroup`. To identify a free offer, check the applicable pricing tier of an available provider for explicit zero input and output prices and no nonzero cached-input or audio prices.

Fixes:

- **Inference — Provider fallback for rejected input.** When an integrated provider rejects a request with `422`, AIVAX can try another eligible provider for that request without affecting routing for other requests. See [Provider routing](https://docs.aivax.net/docs/inference/routing/setup-routing.md).

Changes:

- **Inference — Free model offers.** Zero-priced provider routes remain listed, and the console marks models with a free offer. Requests routed to a zero-priced tier are subject to 10% of the usual request rate limit.

- **Partners — Provider offers.** Inference providers interested in offering models can contact AIVAX for an integration review. The [Providers guide](https://docs.aivax.net/docs/partners/providers.md) describes how to apply and what the catalog must contain; applying does not activate routing.

- **Image generation — Model-specific reference limits.** The model catalog reports `maxReferenceImages` to help clients stay within each model's supported reference-image limit. See [Image generation limits](https://docs.aivax.net/docs/generations/images.md#pricing-and-limits).
- **Image generation — New models.** Nano Banana 3, FLUX 3.1 Image, Stable Diffusion 3.5 Large, Stable Image Core, and Lightning Image Turbo are available for image generation. See [Image generation](https://docs.aivax.net/docs/generations/images.md).
- **Audio transcription — New models.** Use MAI-Transcribe 2.5, Cohere Transcribe 2, Transcribe 2 Nano, and Whisper Large V3 Turbo for audio transcription. See [Audio transcription](https://docs.aivax.net/docs/generations/audio-transcriptions.md).
- **Speech synthesis — New models.** Use AssemblyAI TTS 1.1, Qwen3 TTS 1.7B, Qwen Audio 3.1 TTS Plus, MAI Voice 2.1 and 2.1 Flash, Deepgram Flux TTS and Aura 2, and MiniMax Speech 2.8 HD and Turbo. See [Speech synthesis](https://docs.aivax.net/docs/generations/speech.md).

## Wednesday, December 9th, 2026

Breaking changes:

- **Models — Step 5 Preview removed from subscription models.** `@aivax-subscription/step-5-preview` is no longer in the subscription model catalog and requests naming it are rejected. Use `@aivax-subscription/qwen4-max`, which shares the same monthly quota, or another subscription model; `@stepfun/step-5` remains available as a regular integrated model charged to the account balance. See [Subscription models](https://docs.aivax.net/docs/inference/subscription-models/overview.md).

Fixes:

- **Models — Output limits for subscription models.** The model catalog reports the total window as 500,000 input tokens plus the model's output budget. Output is capped at 262,144 tokens per generation, or the model's lower output limit. See [Subscription models](https://docs.aivax.net/docs/inference/subscription-models/overview.md).

Changes:

- **Console — Account verification status.** Check whether your account is verified under **My account → Account information → Account verification**. See [Verified accounts](https://docs.aivax.net/docs/pricing/plans-and-limits.md#verified-accounts) for eligibility.

- **Partners — Managed client accounts.** Authorized partners can review client account status, manage plans, review reports and invoices, and earn commissions on eligible paid subscriptions while clients retain ownership. Partner-initiated paid plan purchases or changes may charge the client's saved payment method; see [Partners](https://docs.aivax.net/docs/partners/partners.md).
- **Legal — Terms of Use and Privacy Policy updated (Revision 1.6).** Added clauses covering AIVAX Partners, managed client accounts, subscription management, and unlinking. See [Terms of Use](https://docs.aivax.net/docs/legal/terms-of-service.md) and [Privacy Policy](https://docs.aivax.net/docs/legal/privacy-policy.md).
- **Models — Qwen 4 Max in subscription models.** Use `@aivax-subscription/qwen4-max` to run Qwen 4 Max on the plan's monthly subscription model quota instead of the account balance. It shares the quota with the other subscription models; see [Subscription models](https://docs.aivax.net/docs/inference/subscription-models/overview.md).
- **Billing — Credit top-up minimum.** The minimum is now the USD equivalent of R$5.00 before fees and taxes, instead of a fixed US$3.00. The dashboard shows the current minimum; see [Credit top-ups](https://docs.aivax.net/docs/pricing/product-pricing.md#credit-top-ups).
- **Inference — More routing options.** The Models page shows available routes and per-token prices for supported models. Some Gemini routes charge for input tokens, including cached input, with no charge for output tokens; see [Special providers](https://docs.aivax.net/docs/inference/routing/special-providers.md) for how to select a route.

## Sunday, December 6th, 2026

Breaking changes:

- **Decisions — Julia-1 removed.** `@supersonic-labs/julia-1` and its `@supersonic-labs/julia:latest` alias are no longer in the semantic decision catalog, and requests that name them are rejected. Select another model from `GET /api/v1/information/decisions-models.json`, or send `@aivax/auto-lite` for automatic selection; see [Semantic Decisions](https://docs.aivax.net/docs/data-processing/decisions.md).
- **Plans — Daily semantic decision allowance removed.** Semantic decisions are now billed at normal per-input-token rates on every plan, and no decision model reports `subscriptionUsage: true`. The daily allowances for RAG embeddings, Reflex reranking, and Fetch and OCR extraction are unchanged; see [Included daily subscription allowances](https://docs.aivax.net/docs/pricing/plans-and-limits.md#included-daily-subscription-allowances).

Changes:

- **Models — Qwen4 35B A3B.** Use `@qwen/qwen4-35b-a3b` for multimodal reasoning with text, image, and video input and a 1M-token context window; see [Models and gateway names](https://docs.aivax.net/docs/inference/ai-gateways/models-and-gateway-names.md).

## Saturday, December 5th, 2026

Changes:

- **Models — MiniMax M4.** Use `@minimax/m4` for multimodal reasoning with text, image, and video input, or choose `@aivax-subscription/minimax-m4` to use the subscription quota; see [Models and gateway names](https://docs.aivax.net/docs/inference/ai-gateways/models-and-gateway-names.md) and [Subscription models](https://docs.aivax.net/docs/inference/subscription-models/overview.md).

## Friday, December 4th, 2026

Breaking changes:

- **Models — MiniMax latest router updated.** `@model-router/minimax:latest` now selects MiniMax M4 instead of MiniMax M3.1 Flash, with different pricing and model behavior. Use `@minimax/m3.1-flash` to keep the previous model; see [Models and gateway names](https://docs.aivax.net/docs/inference/ai-gateways/models-and-gateway-names.md).

Fixes:

- **Inference — Failover for file inputs.** AIVAX can route a request to another eligible provider when the first cannot accept its file input. If none can accept it, the error identifies unsupported input when that reason is known; see [Provider routing](https://docs.aivax.net/docs/inference/routing/setup-routing.md).

Changes:

- **Account — Usage by API key.** In **My account → API Keys**, copy each key's ID and see billed usage attributed to it in the last 24 hours and in the current calendar month; charges not attributed to the key are not included. See [Manage keys](https://docs.aivax.net/docs/authentication.md#manage-keys).
- **Plans — Coder plan storage.** Coder Lite and Coder Plus have separate storage quotas rather than using the Free plan's quota; uploads beyond those quotas remain accepted and are not billed separately. See [Coding plans](https://docs.aivax.net/docs/pricing/coding-plans.md).
- **RAG — Document limits by plan.** Pro allows 100× the Free per-account document limit and 50× the Free per-collection limit; Max and Ultimate have no per-account cap and allow 250× and 500× the Free per-collection limit. Creating a document after a limit is reached returns `400 Bad Request`; delete documents or upgrade to continue. See [Plans and limits](https://docs.aivax.net/docs/pricing/plans-and-limits.md#rag-and-collections).

## Thursday, December 3rd, 2026

Changes:
- **OAuth — Choose which account to authorize.** Use **Switch account** on the consent screen to choose a saved account or sign in with a different account. After signing in, you return to the same authorization request; see [OAuth](https://docs.aivax.net/docs/oauth.md).

## Wednesday, December 2nd, 2026

Breaking changes:

- **Chat clients — Previous messaging webhook URLs stop working.** Since December 1st, webhook URLs without the integration key are rejected for Telegram, Z-API, Evolution API, and Kapso. Copy the current URL from the integration settings and update it in the provider, or use **Update hooks** for Telegram; see [Webhook URLs](https://docs.aivax.net/docs/inference/chat-clients/integrations.md#webhook-urls).
- **Decisions — The model catalog includes automatic routers by default.** `@aivax/auto` and `@aivax/auto-lite` report `null` token prices because the selected model determines the price. If your client requires numeric prices, use `?includeRouters=false`; see [Semantic Decisions](https://docs.aivax.net/docs/data-processing/decisions.md#discover-models-programmatically).

Fixes:

- **Batch — Rejected workflow items.** Items rejected because of their input finish with an execution error without pausing the workflow. See [Batch workflows](https://docs.aivax.net/docs/inference/batch/workflows.md).
