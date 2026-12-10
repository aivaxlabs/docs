---
{title: Provedores,linkTitle: Provedores,weight: 20,group: Partners,sourceHash: cf99d2d8e4e5d38f,aliases: [/docs/pt-br/partners/providers.html]}
---

# Provedores

O protocolo OpenProvider da AIVAX permite que provedores de inferência descrevam seus endpoints de modelo e ofereçam serviços à AIVAX. Esta integração destina-se a organizações que operam serviços de inferência; é separada do [programa de parceiros de conta gerenciada](/docs/pt-br/partners/partners.md).

## Inscrição

Para oferecer seus modelos, entre em contato com a equipe da AIVAX através da [página de contato](https://aivax.net/contact/) ou envie um e-mail para [wm@aivax.net](mailto:wm@aivax.net). Inclua sua organização, site, os modelos que você oferece, transportes de API suportados e informações de contato. A equipe analisará a integração e coordenará o processo de integração (onboarding). A inscrição ou o envio de um catálogo válido não garante aceitação ou publicação.

Durante o onboarding, forneça a URL completa do catálogo HTTPS e uma chave de API emitida pelo provedor para que a AIVAX possa usá-la tanto para o catálogo quanto para as solicitações de inferência. Mantenha a chave confidencial e coordene quaisquer alterações na URL ou na chave com a equipe da AIVAX. Não incorpore credenciais em nenhuma URL.

A AIVAX pode restringir quais tags de provedor, modelos públicos da AIVAX e hosts um parceiro pode listar. Se uma tag de provedor ou um host no perfil do provedor não for permitido, suas ofertas serão omitidas. Um modelo ou host de inferência não aprovado afeta apenas o modelo ou endpoint correspondente.

## Servir seu catálogo

A AIVAX solicita a URL configurada com `GET`, `Authorization: Bearer <chave-emitida-pelo-provedor>` e `Accept: application/json`. Retorne HTTP `200` com `Content-Type: application/json` e o snapshot completo do catálogo descrito abaixo.

Cada snapshot bem-sucedido substitui o snapshot anterior, em vez de mesclá-lo com ele. Inclua todas as ofertas que deseja manter. Para retirar todas as suas ofertas, retorne um snapshot válido com `"models": []`.

Para cada nome de modelo (`name`), use o identificador de integração fornecido pela AIVAX durante o onboarding. Ele pode diferir tanto do ID do modelo público da AIVAX quanto do ID que seu endpoint aceita. Um nome que não corresponde a um identificador de integração não adiciona um modelo nem uma oferta. Cada modelo deve ter pelo menos um endpoint. Defina `modelName` se seu endpoint aceitar um ID diferente; caso contrário, a AIVAX enviará o identificador de integração.

A URL do endpoint (`url`) deve ser uma URL base de API HTTPS sem credenciais, query string ou fragmento. O `transport` deve ser `chatcompletions` ou `responses`.

O [OpenProvider v1 JSON Schema](https://docs.aivax.net/schemas/openproviders/v1.json) descreve o contrato estrutural. Além disso, os limites de preço devem começar em zero e aumentar estritamente, e as tags de roteamento devem ser únicas por modelo. A validação apenas do JSON Schema não pode verificar essas regras transversais entre campos.

Responda dentro de 20 segundos e mantenha todo o snapshot com tamanho igual ou inferior a 3 MiB. Cada preço listado deve ser no máximo 1.000 USD por milhão de tokens.

## Solicitações de inferência

A AIVAX envia tráfego de inferência para a URL do endpoint com a mesma chave emitida pelo provedor: `Authorization: Bearer <chave-emitida-pelo-provedor>` e `Content-Type: application/json`. Para `chatcompletions`, a AIVAX posta um corpo OpenAI Chat Completions em `<url>/chat/completions`; para `responses`, ela posta um corpo OpenAI Responses em `<url>/responses`. Quando a `url` já termina com esse caminho, a AIVAX a usa conforme está. As solicitações podem ser redirecionadas, portanto, responda diretamente à URL configurada.

## Como suas ofertas são selecionadas

Uma vez que a AIVAX ativa uma oferta aprovada, os clientes podem incluir sua tag de roteamento em sua lista de [provedores permitidos](/docs/pt-br/inference/routing/setup-routing.md). Cada endpoint é endereçável por uma tag de roteamento: `openproviders.<uniqueTag>` para um endpoint sem `tag`, e `openproviders.<uniqueTag>.<tag>` para um endpoint com tag, como `openproviders.example-provider.priority`. O endpoint também deve ser elegível para a preferência de roteamento da solicitação.

As tags `flex` e `batch` usam roteamento flexível e econômico. As tags `priority`, `fast`, `ultrafast` e `lowlatency` usam roteamento de tier prioritário.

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

Este exemplo assume uma URL de catálogo em `https://api.example.com`, como `https://api.example.com/catalog`. Substitua as URLs de exemplo pelas suas próprias URLs e o placeholder do modelo pelo identificador de integração fornecido pela AIVAX. O nome do provedor, tag única, site, ícone, política de privacidade e termos de uso identificam seu serviço. O nome tem no máximo 100 caracteres e não pode conter dois-pontos ou caracteres de controle. A tag única tem no máximo 64 caracteres e usa letras minúsculas, dígitos e hífens simples entre eles. Os identificadores de modelo têm no máximo 256 caracteres sem espaços em branco. `dataSharing` e `dataProcessingAgreement` são URLs opcionais de documentos legais. `usageData` e seu saldo de `availableCredits` são opcionais; o saldo está na moeda do provedor, não necessariamente em USD.

## Metadados do endpoint

- `dataCollection` é sua classificação declarada de manipulação de dados: `Zero`, `PromptNoTraining`, `PromptWithTraining`, `PromptWithPublishing` ou `Unknown`. Omite-o ou use `null` quando não declarado. Declare `Zero` apenas se o endpoint não retiver prompts. A AIVAX usa essa declaração para tornar o endpoint elegível para roteamento de retenção zero de dados (ZDR).
- `tag` é um rótulo opcional do endpoint: `batch`, `flex`, `priority`, `fast`, `ultrafast` ou `lowlatency`. Também pode ser `null`. A tag `batch` seleciona o grupo Flex; ela não altera o transporte do endpoint para uma API de lote. Uma tag omitida ou nula produz a tag de roteamento `openproviders.<uniqueTag>`; outra tag produz `openproviders.<uniqueTag>.<tag>`. As tags resultantes devem ser únicas dentro de cada modelo.
- `technicalInformation.inputContextWindow` e `outputContextWindow` são limites de tokens positivos independentes, não valores a serem somados. `quantization` e `region` são strings opcionais ou `null`; a quantização tem no máximo 64 caracteres e a região é um código de país ASCII de duas letras.
- `performanceMetrics` é opcional, e cada métrica pode ser omitida. `throughput` é tokens de saída por segundo, `latency` é segundos até o primeiro token e `uptime` é uma fração de 0 a 1. Forneça medições que representem seu serviço atual.

Todas as URLs no snapshot usam HTTPS e não devem conter credenciais.

## Preços

Cada endpoint tem uma matriz `pricing` de tiers. Todos os preços são valores não negativos em USD por milhão de tokens antes do desconto. `inputPerMillionTokens` e `outputPerMillionTokens` são obrigatórios. `cachedInputPerMillionTokens` e `audioPricingPerMillionTokens` são opcionais e podem ser `null`: um preço omitido ou nulo significa que não foi fornecido, não que o preço seja zero.

`inputTokensThreshold` é um limite inteiro inclusivo de tokens de entrada. O primeiro tier começa em `0`; cada limite subsequente deve ser estritamente maior que o anterior. O tier aplicável é aquele com o limite mais alto que não excede a contagem de tokens de entrada. `discount` é uma fração de `0` a `1` aplicada a todos os preços naquele tier: por exemplo, `0.2` aplica um desconto de 20% aos preços listados. Envie os preços completos e o desconto separadamente.
