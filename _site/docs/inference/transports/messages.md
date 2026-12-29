Source: https://docs.aivax.net/docs/inference/transports/messages.html

# Anthropic Messages

Use `POST /v1/messages` with the Anthropic SDK or [Claude Code](https://docs.aivax.net/docs/inference/subscription-models/integration.md#claude-code). Send the conversation in `messages` and put system instructions in the top-level `system` field, not in a message with the `system` role.

## Send a request

Install `anthropic` with `python -m pip install anthropic`. Set `AIVAX_API_KEY` to your private AIVAX API key and `AIVAX_MODEL` to an integrated model name or an [AI Gateway](https://docs.aivax.net/docs/inference/ai-gateways/concepts.md) ID or slug. **Omit `/v1` from the base URL** because the Anthropic SDK appends `/v1/messages`.

```python
import os
from anthropic import Anthropic

client = Anthropic(
    api_key=os.environ["AIVAX_API_KEY"],
    base_url="https://inference.aivax.net",
)

messages = [{"role": "user", "content": "Why does bread rise?"}]
reply = client.messages.create(
    model=os.environ["AIVAX_MODEL"],
    max_tokens=512,
    system="Reply in one sentence.",
    messages=messages,
)

for block in reply.content:
    if block.type == "text":
        print(block.text)
```

The response is an assistant message. Its `content` array can contain `thinking` and `tool_use` blocks as well as `text`. Check each block's type before reading it.

## Continue a conversation

For a follow-up question, preserve the entire assistant reply, not just the text you displayed. Append it to `messages` before the next user turn:

```python
messages.append({"role": "assistant", "content": reply.content})
messages.append({"role": "user", "content": "What happens without yeast?"})

follow_up = client.messages.create(
    model=os.environ["AIVAX_MODEL"],
    max_tokens=512,
    system="Reply in one sentence.",
    messages=messages,
)
```

## Handle client tools

Define each tool in `tools` with a `name`, `description` and `input_schema`. If the assistant returns `tool_use` blocks, append the assistant message to the history, validate each block's `input` and run the requested tools in your application. In the next `user` message, send a `tool_result` block for each call. Set `tool_use_id` to the corresponding `tool_use` block's `id` and put the result in `content`.

AIVAX ignores Anthropic server tools and predefined tools such as `web_search_20250305` and `bash_20250124`. It also ignores unsupported blocks such as `redacted_thinking`, `server_tool_use` and `tool_reference`. To run tools on AIVAX, configure [built-in tools](https://docs.aivax.net/docs/inference/chat-completions/built-in-tools.md) on an AI Gateway.

## Stream the message

Set `stream=True` in the SDK to receive server-sent events. After `message_start`, collect each block's `content_block_delta` events between `content_block_start` and `content_block_stop`. A successful stream ends with `message_delta` and `message_stop`. To collect the result later instead, use [async generation](https://docs.aivax.net/docs/inference/batch/async-generations.md) without streaming.

## API reference

`POST /v1/messages` is also available at `POST /api/v1/messages`.

[API endpoint reference](https://inference.aivax.net/apidocs?embed=iframe&embed-endpoint=Inference%20(Anthropic%20messages))
