Source: https://docs.aivax.net/docs/inference/chat-completions/concepts.html

# Inference concepts

AIVAX exposes an OpenAI-compatible `chat/completions` API with additional AIVAX parameters. The additions are optional and are designed to support gateways, RAG, built-in tools, structured responses, multimodal pre-processing, provider routing, and billing metadata.

This section covers Chat Completions. For other clients, see [OpenAI Responses](https://docs.aivax.net/docs/inference/transports/responses.md) (`POST /v1/responses`) or [Anthropic Messages](https://docs.aivax.net/docs/inference/transports/messages.md) (`POST /v1/messages`).

Use an [AI Gateway](https://docs.aivax.net/docs/inference/ai-gateways/concepts.md) when the same configuration must be reused or centrally managed.

## Direct call or gateway

Use a direct call for simple tasks, tests, internal routines, and integrations where the application controls the model, prompt, tools, and context for each request.

Use an AI Gateway when behavior needs to be stable, auditable, and reusable. Gateways are better for support assistants, chat bots, RAG agents, permanent tools, workers, skills, and configurations shared by multiple clients. See [Inference with AI Gateways](https://docs.aivax.net/docs/inference/chat-completions/ai-gateways.md) for how a gateway changes a request.

With a private API key, you can [search collections with `knowledge`](https://docs.aivax.net/docs/inference/chat-completions/processing-pipeline.md#rag) or [enable virtual Bash with `sandboxing`](https://docs.aivax.net/docs/tools/shell.md#enable-virtual-bash-for-one-request) on a direct call or a gateway request. Both fields go alongside `model` and `messages`. Neither changes the saved gateway.

## How a request runs

One request can involve several model generations. AIVAX prepares the context, calls the model, runs any server-side tools the model requests, calls the model again with their results, and repeats until the model produces a final answer or requests a tool your client must run.

1. **Prepare.** AIVAX resolves the model or gateway, adds gateway instructions and retrieved documents, restores [server-side context](https://docs.aivax.net/docs/inference/chat-completions/server-side-context.md) from earlier turns, applies [pre-processing](https://docs.aivax.net/docs/inference/chat-completions/multimodal-pre-processing.md) and moderation, and fits the conversation to the context window.
2. **Generate.** The selected provider generates reasoning, text, or tool calls; see [Routing](https://docs.aivax.net/docs/inference/routing/setup-routing.md) for how the provider is chosen.
3. **Run server-side tools.** [Built-in tools](https://docs.aivax.net/docs/inference/chat-completions/built-in-tools.md), [MCP tools, and protocol functions](https://docs.aivax.net/docs/inference/chat-completions/mcp-and-protocol-functions.md) run inside AIVAX, and the loop returns to step 2.
4. **Finish.** AIVAX validates [structured output](https://docs.aivax.net/docs/inference/chat-completions/structured-output.md) when requested, and returns the final answer, or the [client tool calls](https://docs.aivax.net/docs/inference/chat-completions/tools.md) your application must run.

Only the final result is returned as an assistant message. With [streaming](https://docs.aivax.net/docs/inference/chat-completions/streaming.md), you also receive reasoning, tool events, and partial text as they happen.

## Endpoint

<div class="request-item post">
    <span>POST</span>
    <span>
        /v1/chat/completions
    </span>
</div>

The endpoint also has the API alias `/api/v1/chat/completions`.

Reference:

[API endpoint reference](https://inference.aivax.net/apidocs?embed=iframe&embed-endpoint=Inference%20(chat%20completions))

## Long-running inference

Because one request can run several generations and tools, it can take minutes. On `https://inference.aivax.net`, a non-streaming request that exceeds the proxy timeout ends with HTTP `524` while AIVAX keeps processing it. Send long requests to the direct inference host instead:

```text
https://direct.inference.aivax.net/v1
```

The request is still synchronous: keep the connection open and set a client timeout that covers the expected processing time. Paths, keys, and request bodies are the same as on the default host. Streaming requests send data continuously and rarely need it. See [Long-running inference](https://docs.aivax.net/docs/overview.md#long-running-inference) for an SDK example and the endpoints the direct host serves.

## Request metadata

Set `metadata` to attach string key/value information to the inference request. AIVAX stores this object with the logged conversation and exposes it to gateway events, so it is useful for operational correlation such as an order ID, tenant, workflow, or internal trace key.

```json
{
    "model": "your-model-or-gateway-id",
    "messages": [
        {
            "role": "user",
            "content": "Summarize this support ticket."
        }
    ],
    "metadata": {
        "ticket_id": "SUP-1042",
        "workflow": "support-triage"
    }
}
```

`metadata` must be a JSON object whose property names and values are strings. Do not place secrets, credentials, payment data, or large payloads in this field.

## Response and conversation records

The standard `/v1/chat/completions` response envelope includes `generation_context`, which lists the usage billed for the request. Set [`json_only: true`](https://docs.aivax.net/docs/inference/structured-responses/json-only.md) to return only the final JSON without this envelope.

`usage` reports `prompt_tokens`, `completion_tokens`, and `total_tokens`. `prompt_tokens` counts the full input, including the cached input reported in `prompt_tokens_details.cached_tokens`. See [Caching](https://docs.aivax.net/docs/inference/chat-completions/caching.md).

Responses for integrated models also include `provider`, the tag of the provider that served the request; see [Provider in responses](https://docs.aivax.net/docs/inference/routing/setup-routing.md#provider-in-responses).

Set `allow_logging: false` in a `/v1/chat/completions` request to keep that request out of the account conversation logs. It defaults to `true` and cannot enable logging when conversation logging is disabled for the account.

When conversation logging is enabled, the stored record includes the messages, tools, usage, model, gateway and API key context, and `metadata`. Use `conversation_token` and `metadata` to correlate these records with your own workflow.

In **Conversations**, open a record to inspect its timeline. When an assistant message includes reasoning, expand **Reasoning** to read it separately from the answer and tool calls. Long histories render as you scroll. Use **Export as JSON** to search the full record, including messages outside the current view.

## Async generation

Add `"async": true` to queue the request instead of waiting for the result. The API answers with HTTP `202` and an ID, and you fetch the stored result later or receive a webhook when it is done. Streaming requests cannot be queued. See [Async generations](https://docs.aivax.net/docs/inference/batch/async-generations.md).

```json
{
  "model": "@openai/gpt-6-luna#cheapest",
  "messages": [{ "role": "user", "content": "Summarize this report." }],
  "async": true
}
```

<span id="pricing"></span>

## Pricing and limits

See [Inference and moderation pricing](https://docs.aivax.net/docs/pricing/product-pricing.md#inference-and-moderation).
