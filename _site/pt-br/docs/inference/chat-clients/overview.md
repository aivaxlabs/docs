Source: https://docs.aivax.net/pt-br/docs/inference/chat-clients/overview.html

# Visão geral dos clientes de chat

Um cliente de chat publica um [AI Gateway](https://docs.aivax.net/pt-br/docs/inference/ai-gateways/concepts.md) para usuários finais. Ele oferece a eles um lugar para conversar com o assistente — um chat web hospedado, seu próprio aplicativo, Telegram ou WhatsApp — enquanto o gateway continua respondendo com seu modelo, instruções, ferramentas e conhecimento.

Clientes de chat suportam conversa por texto, pensamento profundo, busca e envio de imagens. Os recursos de áudio dependem do canal e da configuração do cliente.

## Como funciona um cliente de chat

Um cliente de chat é uma camada de sessão sobre um AI Gateway. Os dois têm funções separadas:

- **O AI Gateway** define o que o assistente faz: modelo, instruções, ferramentas, RAG e habilidades.
- **O cliente de chat** define como os usuários finais o acessam: como uma conversa é identificada, quanto tempo dura, quais limites se aplicam, como é a interface e como as mensagens entram e saem de cada canal.

Por causa dessa divisão, um gateway pode atender uma API interna, um widget web, Telegram e WhatsApp ao mesmo tempo. Cada canal mantém suas próprias regras de identidade, anexos, formatação, comandos e entrega de mensagens.

Toda conversa é uma [sessão](https://docs.aivax.net/pt-br/docs/inference/chat-clients/managing-sessions.md). Uma sessão armazena o histórico de mensagens, o contexto da conversa e os metadados, e expira após um tempo configurado.

## Escolha um canal

| Canal | Use quando | Guia |
|---|---|---|
| Cliente web | Você quer incorporar o assistente em um site, produto, central de suporte ou painel, ou chamá-lo a partir do seu próprio aplicativo. | [Cliente web](https://docs.aivax.net/pt-br/docs/inference/chat-clients/web-client.md) |
| Telegram | Você precisa de um bot simples com usuários identificados por chat e comandos fáceis de testar. | [Integrações](https://docs.aivax.net/pt-br/docs/inference/chat-clients/integrations.md) |
| WhatsApp | O principal canal de suporte dos seus usuários já é o telefone, por meio de Z-API, Evolution API ou Kapso. | [Integrações](https://docs.aivax.net/pt-br/docs/inference/chat-clients/integrations.md) |

O canal não deve mudar o que o gateway sabe ou faz. Ainda pode ser necessário ajustar o tom, o tamanho das respostas, a formatação e os anexos que você aceita.

## Crie um cliente de chat

Crie o cliente de chat, vincule-o a um AI Gateway e, em seguida, configure seus limites, interface e integrações. Você pode fazer isso no painel ou por meio da API:

[API endpoint reference](https://inference.aivax.net/apidocs?embed=iframe&embed-endpoint=Create%20Web%20Chat%20Client)

Para alterar um cliente existente, use **Edit Web Chat Client** na referência da API. Envie apenas os campos que deseja atualizar; os campos omitidos mantêm seus valores atuais.

Use [tags](https://docs.aivax.net/pt-br/docs/overview.md#organize-resources-with-tags) para filtrar clientes por projeto ou equipe. Você pode [etiquetar sessões individuais](https://docs.aivax.net/pt-br/docs/inference/chat-clients/managing-sessions.md#organize-sessions-with-tags) separadamente.

Opções que são durações, como `messageDebounceInterval`, `maxScheduledIgnoredZone` e `sessionDuration` das integrações, são números de segundos.

<span id="limits"></span>

## Preços e limites

Consulte [Limites de sessões de clientes de chat](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#chat-client-sessions).

No cliente web, uma mensagem rejeitada retorna um erro. Nas integrações, o usuário recebe uma mensagem do sistema no chat explicando o limite.

Defina os limites do cliente de chat de forma deliberada. Valores permissivos demais aumentam o custo e a exposição a abusos; valores restritivos demais prejudicam a experiência do usuário.

## Antes de publicar

- Revise a configuração do gateway e do cliente de chat e teste o canal primeiro com uma mensagem simples.
- Mantenha as chaves de API no seu servidor. Os usuários finais recebem apenas a chave de acesso à sessão ou o link, nunca suas credenciais de conta. Consulte [Autenticação](https://docs.aivax.net/pt-br/docs/authentication.md) para entender a fronteira entre o acesso público ao chat e as credenciais de API.
- Se o gateway usa memória persistente, explique aos usuários o que ela armazena. A memória é separada do histórico da sessão: ela sobrevive à sessão e está vinculada à `tag` da sessão. Consulte [o guia de envenenamento de memória](https://aivax.net/blog/persistent-memory-is-a-write-path/) para revisar o contexto armazenado e testar sua influência entre conversas.
- Quando um canal não responder como esperado, verifique o gateway vinculado e a configuração da integração e, em seguida, tente novamente com uma mensagem simples antes de investigar recursos opcionais.

## Próximas etapas

- [Gerenciando sessões](https://docs.aivax.net/pt-br/docs/inference/chat-clients/managing-sessions.md): crie sessões, identifique usuários e escolha onde colocar o contexto.
- [Cliente web](https://docs.aivax.net/pt-br/docs/inference/chat-clients/web-client.md): personalize e incorpore o chat hospedado ou envie prompts a partir do seu aplicativo.
- [Integrações](https://docs.aivax.net/pt-br/docs/inference/chat-clients/integrations.md): conecte Telegram e WhatsApp.
