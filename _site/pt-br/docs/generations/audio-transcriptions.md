Source: https://docs.aivax.net/pt-br/docs/generations/audio-transcriptions.html

# Speech-to-Text (STT)

Use Transcrições de Áudio para converter fala gravada em texto para busca, revisão, legendas ou automação subsequente. Os usos típicos incluem transcrever reuniões e entrevistas, legendar vídeos gravados, tornar notas de voz pesquisáveis e alimentar a entrada falada em pipelines de classificação ou RAG.

Autentique as solicitações com uma chave de API AIVAX. Consulte [Autenticação](https://docs.aivax.net/pt-br/docs/authentication.md) para orientações sobre autorização.

## Escolha um modelo de transcrição

Consulte os modelos de transcrição disponíveis para a conta autenticada antes de selecionar um. A disponibilidade pode variar conforme a configuração da conta, portanto não fixe um catálogo no seu aplicativo.

[API endpoint reference](https://inference.aivax.net/apidocs?embed=iframe&embed-endpoint=Get%20Audio%20Transcription%20Models)

## Transcreva áudio

Envie o áudio como base64 com seu formato (`wav`, `mp3`, `m4a`, `flac`, `ogg`, `webm` ou `aac`). O áudio decodificado está sujeito ao limite de tamanho em [Preços, limites e erros](#pricing-limits-and-errors). A cobrança segue a duração da mídia.

Forneça a dica opcional `language` quando o idioma falado for conhecido. Ela direciona o reconhecimento para esse idioma e ajuda com fala com sotaque e vocabulário de domínio; omita-a quando o idioma realmente variar dentro de um único arquivo e deixe a detecção cuidar disso.

Revise o texto retornado antes de usá-lo em ações visíveis ao usuário ou irreversíveis. O endpoint retorna o texto da transcrição sem rótulos de falante.

A referência incorporada é a fonte de verdade para as formas de solicitação aceitas, opções e campos de resposta.

[API endpoint reference](https://inference.aivax.net/apidocs?embed=iframe&embed-endpoint=Transcribe%20audio)

## Depois da transcrição

Uma transcrição geralmente é o início de um pipeline, não o fim. Indexe-a em uma [coleção RAG](https://docs.aivax.net/pt-br/docs/rag/collections.md) para tornar as gravações pesquisáveis, execute-a por meio de [Batch](https://docs.aivax.net/pt-br/docs/inference/batch/workflows.md) quando houver muitos arquivos, ou alimente-a em [Classificação de texto](https://docs.aivax.net/pt-br/docs/data-processing/classification.md) para rotular conversas em escala. Para conversa ao vivo em vez de áudio gravado, use [Sessões de Voz](https://docs.aivax.net/pt-br/docs/inference/voice-session.md).

## Geração assíncrona

Adicione `"async": true` para colocar a transcrição na fila, o que é útil para gravações longas. A API responde com HTTP `202` e um ID, e você busca o resultado armazenado depois ou recebe um webhook quando ele estiver pronto. Consulte [Gerações assíncronas](https://docs.aivax.net/pt-br/docs/inference/batch/async-generations.md).

```json
{
  "input_audio": {
    "data": "<base64-audio>",
    "format": "mp3"
  },
  "language": "en",
  "async": true
}
```

<span id="pricing-limits-and-errors"></span>

## Preços e limites

O preço da transcrição varia por modelo; as tarifas atuais estão listadas no [Catálogo de Modelos](https://aivax.net/models#speech-to-text).

Solicitações independentes de transcrição de áudio são limitadas por minuto e, no plano Free, por hora; consulte [Limites de fala](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#speech). As solicitações de transcrição têm uma cota separada da geração de fala. Corrija áudio inválido ou inacessível antes de tentar novamente uma solicitação com falha.
