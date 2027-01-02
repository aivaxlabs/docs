---
{title: Conceitos de Gateway de IA,linkTitle: Conceitos,weight: 10,group: AI Gateways,aliases: [/docs/pt-br/platform/ai-gateways.html,/docs/pt-br/inference/ai-gateway.html,/docs/pt-br/inference/ai-gateways/concepts.html],sourceHash: 6e402ffcef31d8e5}
---

# Conceitos do AI Gateway

Um AI Gateway armazena uma configuração de inferência reutilizável. Passe o ID ou slug do gateway no campo `model` da solicitação, e o AIVAX aplica as configurações de modelo, instruções, coleções RAG, ferramentas, skills, workers, moderação e controles de contexto do gateway antes de chamar o modelo.

Use um gateway quando o mesmo comportamento precisa ser reutilizado por vários clientes ou alterado sem fazer novo deploy da aplicação chamadora. Use uma [chamada de inferência direta](/docs/pt-br/inference/chat-completions/concepts.md) quando a aplicação controla o modelo, o prompt, as ferramentas e o contexto de cada solicitação.

Trate a configuração do gateway como sensível: `GET /api/v1/ai-gateways/<id>` retorna os parâmetros completos para a conta proprietária, incluindo `apiKey` em texto simples quando o gateway usa uma chave de provedor externo.

Use [tags](/docs/pt-br/overview.md#organize-resources-with-tags) para filtrar a lista de gateways por projeto ou ambiente.

## Limite de responsabilidade

Um gateway separa dois papéis:

- **A aplicação cliente** envia mensagens e, com uma chave privada, substituições opcionais da solicitação.
- **O administrador do gateway** controla a política operacional: qual modelo é executado, o que lhe é dito, o que ele pode ler, quais ferramentas ele pode chamar e quais limites se aplicam.

Esse limite permite alterar um modelo, um prompt ou uma lista de ferramentas em um só lugar enquanto cada cliente continua chamando o mesmo identificador. Cada recurso abaixo é opcional. Comece com um modelo e instruções do sistema, e adicione outros recursos apenas quando o caso de uso exigir: cada ferramenta, skill ou coleção adiciona tokens de entrada e custo.

As seções abaixo descrevem o que cada recurso faz e quando usá-lo. [Pipeline de processamento](/docs/pt-br/inference/chat-completions/processing-pipeline.md) documenta o comportamento detalhado de cada etapa.

## Modelo e provedor

O modelo do gateway é um modelo AIVAX integrado ou um modelo servido pela sua própria chave de provedor (BYOK).

- **Modelos integrados** usam `baseAddress: "@integrated"` e um nome de modelo como `@openai/gpt-5-mini`. O AIVAX seleciona o provedor, cobra da conta e aplica o [roteamento de provedor](/docs/pt-br/inference/routing/setup-routing.md).
- **Modelos BYOK** usam o endereço base de um endpoint de provedor compatível com OpenAI, sua `apiKey` do provedor e o nome do modelo do provedor. O AIVAX ainda executa o pipeline do gateway, mas o provedor pode vincular as solicitações à conta que possui a chave e cobrar diretamente de você. O roteamento de provedor não se aplica. Solicitações BYOK usam o limite de taxa BYOK do plano; consulte [Planos e limites](/docs/pt-br/pricing/plans-and-limits.md).

Use um modelo integrado, a menos que você precise de um modelo, contrato ou região que apenas a sua conta de provedor oferece. Consulte [Modelos e nomes de gateway](models-and-gateway-names.md) para saber como o modelo é identificado.

## Roteamento de modelo

O roteamento de modelo seleciona um modelo diferente para cada solicitação. O roteador de complexidade classifica a solicitação mais recente do usuário como de complexidade baixa, média ou alta e executa o modelo configurado para esse nível, com um esforço de raciocínio opcional por nível. A resposta inclui o cabeçalho `X-Model-Routed-Complexity` quando um nível foi selecionado.

Use-o quando a maioria das solicitações é simples, mas algumas precisam de um modelo mais forte, para você não pagar o preço do modelo mais forte em cada solicitação. Não o use quando cada resposta deve vir do mesmo modelo por consistência ou conformidade. Para medir o que o classificador adiciona a cada solicitação antes de adotá-lo, consulte [quanto custa um roteador de complexidade](https://aivax.net/blog/route-by-complexity-price-by-task/).

O roteamento de modelo difere do [roteamento de provedor](/docs/pt-br/inference/routing/setup-routing.md), que mantém o modelo e escolhe qual provedor o serve.

## Instruções

As configurações de instrução moldam o prompt que o modelo recebe:

| Recurso | O que faz | Quando usar |
| --- | --- | --- |
| Instruções do sistema | Texto adicionado às instruções do sistema de cada solicitação. | Sempre. Descreva o papel, o público, as fontes de verdade e os limites. |
| Fontes remotas de instrução | URLs buscadas como texto e anexadas às instruções do sistema, com cache configurável. | Instruções mantidas em outro sistema, como um CMS ou um repositório, que precisam mudar sem editar o gateway. |
| Modelo de prompt do usuário | Substitui `{prompt}` pelo texto de cada mensagem do usuário. | Cada mensagem do usuário deve ser envolvida no mesmo formato, como uma descrição fixa da tarefa. |
| Preenchimento do assistente | Texto inicial do assistente colocado antes da geração. | A resposta deve começar com um formato fixo. Alguns modelos não suportam preenchimento. |

Escreva instruções sobre comportamento, não sobre configurações que o gateway já controla, como limites de truncamento ou a lista de ferramentas. Consulte [Instruções](/docs/pt-br/inference/chat-completions/processing-pipeline.md#instructions) para o limite de tamanho da fonte remota e as regras de falha.

## Parâmetros do modelo

O gateway pode definir valores padrão para `temperature`, `top_p`, `presence_penalty`, `frequency_penalty`, `stop`, `max_completion_tokens`, `reasoning_effort` e `verbosity`. `seed` é aceito apenas por solicitação. Solicitações enviadas com uma chave privada podem substituir a maioria deles; consulte [Substituir valores do gateway](using-an-ai-gateway.md#override-gateway-values).

Defina parâmetros no gateway quando o comportamento deve ser o mesmo para cada cliente, por exemplo, uma temperatura baixa para um assistente de extração. Alguns modelos integrados rejeitam parâmetros como temperatura, sequências de parada ou esforço de raciocínio; o AIVAX rejeita a configuração do gateway quando a limitação é conhecida.

## Janela de contexto e truncamento

`contextMaximumSize` limita o número aproximado de tokens de entrada enviados ao modelo, e `contextOverflowAction` decide o que acontece quando uma conversa excede esse limite:

- `Throw` retorna um erro em vez de chamar o modelo. Este é o padrão.
- `Truncate` remove as mensagens não-sistema mais antigas até que a conversa caiba, e então continua.
- `TruncateHard` trunca como `Truncate`, mas falha na solicitação se o prompt ainda não couber.

Use o truncamento para chats de longa duração em que turnos antigos perdem relevância, como conversas de suporte. Mantenha `Throw` quando cada mensagem importa, como em uma revisão de documento, para que a aplicação decida o que remover. No plano Free, o contexto de entrada é limitado independentemente desta configuração; consulte [Limites](/docs/pt-br/inference/chat-completions/limits.md).

Consulte [Truncamento de contexto](/docs/pt-br/inference/chat-completions/context-truncation.md) para saber como as mensagens são removidas e quando a verificação é executada.

## Truncamento de mensagens de ferramenta

`toolContextCount` mantém intactos apenas os resultados de ferramenta mais recentes. Mensagens de ferramenta mais antigas permanecem na conversa, mas seu conteúdo é substituído por uma nota curta pedindo ao modelo para chamar a ferramenta novamente.

Use-o em conversas agênticas longas cujas ferramentas retornam payloads grandes que são relevantes apenas uma vez, como resultados de pesquisa. Evite-o quando um resultado de ferramenta antigo permanece importante depois. Reescrever mensagens antigas também altera o prefixo da solicitação, o que pode reduzir o [cache de prompt](/docs/pt-br/inference/chat-completions/caching.md).

## Flags

Flags alteram como o AIVAX prepara a solicitação do provedor para modelos com comportamento específico. Configure-as em **Flags and normalization switches** no editor do gateway ou em `parameters.flags`.

| Flag | Efeito | Quando usar |
| --- | --- | --- |
| `DisableMultiModalInput` | Imagens, áudio, vídeo e arquivos não são enviados ao modelo, mesmo quando ele os suporta. | O gateway deve permanecer apenas texto, por motivos de custo ou política. |
| `ThinkingProcess` | Declara que o modelo raciocina internamente sem retornar seus tokens de raciocínio. | Um modelo que raciocina, mas oculta seu raciocínio. |
| `DiffusingStream` | Declara que o modelo é um modelo de difusão cuja saída é refinada como um todo em vez de produzida token por token. | Apenas modelos de difusão. |
| `PreserveThinkingTokens` | Mantém os blocos `<think>` de mensagens anteriores do assistente na conversa enviada ao modelo. | Modelos que precisam de seu raciocínio anterior para continuar uma tarefa em várias etapas. |
| `RewriteToolCallsAsUserMessages` | Reescreve chamadas de ferramenta e resultados de ferramenta como mensagens de conversa simples. | Modelos ou provedores que rejeitam o formato nativo de mensagem de ferramenta. |
| `StrictUserAssistantTurns` | Impõe alternância estrita entre mensagens do usuário e do assistente. Isso desabilita mensagens de ferramenta. | Modelos que falham quando duas mensagens com o mesmo papel são adjacentes. |
| `DisableReasoningSummary` | Interrompe o streaming do conteúdo de raciocínio para o cliente. | Clientes que nunca devem receber raciocínio. |

Deixe as flags não definidas, a menos que um modelo precise delas.

## Pré-processamento multimodal

O pré-processamento multimodal converte imagens, áudio, vídeo e arquivos em texto antes do modelo principal ser executado. Cada tipo de mídia usa seu próprio mecanismo: um modelo multimodal menor ou maior, OCR ou conversão de fala em texto.

Use-o quando o modelo principal é apenas texto, ou quando um modelo mais barato pode descrever a mídia uma vez e um modelo de texto mais forte pode raciocinar sobre a descrição. Não o use quando o modelo principal deve ver a mídia original, como ao comparar detalhes visuais. Consulte [Pré-processamento multimodal](/docs/pt-br/inference/chat-completions/multimodal-pre-processing.md) para os mecanismos e sua cobrança.

## Conhecimento (RAG)

Um gateway pode vincular [coleções](/docs/pt-br/rag/collections.md) para que o modelo responda a partir dos seus documentos. O gateway controla o limite de resultados, a pontuação mínima, o reranker, o comportamento de referência e a estratégia de consulta. Escolha a estratégia por tipo de conversa:

- `Plain` pesquisa com a última mensagem do usuário. Use-o para perguntas independentes.
- `Concatenate` junta mensagens recentes do usuário. Use-o quando os usuários dividem uma pergunta em várias mensagens.
- `UserRewrite` e `FullRewrite` reescrevem mensagens recentes em consultas de pesquisa com um modelo resolvedor. Use-os quando perguntas de acompanhamento dependem de turnos anteriores, ao custo de uma inferência extra.
- `QueryFunction` dá ao modelo uma ferramenta de pesquisa para que ele decida quando pesquisar. Use-o quando muitas mensagens não precisam de recuperação. Ele requer um modelo com chamada de ferramentas.

Consulte [RAG](/docs/pt-br/inference/chat-completions/processing-pipeline.md#rag) para o comportamento completo.

## Ferramentas

Ferramentas permitem que o modelo aja e leia dados em tempo real. Um gateway pode expor vários tipos:

| Tipo | Executado por | Quando usar |
| --- | --- | --- |
| [Ferramentas integradas](/docs/pt-br/tools/builtin-tools.md) | AIVAX | Capacidades comuns: data e hora, pesquisa na web, abertura de URLs, código, memória e geração de imagens, documentos ou páginas. |
| [Fontes MCP](/docs/pt-br/tools/mcp.md) | Seu servidor MCP, chamado pelo AIVAX | Você já tem um servidor MCP ou um catálogo de ferramentas de negócio compartilhado por vários agentes. |
| [Funções de protocolo](/docs/pt-br/tools/protocol-functions.md) | Seu callback HTTP, chamado pelo AIVAX | Uma ou algumas ações específicas, sem executar um servidor MCP completo. |
| [Shell](/docs/pt-br/tools/shell.md) | Um sandbox AIVAX | Tarefas mais fáceis de expressar como comandos, ou muitas ferramentas movidas para trás de uma linha de comando. |
| `tools` brutas | Sua aplicação cliente | O cliente deve executar a ação por conta própria; consulte [Ferramentas](/docs/pt-br/inference/chat-completions/tools.md). |

Ferramentas integradas, ferramentas MCP, funções de protocolo e o shell são ferramentas do lado do servidor: o AIVAX as executa durante a solicitação e retorna apenas a resposta final. Habilite apenas ferramentas com um papel claro e dê a elas nomes específicos e esquemas restritivos.

## Skills

[Skills](/docs/pt-br/inference/skills.md) são pacotes de instruções que o modelo carrega sob demanda. Use-as para procedimentos especializados de que apenas algumas solicitações precisam, para que seu texto não ocupe as instruções do sistema de cada solicitação.

## Manipulador de ferramentas

O manipulador de ferramentas, ou interpretador de funções, está obsoleto. Ele adiciona chamada de ferramentas para modelos que não produzem chamadas de ferramenta nativas confiáveis: `native` ou nenhum valor usa a chamada de ferramentas nativa do modelo; `react.v1.selfcall` usa um manipulador estilo ReAct.

Não o use em novos gateways; escolha um modelo com chamada de ferramentas nativa. Consulte [Interpretador de funções (obsoleto)](/docs/pt-br/inference/chat-completions/function-interpreter.md).

## Explicações de ferramentas

`toolInvocationExplanations` pede ao modelo para explicar cada chamada de ferramenta do lado do servidor com um motivo e objetivo curtos, que o AIVAX retorna com o evento da ferramenta. Use-o quando o cliente mostra a atividade de ferramentas aos usuários finais. Consulte [Explicações de ferramentas](/docs/pt-br/inference/response-rendering/tool-explanations.md).

## Validação de JSON de chamadas de ferramenta

A validação de JSON de chamadas de ferramenta é uma preferência da conta, **desabilitada por padrão** (`validateToolCalls` nos parâmetros da conta, ou em **Conta → Preferências**). Pode ser substituída por requisição com `validate_tool_calls` nas APIs de chat completions, Responses e Anthropic Messages, ou `inferenceOptions.validateToolCalls` ao enviar um prompt de chat client.

Quando habilitada:

- **Ferramentas com JSON schema declarado** (funções internas/de servidor e ferramentas declaradas pelo cliente): se o modelo produzir argumentos que não são um objeto JSON válido, o AIVAX tenta repará-los com o mesmo JSON healing usado em respostas com schema JSON. Argumentos que continuam inválidos são devolvidos ao modelo como resultado de ferramenta com erro para que ele tente novamente, em vez de executar ou entregar uma chamada quebrada.
- **Ferramentas sem JSON schema declarado, ou ferramentas não declaradas no contexto atual**: a chamada é encaminhada sem alteração (passthrough), mesmo com a validação habilitada.

Argumentos JSON inválidos (e argumentos fora do schema de ferramentas internas) **penalizam a pontuação de qualidade do provider** sem afetar sua disponibilidade. O healing de argumentos de ferramentas ocorre como parte desta validação mesmo quando `automaticJsonHealing` (de texto de resposta) está desabilitado. Independente desta preferência, chamadas de ferramenta sem resultado e resultados de ferramenta sem chamada correspondente que ficaram no histórico são removidos antes das requisições ao provider.

## Moderação

A moderação de entrada avalia a conversa textual antes do modelo principal ser executado e faz o modelo recusar solicitações que atingem a sensibilidade configurada em uma categoria. Use-a para política ampla de segurança em assistentes voltados ao usuário. Ela não modera saída ou mídia, e não é um mecanismo de autorização. Consulte [Moderação](/docs/pt-br/inference/chat-completions/moderation.md).

## Workers

[Workers](/docs/pt-br/inference/workers.md) chamam seu endpoint durante eventos do gateway, para que seu código possa bloquear uma mensagem, reescrever o contexto, adicionar ferramentas ou substituir um resultado de ferramenta. Use-os quando uma decisão depende de dados que apenas o seu sistema possui, como o estado da conta do usuário. O worker é executado no caminho crítico, então mantenha-o rápido e determinístico.

## Fuso horário

`timeZone` define o fuso horário IANA que o modelo usa para ler e escrever datas. Ele se aplica a `get_date_time`, ferramentas de agendamento e ao shell, e o padrão é `America/Sao_Paulo`. Defina-o para o fuso horário dos seus usuários; uma solicitação pode substituí-lo com `time_zone`.

## Preços e limites

Um gateway não tem taxa separada. As solicitações são cobradas pelo modelo e pelos recursos que o gateway usa: tokens de inferência, inferências de reescrita ou pré-processamento, moderação, ferramentas e RAG. Consulte [Preços de inferência](/docs/pt-br/inference/chat-completions/concepts.md#pricing).
