Source: https://docs.aivax.net/pt-br/docs/inference/chat-completions/streaming.html

# Streaming

Defina `stream: true` para receber a resposta como eventos enviados pelo servidor (SSE) enquanto ela é gerada. Os fragmentos da resposta são enviados como linhas `data:` com objetos JSON `chat.completion.chunk`, e o stream termina com `data: [DONE]`. Os eventos de keep-alive contêm `%ping%` em vez disso, e o [streaming com `json_only`](#streaming-with-json_only) envia JSON bruto em vez de um chunk. SDKs compatíveis com OpenAI analisam esse formato diretamente.

Use o streaming para chats voltados ao usuário, para que o usuário veja o progresso enquanto o raciocínio e as ferramentas são executados. O streaming também mantém os dados fluindo, de modo que solicitações longas raramente atinjam timeouts de proxy.

## Tipos de evento

| O chunk contém | Significado |
| --- | --- |
| `choices[].delta.content` | Um fragmento do texto da resposta. |
| `choices[].delta.reasoning` | Um fragmento do raciocínio do modelo, quando o modelo o retorna. |
| `choices[].delta.tool_calls` | Uma chamada de ferramenta [do lado do cliente](https://docs.aivax.net/pt-br/docs/inference/chat-completions/tools.md). O stream então termina com `finish_reason: "tool_calls"`. |
| `servertool` | Uma mudança de estado de ferramenta [do lado do servidor](#server-side-tool-events). `choices` está vazio. |
| `usage` | O último chunk antes de `[DONE]`, com `finish_reason` e uso de tokens. |
| `error` | Uma falha após o início do stream; consulte [Erros durante um stream](#errors-during-a-stream). |

Cada chunk inclui `id`, o ID da mensagem AIVAX (`aivx_...`), `model` e `provider`. O último chunk antes de `[DONE]` também inclui `conversation_token`. Armazene ambos para continuar a conversa; consulte [Reutilização de sessão](https://docs.aivax.net/pt-br/docs/inference/chat-completions/session-reuse.md).

Preserve a ordem em que os eventos chegam. O raciocínio, os eventos de ferramenta e o texto da resposta de um turno do assistente podem ser intercalados.

## Eventos de ferramenta do lado do servidor

Enquanto o AIVAX executa uma ferramenta integrada, uma ferramenta MCP ou uma função de protocolo, ele envia chunks com um objeto `servertool`:

```json
{
    "object": "chat.completion.chunk",
    "choices": [],
    "servertool": {
        "name": "web_search",
        "id": "call-example-id-0",
        "contents": "{\"query\":\"weather forecast today\"}",
        "state": "Created",
        "explanation": null
    }
}
```

| Campo | Descrição |
| --- | --- |
| `name` | Nome da ferramenta. |
| `id` | ID da chamada de ferramenta. Todos os eventos de uma chamada compartilham esse ID. |
| `contents` | Argumentos da ferramenta como uma string JSON. |
| `state` | `Created` quando a chamada começa, depois `Completed` ou `Failed`. |
| `explanation` | `{ "reason", "goal" }` quando as [explicações de ferramenta](https://docs.aivax.net/pt-br/docs/inference/response-rendering/tool-explanations.md) estão ativadas e o modelo as forneceu; caso contrário, `null`. |

Para receber o raciocínio e a atividade de ferramenta como blocos de texto dentro de `delta.content` em vez de campos separados, use `rendering_mode: "textual_blocks"`; consulte [Orientação de apresentação do chat](https://docs.aivax.net/pt-br/docs/inference/response-rendering/chat-presentation-guidance.md).

## Chunk de uso

O último chunk antes de `[DONE]` tem um `delta` vazio, o `finish_reason` final e `usage`:

```json
{
    "object": "chat.completion.chunk",
    "choices": [
        { "index": 0, "finish_reason": "stop", "delta": {} }
    ],
    "usage": {
        "prompt_tokens": 4508,
        "completion_tokens": 96,
        "total_tokens": 4604,
        "prompt_tokens_details": { "cached_tokens": 4096, "audio_tokens": 0 }
    },
    "conversation_token": "support-ticket-1042"
}
```

`prompt_tokens` inclui a entrada em cache (`prompt_tokens_details.cached_tokens`); consulte [Cache](https://docs.aivax.net/pt-br/docs/inference/chat-completions/caching.md).

## Keep-alive

Enquanto um stream está aberto, o AIVAX envia um evento de keep-alive com os dados `%ping%` a cada 15 segundos, para que os proxies não fechem uma conexão ociosa durante chamadas de ferramenta longas. Ignore eventos cujos dados sejam `%ping%`. Se o seu analisador SSE espera JSON em cada evento, pule esses eventos ou desative o keep-alive.

Para desativar o keep-alive, envie o cabeçalho de solicitação:

```text
Sse-Stream-Options: no-ping
```

Desative-o apenas quando nada entre o seu cliente e o AIVAX fechar conexões ociosas. Para interromper uma solicitação de streaming, feche a conexão. O AIVAX cancela a geração pendente quando detecta a desconexão. Desativar os keep-alives pode atrasar a detecção.

## Preços e limites

Cada tentativa de chamar um modelo tem um prazo para começar a produzir texto, raciocínio ou uma chamada de ferramenta. Keep-alives e atualizações de uso não estendem esse prazo. O limite se aplica tanto a solicitações de streaming quanto às que não são de streaming e à primeira saída do modelo, não à duração total da solicitação. Consulte [Limites de inferência](https://docs.aivax.net/pt-br/docs/inference/chat-completions/limits.md#request-duration) para o prazo.

## Erros durante um stream

Assim que o stream começa, o status HTTP já é `200`. Uma falha é enviada como um chunk com `finish_reason: "error"` e um objeto `error`, seguido de `[DONE]`:

```json
{
    "object": "chat.completion.chunk",
    "choices": [
        { "index": 0, "finish_reason": "error", "delta": { "content": "" } }
    ],
    "error": {
        "code": "service_unavailable",
        "message": "The inference provider is unavailable right now. Please, try again later."
    }
}
```

Verifique cada chunk quanto a `error` e trate-o como uma solicitação com falha. O texto já recebido pertence a uma resposta incompleta; descarte-o ou marque-o como incompleto. Use [o código de erro](https://docs.aivax.net/pt-br/docs/inference/chat-completions/troubleshooting.md#error-codes) para decidir se deve alterar a solicitação ou tentar novamente mais tarde. Uma rejeição não reconhecida pode incluir a mensagem original, enquanto uma indisponibilidade em um modelo integrado pode retornar uma mensagem genérica.

## Streaming com `json_only`

Com `json_only: true`, o AIVAX gera primeiro o JSON completo e o envia como um único evento SSE contendo o JSON bruto, seguido de `[DONE]`. O evento não é um `chat.completion.chunk`. Consulte [Somente JSON](https://docs.aivax.net/pt-br/docs/inference/structured-responses/json-only.md).
