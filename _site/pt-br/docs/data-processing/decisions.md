Source: https://docs.aivax.net/pt-br/docs/data-processing/decisions.html

# Decisões Semânticas

Decisões semânticas avaliam perguntas nomeadas em relação a um estado compartilhado e retornam respostas estruturadas em vez de uma explicação gerada. Use-as para rotear solicitações de suporte, selecionar uma categoria, verificar uma condição ou atribuir uma pontuação ordenada.

Uma solicitação fornece o modelo, as evidências em `state` e um objeto `questions`. Cada pergunta tem um ID que você escolhe; a resposta usa o mesmo ID em `answers`. Você pode fazer diferentes tipos de perguntas em uma única solicitação sem fazer chamadas de API separadas.

Para avaliar uma conversa de chat, envie-a em `input` como um array de mensagens no estilo OpenAI em vez de `state`. Use um dos dois campos, nunca ambos. Consulte [Avaliar uma conversa](#evaluate-a-conversation).

Use [respostas estruturadas](https://docs.aivax.net/pt-br/docs/inference/structured-responses/concepts.md) quando precisar de um objeto gerado maior ou de uma explicação por escrito. Para similaridade baseada em embeddings entre documentos e rótulos, consulte [Classificação de texto](https://docs.aivax.net/pt-br/docs/data-processing/classification.md).

## Escolher um modelo

Os modelos de decisão disponíveis, com seus aliases, tipos de perguntas suportados, contexto e preços, estão listados no [Catálogo de modelos](https://aivax.net/models#decisions).

Para uma solicitação que nomeia um modelo específico, a resposta retorna seu nome canônico em `model`. Você também pode enviar um alias de modelo, como `@typesafe/jev:latest`. Um alias pode mudar para uma versão mais nova quando uma é lançada, então fixe o nome canônico quando precisar de uma versão estável.

Limites e interpretação de pontuação diferem entre modelos, então valide um modelo em exemplos representativos antes de mudar o tráfego de produção. Para uma comparação rotulada de 40 tickets de quatro modelos de decisão, incluindo como a ordem das opções alterou algumas respostas, consulte [Gemini Decision 1 vs Jev vs OpenAI Decisions](https://aivax.net/blog/gemini-decision-1-vs-jev-vs-openai-decisions/).

Uma chave de API autenticada e um saldo positivo na conta são necessários, incluindo ao selecionar um modelo com preço base de token zero. Consulte [Autenticação](https://docs.aivax.net/pt-br/docs/authentication.md), [Preços](https://docs.aivax.net/pt-br/docs/pricing/product-pricing.md) e [Planos e limites](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md).

### Descobrir modelos programaticamente

`GET /api/v1/information/decisions-models.json` lista modelos de decisão sem autenticação, incluindo `@aivax/auto` e `@aivax/auto-lite` por padrão. Adicione `?includeRouters=false` para listar apenas modelos com preços base de token fixos. O array `data` da resposta contém:

- `name`: o identificador canônico a ser usado em uma solicitação de decisão.
- `aliases`: outros identificadores aceitos para esse modelo.
- `contextLength`: o contexto anunciado em tokens, ou `null` quando não especificado.
- `maxImages`: o número de imagens aceitas por solicitação, ou `0` para modelos somente de texto.
- `releaseDate`: a data de lançamento no catálogo em `yyyy-MM-dd`.
- `capabilities`: tipos de perguntas que o modelo responde (`noul`, `choice`, `score`, `box`, `extraction`) e mídias que ele aceita (`imageinput`, `audioinput`, `videoinput`, `fileinput`).
- `extractionTypes`: os tipos exatos de extração suportados pelo modelo, quando aplicável: `extract_text`, `multi_extract_text`, `extract_number`, `extract_date` ou `extract_estimate`.
- `inputPricePerMillionTokens` e `outputPricePerMillionTokens`: preços base de token antes dos ajustes de conta e plano, ou `null` para roteamento automático. Consulte [Uso e custo](#usage-and-cost).

Use essa listagem para preencher seletores de modelo em vez de manter um catálogo separado codificado manualmente. Limites específicos de opções e perguntas por modelo são descritos em [Limites específicos do modelo](#model-specific-limits).

## Seleção automática de modelo

Envie `@aivax/auto-lite` para preferir o menor preço de entrada, ou `@aivax/auto` para roteamento automático padrão. Ambos consideram apenas modelos disponíveis compatíveis com sua entrada. Por exemplo, quando você inclui um vídeo, o roteador considera apenas modelos que aceitam vídeo.

Com `@aivax/auto` ou `@aivax/auto-lite`, outro modelo compatível pode processar uma entrada que um modelo rejeita. Um modelo que rejeita a entrada por ser muito grande ou não processável não encerra a solicitação: o roteador tenta o próximo modelo compatível, e um modelo posterior ainda pode ter sucesso após uma falha temporária anterior. Se todos os modelos que o roteador tenta rejeitarem a entrada dessa forma e o prazo de roteamento não tiver expirado, a API retorna `400` com a mensagem do último provedor. Se nenhum modelo tentado tiver sucesso e pelo menos um tiver falhado temporariamente ou o roteamento tiver ficado sem tempo, a API retorna `503` mesmo quando outros modelos rejeitaram a entrada, então o roteamento automático nem sempre termina em `400`. Verifique os [limites específicos do modelo](#model-specific-limits) antes de reenviar. Nomear um modelo específico desativa o fallback automático, exceto quando seu provedor relata que o endpoint do modelo está indisponível (HTTP 404): a solicitação é então roteada para outro modelo compatível, e o preço segue o modelo que responde.

O campo `model` da resposta identifica o roteador ou modelo específico que você solicitou. O preço segue o modelo que responde.

## Escrever as perguntas

| Tipo | Formato de `criteria` | Use para |
| --- | --- | --- |
| `choice` | Objeto que mapeia IDs de escolha para descrições | Selecionar um destino ou categoria |
| `noul` | Objeto com descrições não vazias de `false` e `true` | Avaliar uma condição booleana |
| `score` | Array ordenado de descrições de níveis | Avaliar uma condição graduada |
| `box` | Sem `criteria` | Localizar um objeto em uma imagem e retornar coordenadas normalizadas |
| `extract_text`, `multi_extract_text`, `extract_number`, `extract_date`, `extract_estimate` | Objeto opcional; `min` e `max` para `extract_estimate` | Extrair um valor ou valores do estado fornecido |

Toda pergunta `choice`, `noul` e `score` exige `instructions` não vazias. Perguntas `box` também exigem `instructions` não vazias, mas não use `criteria`. Perguntas de extração podem omitir `instructions` e `criteria`; quando fornecidos, `criteria` deve ser um objeto. Use `min` e `max` no objeto de critérios para limitar um resultado de `extract_estimate`.

Use descrições que distingam as opções, não apenas IDs opacos. Por exemplo, `"billing": "Charges, payments, and refunds"` fornece mais evidências do que `"billing": "B"`. Para `noul`, ambos os critérios são obrigatórios. Descreva o que conta como falso com o mesmo cuidado que o que conta como verdadeiro, especialmente quando o estado pode omitir as informações relevantes. Para `score`, mantenha a ordem dos níveis consistente entre solicitações.

## Avaliar uma solicitação de suporte

Envie o seguinte corpo JSON para `POST /api/v1/generations/decisions`. O estado pode ser texto, um objeto ou um array.

```json
{
  "model": "@typesafe/jev-1.14",
  "state": {
    "message": "I was charged twice. Please return the extra payment."
  },
  "questions": {
    "department": {
      "type": "choice",
      "instructions": "Which team should handle this request?",
      "criteria": {
        "billing": "Charges, payments, and refunds",
        "technical": "Software errors and service outages",
        "sales": "Plans, pricing, and purchases"
      }
    },
    "refund_requested": {
      "type": "noul",
      "instructions": "Does the customer explicitly ask for money back?",
      "criteria": {
        "false": "The customer does not ask for money to be returned",
        "true": "The customer asks for a refund or return of a payment"
      }
    },
    "urgency": {
      "type": "score",
      "instructions": "How urgent is the request based on the stated deadline?",
      "criteria": [
        "No deadline stated",
        "A deadline is stated, but it is not today",
        "The customer explicitly needs resolution today"
      ]
    }
  }
}
```

Dicas para respostas confiáveis:

- Mantenha apenas evidências relevantes no estado.
- Escreva instruções que expliquem a decisão, não instruções que peçam uma cadeia de raciocínio ou texto adicional.
- Evite descrições de escolha sobrepostas, a menos que essa ambiguidade seja intencional.

Para uma solicitação de triagem executada sem alterações no Jev, GPT-6 Luna Decisions e Gemini Decision 1, com código de roteamento e custo medido, consulte [Exemplo da API Jev e OpenAI Decisions: triagem de um ticket de suporte](https://aivax.net/blog/support-triage-typed-decisions/).

### Avaliar uma conversa

Use `input` quando a evidência for um chat entre um cliente e um agente, uma transcrição de bot ou qualquer conversa que você já armazene no formato de mensagens de [chat completions](https://docs.aivax.net/pt-br/docs/inference/chat-completions/concepts.md). Envie `input` em vez de `state`; uma solicitação com ambos retorna `400`.

```json
{
  "model": "@typesafe/jev-1.14",
  "input": [
    { "role": "user", "content": "My order arrived damaged." },
    { "role": "assistant", "content": "Sorry about that. Do you want a refund or a replacement?" },
    { "role": "user", "content": "A replacement, please. I need it before Friday." }
  ],
  "questions": {
    "refund_requested": {
      "type": "noul",
      "instructions": "Does the customer ask for money back?",
      "criteria": {
        "false": "The customer does not ask for money to be returned",
        "true": "The customer asks for a refund or return of a payment"
      }
    }
  }
}
```

- `input` deve ser um array não vazio. Cada mensagem tem um `role` (`system`, `user`, `assistant` ou `tool`; `user` quando omitido) e um `content` que é uma string ou um array de partes de conteúdo.
- Partes de mídia dentro de mensagens seguem os mesmos formatos, verificações de capacidade e limites de imagem que a [mídia enviada em `state`](#send-media). Uma conversa com uma imagem enviada para um modelo somente de texto retorna `400`.
- Conversas longas consomem mais tokens de entrada e contam contra o limite de contexto do modelo. Remova mensagens que não afetam a decisão.

### Enviar mídia

Alguns modelos de decisão aceitam mídia; verifique `capabilities` e `maxImages` na [listagem de modelos](#discover-models-programmatically). Coloque cada parte diretamente em um array `state` de nível superior, ao lado de itens de texto escritos como strings simples. Em uma conversa, coloque as mesmas partes no array `content` de uma mensagem.

| Mídia | Parte | Capacidade necessária | Dados aceitos |
| --- | --- | --- | --- |
| Imagem | `image_url` | `imageinput` e `maxImages` acima de zero | URL de dados Base64 do tipo `image/png`, `image/jpeg` ou `image/webp` |
| Áudio | `input_audio` | `audioinput` | Base64 bruto em `data` e um `format` suportado |
| Vídeo | `video_url` | `videoinput` | URL de dados Base64 do tipo `video/*` |
| Documento | `file` | `fileinput` | URL de dados Base64 ou URL pública `https://` em `file_data` |

Imagens usam uma parte `image_url`:

```json
{
  "model": "@cloudflare/clef-omni",
  "state": [
    "Listing title: Red square sticker",
    { "type": "image_url", "image_url": { "url": "data:image/png;base64,<BASE64_IMAGE>" } }
  ],
  "questions": {
    "matches_title": {
      "type": "noul",
      "instructions": "The photo shows the item in the title.",
      "criteria": { "true": "The item in the title is visible", "false": "The item is not visible" }
    }
  }
}
```

- `url` deve ser uma URL de dados base64 do tipo `image/png`, `image/jpeg` ou `image/webp`. URLs remotas `http(s)` são rejeitadas.
- Apenas alguns modelos aceitam imagens, cada um com um máximo por solicitação. Enviar imagens para qualquer outro modelo, ou mais do que o modelo aceita, retorna `400`. Consulte [Limites específicos do modelo](#model-specific-limits).

#### Áudio, vídeo e documentos

Modelos que listam `audioinput`, `videoinput` ou `fileinput`, como `@google/gemini-decision-1`, aceitam essas partes no mesmo array `state` de nível superior. Cada parte pode ser combinada com texto e outras mídias em uma única solicitação:

```json
{
  "model": "@google/gemini-decision-1",
  "state": [
    "Support call recording and the invoice the customer mentioned.",
    { "type": "input_audio", "input_audio": { "data": "<RAW_BASE64_AUDIO>", "format": "mp3" } },
    { "type": "video_url", "video_url": { "url": "data:video/mp4;base64,<BASE64_VIDEO>" } },
    { "type": "file", "file": { "file_data": "data:application/pdf;base64,<BASE64_PDF>", "filename": "invoice.pdf" } }
  ],
  "questions": {
    "charge_disputed": {
      "type": "noul",
      "instructions": "Does the customer dispute a charge that appears on the invoice?",
      "criteria": { "true": "The customer disputes an invoiced charge", "false": "No invoiced charge is disputed" }
    }
  }
}
```

- **Áudio:** `data` é base64 bruto, sem o prefixo `data:`. `format` é um de `wav`, `mp3`, `mpeg`, `m4a`, `mp4`, `aac`, `aiff`, `aif`, `flac`, `ogg`, `opus` ou `webm`.
- **Vídeo:** `url` deve ser uma URL `data:video/...;base64,`. URLs remotas de vídeo são rejeitadas.
- **Documentos:** `file_data` é uma URL de dados base64, como `data:application/pdf;base64,...`, ou uma URL pública `https://`. `filename` é opcional.
- Enviar uma parte para um modelo que não lista a capacidade correspondente retorna `400`.

### Perguntas de caixa e extração

Perguntas de caixa localizam um objeto em uma imagem. Elas exigem uma imagem PNG ou JPEG inline em `state` e `instructions` não vazias; não envie `criteria`. O Jev 1.14 (`@typesafe/jev-1.14`) suporta perguntas de caixa diretamente e aceita uma imagem por solicitação. Tanto `@aivax/auto` quanto `@aivax/auto-lite` podem rotear perguntas de caixa. O `box` da resposta fornece coordenadas `top`, `bottom`, `left` e `right` como frações a partir do canto superior esquerdo da imagem (de 0 a 1).

```json
{
  "model": "@typesafe/jev-1.14",
  "state": [
    { "type": "image_url", "image_url": { "url": "data:image/png;base64,<BASE64_IMAGE>" } }
  ],
  "questions": {
    "target": {
      "type": "box",
      "instructions": "Locate the red price tag."
    }
  }
}
```

Use um tipo de extração suportado diretamente como o `type` da pergunta; não há um campo separado `extractionType`. Nenhuma mídia inline ou ativos são aceitos em uma solicitação contendo perguntas de extração; forneça a fonte como texto ou outro conteúdo de estado não midiático suportado. Os tipos de extração disponíveis dependem do modelo:

| Modelo | `extractionTypes` |
| --- | --- |
| `@liquid/d1.2` | `extract_text`, `multi_extract_text`, `extract_number`, `extract_date`, `extract_estimate` |
| `@perplexity/pplx-decider-v1.3`, `@perplexity/pplx-decider-flash-v1.3` | `extract_text`, `multi_extract_text` |
| `@antdigital/lingdt-decision-fast-1.0` | `extract_text` |

Por exemplo, uma pergunta `extract_estimate` usa o tipo de extração como `type` e exige critérios numéricos `min` e `max`:

```json
{
  "model": "@liquid/d1.2",
  "state": "The estimate is between $80 and $120.",
  "questions": {
    "amount": {
      "type": "extract_estimate",
      "criteria": { "min": 0, "max": 200 }
    }
  }
}
```

Apenas esses modelos e os dois roteadores automáticos suportam extração. `instructions` e `criteria` são opcionais para todos os tipos de extração, exceto `extract_estimate`, que exige um objeto `criteria` com `min` e `max` numéricos. `extract_estimate` exige critérios numéricos `min` e `max`. Uma resposta de extração inclui um `value` (que pode ser `null`) e pode incluir campos de metadados fornecidos pelo modelo, como `source`, `span`, `spans` ou estatísticas de estimativa. Verifique os campos retornados em vez de presumir que um valor foi encontrado quando `value` é `null`.

Você pode combinar perguntas de caixa com outros tipos de perguntas em uma única solicitação apenas quando o modelo selecionado suportar todos os tipos e entradas solicitados. Perguntas de extração podem ser combinadas com outros tipos de perguntas de texto, mas não com mídia inline. Verifique `capabilities` e, para extração, `extractionTypes` na listagem de modelos antes de enviar a solicitação. Os roteadores automáticos consideram apenas modelos compatíveis com todas as perguntas e o conteúdo fornecido.

### Ler a resposta

A resposta de sucesso é um objeto JSON diretamente, **sem um envelope `data`**. Ela contém:

- `id`: o identificador da decisão.
- `model`: o identificador canônico do modelo usado para a solicitação.
- `provider`: o provedor relatado para o resultado.
- `answers`: um objeto indexado pelos IDs das suas perguntas.
- `usage`: `input_tokens`, `output_tokens` e o `cost` cobrado.

Um objeto `answers` ilustrativo para o [exemplo de solicitação de suporte](#evaluate-a-support-request) é mostrado abaixo. Os campos opcionais `probabilities` e `legend` dependem do modelo.

```json
{
  "department": {
    "type": "choice",
    "choice": "billing",
    "probabilities": {
      "billing": 0.90,
      "technical": 0.06,
      "sales": 0.04
    }
  },
  "refund_requested": {
    "type": "noul",
    "noul": 0.95,
    "probabilities": {
      "false": 0.05,
      "true": 0.95
    }
  },
  "urgency": {
    "type": "score",
    "score": 0.3,
    "legend": {
      "0": "No deadline stated",
      "1": "A deadline is stated, but it is not today",
      "2": "The customer explicitly needs resolution today"
    },
    "probabilities": {
      "0": 0.8,
      "1": 0.1,
      "2": 0.1
    }
  }
}
```

Como ler esses campos:

- `choice` é o ID definido pelo chamador selecionado, não a descrição da opção.
- `noul` é a probabilidade atribuída ao critério verdadeiro, não um booleano JSON. Sua aplicação escolhe o limite e como lidar com casos incertos.
- `score` é o **índice de nível esperado com base em zero**. No exemplo, `0 × 0.8 + 1 × 0.1 + 2 × 0.1 = 0.3`. Não é necessariamente um inteiro, e não é uma pontuação normalizada de 0–1 quando há mais de dois níveis.
- `probabilities` são indexadas por IDs de escolha, `false`/`true` ou índices de nível de pontuação. `legend` descreve os níveis de pontuação.

Outros modelos podem omitir campos opcionais como `probabilities`, `legend` ou `confidence`, e podem usar uma escala de pontuação diferente. Valide limites e regras de escalonamento com exemplos rotulados do seu próprio domínio.

## Geração assíncrona

Adicione `"async": true` para enfileirar a avaliação. A API responde com HTTP `202` e um ID, e você busca o resultado armazenado posteriormente ou recebe um webhook quando ele estiver concluído. Consulte [Gerações assíncronas](https://docs.aivax.net/pt-br/docs/inference/batch/async-generations.md).

```json
{
  "model": "@typesafe/jev-1.14",
  "state": "I was charged twice. Please return the extra payment.",
  "questions": {
    "department": {
      "type": "choice",
      "instructions": "Which team should handle this request?",
      "criteria": {
        "billing": "Charges, payments, and refunds",
        "technical": "Software errors and service outages"
      }
    }
  },
  "async": true
}
```

## Limites de taxa da conta

Solicitações de decisão semântica compartilham um único limite de taxa por minuto por conta, em todos os modelos de decisão e chaves de API. Cada solicitação conta uma vez, independentemente de quantas perguntas ela contenha. O número de solicitações por minuto depende do plano; consulte [Limites de processamento de dados](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#data-processing).

Solicitações acima do limite retornam `429 Too Many Requests`. Ritme as chamadas em toda a conta e tente novamente com backoff.

## Preços e limites

Limites de solicitação e preços dependem do modelo selecionado e do plano da conta.

### Limites específicos do modelo

Esses limites se aplicam além da cota de solicitações em nível de conta acima. O contexto de cada modelo está listado no [Catálogo de modelos](https://aivax.net/models#decisions).

A maioria dos modelos de decisão é somente de texto. O campo `maxImages` da [listagem de modelos](#discover-models-programmatically) é o número de imagens que um modelo aceita por solicitação.

Para `@cloudflare/clef` e `@cloudflare/clef-flash`, mantenha cada imagem e o texto em `state` dentro das orientações de tamanho em [Limites de processamento de dados](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#data-processing) antes de enviar uma solicitação.

Verifique os limites de cada modelo no [Catálogo de modelos](https://aivax.net/models#decisions) antes de enviar uma solicitação.

### Uso e custo

Modelos de decisão são cobrados por token de entrada nas taxas base em USD listadas no [Catálogo de modelos](https://aivax.net/models#decisions).

Use o `usage.cost` retornado para o valor cobrado.

## Erros e uso confiável

- **Modelo ou pergunta inválidos:** verifique o identificador do modelo, o tipo de pergunta, as instruções e o formato dos critérios. IDs de perguntas e IDs de escolha devem ser não vazios.
- **Limite de contexto ou de opções excedido:** encurte o estado ou as descrições, reduza o número de opções ou selecione um modelo com limites adequados.
- **Erro de autenticação ou saldo:** verifique a chave de API e o saldo da conta. Um modelo com preço zero ainda exige saldo positivo.
- **Limite de taxa (429):** reduza a taxa de solicitações da conta e tente novamente com backoff.
- **Indisponibilidade temporária:** tente novamente com backoff e concorrência reduzida.

Avalie `choice`, `noul` e `score` separadamente ao validar um modelo, inclua estados ambíguos e incompletos no seu conjunto de testes e use revisão humana onde uma decisão errada tenha consequências materiais.

## Referência da API

[API endpoint reference](https://inference.aivax.net/apidocs?embed=iframe&embed-endpoint=Evaluate%20semantic%20decisions)
