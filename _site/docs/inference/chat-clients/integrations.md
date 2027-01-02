Source: https://docs.aivax.net/docs/inference/chat-clients/integrations.html

# Chat Client Integrations

Integrations connect a chat client to messaging apps, so users can talk to the assistant where they already are. AIVAX supports:

- **Telegram**, through a bot created with BotFather.
- **WhatsApp**, through [Z-API](https://www.z-api.io/), [Evolution API](https://doc.evolution-api.com/), or [Kapso](https://kapso.ai/).

The channel only carries the messages. Inference is still performed by the AI Gateway linked to the chat client, under the same [limits](https://docs.aivax.net/docs/inference/chat-clients/overview.md#limits) as any other session.

## How messages flow

1. The provider sends each new message to the integration's [webhook URL](#webhook-urls).
2. AIVAX finds the session for that conversation, or creates one, and adds the message to its history. Media is downloaded and handled like [web client attachments](https://docs.aivax.net/docs/inference/chat-clients/web-client.md#attachments-and-audio).
3. The gateway generates the reply, which AIVAX sends back through the provider.

Each conversation in the app is its own [session](https://docs.aivax.net/docs/inference/chat-clients/managing-sessions.md), identified by the chat or the user's phone number, depending on the provider. Integration sessions last three hours by default. Change `sessionDuration`, in seconds, in the integration settings to keep them longer or shorter. A session that is still in use is extended automatically, so an active conversation does not expire in the middle of an exchange.

On WhatsApp, the assistant writes with WhatsApp formatting, such as `*bold*` and `_italic_`, because Markdown is not converted.

Integrations reply with text and images. Audio replies are available only in the [hosted web chat](https://docs.aivax.net/docs/inference/chat-clients/web-client.md#attachments-and-audio).

## Configure an integration

First, [create a chat client linked to an AI Gateway](https://docs.aivax.net/docs/inference/chat-clients/overview.md#create-a-chat-client) and prepare the account or bot for the messaging provider you want to use. Then open the integration in the chat client settings in the dashboard, or use **Edit Web Chat Client Integrations** in the API reference.

Save the integration before completing the provider-specific steps below: its webhook URL appears after the first save. Each API update changes one integration, and only the fields you send are replaced. To disconnect a channel, remove its integration with **Delete Web Chat Client Integration**.

After setup, send a message to the connected bot or number and check for a reply. If no reply arrives, check the provider's webhook configuration and the supported message types for your integration below.

### Telegram

1. In Telegram, open [@BotFather](https://t.me/BotFather) and send `/newbot` to create the bot. BotFather replies with the bot token. To get a new token later, use `/token`.
2. In the chat client, open the Telegram integration and paste the token into **Bot token**.
3. Save, then select **Update hooks**. AIVAX registers the webhook with Telegram for you, including a secret token that proves each request came from Telegram. Messages that were waiting before the registration are discarded.

| Field | Required | Description |
|---|---|---|
| `botToken` | Yes | The token returned by BotFather. |
| `sessionDuration` | No | Session lifetime, in seconds. Three hours by default. |

The bot receives text, photos, voice messages and audio, videos, and PDF documents, including captions. Other document types are uploaded and sent to the model as a link, with their caption, when `uploadUnsupportedFiles` is enabled in the chat client; otherwise the assistant replies that the format is not supported and asks for text, an image, audio, a video, or a PDF. Stickers and other message types are ignored.

Replies use Telegram's rich formatting, so Markdown, tables, and formulas render in the app. In private chats, the reply appears while it is being written. Each user has their own session, including in group chats. In groups, Telegram's privacy mode decides which messages the bot receives; see `/setprivacy` in BotFather.

### Z-API

1. In the [Z-API](https://www.z-api.io/) panel, open **Instances**, connect your WhatsApp number to an instance, and copy its **Instance ID** and **Instance token**.
2. If you enabled the account security token in Z-API's **Security** tab, copy it too.
3. In the chat client, open the Z-API integration, fill in the fields, and save.
4. In the instance webhooks, paste the AIVAX webhook URL into **On receive**. Leave **Notify those sent by me too** unchecked.

| Field | Required | Description |
|---|---|---|
| `instanceId` | Yes | The ID of the Z-API instance connected to WhatsApp. |
| `instanceToken` | Yes | The token of that instance. |
| `clientToken` | No | The account security token, required only if you enabled it in Z-API. |
| `sessionDuration` | No | Session lifetime, in seconds. Three hours by default. |

The assistant receives text, images with their captions, and audio. Other message types, such as documents, videos, stickers, and locations, are ignored without a reply. Messages sent by the connected number itself are ignored.

### Evolution API

1. On your [Evolution API](https://doc.evolution-api.com/) server, create an instance and connect your WhatsApp number to it.
2. In the chat client, open the Evolution API integration and fill in the server URL, the instance name, and the API key. Save.
3. In the instance webhook settings, set the AIVAX webhook URL, enable the `MESSAGES_UPSERT` event, and leave **Webhook by Events** and **Webhook Base64** disabled.

| Field | Required | Description |
|---|---|---|
| `endpointUrl` | Yes | The base URL of your Evolution API server. |
| `instanceName` | Yes | The name of the instance connected to WhatsApp. |
| `apiKey` | Yes | The API key that AIVAX uses to call your server, sent in the `apikey` header. |
| `sessionDuration` | No | Session lifetime, in seconds. Three hours by default. |

Evolution API has the widest support for incoming messages: text, images, audio, videos, PDF documents, and stickers. Other document types are uploaded and sent to the model as a link, with their caption, when `uploadUnsupportedFiles` is enabled in the chat client; otherwise the assistant asks the user to resend the content as text, an image, audio, or a PDF. Messages sent by the connected number itself are ignored.

### Kapso

1. In [Kapso](https://kapso.ai/), connect your WhatsApp Business number and copy its **phone number ID**, the ID of the number in the WhatsApp Cloud API, not the phone number itself. Create a project API key.
2. In the chat client, open the Kapso integration, fill in the fields, and save.
3. In Kapso, create a webhook for the phone number with the AIVAX webhook URL and subscribe it to `whatsapp.message.received`. Set a secret key on the webhook and enter the same value in **Webhook secret key**.

| Field | Required | Description |
|---|---|---|
| `apiKey` | Yes | The Kapso project API key. |
| `phoneNumberId` | Yes | The WhatsApp phone number ID of the connected number. |
| `webhookSecretKey` | No | The secret of the Kapso webhook. When set, requests with an invalid signature are rejected. Recommended. |
| `continuedMessagesTemplateId` | No | The name of the WhatsApp template used for [scheduled messages](#scheduled-messages-on-whatsapp-business). |
| `sessionDuration` | No | Session lifetime, in seconds. Three hours by default. |

The assistant receives text, images and stickers, audio, videos, PDF documents, and replies to interactive buttons and lists. Other document types are uploaded and sent to the model as a link, with their caption, when `uploadUnsupportedFiles` is enabled in the chat client; otherwise the assistant tells the user the format is not supported and asks them to resend as text, an image, audio, a video, or a PDF. Locations, reactions, and contacts are ignored.

## Webhook URLs

Each integration has its own webhook URL, which you copy from the integration settings in the dashboard. The URL contains a webhook key generated for that integration, so treat it as a secret.

Use **Rotate webhook key** to replace the key. The previous URL stops working immediately. For Z-API, Evolution API, and Kapso, copy the new URL to the provider right after rotating. In the Telegram dashboard, rotating the key also updates the bot hooks; if you rotate it through the API, use **Update hooks** afterwards.

Some providers can also prove that a request came from them:

- **Telegram:** **Update hooks** registers the webhook with a secret token, and messages without it are rejected.
- **Kapso:** set **Webhook secret key** to the secret of your Kapso webhook. Requests whose signature doesn't match are rejected.
- **Z-API** and **Evolution API:** these providers don't sign webhook requests, so the webhook key in the URL is what authorizes them.

Webhook URLs without a webhook key stopped working on December 1st, 2026, and are now rejected. If your integration stopped receiving messages, copy the current URL from the dashboard and update it in the provider, or use **Update hooks** for Telegram.

## Commands

Users can send two commands in any integration:

- `/reset`: clears the conversation history and starts a new [conversation](https://docs.aivax.net/docs/inference/chat-clients/managing-sessions.md#conversation-token) in the same session.
- `/usage`: when `debug` is active in the chat client, shows the current chat usage in tokens.

## Message behavior

These chat client options adjust how the assistant behaves in messaging apps:

| Option | Default | What it does |
|---|---|---|
| `messageDebounceInterval` | 5 seconds | How long AIVAX waits after a message before replying, so several quick messages are answered together. |
| `splitAnswerIntoMessageChunks` | Off | Sends a reply as several shorter messages, split by topic, with a short pause between them, instead of one block of text. Replies are not streamed while it is on. |
| `showToolCalls` | On | Sends a short progress message while the assistant uses tools. |

When a user sends a message while a reply is still being generated, AIVAX passes it to the running inference, so the assistant can take it into account without waiting for a new turn. `/reset` and `/usage` are always handled on their own.

## Scheduled messages

Scheduled messages let the assistant write to the user first, at a set time: a reminder the user asked for, a follow-up on an open order, or a daily check-in. They are available only in integrations, not in the web client.

Enable `allowScheduledContinuations` in the chat client. The assistant then gets tools to:

- schedule a single message for a date and time;
- create a recurring task with a cron expression;
- list what is scheduled for the current user;
- cancel a scheduled message or task.

The assistant decides when to use them, based on the conversation and the gateway instructions. To avoid unwanted messages, describe in your instructions when scheduling is appropriate, such as only when the user asks for a reminder.

Times are interpreted in the gateway time zone, set in `parameters.timeZone`, unless the assistant includes an explicit UTC offset. Recurring tasks also follow that time zone. See [Current date and time](https://docs.aivax.net/docs/tools/builtin-tools.md#current-date-and-time) for how the time zone is configured.

### What happens at the scheduled time

When a message is due, AIVAX runs a new inference with the same AI Gateway and the available session history, together with the reason and context the assistant saved when scheduling. The assistant then writes the message and sends it through the same channel.

- **The assistant can decide not to send it.** If, given the conversation, the message is no longer needed, the assistant can skip it and nothing reaches the user.
- **Timing is approximate.** Messages are sent within a few minutes of the scheduled time.
- **The session can be new.** If the user's session expired, the scheduled message starts a new session without the previous history.
- **It is billed as a normal inference** on the account that owns the chat client. If the account has no available balance at that time, the message is not sent.
- **Long replies are sent as one message.** `splitAnswerIntoMessageChunks` does not apply to scheduled messages.

### Inactive users

`maxScheduledIgnoredZone` stops the assistant from writing to users who stopped talking to it. When a scheduled message is due, AIVAX checks when the user last sent a message. If it was longer ago than this interval, the message is skipped. The default is 3 days; `0` turns the check off.

For example, with the default, if the user last wrote on Monday at 10:00, a message scheduled for Thursday at 09:00 is sent, but one scheduled for Thursday at 11:00 is skipped. A recurring task keeps its schedule, and its messages are sent again once the user writes back.

### Scheduled messages on WhatsApp Business

WhatsApp only accepts free-form messages from a business within 24 hours of the user's last message. After that, the business must use an approved message template. Z-API and Evolution API do not use templates, so a scheduled message sent outside that window may not be delivered, depending on the number and the provider.

With Kapso, set `continuedMessagesTemplateId` to the name of an approved template. When it is set, scheduled messages are sent through that template:

- The template must be in Portuguese (Brazil), `pt_BR`, and have one body variable named `text`, which receives the message written by the assistant.
- Line breaks and long spaces in the message are replaced by single spaces, because WhatsApp doesn't accept them in template variables. Keep scheduled messages short.
- Images in the reply are still sent as regular images.

Without a template, Kapso sends scheduled messages as plain text, which only works inside the 24-hour window.

### Review and cancel scheduled messages

Users can ask the assistant to list or cancel their scheduled messages. You can also review them per chat client in the API reference:

- **List Hook Schedules** shows pending messages, recurring tasks, and users who stopped replying to scheduled messages.
- **Get Schedule** shows the outcome of a message, including when it was skipped.
- **Cancel Schedule** and **Cancel Recurring Task** remove a message or a task.

Scheduled messages and recurring tasks are deleted together with their chat client.
