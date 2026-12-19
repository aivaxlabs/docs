---
{title: Texto para Fala (TTS),linkTitle: Texto para fala (TTS),weight: 20,group: Media generation,sourceHash: e49dcb136c0d1b4b,aliases: [/docs/pt-br/generations/speech.html]}
---

# Texto para Fala (TTS)

Use a Geração de Fala quando sua aplicação já possui o texto final e precisa de áudio reproduzível sem executar uma conclusão de chat. Os usos típicos incluem narrar um artigo ou notificação, vocalizar um prompt de IVR, produzir uma narração preliminar para revisão ou gerar arquivos de áudio para reprodução offline.

Autentique as solicitações com uma chave de API AIVAX. Consulte [Autenticação](/docs/pt-br/authentication) para orientações sobre autorização.

## Escolha a forma de entrega

O endpoint pode retornar áudio em duas formas, e a escolha certa depende do consumidor:

- **Áudio binário (`raw: true`)** — o corpo da resposta é o próprio arquivo de áudio, servido inline com seu tipo MIME. Use isso quando um player, navegador com elemento `<audio>` ou fluxo de download consome a resposta diretamente.
- **Base64 no envelope JSON (`raw: false`)** — a resposta contém o formato, o tipo MIME e o áudio codificado em base64 dentro do envelope padrão. Use isso quando o resultado trafega por pipelines JSON, é armazenado em um banco de dados ou precisa ser inspecionado junto com metadados de cobrança.

Formatos suportados são `mp3`, `wav` e `ogg`. Quando o consumidor aceita qualquer um deles, prefira `mp3` para payloads menores e `wav` para máxima compatibilidade com ferramentas de áudio.

## Gerar fala

Escreva texto que esteja pronto para ser falado em voz alta, incluindo pontuação e formatação que comuniquem pausas ou ênfase. Expanda abreviaturas e numerais da forma como devem ser ouvidos, como "doctor" em vez de "Dr." ou "twenty twenty-six" em vez de "2026", em vez de confiar que a voz vai adivinhar.

Teste a voz selecionada com conteúdo representativo antes de usá-la em produção, especialmente para nomes, abreviaturas ou termos especializados. As vozes diferem por modelo de fala, então confirme a voz em relação ao modelo que você usará em vez de presumir que as vozes de um modelo existam em outro.

A referência incorporada é a fonte da verdade para modelos e vozes disponíveis, opções de solicitação, formatos de saída e campos de resposta.

<script src="https://inference.aivax.net/apidocs?embed-target=Generate%20speech&r=https%3A%2F%2Finference.aivax.net%2Fapidocs"></script>

Para permitir que um agente ou IDE compatível com MCP sintetize fala sem chamar esse endpoint diretamente, use o [MCP de geração de mídia](/docs/pt-br/mcp-utilities/media-generation-mcp). Ele retorna uma URL pública para áudio MP3 em vez de áudio inline.

## Sessões de Fala ou Voz

Use a Geração de Fala para síntese única de texto conhecido. Use [Sessões de Voz](/docs/pt-br/inference/voice-session) quando a experiência for uma conversa falada interativa com interrupções, alternância de turnos e chamadas de ferramentas. Encadear transcrição, inferência e síntese manualmente adiciona latência que a sessão em tempo real evita.

## Geração assíncrona

Adicione `"async": true` para enfileirar a síntese em vez de manter a solicitação aberta. A API responde com HTTP `202` e um ID, e você busca o áudio armazenado posteriormente ou recebe um webhook quando estiver pronto. Consulte [Gerações assíncronas](/docs/pt-br/inference/batch/async-generations.md).

```json
{
  "model": "@x-ai/grok-voice-tts-1.0",
  "input": "Your order has shipped.",
  "format": "mp3",
  "raw": false,
  "async": true
}
```

<span id="pricing-limits-and-errors"></span>

## Preços e limites

O preço da geração de fala varia por modelo; as tarifas atuais estão listadas no [Catálogo de Modelos](https://aivax.net/models#text-to-speech).

Solicitações independentes de texto para fala são limitadas por minuto e, no plano Free, por hora; consulte [Limites de fala](/docs/pt-br/pricing/plans-and-limits.md#speech). As Sessões de Voz não estão sujeitas a essas cotas de solicitação independentes; elas seguem o acesso, o saldo e os limites de inferência do modelo em tempo real selecionado. Revise os erros de validação relatados antes de tentar novamente uma solicitação com falha.
