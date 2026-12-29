Source: https://docs.aivax.net/pt-br/docs/inference/chat-completions/ai-gateways.html

# Inferência com AI Gateways

Um AI Gateway pré-configura uma inferência. Quando `model` é um ID ou slug de gateway, a solicitação que você envia é apenas parte da solicitação que o modelo recebe: a AIVAX a mescla primeiro com a configuração do gateway.

```json
{
    "model": "support:50c3",
    "messages": [
        {
            "role": "user",
            "content": "Where is my order 123?"
        }
    ]
}
```

Com um gateway configurado com instruções, uma coleção e uma função de protocolo, o modelo recebe as instruções de sistema do gateway, os documentos recuperados para a pergunta e a definição da função, além da mensagem do usuário. A mesma solicitação enviada com `"model": "@openai/gpt-5-mini"` chegaria ao modelo apenas com a mensagem do usuário.

## O que o gateway define

| Área | Definido pelo gateway | A solicitação pode alterá-lo |
| --- | --- | --- |
| Modelo e provedor | Modelo, endpoint BYOK, roteamento de modelo, roteamento de provedor | Roteamento de provedor, com [`routing_options`](https://docs.aivax.net/pt-br/docs/inference/routing/setup-routing.md#override-routing-per-request) |
| Instruções | Instruções de sistema, fontes remotas, modelo de prompt, prefill | Não. A solicitação pode adicionar suas próprias mensagens `system`. |
| Parâmetros | Temperatura, top-p, penalidades, stop, limite de saída, esforço de raciocínio, verbosidade, seed | Sim, exceto `frequency_penalty` |
| Conhecimento | Coleções, estratégia de consulta, limites de resultados, reranker | [`knowledge`](https://docs.aivax.net/pt-br/docs/inference/chat-completions/processing-pipeline.md#rag) adiciona coleções e substitui as configurações de busca. Não pode remover coleções do gateway. |
| Ferramentas | Ferramentas integradas, fontes MCP, funções de protocolo, skills, shell, ferramentas brutas | A solicitação pode adicionar `tools` e `builtin_tools` e habilitar ou configurar o Bash virtual com [`sandboxing`](https://docs.aivax.net/pt-br/docs/tools/shell.md#enable-virtual-bash-for-one-request). |
| Mídia | Mecanismos de pré-processamento multimodal, `DisableMultiModalInput` | Mecanismos, com `multimodal_resolver` |
| Contexto | Janela de contexto, ação de overflow, truncamento de mensagens de ferramenta | Não |
| Política | Moderação, workers | Não |
| Apresentação | Explicações de ferramentas, fuso horário | Sim |

A lista completa de substituições de solicitação está em [Override gateway values](https://docs.aivax.net/pt-br/docs/inference/ai-gateways/using-an-ai-gateway.md#override-gateway-values). Os valores na solicitação se aplicam apenas àquela solicitação e nunca alteram o gateway.

## Precedência

Quando a mesma configuração vem de vários lugares, a mais específica vence:

1. O campo da solicitação, como `temperature` ou `routing_options`.
2. Um sufixo no nome do modelo do gateway, para roteamento; consulte [Inline routing](https://docs.aivax.net/pt-br/docs/inference/routing/inline-routing.md).
3. A configuração do gateway.
4. Os padrões do modelo.

[ZDR](https://docs.aivax.net/pt-br/docs/inference/routing/zdr.md) restringe os provedores elegíveis para inferência de texto integrada. A configuração de [provedores especiais](https://docs.aivax.net/pt-br/docs/inference/routing/special-providers.md) pode ser substituída por seleção explícita de provedor ou pela preferência `Special`.

## Chaves públicas

Chaves de API públicas podem chamar apenas gateways, pelo ID completo, e aceitam um conjunto reduzido de campos de solicitação. Com uma chave pública, as fontes MCP, funções de protocolo, ferramentas integradas, shell e skills do gateway não são usados, portanto a configuração do gateway é o único lugar onde seu comportamento é definido. Consulte [Limits](https://docs.aivax.net/pt-br/docs/inference/chat-completions/limits.md#public-api-keys).

## Quando mover configurações para um gateway

Mova uma configuração da solicitação para um gateway quando todos os clientes enviarem o mesmo valor, quando não desenvolvedores precisarem alterá-la ou quando ela não deve ser controlada pelo cliente, como instruções, ferramentas ou moderação. Mantenha-a na solicitação quando ela variar por chamada, como `metadata`, `conversation_token` ou um `response_schema` por tarefa.
