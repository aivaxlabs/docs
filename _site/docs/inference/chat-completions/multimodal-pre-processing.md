Source: https://docs.aivax.net/docs/inference/chat-completions/multimodal-pre-processing.html

# Multimodal pre-processing

Use `multimodal_resolver` when the main model should receive a textual description of media instead of the original media object. This is useful for text-first models or when you want AIVAX to normalize files before the main inference. The object chooses an engine for each content type; omitted or `null` types are sent to the main model unchanged.

In this example, `fileEngine` converts the PDF into text before the text-only model receives it.

```json
{
    "model": "@deepseek/deepseek-v4.1-flash",
    "messages": [
        {
            "role": "user",
            "content": [
                {
                    "type": "text",
                    "text": "Describe this file briefly."
                },
                {
                    "type": "file",
                    "file": {
                        "filename": "document.pdf",
                        "file_data": "data:application/pdf;base64,<BASE64_PDF_CONTENT>"
                    }
                }
            ]
        }
    ],
    "multimodal_resolver": {
        "imageEngine": "InferenceLow",
        "audioEngine": "Stt",
        "fileEngine": "InferenceHigh"
    }
}
```

| Field | Accepted engines |
| --- | --- |
| `imageEngine` | `InferenceLow`, `InferenceHigh`, `Ocr` |
| `audioEngine` | `InferenceLow`, `InferenceHigh`, `Stt` |
| `videoEngine` | `InferenceLow`, `InferenceHigh` |
| `fileEngine` | `InferenceLow`, `InferenceHigh`, `Ocr` |

`Inference` is an alias of `InferenceLow`. The engines work as follows:

- `InferenceLow` describes the content with a smaller multimodal model.
- `InferenceHigh` describes the content with a larger multimodal model.
- `Ocr` extracts text from images and files with the same extraction service as [Fetch and OCR](https://docs.aivax.net/docs/web-foundation/fetch-and-ocr.md). It accepts base64 data URIs and public URLs.
- `Stt` transcribes speech in the audio with the default speech-to-text model. It does not describe music or ambient sounds.

With `InferenceLow` or `InferenceHigh`, `fileEngine` sends PDFs to the multimodal model and converts other file types with OCR. With `Ocr`, every file, including PDFs, is converted with OCR.

Results are cached by content and the engine that processed it. See [Caching](https://docs.aivax.net/docs/inference/chat-completions/caching.md).

For billing details, see [Media descriptions in Product pricing](https://docs.aivax.net/docs/pricing/product-pricing.md#media-descriptions).

## Choose an engine

| Content | Engine | When |
| --- | --- | --- |
| Scanned documents, screenshots of text, forms | `Ocr` | The text matters more than the layout or the visual content. |
| Photos, charts, diagrams | `InferenceLow` or `InferenceHigh` | The model must understand what the image shows. If `InferenceLow` misses details you need, try `InferenceHigh`. |
| Calls, voice notes, meetings | `Stt` | The words spoken are what matters. |
| Audio where tone, music, or sounds matter | `InferenceLow` or `InferenceHigh` | A transcription would lose the information. |
| Video | `InferenceLow` or `InferenceHigh` | Only multimodal descriptions are available. |

The main model receives only the resulting text, so it cannot answer questions about details the description left out. If users ask follow-up questions about the same media, a model that accepts the media directly usually gives better answers. To set the engines for every request, configure them on an [AI Gateway](https://docs.aivax.net/docs/inference/ai-gateways/concepts.md#multimodal-pre-processing) as `multimodalResolverParameters`.

## Deprecated `multimodal_preprocess`

The `multimodal_preprocess` flags remain accepted for compatibility but are deprecated. Use `multimodal_resolver` instead; when both are sent, `multimodal_resolver` is used. The flags map to the new engines as follows:

| Legacy flag | Equivalent |
| --- | --- |
| `Image` | `imageEngine: "InferenceLow"` |
| `Audio` | `audioEngine: "InferenceLow"` |
| `Video` | `videoEngine: "InferenceLow"` |
| `File` | `fileEngine: "InferenceLow"` |
| `OtherFiles` | `fileEngine: "Ocr"` |
| `All` | All of the above, with `fileEngine: "InferenceLow"` |

Because one engine now covers every file type, `OtherFiles` alone also converts PDFs with OCR, and `File` alone also converts non-PDF files with OCR.
