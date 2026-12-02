Source: https://docs.aivax.net/pt-br/docs/data-processing/decisions.html

# Decisões Semânticas

As decisões semânticas avaliam perguntas nomeadas contra um estado compartilhado e retornam respostas estruturadas em vez de uma explicação gerada. Use-as para rotear solicitações de suporte, selecionar uma categoria, verificar uma condição ou atribuir uma pontuação ordenada.

Uma solicitação fornece o modelo, as evidências no `state` e um objeto `questions`. Cada pergunta tem um ID que você escolhe; a resposta usa o mesmo ID em `answers`. Você pode fazer diferentes tipos de perguntas em uma única solicitação sem fazer chamadas separadas à API.

Para avaliar uma conversa de chat, envie-a em `input` como uma matriz de mensagens no estilo OpenAI em vez de `state`. Use um dos dois campos, nunca ambos. Consulte [Avaliar uma conversa](#evaluate-a-conversation).

Use [respostas estruturadas](https://docs.aivax.net/pt-br/docs/inference/structured-responses/concepts.md) quando precisar de um objeto gerado maior ou uma explicação escrita. Para similaridade baseada em embeddings entre documentos e rótulos, consulte [Classificação de texto](https://docs.aivax.net/pt-br/docs/data-processing/classification.md).

## Escolher um modelo

Os modelos de decisão disponíveis, com seus aliases (apelidos), tipos de perguntas suportados, contexto e preços, estão listados no [Catálogo de Modelos](https://aivax.net/models#decisions).

Cada resposta retorna o nome canônico do modelo em `model`. Você também pode enviar um alias de modelo, como `@supersonic-labs/julia:latest`. Um alias pode mudar para uma versão mais nova quando uma for lançada, então fixe o nome canônico quando precisar de uma versão estável.

Os limites e a interpretação da pontuação diferem entre os modelos, portanto, valide um modelo em exemplos representativos antes de alterar o tráfego de produção. Para uma comparação rotulada de 40 tickets entre quatro modelos de decisão, incluindo como a ordem das opções alterou algumas respostas, consulte [Gemini Decision 1 vs Jev vs OpenAI Decisions](https://aivax.net/blog/gemini-decision-1-vs-jev-vs-openai-decisions/).

É necessária uma chave de API autenticada e um saldo positivo na conta, inclusive ao selecionar um modelo com preço base de token zero. Consulte [Autenticação](https://docs.aivax.net/pt-br/docs/authentication.md), [Preços](https://docs.aivax.net/pt-br/docs/pricing/product-pricing.md) e [Planos e limites](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md).

### Descobrir modelos programaticamente

`GET /api/v1/information/decisions-models.json` lista modelos de decisão sem autenticação, incluindo `@aivax/auto` e `@aivax/auto-lite` por padrão. Adicione `?includeRouters=false` para listar apenas modelos com preços base de token fixos. A matriz `data` da resposta contém:

- `name`: o identificador canônico a ser usado em uma solicitação de decisão.
- `aliases`: outros identificadores aceitos para esse modelo.
- `contextLength`: o contexto anunciado em tokens, ou `null` quando não especificado.
- `maxImages`: o número de imagens aceitas por solicitação, ou `0` para modelos apenas de texto.
- `releaseDate`: a data de lançamento do catálogo no formato `yyyy-MM-dd`.
- `capabilities`: tipos de perguntas que o modelo responde (`noul`, `choice`, `score`) e mídia que ele aceita (`imageinput`, `audioinput`, `videoinput`, `fileinput`).
- `inputPricePerMillionTokens` e `outputPricePerMillionTokens`: preços base de token antes dos ajustes de conta e plano, ou `null` para roteamento automático. Consulte [Uso e custo](#usage-and-cost).

Use esta listagem para popular seletores de modelo em vez de manter um catálogo codificado separado. Os limites específicos de opções e perguntas por modelo são descritos em [Limites específicos do modelo](#model-specific-limits).

## Seleção automática de modelo

Envie `@aivax/auto-lite` para preferir o menor preço de entrada, ou `@aivax/auto` para preferir o preço de entrada mais próximo de US$ 0,50 por milhão de tokens. Ambos consideram apenas os modelos disponíveis compatíveis com sua entrada. Empates de preço favorecem o lançamento mais recente, seguido pela latência observada mais baixa. Por exemplo, quando você inclui um vídeo, o roteador considera apenas os modelos que aceitam vídeo.

O campo `model` da resposta identifica o roteador que você solicitou. O precificação e a permissão de plano seguem o modelo que responde. Se um provedor compatível estiver temporariamente indisponível, o roteador pode tentar outro modelo compatível.

## Escrever as perguntas

| Tipo | Formato `criteria` | Use-o para |
| --- | --- | --- |
| `choice` | Objeto mapeando IDs de escolha para descrições | Selecionar um destino ou categoria |
| `noul` | Objeto com descrições não vazias para `false` e `true` | Avaliar uma condição Booleana |
| `score` | Matriz ordenada de descrições de nível | Avaliar uma condição graduada |

Cada pergunta requer `instructions` não vazios. Use descrições que distingam as opções, não apenas IDs opacos. Por exemplo, `"billing": "Charges, payments, and refunds"` fornece mais evidências do que `"billing": "B"`.

Para `noul`, ambos os critérios são obrigatórios. Descreva o que conta como falso com tanto cuidado quanto o que conta como verdadeiro, especialmente quando o estado pode omitir a informação relevante. Para `score`, mantenha a ordem dos níveis consistente entre as solicitações.

## Avaliar uma solicitação de suporte

Envie o seguinte corpo JSON para `POST /api/v1/generations/decisions`. O exemplo usa Julia-1; seu estado pode ser texto, um objeto ou uma matriz.

```json
{
  "model": "@supersonic-labs/julia-1",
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
- Escreva instruções que expliquem a decisão, não aquelas que pedem uma cadeia de raciocínio ou texto adicional.
- Evite sobreposição nas descrições das opções, a menos que essa ambiguidade seja intencional.

Para uma solicitação de triage executada inalterada no Jev, GPT-6 Luna Decisions e Gemini Decision 1, com código de roteamento e custo medido, consulte [Exemplo de API Jev e OpenAI Decisions: triagem de ticket de suporte](https://aivax.net/blog/support-triage-typed-decisions/).

### Avaliar uma conversa

Use `input` quando a evidência for um chat entre um cliente e um agente, um transcript de bot ou qualquer conversa que você já armazene no formato de mensagem de [completions de chat](https://docs.aivax.net/pt-br/docs/inference/chat-completions/concepts.md). Envie `input` em vez de `state`; uma solicitação com ambos retorna `400`.

```json
{
  "model": "@supersonic-labs/julia-1",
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

- `input` deve ser uma matriz não vazia. Cada mensagem tem um `role` (`system`, `user`, `assistant` ou `tool`; `user` quando omitido) e um `content` que é uma string ou uma matriz de partes de conteúdo.
- As partes de mídia dentro das mensagens seguem os mesmos formatos, verificações de capacidade e limites de imagem que [mídia enviada no `state`](#send-media). Uma conversa com uma imagem enviada para um modelo apenas de texto retorna `400`.
- Conversas longas consomem mais tokens de entrada e contam contra o limite de contexto do modelo. Remova mensagens que não afetam a decisão.

### Enviar mídia

Alguns modelos de decisão aceitam mídia; verifique `capabilities` e `maxImages` na [listagem de modelos](#discover-models-programmatically). Coloque cada parte diretamente em uma matriz `state` de nível superior, junto aos itens de texto escritos como strings simples. Em uma conversa, coloque as mesmas partes na matriz `content` de uma mensagem.

| Mídia | Parte | Capacidade obrigatória | Dados aceitos |
| --- | --- | --- | --- |
| Imagem | `image_url` | `imageinput` e `maxImages` acima de zero | URL de dados Base64 do tipo `image/png`, `image/jpeg` ou `image/webp` |
| Áudio | `input_audio` | `audioinput` | Base64 bruto em `data` e um `format` suportado |
| Vídeo | `video_url` | `videoinput` | URL de dados Base64 do tipo `video/*` |
| Documento | `file` | `fileinput` | URL de dados Base64 ou URL público `https://` em `file_data` |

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

- `url` deve ser um URL de dados base64 do tipo `image/png`, `image/jpeg` ou `image/webp`. URLs remotos `http(s)` são rejeitados.
- Apenas alguns modelos aceitam imagens, cada um até um máximo por solicitação. Enviar imagens para qualquer outro modelo, ou mais do que o modelo aceita, retorna `400`. Consulte [Limites específicos do modelo](#model-specific-limits).

#### Áudio, vídeo e documentos

Modelos que listam `audioinput`, `videoinput` ou `fileinput`, como `@google/gemini-decision-1`, aceitam essas partes na mesma matriz `state` de nível superior. Cada parte pode ser combinada com texto e outra mídia em uma única solicitação:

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

- **Áudio:** `data` é base64 bruto, sem prefixo `data:`. `format` é um dos `wav`, `mp3`, `mpeg`, `m4a`, `mp4`, `aac`, `aiff`, `aif`, `flac`, `ogg`, `opus` ou `webm`.
- **Vídeo:** `url` deve ser um URL `data:video/...;base64,`. URLs de vídeo remotos são rejeitados.
- **Documentos:** `file_data` é um URL de dados base64, como `data:application/pdf;base64,...`, ou um URL público `https://`. `filename` é opcional.
- Enviar uma parte para um modelo que não lista a capacidade correspondente retorna `400`.

### Ler a resposta

A resposta de sucesso é um objeto JSON diretamente, **sem um envelope `data`**. Ela contém:

- `id`: o identificador da decisão.
- `model`: o identificador canônico do modelo usado para a solicitação.
- `provider`: o provedor relatado para o resultado.
- `answers`: um objeto chaveado pelos IDs das suas perguntas.
- `usage`: `input_tokens`, `output_tokens` e o `cost` cobrado.

Para Julia-1, um objeto `answers` ilustrativo para o exemplo acima é mostrado abaixo.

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

Com Julia-1:

- `choice` é o ID definido pelo chamador selecionado, não a descrição da opção.
- `noul` é a probabilidade atribuída ao critério verdadeiro, não um Booleano JSON. Sua aplicação escolhe o limiar e como lidar com casos incertos.
- `score` é o **índice de nível baseado em zero** esperado. No exemplo, `0 × 0.8 + 1 × 0.1 + 2 × 0.1 = 0.3`. Não é necessariamente um inteiro, e não é uma pontuação normalizada de 0–1 quando há mais de dois níveis.
- `probabilities` são chavesadas por IDs de escolha, `false`/`true` ou índices de nível de pontuação. `legend` descreve os níveis de pontuação.

Outros modelos podem omitir campos opcionais como `probabilities`, `legend` ou `confidence`, e podem usar uma escala de pontuação diferente. Valide limiares e regras de escalonamento com exemplos rotulados do seu próprio domínio.

## Geração assíncrona

Adicione `"async": true` para enfileirar a avaliação. A API responde com HTTP `202` e um ID, e você busca o resultado armazenado posteriormente ou recebe um webhook quando estiver concluído. Consulte [Gerações assíncronas](https://docs.aivax.net/pt-br/docs/inference/batch/async-generations.md).

```json
{
  "model": "@supersonic-labs/julia-1",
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

Solicitações de decisão semântica compartilham um único limite de taxa por minuto por conta, entre todos os modelos de decisão e chaves de API. Cada solicitação conta uma vez, independentemente de quantas perguntas ela contenha. O número de solicitações por minuto depende do plano; consulte [Limites de processamento de dados](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#data-processing).

Solicitações acima do limite retornam `429 Too Many Requests`. Ritme as chamadas através da conta e tente novamente com backoff.

## Limites específicos do modelo

Estes limites se aplicam além da cota de solicitações de nível de conta acima. O contexto de cada modelo está listado no [Catálogo de Modelos](https://aivax.net/models#decisions).

A maioria dos modelos de decisão é apenas de texto. O campo `maxImages` da [listagem de modelos](#discover-models-programmatically) é o número de imagens que um modelo aceita por solicitação.

Para `@cloudflare/clef` e `@cloudflare/clef-flash`, mantenha cada imagem abaixo de aproximadamente 300 KB antes da codificação e o texto no `state` abaixo de cerca de 2.000 tokens.

Julia-1 tem estes limites:

| Limite | Valor |
| --- | --- |
| Perguntas por solicitação | 1–32 |
| Escolhas ou níveis de pontuação por pergunta | 2–20 |
| Opções Booleanas | Exatamente duas: false e true |
| Contexto combinado por pergunta | 1.024 tokens, incluindo estado, pergunta, opções e tokens especiais |
| Orçamento de pergunta e opções | 256 tokens dentro do contexto combinado |
| Descrição de uma opção individual | No máximo 48 tokens |
| Limite de payload de decisão | 256 KiB |

Estes limites interagem: vinte opções podem exceder o orçamento de pergunta e opções mesmo que cada descrição caiba em seu limite individual. Entradas que excedem um limite são rejeitadas, não truncadas; encurte as descrições ou reduza o número de opções. O literal `<mask>` é reservado e não pode aparecer no estado, instruções ou descrições de opções do Julia-1.

## Uso e custo

Modelos de decisão são cobrados por token de entrada nas taxas base em USD listadas no [Catálogo de Modelos](https://aivax.net/models#decisions), antes dos ajustes de conta e plano (consulte o [multiplicador de plano](https://docs.aivax.net/pt-br/docs/pricing/product-pricing.md#plan-multipliers)).

Para Julia-1, o estado compartilhado é contado novamente para cada pergunta, então o uso de entrada cresce com o número de perguntas. Julia-1 não gera texto, então seu valor de `output_tokens` é zero.

Julia-1 é elegível para a cota diária de decisão semântica em todos os planos, compartilhada entre a conta. Outros modelos de decisão são cobrados normalmente. Consulte [Planos e Limites](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#included-daily-subscription-allowances) para a capacidade relativa do plano.

Use o `usage.cost` retornado para o valor cobrado; ele é zero quando a entrada é coberta pela cota.

## Erros e uso confiável

- **Modelo ou pergunta inválido:** verifique o identificador do modelo, tipo de pergunta, instruções e forma dos critérios. Os IDs das perguntas e das escolhas devem ser não vazios.
- **Limite de contexto ou opção excedido:** encurte o estado ou as descrições, reduza o número de opções ou selecione um modelo com limites adequados.
- **Erro de autenticação ou saldo:** verifique a chave de API e o saldo da conta. Um modelo de preço zero ainda requer um saldo positivo.
- **Limite de taxa (429):** reduza a taxa de solicitações da conta e tente novamente com backoff.
- **Indisponibilidade temporária:** tente novamente com backoff e concorrência reduzida.

Valide `choice`, `noul` e `score` separadamente ao validar um modelo, inclua estados ambíguos e incompletos em seu conjunto de testes e use revisão humana onde uma decisão errada tenha consequências materiais.

## Referência da API

[API endpoint reference](https://inference.aivax.net/apidocs?embed=iframe&embed-endpoint=Evaluate%20semantic%20decisions)
