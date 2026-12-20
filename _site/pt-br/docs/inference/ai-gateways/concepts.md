Source: https://docs.aivax.net/pt-br/docs/inference/ai-gateways/concepts.html

# Conceitos do AI Gateway

Um AI Gateway armazena uma configuração de inferência reutilizável. Passe o ID ou slug do gateway no campo `model` da solicitação, e a AIVAX aplica as configurações de modelo, instruções, coleções RAG, ferramentas, skills, workers, moderação e controles de contexto antes de chamar o modelo.

Use um gateway quando o mesmo comportamento deve ser reutilizado por vários clientes ou alterado sem fazer redeploy da aplicação chamadora. Use uma [chamada de inferência direta](https://docs.aivax.net/pt-br/docs/inference/chat-completions/concepts.md) quando a aplicação controla o modelo, o prompt, as ferramentas e o contexto de cada solicitação.

Trate a configuração do gateway como sensível: `GET /api/v1/ai-gateways/<id>` retorna os parâmetros completos para a conta proprietária, incluindo `apiKey` em texto simples quando o gateway usa uma chave de provedor externo.

## Limite de responsabilidade

Um gateway separa dois papéis:

- **A aplicação cliente** envia mensagens e, com uma chave privada, substituições opcionais de solicitação.
- **O administrador do gateway** controla a política operacional: qual modelo é executado, o que lhe é instruído, o que ele pode ler, quais ferramentas ele pode chamar e quais limites se aplicam.

Esse limite permite alterar um modelo, um prompt ou uma lista de ferramentas em um só lugar enquanto cada cliente continua chamando o mesmo identificador. Cada recurso abaixo é opcional. Comece com um modelo e instruções de sistema, e adicione outros recursos apenas quando o caso de uso exigir: cada ferramenta, skill ou coleção adiciona tokens de entrada e custo.

As seções abaixo descrevem o que cada recurso faz e quando usá-lo. [Pipeline de processamento](https://docs.aivax.net/pt-br/docs/inference/chat-completions/processing-pipeline.md) documenta o comportamento detalhado de cada etapa.

## Modelo e provedor

O modelo do gateway é um modelo AIVAX integrado ou um modelo servido pela sua própria chave de provedor (BYOK).

- **Modelos integrados** usam `baseAddress: "@integrated"` e um nome de modelo como `@openai/gpt-5-mini`. A AIVAX seleciona o provedor, cobra da conta e aplica o [roteamento de provedor](https://docs.aivax.net/pt-br/docs/inference/routing/setup-routing.md).
- **Modelos BYOK** usam o endereço base de um endpoint de provedor compatível com OpenAI, sua `apiKey` do provedor e o nome do modelo do provedor. A AIVAX ainda executa o pipeline do gateway, mas o provedor pode vincular as solicitações à conta que possui a chave e cobrar diretamente de você. O roteamento de provedor não se aplica. Solicitações BYOK usam o limite de taxa BYOK do plano; consulte [Planos e limites](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md).

Use um modelo integrado, a menos que você precise de um modelo, contrato ou região que apenas a sua conta de provedor oferece. Consulte [Modelos e nomes de gateway](https://docs.aivax.net/pt-br/docs/inference/ai-gateways/models-and-gateway-names.md) para saber como o modelo é identificado.

## Roteamento de modelo

O roteamento de modelo seleciona um modelo diferente para cada solicitação. O roteador de complexidade classifica a solicitação mais recente do usuário como de complexidade baixa, média ou alta e executa o modelo configurado para esse nível, com um esforço de raciocínio opcional por nível. A resposta inclui o cabeçalho `X-Model-Routed-Complexity` quando um nível foi selecionado.

Use-o quando a maioria das solicitações for simples, mas algumas precisarem de um modelo mais forte, para não pagar o preço do modelo mais forte em cada solicitação. Não o use quando cada resposta deve vir do mesmo modelo por consistência ou conformidade. Para medir o que o classificador adiciona a cada solicitação antes de adotá-lo, consulte [quanto custa um roteador de complexidade](https://aivax.net/blog/route-by-complexity-price-by-task/).

O roteamento de modelo difere do [roteamento de provedor](https://docs.aivax.net/pt-br/docs/inference/routing/setup-routing.md), que mantém o modelo e escolhe qual provedor o serve.

## Instruções

As configurações de instrução moldam o prompt que o modelo recebe:

| Recurso | O que faz | Quando usar |
| --- | --- | --- |
| Instruções de sistema | Texto adicionado às instruções de sistema de cada solicitação. | Sempre. Descreva o papel, o público, as fontes de verdade e os limites. |
| Fontes de instrução remotas | URLs buscadas como texto e anexadas às instruções de sistema, com cache configurável. | Instruções mantidas em outro sistema, como um CMS ou um repositório, que devem mudar sem editar o gateway. |
| Modelo de prompt do usuário | Substitui `{prompt}` pelo texto de cada mensagem do usuário. | Cada mensagem do usuário deve ser envolvida no mesmo formato, como uma descrição fixa de tarefa. |
| Preenchimento do assistente | Texto inicial do assistente colocado antes da geração. | A resposta deve começar com um formato fixo. Alguns modelos não suportam preenchimento. |

Escreva instruções sobre comportamento, não sobre configurações que o gateway já controla, como limites de truncamento ou a lista de ferramentas. Consulte [Instruções](https://docs.aivax.net/pt-br/docs/inference/chat-completions/processing-pipeline.md#instructions) para o limite de tamanho da fonte remota e as regras de falha.

## Parâmetros do modelo

O gateway pode definir valores padrão para `temperature`, `top_p`, `presence_penalty`, `frequency_penalty`, `stop`, `max_completion_tokens`, `reasoning_effort` e `verbosity`. `seed` é aceito apenas por solicitação. Solicitações enviadas com uma chave privada podem substituir a maioria deles; consulte [Substituir valores do gateway](https://docs.aivax.net/pt-br/docs/inference/ai-gateways/using-an-ai-gateway.md#override-gateway-values).

Defina parâmetros no gateway quando o comportamento deve ser o mesmo para cada cliente, por exemplo, uma temperatura baixa para um assistente de extração. Alguns modelos integrados rejeitam parâmetros como temperatura, sequências de parada ou esforço de raciocínio; a AIVAX rejeita a configuração do gateway quando a limitação é conhecida.

## Janela de contexto e truncamento

`contextMaximumSize` limita o número aproximado de tokens de entrada enviados ao modelo, e `contextOverflowAction` decide o que acontece quando uma conversa o excede:

- `Throw` retorna um erro em vez de chamar o modelo. Este é o padrão.
- `Truncate` remove as mensagens não-sistema mais antigas até a conversa caber, e então continua.
- `TruncateHard` trunca como `Truncate`, mas falha na solicitação se o prompt ainda não couber.

Use o truncamento para chats de longa duração em que turnos antigos perdem relevância, como conversas de suporte. Mantenha `Throw` quando cada mensagem importa, como em uma revisão de documento, para que a aplicação decida o que remover. No plano Free, o contexto de entrada é limitado independentemente desta configuração; consulte [Limites](https://docs.aivax.net/pt-br/docs/inference/chat-completions/limits.md).

Consulte [Truncamento de contexto](https://docs.aivax.net/pt-br/docs/inference/chat-completions/context-truncation.md) para saber como as mensagens são removidas e quando a verificação é executada.

## Truncamento de mensagens de ferramenta

`toolContextCount` mantém intactos apenas os resultados de ferramenta mais recentes. Mensagens de ferramenta mais antigas permanecem na conversa, mas seu conteúdo é substituído por uma nota curta pedindo ao modelo para chamar a ferramenta novamente.

Use-o em conversas agênticas longas cujas ferramentas retornam cargas grandes que são relevantes apenas uma vez, como resultados de busca. Evite-o quando um resultado de ferramenta inicial permanece importante depois. Reescrever mensagens antigas também altera o prefixo da solicitação, o que pode reduzir o [cache de prompt](https://docs.aivax.net/pt-br/docs/inference/chat-completions/caching.md).

## Flags

Flags alteram como a AIVAX prepara a solicitação ao provedor para modelos com comportamento específico. Configure-as em **Flags and normalization switches** no editor do gateway ou em `parameters.flags`.

| Flag | Efeito | Quando usar |
| --- | --- | --- |
| `DisableMultiModalInput` | Imagens, áudio, vídeo e arquivos não são enviados ao modelo, mesmo quando ele os suporta. | O gateway deve permanecer apenas texto, por motivos de custo ou política. |
| `ThinkingProcess` | Declara que o modelo raciocina internamente sem retornar seus tokens de raciocínio. | Um modelo que raciocina, mas oculta seu raciocínio. |
| `DiffusingStream` | Declara que o modelo é um modelo de difusão cuja saída é refinada como um todo em vez de produzida token por token. | Apenas modelos de difusão. |
| `PreserveThinkingTokens` | Mantém os blocos `<think>` de mensagens anteriores do assistente na conversa enviada ao modelo. | Modelos que precisam de seu raciocínio anterior para continuar uma tarefa de várias etapas. |
| `RewriteToolCallsAsUserMessages` | Reescreve chamadas de ferramenta e resultados de ferramenta como mensagens de conversa simples. | Modelos ou provedores que rejeitam o formato nativo de mensagem de ferramenta. |
| `StrictUserAssistantTurns` | Impõe alternância estrita entre mensagens do usuário e do assistente. Isso desativa mensagens de ferramenta. | Modelos que falham quando duas mensagens com o mesmo papel são adjacentes. |
| `DisableReasoningSummary` | Para de transmitir o conteúdo de raciocínio para o cliente. | Clientes que nunca devem receber raciocínio. |

Deixe as flags não definidas, a menos que um modelo precise delas.

## Pré-processamento multimodal

O pré-processamento multimodal converte imagens, áudio, vídeo e arquivos em texto antes do modelo principal ser executado. Cada tipo de mídia usa seu próprio mecanismo: um modelo multimodal menor ou maior, OCR ou conversão de fala em texto.

Use-o quando o modelo principal é apenas texto, ou quando um modelo mais barato pode descrever a mídia uma vez e um modelo de texto mais forte pode raciocinar sobre a descrição. Não o use quando o modelo principal deve ver a mídia original, como ao comparar detalhes visuais. Consulte [Pré-processamento multimodal](https://docs.aivax.net/pt-br/docs/inference/chat-completions/multimodal-pre-processing.md) para os mecanismos e a cobrança.

## Conhecimento (RAG)

Um gateway pode vincular [coleções](https://docs.aivax.net/pt-br/docs/rag/collections.md) para que o modelo responda a partir dos seus documentos. O gateway controla o limite de resultados, a pontuação mínima, o reranker, o comportamento de referência e a estratégia de consulta. Escolha a estratégia pelo tipo de conversa:

- `Plain` pesquisa com a última mensagem do usuário. Use-a para perguntas independentes.
- `Concatenate` junta mensagens recentes do usuário. Use-a quando os usuários dividem uma pergunta em várias mensagens.
- `UserRewrite` e `FullRewrite` reescrevem mensagens recentes em consultas de busca com um modelo resolvedor. Use-as quando perguntas de acompanhamento dependem de turnos anteriores, ao custo de uma inferência extra.
- `QueryFunction` dá ao modelo uma ferramenta de busca para que ele decida quando pesquisar. Use-a quando muitas mensagens não precisam de recuperação. Ela requer um modelo com chamada de ferramentas.

Consulte [RAG](https://docs.aivax.net/pt-br/docs/inference/chat-completions/processing-pipeline.md#rag) para o comportamento completo.

## Ferramentas

Ferramentas permitem que o modelo aja e leia dados ao vivo. Um gateway pode expor vários tipos:

| Tipo | Executado por | Quando usar |
| --- | --- | --- |
| [Ferramentas integradas](https://docs.aivax.net/pt-br/docs/tools/builtin-tools.md) | AIVAX | Capacidades comuns: data e hora, busca na web, abertura de URLs, código, memória e geração de imagens, documentos ou páginas. |
| [Fontes MCP](https://docs.aivax.net/pt-br/docs/tools/mcp.md) | Seu servidor MCP, chamado pela AIVAX | Você já tem um servidor MCP ou um catálogo de ferramentas de negócio compartilhado por vários agentes. |
| [Funções de protocolo](https://docs.aivax.net/pt-br/docs/tools/protocol-functions.md) | Seu callback HTTP, chamado pela AIVAX | Uma ou poucas ações específicas, sem executar um servidor MCP completo. |
| [Shell](https://docs.aivax.net/pt-br/docs/tools/shell.md) | Um sandbox AIVAX | Tarefas mais fáceis de expressar como comandos, ou muitas ferramentas movidas para trás de uma linha de comando. |
| `tools` brutas | Sua aplicação cliente | O cliente deve executar a ação por conta própria; consulte [Ferramentas](https://docs.aivax.net/pt-br/docs/inference/chat-completions/tools.md). |

Ferramentas integradas, ferramentas MCP, funções de protocolo e o shell são ferramentas do lado do servidor: a AIVAX as executa durante a solicitação e retorna apenas a resposta final. Habilite apenas ferramentas com um papel claro e dê a elas nomes específicos e esquemas restritivos.

## Skills

[Skills](https://docs.aivax.net/pt-br/docs/inference/skills.md) são pacotes de instruções que o modelo carrega sob demanda. Use-as para procedimentos especializados que apenas algumas solicitações precisam, para que seu texto não ocupe as instruções de sistema de cada solicitação.

## Manipulador de ferramentas

O manipulador de ferramentas, ou interpretador de funções, está obsoleto. Ele adiciona chamada de ferramentas para modelos que não produzem chamadas de ferramenta nativas confiáveis: `native` ou nenhum valor usa a chamada de ferramentas nativa do modelo; `react.v1.selfcall` usa um manipulador estilo ReAct.

Não o use em novos gateways; escolha um modelo com chamada de ferramentas nativa. Consulte [Interpretador de funções (obsoleto)](https://docs.aivax.net/pt-br/docs/inference/chat-completions/function-interpreter.md).

## Explicações de ferramentas

`toolInvocationExplanations` pede ao modelo para explicar cada chamada de ferramenta do lado do servidor com um motivo e objetivo curtos, que a AIVAX retorna com o evento da ferramenta. Use-o quando o cliente mostra a atividade de ferramentas aos usuários finais. Consulte [Explicações de ferramentas](https://docs.aivax.net/pt-br/docs/inference/response-rendering/tool-explanations.md).

## Moderação

A moderação de entrada avalia a conversa textual antes do modelo principal ser executado e faz o modelo recusar solicitações que atingem a sensibilidade configurada em uma categoria. Use-a para uma política ampla de segurança em assistentes voltados ao usuário. Ela não modera saída ou mídia, e não é um mecanismo de autorização. Consulte [Moderação](https://docs.aivax.net/pt-br/docs/inference/chat-completions/moderation.md).

## Workers

[Workers](https://docs.aivax.net/pt-br/docs/inference/workers.md) chamam seu endpoint durante eventos do gateway, para que seu código possa bloquear uma mensagem, reescrever o contexto, adicionar ferramentas ou substituir um resultado de ferramenta. Use-os quando uma decisão depende de dados que apenas o seu sistema possui, como o estado da conta do usuário. O worker é executado no caminho crítico, então mantenha-o rápido e determinístico.

## Fuso horário

`timeZone` define o fuso horário IANA que o modelo usa para ler e escrever datas. Ele se aplica a `get_date_time`, ferramentas de agendamento e ao shell, e o padrão é `America/Sao_Paulo`. Defina-o como o fuso horário dos seus usuários; uma solicitação pode substituí-lo com `time_zone`.

## Preços e limites

Um gateway não tem taxa separada. As solicitações são cobradas pelo modelo e pelos recursos que o gateway usa: tokens de inferência, inferências de reescrita ou pré-processamento, moderação, ferramentas e RAG. Consulte [Preços de inferência](https://docs.aivax.net/pt-br/docs/inference/chat-completions/concepts.md#pricing).
