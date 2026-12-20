---
{title: OpenAI Respostas,weight: 10,group: Inference,sourceHash: 7286e3d589a68d4a,aliases: [/docs/pt-br/inference/transports/responses.html]}
---

# OpenAI Responses

Use `POST /v1/responses` com o OpenAI Responses SDK ou [Codex](/docs/pt-br/inference/subscription-models/integration.md#codex). A AIVAX segue o formato Open Responses: envie `input` e leia `output` em vez dos campos `messages` e `choices` usados pelo [Chat Completions](/docs/pt-br/inference/chat-completions/concepts.md).

## Envie uma solicitação

Instale `openai` com `python -m pip install openai`. Defina `AIVAX_API_KEY` como sua chave de API privada da AIVAX e `AIVAX_MODEL` como um nome de modelo integrado ou um ID ou slug de [AI Gateway](/docs/pt-br/inference/ai-gateways/concepts.md). Inclua `/v1` na URL base do SDK.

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

`output_text` é uma propriedade de conveniência do SDK. No JSON bruto, procure por itens `message` em `output` e leia o `text` das partes de conteúdo `output_text` deles. O primeiro item pode ser um item de raciocínio ou uma chamada de função em vez de uma mensagem.

## Continue uma conversa

O endpoint é sem estado. A AIVAX não suporta `previous_response_id`. Envie o histórico completo em `input`, incluindo a saída anterior e a nova pergunta. Por exemplo, para dar continuidade à solicitação acima:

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

Se você usar o `conversation_token` da AIVAX, reutilize-o para restaurar o estado das ferramentas no lado do servidor. Ele não substitui o histórico da conversa.

## Chame uma função

Declare cada ferramenta com `type: "function"`, `name`, `description` e `parameters` no nível superior do objeto da ferramenta. Quando `output` contiver um `function_call`, valide seus argumentos e execute a função na sua aplicação. Anexe a saída da resposta ao histórico e, em seguida, adicione um item `function_call_output` com o mesmo `call_id` e o resultado em `output` para cada chamada.

A AIVAX ignora outros tipos de ferramenta, incluindo `web_search`, `custom` e `namespace`. Ela também ignora itens de entrada diferentes de `message`, `function_call`, `function_call_output` e `reasoning`.

## Faça o streaming da resposta

Defina `stream=True` no SDK para receber eventos enviados pelo servidor. O stream começa com `response.created`. Verifique o evento final: `response.completed` indica sucesso, enquanto `response.incomplete` e `response.failed` exigem tratamento separado. Para coletar o resultado posteriormente, use [geração assíncrona](/docs/pt-br/inference/batch/async-generations.md) sem streaming.

## Referência da API

`POST /v1/responses` também está disponível em `POST /api/v1/responses`.

<script src="https://inference.aivax.net/apidocs?embed-target=Inference%20(responses)&r=https%3A%2F%2Finference.aivax.net%2Fapidocs"></script>
