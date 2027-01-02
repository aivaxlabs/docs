Source: https://docs.aivax.net/pt-br/docs/inference/chat-completions/processing-pipeline.html

# Pipeline de processamento

Quando uma solicitação usa um [AI Gateway](https://docs.aivax.net/pt-br/docs/inference/ai-gateways/concepts.md), a AIVAX executa uma sequência fixa de etapas antes, durante e depois de cada geração do modelo. Cada etapa pode adicionar contexto, alterar a conversa, expor ferramentas ou interromper a solicitação. Conhecer a ordem ajuda você a prever o que cada etapa pode ver: por exemplo, a moderação vê os documentos recuperados pelo RAG, mas não as descrições produzidas pelo pré-processamento multimodal.

A maioria das etapas é configurada nos parâmetros do gateway. Solicitações enviadas com uma chave privada podem substituir algumas delas; consulte [Inference with AI Gateways](https://docs.aivax.net/pt-br/docs/inference/chat-completions/ai-gateways.md).

## Ordem de execução

```mermaid
flowchart TD
    A[Request received] --> B[Prepare: skills and RAG retrieval]
    B --> C[Resolve model, provider, tools and instructions]
    C --> D[Apply request overrides]
    D --> E[Worker: message.received]
    E --> F[Restore server-side context]
    F --> G[Moderation]
    G --> H[Build system instructions]
    H --> I[Context window check and truncation]
    I --> J[Multimodal pre-processing]
    J --> K[Tool message truncation, prompt template, prefill]
    K --> L[Assemble tools]
    L --> M[Model generation]
    M -->|server-side tool calls| N[Worker: tool.called, then run tools]
    N --> H
    M -->|final answer or client tool calls| O[Structured output, usage and conversation record]
```

As etapas 1 a 6 são executadas uma vez por solicitação. As etapas 7 a 12 formam o loop agêntico e são executadas novamente toda vez que o modelo chama uma ferramenta do lado do servidor. A etapa 13 é executada uma vez, após a última geração.

| # | Etapa | Executa | O que faz |
| --- | --- | --- | --- |
| 1 | [Prepare](#rag) | Uma vez | Carrega as skills do gateway. Para estratégias de consulta por injeção, pesquisa nas coleções vinculadas e insere os resultados na última mensagem do usuário. Os contextos das coleções são adicionados às instruções do sistema. |
| 2 | Resolve | Uma vez | Resolve o modelo e o provedor por meio do [roteamento](https://docs.aivax.net/pt-br/docs/inference/routing/setup-routing.md), busca [fontes de instruções remotas](#instructions), carrega funções de protocolo, fontes de funções de protocolo, ferramentas MCP e ferramentas integradas do gateway, e aplica os [parâmetros](#parameterization) do gateway. |
| 3 | Request overrides | Uma vez | Aplica campos da solicitação como `temperature`, `tools`, `builtin_tools`, `multimodal_resolver` e `response_format`. |
| 4 | [Worker `message.received`](https://docs.aivax.net/pt-br/docs/inference/workers.md#messagereceived) | Uma vez | Chama o seu worker, que pode interromper a solicitação ou alterar mensagens, instruções, ferramentas e fontes MCP. |
| 5 | Server-side context | Uma vez | Restaura o [contexto do lado do servidor](https://docs.aivax.net/pt-br/docs/inference/chat-completions/server-side-context.md) de turnos anteriores quando o [reuso de sessão](https://docs.aivax.net/pt-br/docs/inference/chat-completions/session-reuse.md) se aplica. |
| 6 | [Moderation](https://docs.aivax.net/pt-br/docs/inference/chat-completions/moderation.md) | Uma vez | Avalia o texto da conversa e o bloqueia, ou adiciona instruções de autoavaliação e a ferramenta de recusa. |
| 7 | System instructions | Cada iteração | Junta as instruções do gateway, fontes remotas, contextos de coleções, as mensagens `system` da solicitação, a lista de skills e as orientações de explicação de ferramentas. |
| 8 | [Context truncation](https://docs.aivax.net/pt-br/docs/inference/chat-completions/context-truncation.md) | Cada iteração | Compara o tamanho aproximado da entrada com `contextMaximumSize` e aplica `contextOverflowAction`. |
| 9 | [Multimodal pre-processing](https://docs.aivax.net/pt-br/docs/inference/chat-completions/multimodal-pre-processing.md) | Cada iteração | Substitui mídia por descrições textuais usando os mecanismos configurados. |
| 10 | Message rewriting | Cada iteração | Aplica o [truncamento de mensagens de ferramenta](https://docs.aivax.net/pt-br/docs/inference/chat-completions/context-truncation.md#tool-message-truncation), o [modelo de prompt do usuário](#instructions) e, apenas na primeira iteração, o [prefill do assistente](#instructions). |
| 11 | Tool assembly | Cada iteração | Junta as ferramentas da solicitação e as ferramentas do lado do servidor. A solicitação é rejeitada quando duas ferramentas diferentes compartilham o mesmo nome. Com um [interpretador de funções](https://docs.aivax.net/pt-br/docs/inference/chat-completions/function-interpreter.md), a seleção de ferramentas acontece aqui em vez de na chamada ao provedor. |
| 12 | Generation and tools | Cada iteração | Chama o provedor. Chamadas de ferramentas do lado do servidor passam pelo [evento `tool.called` do worker](https://docs.aivax.net/pt-br/docs/inference/workers.md#toolcalled), são executadas dentro da AIVAX, passam pelo [evento `tool.fetched` do worker](https://docs.aivax.net/pt-br/docs/inference/workers.md#toolfetched) e retornam à etapa 7 com seus resultados. |
| 13 | Finalization | Uma vez | Valida ou corrige a [saída estruturada](https://docs.aivax.net/pt-br/docs/inference/chat-completions/structured-output.md), registra o uso, armazena a conversa quando o registro está ativado e notifica o [evento `message.completed` do worker](https://docs.aivax.net/pt-br/docs/inference/workers.md#messagecompleted). |

### O que a ordem significa na prática

- **Os workers são executados antes da moderação.** Um worker pode bloquear uma solicitação sem gastar moderação, e a moderação avalia a conversa depois que o worker a alterou.
- **A moderação vê os documentos recuperados.** Os resultados do RAG são inseridos na última mensagem do usuário antes da execução da moderação, de modo que a salvaguarda os avalia junto com o texto do usuário.
- **A moderação não vê a mídia.** O pré-processamento multimodal é executado após a moderação, portanto as descrições de mídia não são moderadas.
- **A moderação é executada uma vez por solicitação.** Os resultados de ferramentas produzidos durante o loop agêntico não são moderados.
- **O truncamento pode acontecer no meio de uma solicitação.** A verificação de contexto é executada em cada iteração, de modo que resultados grandes de ferramentas podem fazer com que mensagens mais antigas sejam removidas, ou um erro `Throw`, depois que algumas ferramentas já foram executadas.
- **O tamanho do contexto é medido antes do pré-processamento.** A mídia é contada pela sua estimativa de tamanho original, não pelo tamanho da sua descrição textual.
- **O modelo de prompt se aplica a cada mensagem do usuário,** incluindo mensagens que carregam documentos RAG recuperados.

## RAG

Use `knowledge` em uma [solicitação Chat Completions](https://docs.aivax.net/pt-br/docs/inference/chat-completions/concepts.md#endpoint) para pesquisar em [coleções](https://docs.aivax.net/pt-br/docs/rag/collections.md) sem configurar um gateway. Qualquer objeto `knowledge` exige uma chave de API privada com permissão `RagRead`, inclusive quando `collections` está vazio. Substitua `<collection-id>` pelo UUID de uma coleção que contenha sua política de devolução.

```json
{
    "model": "@openai/gpt-6-luna",
    "messages": [
        { "role": "user", "content": "How long do I have to return an order?" }
    ],
    "knowledge": {
        "collections": ["<collection-id>"],
        "max_results": 3,
        "min_score": 0.4
    }
}
```

Esta solicitação pesquisa até três correspondências com pontuação de pelo menos 0.4. Se `model` nomear um AI Gateway, `knowledge.collections` é adicionado às suas coleções sem duplicatas. O array é obrigatório sempre que você enviar `knowledge`. Use `"collections": []` para ajustar a pesquisa sem adicionar ou remover coleções.

Outros campos substituem o gateway apenas para esta solicitação. Omita um campo para manter a configuração do gateway. Para chamadas diretas, os padrões são:

| Campo em `knowledge` | Padrão | Como usar |
| --- | --- | --- |
| `query_strategy` | `Plain` | Escolha como formar a consulta ou deixe o modelo decidir quando pesquisar. Consulte as estratégias abaixo. |
| `query_strategy_options` | Ambos os tamanhos têm padrão `3` | Defina `concatenateContextSize` para `Concatenate` ou `rewriteContextSize` para `UserRewrite` e `FullRewrite`. Fornecer este objeto substitui as opções de estratégia do gateway. |
| `max_results` | `5` | Defina o número máximo de correspondências como um inteiro de `1` a `99`. |
| `min_score` | `0.2` | Defina um limite de pontuação de `0` a `1`, inclusive. |
| `use_references` | `false` | Defina como `true` para incluir documentos referenciados por chunks correspondentes. |
| `reranker` | Reflex | Escolha um [reranker](https://docs.aivax.net/pt-br/docs/rag/reranking.md) pelo nome, ou use `none` para desativar a reclassificação. |

Quando a última mensagem do usuário contém texto, a AIVAX pode recuperar documentos correspondentes antes da chamada ao modelo. Para estratégias de injeção, o contexto recuperado é inserido no início da última mensagem do usuário. Se uma coleção vinculada tiver seu próprio texto de contexto, esse contexto da coleção é adicionado às instruções do sistema.

Estratégias de consulta:

- `Plain`: Usa a última mensagem do usuário como consulta de pesquisa.
- `Concatenate`: Junta o número mais recente configurado de mensagens do usuário linha por linha e pesquisa com o texto combinado.
- `UserRewrite`: Reescreve mensagens recentes do usuário em uma ou mais consultas de pesquisa usando um modelo resolvedor.
- `FullRewrite`: Reescreve mensagens recentes do usuário e do assistente em uma ou mais consultas de pesquisa usando um modelo resolvedor.
- `QueryFunction`: Adiciona uma função de consulta ao modelo. O modelo decide quando pesquisar nas coleções vinculadas, e os resultados da pesquisa são retornados como respostas de ferramentas. O modelo pode restringir uma pesquisa com um [filtro de documentos](https://docs.aivax.net/pt-br/docs/rag/document-filters.md) opcional.

As estratégias de reescrita adicionam custo de modelo resolvedor (consulte [Preços](https://docs.aivax.net/pt-br/docs/pricing/product-pricing.md)) e latência. Elas são úteis quando perguntas de acompanhamento dependem de turnos anteriores.

Definir muitos resultados de RAG aumenta o uso de tokens de entrada e pode aumentar o custo final de inferência (consulte [Preços](https://docs.aivax.net/pt-br/docs/pricing/product-pricing.md)). Comece com uma contagem pequena de resultados e aumente apenas quando o modelo não tiver evidências suficientes.

## Instructions

As configurações de instruções moldam o prompt voltado ao provedor:

- **System instructions**: Adicionadas ao conjunto de instruções do sistema.
- **Remote system instruction sources**: Buscadas em URLs configuradas e adicionadas ao conjunto de instruções do sistema.
- **User prompt template**: Substitui `{prompt}` pelo texto de cada mensagem do usuário antes de enviá-la ao modelo. A mensagem com modelo é enviada apenas como texto, portanto a mídia anexada às mensagens do usuário não é enviada ao modelo quando um modelo está definido.
- **Assistant prefill**: Adiciona conteúdo inicial do assistente antes da geração quando o modelo suporta prefill.

As fontes de instruções remotas são buscadas como texto, e cada resposta tem um limite de tamanho; consulte [Limites de inferência](https://docs.aivax.net/pt-br/docs/inference/chat-completions/limits.md#remote-instruction-sources). A duração do cache delas é configurável; consulte [Limites de cache de definições remotas](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#remote-definition-caching). Os cabeçalhos configurados em uma fonte são enviados a cada busca, de modo que uma fonte pode exigir um token. Para manter um prompt editável no git e servi-lo por meio de um gateway, consulte [onde objetos de prompt podem viver após o encerramento da OpenAI](https://aivax.net/blog/openai-prompt-objects-agent-builder-shutdown-what-you-lose/).

Se uma fonte não puder ser lida (resposta acima do limite, solicitação com falha ou URL insegura), ela não contribui com texto e a solicitação em si não falha.

Alguns modelos não suportam prefill do assistente, temperatura, sequências de parada ou esforço de raciocínio. A validação integrada de modelos rejeita configurações de gateway incompatíveis quando essas limitações são conhecidas.

## Skills

Skills são pacotes de instruções sob demanda disponíveis para o modelo. Use-as para instruções especializadas de que apenas algumas tarefas precisam. Quando um gateway ativa skills, a AIVAX carrega as skills da conta configuradas no gateway e pode expor funções integradas relacionadas a skills.

Leia mais sobre [skills](https://docs.aivax.net/pt-br/docs/inference/skills.md).

## Multimodal pre-processing

O pré-processamento multimodal converte o conteúdo de mídia selecionado em texto antes da chamada principal ao modelo. Cada tipo de conteúdo (imagens, áudio, vídeo e arquivos) usa seu próprio mecanismo: um modelo multimodal menor (`InferenceLow`) ou maior (`InferenceHigh`), OCR para imagens e arquivos, ou fala para texto para áudio. Consulte [Multimodal pre-processing](https://docs.aivax.net/pt-br/docs/inference/chat-completions/multimodal-pre-processing.md) para os mecanismos aceitos.

A configuração do gateway `multimodalResolverParameters` substitui as flags obsoletas `enabledMultimodalFeatures`. Gateways que ainda usam as flags continuam funcionando com os mecanismos equivalentes até que `multimodalResolverParameters` seja definido.

Use o pré-processamento quando o modelo principal é voltado para texto ou quando você quer que a AIVAX normalize a mídia em contexto textual. Para modelos multimodais diretos, envie a mídia original sem pré-processamento para que o modelo possa inspecioná-la diretamente.

## Parameterization

O gateway define opções padrão de solicitação ao modelo, como:

- `temperature`
- `top_p`
- `presence_penalty`
- `frequency_penalty`
- `stop`
- `max_completion_tokens`
- `reasoning_effort`
- `verbosity`

Valores no nível da solicitação podem substituir valores do gateway quando o endpoint suporta o parâmetro. `seed` é aceito apenas por solicitação. `frequency_penalty` é configurado apenas no gateway e não é substituído por solicitação. Alguns modelos integrados rejeitam parâmetros específicos, e provedores BYOK podem ter suas próprias restrições.

## Context truncation

`contextMaximumSize`, `contextOverflowAction` e `toolContextCount` mantêm conversas longas dentro de um tamanho máximo de entrada. Consulte [Context truncation](https://docs.aivax.net/pt-br/docs/inference/chat-completions/context-truncation.md).

## Moderation

A moderação de entrada bloqueia solicitações inseguras ou fora da política antes que o modelo principal as responda. Consulte [Moderation](https://docs.aivax.net/pt-br/docs/inference/chat-completions/moderation.md).

## Server-side tools

Ferramentas do lado do servidor são funções internas executadas pela AIVAX durante a inferência. Elas podem vir de:

- Ferramentas integradas.
- Funções de protocolo.
- Fontes remotas de funções de protocolo.
- Fontes MCP.
- RAG QueryFunction.
- Skills.
- Ambiente bash opcional.

Eventos de ferramentas do lado do servidor podem ser transmitidos aos clientes como atualizações `servertool`.

## Built-in tools

Ferramentas integradas podem ser configuradas em um gateway ou fornecidas por solicitação com `builtin_tools`. As flags de ferramentas integradas disponíveis incluem:

- `DateTime` — data e hora atuais por meio de `get_date_time`, no fuso horário do gateway (`parameters.timeZone`, padrão `America/Sao_Paulo`).
- `WebSearch`
- `OpenUrl`
- `Code`
- `Request`
- `Remember`
- `GenerateWebPage`
- `GenerateDocument`
- `XPostsSearch`
- `ImageGeneration`

Consulte [Built-in tools](https://docs.aivax.net/pt-br/docs/tools/builtin-tools.md).

## MCP and protocol functions

Ferramentas listadas por uma fonte MCP ficam disponíveis para o modelo com seus esquemas declarados. Os resultados de ferramentas MCP podem incluir texto, imagens e áudio; os resultados de mídia são anexados à conversa como mensagens adicionais quando suportado.

Funções de protocolo expõem callbacks HTTP ou URLs de callback da AIVAX como ferramentas chamáveis pelo modelo. Fontes remotas de funções de protocolo são buscadas e armazenadas em cache antes que suas ferramentas fiquem disponíveis para o modelo.

Consulte [Protocol functions](https://docs.aivax.net/pt-br/docs/tools/protocol-functions.md) e [MCP](https://docs.aivax.net/pt-br/docs/tools/mcp.md).

## Function interpreter

O interpretador de funções está obsoleto. Consulte [Function interpreter](https://docs.aivax.net/pt-br/docs/inference/chat-completions/function-interpreter.md).

## Workers

Workers chamam seu endpoint externo durante eventos do gateway, para que seu próprio código possa permitir, interromper ou alterar a solicitação. Configure os eventos do worker e os detalhes do endpoint nos parâmetros do gateway, e implemente o comportamento do evento no seu endpoint. Consulte [AI Workers](https://docs.aivax.net/pt-br/docs/inference/workers.md).
