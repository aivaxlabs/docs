---
{title: Usando um Gateway de IA,linkTitle: Usando um Gateway de IA,weight: 30,group: AI Gateways,sourceHash: dff0b71240e512bd,aliases: [/docs/pt-br/inference/ai-gateways/using-an-ai-gateway.html]}
---

# Usando um AI Gateway

Crie um gateway no painel ou com a API e, em seguida, chame-o através do endpoint `chat/completions` compatível com OpenAI, passando seu ID ou slug como `model`.

## Criar e gerenciar gateways

<script src="https://inference.aivax.net/apidocs?embed-target=Create%20AI%20Gateway&r=https%3A%2F%2Finference.aivax.net%2Fapidocs"></script>

<script src="https://inference.aivax.net/apidocs?embed-target=Edit%20AI%20Gateway&r=https%3A%2F%2Finference.aivax.net%2Fapidocs"></script>

Uma solicitação de edição pode conter apenas os campos a serem alterados; os campos omitidos mantêm seus valores atuais.

## Chamar o gateway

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

A solicitação contém apenas a conversa. O gateway adiciona suas instruções, documentos recuperados e ferramentas antes da execução do modelo. Para entender como essa pré-configuração altera a solicitação, consulte [Inference with AI Gateways](/docs/pt-br/inference/chat-completions/ai-gateways.md).

## Substituir valores do gateway

Solicitações enviadas com uma chave privada podem substituir valores de gateway suportados apenas para aquela solicitação. O próprio gateway não é alterado.

| Campo da solicitação | Substitui |
| --- | --- |
| `temperature`, `top_p`, `seed`, `presence_penalty` | Parâmetros de amostragem. |
| `reasoning_effort`, `verbosity` | Configurações de raciocínio e verbosidade, quando o modelo as suporta. |
| `max_completion_tokens`, `stop` | Comprimento da saída e sequências de parada. |
| `knowledge` | Adiciona [coleções e configurações de busca](/docs/pt-br/inference/chat-completions/processing-pipeline.md#rag) sem remover as coleções do gateway. |
| `sandboxing` | Habilita o [Bash virtual](/docs/pt-br/tools/shell.md#enable-virtual-bash-for-one-request). Se fornecido, `options` substitui as configurações de shell do gateway. |
| `tools` | Adiciona ferramentas do lado do cliente às ferramentas do gateway. |
| `builtin_tools` | Habilita [ferramentas integradas](/docs/pt-br/inference/chat-completions/built-in-tools.md) adicionais. |
| `response_schema`, `response_format` | [Saída estruturada](/docs/pt-br/inference/chat-completions/structured-output.md). |
| `time_zone` | O fuso horário do gateway. |
| `multimodal_resolver` | Os mecanismos de [pré-processamento multimodal](/docs/pt-br/inference/chat-completions/multimodal-pre-processing.md). |
| `tool_invocation_explanations` | [Explicações de ferramentas](/docs/pt-br/inference/response-rendering/tool-explanations.md). |
| `routing_options` | [Roteamento de provedor](/docs/pt-br/inference/routing/setup-routing.md#override-routing-per-request). |

Para comparar como o mesmo nível de `reasoning_effort` se comporta em modelos OpenAI, Claude e Gemini, consulte [how to set reasoning effort across OpenAI, Anthropic and Gemini](https://aivax.net/blog/reasoning-is-a-protocol-not-just-a-model-setting/).

`frequency_penalty` é configurado apenas no gateway. Instruções, fontes MCP, funções de protocolo, habilidades, workers e moderação não podem ser substituídos por solicitação.

Chaves de API públicas aceitam apenas um pequeno conjunto de campos de solicitação e rejeitam os demais; consulte [Limits](/docs/pt-br/inference/chat-completions/limits.md#public-api-keys).

## Testar incrementalmente

Quando um gateway se comporta de maneira inesperada, teste primeiro um prompt simples e, em seguida, adicione RAG, ferramentas, mídia ou saída estruturada um de cada vez. Isso isola o recurso que causa o problema. Consulte [Troubleshooting](/docs/pt-br/inference/chat-completions/troubleshooting.md).

## Usar um gateway a partir de clientes MCP

Para expor um modelo integrado ou um AI Gateway como uma ferramenta para um cliente MCP externo, consulte [Inference MCP](/docs/pt-br/mcp-utilities/inference-mcp.md).
