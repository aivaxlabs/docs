Source: https://docs.aivax.net/pt-br/docs/inference/ai-gateways/using-sdks.html

# Usando AI Gateways via SDKs

O endpoint de inferência segue o formato de chat completions da OpenAI, então SDKs existentes compatíveis com a OpenAI funcionam alterando a URL base e a chave de API. Carregue sua chave de API privada a partir de uma configuração segura; consulte [Faça sua primeira solicitação](https://docs.aivax.net/pt-br/docs/overview.md#make-your-first-request) para um exemplo com variável de ambiente.

```python {title="gateway.py"}
import os

from openai import OpenAI

client = OpenAI(
    base_url="https://inference.aivax.net/v1",
    api_key=os.environ["AIVAX_API_KEY"],
)

response = client.chat.completions.create(
    model="my-gateway:50c3",
    messages=[
        {"role": "user", "content": "Explain why AI gateways are useful."}
    ],
)

print(response.choices[0].message.content)
```

```js {title="gateway.js"}
import OpenAI from "openai";

const client = new OpenAI({
    baseURL: "https://inference.aivax.net/v1",
    apiKey: process.env.AIVAX_API_KEY,
});

const response = await client.chat.completions.create({
    model: "my-gateway:50c3",
    messages: [
        { role: "user", content: "Explain why AI gateways are useful." }
    ],
});

console.log(response.choices[0].message.content);
```

Substitua `my-gateway:50c3` pelo ID completo ou slug do seu gateway.

Estes exemplos usam `/v1/chat/completions`. Para `client.responses.create`, consulte [OpenAI Responses](https://docs.aivax.net/pt-br/docs/inference/transports/responses.md) (`/v1/responses`). Para `client.messages.create`, consulte [Anthropic Messages](https://docs.aivax.net/pt-br/docs/inference/transports/messages.md) (`/v1/messages`). O SDK da Anthropic espera a URL base **sem** `/v1`.

## Enviar campos AIVAX

Extensões da AIVAX, como `conversation_token`, `builtin_tools`, `response_schema`, `routing_options` ou `metadata`, não fazem parte dos parâmetros tipados do SDK. Envie-os como campos extras do corpo da solicitação:

```python
response = client.chat.completions.create(
    model="my-gateway:50c3",
    messages=[{"role": "user", "content": "What changed in my order?"}],
    extra_body={
        "conversation_token": "order-thread-1042",
        "metadata": {"workflow": "order-support"},
    },
)
```

No SDK de JavaScript, adicione os campos diretamente ao objeto da solicitação; o SDK os envia no corpo da solicitação. Em TypeScript, os campos extras podem precisar de uma conversão de tipo.

> [!NOTE]
> O argumento `extra_body` do SDK Python apenas adiciona campos ao corpo da solicitação. Ele é diferente do campo de solicitação `extra_body` da AIVAX, que encaminha JSON personalizado para um provedor BYOK; consulte [JSON personalizado](https://docs.aivax.net/pt-br/docs/inference/chat-completions/custom-json.md).

Campos que a AIVAX adiciona às respostas, como `conversation_token`, `provider` ou `generation_context`, estão disponíveis por meio da resposta bruta do SDK ou das propriedades sem tipo do objeto retornado.

## Geração assíncrona

Os endpoints `/v1/chat/completions`, `/v1/responses` e `/v1/messages` aceitam `"async": true` para enfileirar a solicitação. A API responde com HTTP `202` e um ID em vez de um completion, então envie-a com um cliente HTTP simples ou com a resposta bruta do SDK, em vez de ler o resultado como um completion. Busque o resultado armazenado posteriormente ou receba um webhook quando ele estiver pronto. Solicitações de streaming não podem ser enfileiradas. Consulte [Gerações assíncronas](https://docs.aivax.net/pt-br/docs/inference/batch/async-generations.md).

```json
{
  "model": "my-gateway:50c3",
  "input": "Summarize this report.",
  "async": true
}
```

## Solicitações longas

Solicitações com raciocínio longo ou muitas chamadas de ferramenta podem exceder o tempo limite do proxy do host padrão. Use o host de inferência direto `https://direct.inference.aivax.net/v1` como `base_url` e aumente o tempo limite do SDK; consulte [Inferência de longa duração](https://docs.aivax.net/pt-br/docs/overview.md#long-running-inference).
