Source: https://docs.aivax.net/pt-br/docs/inference/chat-completions/caching.html

# Cache

O cache de prompt reduz o custo da entrada que o provedor já processou. A AIVAX também armazena em cache descrições de mídia e definições remotas para que não sejam processadas ou buscadas novamente.

## Cache de prompt

Provedores que suportam cache de prompt reutilizam o processamento de um prefixo de solicitação idêntico. Os tokens de entrada em cache são cobrados à taxa de cache do modelo, que é inferior à sua taxa de entrada. As taxas por modelo estão listadas na página **Modelos** do painel e em `GET /v1/models`.

A resposta informa a parte em cache da entrada em `prompt_tokens_details.cached_tokens`:

```json
{
    "usage": {
        "prompt_tokens": 4508,
        "completion_tokens": 96,
        "total_tokens": 4604,
        "prompt_tokens_details": {
            "cached_tokens": 4096
        }
    }
}
```

`prompt_tokens` conta a entrada completa, incluindo a parte em cache informada em `prompt_tokens_details.cached_tokens`. Subtraia `cached_tokens` dele para obter a entrada não armazenada em cache.

Envie `prompt_cache_key` para agrupar solicitações que compartilham um prefixo, como as solicitações de um gateway ou de um usuário; a AIVAX o encaminha para o provedor. Provedores que não o suportam o ignoram.

### Mantenha o prefixo estável

O cache corresponde apenas a um prefixo idêntico, portanto coloque o conteúdo estável primeiro e o conteúdo variável por último:

- Mantenha as instruções do sistema, definições de ferramentas e listas de habilidades inalteradas entre solicitações. As instruções do gateway são um prefixo estável por padrão; fontes de instrução remotas o alteram sempre que seu conteúdo muda.
- Não coloque carimbos de data/hora, IDs de solicitação ou valores específicos do usuário nas instruções do sistema. Envie-os na mensagem mais recente do usuário ou em `metadata`.
- Acrescente novas mensagens ao final do histórico em vez de reescrever as anteriores. [Truncamento de contexto](https://docs.aivax.net/pt-br/docs/inference/ai-gateways/concepts.md#context-window-and-truncation) e [truncamento de mensagens de ferramenta](https://docs.aivax.net/pt-br/docs/inference/ai-gateways/concepts.md#tool-message-truncation) reescrevem mensagens anteriores e reduzem os acertos de cache.
- Documentos RAG recuperados são inseridos na mensagem mais recente do usuário, portanto não quebram o prefixo das mensagens anteriores.

Para entender uma baixa taxa de acertos no seu próprio uso, consulte [por que a taxa de acertos de cache de prompt é baixa](https://aivax.net/blog/low-prompt-cache-hit-rate-prefix-breakers-compaction/).

## Resultados de pré-processamento multimodal

Os resultados de [pré-processamento multimodal](https://docs.aivax.net/pt-br/docs/inference/chat-completions/multimodal-pre-processing.md) são armazenados em cache por conteúdo e mecanismo. Quando a mesma mídia é resolvida novamente com o mesmo mecanismo, a AIVAX reutiliza a descrição e não a cobra novamente. Alterar o mecanismo processa e cobra o conteúdo novamente.

Isso é importante quando você reenvia o histórico completo: uma imagem anexada na primeira vez não é descrita novamente em cada vez seguinte.

## Definições remotas

A AIVAX armazena em cache recursos que um gateway busca nos seus servidores. Durações padrão, intervalos configuráveis e o período de reutilização da fonte do protocolo estão listados em [Limites de cache de definições remotas](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#remote-definition-caching).

Chamadas de ferramenta nunca são armazenadas em cache: cada chamada de ferramenta MCP ou de função de protocolo chega ao seu servidor.

Reduza a duração do cache enquanto desenvolve uma fonte e aumente-a em produção para reduzir solicitações ao seu servidor e a latência da primeira chamada.

## Estado de ferramenta do lado do servidor

As chamadas de ferramenta do lado do servidor e os resultados das turnos recentes são mantidos por uma hora após seu último uso, para que uma solicitação com o mesmo `conversation_token` possa restaurá-los. A AIVAX nunca retorna uma resposta armazenada para uma solicitação repetida. Consulte [Reutilização de sessão](https://docs.aivax.net/pt-br/docs/inference/chat-completions/session-reuse.md).
