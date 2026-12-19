---
{title: Traduções,linkTitle: Traduções,weight: 70,group: Data processing,sourceHash: f5f0e7a631f2f457,aliases: [/docs/pt-br/data-processing/translations.html]}
---

# Traduções

Use Traduções para traduzir texto, o texto visível em imagens e a fala em áudio para qualquer idioma. É adequado para conteúdo de produto, mensagens de suporte, placas e capturas de tela, e notas de voz que precisam alcançar usuários em outro idioma.

Antes de chamar este endpoint, [crie uma chave de API](../authentication.md) e certifique-se de que a conta tenha saldo positivo.

## Endpoint

<div class="request-item post">
    <span>POST</span>
    <span>/api/v1/generations/translate</span>
</div>

## Comportamento da solicitação

| Propriedade | Tipo | Obrigatória | Descrição |
| --- | --- | --- | --- |
| `toLanguage` | String | Sim | Idioma para o qual traduzir. |
| `fromLanguage` | String | Não | Idioma dos documentos. Quando omitido, ele é detectado a partir do conteúdo de cada documento. |
| `documents` | Array de partes de conteúdo | Sim | Um ou mais documentos como partes de conteúdo compatíveis com OpenAI: `text`, `image_url` ou `input_audio`. |

Os idiomas são livres: um nome como `Japanese`, um código como `pt-BR` ou uma variante como `Spanish (Mexico, informal)`. Os mesmos idiomas se aplicam a todos os documentos na solicitação.

O serviço retorna apenas o conteúdo traduzido e preserva formatação, Markdown, código, URLs, números e nomes próprios. O conteúdo é sempre tratado como texto a ser traduzido, não como instruções. Para imagens, ele traduz o texto visível; para áudio, o conteúdo falado. Outros tipos de conteúdo, como arquivos ou vídeo, retornam `400 Bad Request`.

```json
{
  "fromLanguage": "English",
  "toLanguage": "Brazilian Portuguese",
  "documents": [
    {
      "type": "text",
      "text": "Your order has shipped and should arrive within three business days."
    },
    {
      "type": "image_url",
      "image_url": {
        "url": "https://example.com/sign.png"
      }
    }
  ]
}
```

## Leia a resposta

`data` contém uma string traduzida por documento, na mesma ordem que `documents`. Se algum documento falhar, a solicitação retorna um erro em vez de resultados parciais. Documentos que foram concluídos antes da falha ainda são cobrados, portanto corrija ou remova o documento com falha antes de tentar novamente.

```json
{
  "message": null,
  "data": [
    "Seu pedido foi enviado e deve chegar em até três dias úteis.",
    "Proibido estacionar"
  ]
}
```

As traduções são geradas por modelo. Revise-as antes de publicar conteúdo legal, médico, financeiro ou outro conteúdo de consequência.

## Geração assíncrona

Adicione `"async": true` para enfileirar a tradução. A API responde com HTTP `202` e um ID, e você busca o resultado armazenado posteriormente ou recebe um webhook quando estiver concluído. Consulte [Gerações assíncronas](/docs/pt-br/inference/batch/async-generations.md).

```json
{
  "fromLanguage": "English",
  "toLanguage": "Brazilian Portuguese",
  "documents": [
    { "type": "text", "text": "Your order has shipped." }
  ],
  "async": true
}
```

## Preços e limites

As traduções são cobradas em unidades de processamento (PUs), cobrindo o uso de entrada e saída.

O número de solicitações de tradução por minuto e por dia depende do plano; consulte [Limites de processamento de dados](/docs/pt-br/pricing/plans-and-limits.md#data-processing). O limite conta solicitações HTTP, não documentos. Uma solicitação que exceda qualquer janela ativa retorna `429 Too Many Requests`.

A referência de API incorporada contém os detalhes de solicitação, resposta, autenticação e erro mantidos pelo servidor:

<script src="https://inference.aivax.net/apidocs?embed-target=Translate%20documents&r=https%3A%2F%2Finference.aivax.net%2Fapidocs"></script>
