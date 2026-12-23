---
{title: Classificação de Texto,linkTitle: Classificação de Texto,weight: 30,group: Data processing,aliases: [/docs/pt-br/generations/classification.html,/docs/pt-br/rag/classification.html,/docs/pt-br/data-processing/classification.html],sourceHash: e4f3464d5c48528a}
---

# Classificação de Texto

Use a classificação de texto para classificar um conjunto fixo de rótulos para um ou mais documentos sem treinar um classificador personalizado. Ela se encaixa em tarefas como marcação, triagem ou roteamento de solicitações, onde as categorias são conhecidas de antemão e você precisa de uma classificação por similaridade em vez de uma resposta gerada.

A AIVAX incorpora cada documento e rótulo com o modelo de incorporação padrão e compara seus vetores usando similaridade de cosseno. Para cada documento, ela retorna cada rótulo ordenado do mais similar ao menos similar.

Antes de chamar este endpoint, [crie uma chave de API](../authentication.md) e certifique-se de que a conta tenha um saldo positivo.

## Endpoint

<div class="request-item post">
    <span>POST</span>
    <span>/api/v1/generations/classify</span>
</div>

## Comportamento da solicitação

| Propriedade | Tipo | Obrigatória | Descrição |
| --- | --- | --- | --- |
| `documents` | `string[]` | Sim | Um ou mais documentos não vazios para classificar. Os resultados preservam esta ordem e o índice baseado em zero de cada documento. |
| `labels` | `string[]` | Sim | Um ou mais rótulos não vazios. Cada rótulo é pontuado para cada documento. |

Cada documento e rótulo deve conter pelo menos um caractere não espaço. Uma única entrada em branco invalida toda a solicitação.

O endpoint usa o modelo de incorporação padrão e não aceita um parâmetro de modelo, limite de pontuação ou limite de resultados.

A seguinte solicitação classifica três documentos, um deles em alemão, em relação a três rótulos:

```json
{
  "documents": [
    "Compare the total cost of two loans for a principal of $10,000 over 5 years at different annual rates",
    "Erklären Sie die Unterschiede zwischen Merge-Sort und Quicksort-Algorithmen in Bezug auf Zeitkomplexität, Platzkomplexität und Leistung in der Praxis.",
    "Write a poem about the beauty of nature and its healing power on the human soul"
  ],
  "labels": [
    "Creative writing",
    "Complex problem",
    "Simple task"
  ]
}
```

## Leia a resposta

`results` contém um item para cada documento de entrada. Cada array `scores` contém cada rótulo fornecido, ordenado por similaridade de cosseno decrescente. O exemplo abaixo é abreviado para o primeiro documento:

```json
{
  "results": [
    {
      "index": 0,
      "document": "Compare the total cost of two loans for a principal of $10,000 over 5 years at different annual rates",
      "scores": [
        {
          "label": "Complex problem",
          "score": 0.98828
        },
        {
          "label": "Simple task",
          "score": 0.45272
        },
        {
          "label": "Creative writing",
          "score": 0.06823
        }
      ]
    }
  ]
}
```

Uma pontuação mede a similaridade de vetores, não uma probabilidade. Compare as pontuações dentro da mesma solicitação em vez de interpretar um valor como uma confiança percentual.

## Geração assíncrona

Adicione `"async": true` para colocar a classificação na fila. A API responde com HTTP `202` e um ID, e você busca o resultado armazenado posteriormente ou recebe um webhook quando estiver concluído. Consulte [Gerações assíncronas](/docs/pt-br/inference/batch/async-generations.md).

```json
{
  "documents": ["Write a poem about the beauty of nature"],
  "labels": ["Creative writing", "Complex problem", "Simple task"],
  "async": true
}
```

## Preços e limites

Consulte [Preços de classificação de texto](/docs/pt-br/pricing/product-pricing.md#text-classification).

O número de documentos classificados por minuto e por dia depende do plano; consulte [Limites de processamento de dados](../pricing/plans-and-limits.md#data-processing). A cota conta cada item no array `documents` da solicitação, não cada solicitação HTTP. Uma solicitação que exceda qualquer janela ativa retorna `429 Too Many Requests`.

A referência da API incorporada contém os detalhes de solicitação, resposta, autenticação e erro mantidos pelo servidor:

<script src="https://inference.aivax.net/apidocs?embed-target=Classify%20documents&r=https%3A%2F%2Finference.aivax.net%2Fapidocs"></script>
