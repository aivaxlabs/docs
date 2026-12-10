Source: https://docs.aivax.net/docs/partners/providers.html

# Providers

AIVAX OpenProvider protocol lets inference providers describe their model endpoints and offers to AIVAX. This integration is for organizations that operate inference services; it is separate from the [managed client account partner program](https://docs.aivax.net/docs/partners/partners.md).

## Apply

To offer your models, contact the AIVAX team through the [contact page](https://aivax.net/contact/) or email [wm@aivax.net](mailto:wm@aivax.net). Include your organization, website, the models you serve, supported API transports, and contact information. The team will review the integration and coordinate onboarding. Applying or returning a valid catalog does not guarantee acceptance or publication.

During onboarding, provide the complete HTTPS catalog URL and a provider-issued API key for AIVAX to use for both the catalog and inference requests. Keep the key confidential and coordinate changes to the URL or key with the AIVAX team. Do not embed credentials in any URL.

AIVAX can restrict which provider tags, public AIVAX models, and hosts a partner may list. If a provider tag or a host in the provider profile is not allowed, its offers are omitted. An unapproved model or inference host only affects the corresponding model or endpoint.

## Serve your catalog

AIVAX requests the configured URL with `GET`, `Authorization: Bearer <provider-issued-key>`, and `Accept: application/json`. Return HTTP `200` with `Content-Type: application/json` and the complete catalog snapshot described below.

Each successful snapshot replaces the preceding snapshot, rather than merging with it. Include every offer you want to keep. To withdraw all your offers, return a valid snapshot with `"models": []`.

For each model `name`, use the integration identifier AIVAX provides during onboarding. It may differ from both the public AIVAX model ID and the ID your endpoint accepts. A name that does not match an integration identifier does not add a model or an offer. Each model must have at least one endpoint. Set `modelName` if your endpoint accepts a different ID; otherwise AIVAX sends the integration identifier.

The endpoint `url` must be an HTTPS API base URL without credentials, a query, or a fragment. The `transport` must be `chatcompletions` or `responses`.

The [OpenProvider v1 JSON Schema](https://docs.aivax.net/schemas/openproviders/v1.json) describes the structural contract. In addition, pricing thresholds must start at zero and increase strictly, and routing tags must be unique per model. JSON Schema validation alone cannot check these cross-field rules.

Answer within 20 seconds and keep the whole snapshot at or below 3 MiB. Each listed price must be at most 1,000 USD per million tokens.

## Inference requests

AIVAX sends inference traffic to the endpoint `url` with the same provider-issued key: `Authorization: Bearer <provider-issued-key>` and `Content-Type: application/json`. For `chatcompletions`, AIVAX posts an OpenAI Chat Completions body to `<url>/chat/completions`; for `responses`, it posts an OpenAI Responses body to `<url>/responses`. When the `url` already ends with that path, AIVAX uses it as it is. Requests can be redirected, so answer the configured URL directly.

## How your offers are selected

Once AIVAX activates an approved offer, clients can include its routing tag in their [allowed providers](https://docs.aivax.net/docs/inference/routing/setup-routing.md) list. Each endpoint is addressable by a routing tag: `openproviders.<uniqueTag>` for an endpoint without a `tag`, and `openproviders.<uniqueTag>.<tag>` for a tagged endpoint, such as `openproviders.example-provider.priority`. The endpoint must also be eligible for the request's routing preference.

The tags `flex` and `batch` use flexible, economy routing. The tags `priority`, `fast`, `ultrafast`, and `lowlatency` use priority-tier routing.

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

## Pricing

Each endpoint has a `pricing` array of tiers. All prices are non-negative USD amounts per million tokens before discount. `inputPerMillionTokens` and `outputPerMillionTokens` are required. `cachedInputPerMillionTokens` and `audioPricingPerMillionTokens` are optional and may be `null`: an omitted or null price means it was not provided, not that the price is zero.

`inputTokensThreshold` is an inclusive integer input-token threshold. The first tier starts at `0`; each subsequent threshold must be strictly greater than the previous one. The applicable tier is the one with the highest threshold not exceeding the input token count. `discount` is a fraction from `0` to `1` applied to every price in that tier: for example, `0.2` applies a 20% discount to the listed prices. Send the full prices and the discount separately.
