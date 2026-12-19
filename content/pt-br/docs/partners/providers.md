---
{title: Provedores,linkTitle: Fornecedores,weight: 20,group: Partners,sourceHash: a3352e0dce5618d1,aliases: [/docs/pt-br/partners/providers.html]}
---

# Provedores

O protocolo OpenProvider da AIVAX permite que provedores de inferência descrevam seus endpoints de modelo e ofereçam à AIVAX. Esta integração é para organizações que operam serviços de inferência; ela é separada do [programa de parceiros de conta de cliente gerenciado](/docs/pt-br/partners/partners.md).

## Candidatura

Para oferecer seus modelos, entre em contato com a equipe da AIVAX através da [página de contato](https://aivax.net/contact/) ou envie um e-mail para [wm@aivax.net](mailto:wm@aivax.net). Inclua sua organização, site, os modelos que você serve, os transportes de API suportados e informações de contato. A equipe analisará a integração e coordenará o onboarding. Candidatar-se ou retornar um catálogo válido não garante aceitação ou publicação.

Durante o onboarding, forneça a URL completa do catálogo HTTPS e uma chave de API emitida pelo provedor para a AIVAX usar tanto para o catálogo quanto para as solicitações de inferência. Mantenha a chave confidencial e coordene alterações na URL ou na chave com a equipe da AIVAX. Não incorpore credenciais em nenhuma URL.

A AIVAX pode restringir quais tags de provedor, nomes exatos de modelos do catálogo de parceiros e hosts um parceiro pode listar. A filtragem de modelos corresponde a `models[].name` exatamente — o identificador do catálogo acordado com a AIVAX — e não ao nome público do modelo da AIVAX ou a `endpoints[].modelName`. Os clientes continuam usando os nomes públicos de modelo inalterados. Se uma tag de provedor ou um host no perfil do provedor não for permitido, suas ofertas serão omitidas. Um modelo ou host de inferência não aprovado afeta apenas o modelo ou endpoint correspondente.

## Sirva seu catálogo

A AIVAX solicita a URL configurada com `GET`, `Authorization: Bearer <provider-issued-key>` e `Accept: application/json`. Retorne HTTP `200` com `Content-Type: application/json` e o snapshot completo do catálogo descrito abaixo.

Cada snapshot bem-sucedido substitui o snapshot anterior, em vez de mesclar com ele. Inclua cada oferta que você deseja manter. Para retirar todas as suas ofertas, retorne um snapshot válido com `"models": []`.

Para cada `name` de modelo, use o identificador exato do catálogo acordado com a AIVAX durante o onboarding. Ele pode diferir tanto do nome público do modelo da AIVAX quanto do ID que seu endpoint aceita. Quando a filtragem de modelos estiver ativada, a AIVAX ignora ofertas cujos nomes de catálogo não estejam na lista aprovada. Cada modelo deve ter pelo menos um endpoint. Defina `modelName` se seu endpoint aceitar um ID diferente; caso contrário, a AIVAX enviará o identificador do catálogo.

A `url` do endpoint deve ser uma URL base de API HTTPS sem credenciais, consulta ou fragmento. O `transport` deve ser `chatcompletions` ou `responses`.

O [JSON Schema do OpenProvider v1](https://docs.aivax.net/schemas/openproviders/v1.json) descreve o contrato estrutural. Além disso, os limites de preço devem começar em zero e aumentar estritamente, e as tags de roteamento devem ser únicas por modelo. Somente a validação do JSON Schema não pode verificar essas regras entre campos.

O snapshot deve atender às restrições de tamanho, tempo de resposta e preço listadas em [Preços e limites](#pricing-and-limits).

## Solicitações de inferência

A AIVAX envia tráfego de inferência para a `url` do endpoint com a mesma chave emitida pelo provedor: `Authorization: Bearer <provider-issued-key>` e `Content-Type: application/json`. Para `chatcompletions`, a AIVAX envia um corpo OpenAI Chat Completions para `<url>/chat/completions`; para `responses`, envia um corpo OpenAI Responses para `<url>/responses`. Quando a `url` já termina com esse caminho, a AIVAX a usa como está. As solicitações podem ser redirecionadas, portanto responda diretamente à URL configurada.

## Campos da solicitação e streaming

A AIVAX sempre solicita um stream do seu endpoint, mesmo quando o cliente solicita à AIVAX uma resposta sem streaming. Implemente streaming para cada endpoint que você listar.

| Transporte | Campos que a AIVAX envia |
|---|---|
| `chatcompletions` | `stream: true` e `stream_options: { "include_usage": true }`. Inclua o uso de tokens no chunk final de uso quando disponível. |
| `responses` | `stream: true` e `store: false`, sem `stream_options`. Inclua o uso de tokens em `response.completed` quando disponível. |

Retorne `text/event-stream`. Coloque cada payload JSON em uma única linha `data:`; a AIVAX não remonta JSON dividido entre linhas SSE. Envie o marcador normal de fim de stream ou evento de conclusão para o seu transporte e, em seguida, feche o corpo da resposta. Um marcador `[DONE]` do Chat Completions não fecha o corpo por si só. Inclua contagens de tokens em cache quando disponíveis. Se as contagens de tokens estiverem ausentes, a AIVAX poderá estimar o uso.

Ferramentas e saída estruturada aparecem apenas quando a solicitação as requer. Solicitações com ferramentas podem incluir `tools` e `tool_choice: "auto"`. Um esquema de saída estruturada usa `response_format` no Chat Completions e `text.format` no Responses. Em solicitações de raciocínio, o Responses pode receber `reasoning.effort` com `reasoning.summary: "auto"` em vez de `reasoning_effort`.

## Como suas ofertas são selecionadas

Assim que a AIVAX ativa uma oferta aprovada, os clientes podem incluir sua tag de roteamento na lista de [provedores permitidos](/docs/pt-br/inference/routing/setup-routing.md) deles. Cada endpoint é endereçável por uma tag de roteamento: `openproviders.<uniqueTag>` para um endpoint sem `tag`, e `openproviders.<uniqueTag>.<tag>` para um endpoint com tag, como `openproviders.example-provider.priority`. O endpoint também deve ser elegível para a preferência de roteamento da solicitação.

## Níveis Flex e Priority

| Nível | Quando usá-lo | `tag` do catálogo |
|---|---|---|
| Standard | Seu serviço online regular, com o preço e o desempenho que a maioria dos clientes deve obter por padrão. | Omita `tag` ou defina-a como `null`. |
| Flex | Uma oferta de menor preço para cargas de trabalho que podem tolerar latência ou capacidade mais variáveis. | `flex` (`batch` é um alias). |
| Priority | Uma oferta separada para cargas de trabalho sensíveis à latência, por exemplo um endpoint com capacidade reservada ou respostas mais rápidas. | `priority` (`fast`, `ultrafast` e `lowlatency` são aliases). |

Dentro de cada etapa da lista de provedores permitidos do cliente, `Balanced` prefere endpoints Standard elegíveis. Ele considera Flex ou Priority quando nenhum endpoint Standard elegível corresponde àquela etapa. Os clientes também podem listar explicitamente a tag de roteamento completa de um nível. Outras preferências de roteamento podem selecionar qualquer um dos níveis: `Cheapest` pode favorecer uma oferta Flex de menor preço, enquanto `Fastest` classifica primeiro pela taxa de transferência e não garante que uma oferta Priority vença.

Uma tag de nível não adiciona `service_tier` ao corpo da solicitação nem altera o transporte. Em particular, `batch` ainda é um endpoint online de streaming, não uma API de trabalhos em lote. Configure a URL do endpoint ou o `modelName` upstream para que as solicitações cheguem ao nível de serviço que você anunciou.

## Erros do provedor

Use um status HTTP que descreva o que deu errado se você puder rejeitar a solicitação antes do início do streaming. Retorne um erro JSON claro em vez de retornar `200` com uma mensagem de erro como saída do modelo. Assim que o streaming tiver começado, relate uma falha de geração usando o formato de erro do transporte, não como texto do assistente.

| Status HTTP | Quando retorná-lo | Efeito no roteamento |
|---|---|---|
| `400` | A solicitação está malformada ou contém parâmetros inválidos ou não suportados. | Sem penalidade automática. |
| `413` | O corpo da solicitação é muito grande. | Sem penalidade automática. |
| `422` | A solicitação está bem formada, mas este endpoint não pode processar sua entrada, por exemplo porque não suporta um tipo de mídia anexado. | A AIVAX pula este endpoint para a solicitação atual e pode tentar outro endpoint elegível. Isso não reduz a qualidade de roteamento do endpoint para outras solicitações. |
| `401`, `403` | A credencial está ausente ou inválida (`401`), ou é válida, mas não tem permissão para usar este endpoint ou modelo (`403`). | Penalizado. |
| `402` | A conta chamadora tem crédito insuficiente para usar o serviço. | Penalizado. |
| `429` | O provedor atingiu um limite de taxa, cota ou concorrência. | Penalizado, mesmo que o limite seja temporário. |
| `5xx` | O provedor não pode atender a uma solicitação válida, por exemplo devido a uma falha no servidor, indisponibilidade temporária ou timeout upstream. | Penalizado. |
| `404`, `405`, `410` | A rota ou o modelo está ausente (`404`), o método não é suportado (`405`), ou o recurso foi retirado permanentemente (`410`). Remova ofertas retiradas do seu catálogo. | Sem penalidade automática apenas pelo status. |
| `408`, `423`, `424`, `426`, `498` | Use `408` se o cliente não terminou de enviar a solicitação a tempo. Use `423`, `424` ou `426` apenas para um recurso bloqueado, dependência com falha ou atualização de protocolo necessária, respectivamente. `498` não é padrão; use `401` para credenciais inválidas. | Sem penalidade automática apenas pelo status. |

Um stream pode falhar mesmo após um HTTP `200`. Um timeout de inatividade ou um erro do provedor antes do primeiro token pode reduzir a qualidade do endpoint; um erro de stream que identifica claramente uma entrada inválida é tratado de forma diferente. Se a AIVAX detectar uma mensagem de erro apresentada como saída do modelo, ela pode descartar o endpoint para a solicitação atual sem reduzir sua qualidade para outras solicitações. A AIVAX pode tentar outro endpoint elegível antes que uma resposta tenha começado; não dependa do failover para substituir conteúdo já transmitido ao cliente.

### Monitoramento de tráfego, status offline e tempo de atividade

A AIVAX monitora se as solicitações de inferência são concluídas com sucesso. Um HTTP `2xx` não garante uma resposta bem-sucedida se o stream falhar. Uma solicitação com falha nem sempre reduz a qualidade de roteamento do endpoint.

Falhas repetidas do provedor podem fazer com que um endpoint pare de receber novas solicitações temporariamente, mesmo enquanto sua oferta permanece no catálogo.

`performanceMetrics.uptime` é a fração de disponibilidade que você informa para o endpoint. Informe uma parcela representativa de verificações de serviço bem-sucedidas durante seu período de medição (`0.9941` significa `99,41%`), ou omita-a se você não tiver uma medição confiável. A AIVAX pode usar o valor informado ao comparar ofertas elegíveis. Este número é separado da disponibilidade que a AIVAX observa em seu próprio tráfego. Um tempo de atividade informado alto não impede que a AIVAX trate temporariamente o endpoint como offline.

## Exemplo de snapshot

```json
{
  "provider": {
    "name": "Example Provider",
    "uniqueTag": "example-provider",
    "websiteUrl": "https://example.com/",
    "iconUrl": "https://example.com/icon.svg",
    "legalDocuments": {
      "privacyPolicy": "https://example.com/privacy",
      "usageTerms": "https://example.com/terms",
      "dataSharing": "https://example.com/data-sharing",
      "dataProcessingAgreement": "https://example.com/dpa"
    },
    "usageData": {
      "availableCredits": 12.5
    }
  },
  "models": [
    {
      "name": "<aivax-integration-model-identifier>",
      "endpoints": [
        {
          "url": "https://api.example.com/v1",
          "transport": "chatcompletions",
          "dataCollection": "Unknown",
          "tag": "priority",
          "performanceMetrics": {
            "throughput": 125.2,
            "latency": 2.42,
            "uptime": 0.9941
          },
          "technicalInformation": {
            "inputContextWindow": 500000,
            "outputContextWindow": 131072,
            "quantization": "int4",
            "region": "us"
          },
          "pricing": [
            {
              "inputTokensThreshold": 0,
              "discount": 0.2,
              "pricing": {
                "inputPerMillionTokens": 0.1,
                "outputPerMillionTokens": 0.5,
                "cachedInputPerMillionTokens": 0.01,
                "audioPricingPerMillionTokens": 0.2
              }
            }
          ]
        }
      ]
    }
  ]
}
```

Este exemplo pressupõe uma URL de catálogo em `https://api.example.com`, como `https://api.example.com/catalog`. Substitua as URLs de exemplo pelas suas próprias URLs e o marcador de modelo pelo identificador de integração fornecido pela AIVAX. O nome do provedor, a tag única, o site, o ícone, a política de privacidade e os termos de uso identificam seu serviço. O nome tem no máximo 100 caracteres e não pode conter dois-pontos ou caracteres de controle. A tag única tem no máximo 64 caracteres e usa letras minúsculas, dígitos e hífens simples entre eles. Os identificadores de modelo têm no máximo 256 caracteres sem espaços em branco. `dataSharing` e `dataProcessingAgreement` são URLs opcionais de documentos legais. `usageData` e seu saldo `availableCredits` são opcionais; o saldo está na moeda do provedor, não necessariamente em USD.

## Metadados do endpoint

- `dataCollection` é sua classificação declarada de tratamento de dados: `Zero`, `PromptNoTraining`, `PromptWithTraining`, `PromptWithPublishing` ou `Unknown`. Omita-a ou use `null` quando não declarada. Declare `Zero` apenas se o endpoint não retiver prompts. A AIVAX usa essa declaração para tornar o endpoint elegível para roteamento de retenção zero de dados (ZDR).
- `tag` é um rótulo opcional do endpoint: `batch`, `flex`, `priority`, `fast`, `ultrafast` ou `lowlatency`. Também pode ser `null`. A tag `batch` seleciona o grupo Flex; ela não altera o transporte do endpoint para uma API de lote. Uma tag omitida ou nula produz a tag de roteamento `openproviders.<uniqueTag>`; outra tag produz `openproviders.<uniqueTag>.<tag>`. As tags resultantes devem ser únicas dentro de cada modelo.
- `technicalInformation.inputContextWindow` e `outputContextWindow` são limites independentes de tokens positivos, não valores a serem somados. `quantization` e `region` são strings opcionais ou `null`; a quantização tem no máximo 64 caracteres e a região é um código de país ASCII de duas letras.
- `performanceMetrics` é opcional, e cada métrica pode ser omitida. `throughput` é tokens de saída por segundo, `latency` é segundos até o primeiro token, e `uptime` é uma fração de 0 a 1. Forneça medições que representem seu serviço atual.

Todas as URLs no snapshot usam HTTPS e não devem conter credenciais.

## Preços e limites

Seu endpoint deve responder em até 20 segundos, e todo o snapshot deve permanecer em no máximo 3 MiB. Cada preço listado deve ser de no máximo 1.000 USD por milhão de tokens.

Cada endpoint tem um array `pricing` de níveis. Todos os preços são valores não negativos em USD por milhão de tokens antes do desconto. `inputPerMillionTokens` e `outputPerMillionTokens` são obrigatórios. `cachedInputPerMillionTokens` e `audioPricingPerMillionTokens` são opcionais e podem ser `null`: um preço omitido ou nulo significa que não foi fornecido, não que o preço seja zero.

`inputTokensThreshold` é um limite inteiro inclusivo de tokens de entrada. O primeiro nível começa em `0`; cada limite subsequente deve ser estritamente maior que o anterior. O nível aplicável é aquele com o maior limite que não excede a contagem de tokens de entrada. `discount` é uma fração de `0` a `1` aplicada a cada preço naquele nível: por exemplo, `0.2` aplica um desconto de 20% aos preços listados. Envie os preços completos e o desconto separadamente.
