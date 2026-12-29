Source: https://docs.aivax.net/docs/generations/images.html

# Image Generation

Use Image Generation to create images from a text prompt in an application workflow. Typical uses include draft illustrations for editorial review, product mockups, marketing variations for A/B testing, and placeholder art that a designer refines later.

Authenticate requests with an AIVAX API key. See [Authentication](https://docs.aivax.net/docs/authentication.md) for authorization guidance.

## Choose a model

Select an image-generation model available to the authenticated account. Model availability and capabilities can change, so obtain current options from the platform instead of depending on a fixed list in this guide.

When several models are available, compare them by capability:

- **Reference images:** only some models accept `referenceImages`.
- **Variations:** decide how many images you need per prompt; see [Image generation limits](https://docs.aivax.net/docs/pricing/plans-and-limits.md#image-generation) for the accepted `count` range.
- **Wait time:** image requests on some models take a while. For those, send the request to `https://direct.inference.aivax.net` and raise your client timeout, as described in [long-running inference](https://docs.aivax.net/docs/overview.md#long-running-inference).

## Generate an image

Use prompts that state the outcome you need rather than relying on vague visual labels. Include the important details, such as the subject, environment, framing, and any text that must be present. One request can carry a single prompt or an array of prompts. Each prompt generates `count` images, and their URLs come back grouped by input prompt.

Control the output with these optional fields:

- `size`: the image dimensions, either as a `"1024x1024"` string or as `{ "width": 1024, "height": 1024 }`. The default is 1080×1920. The model may adjust the size to a dimension it supports.
- `format`: `png`, `jpeg` or `webp`. When omitted, the image keeps the format produced by the model.
- `quality`: an integer that sets the `jpeg` or `webp` encoding quality. It has no effect on `png`. When the image is converted and `quality` is omitted, 90 is used.

Each prompt group returns `images`, the URLs of the delivered images, and `outputs`, one entry per requested image in request order. Each entry has a `url` and the `cost` charged for it. When an image fails, its entry has a `null` URL and an `error` message. The group `cost` is the sum charged for that prompt. A request can succeed with some failed images, so check `outputs`.

Supply reference images when the selected model supports them and the output must follow an existing subject, style, or composition. Each entry is a public HTTP(S) URL or a `data:image/png`, `data:image/jpeg`, `data:image/webp`, or `data:image/gif` base64 data URI. See [Pricing and limits](#pricing-and-limits) for request limits. References guide the result; they do not guarantee identity preservation, so inspect the output before publishing.

Treat generated assets as drafts and review them for accuracy, brand suitability, and unintended content before release. When the first result is close but not right, iterate by tightening one element at a time — subject detail, composition, style constraint — rather than rewriting the whole prompt at once.

The embedded reference is the source of truth for the request shape, supported options, and response fields.

[API endpoint reference](https://inference.aivax.net/apidocs?embed=iframe&embed-endpoint=Generate%20images)

To let an MCP-compatible agent or IDE generate images without calling this endpoint directly, use the [Media generation MCP](https://docs.aivax.net/docs/mcp-utilities/media-generation-mcp.md). For a Claude Code setup, see [generate images in Claude Code with an MCP server](https://aivax.net/blog/generate-images-and-speech-from-claude-code-with-mcp/).

## Async generation

Add `"async": true` to queue the generation instead of keeping the request open. The API answers with HTTP `202` and an ID, and you fetch the stored result later or receive a webhook when it is done. See [Async generations](https://docs.aivax.net/docs/inference/batch/async-generations.md).

```json
{
  "input": "A kitten playing with a ball",
  "model": "@alibaba/wan-image-2.7-pro",
  "async": true
}
```

<span id="pricing-limits-and-errors"></span>

## Pricing and limits

See [Image generation pricing](https://docs.aivax.net/docs/pricing/product-pricing.md#image-generation) and the [shared daily limit](https://docs.aivax.net/docs/pricing/plans-and-limits.md#built-in-tools-and-web-search).

Reference-image counts are subject to the API limit and the model-specific `maxReferenceImages` limit reported by the image model catalog; use the lower of the two limits to avoid a provider rejection. Output dimensions and `quality` must meet the validation ranges in [Image generation limits](https://docs.aivax.net/docs/pricing/plans-and-limits.md#image-generation).

If a request fails, revise the reported validation issue before retrying.
