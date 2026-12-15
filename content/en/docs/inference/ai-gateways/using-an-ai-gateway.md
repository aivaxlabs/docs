---
{title: Using an AI Gateway,linkTitle: Using an AI Gateway,weight: 30,group: AI Gateways}
---

# Using an AI Gateway

Create a gateway in the dashboard or with the API, then call it through the OpenAI-compatible `chat/completions` endpoint by passing its ID or slug as `model`.

## Create and manage gateways

<script src="https://inference.aivax.net/apidocs?embed-target=Create%20AI%20Gateway&r=https%3A%2F%2Finference.aivax.net%2Fapidocs"></script>

<script src="https://inference.aivax.net/apidocs?embed-target=Edit%20AI%20Gateway&r=https%3A%2F%2Finference.aivax.net%2Fapidocs"></script>

An edit request may contain only the fields to change; omitted fields keep their current values.

## Call the gateway

<script src="https://inference.aivax.net/apidocs?embed-target=Inference%20(chat%20completions)&r=https%3A%2F%2Finference.aivax.net%2Fapidocs"></script>

```json
{
    "model": "support:50c3",
    "messages": [
        {
            "role": "user",
            "content": "How do I reset my password?"
        }
    ]
}
```

The request carries only the conversation. The gateway adds its instructions, retrieved documents, and tools before the model runs. To understand how this pre-configuration changes the request, see [Inference with AI Gateways](/docs/inference/chat-completions/ai-gateways.md).

## Override gateway values

Requests sent with a private key can override supported gateway values for that request only. The gateway itself is not changed.

| Request field | Overrides |
| --- | --- |
| `temperature`, `top_p`, `seed`, `presence_penalty` | Sampling parameters. |
| `reasoning_effort`, `verbosity` | Reasoning and verbosity settings, when the model supports them. |
| `max_completion_tokens`, `stop` | Output length and stop sequences. |
| `knowledge` | Adds [collections and search settings](/docs/inference/chat-completions/processing-pipeline.md#rag) without removing gateway collections. |
| `sandboxing` | Enables [virtual Bash](/docs/tools/shell.md#enable-virtual-bash-for-one-request). If supplied, `options` replaces the gateway's shell settings. |
| `tools` | Adds client-side tools to the gateway tools. |
| `builtin_tools` | Enables additional [built-in tools](/docs/inference/chat-completions/built-in-tools.md). |
| `response_schema`, `response_format` | [Structured output](/docs/inference/chat-completions/structured-output.md). |
| `time_zone` | The gateway time zone. |
| `multimodal_resolver` | The [multimodal pre-processing](/docs/inference/chat-completions/multimodal-pre-processing.md) engines. |
| `tool_invocation_explanations` | [Tool explanations](/docs/inference/response-rendering/tool-explanations.md). |
| `routing_options` | [Provider routing](/docs/inference/routing/setup-routing.md#override-routing-per-request). |

To compare how the same `reasoning_effort` level behaves on OpenAI, Claude and Gemini models, see [how to set reasoning effort across OpenAI, Anthropic and Gemini](https://aivax.net/blog/reasoning-is-a-protocol-not-just-a-model-setting/).

`frequency_penalty` is configured only on the gateway. Instructions, MCP sources, protocol functions, skills, workers, and moderation cannot be overridden per request.

Public API keys accept only a small set of request fields and reject the others; see [Limits](/docs/inference/chat-completions/limits.md#public-api-keys).

## Test incrementally

When a gateway behaves unexpectedly, test a plain prompt first, then add RAG, tools, media, or structured output one at a time. This isolates the resource that causes the problem. See [Troubleshooting](/docs/inference/chat-completions/troubleshooting.md).

## Use a gateway from MCP clients

To expose an integrated model or an AI Gateway as a tool for an external MCP client, see [Inference MCP](/docs/mcp-utilities/inference-mcp.md).
