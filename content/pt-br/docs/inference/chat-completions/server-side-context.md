---
{title: Contexto do lado do servidor,linkTitle: Contexto do lado do servidor,weight: 20,group: Inference,sourceHash: 9f66f85b09161112,aliases: [/docs/pt-br/inference/chat-completions/server-side-context.html]}
---

# Contexto do lado do servidor

`chat/completions` é sem estado: cada solicitação carrega a conversa de que precisa, e o AIVAX não mantém um histórico de mensagens para você. Parte do contexto com o qual o modelo trabalha, no entanto, é criado ou adicionado no servidor e nunca aparece nas mensagens que você envia ou recebe. Esta página explica o que é esse contexto, para que você possa prever o que o modelo vê.

## O que o AIVAX adiciona antes da execução do modelo

Antes de cada geração, o AIVAX pode adicionar contexto que a sua solicitação não continha:

| Contexto | Origem | Retornado para você |
| --- | --- | --- |
| Instruções do sistema e fontes de instruções remotas | [AI Gateway](/docs/pt-br/inference/ai-gateways/concepts.md#instructions) | Não |
| Documentos recuperados | Coleções do gateway ou do campo [`knowledge`](processing-pipeline.md#rag) da solicitação | Não, a menos que o modelo os cite |
| Instruções de habilidades | [Skills](/docs/pt-br/inference/skills.md) que o modelo carrega | Não |
| Definições de ferramentas | Ferramentas do gateway, fontes MCP, funções de protocolo, `builtin_tools` | Não |
| Descrições de mídia | [Pré-processamento multimodal](multimodal-pre-processing.md) | Não |
| Contexto adicionado por um worker | [Workers](/docs/pt-br/inference/workers.md) | Não |

Este contexto é reconstruído a cada solicitação a partir da configuração atual do gateway. Alterar o gateway altera a próxima solicitação; não reescreve respostas anteriores.

## O que o AIVAX cria durante a solicitação

Quando o modelo chama uma [ferramenta do lado do servidor](mcp-and-protocol-functions.md), o AIVAX a executa e adiciona a chamada e seu resultado à conversa antes de gerar novamente. Uma única solicitação pode conter muitas dessas etapas. A resposta retorna apenas a mensagem final do assistente, com o texto de cada etapa unido; as chamadas de ferramenta e seus resultados não são retornados como mensagens.

Com streaming, você pode observar essas etapas à medida que acontecem por meio de eventos `servertool` e raciocínio, mas elas ainda não fazem parte das `messages` finais que você enviaria de volta. Consulte [Streaming](streaming.md).

## Mantenha o contexto entre turnos

Como as chamadas de ferramenta e os resultados não são retornados, o histórico que você envia no próximo turno não os inclui. Sem eles, o modelo pode perder dados que já obteve e chamar as mesmas ferramentas novamente.

Envie cada mensagem do assistente de volta com o `id` (`aivx_...`) que o AIVAX retornou para ela, e o AIVAX restaura essas chamadas de ferramenta e resultados no histórico antes da execução do modelo. O `id` por si só é suficiente, mesmo sem um `conversation_token`. Enviar o mesmo `conversation_token` em cada solicitação também permite que o AIVAX reconheça mensagens do assistente que voltam sem seu `id`, pelo seu texto. O estado restaurado expira uma hora após seu último uso. Consulte [Reutilização de sessão](session-reuse.md) para as regras do token e como o AIVAX corresponde turnos armazenados.

Ferramentas do lado do cliente são diferentes: suas chamadas são retornadas para você, e sua aplicação envia seus resultados de volta como mensagens `tool`, portanto elas sempre fazem parte do histórico que você controla. Consulte [Ferramentas](tools.md).

## O que não é mantido

- **O histórico de mensagens.** Sua aplicação o armazena e o envia em cada solicitação. Se o AIVAX deve armazená-lo, use uma [sessão de cliente de chat](/docs/pt-br/inference/chat-clients/managing-sessions.md).
- **Raciocínio.** A reutilização de sessão restaura chamadas de ferramenta e resultados, não o raciocínio. Envie de volta a resposta final do assistente, não a transcrição do raciocínio; consulte [Exemplo de múltiplos turnos bruto](/docs/pt-br/inference/response-rendering/raw-multi-turn-example.md).
- **Memória de longo prazo.** Fatos que o assistente deve lembrar entre conversas requerem a [ferramenta de memória](/docs/pt-br/tools/builtin-tools.md#memory).

## Registros de conversa

Quando o registro de conversas está ativado, o AIVAX armazena um registro da conversa para observabilidade, e solicitações com o mesmo `conversation_token` atualizam o mesmo registro. Este registro é para inspeção e auditoria; não é usado como contexto para solicitações posteriores. Consulte [Registros de resposta e conversa](concepts.md#response-and-conversation-records).
