Source: https://docs.aivax.net/pt-br/docs/generations/audio-transcriptions.html

# Conversão de Fala para Texto (STT)

Use Transcrições de Áudio para converter fala gravada em texto para busca, revisão, legendas ou automação subsequente. Usos típicos incluem transcrever reuniões e entrevistas, legendar vídeos gravados, tornar notas de voz pesquisáveis e alimentar entradas faladas em pipelines de classificação ou RAG.

Autentique as solicitações com uma chave de API AIVAX. Consulte [Autenticação](https://docs.aivax.net/pt-br/docs/authentication.md) para orientações sobre autorização.

## Escolha um modelo de transcrição

Consulte os modelos de transcrição disponíveis para a conta autenticada antes de selecionar um. A disponibilidade pode variar conforme a configuração da conta, portanto não codifique um catálogo fixo em sua aplicação.

[API endpoint reference](https://inference.aivax.net/apidocs?embed=iframe&embed-endpoint=Get%20Audio%20Transcription%20Models)

## Transcreva o áudio

Envie o áudio em base64 com seu formato (`wav`, `mp3`, `m4a`, `flac`, `ogg`, `webm` ou `aac`). O áudio decodificado está sujeito ao limite de tamanho em [Preços, limites e erros](#pricing-limits-and-errors). A cobrança segue a duração da mídia.

Forneça a dica opcional de `language` quando o idioma falado for conhecido. Ela orienta o reconhecimento para esse idioma e ajuda com fala acentuada e vocabulário de domínio; omita-a quando o idioma realmente variar dentro de um único arquivo e deixe a detecção lidar com isso.

Revise o texto retornado antes de usá-lo em ações visíveis ao usuário ou irreversíveis. O endpoint retorna o texto da transcrição sem rótulos de falantes.

A referência incorporada é a fonte da verdade para os formatos de solicitação aceitos, opções e campos de resposta.

[API endpoint reference](https://inference.aivax.net/apidocs?embed=iframe&embed-endpoint=Transcribe%20audio)

## Após a transcrição

Uma transcrição geralmente é o início de um pipeline, não o fim. Indexe-a em uma [coleção RAG](https://docs.aivax.net/pt-br/docs/rag/collections.md) para tornar gravações pesquisáveis, execute-a por meio de [Lote](https://docs.aivax.net/pt-br/docs/inference/batch/workflows.md) quando houver muitos arquivos, ou envie-a para [Classificação de texto](https://docs.aivax.net/pt-br/docs/data-processing/classification.md) para rotular conversas em escala. Para conversa ao vivo em vez de áudio gravado, use [Sessões de Voz](https://docs.aivax.net/pt-br/docs/inference/voice-session.md).

## Geração assíncrona

Adicione `"async": true` para enfileirar a transcrição, o que é útil para gravações longas. A API responde com HTTP `202` e um ID, e você busca o resultado armazenado posteriormente ou recebe um webhook quando estiver concluído. Consulte [Gerações assíncronas](https://docs.aivax.net/pt-br/docs/inference/batch/async-generations.md).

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

Solicitações independentes de transcrição de áudio são limitadas por minuto e, por hora, no plano Free; consulte [Limites de fala](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#speech). Solicitações de transcrição têm uma cota separada da geração de fala, com os mesmos valores. O áudio decodificado é limitado a 75 MB por solicitação. Corrija áudio inválido ou inacessível antes de tentar novamente uma solicitação com falha.
