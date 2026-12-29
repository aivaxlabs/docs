Source: https://docs.aivax.net/docs/inference/transports/responses.html

# OpenAI Responses

Use `POST /v1/responses` with the OpenAI Responses SDK or [Codex](https://docs.aivax.net/docs/inference/subscription-models/integration.md#codex). AIVAX follows the Open Responses format: send `input` and read `output` instead of the `messages` and `choices` fields used by [Chat Completions](https://docs.aivax.net/docs/inference/chat-completions/concepts.md).

## Send a request

Install `openai` with `python -m pip install openai`. Set `AIVAX_API_KEY` to your private AIVAX API key and `AIVAX_MODEL` to an integrated model name or an [AI Gateway](https://docs.aivax.net/docs/inference/ai-gateways/concepts.md) ID or slug. Include `/v1` in the SDK base URL.

```python
import os
from openai import OpenAI

client = OpenAI(
    api_key=os.environ["AIVAX_API_KEY"],
    base_url="https://inference.aivax.net/v1",
)

response = client.responses.create(
    model=os.environ["AIVAX_MODEL"],
    instructions="Reply in one sentence.",
    input="Why does bread rise?",
)
print(response.output_text)
```

`output_text` is an SDK convenience property. In the raw JSON, look for `message` items in `output` and read the `text` of their `output_text` content parts. The first item can be a reasoning item or a function call instead of a message.

## Continue a conversation

The endpoint is stateless. AIVAX does not support `previous_response_id`. Send the full history in `input`, including the previous output and the new question. For example, to follow up on the request above:

```python
follow_up = client.responses.create(
    model=os.environ["AIVAX_MODEL"],
    instructions="Reply in one sentence.",
    input=[
        {"role": "user", "content": "Why does bread rise?"},
        *response.output,
        {"role": "user", "content": "What happens without yeast?"},
    ],
)
print(follow_up.output_text)
```

If you use AIVAX's `conversation_token`, reuse it to restore server-side tool state. It does not replace the conversation history.

## Call a function

Declare each tool with `type: "function"`, `name`, `description` and `parameters` at the top level of the tool object. When `output` contains a `function_call`, validate its arguments and run the function in your application. Append the response output to the history, then add a `function_call_output` item with the same `call_id` and the result in `output` for each call.

AIVAX ignores other tool types, including `web_search`, `custom` and `namespace`. It also ignores input items other than `message`, `function_call`, `function_call_output` and `reasoning`.

## Stream the response

Set `stream=True` in the SDK to receive server-sent events. The stream starts with `response.created`. Check the final event: `response.completed` indicates success, while `response.incomplete` and `response.failed` require separate handling. To collect the result later instead, use [async generation](https://docs.aivax.net/docs/inference/batch/async-generations.md) without streaming.

## API reference

`POST /v1/responses` is also available at `POST /api/v1/responses`.

[API endpoint reference](https://inference.aivax.net/apidocs?embed=iframe&embed-endpoint=Inference%20(responses))
