Source: https://docs.aivax.net/pt-br/docs/inference/chat-completions/multimodal-pre-processing.html

# Pré-processamento multimodal

Use `multimodal_resolver` quando o modelo principal deve receber uma descrição textual da mídia em vez do objeto de mídia original. Isso é útil para modelos focados em texto ou quando você deseja que a AIVAX normalize os arquivos antes da inferência principal. O objeto escolhe um mecanismo (engine) para cada tipo de conteúdo; os tipos omitidos ou `null` são enviados ao modelo principal inalterados.

Neste exemplo, `fileEngine` converte o PDF em texto antes que o modelo apenas de texto o receba.

```json
{
    "model": "@deepseek/deepseek-v4.1-flash",
    "messages": [
        {
            "role": "user",
            "content": [
                {
                    "type": "text",
                    "text": "Descreva este arquivo brevemente."
                },
                {
                    "type": "file",
                    "file": {
                        "filename": "document.pdf",
                        "file_data": "data:application/pdf;base64,<CONTEÚDO_BASE64_DO_PDF>"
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

| Campo | Mecanismos aceitos |
| --- | --- |
| `imageEngine` | `InferenceLow`, `InferenceHigh`, `Ocr` |
| `audioEngine` | `InferenceLow`, `InferenceHigh`, `Stt` |
| `videoEngine` | `InferenceLow`, `InferenceHigh` |
| `fileEngine` | `InferenceLow`, `InferenceHigh`, `Ocr` |

`Inference` é um alias de `InferenceLow`. Os mecanismos funcionam da seguinte forma:

- `InferenceLow` descreve o conteúdo com um modelo multimodal menor.
- `InferenceHigh` descreve o conteúdo com um modelo multimodal maior.
- `Ocr` extrai texto de imagens e arquivos usando o mesmo serviço de extração do [Buscar e OCR](https://docs.aivax.net/pt-br/docs/web-foundation/fetch-and-ocr.md). Aceita dados URI base64 e URLs públicos.
- `Stt` transcreve a fala no áudio com o modelo padrão de fala para texto. Não descreve música ou sons ambientes.

Com `InferenceLow` ou `InferenceHigh`, `fileEngine` envia PDFs para o modelo multimodal e converte outros tipos de arquivo com OCR. Com `Ocr`, todo arquivo, incluindo PDFs, é convertido com OCR.

Veja [Cache](https://docs.aivax.net/pt-br/docs/inference/chat-completions/caching.md) para reutilização de mídia processada.

Para detalhes de cobrança, veja [Descrições de mídia na Precificação do Produto](https://docs.aivax.net/pt-br/docs/pricing/product-pricing.md#media-descriptions).

## Escolher um mecanismo

| Conteúdo | Mecanismo | Quando |
| --- | --- | --- |
| Documentos digitalizados, capturas de tela de texto, formulários | `Ocr` | O texto é mais importante do que o layout ou o conteúdo visual. |
| Fotos, gráficos, diagramas | `InferenceLow` ou `InferenceHigh` | O modelo precisa entender o que a imagem mostra. Se `InferenceLow` perder detalhes que você precisa, tente `InferenceHigh`. |
| Chamadas, notas de voz, reuniões | `Stt` | As palavras faladas são o que importa. |
| Áudio onde tom, música ou sons são importantes | `InferenceLow` ou `InferenceHigh` | Uma transcrição perderia as informações. |
| Vídeo | `InferenceLow` ou `InferenceHigh` | Apenas descrições multimodais estão disponíveis. |

O modelo principal recebe apenas o texto resultante, portanto, não pode responder a perguntas sobre detalhes que a descrição omitiu. Se os usuários fizerem perguntas de acompanhamento sobre a mesma mídia, um modelo que aceita a mídia diretamente geralmente fornece melhores respostas. Para definir os mecanismos para todas as solicitações, configure-os em um [AI Gateway](https://docs.aivax.net/pt-br/docs/inference/ai-gateways/concepts.md#multimodal-pre-processing) como `multimodalResolverParameters`.

## `multimodal_preprocess` obsoleto

As flags `multimodal_preprocess` continuam sendo aceitas por compatibilidade, mas estão obsoletas. Use `multimodal_resolver` em vez disso; quando ambas forem enviadas, `multimodal_resolver` será usado. As flags mapeiam para os novos mecanismos da seguinte forma:

| Flag legada | Equivalente |
| --- | --- |
| `Image` | `imageEngine: "InferenceLow"` |
| `Audio` | `audioEngine: "InferenceLow"` |
| `Video` | `videoEngine: "InferenceLow"` |
| `File` | `fileEngine: "InferenceLow"` |
| `OtherFiles` | `fileEngine: "Ocr"` |
| `All` | Todos os acima, com `fileEngine: "InferenceLow"` |

Como um único mecanismo agora cobre todos os tipos de arquivo, `OtherFiles` sozinho também converte PDFs com OCR, e `File` sozinho também converte arquivos não-PDF com OCR.
