Source: https://docs.aivax.net/pt-br/docs/inference/structured-responses/reasoning-and-tools.html

# Raciocínio e ferramentas

Uma solicitação estruturada pode usar um modelo de raciocínio e ferramentas. O modelo raciocina e chama ferramentas como em qualquer outra solicitação, e o AIVAX valida o JSON apenas quando o modelo escreve sua resposta final.

## Como a solicitação é executada

1. O modelo recebe as mensagens, as ferramentas e o esquema.
2. Ele pode raciocinar e chamar ferramentas quantas vezes precisar. Chamadas de ferramentas e seus resultados não são verificados em relação ao esquema.
3. Quando o modelo responde sem chamar mais ferramentas, o AIVAX lê o JSON dessa resposta e o valida em relação ao `response_schema`.
4. Se o JSON estiver ausente ou inválido, o AIVAX envia os erros de validação de volta ao modelo e pede uma nova resposta. Consulte [JSON Healing](https://docs.aivax.net/pt-br/docs/inference/structured-responses/json-healing.md).

Apenas respostas JSON com falha contam para `max_attempts`. Chamadas de ferramentas e raciocínio não consomem tentativas.

## De onde vem o JSON

O AIVAX lê o JSON do conteúdo da resposta final, nunca do raciocínio. A resposta pode conter o JSON sozinho ou dentro de um bloco de código Markdown.

Diga ao modelo para colocar o JSON em sua resposta final. Um modelo que escreve o resultado apenas em seu raciocínio produz uma resposta vazia, o que falha na validação.

## Streaming

Com `response_schema` e healing, o texto da resposta não é transmitido em streaming enquanto está sendo gerado, porque uma resposta parcial ou inválida pode ser substituída por uma nova tentativa. O raciocínio, eventos de chamada de ferramentas e uso ainda são transmitidos em streaming, para que o cliente possa mostrar o progresso. O JSON validado chega no final do stream.

Com `json_only`, o stream carrega apenas o JSON final. Consulte [JSON-only](https://docs.aivax.net/pt-br/docs/inference/structured-responses/json-only.md).

## Exemplo

```json
{
    "model": "@google/gemini-3.5-flash-lite",
    "messages": [
        {
            "role": "user",
            "content": "Find the current population of Lisbon and return it as JSON with the source URL."
        }
    ],
    "reasoning_effort": "low",
    "builtin_tools": {
        "tools": ["WebSearch"]
    },
    "response_schema": {
        "type": "object",
        "properties": {
            "city": { "type": "string" },
            "population": { "type": "integer" },
            "source_url": { "type": "string" }
        },
        "required": ["city", "population", "source_url"]
    }
}
```

O modelo pesquisa na web primeiro, depois escreve a resposta final. Apenas essa resposta precisa corresponder ao esquema.

## Recomendações

- Use um modelo que suporte chamada de ferramentas quando a solicitação tiver ferramentas, ou um gateway com um manipulador de ferramentas.
- Adicione campos de fonte ou evidência ao esquema quando a aplicação precisar saber de onde um valor veio.
- Mantenha os resultados das ferramentas curtos. Resultados longos ou ruidosos dificultam que o modelo produza um JSON válido no final.
- Espere solicitações mais longas: raciocínio, chamadas de ferramentas e novas tentativas se somam. Use o host de inferência direta para solicitações estruturadas de longa duração, conforme descrito em [Concepts](https://docs.aivax.net/pt-br/docs/inference/structured-responses/concepts.md#long-running-structured-requests).
