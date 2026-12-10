---
{title: Provedores,linkTitle: Provedores,weight: 20,group: Partners,sourceHash: 9fb97dbac7bafce3,aliases: [/docs/pt-br/partners/providers.html]}
---

# Provedores

O protocolo OpenProvider da AIVAX permite que provedores de inferência descrevam seus endpoints de modelo e ofereçam serviços à AIVAX. Esta integração destina-se a organizações que operam serviços de inferência; é separada do [programa de parceiros de conta gerenciada](/docs/pt-br/partners/partners.md).

## Inscrição

Para oferecer seus modelos, entre em contato com a equipe da AIVAX através da [página de contato](https://aivax.net/contact/) ou por e-mail para [wm@aivax.net](mailto:wm@aivax.net). Inclua sua organização, site, os modelos que você oferece, transportes de API suportados e informações de contato. A equipe analisará a integração e coordenará o processo de integração (onboarding). Inscrever-se ou retornar um catálogo válido não garante aceitação ou publicação.

Durante a integração, forneça o URL completo do catálogo HTTPS e uma chave de API emitida pelo provedor para que a AIVAX use tanto para o catálogo quanto para as solicitações de inferência. Mantenha a chave confidencial e coordene alterações no URL ou na chave com a equipe da AIVAX. Não incorpore credenciais em nenhum URL.

A AIVAX pode restringir quais tags de provedor, modelos públicos da AIVAX e hosts um parceiro pode listar. Se uma tag de provedor ou um host no perfil do provedor não for permitido, suas ofertas serão omitidas. Um modelo ou host de inferência não aprovado afeta apenas o modelo ou endpoint correspondente.

## Servir seu catálogo

A AIVAX solicita a URL configurada com `GET`, `Authorization: Bearer <chave-emitida-pelo-provedor>` e `Accept: application/json`. Retorne HTTP `200` com `Content-Type: application/json` e o snapshot completo do catálogo descrito abaixo.

Cada snapshot bem-sucedido substitui o snapshot anterior, em vez de mesclá-lo com ele. Inclua todas as ofertas que deseja manter. Para retirar todas as suas ofertas, retorne um snapshot válido com `"models": []`.

Para cada nome de modelo (`name`), use o identificador de integração fornecido pela AIVAX durante a integração. Ele pode diferir tanto do ID público do modelo da AIVAX quanto do ID que seu endpoint aceita. Um nome que não corresponde a um identificador de integração não adiciona um modelo nem uma oferta. Cada modelo deve ter pelo menos um endpoint. Defina `modelName` se seu endpoint aceitar um ID diferente; caso contrário, a AIVAX enviará o identificador de integração.

O `url` do endpoint deve ser um URL base de API HTTPS sem credenciais, query string ou fragmento. O `transport` deve ser `chatcompletions` ou `responses`.

O [OpenProvider v1 JSON Schema](https://docs.aivax.net/schemas/openproviders/v1.json) descreve o contrato estrutural. Além disso, os limites de preço devem começar em zero e aumentar estritamente, e as tags de roteamento devem ser únicas por modelo. A validação apenas do JSON Schema não pode verificar essas regras transversais entre campos.

Responda dentro de 20 segundos e mantenha todo o snapshot com tamanho igual ou inferior a 3 MiB. Cada preço listado deve ser no máximo 1.000 USD por milhão de tokens.

## Solicitações de inferência

A AIVAX envia tráfego de inferência para o `url` do endpoint usando a mesma chave emitida pelo provedor: `Authorization: Bearer <chave-emitida-pelo-provedor>` e `Content-Type: application/json`. Para `chatcompletions`, a AIVAX faz uma requisição POST com um corpo OpenAI Chat Completions para `<url>/chat/completions`; para `responses`, ela faz uma requisição POST com um corpo OpenAI Responses para `<url>/responses`. Quando o `url` já termina com esse caminho, a AIVAX o usa conforme está. As requisições podem ser redirecionadas, portanto responda ao URL configurado diretamente.

## Campos de solicitação e streaming

A AIVAX sempre solicita um stream do seu endpoint, mesmo quando o cliente pede à AIVAX uma resposta não transmissiva (não-streaming). Implemente streaming para todos os endpoints que você listar.

| Transport | Campos que a AIVAX envia |
|---|---|
| `chatcompletions` | `stream: true` e `stream_options: { "include_usage": true }`. Inclua o uso de tokens no chunk final de uso quando disponível. |
| `responses` | `stream: true` e `store: false`, sem `stream_options`. Inclua o uso de tokens em `response.completed` quando disponível. |

Retorne `text/event-stream`. Coloque cada payload JSON em uma única linha `data:`; a AIVAX não reassembla JSON dividido em linhas SSE. Envie o marcador normal de fim de stream ou evento de conclusão para seu transporte, depois feche o corpo da resposta. O marcador `[DONE]` do Chat Completions não fecha o corpo por si só. Inclua contagens de tokens em cache quando disponíveis. Se as contagens de tokens estiverem ausentes, a AIVAX poderá estimar o uso.

Ferramentas e saída estruturada aparecem apenas quando a solicitação as exige. Solicitações habilitadas para ferramentas podem incluir `tools` e `tool_choice: "auto"`. Um esquema de saída estruturada usa `response_format` no Chat Completions e `text.format` nas Responses. Em solicitações de raciocínio, as Responses podem receber `reasoning.effort` com `reasoning.summary: "auto"` em vez de `reasoning_effort`.

## Como suas ofertas são selecionadas

Uma vez que a AIVAX ativa uma oferta aprovada, os clientes podem incluir sua tag de roteamento em sua lista de [provedores permitidos](/docs/pt-br/inference/routing/setup-routing.md). Cada endpoint é endereçável por uma tag de roteamento: `openproviders.<uniqueTag>` para um endpoint sem `tag`, e `openproviders.<uniqueTag>.<tag>` para um endpoint com tag, como `openproviders.example-provider.priority`. O endpoint também deve ser elegível para a preferência de roteamento da solicitação.

## Camadas Flex e Priority

| Camada | Quando usá-la | Catalog `tag` |
|---|---|---|
| Standard | Seu serviço online regular, com o preço e desempenho que a maioria dos clientes deve obter por padrão. | Omita `tag` ou defina como `null`. |
| Flex | Uma oferta de menor preço para cargas de trabalho que podem tolerar latência ou capacidade mais variáveis. | `flex` (`batch` é um alias). |
| Priority | Uma oferta separada para cargas de trabalho sensíveis à latência, por exemplo, um endpoint com capacidade reservada ou respostas mais rápidas. | `priority` (`fast`, `ultrafast` e `lowlatency` são aliases). |

Dentro de cada etapa da lista de provedores permitidos do cliente, `Balanced` prefere endpoints Standard elegíveis. Ele considera Flex ou Priority quando nenhum endpoint Standard elegível corresponde a essa etapa. Os clientes também podem listar a tag completa da camada explicitamente. Outras preferências de roteamento podem selecionar qualquer camada: `Cheapest` pode favorecer uma oferta Flex de menor preço, enquanto `Fastest` classifica primeiro por throughput e não garante que uma oferta Priority vença.

Uma tag de camada não adiciona `service_tier` ao corpo da solicitação nem altera o transporte. Especificamente, `batch` ainda é um endpoint de streaming online, não uma API de job em lote. Configure o URL do endpoint ou o `modelName` upstream para que as solicitações alcancem a camada de serviço que você anunciou.

## Erros do provedor

Use um status HTTP que descreva o que deu errado se puder rejeitar a solicitação antes do início do streaming. Retorne um erro JSON claro em vez de retornar `200` com uma mensagem de erro como saída do modelo. Uma vez que o streaming começou, relate uma falha de geração usando o formato de erro do transporte, não como texto do assistente.

| Status HTTP | Quando retorná-lo | Efeito na qualidade do provedor |
|---|---|---|
| `400` | A solicitação está malformada ou contém parâmetros inválidos ou não suportados. | Sem penalidade automática. |
| `413` | O corpo da solicitação é muito grande. | Sem penalidade automática. |
| `401`, `403` | A credencial está ausente ou é inválida (`401`), ou é válida mas não autorizada a usar este endpoint ou modelo (`403`). | Penalizado. |
| `402` | A conta que chama tem crédito insuficiente para usar o serviço. | Penalizado. |
| `429` | O provedor atingiu um limite de taxa, cota ou concorrência. | Penalizado, mesmo se o limite for temporário. |
| `5xx` | O provedor não consegue atender uma solicitação válida, por exemplo, devido a falha do servidor, interrupção temporária ou timeout upstream. | Penalizado. |
| `404`, `405`, `410` | A rota ou o modelo está ausente (`404`), o método não é suportado (`405`) ou o recurso foi permanentemente retirado (`410`). Remova ofertas retiradas do seu catálogo. | Sem penalidade automática apenas pelo status. |
| `408`, `423`, `424`, `426`, `498` | Use `408` se o cliente não terminou de enviar a solicitação a tempo. Use `423`, `424` ou `426` apenas para recurso bloqueado, dependência falhada ou upgrade de protocolo necessário, respectivamente. `498` é não padrão; use `401` para credenciais inválidas. | Sem penalidade automática apenas pelo status. |

Um stream pode falhar mesmo após um HTTP `200`. Um timeout ocioso ou um erro do provedor antes do primeiro token pode reduzir a qualidade do endpoint; um erro de stream que identifica claramente entrada inválida é tratado de forma diferente. Se a AIVAX detectar uma mensagem de erro apresentada como saída do modelo, ela pode excluir o endpoint para a solicitação atual sem reduzir sua qualidade para outras solicitações. A AIVAX pode tentar outro endpoint elegível antes que uma resposta tenha começado; não dependa de failover para substituir conteúdo já transmitido ao cliente.

### Monitoramento de tráfego, status offline e disponibilidade

A AIVAX monitora se as solicitações de inferência são concluídas com sucesso. Um HTTP `2xx` não garante uma resposta bem-sucedida se o stream falhar. Uma solicitação falha nem sempre reduz a qualidade de roteamento do endpoint.

Falhas repetidas do provedor podem fazer com que um endpoint pare de receber novas solicitações temporariamente, mesmo enquanto sua oferta permanece no catálogo.

`performanceMetrics.uptime` é a fração de disponibilidade que você reporta para o endpoint. Relate uma parcela representativa de verificações de serviço bem-sucedidas durante seu período de medição (`0.9941` significa `99,41%`), ou omita-o se não tiver uma medição confiável. A AIVAX pode usar o valor relatado ao comparar ofertas elegíveis. Este número é separado da disponibilidade observada pela AIVAX em seu próprio tráfego. Uma alta disponibilidade relatada não impede que a AIVAX trate temporariamente o endpoint como offline.

## Snapshot de exemplo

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

Este exemplo assume um URL de catálogo em `https://api.example.com`, como `https://api.example.com/catalog`. Substitua os URLs de exemplo pelos seus próprios URLs e o placeholder do modelo pelo identificador de integração fornecido pela AIVAX. O nome do provedor, tag única, site, ícone, política de privacidade e termos de uso identificam seu serviço. O nome tem no máximo 100 caracteres e não pode conter dois pontos ou caracteres de controle. A tag única tem no máximo 64 caracteres e usa letras minúsculas, dígitos e hífens simples entre eles. Os identificadores de modelo têm no máximo 256 caracteres sem espaços em branco. `dataSharing` e `dataProcessingAgreement` são URLs opcionais de documentos legais. `usageData` e seu saldo `availableCredits` são opcionais; o saldo está na moeda do provedor, não necessariamente em USD.

## Metadados do endpoint

- `dataCollection` é sua classificação declarada de manipulação de dados: `Zero`, `PromptNoTraining`, `PromptWithTraining`, `PromptWithPublishing` ou `Unknown`. Omite-a ou use `null` quando não declarada. Declare `Zero` apenas se o endpoint não retiver prompts. A AIVAX usa essa declaração para tornar o endpoint elegível para roteamento de retenção zero de dados (ZDR).
- `tag` é um rótulo opcional do endpoint: `batch`, `flex`, `priority`, `fast`, `ultrafast` ou `lowlatency`. Também pode ser `null`. A tag `batch` seleciona o grupo Flex; ela não altera o transporte do endpoint para uma API em lote. Uma tag omitida ou nula produz a tag de roteamento `openproviders.<uniqueTag>`; outra tag produz `openproviders.<uniqueTag>.<tag>`. As tags resultantes devem ser únicas dentro de cada modelo.
- `technicalInformation.inputContextWindow` e `outputContextWindow` são limites de tokens positivos independentes, não valores para somar. `quantization` e `region` são strings opcionais ou `null`; a quantização tem no máximo 64 caracteres e a região é um código de país ASCII de duas letras.
- `performanceMetrics` é opcional, e cada métrica pode ser omitida. `throughput` é tokens de saída por segundo, `latency` é segundos até o primeiro token e `uptime` é uma fração de 0 a 1. Forneça medições que representem seu serviço atual.

Todos os URLs no snapshot usam HTTPS e não devem conter credenciais.

## Preços

Cada endpoint tem uma matriz `pricing` de camadas. Todos os preços são valores não negativos em USD por milhão de tokens antes do desconto. `inputPerMillionTokens` e `outputPerMillionTokens` são obrigatórios. `cachedInputPerMillionTokens` e `audioPricingPerMillionTokens` são opcionais e podem ser `null`: um preço omitido ou nulo significa que não foi fornecido, não que o preço seja zero.

`inputTokensThreshold` é um limite inteiro inclusivo de tokens de entrada. A primeira camada começa em `0`; cada limite subsequente deve ser estritamente maior que o anterior. A camada aplicável é aquela com o limite mais alto que não excede a contagem de tokens de entrada. `discount` é uma fração de `0` a `1` aplicada a todos os preços naquela camada: por exemplo, `0.2` aplica um desconto de 20% aos preços listados. Envie os preços completos e o desconto separadamente.
