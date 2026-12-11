---
{title: Provedores,linkTitle: Provedores,weight: 20,group: Partners,sourceHash: 1be72d7feefd54b1,aliases: [/docs/pt-br/partners/providers.html]}
---

# Provedores

O protocolo OpenProvider da AIVAX permite que provedores de inferência descrevam seus endpoints de modelo e ofertas para a AIVAX. Esta integração destina-se a organizações que operam serviços de inferência; é separada do [programa de parceiros de conta cliente gerenciada](/docs/pt-br/partners/partners.md).

## Candidatar-se

Para oferecer seus modelos, entre em contato com a equipe da AIVAX através da [página de contato](https://aivax.net/contact/) ou por e-mail para [wm@aivax.net](mailto:wm@aivax.net). Inclua sua organização, site, os modelos que você atende, transportes de API suportados e informações de contato. A equipe analisará a integração e coordenará o onboarding. Candidatar-se ou retornar um catálogo válido não garante aceitação ou publicação.

Durante o onboarding, forneça a URL completa do catálogo HTTPS e uma chave de API emitida pelo provedor para que a AIVAX use tanto para o catálogo quanto para as solicitações de inferência. Mantenha a chave confidencial e coordene alterações na URL ou na chave com a equipe da AIVAX. Não incorpore credenciais em nenhuma URL.

A AIVAX pode restringir quais tags de provedor, modelos públicos da AIVAX e hosts um parceiro pode listar. Se uma tag de provedor ou um host no perfil do provedor não for permitido, suas ofertas serão omitidas. Um modelo ou host de inferência não aprovado afeta apenas o modelo ou endpoint correspondente.

## Servir seu catálogo

A AIVAX solicita a URL configurada com `GET`, `Authorization: Bearer <provider-issued-key>` e `Accept: application/json`. Retorne HTTP `200` com `Content-Type: application/json` e o instantâneo completo do catálogo descrito abaixo.

Cada instantâneo bem-sucedido substitui o instantâneo anterior, em vez de mesclá-lo com ele. Inclua todas as ofertas que deseja manter. Para retirar todas as suas ofertas, retorne um instantâneo válido com `"models": []`.

Para cada nome de modelo (`name`), use o identificador de integração fornecido pela AIVAX durante o onboarding. Ele pode diferir tanto do ID do modelo público da AIVAX quanto do ID que seu endpoint aceita. Um nome que não corresponde a um identificador de integração não adiciona um modelo ou uma oferta. Cada modelo deve ter pelo menos um endpoint. Defina `modelName` se seu endpoint aceitar um ID diferente; caso contrário, a AIVAX enviará o identificador de integração.

A `url` do endpoint deve ser uma URL base de API HTTPS sem credenciais, query string ou fragmento. O `transport` deve ser `chatcompletions` ou `responses`.

O [OpenProvider v1 JSON Schema](https://docs.aivax.net/schemas/openproviders/v1.json) descreve o contrato estrutural. Além disso, os limites de preço devem começar em zero e aumentar estritamente, e as tags de roteamento devem ser únicas por modelo. A validação apenas do JSON Schema não pode verificar essas regras entre campos.

Responda dentro de 20 segundos e mantenha todo o instantâneo em ou abaixo de 3 MiB. Cada preço listado deve ser no máximo 1.000 USD por milhão de tokens.

## Solicitações de inferência

A AIVAX envia tráfego de inferência para a `url` do endpoint com a mesma chave emitida pelo provedor: `Authorization: Bearer <provider-issued-key>` e `Content-Type: application/json`. Para `chatcompletions`, a AIVAX posta um corpo de Chat Completions da OpenAI em `<url>/chat/completions`; para `responses`, ela posta um corpo de Responses da OpenAI em `<url>/responses`. Quando a `url` já termina com esse caminho, a AIVAX a usa como está. As solicitações podem ser redirecionadas, então responda à URL configurada diretamente.

## Campos de solicitação e streaming

A AIVAX sempre solicita um stream do seu endpoint, mesmo quando o cliente pede à AIVAX uma resposta não-streaming. Implemente streaming para todos os endpoints que você listar.

| Transport | Campos que a AIVAX envia |
|---|---|
| `chatcompletions` | `stream: true` e `stream_options: { "include_usage": true }`. Inclua o uso de tokens no chunk de uso final quando disponível. |
| `responses` | `stream: true` e `store: false`, sem `stream_options`. Inclua o uso de tokens em `response.completed` quando disponível. |

Retorne `text/event-stream`. Coloque cada payload JSON em uma única linha `data:`; a AIVAX não reassembla JSON dividido entre linhas SSE. Envie o marcador normal de fim de stream ou evento de conclusão para seu transporte, depois feche o corpo da resposta. O marcador `[DONE]` de Chat Completions não fecha o corpo por si só. Inclua contagens de tokens em cache quando disponíveis. Se as contagens de tokens estiverem ausentes, a AIVAX poderá estimar o uso.

Ferramentas e saída estruturada aparecem apenas quando a solicitação as requer. Solicitações habilitadas para ferramentas podem incluir `tools` e `tool_choice: "auto"`. Um esquema de saída estruturada usa `response_format` em Chat Completions e `text.format` em Responses. Em solicitações de raciocínio, Responses pode receber `reasoning.effort` com `reasoning.summary: "auto"` em vez de `reasoning_effort`.

## Como suas ofertas são selecionadas

Uma vez que a AIVAX ativa uma oferta aprovada, os clientes podem incluir sua tag de roteamento em sua lista de [provedores permitidos](/docs/pt-br/inference/routing/setup-routing.md). Cada endpoint é endereçável por uma tag de roteamento: `openproviders.<uniqueTag>` para um endpoint sem `tag`, e `openproviders.<uniqueTag>.<tag>` para um endpoint com tag, como `openproviders.example-provider.priority`. O endpoint também deve ser elegível para a preferência de roteamento da solicitação.

## Camadas Flex e Priority

| Camada | Quando usá-la | Catalog `tag` |
|---|---|---|
| Standard | Seu serviço online regular, com o preço e desempenho que a maioria dos clientes deve obter por padrão. | Omita `tag` ou defina como `null`. |
| Flex | Uma oferta de menor preço para cargas de trabalho que podem tolerar latência ou capacidade mais variável. | `flex` (`batch` é um alias). |
| Priority | Uma oferta separada para cargas de trabalho sensíveis à latência, por exemplo, um endpoint com capacidade reservada ou respostas mais rápidas. | `priority` (`fast`, `ultrafast` e `lowlatency` são aliases). |

Dentro de cada etapa da lista de provedores permitidos do cliente, `Balanced` prefere endpoints Standard elegíveis. Ela considera Flex ou Priority quando nenhum endpoint Standard elegível corresponde a essa etapa. Os clientes também podem listar a tag de roteamento completa de uma camada explicitamente. Outras preferências de roteamento podem selecionar qualquer camada: `Cheapest` pode favorecer uma oferta Flex de menor preço, enquanto `Fastest` classifica primeiro por throughput e não garante que uma oferta Priority vença.

Uma tag de camada não adiciona `service_tier` ao corpo da solicitação nem altera o transporte. Em particular, `batch` ainda é um endpoint de streaming online, não uma API de job em lote. Configure a URL do endpoint ou `modelName` upstream para que as solicitações alcancem a camada de serviço que você anunciou.

## Erros do provedor

Use um status HTTP que descreva o que deu errado se puder rejeitar a solicitação antes do início do streaming. Retorne um erro JSON claro em vez de retornar `200` com uma mensagem de erro como saída do modelo. Uma vez que o streaming começou, relate uma falha de geração usando o formato de erro do transporte, não como texto do assistente.

| Status HTTP | Quando retorná-lo | Efeito no roteamento |
|---|---|---|
| `400` | A solicitação está malformada ou contém parâmetros inválidos ou não suportados. | Sem penalidade automática. |
| `413` | O corpo da solicitação é muito grande. | Sem penalidade automática. |
| `422` | A solicitação está bem formada, mas este endpoint não pode processar sua entrada, por exemplo, porque não suporta um tipo de mídia anexado. | A AIVAX pula este endpoint para a solicitação atual e pode tentar outro endpoint elegível. Isso não reduz a qualidade de roteamento do endpoint para outras solicitações. |
| `401`, `403` | A credencial está ausente ou é inválida (`401`), ou é válida, mas não autorizada a usar este endpoint ou modelo (`403`). | Penalizado. |
| `402` | A conta que chama tem crédito insuficiente para usar o serviço. | Penalizado. |
| `429` | O provedor atingiu um limite de taxa, cota ou concorrência. | Penalizado, mesmo que o limite seja temporário. |
| `5xx` | O provedor não pode atender uma solicitação válida, por exemplo, devido a uma falha do servidor, interrupção temporária ou timeout upstream. | Penalizado. |
| `404`, `405`, `410` | A rota ou o modelo está ausente (`404`), o método não é suportado (`405`) ou o recurso foi permanentemente retirado (`410`). Remova ofertas retiradas do seu catálogo. | Sem penalidade automática apenas pelo status. |
| `408`, `423`, `424`, `426`, `498` | Use `408` se o cliente não terminou de enviar a solicitação a tempo. Use `423`, `424` ou `426` apenas para um recurso bloqueado, dependência falhada ou atualização de protocolo necessária, respectivamente. `498` é não padrão; use `401` para credenciais inválidas. | Sem penalidade automática apenas pelo status. |

Um stream pode falhar mesmo após um HTTP `200`. Um timeout ocioso ou um erro do provedor antes do primeiro token pode reduzir a qualidade do endpoint; um erro de stream que identifica claramente entrada inválida é tratado de forma diferente. Se a AIVAX detectar uma mensagem de erro apresentada como saída do modelo, ela pode excluir o endpoint para a solicitação atual sem reduzir sua qualidade para outras solicitações. A AIVAX pode tentar outro endpoint elegível antes que uma resposta tenha começado; não conte com failover para substituir conteúdo já transmitido ao cliente.

### Monitoramento de tráfego, status offline e disponibilidade

A AIVAX monitora se as solicitações de inferência são concluídas com sucesso. Um HTTP `2xx` não garante uma resposta bem-sucedida se o stream falhar. Uma solicitação falhada nem sempre reduz a qualidade de roteamento do endpoint.

Falhas repetidas do provedor podem fazer com que um endpoint pare de receber novas solicitações temporariamente, mesmo enquanto sua oferta permanece no catálogo.

`performanceMetrics.uptime` é a fração de disponibilidade que você reporta para o endpoint. Relate uma parcela representativa de verificações de serviço bem-sucedidas durante seu período de medição (`0.9941` significa `99,41%`), ou omita-a se não tiver uma medição confiável. A AIVAX pode usar o valor relatado ao comparar ofertas elegíveis. Esta figura é separada da disponibilidade que a AIVAX observa em seu próprio tráfego. Alta disponibilidade relatada não impede que a AIVAX trate temporariamente o endpoint como offline.

## Instantâneo de exemplo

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

Este exemplo assume uma URL de catálogo em `https://api.example.com`, como `https://api.example.com/catalog`. Substitua as URLs de exemplo pelas suas próprias URLs e o placeholder do modelo pelo identificador de fornecido pela AIVAX. O nome do provedor, tag única, site, ícone, política de privacidade e termos de uso identificam seu serviço. O nome tem no máximo 100 caracteres e não pode conter dois-pontos ou caracteres de controle. A tag única tem no máximo 64 caracteres e usa letras minúsculas, dígitos e hífens únicos entre eles. Os identificadores de modelo têm no máximo 256 caracteres sem espaços. `dataSharing` e `dataProcessingAgreement` são URLs opcionais de documentos legais. `usageData` e seu saldo `availableCredits` são opcionais; o saldo está na moeda do provedor, não necessariamente USD.

## Metadados do endpoint

- `dataCollection` é sua classificação declarada de manipulação de dados: `Zero`, `PromptNoTraining`, `PromptWithTraining`, `PromptWithPublishing` ou `Unknown`. Omita-o ou use `null` quando não declarado. Declare `Zero` apenas se o endpoint não retiver prompts. A AIVAX usa essa declaração para tornar o endpoint elegível para roteamento de retenção zero de dados (ZDR).
- `tag` é um rótulo opcional do endpoint: `batch`, `flex`, `priority`, `fast`, `ultrafast` ou `lowlatency`. Também pode ser `null`. A tag `batch` seleciona o grupo Flex; ela não altera o transporte do endpoint para uma API em lote. Uma tag omitida ou nula produz a tag de roteamento `openproviders.<uniqueTag>`; outra tag produz `openproviders.<uniqueTag>.<tag>`. As tags resultantes devem ser únicas dentro de cada modelo.
- `technicalInformation.inputContextWindow` e `outputContextWindow` são limites de tokens positivos independentes, não valores para somar. `quantization` e `region` são strings opcionais ou `null`; quantização tem no máximo 64 caracteres e região é um código de país ASCII de duas letras.
- `performanceMetrics` é opcional, e cada métrica pode ser omitida. `throughput` é tokens de saída por segundo, `latency` é segundos até o primeiro token e `uptime` é uma fração de 0 a 1. Forneça medições que representem seu serviço atual.

Todas as URLs no instantâneo usam HTTPS e não devem conter credenciais.

## Preços

Cada endpoint tem uma matriz `pricing` de camadas. Todos os preços são valores não negativos em USD por milhão de tokens antes do desconto. `inputPerMillionTokens` e `outputPerMillionTokens` são obrigatórios. `cachedInputPerMillionTokens` e `audioPricingPerMillionTokens` são opcionais e podem ser `null`: um preço omitido ou nulo significa que não foi fornecido, não que o preço é zero.

`inputTokensThreshold` é um limite inteiro inclusivo de tokens de entrada. A primeira camada começa em `0`; cada limite subsequente deve ser estritamente maior que o anterior. A camada aplicável é aquela com o limite mais alto que não excede a contagem de tokens de entrada. `discount` é uma fração de `0` a `1` aplicada a todos os preços naquela camada: por exemplo, `0.2` aplica um desconto de 20% aos preços listados. Envie os preços completos e o desconto separadamente.
