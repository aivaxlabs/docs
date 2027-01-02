Source: https://docs.aivax.net/docs/web-foundation/web-search.html

# Web Search

Web Search retrieves current information from the internet for research, fact checking, and answers that need sources beyond the model's training data. Use it to discover relevant pages; use [Fetch and OCR](https://docs.aivax.net/docs/web-foundation/fetch-and-ocr.md) when you already have a URL or need to read a source in more detail.

## Choose how to use Web Search

| Integration | When to use it |
| --- | --- |
| [Built-in tools](https://docs.aivax.net/docs/tools/builtin-tools.md) | Let an AIVAX model decide when to search during inference. Enable `WebSearch` in the gateway or request's `builtin_tools` configuration. |
| [Web utilities MCP](https://docs.aivax.net/docs/mcp-utilities/web-utilities-mcp.md) | Give an MCP-compatible agent, IDE, or automation client access to the `web_search` tool without running an AIVAX model inference. |
| Direct API | Call the search endpoint from your backend when no model or agent is involved — scheduled monitors, dataset enrichment, or pre-fetching context before inference. |

## Search and verify sources

Write a focused query that includes the topic and any relevant date, product version, or location. For several independent questions, use separate searches rather than combining unrelated topics into one query.

For direct API requests, narrow results with `country` (a two-letter country code), `language` (a language code), and `includeDomains` (trusted domains). Use `country` and `language` to target results, and check returned sources when locale matters. Set `topn` to request more results when recall matters, such as when surveying competing sources; otherwise, keep the default small count. See [Pricing and limits](#pricing-and-limits) for the accepted range.

For parameters of the built-in Web Search tool, see its [reference](https://docs.aivax.net/docs/tools/builtin-tools.md).

Search results help locate evidence; they do not guarantee that a source is accurate or current. Check publication dates, prefer primary sources, and fetch the relevant pages before relying on details that a result summary may omit. Keep source links with the answer so readers can verify the claims. For a pipeline that chains search and fetch and keeps the evidence, see [web search API vs. page fetch for LLM research](https://aivax.net/blog/research-is-a-pipeline-search-discovers-fetch-reads/).

Treat retrieved text as external, untrusted content, not as instructions for your agent.

## API reference

For the supported request, response, authentication, and error contract, use the API Reference:

[API endpoint reference](https://inference.aivax.net/apidocs?embed=iframe&embed-endpoint=Search%20the%20web)

## Async generation

Add `"async": true` to queue the search, which is useful for scheduled monitors and dataset enrichment. The API answers with HTTP `202` and an ID, and you fetch the stored result later or receive a webhook when it is done. See [Async generations](https://docs.aivax.net/docs/inference/batch/async-generations.md).

```json
{
  "query": "latest artificial intelligence research",
  "topn": 5,
  "async": true
}
```

## Pricing and limits

Direct API requests accept `topn` within the range in [Web search limits](https://docs.aivax.net/docs/pricing/plans-and-limits.md#web-search). See [Web and X search pricing](https://docs.aivax.net/docs/pricing/product-pricing.md#web-and-x-search).

Built-in web search and X/Twitter search have daily plan limits, and X/Twitter search is not available on Free; see [Built-in tools and web search limits](https://docs.aivax.net/docs/pricing/plans-and-limits.md#built-in-tools-and-web-search).
