Source: https://docs.aivax.net/docs/legal/changelogs.html

# Changelogs

Changes to AIVAX products, services, and the public API.

This page lists the changes from the last 14 days. Older entries are kept in the [changelog archive](https://github.com/aivaxlabs/docs/blob/master/archive/changelogs.md).

## Upcoming changes

Announced changes that take effect on a future date and may require action.

No upcoming changes are announced.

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
- **Subscription models — Pareto routing.** [Pareto High and Low](https://docs.aivax.net/docs/inference/subscription-models/overview.md) now weigh model intelligence and value for the same quota together, with High prioritizing intelligence and Low prioritizing value. Both can select the same model, so use a specific model ID if you need particular capabilities.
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

- **Models — Abliterated variants.** The catalog lists the following variants with the `Uncensored` capability: `@z-ai/glm-5.3-abliterated`, `@z-ai/glm-5.3-flash-abliterated`, `@moonshotai/kimi-k3.1-pro-abliterated`, `@deepseek/deepseek-v4.1-flash-abliterated`, `@qwen/qwen4-45b-abliterated`, and `@qwen/qwen3.8-27b-abliterated`. Check each model's available providers before use, and select [Special routing](https://docs.aivax.net/docs/inference/routing/special-providers.md) if it lists only special providers.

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

- **Image generation — Model-specific reference limits.** The model catalog reports `maxReferenceImages` to help clients stay within each model's supported reference-image limit. See [Image generation limits](https://docs.aivax.net/docs/generations/images.md#pricing-limits-and-errors).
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
- **Billing — Welcome credit for new subscribers.** After your first paid AIVAX subscription is confirmed, US$1.00 is added to your account balance for usage. The credit is not charged and does not generate a service invoice; see [Subscription welcome credit](https://docs.aivax.net/docs/pricing/product-pricing.md#subscription-welcome-credit).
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

## Tuesday, December 1st, 2026

Breaking changes:

- **Models — Previous model names rejected.** Model names replaced in the November 1st, 2026 renaming, decision aliases without `:latest`, `@x-ai/grok-imagine-pro` and `@microsoft/mai-image-2.5-flash` are now rejected, and saved AI gateways that still store a previous language model name fail until updated. Gateways that store a previous image model name can no longer be saved, and their chat image tool switches to `@black-forest-labs/flux-schnell`; replace previous names with the ones returned by the model catalogs, as shown in the [November 1st, 2026 entry](https://github.com/aivaxlabs/docs/blob/master/archive/changelogs.md#sunday-november-1st-2026). Speech, transcription, realtime, and image-generation requests also accept the public catalog name only.

Fixes:

- **Account — Reference dates for monthly usage invoices.** Invoices created from a monthly usage report show the billed month separately from the issue and payment dates.

Changes:

- **Account — Invoices for offline payments.** Manual invoices issued for payment outside AIVAX appear under **Analytics → Invoices** without an online payment link. After payment is recorded, look for **Receipt** next to the invoice.

## Monday, November 30th, 2026

Breaking changes:

- **Models — OpenAI subscription models removed.** `@aivax-subscription/gpt-6.2-astra`, `@aivax-subscription/gpt-6.2-sol` and `@aivax-subscription/gpt-6-luna` are no longer available; requests and saved AI gateways that still use them fail until updated to another [subscription model](https://docs.aivax.net/docs/inference/subscription-models/overview.md) or to the integrated `@openai/gpt-6.2-astra`, `@openai/gpt-6.2-sol` and `@openai/gpt-6-luna` models.

Fixes:

- **Models — Claude model lookup.** Avi's **Auto fill** and the `name` filter on `GET /api/v1/information/models.json` accept `claude-sonnet-5.5` and `claude-sonnet-5-5` for `@anthropic/claude-5.5-sonnet`. See [Models and gateway names](https://docs.aivax.net/docs/inference/ai-gateways/models-and-gateway-names.md).

Changes:

- **Account — Structured notifications.** Notifications now show structured details in a dashboard modal, which opens automatically when unread notifications are available. Opening the modal marks the notifications in the list as read.
- **Decisions — Automatic model selection.** Use `@aivax/auto-lite` for the lowest-priced available model that accepts your input, or `@aivax/auto` to prioritize an input price near $0.50 per million tokens. Usage follows the selected model’s pricing and allowance. See [Automatic model selection](https://docs.aivax.net/docs/data-processing/decisions.md#automatic-model-selection).

## Sunday, November 29th, 2026

Changes:

- **Models — Subscription model retries.** When the provider that serves subscription models fails before it starts answering, AIVAX retries that provider before returning the error, instead of failing the request immediately. See [Subscription models](https://docs.aivax.net/docs/inference/subscription-models/overview.md).
- **Models — New subscription models.** Adds `@aivax-subscription/gpt-6.2-astra`, `@aivax-subscription/gpt-6.2-sol` and `@aivax-subscription/gpt-6-luna` to the subscription model catalog. See [Subscription models](https://docs.aivax.net/docs/inference/subscription-models/overview.md).
- **Decisions — Bison 1.** Adds `@baseten/bison-1`, with a 32K context, image input, and yes/no, multiple-choice, and score questions. See [Discover models programmatically](https://docs.aivax.net/docs/data-processing/decisions.md#discover-models-programmatically).
- **Account — Token counts for subscription models.** The Usage page shows each model’s input tokens, cached tokens, and output tokens alongside its share of subscription usage when the provider reports token usage.

## Saturday, November 28th, 2026

Breaking changes:

- **RAG — Document updates enforce reference and tag limits.** Updating a document with **Create or Update Document** or the **Index Documents (JSONL)** upload now returns a validation error when its reference exceeds 64 characters or it has more than 128 tags, and an upload with an invalid line saves none of its documents. Send the reference and tags within these limits with each update; see [Anatomy of a document](https://docs.aivax.net/docs/rag/documents.md#anatomy-of-a-document).

## Friday, November 27th, 2026

Breaking changes:

- **Plans — Smaller subscription model quotas on Enterprise plans.** The monthly subscription model quota is reduced on Pro, Max, and Ultimate, effective immediately for the current cycle: about 40% less on Pro and Max and half on Ultimate, which now includes 10× the Pro quota (was 12.5×) while Max still includes 5×. See the updated estimates in [Subscription models](https://docs.aivax.net/docs/inference/subscription-models/overview.md#available-models). Requests above the new quota return `429 Too Many Requests`; for more subscription model usage, see the new coding plans. See [Monthly subscription model quota](https://docs.aivax.net/docs/pricing/plans-and-limits.md#monthly-subscription-model-quota).

Changes:

- **Plans — Coding plans.** Coder Lite ($8/month) and Coder Plus ($39/month) include 3× and 15× the Pro subscription model quota with higher inference limits than Free, no service fee on credit top-ups, and keep the Free limits for other resources; subscribe through the subscriptions API, and read the plan type from `planType` in `GET /api/v1/accounts`. See [Coding plans](https://docs.aivax.net/docs/pricing/coding-plans.md).
- **Plans — Verified accounts.** Accounts that have had a paid plan, or that are at least 30 days old and added at least $10 in credits, become verified and get higher Free inference limits and no input context cap; `GET /api/v1/accounts` reports `isVerified`. See [Verified accounts](https://docs.aivax.net/docs/pricing/plans-and-limits.md#verified-accounts).
- **Documentation — New Pricing section.** Plans and limits, coding plans, product pricing, and Data Sharing are now grouped under [Pricing](https://docs.aivax.net/docs/pricing/plans-and-limits.md); previous page addresses redirect to the new ones.
- **Legal — Terms of Use and Privacy Policy revision 1.5.** The [Terms of Use](https://docs.aivax.net/docs/legal/terms-of-service.md) now set an aggregate liability limit, extend indemnification to your choice of models, providers, and routing options, and allow AIVAX to suspend routing to a provider after a security incident, which can make models that depend on it unavailable. The [Privacy Policy](https://docs.aivax.net/docs/legal/privacy-policy.md) and [Data Processors](https://docs.aivax.net/docs/legal/third-party-processors.md) state that provider data-handling classifications, such as zero data retention, are declared by each provider.
- **Models — New subscription model.** Adds `@aivax-subscription/glm-5.4`, Z.ai's GLM-5.4, to the subscription model catalog. See [Subscription models](https://docs.aivax.net/docs/inference/subscription-models/overview.md).
- **Plans — Larger RAG embedding allowances.** The daily allowance for RAG search and insertion embeddings is now 25× the Free allowance on Pro (was 15×), 500× on Max (was 50×), and 2,500× on Ultimate (was 100×); the Free allowance is unchanged. See [Included daily subscription allowances](https://docs.aivax.net/docs/pricing/plans-and-limits.md#included-daily-subscription-allowances).
- **Plans — Live subscription model metrics.** The [Pricing page](https://aivax.net/pricing) now shows each subscription model's throughput, latency, uptime and estimated included usage per plan over the last 24 hours, with a trend for each, and lets you pick the plan to compare.

## Thursday, November 26th, 2026

Fixes:

- **Inference — `prompt_tokens` includes cached input.** In chat completions, `usage.prompt_tokens` counts the full input, including `prompt_tokens_details.cached_tokens`, as in the OpenAI format, so `total_tokens` equals `prompt_tokens` plus `completion_tokens`. If you added `cached_tokens` to `prompt_tokens`, stop adding it. See [Caching](https://docs.aivax.net/docs/inference/chat-completions/caching.md).

Changes:

- **Models — Speed of subscription models.** Subscription models now show their measured throughput (tokens per second, including reasoning) and latency (seconds to the first token) on the [Models page](https://aivax.net/models) and in the model catalog.

## Wednesday, November 25th, 2026

Changes:

- **Inference — Async generations.** Add `"async": true` to chat completions, Responses, Messages, data processing, image and speech generation, transcription, Agentic Test, reranking, web search, and web fetch requests to queue them: the API answers with HTTP `202` and an ID, and you fetch the stored result or receive a webhook when it is done. Manage queued items under `/api/v1/async-generations`; streaming requests and public API keys cannot be queued. See [Async generations](https://docs.aivax.net/docs/inference/batch/async-generations.md).

## Tuesday, November 24th, 2026

Breaking changes:

- **Image generation — Grok Imagine Pro and MAI-Image-2.5 Flash removed.** `@x-ai/grok-imagine-pro` and `@microsoft/mai-image-2.5-flash` are no longer in the catalog. Until December 1st, 2026, requests and gateways that name them are served by `@x-ai/grok-imagine-image-2.0` and `@microsoft/mai-image-2.7-flash`, at those models' prices; update them before that date. See [Image generation](https://docs.aivax.net/docs/generations/images.md).

Changes:

- **Image generation — New models.** Adds `@microsoft/mai-image-2.7` ($0.029 per output image plus $0.025 per reference image per output), `@microsoft/mai-image-2.7-flash` ($0.008 plus $0.008), `@bytedance/seedream-5.5` ($0.035 plus $0.008), `@minimax/minimax-h3-image` ($0.004 plus $0.006) and `@minimax/minimax-h3-image-highspeed` ($0.008 plus $0.013). All of them support reference-image editing. See [Image generation](https://docs.aivax.net/docs/generations/images.md).
- **Image generation — Older models deprecated.** `@microsoft/mai-image-2.6`, `@microsoft/mai-image-2.6-flash` and `@openai/gpt-image-2` are now marked as deprecated. They keep working for now; move to `@microsoft/mai-image-2.7`, `@microsoft/mai-image-2.7-flash` or `@openai/gpt-image-2.6-flare`.
- **Image generation — Qwen Image 2.1 price update.** `@qwen/qwen-image-2.1` now costs $0.042 per output image, down from $0.06, plus $0.035 per reference image per output, down from $0.13.

## Monday, November 23rd, 2026

Changes:

- **Inference — Responses and Anthropic Messages endpoints.** Adds `POST /v1/responses` (also `/api/v1/responses`), following the Open Responses specification and compatible with OpenAI Responses API clients, and `POST /v1/messages` (also `/api/v1/messages`), compatible with the Anthropic Messages API, its SDKs and Claude Code. Both accept an integrated model name or an AI Gateway as `model`, support streaming, function tools, images, files and reasoning, and are billed like chat completions. The Responses endpoint is stateless, so send the full conversation in `input`. The `x-api-key` header is also accepted for authentication.
- **Observability — Improved conversation search.** Free-text search can now be combined with filters in `GET /api/v1/conversations`, which also accepts `--id`, `--token` and `--rid` filters and returns `conversationToken` and `requestId`. The CLI `conversations list` command adds `--search`, `--id`, `--token` and `--request-id`.

## Friday, November 20th, 2026

Changes:

- **Account — Monthly subscription model quota renewal.** The monthly subscription model quota now renews one month after its first use in each cycle instead of on the 1st of each month. `resetAt` in the account balance response shows the next renewal.
- **Models — New subscription models.** Adds `@aivax-subscription/qwen3.8-max`, `@aivax-subscription/step-5-preview`, and `@aivax-subscription/grok-4.7` to the subscription model catalog. See [Subscription models](https://docs.aivax.net/docs/inference/subscription-models/overview.md).
- **AI gateways — Internet access toggle for the virtual Bash tool.** AI gateway settings now include an **Allow internet access** option for the virtual Bash tool, enabled by default. Disable it to run commands fully offline.
