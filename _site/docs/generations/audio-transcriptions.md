Source: https://docs.aivax.net/docs/generations/audio-transcriptions.html

# Speech-to-Text (STT)

Use Audio Transcriptions to convert recorded speech into text for search, review, captions, or downstream automation. Typical uses include transcribing meetings and interviews, captioning recorded videos, making voice notes searchable, and feeding spoken input into classification or RAG pipelines.

Authenticate requests with an AIVAX API key. See [Authentication](https://docs.aivax.net/docs/authentication.md) for authorization guidance.

## Choose a transcription model

Query the available transcription models for the authenticated account before selecting one. Availability can vary by account configuration, so do not hard-code a catalog in your application.

[API endpoint reference](https://inference.aivax.net/apidocs?embed=iframe&embed-endpoint=Get%20Audio%20Transcription%20Models)

## Transcribe audio

Send the audio as base64 with its format (`wav`, `mp3`, `m4a`, `flac`, `ogg`, `webm`, or `aac`). Decoded audio is subject to the size limit in [Pricing, limits, and errors](#pricing-limits-and-errors). Billing follows the media duration.

Provide the optional `language` hint when the spoken language is known. It steers recognition toward that language and helps with accented speech and domain vocabulary; omit it when the language genuinely varies within one file and let detection handle it.

Review the returned text before using it in user-visible or irreversible actions. The endpoint returns the transcript text without speaker labels.

The embedded reference is the source of truth for accepted request forms, options, and response fields.

[API endpoint reference](https://inference.aivax.net/apidocs?embed=iframe&embed-endpoint=Transcribe%20audio)

## After the transcript

A transcript is usually the start of a pipeline, not the end. Index it into a [RAG collection](https://docs.aivax.net/docs/rag/collections.md) to make recordings searchable, run it through [Batch](https://docs.aivax.net/docs/inference/batch/workflows.md) when there are many files, or feed it to [Text classification](https://docs.aivax.net/docs/data-processing/classification.md) to label conversations at scale. For live conversation instead of recorded audio, use [Voice Sessions](https://docs.aivax.net/docs/inference/voice-session.md).

## Async generation

Add `"async": true` to queue the transcription, which is useful for long recordings. The API answers with HTTP `202` and an ID, and you fetch the stored result later or receive a webhook when it is done. See [Async generations](https://docs.aivax.net/docs/inference/batch/async-generations.md).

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

## Pricing and limits

Transcription price varies by model; current tariffs are listed in the [Models catalog](https://aivax.net/models#speech-to-text).

Standalone audio-transcription requests are limited per minute, and per hour on Free; see [Speech limits](https://docs.aivax.net/docs/pricing/plans-and-limits.md#speech). Transcription requests have a quota separate from speech generation, with the same values. Decoded audio is limited to 75 MB per request. Correct invalid or inaccessible audio before retrying a failed request.
