Source: https://docs.aivax.net/docs/partners/providers.html

# Providers

AIVAX OpenProvider protocol lets inference providers describe their model endpoints and offers to AIVAX. This integration is for organizations that operate inference services; it is separate from the [managed client account partner program](https://docs.aivax.net/docs/partners/partners.md).

## Apply

To offer your models, contact the AIVAX team through the [contact page](https://aivax.net/contact/) or email [wm@aivax.net](mailto:wm@aivax.net). Include your organization, website, the models you serve, supported API transports, and contact information. The team will review the integration and coordinate onboarding. Applying or returning a valid catalog does not guarantee acceptance or publication.

During onboarding, provide the complete HTTPS catalog URL and a provider-issued API key for AIVAX to use for both the catalog and inference requests. Keep the key confidential and coordinate changes to the URL or key with the AIVAX team. Do not embed credentials in any URL.

AIVAX can restrict which provider tags, exact partner catalog model names, and hosts a partner may list. Model filtering matches `models[].name` exactly—the catalog identifier agreed with AIVAX—not the public AIVAX model name or `endpoints[].modelName`. Clients continue using the unchanged public model names. If a provider tag or a host in the provider profile is not allowed, its offers are omitted. An unapproved model or inference host only affects the corresponding model or endpoint.

## Serve your catalog

AIVAX requests the configured URL with `GET`, `Authorization: Bearer <provider-issued-key>`, and `Accept: application/json`. Return HTTP `200` with `Content-Type: application/json` and the complete catalog snapshot described below.

Each successful snapshot replaces the preceding snapshot, rather than merging with it. Include every offer you want to keep. To withdraw all your offers, return a valid snapshot with `"models": []`.

For each model `name`, use the exact catalog identifier agreed with AIVAX during onboarding. It may differ from both the public AIVAX model name and the ID your endpoint accepts. When model filtering is enabled, AIVAX ignores offers whose catalog names are not on the approved list. Each model must have at least one endpoint. Set `modelName` if your endpoint accepts a different ID; otherwise AIVAX sends the catalog identifier.

The endpoint `url` must be an HTTPS API base URL without credentials, a query, or a fragment. The `transport` must be `chatcompletions` or `responses`.

The [OpenProvider v1 JSON Schema](https://docs.aivax.net/schemas/openproviders/v1.json) describes the structural contract. In addition, pricing thresholds must start at zero and increase strictly, and routing tags must be unique per model. JSON Schema validation alone cannot check these cross-field rules.

The snapshot must meet the size, response-time and price constraints listed in [Pricing and limits](#pricing-and-limits).

## Inference requests

AIVAX sends inference traffic to the endpoint `url` with the same provider-issued key: `Authorization: Bearer <provider-issued-key>` and `Content-Type: application/json`. For `chatcompletions`, AIVAX posts an OpenAI Chat Completions body to `<url>/chat/completions`; for `responses`, it posts an OpenAI Responses body to `<url>/responses`. When the `url` already ends with that path, AIVAX uses it as it is. Requests can be redirected, so answer the configured URL directly.

## Request fields and streaming

AIVAX always requests a stream from your endpoint, even when the client asks AIVAX for a non-streaming response. Implement streaming for every endpoint you list.

| Transport | Fields AIVAX sends |
|---|---|
| `chatcompletions` | `stream: true` and `stream_options: { "include_usage": true }`. Include token usage in the final usage chunk when available. |
| `responses` | `stream: true` and `store: false`, without `stream_options`. Include token usage in `response.completed` when available. |

Return `text/event-stream`. Put each JSON payload on a single `data:` line; AIVAX does not reassemble JSON split across SSE lines. Send the normal end-of-stream marker or completion event for your transport, then close the response body. A Chat Completions `[DONE]` marker does not close the body by itself. Include cached-token counts when available. If token counts are missing, AIVAX may estimate usage.

Tools and structured output appear only when the request calls for them. Tool-enabled requests can include `tools` and `tool_choice: "auto"`. A structured output schema uses `response_format` in Chat Completions and `text.format` in Responses. On reasoning requests, Responses can receive `reasoning.effort` with `reasoning.summary: "auto"` instead of `reasoning_effort`.

## How your offers are selected

Once AIVAX activates an approved offer, clients can include its routing tag in their [allowed providers](https://docs.aivax.net/docs/inference/routing/setup-routing.md) list. Each endpoint is addressable by a routing tag: `openproviders.<uniqueTag>` for an endpoint without a `tag`, and `openproviders.<uniqueTag>.<tag>` for a tagged endpoint, such as `openproviders.example-provider.priority`. The endpoint must also be eligible for the request's routing preference.

## Flex and Priority tiers

| Tier | When to use it | Catalog `tag` |
|---|---|---|
| Standard | Your regular online service, with the price and performance most clients should get by default. | Omit `tag` or set it to `null`. |
| Flex | A lower-priced offer for workloads that can tolerate more variable latency or capacity. | `flex` (`batch` is an alias). |
| Priority | A separate offer for latency-sensitive workloads, for example an endpoint with reserved capacity or faster responses. | `priority` (`fast`, `ultrafast`, and `lowlatency` are aliases). |

Within each step of the client's allowed-provider list, `Balanced` prefers eligible Standard endpoints. It considers Flex or Priority when no eligible Standard endpoint matches that step. Clients can also list a tier's full routing tag explicitly. Other routing preferences can select either tier: `Cheapest` can favor a lower-priced Flex offer, while `Fastest` favors responsiveness and does not guarantee that a Priority offer wins.

A tier tag does not add `service_tier` to the request body or change the transport. In particular, `batch` is still an online streaming endpoint, not a batch-job API. Configure the endpoint URL or upstream `modelName` so requests reach the service tier you advertised.

## Provider errors

Use an HTTP status that describes what went wrong if you can reject the request before streaming starts. Return a clear JSON error rather than returning `200` with an error message as model output. Once streaming has started, report a generation failure using the transport's error format, not as assistant text.

| HTTP status | When to return it | Effect on routing |
|---|---|---|
| `400` | The request is malformed or contains invalid or unsupported parameters. | No automatic penalty. |
| `413` | The request body is too large. | No automatic penalty. |
| `422` | The request is well formed, but this endpoint cannot process its input, for example because it does not support an attached media type. | AIVAX skips this endpoint for the current request and can try another eligible endpoint. This does not lower the endpoint's routing quality for other requests. |
| `401`, `403` | The credential is missing or invalid (`401`), or it is valid but not allowed to use this endpoint or model (`403`). | Penalized. |
| `402` | The calling account has insufficient credit to use the service. | Penalized. |
| `429` | The provider has reached a rate, quota, or concurrency limit. | Penalized, even if the limit is temporary. |
| `5xx` | The provider cannot serve a valid request, for example because of a server failure, temporary outage, or upstream timeout. | Penalized. |
| `404`, `405`, `410` | The route or model is missing (`404`), the method is not supported (`405`), or the resource is permanently withdrawn (`410`). Remove withdrawn offers from your catalog. | No automatic penalty from the status alone. |
| `408`, `423`, `424`, `426`, `498` | Use `408` if the client did not finish sending the request in time. Use `423`, `424`, or `426` only for a locked resource, failed dependency, or required protocol upgrade, respectively. `498` is nonstandard; use `401` for invalid credentials. | No automatic penalty from the status alone. |

A stream can fail even after an HTTP `200`. An idle timeout or a provider error before the first token can lower the endpoint's quality; a stream error that clearly identifies invalid input is treated differently. If AIVAX detects an error message presented as model output, it can rule out the endpoint for the current request without lowering its quality for other requests. AIVAX can try another eligible endpoint before a response has started; do not rely on failover to replace content already streamed to the client.

### Traffic monitoring, offline status, and uptime

AIVAX monitors whether inference requests complete successfully. An HTTP `2xx` does not guarantee a successful response if the stream fails. A failed request does not always lower the endpoint's routing quality.

Repeated provider failures can cause an endpoint to stop receiving new requests temporarily, even while its offer remains in the catalog.

`performanceMetrics.uptime` is the availability fraction you report for the endpoint. Report a representative share of successful service checks over your measurement period (`0.9941` means `99.41%`), or omit it if you do not have a reliable measurement. AIVAX can use the reported value when comparing eligible offers. This figure is separate from the availability AIVAX observes on its own traffic. High reported uptime does not prevent AIVAX from temporarily treating the endpoint as offline.

## Example snapshot

```json
{
  "provider": {
    "name": "Example Provider",
    "uniqueTag": "example-provider",
    "websiteUrl": "https://example.com/",
    "iconUrl": "https://example.com/icon.svg",
    "legalDocuments": {
      "privacyPolicy": "https://example.com/privacy",
      "usageTerms": "https://example.com/terms",
      "dataSharing": "https://example.com/data-sharing",
      "dataProcessingAgreement": "https://example.com/dpa"
    },
    "usageData": {
      "availableCredits": 12.5
    }
  },
  "models": [
    {
      "name": "<aivax-integration-model-identifier>",
      "endpoints": [
        {
          "url": "https://api.example.com/v1",
          "transport": "chatcompletions",
          "dataCollection": "Unknown",
          "tag": "priority",
          "performanceMetrics": {
            "throughput": 125.2,
            "latency": 2.42,
            "uptime": 0.9941
          },
          "technicalInformation": {
            "inputContextWindow": 500000,
            "outputContextWindow": 131072,
            "quantization": "int4",
            "region": "us"
          },
          "pricing": [
            {
              "inputTokensThreshold": 0,
              "discount": 0.2,
              "pricing": {
                "inputPerMillionTokens": 0.1,
                "outputPerMillionTokens": 0.5,
                "cachedInputPerMillionTokens": 0.01,
                "audioPricingPerMillionTokens": 0.2
              }
            }
          ]
        }
      ]
    }
  ]
}
```

This example assumes a catalog URL on `https://api.example.com`, such as `https://api.example.com/catalog`. Replace the example URLs with your own URLs and the model placeholder with the integration identifier supplied by AIVAX. The provider name, unique tag, website, icon, privacy policy, and usage terms identify your service. The name is at most 100 characters and cannot contain a colon or control characters. The unique tag is at most 64 characters and uses lowercase letters, digits, and single hyphens between them. Model identifiers are at most 256 characters without whitespace. `dataSharing` and `dataProcessingAgreement` are optional legal-document URLs. `usageData` and its `availableCredits` balance are optional; the balance is in the provider's currency, not necessarily USD.

## Endpoint metadata

- `dataCollection` is your declared data-handling classification: `Zero`, `PromptNoTraining`, `PromptWithTraining`, `PromptWithPublishing`, or `Unknown`. Omit it or use `null` when not declared. Declare `Zero` only if the endpoint does not retain prompts. AIVAX uses that declaration to make the endpoint eligible for zero-data-retention (ZDR) routing.
- `tag` is an optional endpoint label: `batch`, `flex`, `priority`, `fast`, `ultrafast`, or `lowlatency`. It may also be `null`. The `batch` tag selects the Flex group; it does not change the endpoint's transport to a batch API. An omitted or null tag produces the routing tag `openproviders.<uniqueTag>`; another tag produces `openproviders.<uniqueTag>.<tag>`. Resulting tags must be unique within each model.
- `technicalInformation.inputContextWindow` and `outputContextWindow` are independent positive token limits, not values to add together. `quantization` and `region` are optional strings or `null`; quantization is at most 64 characters and region is a two-letter ASCII country code.
- `performanceMetrics` is optional, and each metric may be omitted. `throughput` is output tokens per second, `latency` is seconds until the first token, and `uptime` is a fraction from 0 to 1. Supply measurements that represent your current service.

All URLs in the snapshot use HTTPS and must not contain credentials.

## Pricing and limits

Your endpoint must meet the response-time, snapshot-size, and listed-price limits in [Provider endpoint limits](https://docs.aivax.net/docs/pricing/plans-and-limits.md#provider-endpoints).

Each endpoint has a `pricing` array of tiers. All prices are non-negative USD amounts per million tokens before discount. `inputPerMillionTokens` and `outputPerMillionTokens` are required. `cachedInputPerMillionTokens` and `audioPricingPerMillionTokens` are optional and may be `null`: an omitted or null price means it was not provided, not that the price is zero.

`inputTokensThreshold` is an inclusive integer input-token threshold. The first tier starts at `0`; each subsequent threshold must be strictly greater than the previous one. The applicable tier is the one with the highest threshold not exceeding the input token count. `discount` is a fraction from `0` to `1` applied to every price in that tier: for example, `0.2` applies a 20% discount to the listed prices. Send the full prices and the discount separately.
