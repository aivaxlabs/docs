---
{title: Mensagens da Anthropic,weight: 20,group: Inference,sourceHash: 964571dc901a5d0e,aliases: [/docs/pt-br/inference/transports/messages.html]}
---

# Mensagens da Anthropic

Use `POST /v1/messages` com o SDK da Anthropic ou [Claude Code](/docs/pt-br/inference/subscription-models/integration.md#claude-code). Envie a conversa em `messages` e coloque as instruções do sistema no campo `system` de nível superior, não em uma mensagem com o papel `system`.

## Envie uma solicitação

Instale `anthropic` com `python -m pip install anthropic`. Defina `AIVAX_API_KEY` como sua chave de API privada da AIVAX e `AIVAX_MODEL` como o nome de um modelo integrado ou um ID ou slug de [AI Gateway](/docs/pt-br/inference/ai-gateways/concepts.md). **Omita `/v1` da URL base** porque o SDK da Anthropic adiciona `/v1/messages`.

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

A resposta é uma mensagem do assistente. Seu array `content` pode conter blocos `thinking` e `tool_use`, bem como `text`. Verifique o tipo de cada bloco antes de lê-lo.

## Continue uma conversa

Para uma pergunta de acompanhamento, preserve toda a resposta do assistente, não apenas o texto que você exibiu. Adicione-a a `messages` antes da próxima vez do usuário:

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

## Lide com ferramentas do cliente

Defina cada ferramenta em `tools` com um `name`, `description` e `input_schema`. Se o assistente retornar blocos `tool_use`, adicione a mensagem do assistente ao histórico, valide o `input` de cada bloco e execute as ferramentas solicitadas na sua aplicação. Na próxima mensagem `user`, envie um bloco `tool_result` para cada chamada. Defina `tool_use_id` como o `id` do bloco `tool_use` correspondente e coloque o resultado em `content`.

A AIVAX ignora ferramentas de servidor da Anthropic e ferramentas predefinidas, como `web_search_20250305` e `bash_20250124`. Ela também ignora blocos não suportados, como `redacted_thinking`, `server_tool_use` e `tool_reference`. Para executar ferramentas na AIVAX, configure [ferramentas integradas](/docs/pt-br/inference/chat-completions/built-in-tools.md) em um AI Gateway.

## Transmita a mensagem

Defina `stream=True` no SDK para receber eventos enviados pelo servidor. Após `message_start`, colete os eventos `content_block_delta` de cada bloco entre `content_block_start` e `content_block_stop`. Um stream bem-sucedido termina com `message_delta` e `message_stop`. Para coletar o resultado posteriormente, use [geração assíncrona](/docs/pt-br/inference/batch/async-generations.md) sem streaming.

## Referência da API

`POST /v1/messages` também está disponível em `POST /api/v1/messages`.

<script src="https://inference.aivax.net/apidocs?embed-target=Inference%20(Anthropic%20messages)&r=https%3A%2F%2Finference.aivax.net%2Fapidocs"></script>
