Source: https://docs.aivax.net/pt-br/docs/inference/chat-clients/integrations.html

# Integrações com Cliente de Chat

As integrações conectam um cliente de chat a aplicativos de mensagens, para que os usuários possam conversar com o assistente onde eles já estão. A AIVAX suporta:

- **Telegram**, por meio de um bot criado com o BotFather.
- **WhatsApp**, por meio de [Z-API](https://www.z-api.io/), [Evolution API](https://doc.evolution-api.com/) ou [Kapso](https://kapso.ai/).

O canal apenas transporta as mensagens. A inferência ainda é realizada pelo AI Gateway vinculado ao cliente de chat, sob os mesmos [limites](https://docs.aivax.net/pt-br/docs/inference/chat-clients/overview.md#limits) de qualquer outra sessão.

## Como as mensagens fluem

1. O provedor envia cada nova mensagem para a [URL do webhook](#webhook-urls) da integração.
2. A AIVAX encontra a sessão daquela conversa, ou cria uma, e adiciona a mensagem ao seu histórico. A mídia é baixada e tratada como [anexos do cliente web](https://docs.aivax.net/pt-br/docs/inference/chat-clients/web-client.md#attachments-and-audio).
3. O gateway gera a resposta, que a AIVAX envia de volta por meio do provedor.

Cada conversa no aplicativo é sua própria [sessão](https://docs.aivax.net/pt-br/docs/inference/chat-clients/managing-sessions.md), identificada pelo chat ou pelo número de telefone do usuário, dependendo do provedor. As sessões de integração duram três horas por padrão. Altere `sessionDuration`, em segundos, nas configurações da integração para mantê-las por mais ou menos tempo. Uma sessão que ainda está em uso é estendida automaticamente, para que uma conversa ativa não expire no meio de uma troca.

No WhatsApp, o assistente escreve com a formatação do WhatsApp, como `*negrito*` e `_itálico_`, porque o Markdown não é convertido.

As integrações respondem com texto e imagens. Respostas em áudio estão disponíveis apenas no [chat web hospedado](https://docs.aivax.net/pt-br/docs/inference/chat-clients/web-client.md#attachments-and-audio).

## Configurar uma integração

Primeiro, [crie um cliente de chat vinculado a um AI Gateway](https://docs.aivax.net/pt-br/docs/inference/chat-clients/overview.md#create-a-chat-client) e prepare a conta ou o bot para o provedor de mensagens que você deseja usar. Em seguida, abra a integração nas configurações do cliente de chat no painel, ou use **Edit Web Chat Client Integrations** na referência da API.

Salve a integração antes de concluir as etapas específicas do provedor abaixo: sua URL de webhook aparece após o primeiro salvamento. Cada atualização da API altera uma integração, e apenas os campos que você enviar são substituídos. Para desconectar um canal, remova sua integração com **Delete Web Chat Client Integration**.

Após a configuração, envie uma mensagem para o bot ou número conectado e verifique se há uma resposta. Se nenhuma resposta chegar, verifique a configuração do webhook do provedor e os tipos de mensagem suportados para sua integração abaixo.

### Telegram

1. No Telegram, abra [@BotFather](https://t.me/BotFather) e envie `/newbot` para criar o bot. O BotFather responde com o token do bot. Para obter um novo token depois, use `/token`.
2. No cliente de chat, abra a integração do Telegram e cole o token em **Bot token**.
3. Salve e, em seguida, selecione **Update hooks**. A AIVAX registra o webhook no Telegram para você, incluindo um token secreto que prova que cada solicitação veio do Telegram. Mensagens que estavam aguardando antes do registro são descartadas.

| Campo | Obrigatório | Descrição |
|---|---|---|
| `botToken` | Sim | O token retornado pelo BotFather. |
| `sessionDuration` | Não | Duração da sessão, em segundos. Três horas por padrão. |

O bot recebe texto, fotos, mensagens de voz e áudio, vídeos e documentos PDF, incluindo legendas. Outros tipos de documento são enviados e encaminhados ao modelo como um link, com sua legenda, quando `uploadUnsupportedFiles` está ativado no cliente de chat; caso contrário, o assistente responde que o formato não é suportado e pede texto, uma imagem, áudio, um vídeo ou um PDF. Stickers e outros tipos de mensagem são ignorados.

As respostas usam a formatação rica do Telegram, para que Markdown, tabelas e fórmulas sejam renderizados no aplicativo. Em chats privados, a resposta aparece enquanto está sendo escrita. Cada usuário tem sua própria sessão, incluindo em chats em grupo. Em grupos, o modo de privacidade do Telegram decide quais mensagens o bot recebe; veja `/setprivacy` no BotFather.

### Z-API

1. No painel da [Z-API](https://www.z-api.io/), abra **Instances**, conecte seu número de WhatsApp a uma instância e copie seu **Instance ID** e **Instance token**.
2. Se você ativou o token de segurança da conta na aba **Security** da Z-API, copie-o também.
3. No cliente de chat, abra a integração da Z-API, preencha os campos e salve.
4. Nos webhooks da instância, cole a URL do webhook da AIVAX em **On receive**. Deixe **Notify those sent by me too** desmarcado.

| Campo | Obrigatório | Descrição |
|---|---|---|
| `instanceId` | Sim | O ID da instância da Z-API conectada ao WhatsApp. |
| `instanceToken` | Sim | O token dessa instância. |
| `clientToken` | Não | O token de segurança da conta, obrigatório apenas se você o ativou na Z-API. |
| `sessionDuration` | Não | Duração da sessão, em segundos. Três horas por padrão. |

O assistente recebe texto, imagens com suas legendas e áudio. Outros tipos de mensagem, como documentos, vídeos, stickers e localizações, são ignorados sem resposta. Mensagens enviadas pelo próprio número conectado são ignoradas.

### Evolution API

1. No seu servidor da [Evolution API](https://doc.evolution-api.com/), crie uma instância e conecte seu número de WhatsApp a ela.
2. No cliente de chat, abra a integração da Evolution API e preencha a URL do servidor, o nome da instância e a chave de API. Salve.
3. Nas configurações de webhook da instância, defina a URL do webhook da AIVAX, ative o evento `MESSAGES_UPSERT` e deixe **Webhook by Events** e **Webhook Base64** desativados.

| Campo | Obrigatório | Descrição |
|---|---|---|
| `endpointUrl` | Sim | A URL base do seu servidor Evolution API. |
| `instanceName` | Sim | O nome da instância conectada ao WhatsApp. |
| `apiKey` | Sim | A chave de API que a AIVAX usa para chamar seu servidor, enviada no cabeçalho `apikey`. |
| `sessionDuration` | Não | Duração da sessão, em segundos. Três horas por padrão. |

A Evolution API tem o suporte mais amplo para mensagens recebidas: texto, imagens, áudio, vídeos, documentos PDF e stickers. Outros tipos de documento são enviados e encaminhados ao modelo como um link, com sua legenda, quando `uploadUnsupportedFiles` está ativado no cliente de chat; caso contrário, o assistente pede ao usuário para reenviar o conteúdo como texto, uma imagem, áudio ou um PDF. Mensagens enviadas pelo próprio número conectado são ignoradas.

### Kapso

1. No [Kapso](https://kapso.ai/), conecte seu número do WhatsApp Business e copie seu **phone number ID**, o ID do número na WhatsApp Cloud API, não o número de telefone em si. Crie uma chave de API de projeto.
2. No cliente de chat, abra a integração do Kapso, preencha os campos e salve.
3. No Kapso, crie um webhook para o número de telefone com a URL do webhook da AIVAX e inscreva-o em `whatsapp.message.received`. Defina uma chave secreta no webhook e insira o mesmo valor em **Webhook secret key**.

| Campo | Obrigatório | Descrição |
|---|---|---|
| `apiKey` | Sim | A chave de API do projeto Kapso. |
| `phoneNumberId` | Sim | O ID do número de telefone do WhatsApp do número conectado. |
| `webhookSecretKey` | Não | O segredo do webhook do Kapso. Quando definido, solicitações com assinatura inválida são rejeitadas. Recomendado. |
| `continuedMessagesTemplateId` | Não | O nome do modelo do WhatsApp usado para [mensagens agendadas](#scheduled-messages-on-whatsapp-business). |
| `sessionDuration` | Não | Duração da sessão, em segundos. Três horas por padrão. |

O assistente recebe texto, imagens e stickers, áudio, vídeos, documentos PDF e respostas a botões e listas interativos. Outros tipos de documento são enviados e encaminhados ao modelo como um link, com sua legenda, quando `uploadUnsupportedFiles` está ativado no cliente de chat; caso contrário, o assistente informa ao usuário que o formato não é suportado e pede para reenviar como texto, uma imagem, áudio, um vídeo ou um PDF. Localizações, reações e contatos são ignorados.

## URLs de webhook

Cada integração tem sua própria URL de webhook, que você copia das configurações da integração no painel. A URL contém uma chave de webhook gerada para aquela integração, então trate-a como um segredo.

Use **Rotate webhook key** para substituir a chave. A URL anterior para de funcionar imediatamente. Para Z-API, Evolution API e Kapso, copie a nova URL para o provedor logo após a rotação. No painel do Telegram, rotacionar a chave também atualiza os hooks do bot; se você rotacionar pela API, use **Update hooks** em seguida.

Alguns provedores também podem provar que uma solicitação veio deles:

- **Telegram:** **Update hooks** registra o webhook com um token secreto, e mensagens sem ele são rejeitadas.
- **Kapso:** defina **Webhook secret key** como o segredo do seu webhook do Kapso. Solicitações cuja assinatura não corresponde são rejeitadas.
- **Z-API** e **Evolution API:** esses provedores não assinam solicitações de webhook, então a chave de webhook na URL é o que as autoriza.

URLs de webhook sem uma chave de webhook pararam de funcionar em 1º de dezembro de 2026 e agora são rejeitadas. Se sua integração parou de receber mensagens, copie a URL atual do painel e atualize-a no provedor, ou use **Update hooks** para o Telegram.

## Comandos

Os usuários podem enviar dois comandos em qualquer integração:

- `/reset`: limpa o histórico da conversa e inicia uma nova [conversa](https://docs.aivax.net/pt-br/docs/inference/chat-clients/managing-sessions.md#conversation-token) na mesma sessão.
- `/usage`: quando `debug` está ativo no cliente de chat, mostra o uso atual do chat em tokens.

## Comportamento das mensagens

Estas opções do cliente de chat ajustam como o assistente se comporta em aplicativos de mensagens:

| Opção | Padrão | O que faz |
|---|---|---|
| `messageDebounceInterval` | 5 segundos | Quanto tempo a AIVAX espera após uma mensagem antes de responder, para que várias mensagens rápidas sejam respondidas juntas. |
| `splitAnswerIntoMessageChunks` | Desativado | Envia uma resposta como várias mensagens mais curtas, divididas por tópico, com uma breve pausa entre elas, em vez de um único bloco de texto. As respostas não são transmitidas enquanto isso está ativado. |
| `showToolCalls` | Ativado | Envia uma breve mensagem de progresso enquanto o assistente usa ferramentas. |

Quando um usuário envia uma mensagem enquanto uma resposta ainda está sendo gerada, a AIVAX a passa para a inferência em execução, para que o assistente possa levá-la em consideração sem esperar por um novo turno. `/reset` e `/usage` são sempre tratados separadamente.

## Mensagens agendadas

Mensagens agendadas permitem que o assistente escreva primeiro para o usuário, em um horário definido: um lembrete que o usuário pediu, um acompanhamento sobre um pedido em aberto ou um check-in diário. Elas estão disponíveis apenas em integrações, não no cliente web.

Ative `allowScheduledContinuations` no cliente de chat. O assistente então recebe ferramentas para:

- agendar uma única mensagem para uma data e hora;
- criar uma tarefa recorrente com uma expressão cron;
- listar o que está agendado para o usuário atual;
- cancelar uma mensagem ou tarefa agendada.

O assistente decide quando usá-las, com base na conversa e nas instruções do gateway. Para evitar mensagens indesejadas, descreva em suas instruções quando o agendamento é apropriado, como apenas quando o usuário pede um lembrete.

Os horários são interpretados no fuso horário do gateway, definido em `parameters.timeZone`, a menos que o assistente inclua um deslocamento UTC explícito. Tarefas recorrentes também seguem esse fuso horário. Veja [Data e hora atuais](https://docs.aivax.net/pt-br/docs/tools/builtin-tools.md#current-date-and-time) para saber como o fuso horário é configurado.

### O que acontece no horário agendado

Quando uma mensagem está programada, a AIVAX executa uma nova inferência com o mesmo AI Gateway e o histórico de sessão disponível, juntamente com o motivo e o contexto que o assistente salvou ao agendar. O assistente então escreve a mensagem e a envia pelo mesmo canal.

- **O assistente pode decidir não enviá-la.** Se, dada a conversa, a mensagem não for mais necessária, o assistente pode ignorá-la e nada chega ao usuário.
- **O horário é aproximado.** As mensagens são enviadas dentro de alguns minutos do horário agendado.
- **A sessão pode ser nova.** Se a sessão do usuário expirou, a mensagem agendada inicia uma nova sessão sem o histórico anterior.
- **É cobrado como uma inferência normal** na conta proprietária do cliente de chat. Se a conta não tiver saldo disponível naquele momento, a mensagem não é enviada.
- **Respostas longas são enviadas como uma única mensagem.** `splitAnswerIntoMessageChunks` não se aplica a mensagens agendadas.

### Usuários inativos

`maxScheduledIgnoredZone` impede que o assistente escreva para usuários que pararam de falar com ele. Quando uma mensagem agendada está programada, a AIVAX verifica quando o usuário enviou uma mensagem pela última vez. Se foi há mais tempo que esse intervalo, a mensagem é ignorada. O padrão é 3 dias; `0` desativa a verificação.

Por exemplo, com o padrão, se o usuário escreveu pela última vez na segunda-feira às 10:00, uma mensagem agendada para quinta-feira às 09:00 é enviada, mas uma agendada para quinta-feira às 11:00 é ignorada. Uma tarefa recorrente mantém seu cronograma, e suas mensagens são enviadas novamente assim que o usuário responder.

### Mensagens agendadas no WhatsApp Business

O WhatsApp só aceita mensagens de formato livre de uma empresa dentro de 24 horas após a última mensagem do usuário. Depois disso, a empresa deve usar um modelo de mensagem aprovado. Z-API e Evolution API não usam modelos, então uma mensagem agendada enviada fora dessa janela pode não ser entregue, dependendo do número e do provedor.

Com o Kapso, defina `continuedMessagesTemplateId` como o nome de um modelo aprovado. Quando definido, as mensagens agendadas são enviadas por meio desse modelo:

- O modelo deve estar em português (Brasil), `pt_BR`, e ter uma variável de corpo chamada `text`, que recebe a mensagem escrita pelo assistente.
- Quebras de linha e espaços longos na mensagem são substituídos por espaços únicos, porque o WhatsApp não os aceita em variáveis de modelo. Mantenha as mensagens agendadas curtas.
- Imagens na resposta ainda são enviadas como imagens regulares.

Sem um modelo, o Kapso envia mensagens agendadas como texto simples, o que só funciona dentro da janela de 24 horas.

### Revisar e cancelar mensagens agendadas

Os usuários podem pedir ao assistente para listar ou cancelar suas mensagens agendadas. Você também pode revisá-las por cliente de chat na referência da API:

- **List Hook Schedules** mostra mensagens pendentes, tarefas recorrentes e usuários que pararam de responder a mensagens agendadas.
- **Get Schedule** mostra o resultado de uma mensagem, incluindo quando ela foi ignorada.
- **Cancel Schedule** e **Cancel Recurring Task** removem uma mensagem ou uma tarefa.

Mensagens agendadas e tarefas recorrentes são excluídas junto com seu cliente de chat.
