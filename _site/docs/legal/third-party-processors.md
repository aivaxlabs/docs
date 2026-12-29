Source: https://docs.aivax.net/docs/legal/third-party-processors.html

# Data Processors

AIVAX uses third-party services for specific operations such as infrastructure, object storage, email delivery, payment processing, and web search. The providers involved in a request depend on the selected model, gateway, tool, and integration.

This page is a technical inventory, not legal advice. Provider policies may change, and Account Managers should review the provider terms that apply to their selected models and tools before sending personal, confidential, regulated, or sensitive data.

The data protection law column summarizes the principal frameworks identified in each provider's current privacy policy or data processing addendum. Applicability may vary by contracting entity, data subject location, and processing region.

## Operations, Services, and Infrastructure

| Provider | Used for | Data protection law |
| --- | --- | --- |
| [OpenAI Pixel](https://openai.com/) | Optional ad attribution for visits, registrations and new subscriptions with consent | [OpenAI privacy policy](https://openai.com/policies/privacy-policy/) |
| [Google Analytics](https://marketingplatform.google.com/about/analytics/) | Optional website and documentation analytics, campaign attribution and signup measurement with consent | [Google privacy policy](https://policies.google.com/privacy) |
| [Cloudflare](https://www.cloudflare.com/) | Reverse proxy and security where deployed | [EU/UK GDPR, Swiss FADP, and CCPA/CPRA](https://www.cloudflare.com/cloudflare-customer-dpa/) |
| [Hetzner](https://www.hetzner.com/) | Compute infrastructure and hosting | [GDPR and BDSG](https://docs.hetzner.com/general/company-and-policy/data-protection-at-hetzner/) |
| [netcup](https://www.netcup.com/) | Compute infrastructure and hosting | [GDPR and BDSG](https://www.netcup.com/en/contact/data-privacy) |
| [Backblaze](https://www.backblaze.com/) | Object and file storage for generated media, uploaded media, generated documents, exposed files, and error artifacts | [EU/UK GDPR and CCPA/CPRA](https://www.backblaze.com/company/privacy) |
| [Brevo](https://www.brevo.com/) | Transactional email and notifications | [GDPR, French Data Protection Act, CCPA/CPRA, PIPEDA, and LGPD](https://www.brevo.com/legal/privacypolicy/) |
| [Despacho](https://despacho.dev.br/) | Transactional email and notifications | [LGPD](https://despacho.dev.br/privacidade) |
| [Resend](https://resend.com/) | Transactional email and notifications | [Privacy policy](https://resend.com/legal/privacy-policy) |
| [NOWPayments](https://nowpayments.io/) | Hosted checkout and payment confirmation for cryptocurrency credit top-ups | [Privacy policy](https://nowpayments.io/privacy-policy) |
| [Mixtic](https://mixtic.com.br/) | Payment links, saved payment methods, credit and subscription charges, and payment confirmation | [LGPD (Brazilian Law No. 13,709/2018)](https://mixtic.com.br/privacidade) |
| [Twitter/X](https://developer.x.com/) | Built-in X/Twitter search and post reading tools | [EU/UK GDPR, Swiss FADP, CCPA, and LGPD](https://x.com/en/privacy) |
| [Linkup](https://www.linkup.so/) | Web search for context enrichment | [GDPR, French Data Protection Act, ePrivacy Directive, and CCPA/CPRA](https://www.linkup.so/privacy-policy) |
| [Jina AI](https://jina.ai/) | Web research for context enrichment | [GDPR and BDSG](https://jina.ai/legal/) |
| [Tavily](https://www.tavily.com/) | Web search for context enrichment | [GDPR, UK Data Protection Act 2018, and applicable U.S. state privacy laws](https://www.tavily.com/privacy) |

## Collection Policies

The tables below describe what AIVAX itself retains for each service and whether a third-party provider receives the content. Each service is classified into one of three levels:

| Level | Meaning |
| --- | --- |
| 🟢 **ZDR** | Zero data retention. AIVAX does not store the request input or output after the response is returned, and the service does not send it to a third-party provider. |
| 🟡 **Partial** | AIVAX does not store the content, but keeps logs, records, or metadata about the operation for an indefinite period, or sends the content to a third-party provider that may collect or retain it. |
| 🔴 **Full** | AIVAX stores the content itself, which may include personal or sensitive data, for an indefinite period. |

When a setting changes the level, the Collection Policy column lists each condition and its level. Every service also produces the usage, billing, and technical records described in the [Privacy Policy](https://docs.aivax.net/docs/legal/privacy-policy.md), and stored account resources may be included in backups. Third-party providers that receive data for a request apply their own retention rules, so a service that sends content to one is classified as Partial even when AIVAX stores nothing. The data-handling classifications shown on this page for third parties, including "zero data retention" and not using prompts for training, reproduce what each provider or aggregator declares. AIVAX does not audit, verify, or guarantee these declarations. Each third party handles data under its own terms and security practices, and, to the maximum extent permitted by law, AIVAX is not responsible for a third party's failure to comply with them or for security incidents in a third party's systems. MCP Utilities follow the policy of the service they call.

## RAG and Collections

| Description | Collection Policy | Details |
| --- | --- | --- |
| [Collections and documents](https://docs.aivax.net/docs/rag/collections.md) | 🔴 Full | Document text, embeddings, and metadata are stored until you delete the document or collection. |
| [Semantic search](https://docs.aivax.net/docs/rag/semantic-search.md) | **RAG logging enabled:** 🔴 Full<br>**RAG logging disabled:** 🟡 Partial | **RAG logging** in the account settings records query terms, returned documents, scores, processing time, and cost in the collection's [Transactions](https://docs.aivax.net/docs/rag/observability.md) tab. It is disabled by default for new accounts. |
| [Reflex and rerankers](https://docs.aivax.net/docs/rag/reranking.md) | **Data Sharing disabled:** 🟡 Partial<br>**Data Sharing enabled:** 🔴 Full | AIVAX does not store candidate documents; Reflex uses a temporary in-memory cache. Depending on the selected reranker, the query and candidate documents are sent to a third-party provider. With [Data Sharing](https://docs.aivax.net/docs/pricing/data-sharing.md) enabled, the anonymized query, documents, and ranking results are kept for model development. Data Sharing is disabled by default and also covers the anonymized results of semantic searches. |
| [User memories](https://docs.aivax.net/docs/tools/builtin-tools.md#memory) | 🔴 Full | Memories saved by the Memory built-in tool are stored in the `@memories` collection until deleted or expired. |

## Inference

For integrated text models, AIVAX sends the request content without adding the name or email address from your account profile. Providers may link requests using a pseudonymous account identifier. The content itself can identify you or your users. With BYOK, the provider can also link requests to the account that owns the key. See [what model providers receive](https://docs.aivax.net/docs/inference/providers.md#what-model-providers-receive).

| Description | Collection Policy | Details |
| --- | --- | --- |
| [Chat completions and AI Gateways](https://docs.aivax.net/docs/inference/chat-completions/concepts.md#response-and-conversation-records) | **Conversation logging enabled:** 🔴 Full<br>**Conversation logging disabled:** 🟡 Partial | **Conversations logging** in the account settings stores messages, tool calls, metadata, usage, and errors as conversations. It is disabled by default for new accounts. Set `allow_logging: false` to exclude a single request. Enable [Zero data retention providers only](https://docs.aivax.net/docs/inference/routing/zdr.md) to restrict integrated text models to providers with zero data retention terms. Auxiliary steps (content moderation, complexity routing, RAG query rewriting, the summary read aloud by chat clients, the rewrite of text with voice instructions for speech generation, and Media Injector) always run on zero data retention providers, even when the option is disabled. |
| [AI Gateway](https://docs.aivax.net/docs/inference/ai-gateways/concepts.md) and [skill](https://docs.aivax.net/docs/inference/skills.md) configuration | 🔴 Full | Instructions, skills, tools, and integration settings are stored until deleted. |
| Multimodal preprocessing | 🔴 Full | When attachments are converted to text through description, OCR, or transcription during inference, the resulting text is cached per account to avoid reprocessing the same content. Original files are not stored. |
| Provider error diagnostics | 🔴 Full | When a model provider returns an error, the request sent to the provider and its response may be stored for diagnosis, regardless of conversation logging. |
| [Chat Clients](https://docs.aivax.net/docs/inference/chat-clients/overview.md) | 🔴 Full | Sessions store message history, extra context, and metadata until the session expires. Media sent as data URLs is uploaded to object storage and referenced by a public URL. Generated audio is cached when audio synthesis is enabled. Inference also follows the conversation logging condition. |
| [Subscription models](https://docs.aivax.net/docs/inference/subscription-models/overview.md) | **Conversation logging enabled:** 🔴 Full<br>**Conversation logging disabled:** 🟡 Partial | AIVAX records follow the account's **Conversations logging** setting. Subscription models are not zero data retention: their suppliers collect prompts and keep them for an indefinite period for moderation and internal control. According to their published terms, the suppliers do not use prompts for training. Requests to these models fail when **Zero data retention providers only** is enabled. |
| [Voice and Realtime](https://docs.aivax.net/docs/inference/voice-session.md) | **Conversation logging enabled:** 🔴 Full<br>**Conversation logging disabled:** 🟡 Partial | Follows the account's **Conversations logging** setting. It cannot be disabled per session. |
| [Batch processing](https://docs.aivax.net/docs/inference/batch/workflows.md) | 🔴 Full | Workflows, jobs, and item inputs and outputs are stored until you delete them or clean the job items. |
| [Async generations](https://docs.aivax.net/docs/inference/batch/async-generations.md#retention) | 🔴 Full | Queued requests and their responses are stored until you delete them or they expire: 15 days after creation for items that never ran, 1 hour after cancellation, and 90 days after completion. |
| [Agentic Tests](https://docs.aivax.net/docs/inference/agentic-tests.md) | 🔴 Full | Test definitions, runs, simulated conversations, and judge results are stored. |
| [Shell sandboxing](https://docs.aivax.net/docs/tools/shell.md#data-persistence) | **Persistence disabled:** 🟢 ZDR<br>**Persistence enabled:** 🔴 Full | With `allowDataPersistence` enabled and a user external ID, files persist in a per-user workspace until deleted. Otherwise, the in-memory filesystem is discarded after the inference iteration. Persistence is disabled by default. |
| [Protocol functions](https://docs.aivax.net/docs/tools/protocol-functions.md) | 🟡 Partial | Function calls are sent to your callback and are not stored beyond conversation logging. Callback failures and their error messages are recorded in the account logs. |

## Web Foundation

| Description | Collection Policy | Details |
| --- | --- | --- |
| [Web Search](https://docs.aivax.net/docs/web-foundation/web-search.md) | 🟡 Partial | AIVAX does not store queries or results. Queries are sent to the web search providers listed above. |
| [Fetch and OCR](https://docs.aivax.net/docs/web-foundation/fetch-and-ocr.md) | 🟡 Partial | AIVAX does not store fetched pages, files, extracted text, or JSON output. OCR of scanned pages and images and optional JSON conversion are processed by model providers. |
| [X posts search](https://docs.aivax.net/docs/tools/builtin-tools.md#x-posts-search) | 🟡 Partial | AIVAX does not store queries or posts. Queries are sent to X. |

## Media Generation

| Description | Collection Policy | Details |
| --- | --- | --- |
| [Image generation](https://docs.aivax.net/docs/generations/images.md) | 🔴 Full | Generated images are uploaded to object storage and served from a public URL. Anyone with the URL can open the image. Prompts and reference images are sent to the image model provider. |
| [Document](https://docs.aivax.net/docs/tools/builtin-tools.md#document-generation) and [web page](https://docs.aivax.net/docs/tools/builtin-tools.md#web-page-generation) generation | 🔴 Full | Files created by these built-in tools are hosted on AIVAX servers and served from a public URL. |
| [Text-to-speech](https://docs.aivax.net/docs/generations/speech.md) | **API:** 🟡 Partial<br>**[Media generation MCP](https://docs.aivax.net/docs/mcp-utilities/media-generation-mcp.md):** 🔴 Full | The text is sent to the speech model provider. The API returns audio in the response without storing it. The MCP speech tool uploads the MP3 to object storage and returns a public URL. |
| [Speech-to-text](https://docs.aivax.net/docs/generations/audio-transcriptions.md) | 🟡 Partial | AIVAX does not store audio or transcripts. Audio is sent to the transcription model provider. |

## Data Processing

| Description | Collection Policy | Details |
| --- | --- | --- |
| [Media Descriptions](https://docs.aivax.net/docs/data-processing/media-descriptions.md) | 🟡 Partial | Submitted media and generated descriptions are not stored by this endpoint. Media is sent to a model provider for description, OCR, or transcription. Attachments converted during inference follow the multimodal preprocessing policy. |
| [Text Classification](https://docs.aivax.net/docs/data-processing/classification.md) | 🟡 Partial | AIVAX does not store the text. It is sent to an embedding model provider, and embeddings use a temporary in-memory cache. |
| [Semantic Decisions](https://docs.aivax.net/docs/data-processing/decisions.md) | 🟡 Partial | AIVAX does not store inputs or results. Depending on the selected decision model, inputs are sent to a third-party provider. |
| [Text Segmentation](https://docs.aivax.net/docs/data-processing/text-segmentation.md) | 🟡 Partial | AIVAX does not store source text or segments. Text is sent to an embedding model provider, and sanitization is processed by a language model provider. |

## Account Utilities

| Description | Collection Policy | Details |
| --- | --- | --- |
| Account and API keys | 🟡 Partial | Account data, settings, and API key metadata are kept while the account is active. |
| Billing and payments | 🟡 Partial | Invoices, credits, receipts, and payment records are kept according to legal, accounting, and contractual requirements. Mixtic processes card and Pix payments. NOWPayments processes cryptocurrency top-ups. |
| Usage and technical logs | 🟡 Partial | Usage records with model, quantity, cost, and linked resources, and inference and access logs with metadata such as IP addresses and user-agent strings. |
| Account logs | 🟡 Partial | Operational warnings and errors shown in the account logs. |
| Notifications | 🟡 Partial | Account notifications are stored for the dashboard. Brevo, Despacho or Resend may process your email address and message content to deliver account emails and notifications. |

## Data Handling Notes

By default, AIVAX does not use Account Manager Input Content, Generated Content, or Conversations to train proprietary AIVAX models. Eligible anonymized RAG and reranking records are used for model development only when an authorized Account Manager enables the optional program described in [Data Sharing](https://docs.aivax.net/docs/pricing/data-sharing.md). Document indexing and storage are excluded.

Third-party providers may have their own processing, retention, abuse-monitoring, and model-improvement rules. The selected model, provider, tool, or integration determines which third party receives data for a specific request.

Avoid sending sensitive, confidential, regulated, or personal information to a provider unless you have reviewed that provider's current terms and have an appropriate legal basis for the processing.
