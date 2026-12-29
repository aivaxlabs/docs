Source: https://docs.aivax.net/pt-br/docs/inference/routing/setup-routing.html

# Configuração do roteamento de provedores

Alguns modelos integrados estão disponíveis por meio de mais de um provedor. O roteamento de provedores permite que a AIVAX escolha entre esses provedores sem alterar o modelo solicitado pela sua aplicação. Isso difere do [roteamento de modelos](https://docs.aivax.net/pt-br/docs/inference/ai-gateways/concepts.md#model-routing), que pode selecionar um modelo diferente com base na complexidade da solicitação.

A AIVAX considera provedores que estejam atualmente disponíveis e compatíveis com a solicitação. Se apenas um provedor for elegível, a preferência de roteamento não altera o resultado. Quando o provedor selecionado falha antes de começar a responder, a AIVAX tenta a solicitação novamente em outro provedor elegível. O roteamento de provedores se aplica apenas a modelos integrados da AIVAX; um gateway com chave própria (bring-your-own-key) usa o endpoint do provedor configurado naquele gateway.

Você pode definir o roteamento em três lugares, do mais geral ao mais específico: o [AI Gateway](#configure-routing-in-an-ai-gateway), um sufixo no [nome do modelo](https://docs.aivax.net/pt-br/docs/inference/routing/inline-routing.md) e a [solicitação](#override-routing-per-request). As configurações de privacidade da conta podem restringir ainda mais os provedores elegíveis; consulte [ZDR](https://docs.aivax.net/pt-br/docs/inference/routing/zdr.md) e [Provedores especiais](https://docs.aivax.net/pt-br/docs/inference/routing/special-providers.md).

As preferências de roteamento disponíveis são:

| Preferência | Comportamento |
|---|---|
| `Balanced` | Pondera preço, latência, tempo de atividade e taxa de transferência. Este é o padrão, exceto para [gerações assíncronas](https://docs.aivax.net/pt-br/docs/inference/batch/async-generations.md), que usam `Cheapest` como padrão. |
| `Cheapest` | Prioriza os menores preços unitários combinados de entrada e saída aplicáveis. |
| `Fastest` | Prioriza a capacidade de resposta do provedor. |
| `Quality` | Prioriza a disponibilidade e o desempenho do provedor; não mede a inteligência do modelo. |
| `Special` | Permite, mas não exige, [provedores especiais](https://docs.aivax.net/pt-br/docs/inference/routing/special-providers.md) e prioriza os menores preços unitários combinados de entrada e saída aplicáveis. |

Estas são preferências, não uma garantia da menor latência ou preço. A elegibilidade do provedor, incluindo a adesão a provedores especiais, ZDR, tags e a ordem de uma lista de provedores permitidos, ainda se aplica.

## Configurar o roteamento em um AI Gateway

Use um AI Gateway quando o mesmo roteamento deve se aplicar a todas as solicitações. No editor do gateway, selecione um modelo integrado, escolha a estratégia em **Routing preference**, liste as tags de provedor em ordem em **Allowed providers** e salve o gateway.

A configuração equivalente do gateway usa `parameters.routingOption` e `parameters.allowedProviders`:

```json
{
    "name": "Cost-optimized assistant",
    "parameters": {
        "baseAddress": "@integrated",
        "modelName": "YOUR_INTEGRATED_MODEL",
        "routingOption": "Cheapest",
        "allowedProviders": [ "azure-us", "azure-eu", "*" ]
    }
}
```

`allowedProviders` segue as mesmas regras de `routing_options.allowed_providers` abaixo. O padrão é `["*"]`, e uma lista vazia é rejeitada ao salvar o gateway.

Após salvar, chame o gateway normalmente usando seu ID ou slug como `model`. A AIVAX aplica a preferência de roteamento armazenada, preservando as instruções, ferramentas, configuração de RAG e outras definições do gateway. Consulte [Usando um AI Gateway](https://docs.aivax.net/pt-br/docs/inference/ai-gateways/using-an-ai-gateway.md) para o fluxo completo do gateway.

## Substituir o roteamento por solicitação

Use `routing_options` para escolher como os provedores são selecionados para uma solicitação. A substituição funciona com um modelo integrado direto ou com um AI Gateway que usa um modelo integrado:

```json
{
    "model": "YOUR_INTEGRATED_MODEL_OR_GATEWAY_ID",
    "messages": [
        {
            "role": "user",
            "content": "Summarize this incident report."
        }
    ],
    "routing_options": {
        "preset": "Balanced",
        "allowed_providers": [
            "azure-us",
            "azure-eu",
            "*"
        ]
    }
}
```

| Campo | Descrição |
|---|---|
| `preset` | Preferência de roteamento: `Balanced`, `Cheapest`, `Fastest`, `Quality` ou `Special`. Quando omitido, o `routingOption` salvo do gateway é usado. |
| `allowed_providers` | Lista ordenada de tags de provedor. A AIVAX tenta a primeira tag e passa para a próxima apenas quando nenhum provedor correspondente estiver disponível ou compatível com a solicitação. `"*"` corresponde a qualquer provedor. Quando omitido, o `allowedProviders` salvo do gateway é usado, que tem como padrão `["*"]`. |

Dentro de cada etapa, o `preset` escolhe entre os provedores elegíveis. A disponibilidade do provedor pode afetar a rota selecionada e seu preço, mesmo com `Cheapest`. Sem `"*"` no final, a solicitação falha quando nenhum dos provedores listados estiver disponível. Uma lista `allowed_providers` vazia é rejeitada. A correspondência de tags não diferencia maiúsculas de minúsculas.

Para `@openai/gpt-oss-120b` e `@openai/gpt-oss-20b`, `groq` corresponde a ambos os endpoints. Use `#groq-alt` ou `allowed_providers: ["groq-alt"]` para selecionar apenas o endpoint alternativo.

A tag de cada provedor é exibida nos detalhes do provedor na página **Models** do painel, onde pode ser copiada, e é retornada como `tag` na lista de provedores de `GET /v1/models`. Uma tag identifica um endpoint de provedor, incluindo sua região ou variante quando existir, como `azure-us` ou `azure-eu`.

`GET /v1/models` aceita um parâmetro de consulta opcional `filter` com um nome de modelo, como `?filter=@openai/gpt-4o`. A resposta então contém apenas esse modelo e seus snapshots datados, com a correspondência mais próxima primeiro. Sem `filter`, a lista completa é retornada. Consulte [Modelos descontinuados](#deprecated-models) para saber como distinguir um modelo atual de um antigo.

Os valores da solicitação substituem o roteamento salvo do gateway apenas para aquela solicitação; eles não atualizam o gateway. Como `routing_options` é uma extensão da AIVAX, envie-o como um campo extra no corpo da solicitação ao usar um SDK compatível com OpenAI.

O campo anterior `routing_preset` está descontinuado, mas ainda é aceito. Substitua `"routing_preset": "Fastest"` por `"routing_options": { "preset": "Fastest" }`. Quando ambos são enviados, `routing_options.preset` tem precedência.

## Provedor nas respostas

As respostas de modelos integrados incluem um campo `provider` ao lado de `model` com a tag do provedor que atendeu à solicitação. Em respostas de streaming, cada chunk o inclui. O campo é `null` para gateways que usam suas próprias credenciais de provedor.

```json
{
    "object": "chat.completion.chunk",
    "model": "@openai/gpt-5-mini",
    "provider": "azure-us",
    "choices": [ ... ]
}
```

Se um provedor falhar e a AIVAX tentar a solicitação novamente em outro provedor, `provider` reflete o provedor que produziu a resposta.

## Modelos descontinuados

Use `_details.provider_model.is_deprecated` em `GET /v1/models` quando precisar priorizar um modelo integrado atual. Ele é `true` quando o modelo está sinalizado como descontinuado ou foi lançado há mais de 12 meses. Modelos descontinuados permanecem na lista.

Um provedor também pode redirecionar um ID aposentado para outro modelo em vez de rejeitá-lo, como a API Gemini faz para Gemini 2.5 Pro e Flash a partir de 1º de dezembro de 2026. Consulte [fixar um ID de modelo versus usar um alias](https://aivax.net/blog/pin-llm-model-id-or-use-alias-model-deprecations/).
