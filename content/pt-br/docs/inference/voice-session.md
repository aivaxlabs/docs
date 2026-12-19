---
{title: Voz e Tempo Real,linkTitle: Voz e Tempo Real,weight: 50,group: Inference,sourceHash: 7e7a72546ef04aaa,aliases: [/docs/pt-br/inference/voice-session.html]}
---

# Voz e Tempo Real

Voice Session é a API de voz com estado e baixa latência da AIVAX. Use-a para uma conversa falada ao vivo. Seu cliente abre um WebSocket autenticado e troca eventos usando o protocolo JSON GA Realtime compatível com OpenAI.

Escolha Voice Session quando o chamador e o assistente devem falar na mesma sessão. Ela suporta:

- áudio em streaming;
- transcrições da fala do assistente;
- detecção de atividade de voz no servidor (VAD);
- interrupções;
- chamadas de ferramentas.

Use uma API diferente quando o trabalho não for uma conversa ao vivo:

- [Transcrições de Áudio](/docs/pt-br/generations/audio-transcriptions) para cargas de trabalho somente de transcrição.
- [Geração de Fala](/docs/pt-br/generations/speech) quando o texto a ser sintetizado já for conhecido.

## Conecte-se com segurança

Abra a sessão antes de enviar qualquer evento em tempo real. Use um backend confiável quando o cliente não puder manter a chave de API privada em segredo.

Abra uma solicitação de upgrade de WebSocket para:

```text
wss://inference.aivax.net/api/v1/voice-session
```

Autentique o upgrade com uma chave de API de conta **privada**:

```http
Authorization: Bearer <AIVAX_API_KEY>
```

Prefira o cabeçalho `Authorization`. A AIVAX também aceita `?api-key=<AIVAX_API_KEY>` quando o cliente WebSocket não puder definir cabeçalhos. Cabeçalhos são preferíveis porque URLs são comumente retidas em logs e sistemas de monitoramento. Chaves de API públicas não podem abrir Voice Sessions.

> [!WARNING]
> Nunca coloque uma chave de API privada em JavaScript de navegador, em um pacote de aplicativo móvel ou em uma URL de WebSocket visível no navegador. Navegadores também não podem adicionar um cabeçalho `Authorization` por meio do construtor nativo `WebSocket`.
>
> Encerre a conexão do usuário final no seu backend. Em seguida, deixe esse backend confiável abrir e retransmitir o WebSocket autenticado da AIVAX.

<script src="https://inference.aivax.net/apidocs?embed-target=Open%20voice%20session&r=https%3A%2F%2Finference.aivax.net%2Fapidocs"></script>

## Migre para eventos GA Realtime

Use esta seção se o seu cliente ainda envia o envelope legado `session_start` ou depende dos antigos eventos específicos da AIVAX de STT, TTS, segmentos WAV ou confirmação de reprodução. Após o upgrade do WebSocket, troque eventos JSON GA Realtime diretamente.

As principais mudanças na migração são:

| Integração legada | Integração GA Realtime |
| --- | --- |
| Mensagem personalizada de início de sessão | `session.update` |
| Eventos personalizados de STT e VAD | Eventos nativos `input_audio_buffer.speech_*`; a transcrição do chamador está atualmente indisponível |
| Segmentos de resposta WAV | PCM em Base64 em `response.output_audio.delta` |
| Confirmação de reprodução personalizada | Eventos nativos de cancelamento e truncamento de item de conversa |
| Envelopes personalizados de chamada de ferramenta | Itens nativos de chamada de função e saídas de chamada de função |
| Cobrança fixa por minuto | Taxas de tokens de texto, áudio e imagem do modelo selecionado |

Roteie cada evento pelo seu `type`. O áudio permanece codificado em base64 dentro de mensagens de texto JSON. Não envie quadros WebSocket binários.

## Configure a sessão

`session.update` é como você escolhe o gateway ou modelo e define a voz. Envie-o como o primeiro evento do cliente.

A AIVAX suporta os campos de sessão GA Realtime e adiciona dois seletores opcionais:

- `gateway`: um slug de AI Gateway disponível para a conta autenticada;
- `model`: `@openai/gpt-realtime-2.1` ou `@openai/gpt-realtime-2.1-mini`.

O seletor no evento determina a configuração da AIVAX usada para a sessão. Defina a voz de saída em `session.audio.output.voice`. Defina o esforço de raciocínio em `session.reasoning.effort`.

```json
{
  "type": "session.update",
  "session": {
    "type": "realtime",
    "gateway": "<GATEWAY_SLUG>",
    "model": "@openai/gpt-realtime-2.1",
    "instructions": "Help the caller complete the requested task.",
    "audio": {
      "input": {
        "format": {
          "type": "audio/pcm",
          "rate": 24000
        },
        "turn_detection": {
          "type": "server_vad"
        }
      },
      "output": {
        "format": {
          "type": "audio/pcm",
          "rate": 24000
        },
        "voice": "marin"
      }
    },
    "reasoning": {
      "effort": "low"
    }
  }
}
```

Escolha o modelo com base na experiência de que você precisa:

- `@openai/gpt-realtime-2.1` para conversas em tempo real da mais alta qualidade;
- `@openai/gpt-realtime-2.1-mini` para cargas de trabalho em tempo real mais leves e de menor custo.

Você também pode definir instruções padrão GA Realtime, ferramentas e configurações de detecção de turno na mesma atualização.

Antes de transmitir áudio:

- Sessões de transcrição de entrada não são suportadas no momento. Não configure `audio.input.transcription`. Não dependa de eventos `conversation.item.input_audio_transcription.*`.
- Aguarde o evento de confirmação de sessão do servidor antes de tratar a configuração como ativa.
- Uma voz não pode ser alterada depois que a sessão já produziu áudio. Reconecte para selecionar uma voz diferente.

## Transmita o áudio do microfone

Use isto quando o chamador estiver falando e a configuração da sessão estiver ativa. Capture PCM bruto mono assinado de 16 bits little-endian (`s16le`) a 24.000 Hz. Codifique cada trecho em Base64 na ordem cronológica dos bytes e anexe-o ao buffer de entrada:

```json
{
  "type": "input_audio_buffer.append",
  "audio": "<BASE64_PCM_24KHZ_AUDIO>"
}
```

Envie trechos pequenos continuamente para baixa latência. Não adicione cabeçalhos de contêiner WAV, RIFF ou outros a cada trecho.

### Quando a detecção de turno está ativada

O VAD do servidor determina quando o usuário começa e para de falar e cria respostas de acordo com a configuração da sessão.

### Quando a detecção de turno está desativada

Controle o turno explicitamente com os eventos nativos de buffer:

1. Envie um ou mais eventos `input_audio_buffer.append`.
2. Envie `input_audio_buffer.commit` quando a fala estiver completa.
3. Envie `response.create` para solicitar a resposta do assistente.

Use `input_audio_buffer.clear` para descartar o áudio em buffer que não deve se tornar um turno de conversa.

## Receba transcrições e áudio

Trate o fluxo de eventos GA Realtime conforme ele chega. Roteie por `type` e mantenha os identificadores que vinculam uma resposta aos seus itens.

Em particular:

- `input_audio_buffer.speech_started` e `input_audio_buffer.speech_stopped` relatam os limites do VAD do servidor;
- `response.output_audio_transcript.delta` e `response.output_audio_transcript.done` fornecem a transcrição falada do assistente;
- `response.output_audio.delta` carrega um trecho de áudio PCM em base64;
- `response.output_audio.done` marca o fim de um fluxo de áudio de saída;
- `response.done` relata o status final da resposta e o uso;
- `error` relata um erro de solicitação ou de sessão.

Decodifique cada valor de `response.output_audio.delta` como PCM bruto mono assinado de 16 bits little-endian a 24.000 Hz e enfileire as amostras para reprodução sem interrupções:

```json
{
  "type": "response.output_audio.delta",
  "response_id": "<RESPONSE_ID>",
  "item_id": "<ITEM_ID>",
  "output_index": 0,
  "content_index": 0,
  "delta": "<BASE64_PCM_24KHZ_AUDIO>"
}
```

Ignore tipos de eventos e campos que seu cliente não usa.

## Trate interrupções

Use este fluxo quando o chamador fala por cima do assistente. O cancelamento interrompe a geração. O truncamento mantém a conversa no servidor alinhada com o que o chamador ouviu.

1. Pare ou reduza a reprodução local quando o evento confirmado `input_audio_buffer.speech_started` chegar.
2. Envie `response.cancel` se uma resposta ainda estiver sendo gerada.
3. Envie o evento nativo de truncamento de item de conversa com o identificador do item do assistente e a quantidade de áudio que foi realmente reproduzida.

Acompanhe a duração do áudio reproduzido no cliente. Não presuma que cada trecho recebido chegou ao alto-falante.

Torne o tratamento de cancelamento idempotente, pois a resposta pode já ter terminado. Para um livro-razão do lado do cliente que calcula a duração reproduzida por item, e as maneiras comuns pelas quais esse deslocamento dá errado, consulte [handling Realtime API interruptions with conversation.item.truncate](https://aivax.net/blog/openai-realtime-api-interruptions-conversation-item-truncate/).

## Use ferramentas

Declare ferramentas do cliente no campo de sessão padrão GA Realtime `tools`. Use este caminho quando seu aplicativo precisar executar a função. Quando o modelo chamar uma delas:

1. Trate `response.function_call_arguments.done` usando seu `response_id`, `call_id`, `name` e `arguments` codificados em JSON.
2. Execute cada função solicitada.
3. Adicione um item nativo de `function_call_output` de conversa por `call_id`.
4. Envie um único `response.create` após o `response.done` de origem chegar e cada chamada daquela resposta tiver uma saída.

Ferramentas que a AIVAX executa no lado do servidor não requerem ação do cliente; apenas ferramentas definidas pelo cliente são retornadas para você.

Seu manipulador de ferramentas deve:

- validar argumentos;
- preservar identificadores de chamada;
- impor tempos limite;
- retornar um resultado de erro útil quando a execução falhar.

<span id="billing-and-limits"></span>

## Preços e limites

Voice Sessions são cobradas pelas taxas do modelo em tempo real selecionado. A cobrança usa os preços de tokens de texto, áudio e imagem daquele modelo.

O acesso ao modelo, o saldo e os limites de inferência seguem [Planos e Limites](/docs/pt-br/pricing/plans-and-limits.md). Voice Sessions não usam as cotas de solicitação independentes de texto para fala e transcrição de áudio.

## Desconecte com elegância

Uma Voice Session dura apenas enquanto o WebSocket estiver aberto e não pode ser retomada após uma desconexão. Feche-a de propósito quando a conversa terminar:

1. Pare a captura do microfone e pare de enviar áudio.
2. Deixe qualquer resposta ou troca necessária de resultado de ferramenta terminar, ou cancele-a explicitamente.
3. Pare e esvazie a reprodução local.
4. Feche o WebSocket com um código de fechamento normal.
5. Libere dispositivos de áudio, filas de reprodução, chamadas pendentes e estado da sessão.

O fechamento pelo peer, perda de rede, falhas de autenticação e erros de modelo também encerram a sessão. Para continuar, abra um novo WebSocket autenticado, envie um novo `session.update` e reconstrua qualquer contexto de aplicativo que sua experiência exigir.

Use nova tentativa limitada com backoff para falhas transitórias. Não tente automaticamente novamente erros de autenticação ou configuração.
