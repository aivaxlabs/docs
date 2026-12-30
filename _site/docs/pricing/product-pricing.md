Source: https://docs.aivax.net/docs/pricing/product-pricing.html

# Product Pricing

AIVAX charges usage to the account balance in USD. Find product rates and billing rules in the references below. This page covers the rules shared by every product.

See [subscription pricing](https://aivax.net/pricing) and [Coding plans](https://docs.aivax.net/docs/pricing/coding-plans.md) for monthly plan prices and [Plans and limits](https://docs.aivax.net/docs/pricing/plans-and-limits.md) for account-level quotas. **M** means one million tokens; **1k** means one thousand units. Approximate prices (`~`) vary with the model used and the work performed.

## Product pricing

| Area | Where to find rates |
| --- | --- |
| Inference and moderation | [Inference and moderation](#inference-and-moderation) |
| Agentic Tests | [Agentic Tests](#agentic-tests) |
| Voice and Realtime | [Voice and Realtime](https://docs.aivax.net/docs/inference/voice-session.md#pricing-and-limits) |
| RAG collections, search, and answers | [RAG collections](#rag-collections) |
| Media Injector | [Media Injector](#media-injector) |
| Reflex | [Reflex](#reflex) |
| Web search and X search | [Web and X search](#web-and-x-search) |
| Fetch and OCR | [Fetch and OCR](#fetch-and-ocr) |
| Image generation | [Image generation](#image-generation) |
| Text-to-speech and speech-to-text | [Text-to-speech](https://docs.aivax.net/docs/generations/speech.md) and [Speech-to-text](https://docs.aivax.net/docs/generations/audio-transcriptions.md) |
| Media descriptions, decisions, classification, and segmentation | [Media descriptions](#media-descriptions), [Decision models](https://aivax.net/models#decisions), [Text classification](#text-classification), and [Text segmentation](#text-segmentation) |
| Document extraction and summarization | [Extraction](#extraction) and [Summarization](#summarization) |
| Translations | [Translations](https://docs.aivax.net/docs/data-processing/translations.md) |
| Built-in tools and memory | [Built-in tools and memory](#built-in-tools-and-memory) |

### Image generation

Only delivered images are charged. Prompt processing is included, and some models charge separately for reference images. For current rates, see the [Models catalog](https://aivax.net/models#image-generation).

### Inference and moderation

Inference rates depend on the selected model, provider, input size, and media type. Moderation is charged separately in Processing Units (PUs); its PU price varies with the model and provider used.

| Description | Pricing |
| --- | ---: |
| AI model and AI Gateway inference | Selected model and provider rates |
| Input moderation | Variable price per PU; separate from the main inference charge |

### Agentic Tests

Each test includes the selected model or AI Gateway's inference charges, plus simulated-user and judge usage at the selected profile's rates.

| Description | Pricing |
| --- | ---: |
| Model or AI Gateway under test | Regular inference rates |
| Low profile - simulated user | Input **$0.25/M tokens**; cache **$0.025/M tokens**; output **$1.50/M tokens** |
| Low profile - judge | Input **$0.30/M tokens**; cache **$0.03/M tokens**; output **$2.50/M tokens** |
| Medium profile - simulated user | Input **$0.75/M tokens**; cache **$0.075/M tokens**; output **$3.75/M tokens** |
| Medium profile - judge | Input **$0.75/M tokens**; cache **$0.075/M tokens**; output **$3.75/M tokens** |
| High profile - simulated user | Input **$0.75/M tokens**; cache **$0.075/M tokens**; output **$3.75/M tokens** |
| High profile - judge | Input **$1.25/M tokens**; cache **$0.15/M tokens**; output **$4.25/M tokens** |

### RAG collections

Indexing and search are billed by token usage. Generated RAG answers are charged separately from query embedding, and their price varies with the summarization model.

| Description | Pricing |
| --- | ---: |
| Collection text embedding | **$0.015/M tokens** |
| Search - query cache miss | **$0.015/M tokens** |
| Search - query cache hit | Zero |
| RAG answer generation | **~$0.50/M tokens**, excluding query rates |
| Collection de-duplication | **$0.05/1k PUs** |

### Media Injector

Document indexing is billed as collection text embedding; see [Collections](#rag-collections). Media Injector is billed for input, cached input, output, and media usage of the processing job, in addition to the normal embedding cost of the generated documents. Rates depend on media type and input-token volume.

| Media Injector | Pricing |
| --- | ---: |
| PDFs and images - up to 272K input tokens | Input **$0.30/M tokens**; cache **$0.03/M tokens**; output **$1.80/M tokens** |
| PDFs and images - above 272K input tokens | Input **$0.60/M tokens**; cache **$0.06/M tokens**; output **$3.60/M tokens** |
| Audio - up to 256K input tokens | Input/media **$0.60/M tokens**; cache **$0.12/M tokens**; output **$3.00/M tokens** |
| Audio - above 256K input tokens | Input/media **$1.20/M tokens**; cache **$0.24/M tokens**; output **$6.00/M tokens** |
| Video | Input/media **$0.45/M tokens**; cache **$0.045/M tokens**; output **$3.75/M tokens** |

### Reflex

Reflex is billed by input tokens, with a lower rate for cached input. Accounts with [Data Sharing](https://docs.aivax.net/docs/pricing/data-sharing.md) enabled receive a discount on eligible reranking operations.

| Description | Pricing |
| --- | ---: |
| Reflex - cache miss | **$0.015/M tokens** |
| Reflex - cache hit | **$0.005/M tokens** |

### Web and X search

Web Search is billed per search. Calls through [Web utilities MCP](https://docs.aivax.net/docs/mcp-utilities/web-utilities-mcp.md) use the same pricing as the corresponding built-in tool and are charged to the authenticated account. Model inference, when used, is billed separately.

| Description | Pricing |
| --- | ---: |
| Web search | **$5/1k searches** |
| X (Twitter) search | **$5/1k searches** |

### Fetch and OCR

Fetch and OCR extraction is metered in `processingUnits`. Each extraction is either covered by the daily included allowance or billed at the rates shown here. See [Included daily subscription allowances](https://docs.aivax.net/docs/pricing/plans-and-limits.md#included-daily-subscription-allowances) for the allowance rules.

| Description | Pricing |
| --- | ---: |
| Fetch and OCR extraction - Free | Base daily allowance; uncovered items **$0.15/1k PUs** |
| Fetch and OCR extraction - Pro | **8× Free** daily allowance; uncovered items **$0.05/1k PUs** |
| Fetch and OCR extraction - Max | **25× Free** daily allowance; uncovered items **$0.03/1k PUs** |
| Fetch and OCR extraction - Ultimate | **50× Free** daily allowance; uncovered items **$0.02/1k PUs** |
| Fetch JSON conversion (`responseSchema`) | Variable inference-based price per PU; charged separately, with no daily extraction allowance |

Optional JSON conversion is metered separately in `jsonProcessingUnits` and is not priced at the OCR rate. Omitting `responseSchema` or setting it to `null` disables conversion and incurs no JSON conversion charge. Do not add both counts and apply the OCR rate to the total.

Examples, assuming items not covered by the daily allowance:

- Plain text and Markdown consume no PUs.
- An HTML page reporting `processingUnits: 23` costs $0.00115 on Pro.
- A scanned PDF reporting `processingUnits: 400` costs $0.06 on Free, $0.02 on Pro, $0.012 on Max, and $0.008 on Ultimate. OCR PUs vary with each document.

### Text classification

| Description | Pricing |
| --- | ---: |
| Text classification | **$0.015/M tokens** |

### Extraction

Extraction is billed for the input tokens of each document. Output tokens are not billed.

| Description | Pricing |
| --- | ---: |
| Extraction input | **$0.04/M tokens** |

### Media descriptions

| Description | Pricing |
| --- | ---: |
| Media descriptions | **~$1.50/M tokens** |

The price is approximate and depends on the selected engine. `InferenceHigh` costs more than `InferenceLow`; `Ocr` and `Stt` are billed as OCR and speech-to-text usage.

### Summarization

Summarization is billed for the input tokens of each document. Output tokens are billed only when the model that generates the summary charges for output tokens.

| Description | Pricing |
| --- | ---: |
| Summarization input | Rate of the model used |
| Summarization output | Rate of the model used, when billed |

### Text segmentation

| Description | Pricing |
| --- | ---: |
| Without sanitization | **$0.10/M input tokens** |
| With `sanitize: true` | Based on inference usage for the selected model |

### Built-in tools and memory

See [Web and X search](#web-and-x-search) for search charges. Model inference used to invoke a tool is still billed at its regular rate. Image generation is billed at the selected model's rates; see [Image generation](#image-generation).

| Description | Pricing |
| --- | ---: |
| [Memory](https://docs.aivax.net/docs/tools/builtin-tools.md#memory) | Saving or replacing content: document embedding; semantic `query` search: RAG query embedding; `filter` search: no cost |
| Advanced requests | No separate charge |
| Document generation | No separate charge |
| Web page generation | No separate charge |

## Included daily allowances

Every plan includes daily allowances for RAG embeddings, Reflex reranking, and Fetch/OCR extraction. Usage beyond the allowance is charged at the product rates. Compare the allowances in [Plans and limits](https://docs.aivax.net/docs/pricing/plans-and-limits.md#included-daily-subscription-allowances). These allowances do not cover text-model inference; see [Subscription models](#subscription-models).

## Subscription models

Pro, Max, Ultimate, and the [Coding plans](https://docs.aivax.net/docs/pricing/coding-plans.md) include a monthly quota for subscription models, the catalog models whose names start with `@aivax-subscription/`. Using them never debits the account balance; other models are charged at their rates. When the quota is exhausted, or on plans without one, requests to subscription models return `429 Too Many Requests`. See [Subscription models](https://docs.aivax.net/docs/inference/subscription-models/overview.md) and [Monthly subscription model quota](https://docs.aivax.net/docs/pricing/plans-and-limits.md#monthly-subscription-model-quota).

## Storage

Each plan includes storage. On Pro, Max, and Ultimate, storage beyond the included amount is billed at the monthly rates below. [Coding plans](https://docs.aivax.net/docs/pricing/coding-plans.md) accept storage beyond the included amount without an additional charge, and Free storage cannot be expanded.

| Description | Pricing |
| --- | ---: |
| Free storage | **30 MB included**; no expansion |
| Coder Lite storage | **50 MB included**; excess not billed |
| Coder Plus storage | **100 MB included**; excess not billed |
| Pro storage | **2 GB included**; excess **$0.50/GB/month** |
| Max storage | **10 GB included**; excess **$0.30/GB/month** |
| Ultimate storage | **20 GB included**; excess **$0.20/GB/month** |

## Request cost header

When available, the `Consumed-Credits` response header reports the total charged by the request in USD, for example `Consumed-Credits: 0.000184`. The value includes every item charged during the request.

A missing header does not necessarily mean the request was free. Streamed responses and asynchronous work, such as [Batch](https://docs.aivax.net/docs/inference/batch/workflows.md), do not include this header. Use your account usage records as the source of truth for billing.

## Data Sharing discount

Accounts that enable [Data Sharing](https://docs.aivax.net/docs/pricing/data-sharing.md) receive a 10% discount on RAG query embeddings and reranking while sharing is enabled.

## Refunds in invoice history

In **Analytics → Invoices**, compare the original invoice amount with the amount shown under **Refunded**. The refund date and amount in USD appear for both full and partial refunds.

In the Partners API, the invoice keeps its `Paid` status after a refund. Check `refundDate` and `refundedAmount` to identify refunded payments.

## Pending subscription payments

If a subscription checkout is pending, use the payment link shown in the account or Partners console to complete it. If the payment provider is already processing a subscription payment without a checkout link, check the account's invoices before starting another payment.

## Subscription renewal

Paid plans are billed for one full month and renew one month after each cycle's payment is confirmed. Upgrading mid-cycle charges the remaining days of the current cycle minus the unused days already paid, keeping the same renewal date; downgrades and cancellations take effect at the next renewal.

A plan's `availability` in `GET /api/v1/subscriptions` and `GET /api/v1/information/plans.json` shows whether it accepts new subscriptions and renewals. `AllowPurchases` accepts both, `AllowRenewals` keeps renewing existing subscriptions without accepting new ones, and `NotRenewable` does not renew and returns the account to Free at the end of the paid cycle. New subscriptions and changes to another plan require `AllowPurchases`.

If your renewal payment fails, all included quotas pause immediately, even during the grace period. Subscription models stop accepting requests without charging your balance. OCR, RAG embeddings and Reflex reranking are charged to your balance at normal rates.

Pay the renewal invoice in your account to resume using your remaining quotas. If you change plans instead, the new plan's allowances apply once the change takes effect.

Subscriptions on accounts suspended by AIVAX do not renew automatically while the account is suspended. Check your subscription after account access is restored.

## Subscription welcome credit

When AIVAX confirms your first subscription payment, you receive a one-time credit in your regular account balance. The amount depends on that first plan:

- **Coder Lite:** US$0.05
- **Coder Plus:** US$0.50
- **Enterprise plans (Pro, Max and Ultimate):** US$1.00

You can use the credit for 365 days for any usage normally charged to your balance. Renewals and plan changes don't grant another credit. The credit does not generate a service invoice (nota fiscal). The subscription is billed separately.

## Partner commissions

When a client pays for a subscription or renewal, your commission rate applies to the amount paid before taxes, subject to the plan's limit below. AIVAX uses the rules in effect when it confirms payment, even if the invoice was issued earlier. Changes to these limits do not affect commissions already recorded.

| Client plan | Maximum eligible amount per invoice (USD) |
| --- | --- |
| Coder Lite | No limit |
| Coder Plus | No limit |
| Pro | $10 |
| Max | $40 |
| Ultimate | $100 |

For example, at a 50% commission rate, a $99 Max subscription earns you **$20** ($40 × 50%). If a discount brings the pre-tax amount down to $30, you earn **$15** ($30 × 50%).

See [Partners](https://docs.aivax.net/docs/partners/partners.md#subscription-commissions) for the console and API fields that report the eligible amount.

## Credit top-ups

Adding credits charges the amount you choose plus the payment processor fee and the [taxes on payments](#taxes-on-payments). Only the amount you choose is added to your balance. On Free, a service fee of 5% of the amount, with a $0.20 minimum, is also added; paid plans pay no service fee. For cards and Pix, the minimum top-up before fees and taxes is the USD equivalent of R$5.00. The dashboard shows the current minimum and the total before you confirm the payment. Each account can create up to 3 credit top-up links per hour, shared across all payment methods; requests above this limit return `429 Too Many Requests`, so wait before trying again.

When available, select **Crypto** in **Add credits** for a one-time top-up of at least $10.00. The **Subtotal** excludes taxes. The **AIVAX invoice** already includes the credits, any AIVAX service fee and taxes. You pay NOWPayments processing and network fees in addition to that invoice. For example, a $10.00 top-up on Free gives you $10.00 in credits and a $12.11 AIVAX invoice before crypto fees.

Choose your currency and network at checkout to see the final amount. Some networks require a higher minimum. Check that your wallet will deliver the full amount before the quote expires, even if it charges a separate transfer fee. AIVAX adds credits only after it verifies full payment. This option does not charge a saved card or change subscription billing.

## Taxes on payments

Every payment, including credit top-ups and subscriptions, includes Brazilian taxes added on top of the amount due: about 11.33% of the total in service taxes and 2% in IOF. For example, a $19.00 subscription payment charges $21.92. Listed plan prices do not include taxes, and each receipt lists them.
