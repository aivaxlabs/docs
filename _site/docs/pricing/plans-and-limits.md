Source: https://docs.aivax.net/docs/pricing/plans-and-limits.html

# Plans and Limits

AIVAX has a **Free** plan and three Enterprise plans: **Pro**, **Max**, and **Ultimate**. [Coding plans](https://docs.aivax.net/docs/pricing/coding-plans.md) are a separate line focused on subscription model usage. The current plan controls model access, account and product rate limits, storage quota, retention periods, and included daily service allowances. Every plan limit is listed on this page; product pages link here instead of repeating the values.

For subscription prices, see the [AIVAX pricing page](https://aivax.net/pricing). Coding plan prices and limits are listed in [Coding plans](https://docs.aivax.net/docs/pricing/coding-plans.md).

An em dash (`—`) means the plan does not impose a limit, and `Not available` means the feature is unavailable on the plan. Model, gateway, provider, or product-specific limits may still apply. Limits that are the same on every plan, such as file sizes or results per request, are listed below.

## How do these limits work?

### Which limit do you hit first?

A request must fit every applicable limit. For integrated text models, the plan can cap both requests per minute (RPM) and input tokens per minute (TPM). Free also limits input tokens per hour and requests per day. If you reach the hourly token limit, waiting for the minute window to clear may not be enough. A request can exceed the token limit while there are still requests left in the minute, or exceed the daily limit even after the minute window clears.

Take a Pro account using an integrated model in the `Common` [rate-limit group](#account-limits): **150 requests and 20 million input tokens per minute**. In each example, assume all requests fall within the same minute window, no other traffic uses the account, and each prompt fits the model's context window:

- **Many short prompts.** At 1,000 input tokens each, 150 requests use only 150,000 tokens. The 151st request would hit the request limit, not the token limit.
- **Fewer long prompts.** At 200,000 input tokens each, 100 requests use all 20 million tokens. Another request of that size would hit the token limit even though the account is below 150 requests.

The unit depends on the operation. Sending ten documents in one [classification](#data-processing) request counts as ten documents, not one. And if two workers use different API keys on the same account, they still share the account's limits. [Public API keys](#public-api-keys) also have limits per key and per remote address.

### Not every limit controls request rate

A [context window](https://docs.aivax.net/docs/inference/chat-completions/limits.md#context-window) limits what fits in one model request, not how many input tokens you can send over a minute. Waiting won't make an oversized prompt fit. [Background work](#batch-and-agentic-tests) has separate limits: a batch workflow paused by its daily processing quota resumes after the window resets; an async generation above the hourly queueing limit is rejected at submission.

[Storage quotas](#account-limits) measure how much data the account keeps, while retention periods determine how long records such as conversation logs remain available. Neither increases the rate at which you can send requests.

[Daily service allowances](#included-daily-subscription-allowances) determine what's included in your plan, not how fast you can use it. Once a service's daily allowance runs out, further use is billed at normal rates. The [monthly subscription model quota](#monthly-subscription-model-quota) works differently: when it runs out, requests to subscription models return `429` instead of charging your credit balance.

### Concurrent generation limits

Requests per minute measure how often you send requests. Concurrency limits how many generations can run at once. Each row below is a separate limit, and every API key on the same account shares it.

| Model group | Free | Pro | Max | Ultimate | Coder Lite | Coder Plus |
| --- | --- | --- | --- | --- | --- | --- |
| Global | 3 | 30 | 60 | 250 | 5 | 5 |
| BYOK | 4 | 50 | 150 | 1,000 | 10 | 10 |
| Subscription | Not available | 6 | 8 | 12 | 4 | 8 |

- **Global:** models provided by AIVAX and billed to your credit balance.
- **BYOK:** requests that use your own provider API key configured on the gateway.
- **Subscription:** [subscription models](https://docs.aivax.net/docs/inference/subscription-models/overview.md), included in the plans that come with a monthly subscription model quota. Free has no quota, so these models are not available there.

[Verified Free](#verified-accounts) accounts use 5 Global and 10 BYOK concurrent generations; subscription models remain unavailable on Free.

For example, if four subscription generations are running on Coder Lite, a fifth request to a subscription model waits for one to finish, even if you're below the per-minute limit. This wait adds to the time before you see the first token. Each model group has its own limit: a request to a Global model on the same account is not blocked by the subscription limit.

If the wait times out, the request fails with `429 Too Many Requests`. To keep interactive requests from waiting behind background work, set your agents' combined parallelism below the account limit.

### What to do when you get a 429

Read the error message before retrying. A rate limit, too many simultaneous generations, and an exhausted subscription model quota can all return `429 Too Many Requests`, but they require different responses:

- **Rate limit:** Spread requests over time. If you're hitting the token limit, shorten prompts or send fewer long requests per minute. For a daily cap, wait until the daily window allows more requests. For automatic retries, honor `Retry-After` if present; otherwise, use increasing delays with a small random offset (jitter), and cap the number of retries.
- **Simultaneous generations:** Let some generations finish and reduce how many you run in parallel. Check the [concurrent generation limits](#concurrent-generation-limits) for the model group you're using.
- **Subscription quotas paused:** Check your [renewal payment](https://docs.aivax.net/docs/pricing/product-pricing.md#subscription-renewal). Pay the invoice or wait for a plan change to take effect before retrying.
- **Monthly quota exhausted:** Wait for the quota to renew or explicitly choose another model. Regular models are billed to your credit balance; retrying the same subscription model won't restore its quota.

## Account limits

| Limit | Free | Pro | Max | Ultimate |
| --- | --- | --- | --- | --- |
| **Inference** |  |  |  |  |
| Model access | Low-price models | All models | All models | All models |
| Integrated model requests | 20/min and 500/day | 150/min | 1,000/min | — |
| Integrated model input tokens | 1,000,000/min and 40,000,000/hour | 20,000,000/min | 150,000,000/min | — |
| BYOK requests | 30/min | 150/min | 1,000/min | — |
| Maximum context | 64,000 input tokens | — | — | — |
| Monthly subscription model quota | Not available | Included | Included | Included |
| **Account and support** |  |  |  |  |
| Storage quota | 30 MB | 2 GB | 10 GB | 20 GB |
| Cost per excess GB | Not available | $0.50/GB/month | $0.30/GB/month | $0.20/GB/month |
| Conversation retention | 2 hours | 2 days | 14 days | 30 days |
| RAG search history retention | 2 hours | 3 days | 14 days | 30 days |
| Service fee on credit top-ups | 5% (minimum $0.20) | None | None | None |
| Support level | Email | Priority | Priority | Dedicated |

The Free values in this table apply to unverified accounts; [verified accounts](#verified-accounts) get higher inference limits.

RAG search history is the list of searches shown in [RAG Observability](https://docs.aivax.net/docs/rag/observability.md#search-history).

Integrated model requests are limited by both request count and input tokens. Model rate-limit groups adjust the request-count thresholds:

| Rate-limit group | Threshold multiplier |
| --- | --- |
| Common | 1.0x |
| Discounted | 0.5x |
| Low | 0.3x |
| Free | 0.1x |

For example, a Pro account normally has 150 integrated-model requests per minute. With a `Discounted` model group, the adjusted threshold is 75 requests per minute.

BYOK requests use a provider key configured on the gateway and count toward the plan's BYOK limit.

Rate limits are shared across all API keys of the same account. A request that would exceed an active window returns `429 Too Many Requests`; pace requests and use bounded retries with backoff.

Custom accounts have limits agreed with the AIVAX team.

## Verified accounts

An account becomes verified when it has or had a paid plan, or when it is at least 30 days old and has added at least $10 in paid credits. Verification is applied automatically and is kept afterward. `GET /api/v1/accounts` reports it in `isVerified`.

Verified accounts on Free get higher inference limits. [Coding plans](https://docs.aivax.net/docs/pricing/coding-plans.md) build on these limits:

| Limit | Free | Verified Free |
| --- | --- | --- |
| Integrated model requests | 20/min and 500/day | 30/min and 3,000/day |
| Integrated model input tokens | 1,000,000/min and 40,000,000/hour | 3,000,000/min and 100,000,000/hour |
| BYOK requests | 30/min | 50/min |
| Maximum context | 64,000 input tokens | — |

Every other Free limit stays the same.

## Product limits

Account-wide rate limits are shared across the account's API keys. An API request rejected for exceeding one of these rate limits returns `429 Too Many Requests`. Request validation and session limits are separate and apply as described below.

### RAG and collections

| Limit | Free | Pro | Max | Ultimate |
| --- | --- | --- | --- | --- |
| Collections | 5 | 100 | 1,000 | — |
| Documents per account | 2,000 | 200,000 | — | — |
| Documents per collection | 1,000 | 50,000 | 250,000 | 500,000 |
| Searches | 20/min | 300/min | 1,500/min | 3,000/min |
| Reranking requests | 30/min | 500/min | 3,000/min | — |
| Reflex processing time | 30 minutes/day | 3 hours/day | 12 hours/day | — |
| Document insertions | 500/day | 5,000/day | 50,000/day | — |
| Media Injector files | 2/day | 20/day | 250/day | 1,000/day |

The reranking request limit applies to the [reranking endpoint](https://docs.aivax.net/docs/rag/reflex.md) and to RAG searches that use a reranker. Document limits count stored documents; updating an existing document is not affected. Once a limit is reached, creating a document returns `400 Bad Request`. See [Collections](https://docs.aivax.net/docs/rag/collections.md), [Documents](https://docs.aivax.net/docs/rag/documents.md), and [Reflex](https://docs.aivax.net/docs/rag/reflex.md).

| JSONL import | Free | Pro | Max | Ultimate |
| --- | --- | --- | --- | --- |
| Multipart lines (fewer than) | 1,000 | 5,000 | 100,000 | 1,000,000 |
| WebSocket lines (up to) | 10,000 | 50,000 | 1,000,000 | 10,000,000 |

Multipart imports count all lines, including blank lines, and must stay **below** the listed limit. For example, a Free plan file can contain at most 999 lines. WebSocket imports count nonblank lines, including invalid lines but excluding `END`, and accept **up to and including** the listed limit.

If the account reaches the daily insertion limit, wait for the window to reset or upgrade the plan. Search cursors expire after 10 minutes without use.

### Data processing

Remote file downloads are limited to **5 MB per file** on every plan. For `@cloudflare/clef` and `@cloudflare/clef-flash`, keep each image under about 300 KB before encoding and the text in `state` under roughly 2,000 tokens.

| Limit | Free | Pro | Max | Ultimate |
| --- | --- | --- | --- | --- |
| Text-classification documents | 30/min and 300/day | 500/min | 2,500/min | 10,000/min |
| Extraction, summarization, and instruction refinement documents | 10/min and 300/day | 100/min | 1,000/min | 2,500/min |
| Text-segmentation documents | 10/min and 100/day | 300/min | 1,000/min | 2,500/min |
| Translation requests | 30/min and 300/day | 100/min | 1,000/min | 2,500/min |
| Media description requests | 10/min and 30/hour | 40/min | 100/min | 200/min |
| Semantic decision requests | 10/min | 30/min | 200/min | — |

Classification, extraction, summarization, and segmentation limits count every item in the request's `documents` array; extraction, summarization, and instruction refinement share one quota. Translation, media description, and semantic decision limits count HTTP requests. See [Classification](https://docs.aivax.net/docs/data-processing/classification.md), [Extraction](https://docs.aivax.net/docs/data-processing/extraction.md), [Summarization](https://docs.aivax.net/docs/data-processing/summarization.md), [Instruction Refinement](https://docs.aivax.net/docs/data-processing/instruction-refinement.md), [Text segmentation](https://docs.aivax.net/docs/data-processing/text-segmentation.md), [Translations](https://docs.aivax.net/docs/data-processing/translations.md), [Media descriptions](https://docs.aivax.net/docs/data-processing/media-descriptions.md), and [Semantic Decisions](https://docs.aivax.net/docs/data-processing/decisions.md).

### Speech

| Limit | Free | Pro | Max | Ultimate |
| --- | --- | --- | --- | --- |
| Standalone text-to-speech requests | 3/min and 40/hour | 20/min | 100/min | 300/min |
| Standalone audio-transcription requests | 3/min and 40/hour | 20/min | 100/min | 300/min |

Text-to-speech and transcription have separate quotas with the same values. Decoded audio is limited to 75 MB per request. [Voice Sessions](https://docs.aivax.net/docs/inference/voice-session.md) are not subject to these standalone quotas. See [Text-to-speech](https://docs.aivax.net/docs/generations/speech.md) and [Speech-to-text](https://docs.aivax.net/docs/generations/audio-transcriptions.md).

### Built-in tools and web search

| Limit | Free | Pro | Max | Ultimate |
| --- | --- | --- | --- | --- |
| Web search | 15/day | 500/day | 4,000/day | 10,000/day |
| X/Twitter search | Not available | 200/day | 3,000/day | 10,000/day |
| Document and web page generation | 5/day | 500/day | 15,000/day | 50,000/day |
| Image generation and editing | 5/day | 150/day | 1,500/day | 5,000/day |
| General service actions | 30/day | 2,500/day | 30,000/day | 100,000/day |
| Bash commands | 300/hour | 30,000/hour | 100,000/hour | — |

The image generation limit is shared by the built-in tool, the [image generation API](https://docs.aivax.net/docs/generations/images.md), and the [Media generation MCP](https://docs.aivax.net/docs/mcp-utilities/media-generation-mcp.md). See [Built-in tools](https://docs.aivax.net/docs/tools/builtin-tools.md), [Web Search](https://docs.aivax.net/docs/web-foundation/web-search.md), and [Shell](https://docs.aivax.net/docs/tools/shell.md).

### Image generation

Each data URI can contain up to 8 MB of image data. The REST API accepts up to 16 reference images per request. The image model catalog reports a model-specific `maxReferenceImages` limit; zero means the model does not accept references. Use the lower of the two limits to avoid a provider rejection. `count` generates 1 to 4 images per prompt. Output width and height must each be between 64 and 4096 pixels; `quality` must be an integer from 1 to 100. See [Image Generation](https://docs.aivax.net/docs/generations/images.md#pricing-and-limits).

See [Built-in tools and web search](#built-in-tools-and-web-search) for the shared daily limit.

### Media generation MCP

The `generate_image` tool accepts up to four public HTTP(S) reference image URLs per call. Data URIs are not accepted. Use the lower of four and the model limit reported by `list_models`; zero means the model does not accept references. See [Media Generation MCP](https://docs.aivax.net/docs/mcp-utilities/media-generation-mcp.md) and [Built-in tools and web search](#built-in-tools-and-web-search) for the shared daily limit.

### Batch and Agentic Tests

| Limit | Free | Pro | Max | Ultimate |
| --- | --- | --- | --- | --- |
| Batch workflow items processed | 500/day | 25,000/day | 250,000/day | — |
| New Agentic Test runs | 5/min | 20/min | 100/min | — |
| Concurrent Agentic Test runs | 1 | 4 | 6 | 8 |
| Queued async generations | 1,000/hour | 50,000/hour | 250,000/hour | 750,000/hour |

Batch processing paused by the daily quota resumes after the window resets. Async generations above the hourly limit are rejected when queued. A request body above 12 MB is rejected with `400`. A response larger than 12 MB is not stored, and the item finishes with status `507`. Async generations are deleted 15 days after creation while pending or retrying, 1 hour after cancellation, and 90 days after completion. Each queued item accepts up to 16 tags of 1–64 characters and up to 4 webhook URLs; `timeout` allows 10 to 3,600 seconds per execution attempt and defaults to 3,600. See [Batch](https://docs.aivax.net/docs/inference/batch/workflows.md#limits), [Async generations](https://docs.aivax.net/docs/inference/batch/async-generations.md), and [Agentic Tests](https://docs.aivax.net/docs/inference/agentic-tests.md#pricing-and-limits).

### Agentic Test configuration

Each test accepts up to 16 `resources` and 16 `hooks`. Scheduled runs must use a cron expression with an interval of at least five minutes.

### Reflex requests

Each request accepts up to 15,000 candidate documents and returns up to 50 ranked results on every plan.

### Web search

Direct API requests accept `topn` from 1 to 25. See [Web Search pricing and limits](https://docs.aivax.net/docs/web-foundation/web-search.md#pricing-and-limits).

### Fetch and OCR

Each item can be up to 50 MB.

### Memory

Each memory's content is limited to 10 KB. Memory search returns up to 10 results.

### Batch imports

These import limits apply to every plan:

| Limit | Value |
| --- | --- |
| Files per import request | 1,000 |
| Total import size | 100 MiB/request |
| Single imported file size | 10 MiB |

### Chat client sessions

Two limits apply to every session of the chat client, on all channels:

| Limit | Default | What happens when it is reached |
|---|---|---|
| `messagesPerHour` | 20 | New messages from that session are rejected until the hour window allows them again. |
| `maxMessages` | 500 | The session can't receive more messages, and the user must start a new conversation. |

Session lifetime (`expires`) accepts 600 seconds (10 minutes) through 7,776,000 seconds (90 days) and defaults to 3,600 seconds (one hour). See [Managing Chat Client Sessions](https://docs.aivax.net/docs/inference/chat-clients/managing-sessions.md).

### Collections MCP

| Limit | Value |
| --- | --- |
| Search terms per search call | 10 |
| Characters across all search terms | 500 |
| Characters returned per get document call | 100,000 |

### Documentation MCP

`aivax_search_documentation` accepts at most 10 search terms and 500 total characters per call. See [Documentation MCP](https://docs.aivax.net/docs/mcp-utilities/documentation-mcp.md#pricing-and-limits).

### Document filters

These limits apply to every filter, including filters used by memory search and the Collections MCP.

| Limit | Value |
| --- | --- |
| Filter length | 2,048 characters per string |
| Conditions | 32 per string |
| Nesting of parentheses and `not` | 8 levels |
| Values in one `in` list | 100 |
| Length of a text value or metadata key | 256 characters |
| Keys in a metadata path | 8 |
| Minimum `contains` length | 3 characters |
| Execution time | 10 seconds |

See [Document filters pricing and limits](https://docs.aivax.net/docs/rag/document-filters.md#pricing-and-limits).

### Shell

These limits apply to every plan. See [Built-in tools and web search](#built-in-tools-and-web-search) for the hourly plan limit.

| Limit | Value |
| --- | --- |
| Time per command | 60 seconds |
| Output returned to the model | 4,096 characters |
| Shell file API upload | 100 MB maximum request body |

### Provider endpoints

Your endpoint must answer within 20 seconds, and the whole snapshot must stay at or below 3 MiB. Each listed price must be at most 1,000 USD per million tokens. See [Providers](https://docs.aivax.net/docs/partners/providers.md#pricing-and-limits) for the pricing tier schema.

### Remote definition caching

Remote instruction sources and MCP tool lists, server instructions, and remote skills are cached for 600 seconds by default; `cacheDuration` accepts 0 to 86,400 seconds. Protocol function sources are reused for up to 10 minutes and cannot be configured. See [Caching](https://docs.aivax.net/docs/inference/chat-completions/caching.md#remote-definitions).

## Included daily subscription allowances

Every plan includes separate daily allowances for the services below. Each comparison refers to the same service on the Free plan. Unused allowance from one service cannot cover another.

| Included service | Free | Pro | Max | Ultimate |
| --- | --- | --- | --- | --- |
| RAG search and insertion embeddings | 10,000 tokens | 25× Free | 500× Free | 2,500× Free |
| Reranking with Reflex | 2,000 input tokens | 4× Free | 20× Free | 50× Free |
| Fetch and OCR extraction | 1,000 PUs | 8× Free | 25× Free | 50× Free |

RAG searches and document insertions share the embedding allowance. It does not cover answer generation, media processing, extraction, summarization, classification, or segmentation.

Usage beyond an allowance is billed at normal rates; see [Pricing](https://docs.aivax.net/docs/pricing/product-pricing.md). Allowances reset daily, and the dashboard shows current consumption. They do not cover text-model inference; subscription models use a separate [monthly quota](#monthly-subscription-model-quota). For a walkthrough, see [Free RAG API on AIVAX Free](https://aivax.net/blog/free-tier-for-rag-reflex-decisions-and-ocr/).

## Monthly subscription model quota

Pro, Max, and Ultimate include a monthly quota for subscription models. The quota renews one month after its first use in each cycle, and all subscription models share it. Max includes 5× the Pro quota, and Ultimate includes 10× the Pro quota. [Coding plans](https://docs.aivax.net/docs/pricing/coding-plans.md) have their own quotas. For the available models, see [Subscription models](https://docs.aivax.net/docs/inference/subscription-models/overview.md).

Subscription models are the catalog models whose names start with `@aivax-subscription/`. Using them never debits the account balance; every other model is charged to the balance as usual. To identify them, check `flags.isSubscription` in `GET /api/v1/information/models.json` or `_details.provider_model.subscription` in `GET /v1/models`.

When the quota is exhausted, or the plan has none, a request to a subscription model returns `429 Too Many Requests`. Until the quota renews, select another model or upgrade the plan.

In **Usage and limits**, the area chart shows daily input and output tokens by subscription model. Cached input counts once. The bars show the percentage of the shared quota used since the start of the cycle. A day without requests adds no tokens and leaves the percentage unchanged. Requests without token counts still count toward the quota.

The account balance response reports the quota as a used percentage, in a subscription consumption of type `InferenceMonthly`. Set `includeDailyUsage=true` to request `subscriptionModelUsage.dailyUsage`. Each model’s `tokens` array follows the dates in `days`, where `usedPercent` is cumulative. If `isPartial` is true, some token counts are missing. See [Get Account Balance](https://inference.aivax.net/apidocs/llms.txt?endpoint=GET%20%2Fapi%2Fv1%2Finformation%2Fbalance).

## Estimating PUs and tokens

Usage is metered in processing units (PUs) or tokens, depending on the service. The examples below help you estimate the size of a workload. They are approximations (`≈`), not guaranteed values: the exact amount is reported in each response's usage fields.

**Fetch and OCR processing units**

| Content | Approximate PUs |
| --- | --- |
| Plain text or Markdown file | 0 |
| Native-text PDF or DOCX, 10 pages | ≈ 1 (minimum of 1 PU per item) |
| Web page that renders in 1 to 3 seconds | ≈ 10–30 (10 PUs per second of rendering) |
| Photo or screenshot with text | ≈ 40–50 |
| Scanned PDF, 10 pages | ≈ 400–500 |

Pages with a text layer cost almost nothing; scanned pages and images go through OCR and drive the total.

**Tokens**

| Content | Approximate tokens |
| --- | --- |
| RAG search query, such as "how do I reset my password if I lost access to my email?" | ≈ 10–30 |
| One page of English text, about 500 words | ≈ 650–750 |
| RAG document chunk of 1,500 characters | ≈ 350–400 |
| Reflex reranking of 50 candidates with about 300 tokens each | ≈ 15,000–16,000, since the query is scored with every candidate |
| A 300-page book, about 300 words per page | ≈ 110,000–130,000 |

Token estimates assume English text, where one token is about four characters. Other languages, code, and JSON usually need more tokens for the same content. In chat completions, the conversation history and system instructions are sent again on every turn.

## Public API keys

Public keys have additional limits independent of the account plan.

| Scope | Request limits |
| --- | --- |
| Per remote address | 3/5s, 20/min, 300/hour, 1,000/day |
| Global per key | 10/5s, 60/min, 1,500/hour, 10,000/day |

| Scope | Token limits |
| --- | --- |
| Per remote address | 100,000/5min, 500,000/30min, 2,000,000/6h, 5,000,000/day |
| Global per key | 500,000/5min, 2,000,000/30min, 10,000,000/6h, 25,000,000/day |

Public keys can be used for chat completions, the `/api/v1/generations/*` endpoints, RAG semantic search, and RAG answer generation. For chat completions, public keys also require a full AI Gateway UUID, restrict request parameters, and omit server-side tool surfaces. See [Authentication](https://docs.aivax.net/docs/authentication.md).
