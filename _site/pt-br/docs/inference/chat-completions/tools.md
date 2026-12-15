Source: https://docs.aivax.net/pt-br/docs/inference/chat-completions/tools.html

# Ferramentas

Ferramentas permitem que o modelo solicite ações e dados. O AIVAX suporta dois modelos de execução, e uma solicitação pode usar ambos:

| | Ferramentas do lado do cliente | Ferramentas do lado do servidor |
| --- | --- | --- |
| Definidas por | `tools` na solicitação ou no gateway | Fontes MCP do gateway, funções de protocolo, skills, shell e ferramentas integradas; `builtin_tools` e [`sandboxing`](https://docs.aivax.net/pt-br/docs/tools/shell.md#enable-virtual-bash-for-one-request) na solicitação |
| Executadas por | Sua aplicação | AIVAX |
| Retornadas para você | Como `tool_calls`, que encerram a resposta | Como eventos `servertool` durante o streaming; a resposta final inclui seu efeito |
| Resultados | Sua aplicação os envia de volta como mensagens `tool` | O AIVAX os adiciona à conversa e continua |

Use ferramentas do lado do cliente quando a ação precisar ser executada na sua aplicação, por exemplo porque ela precisa do estado local do usuário ou de uma credencial que não deve sair do seu sistema. Use ferramentas do lado do servidor quando o AIVAX puder executar a ação, para que uma única solicitação conclua toda a tarefa. Consulte [MCP e funções de protocolo](https://docs.aivax.net/pt-br/docs/inference/chat-completions/mcp-and-protocol-functions.md) e [Ferramentas integradas](https://docs.aivax.net/pt-br/docs/inference/chat-completions/built-in-tools.md).

## Ferramentas do lado do cliente

Defina ferramentas do lado do cliente com o formato `tools` da OpenAI:

```json
{
    "model": "@openai/gpt-5-mini",
    "messages": [
        {
            "role": "user",
            "content": "What's the weather in Lisbon?"
        }
    ],
    "tools": [
        {
            "type": "function",
            "function": {
                "name": "get_weather",
                "description": "Returns the current weather for a city.",
                "parameters": {
                    "type": "object",
                    "properties": {
                        "city": { "type": "string" }
                    },
                    "required": ["city"]
                }
            }
        }
    ]
}
```

Quando o modelo chama uma ferramenta do lado do cliente, a resposta termina com `finish_reason: "tool_calls"`, e as chamadas são retornadas em `choices[].message.tool_calls`, ou como `delta.tool_calls` quando em streaming. Execute cada chamada e, em seguida, envie a mensagem do assistente com suas `tool_calls` e uma mensagem `tool` por chamada, usando o mesmo `tool_call_id`:

```json
{
    "model": "@openai/gpt-5-mini",
    "conversation_token": "weather-thread-7",
    "messages": [
        { "role": "user", "content": "What's the weather in Lisbon?" },
        {
            "role": "assistant",
            "content": null,
            "tool_calls": [
                {
                    "id": "call_abc123",
                    "type": "function",
                    "function": { "name": "get_weather", "arguments": "{\"city\":\"Lisbon\"}" }
                }
            ]
        },
        {
            "role": "tool",
            "tool_call_id": "call_abc123",
            "content": "{\"temperature\":21,\"condition\":\"sunny\"}"
        }
    ],
    "tools": [ "..." ]
}
```

Envie as mesmas definições de `tools` novamente na solicitação de acompanhamento. `tool_choice` e `parallel_tool_calls` são encaminhados ao provedor quando o modelo os suporta.

Ferramentas definidas no parâmetro `tools` bruto do gateway se comportam da mesma forma: são enviadas ao modelo, e seu cliente as executa.

## Misturando ferramentas do lado do cliente e do lado do servidor

Em uma solicitação, o AIVAX executa as ferramentas do lado do servidor chamadas pelo modelo e continua gerando. Quando o modelo chama uma ferramenta do lado do cliente, a resposta termina e retorna essas chamadas para você; quaisquer ferramentas do lado do servidor solicitadas na mesma etapa já foram executadas. Depois que você enviar os resultados das ferramentas do cliente, envie o mesmo `conversation_token` para que o modelo ainda veja os resultados do lado do servidor das etapas anteriores; consulte [Reutilização de sessão](https://docs.aivax.net/pt-br/docs/inference/chat-completions/session-reuse.md).

## Requisitos

- O modelo deve suportar chamada de função. Para um modelo sem chamada de ferramenta nativa confiável, um gateway pode usar um [manipulador de ferramentas](https://docs.aivax.net/pt-br/docs/inference/ai-gateways/concepts.md#tool-handler).
- Os nomes das ferramentas devem ser únicos em todas as ferramentas da solicitação. Os nomes `shell` e `read_skill` são reservados quando o shell está habilitado.
- Chaves de API públicas podem enviar `tools`, mas as ferramentas do lado do servidor do gateway não são usadas; consulte [Limites](https://docs.aivax.net/pt-br/docs/inference/chat-completions/limits.md#public-api-keys).

Cada ferramenta adiciona seu nome, descrição e esquema à entrada de cada solicitação. Exponha apenas as ferramentas de que a tarefa precisa e dê a elas nomes específicos e esquemas restritivos; consulte [Escolhendo o nome da função](https://docs.aivax.net/pt-br/docs/tools/mcp.md#choosing-the-function-name).
