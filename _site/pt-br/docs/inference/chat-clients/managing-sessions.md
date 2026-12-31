Source: https://docs.aivax.net/pt-br/docs/inference/chat-clients/managing-sessions.html

# Gerenciando Sessões do Cliente de Chat

Uma sessão é uma conversa entre um cliente de chat e um usuário final. Ela armazena o histórico de mensagens, o contexto da conversa, metadados, uma chave de acesso e uma `tag` opcional que identifica o usuário ou a conversa. As sessões expiram após um tempo configurado.

O cliente web e a sua aplicação criam sessões explicitamente por meio da API. As [Integrações](https://docs.aivax.net/pt-br/docs/inference/chat-clients/integrations.md) as criam automaticamente, uma por conversa no aplicativo de mensagens.

## Criar uma sessão

Crie uma sessão a partir do seu servidor, com uma chave de API privada, quando um usuário iniciar uma conversa. Você pode fornecer contexto para toda a conversa, como o nome ou a localização do usuário.

[API endpoint reference](https://inference.aivax.net/apidocs?embed=iframe&embed-endpoint=Create%20Web%20Chat%20Session)

A resposta contém:

- `sessionId`: o identificador da sessão, usado para gerenciá-la com a sua chave de API.
- `accessKey`: a chave que autoriza [Enviar Prompt](https://docs.aivax.net/pt-br/docs/inference/chat-clients/web-client.md#sending-prompts-from-your-application) e as outras rotas públicas da sessão.
- `talkUrl`: o link para o [chat web hospedado](https://docs.aivax.net/pt-br/docs/inference/chat-clients/web-client.md) desta sessão.

Qualquer pessoa com a chave de acesso ou o link pode usar a sessão. Forneça-os apenas ao usuário que é dono da conversa e mantenha-os fora dos logs.

`expires` define o tempo de vida da sessão em segundos, contado a partir da criação ou da atualização; consulte [Limites de sessões de cliente de chat](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#chat-client-sessions) para a faixa aceita e o padrão.

## Identificar usuários com uma tag

Sem uma `tag`, cada sessão é uma conversa independente, acessível apenas por meio da sua chave de acesso.

Com uma `tag`, a AIVAX reutiliza a sessão ativa para essa tag em vez de criar uma nova. Criar uma sessão novamente com a mesma tag retorna a mesma sessão e mantém seu histórico de mensagens, mas substitui seu contexto, expiração e metadados pelos novos valores. Isso permite que um usuário volte ao widget, ou envie outra mensagem pelo mesmo canal, sem perder a conversa.

A `tag` também conecta a sessão a outros recursos:

- [Memória](https://docs.aivax.net/pt-br/docs/tools/builtin-tools.md) precisa de um identificador estável para saber a quem pertence uma preferência salva.
- [Workers de gateway](https://docs.aivax.net/pt-br/docs/inference/workers.md) e [funções de protocolo](https://docs.aivax.net/pt-br/docs/tools/protocol-functions.md) a recebem como `externalUserId`, para aplicar regras por usuário, canal ou conta externa.
- Integrações usam o ID do chat ou o número de telefone como tag, para encontrar a sessão correta para cada conversa.

Escolha uma tag que seja estável, única por usuário ou conversa e não sensível, como um ID de usuário interno em vez de um endereço de e-mail.

## Organizar sessões com tags

Use `tags` para agrupar sessões para [filtragem](https://docs.aivax.net/pt-br/docs/overview.md#organize-resources-with-tags), por exemplo por tópico ou equipe. Editar esses rótulos não altera a `tag` que identifica a conversa.

[API endpoint reference](https://inference.aivax.net/apidocs?embed=iframe&embed-endpoint=Edit%20Web%20Chat%20Session%20Tags)

## Token de conversa

Cada sessão tem um token de conversa que agrupa suas trocas em uma única [conversa](https://docs.aivax.net/pt-br/docs/inference/chat-completions/concepts.md) armazenada. A AIVAX o cria e gerencia, então você não precisa enviá-lo ao usar um cliente de chat. Isso difere de `conversation_token` em [reutilização de sessão](https://docs.aivax.net/pt-br/docs/inference/chat-completions/session-reuse.md).

O token é renovado quando a conversa é limpa, pela redefinição do chat web ou pelo comando `/reset` em [integrações](https://docs.aivax.net/pt-br/docs/inference/chat-clients/integrations.md#commands). As mensagens seguintes são então registradas como uma nova conversa, mesmo que a sessão e sua `tag` permaneçam as mesmas.

Você pode ler o token na transcrição da sessão, e [funções de protocolo](https://docs.aivax.net/pt-br/docs/tools/protocol-functions.md) e [ferramentas MCP](https://docs.aivax.net/pt-br/docs/tools/mcp.md) o recebem em seu contexto de chamada. Use-o para correlacionar chamadas da mesma conversa, não como prova de identidade ou permissão.

## Escolher onde colocar o contexto

A AIVAX aceita contexto em três lugares. Todos eles são adicionados às instruções do sistema da inferência, nesta ordem:

| Campo | Quando se aplica | Use para |
|---|---|---|
| `extraContext` (sessão) | Cada inferência na sessão. | Contexto para toda a conversa: o canal, o nome do usuário, o plano, o idioma preferido ou o produto sobre o qual é a conversa. |
| `contextLocation` (sessão) | A AIVAX busca a URL antes de cada inferência e anexa seu conteúdo após `extraContext`. | Contexto controlado pelo servidor que pode mudar enquanto a conversa continua, como o carrinho, o status de um pedido ou o registro aberto na sua aplicação. |
| `instructions` ([Enviar Prompt](https://docs.aivax.net/pt-br/docs/inference/chat-clients/web-client.md#add-context-for-one-inference)) | Apenas aquela solicitação, anexado após o conteúdo de `contextLocation`. | Contexto para aquele momento, como um formato de resposta temporário ou o item que o usuário acabou de selecionar. |

Nenhum deles é salvo no histórico da sessão: o modelo vê a versão mais recente em cada solicitação.

Mantenha o `extraContext` estável durante a conversa. Cada alteração nele, ou no conteúdo retornado por `contextLocation`, invalida o cache de prompt para todo o histórico, o que aumenta a latência e o custo de entrada na próxima solicitação. Para informações que mudam a cada solicitação, ou que não são texto, use o campo `context` do Enviar Prompt: ele vai para a última mensagem do usuário em vez das instruções do sistema, então o histórico em cache antes dessa mensagem é mantido. Consulte [Adicionar contexto descartável à última mensagem do usuário](https://docs.aivax.net/pt-br/docs/inference/chat-clients/web-client.md#add-disposable-context-to-the-last-user-message).

A mesma regra se aplica às integrações de canal: Telegram e WhatsApp colocam seu contexto fixo de canal, como regras de formatação e o nome de exibição do usuário, no `extraContext` da sessão.

Não coloque segredos, tokens internos ou dados que o modelo não deve ver em nenhum desses campos. Eles são enviados ao modelo e podem influenciar respostas, ferramentas e workers. Certifique-se de que a URL de `contextLocation` seja acessível pela AIVAX; quando ela não puder ser carregada, a inferência continua sem ela e um aviso é adicionado aos logs da conta.

## Listar e encerrar sessões

Para revisar as sessões de um cliente de chat, com suas tags, timestamps e contagens de mensagens e tokens, use **List Web Chat Sessions** na referência da API.

Para encerrar uma sessão antes que ela expire, use **Delete Web Chat Session**. Sua chave de acesso e link param de funcionar imediatamente.
