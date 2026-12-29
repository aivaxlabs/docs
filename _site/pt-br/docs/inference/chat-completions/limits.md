Source: https://docs.aivax.net/pt-br/docs/inference/chat-completions/limits.html

# Limites de inferência

Esta página lista os limites que se aplicam a solicitações `chat/completions`. As taxas de solicitação em nível de conta e os limites de plano estão documentados em [Planos e limites](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md).

## Limites de taxa

As solicitações contam para os limites do plano da conta para modelos integrados ou BYOK e retornam `429 Too Many Requests` quando um limite é atingido. Solicitações para modelos de assinatura também retornam `429` quando a cota mensal de modelos de assinatura do plano é esgotada. Consulte [Planos e limites](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md).

## Janela de contexto

A janela de contexto é o tamanho máximo de entrada do modelo. Um gateway pode definir um limite inferior com `contextMaximumSize` e escolher o que acontece quando uma conversa excede esse limite; consulte [Truncamento de contexto](https://docs.aivax.net/pt-br/docs/inference/chat-completions/context-truncation.md).

Contas Free não verificadas também têm um limite de contexto de entrada em nível de plano, mesmo quando o modelo ou o gateway permite mais. Consulte [Contas verificadas](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#verified-accounts) e [Planos de codificação](https://docs.aivax.net/pt-br/docs/pricing/coding-plans.md#plans) para limites específicos do plano.

## Fontes de instrução remotas

Cada resposta de fonte de instrução remota pode ter no máximo 5 MB. Consulte [Pipeline de processamento](https://docs.aivax.net/pt-br/docs/inference/chat-completions/processing-pipeline.md#instructions).

## Comprimento da saída

`max_completion_tokens` limita a saída gerada. `max_tokens` é aceito como alias. Quando omitido, aplica-se o padrão do modelo.

## Token de conversa

- `conversation_token` aceita qualquer string não vazia com 128 caracteres ou menos.
- O estado da ferramenta no lado do servidor é mantido por uma hora após seu último uso.
- `idempotency_key` é um alias obsoleto de `conversation_token`.

Consulte [Reutilização de sessão](https://docs.aivax.net/pt-br/docs/inference/chat-completions/session-reuse.md).

## Saída estruturada

O JSON Healing faz 3 tentativas por padrão. `healing_options.max_attempts` aceita de 1 a 10. Consulte [JSON Healing](https://docs.aivax.net/pt-br/docs/inference/structured-responses/json-healing.md).

## Mídia

- Solicitações com arquivos ou vídeos exigem um saldo mínimo de conta maior do que solicitações com imagens ou áudio.
- URLs de mídia externas devem ser acessíveis sem autenticação. Aplicam-se limites de tamanho específicos do provedor.
- Vídeos grandes devem ser enviados por URL em vez de base64.

Consulte [Entrada e multimodalidade](https://docs.aivax.net/pt-br/docs/inference/chat-completions/input-and-multimodality.md#media-requirements).

## Duração da solicitação

Uma solicitação pode executar várias gerações e chamadas de ferramenta. Em `https://inference.aivax.net`, uma solicitação não-streaming que excede o tempo limite do proxy retorna `524`. Use streaming ou envie solicitações longas para o host de inferência direto; consulte [Inferência de longa duração](https://docs.aivax.net/pt-br/docs/inference/chat-completions/concepts.md#long-running-inference).

Cada tentativa de chamar um modelo tem 180 segundos para começar a produzir texto, raciocínio ou uma chamada de ferramenta. Keep-alives e atualizações de uso não estendem esse prazo. O limite se aplica tanto a solicitações streaming quanto não-streaming. O limite de 180 segundos se aplica à primeira saída do modelo, não à duração total da solicitação. Consulte [Streaming](https://docs.aivax.net/pt-br/docs/inference/chat-completions/streaming.md#pricing-and-limits).

## Chaves de API públicas

Chaves públicas são projetadas para código que roda em um navegador. Com uma chave pública, `chat/completions`:

- aceita apenas o ID completo de um gateway em `model`, não slugs ou nomes de modelos integrados;
- aceita apenas estes campos de solicitação: `model`, `messages`, `prompt`, `temperature`, `top_p`, `top_k`, `seed`, `tools`, `reasoning_effort`, `max_completion_tokens`, `stream`, `conversation_token` e `idempotency_key`. Qualquer outro campo retorna `400 Bad Request`;
- não usa as fontes MCP do gateway, funções de protocolo, ferramentas integradas, shell ou skills;
- aplica limites de taxa de solicitação e de tokens por chave e por endereço remoto. Consulte [Chaves de API públicas](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#public-api-keys) para os valores.

Consulte [Autenticação](https://docs.aivax.net/pt-br/docs/authentication.md) antes de expor uma chave pública.
