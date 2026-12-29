Source: https://docs.aivax.net/pt-br/docs/data-processing/media-descriptions.html

# Descrições de Mídia

Use Descrições de Mídia quando um aplicativo precisa de informações estruturadas de conteúdo de áudio, imagens, vídeo ou PDF. Usos típicos incluem preparar mídia para busca, revisão de moderação, fluxos de trabalho de acessibilidade e automação subsequente.

Escolha a API mais especializada quando a tarefa se limita a um único meio, como [Transcrições de Áudio](https://docs.aivax.net/pt-br/docs/generations/audio-transcriptions.md) para conversão de fala em texto.

## Descrições de Mídia, Extração ou Busca

- **Descrições de Mídia** interpreta imagens, PDFs, áudio e vídeo e retorna texto gerado orientado pelas suas instruções. Use para explicar um gráfico, descrever uma foto ou responder a uma pergunta sobre um vídeo.
- **[Extração](https://docs.aivax.net/pt-br/docs/data-processing/extraction.md)** lê texto, imagens e PDFs e retorna os campos definidos pelo seu esquema JSON, um objeto por documento. Use quando você precisa dos mesmos campos, como totais ou identificadores, de cada documento. [Resumo](https://docs.aivax.net/pt-br/docs/data-processing/summarization.md) é seu equivalente para resumos curtos.
- **[Busca e OCR](https://docs.aivax.net/pt-br/docs/web-foundation/fetch-and-ocr.md)** retorna o texto legível de páginas web e documentos. Use quando você precisa do texto completo, por exemplo para indexá-lo.

## Descreva mídia ou raciocine sobre ela diretamente

Existem duas maneiras de extrair informações de mídia, e elas atendem a necessidades diferentes:

- **Descreva a mídia, depois decida** — use este endpoint quando você precisa de um artefato de texto reutilizável: uma descrição armazenada para busca, um registro semelhante a uma transcrição para auditoria, ou texto de entrada para uma etapa posterior do fluxo de trabalho que é executada de forma independente.
- **Inferência multimodal em uma única solicitação** — envie a mídia diretamente para um modelo de chat que suporte o tipo de entrada quando o modelo deve raciocinar sobre ela imediatamente e nenhum artefato intermediário é necessário. Consulte [Inferência](https://docs.aivax.net/pt-br/docs/inference/chat-completions/concepts.md).

Prefira Descrições de Mídia quando a orientação de extração é estável e o resultado alimenta vários consumidores. Prefira inferência multimodal direta quando a pergunta sobre a mídia muda a cada solicitação.

## Descreva mídia

Forneça mídia à qual a AIVAX possa acessar e use orientações que foquem a extração nas informações de que seu fluxo de trabalho precisa. A instrução opcional `extractionGuidance` restringe a saída — "identifique o assunto principal e o texto visível" para uma imagem, "resuma a sequência de eventos" para um vídeo — portanto, escreva-a como a pergunta que seu fluxo de trabalho precisa que seja respondida.

Os resultados retornam na ordem de entrada. URLs de arquivos remotos são baixadas antes do processamento, dentro de um limite de tamanho (consulte [Preços, limites e erros](#pricing-limits-and-errors)).

## Escolha os mecanismos

O objeto opcional `options` seleciona o mecanismo que resolve cada tipo de conteúdo. Mecanismos omitidos usam `InferenceLow`.

```json
{
    "options": {
        "imageEngine": "InferenceHigh",
        "audioEngine": "Stt",
        "videoEngine": "InferenceLow",
        "fileEngine": "Ocr"
    },
    "input": [ ... ]
}
```

| Campo | Valores aceitos |
| --- | --- |
| `imageEngine` | `InferenceLow`, `InferenceHigh`, `Ocr` |
| `audioEngine` | `InferenceLow`, `InferenceHigh`, `Stt` |
| `videoEngine` | `InferenceLow`, `InferenceHigh` |
| `fileEngine` | `InferenceLow`, `InferenceHigh`, `Ocr` |

- `InferenceLow` descreve o conteúdo com um modelo multimodal menor, mais rápido e mais barato.
- `InferenceHigh` usa um modelo multimodal maior, mais preciso e mais caro. Use-o quando pequenos detalhes importam.
- `Ocr` extrai o texto de imagens e arquivos. Com `fileEngine: "Ocr"`, qualquer documento suportado é convertido, não apenas PDFs.
- `Stt` transcreve a fala em áudio com um modelo de conversão de fala em texto.

Mecanismos de inferência retornam uma descrição estruturada cuja forma depende do tipo de conteúdo. `Ocr` e `Stt` retornam `{ "textContent": "..." }` e ignoram `extractionGuidance`. Os mecanismos correspondem aos de [Pré-processamento multimodal](https://docs.aivax.net/pt-br/docs/inference/chat-completions/multimodal-pre-processing.md).

A propriedade `preset` está obsoleta. Ela não pode ser combinada com `options`; uma solicitação que envia ambos é rejeitada com `400`.

A mídia remota deve ser acessível sem login. Evite enviar credenciais, dados pessoais ou outro conteúdo que não deve aparecer em uma descrição gerada.

A referência incorporada é a fonte da verdade para formas de mídia aceitas, opções de solicitação e campos de resposta.

[API endpoint reference](https://inference.aivax.net/apidocs?embed=iframe&embed-endpoint=Describe%20media)

<span id="pricing-limits-and-errors"></span>

## Preços e limites

Consulte [Preços de descrições de mídia](https://docs.aivax.net/pt-br/docs/pricing/product-pricing.md#media-descriptions).

Downloads remotos para entradas `file` estão sujeitos a um limite por arquivo em todos os planos; consulte [Limites de processamento de dados](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#data-processing). O `preset: "high"` obsoleto ignora esta etapa de download.

Consulte [Limites de processamento de dados](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#data-processing) para taxas de solicitação por plano.

Corrija mídia inacessível ou conteúdo inválido antes de tentar novamente.
