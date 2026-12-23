Source: https://docs.aivax.net/pt-br/docs/data-processing/extraction.html

# Extração

Use a Extração para transformar texto, imagens e PDFs em JSON formatado por um esquema que você define. Ela é adequada para faturas, recibos, formulários, contratos e outros documentos em que sua aplicação precisa dos mesmos campos de cada documento, como um número, um nome de empresa, um total ou uma lista de itens.

Antes de chamar este endpoint, [crie uma chave de API](https://docs.aivax.net/pt-br/docs/authentication.md) e certifique-se de que a conta tenha saldo positivo.

## Extração, Fetch ou Descrições de Mídia

Esses três serviços leem documentos, mas retornam coisas diferentes:

| | Extração | [Fetch e OCR](https://docs.aivax.net/pt-br/docs/web-foundation/fetch-and-ocr.md) | [Descrições de Mídia](https://docs.aivax.net/pt-br/docs/data-processing/media-descriptions.md) |
| --- | --- | --- | --- |
| Objetivo principal | Encontrar campos específicos em cada documento e retorná-los como JSON. | Recuperar o texto legível de páginas web e documentos, usando OCR quando necessário. | Interpretar mídia com IA e retornar uma descrição de texto orientada pelas suas instruções. |
| Entrada | Conteúdo de texto, JPEG, PNG, TIFF e PDF. | Páginas web e muitos formatos de documento, incluindo arquivos do Office, planilhas e e-books. | Imagens, PDFs, áudio e vídeo. |
| Saída | Um objeto JSON por documento, formatado pelo seu esquema. | Texto extraído, além de JSON opcional convertido a partir desse texto. | Texto gerado. |
| Cobrança | Apenas tokens de entrada. | Unidades de processamento com cotas diárias do plano; a conversão para JSON é cobrada separadamente. | Custos de uso de IA para entrada e saída. |

Escolha a Extração quando você já sabe quais campos precisa e quer que eles sejam lidos diretamente do documento. Escolha o Fetch quando precisa do texto completo do documento, por exemplo, para indexar ou ler uma página web. Escolha as Descrições de Mídia quando precisa de uma explicação do conteúdo visual ou audiovisual, como um gráfico, uma foto ou um vídeo, em vez de campos específicos.

Para um padrão de solicitação que evita que um documento com falha custe o restante, consulte [extrair dados estruturados de um PDF, um documento por solicitação](https://aivax.net/blog/extract-structured-data-from-pdf-llm-api-what-a-failed-batch-costs/).

## Endpoint

<div class="request-item post">
    <span>POST</span>
    <span>/api/v1/generations/extract</span>
</div>

## Monte a solicitação

| Propriedade | Tipo | Obrigatória | Descrição |
| --- | --- | --- | --- |
| `responseSchema` | Objeto JSON Schema | Sim | Esquema de objeto cujas `properties` descrevem os campos a extrair. Deve ter pelo menos uma propriedade. |
| `documents` | Array de partes de conteúdo | Sim | Um ou mais documentos como partes de conteúdo compatíveis com OpenAI: `text`, `image_url` ou `file`. |
| `instructions` | String | Não | Orientação que se aplica a cada documento, como qual parte conta como fornecedor. |

Cada propriedade em `responseSchema` é um campo a encontrar. Sua `description` é o critério de busca, então escreva-a como uma definição curta e específica, como "valor total devido" em vez de "total". Objetos aninhados e arrays de objetos são suportados. `$ref` e `$defs` não são; inclua cada definição em linha.

Imagens e arquivos aceitam URLs de dados base64 ou URLs públicas HTTP(S):

- Os formatos suportados são JPEG, PNG, TIFF e PDF, incluindo PDFs de várias páginas.
- O recurso deve ser acessível sem login.
- Outros tipos de conteúdo, como áudio ou vídeo, retornam `400 Bad Request`.

A solicitação a seguir extrai campos de fatura de um documento de texto e de um PDF:

```json
{
  "instructions": "Only consider the issuing company as the vendor.",
  "responseSchema": {
    "type": "object",
    "properties": {
      "invoice_number": { "type": "string", "description": "invoice number" },
      "vendor": { "type": "string", "description": "company that issued the invoice" },
      "total": { "type": "number", "description": "total amount due" },
      "line_items": {
        "type": "array",
        "items": {
          "type": "object",
          "properties": {
            "product": { "type": "string", "description": "product name" },
            "quantity": { "type": "integer", "description": "number of units" }
          }
        }
      }
    }
  },
  "documents": [
    {
      "type": "text",
      "text": "Invoice 1042 from Acme Corp. 2 x Widget at $10.00. Total: 20.00 USD."
    },
    {
      "type": "file",
      "file": {
        "filename": "invoice.pdf",
        "file_data": "https://example.com/invoice.pdf"
      }
    }
  ]
}
```

## Leia a resposta

`data` contém um objeto por documento, na mesma ordem que `documents`. Cada objeto usa os nomes de propriedade do seu esquema. Um campo que não é encontrado é `null`, e um array sem correspondências fica vazio.

```json
{
  "message": null,
  "data": [
    {
      "invoice_number": "1042",
      "vendor": "Acme Corp",
      "total": 20,
      "line_items": [
        { "product": "Widget", "quantity": 2 }
      ]
    }
  ]
}
```

Os documentos são processados de forma independente. Se algum documento falhar, toda a solicitação retorna um erro em vez de resultados parciais. Documentos que terminaram antes da falha ainda são cobrados e contam para sua cota, então corrija ou remova o documento com falha antes de tentar novamente.

Os valores extraídos são gerados pelo modelo. Verifique valores consequenciais, como quantias e identificadores, em relação ao documento original.

## Geração assíncrona

Adicione `"async": true` para enfileirar a extração. A API responde com HTTP `202` e um ID, e você busca o resultado armazenado depois ou recebe um webhook quando ele estiver pronto. Consulte [Gerações assíncronas](https://docs.aivax.net/pt-br/docs/inference/batch/async-generations.md).

```json
{
  "schema": {
    "type": "object",
    "properties": {
      "total": { "type": "number", "description": "invoice total" }
    }
  },
  "documents": [
    { "type": "text", "text": "Invoice 1042 from Acme Corp. Total: 20.00 USD." }
  ],
  "async": true
}
```

## Preços e limites

Consulte [Preços da Extração](https://docs.aivax.net/pt-br/docs/pricing/product-pricing.md#extraction).

Downloads de arquivos remotos são limitados a **5 MB por arquivo** em todos os planos. A Extração e o [Resumo](https://docs.aivax.net/pt-br/docs/data-processing/summarization.md) compartilham as mesmas cotas de documentos; consulte [Limites de processamento de dados](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#data-processing).

A cota conta cada item no array `documents` da solicitação, não cada solicitação HTTP. Uma solicitação que exceda qualquer janela ativa retorna `429 Too Many Requests`.

A referência de API incorporada contém os detalhes de solicitação, resposta, autenticação e erro mantidos pelo servidor:

[API endpoint reference](https://inference.aivax.net/apidocs?embed=iframe&embed-endpoint=Extract%20data%20from%20documents)
