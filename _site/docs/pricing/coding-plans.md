Source: https://docs.aivax.net/docs/pricing/coding-plans.html

# Coding Plans

Coding plans are monthly subscriptions built around [subscription models](https://docs.aivax.net/docs/inference/subscription-models/overview.md). They include a larger subscription model quota, higher inference limits, and a larger storage quota than Free, and keep the Free limits for every other platform resource. Use them for coding agents, editors, and personal tools. For heavier RAG, storage, data processing, and production workloads, the Enterprise plans (Pro, Max, and Ultimate) raise the limits of every resource; see [Plans and limits](https://docs.aivax.net/docs/pricing/plans-and-limits.md).

An account has one plan at a time. Subscribing to a coding plan replaces the current plan.

## Plans

| | Coder Lite | Coder Plus |
| --- | --- | --- |
| Monthly price | $8 | $39 |
| Monthly subscription model quota | Base coding quota | 5× the Coder Lite quota |
| Concurrent generations: Global models | 5 | 5 |
| Concurrent generations: BYOK models | 10 | 10 |
| Concurrent generations: Subscription models | 4 | 8 |
| Integrated model requests | 30/min | 50/min |
| Integrated model input tokens | 10,000,000/min | 30,000,000/min |
| BYOK requests | 50/min | 50/min |
| Maximum context | — | — |
| Storage quota | 50 MB | 100 MB |

An em dash (`—`) means the plan does not impose a limit. Coding plans have no daily request limit or hourly input token limit for integrated models. Concurrent generations are limited per model group; see [Concurrent generation limits](https://docs.aivax.net/docs/pricing/plans-and-limits.md#concurrent-generation-limits).

Prices do not include the [taxes on payments](https://docs.aivax.net/docs/pricing/product-pricing.md#taxes-on-payments). The quota works like the Enterprise one: it renews one month after its first use in each cycle, and all subscription models share it. See [Monthly subscription model quota](https://docs.aivax.net/docs/pricing/plans-and-limits.md#monthly-subscription-model-quota).

The usage a coding plan quota buys depends on the model and the prompts you send. A full quota is always worth more than the plan price. [AIVAX Coder](https://coder.aivax.net) shows the current value of each plan on each subscription model.

Credit top-ups have no service fee. Every other limit is the same as on [Verified Free](https://docs.aivax.net/docs/pricing/plans-and-limits.md#verified-accounts), including model access, retention, RAG, data processing, and the included daily allowances.

## Choosing between coding and Enterprise plans

Moving from an Enterprise plan to a coding plan lowers every platform limit to the Free values, except storage, which follows the coding plan quota. Before switching, check that the account fits them: the storage quota drops to the coding plan value, and gateways that use models outside the low-price group stop working.

## Subscribing

Subscribe or switch with the subscriptions API, sending `CoderLite` or `CoderPlus` as the plan to [Change Plan](https://inference.aivax.net/apidocs/llms.txt?endpoint=POST%20%2Fapi%2Fv1%2Fsubscriptions%2Fplan). `GET /api/v1/subscriptions` lists every plan with its `category` (`Enterprise` or `Coding`) and `availability` (`AllowPurchases`, `AllowRenewals` or `NotRenewable`).

Billing follows the same rules as the Enterprise plans. A new subscription charges the full monthly price and renews one month after payment confirmation; a mid-cycle change to a plan with a higher monthly price is charged now for the remaining days of the current cycle, discounting the unused days already paid; a change to a plan with a lower monthly price takes effect at the next renewal. See [Subscription renewal](https://docs.aivax.net/docs/pricing/product-pricing.md#subscription-renewal).

`GET /api/v1/accounts` reports the plan type in `planType`: `Free`, `Enterprise`, or `Coding`.
