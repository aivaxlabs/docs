Source: https://docs.aivax.net/docs/inference/subscription-models/overview.html

# Subscription models

Subscription models are text models included in the Pro, Max, and Ultimate plans and in the [Coding plans](https://docs.aivax.net/docs/pricing/coding-plans.md). Their names start with `@aivax-subscription/`. They use the plan's [monthly subscription model quota](https://docs.aivax.net/docs/pricing/plans-and-limits.md#monthly-subscription-model-quota) instead of the account balance, so a request to one of them never debits your credits.

Use them like any other integrated model: in API requests, in AI Gateways, in coding agents and other OpenAI-compatible tools, or for everyday tasks. Free and Custom plans do not include the quota.

Choose Pareto High to prioritize the model’s Artificial Analysis Intelligence Index score, or Pareto Low to prioritize value for the same quota. Both routers consider both factors. Pareto Low selects first, then Pareto High chooses from the remaining models. If only one model qualifies, only Pareto Low is available.

The model behind either alias can change over time, and its supported inputs, settings, and output limit can change with it; the subscription input budget does not change. Both routers share the monthly quota with the other subscription models.

## Available models

All subscription models share the same quota. See [Monthly subscription model quota](https://docs.aivax.net/docs/pricing/plans-and-limits.md#monthly-subscription-model-quota) for a comparison by plan.
Each subscription model's context and output limits are listed in [Pricing and limits](#pricing-and-limits).

As with the other plans, the included usage on the [Coding plans](https://docs.aivax.net/docs/pricing/coding-plans.md) is dynamic, and a full quota is always worth more than the plan price. [AIVAX Coder](https://coder.aivax.net/#models) shows the current value of each plan on each model.

Expand a model to see the last 48 hours in two-hour intervals. The charts show median throughput, median latency, failed availability checks and **Cheaper by** (the estimated catalog value of a full quota divided by the selected plan’s price). Estimated values are marked with **≈**.

The quota window starts with the first request that uses it and lasts one month: using it for the first time on October 15 renews the quota on November 15. See [Monthly subscription model quota](https://docs.aivax.net/docs/pricing/plans-and-limits.md#monthly-subscription-model-quota).

## Pricing and limits

Subscription models have no per-token price: usage is drawn from the plan's [monthly subscription model quota](https://docs.aivax.net/docs/pricing/plans-and-limits.md#monthly-subscription-model-quota) and never from the account balance. When the quota is exhausted, a request returns `429 Too Many Requests` and is not routed to a model outside the subscription.

### Context and output limits

Each subscription request has an input budget of 500,000 tokens before any plan-specific input limits. The catalog's total context window adds the model's output budget to that input budget. Output is capped at 262,144 tokens per generation, or the model's lower output limit. Pareto uses the output limit of the model selected for the request.

| Model | Input budget |
| --- | --- |
| Claude Haiku 5.5 (Preview)<br>`@aivax-subscription/claude-haiku-5-5` | 500K tokens |
| DeepSeek V4.1 Flash 1214 Abliterated (Preview)<br>`@aivax-subscription/deepseek-v4.1-flash-1214-abliterated` | 500K tokens |
| DeepSeek V4.1 Flash (1214)<br>`@aivax-subscription/deepseek-v4.1-flash-1214` | 500K tokens |
| DeepSeek V4.1 Flash (1017)<br>`@aivax-subscription/deepseek-v4.1-flash-1017` | 500K tokens |
| GLM 5.3<br>`@aivax-subscription/glm-5.3` | 500K tokens |
| GLM 5.3 Flash<br>`@aivax-subscription/glm-5.3-flash` | 500K tokens |
| GLM 5.4<br>`@aivax-subscription/glm-5.4` | 500K tokens |
| Kimi K3.1 Pro<br>`@aivax-subscription/kimi-k3.1-pro` | 500K tokens |
| MiniMax M3.1 Flash<br>`@aivax-subscription/minimax-m3.1-flash` | 500K tokens |
| MiniMax M4<br>`@aivax-subscription/minimax-m4` | 500K tokens |
| Qwen3.8 Max<br>`@aivax-subscription/qwen3.8-max` | 500K tokens |
| Qwen 4 Max<br>`@aivax-subscription/qwen4-max` | 500K tokens |
| Grok 4.7<br>`@aivax-subscription/grok-4.7` | 500K tokens |
| Pareto High<br>`@aivax-subscription/pareto-high` | 500K tokens |
| Pareto Low<br>`@aivax-subscription/pareto-low` | 500K tokens |

## Availability

AIVAX is testing models marked **Preview** in the subscription and may remove them without prior notice. To identify them in `GET /api/v1/information/models.json`, check that both `flags.isSubscription` and `flags.isPreview` are `true`.

If you need a specific subscription model, use its model ID instead of a Pareto alias. If a request fails, retry it later or use another subscription model or a regular integrated model.

## When the quota is exhausted

If you get a `429` while you still have quota left, check the error message. A [failed renewal](https://docs.aivax.net/docs/pricing/product-pricing.md#subscription-renewal) pauses access even during the grace period. Pay the renewal invoice or switch to another plan that includes subscription models.

When the quota is exhausted, or the plan does not include it, a request to a subscription model returns `429 Too Many Requests`. The request is not routed to a model outside the subscription and is never charged to the account balance. To continue before the quota renews, select another model explicitly; regular models are charged to the balance at their rates.

## Data retention

AIVAX does not send suppliers the name or email address from your AIVAX profile. Suppliers may recognize requests from the same account by an identifier. Your coding agent can still reveal your identity through the context it sends, such as a file path containing your username. Review [what model providers receive](https://docs.aivax.net/docs/inference/providers.md#what-model-providers-receive) before sharing project files.

Subscription models are not zero data retention. Suppliers keep prompts indefinitely. According to the providers' terms, they are not used for training.

With [Zero data retention providers only](https://docs.aivax.net/docs/inference/routing/zdr.md) enabled, requests to subscription models fail. Do not send personal, confidential, or regulated data to these models unless that retention is acceptable. AIVAX's own records follow the account's conversation logging setting; see [Data Processors](https://docs.aivax.net/docs/legal/third-party-processors.md#inference).

## Identify subscription models

Subscription models have no per-token prices in the catalog. To identify them from an application, check `flags.isSubscription` in `GET /api/v1/information/models.json` or `_details.provider_model.subscription` in `GET /v1/models`. See [Models and gateway names](https://docs.aivax.net/docs/inference/ai-gateways/models-and-gateway-names.md).
