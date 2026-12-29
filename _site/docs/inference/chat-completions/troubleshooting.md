Source: https://docs.aivax.net/docs/inference/chat-completions/troubleshooting.html

# Troubleshooting inference

AIVAX uses two response styles:

- OpenAI-compatible endpoints return an OpenAI-style `error` object.
- Account and administrative endpoints return an AIVAX response envelope with an error or a successful `data` value.

| Status | What to check |
| --- | --- |
| `400 Bad Request` | Confirm the model or gateway identifier and remove unsupported parameters from the request. |
| `401 Unauthorized` | Confirm that the private key is present, complete, active, and sent through the SDK configuration. |
| `402 Payment Required` | Review [Pricing](https://docs.aivax.net/docs/pricing/product-pricing.md) and confirm that the account is ready for a billable request. |
| `403 Forbidden` | Confirm that the key type, model, or selected resource allows this operation. |
| `429 Too Many Requests` | Retry later and review [Plans and limits](https://docs.aivax.net/docs/pricing/plans-and-limits.md) before increasing request volume. If the message says the subscription model quota is exhausted, it renews one month after the first request that used it; use another model in the meantime. See [Monthly subscription model quota](https://docs.aivax.net/docs/pricing/plans-and-limits.md#monthly-subscription-model-quota). |
| `500 Internal Server Error` | An unexpected error occurred. Retry later. |
| `503 Service Unavailable` | A service AIVAX depends on is temporarily unavailable. Retry after the interval in the `Retry-After` header. |
| `524` or proxy timeout | The request took longer than the proxy allows while AIVAX was still processing it. Send it to the [direct inference host](https://docs.aivax.net/docs/overview.md#long-running-inference) with a longer client timeout. |

If the request still fails, verify in this order:

1. `base_url` is `https://inference.aivax.net/v1`.
2. The API key is available to your process and is a private key.
3. The selected model or gateway exists and is available to the account.
4. For a gateway, test a plain prompt before adding RAG, tools, media, or structured output so you can isolate configuration problems.

## Errors during streaming

After a stream starts, the HTTP status is already `200`. A failure is reported as a final chunk with `finish_reason: "error"` and an `error` object with `code` and `message`, followed by `[DONE]`. Check for this chunk instead of relying on the status code; see [Streaming](https://docs.aivax.net/docs/inference/chat-completions/streaming.md#errors-during-a-stream).

## Error codes

Use `error.code` to decide what to do in both HTTP error responses and Chat Completions stream chunks. AIVAX maps recognized provider failures to common codes in the OpenAI-compatible `error` object. Use `error.message` for diagnosis, not for string matching.

For example, a request blocked by a content policy can return this response. The broad `type` is the same as for an invalid parameter, but the `code` tells your application which problem to address.

```json
{
    "error": {
        "message": "The request was rejected by the content policy.",
        "type": "invalid_request_error",
        "param": null,
        "code": "content_policy_violation"
    }
}
```

For other failures, `error.type` can retain the original type or be `null` in a stream. For example, handle `context_length_exceeded` regardless of the value of `error.type`.

| `error.code` | What happened | What to do |
| --- | --- | --- |
| `invalid_request_error` | The request was rejected. | Check the HTTP status and message. Correct the request or credentials before resending. |
| `content_policy_violation` | A content policy blocked the request. | Explain the restriction to the user. Do not resend the same input. |
| `context_length_exceeded` | The request exceeded the model's context window. | Shorten the conversation, remove attachments or lower the output limit. |
| `rate_limit_error` | A rate limit or quota was reached. | Reduce concurrency. If a quota is exhausted, wait for it to reset instead of retrying repeatedly. |
| `overloaded` | The service is at capacity. | Wait before retrying and reduce parallel requests. |
| `gateway_request_timeout` | The request timed out, possibly before the first token. | Check whether any tools ran before starting another request. |
| `stream_read_timeout` | The stream stopped delivering data in time. | Mark partial output as incomplete. Do not append a new response to it. |
| `service_unavailable` | A required service could not complete the request. | Honor `Retry-After` when present. An HTTP `503` can use this code even when a stream would report a more specific failure. |
| `server_error` | AIVAX encountered an unexpected error. | Retry later if safe. If it persists, report the time, model and error code to support. |

For temporary failures, limit the number of attempts and increase the delay between them. Before repeating a request, check for actions that could run twice, such as sending a message.

### Unrecognized errors

When AIVAX does not recognize a provider's request rejection, it forwards the original message and any available code to your application. If no code is available, a rejected request can return `invalid_request_error`. For an unfamiliar code, use the HTTP status table above. If the stream has already started, treat the error as a failed generation, not a successful `200` response.

This does not mean every provider response is passed through. For integrated models, an outage can return a generic availability message. During Chat Completions streaming, a gateway using your own provider key (BYOK) can return the original provider message. Review messages for sensitive information before logging or displaying them.

## Interrupted responses

For subscription models, Chat Completions can automatically retry some interruptions before you receive any output. If the stream stops after you receive part of the answer, treat that answer as incomplete. Check which tools ran before sending a new request so you don't repeat actions such as sending a message.

## Common problems

| Symptom | What to check |
| --- | --- |
| The model ignores an image, audio, or file. | The model may not support that modality, or the gateway has `DisableMultiModalInput`. See [Input and multimodality](https://docs.aivax.net/docs/inference/chat-completions/input-and-multimodality.md#when-a-multimodal-request-fails). |
| `Failed to generate a valid JSON response.` | JSON Healing reached its attempt limit. Simplify the schema or the instructions before raising `max_attempts`; see [JSON Healing](https://docs.aivax.net/docs/inference/structured-responses/json-healing.md). |
| The model repeats tool calls from earlier turns. | The request does not reuse the same `conversation_token`, or the state expired. See [Session reuse](https://docs.aivax.net/docs/inference/chat-completions/session-reuse.md). |
| `The 'X' parameter is not allowed with public API keys.` | Public keys accept a reduced set of fields. See [Limits](https://docs.aivax.net/docs/inference/chat-completions/limits.md#public-api-keys). |
| A conversation suddenly fails with a message-size error. | The conversation exceeded the gateway context limit or the Free plan cap. See [Limits](https://docs.aivax.net/docs/inference/chat-completions/limits.md#context-window). |
| A routed request fails although the model exists. | No eligible provider remains after routing, ZDR, or special-provider rules. See [Setup routing](https://docs.aivax.net/docs/inference/routing/setup-routing.md). |
