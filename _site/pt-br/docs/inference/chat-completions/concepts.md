Source: https://docs.aivax.net/pt-br/docs/inference/chat-completions/concepts.html

# Conceitos de inferência

A AIVAX expõe uma API `chat/completions` compatível com a OpenAI com parâmetros adicionais da AIVAX. As adições são opcionais e foram projetadas para suportar gateways, RAG, ferramentas integradas, respostas estruturadas, pré-processamento multimodal, roteamento de provedores e metadados de cobrança.

Esta seção aborda Chat Completions. Para outros clientes, consulte [OpenAI Responses](https://docs.aivax.net/pt-br/docs/inference/transports/responses.md) (`POST /v1/responses`) ou [Anthropic Messages](https://docs.aivax.net/pt-br/docs/inference/transports/messages.md) (`POST /v1/messages`).

Use um [AI Gateway](https://docs.aivax.net/pt-br/docs/inference/ai-gateways/concepts.md) quando a mesma configuração precisar ser reutilizada ou gerenciada centralmente.

## Chamada direta ou gateway

Use uma chamada direta para tarefas simples, testes, rotinas internas e integrações em que a aplicação controla o modelo, o prompt, as ferramentas e o contexto de cada solicitação.

Use um AI Gateway quando o comportamento precisar ser estável, auditável e reutilizável. Gateways são melhores para assistentes de suporte, bots de chat, agentes RAG, ferramentas permanentes, workers, skills e configurações compartilhadas por vários clientes. Consulte [Inferência com AI Gateways](https://docs.aivax.net/pt-br/docs/inference/chat-completions/ai-gateways.md) para saber como um gateway altera uma solicitação.

Com uma chave de API privada, você pode [pesquisar coleções com `knowledge`](https://docs.aivax.net/pt-br/docs/inference/chat-completions/processing-pipeline.md#rag) ou [ativar o Bash virtual com `sandboxing`](https://docs.aivax.net/pt-br/docs/tools/shell.md#enable-virtual-bash-for-one-request) em uma chamada direta ou em uma solicitação de gateway. Ambos os campos vão junto com `model` e `messages`. Nenhum deles altera o gateway salvo.

## Como uma solicitação é executada

Uma solicitação pode envolver várias gerações do modelo. A AIVAX prepara o contexto, chama o modelo, executa quaisquer ferramentas do lado do servidor solicitadas pelo modelo, chama o modelo novamente com os resultados delas e repete até que o modelo produza uma resposta final ou solicite uma ferramenta que seu cliente deve executar.

1. **Preparar.** A AIVAX resolve o modelo ou gateway, adiciona instruções do gateway e documentos recuperados, restaura o [contexto do lado do servidor](https://docs.aivax.net/pt-br/docs/inference/chat-completions/server-side-context.md) de turnos anteriores, aplica [pré-processamento](https://docs.aivax.net/pt-br/docs/inference/chat-completions/multimodal-pre-processing.md) e moderação, e ajusta a conversa à janela de contexto.
2. **Gerar.** O provedor selecionado gera raciocínio, texto ou chamadas de ferramenta; consulte [Roteamento](https://docs.aivax.net/pt-br/docs/inference/routing/setup-routing.md) para saber como o provedor é escolhido.
3. **Executar ferramentas do lado do servidor.** [Ferramentas integradas](https://docs.aivax.net/pt-br/docs/inference/chat-completions/built-in-tools.md), [ferramentas MCP e funções de protocolo](https://docs.aivax.net/pt-br/docs/inference/chat-completions/mcp-and-protocol-functions.md) são executadas dentro da AIVAX, e o loop retorna à etapa 2.
4. **Concluir.** A AIVAX valida a [saída estruturada](https://docs.aivax.net/pt-br/docs/inference/chat-completions/structured-output.md) quando solicitada e retorna a resposta final ou as [chamadas de ferramenta do cliente](https://docs.aivax.net/pt-br/docs/inference/chat-completions/tools.md) que sua aplicação deve executar.

Apenas o resultado final é retornado como uma mensagem do assistente. Com [streaming](https://docs.aivax.net/pt-br/docs/inference/chat-completions/streaming.md), você também recebe raciocínio, eventos de ferramenta e texto parcial à medida que acontecem.

## Endpoint

<div class="request-item post">
    <span>POST</span>
    <span>
        /v1/chat/completions
    </span>
</div>

O endpoint também possui o alias de API `/api/v1/chat/completions`.

Referência:

[API endpoint reference](https://inference.aivax.net/apidocs?embed=iframe&embed-endpoint=Inference%20(chat%20completions))

## Inferência de longa duração

Como uma solicitação pode executar várias gerações e ferramentas, ela pode levar minutos. Em `https://inference.aivax.net`, uma solicitação sem streaming que excede o timeout do proxy termina com HTTP `524` enquanto a AIVAX continua processando-a. Envie solicitações longas para o host de inferência direta:

```text
https://direct.inference.aivax.net/v1
```

A solicitação ainda é síncrona: mantenha a conexão aberta e defina um timeout do cliente que cubra o tempo de processamento esperado. Caminhos, chaves e corpos de solicitação são os mesmos do host padrão. Solicitações com streaming enviam dados continuamente e raramente precisam disso. Consulte [Inferência de longa duração](https://docs.aivax.net/pt-br/docs/overview.md#long-running-inference) para um exemplo com SDK e os endpoints atendidos pelo host direto.

## Metadados da solicitação

Defina `metadata` para anexar informações de chave/valor de string à solicitação de inferência. A AIVAX armazena este objeto com a conversa registrada e o expõe aos eventos do gateway, portanto é útil para correlação operacional, como um ID de pedido, tenant, fluxo de trabalho ou chave de rastreamento interna.

```json
{
    "model": "your-model-or-gateway-id",
    "messages": [
        {
            "role": "user",
            "content": "Summarize this support ticket."
        }
    ],
    "metadata": {
        "ticket_id": "SUP-1042",
        "workflow": "support-triage"
    }
}
```

`metadata` deve ser um objeto JSON cujos nomes de propriedades e valores sejam strings. Não coloque segredos, credenciais, dados de pagamento ou payloads grandes neste campo.

## Resposta e registros de conversa

O envelope de resposta padrão de `/v1/chat/completions` inclui `generation_context`, que lista o uso cobrado pela solicitação. Defina [`json_only: true`](https://docs.aivax.net/pt-br/docs/inference/structured-responses/json-only.md) para retornar apenas o JSON final sem este envelope.

`usage` informa `prompt_tokens`, `completion_tokens` e `total_tokens`. `prompt_tokens` conta a entrada completa, incluindo a entrada em cache informada em `prompt_tokens_details.cached_tokens`. Consulte [Cache](https://docs.aivax.net/pt-br/docs/inference/chat-completions/caching.md).

Respostas para modelos integrados também incluem `provider`, a tag do provedor que atendeu à solicitação; consulte [Provedor nas respostas](https://docs.aivax.net/pt-br/docs/inference/routing/setup-routing.md#provider-in-responses).

Defina `allow_logging: false` em uma solicitação `/v1/chat/completions` para manter essa solicitação fora dos registros de conversa da conta. O padrão é `true` e não é possível ativar o registro quando o registro de conversas está desativado para a conta.

Quando o registro de conversas está ativado, o registro armazenado inclui as mensagens, ferramentas, uso, modelo, contexto de gateway e chave de API, e `metadata`. Use `conversation_token` e `metadata` para correlacionar esses registros com seu próprio fluxo de trabalho.

Em **Conversas**, abra um registro para inspecionar sua linha do tempo. Quando uma mensagem do assistente inclui raciocínio, expanda **Reasoning** para lê-lo separadamente da resposta e das chamadas de ferramenta. Históricos longos são renderizados conforme você rola. Use **Export as JSON** para pesquisar o registro completo, incluindo mensagens fora da visualização atual.

## Geração assíncrona

Adicione `"async": true` para enfileirar a solicitação em vez de aguardar o resultado. A API responde com HTTP `202` e um ID, e você busca o resultado armazenado posteriormente ou recebe um webhook quando ele estiver pronto. Solicitações com streaming não podem ser enfileiradas. Consulte [Gerações assíncronas](https://docs.aivax.net/pt-br/docs/inference/batch/async-generations.md).

```json
{
  "model": "@openai/gpt-6-luna#cheapest",
  "messages": [{ "role": "user", "content": "Summarize this report." }],
  "async": true
}
```

<span id="pricing"></span>

## Preços e limites

Consulte [Preços de inferência e moderação](https://docs.aivax.net/pt-br/docs/pricing/product-pricing.md#inference-and-moderation).
