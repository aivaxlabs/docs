Source: https://docs.aivax.net/pt-br/docs/generations/images.html

# Geração de Imagem

Use a Geração de Imagem para criar imagens a partir de um prompt de texto em um fluxo de trabalho de aplicação. Os usos típicos incluem ilustrações preliminares para revisão editorial, mockups de produtos, variações de marketing para testes A/B e arte de placeholder que um designer refina posteriormente.

Autentique as solicitações com uma chave de API AIVAX. Consulte [Autenticação](https://docs.aivax.net/pt-br/docs/authentication.md) para orientações sobre autorização.

## Escolha um modelo

Selecione um modelo de geração de imagem disponível para a conta autenticada. A disponibilidade e as capacidades dos modelos podem mudar, portanto obtenha as opções atuais na plataforma em vez de depender de uma lista fixa neste guia.

Quando vários modelos estiverem disponíveis, compare-os por capacidade:

- **Imagens de referência:** apenas alguns modelos aceitam `referenceImages`.
- **Variações:** decida quantas imagens você precisa por prompt; consulte [Limites de geração de imagem](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#image-generation) para a faixa aceita de `count`.
- **Tempo de espera:** solicitações de imagem em alguns modelos demoram um pouco. Para esses, envie a solicitação para `https://direct.inference.aivax.net` e aumente o tempo limite do seu cliente, conforme descrito em [inferência de longa duração](https://docs.aivax.net/pt-br/docs/overview.md#long-running-inference).

## Gere uma imagem

Use prompts que descrevam o resultado que você precisa, em vez de depender de rótulos visuais vagos. Inclua os detalhes importantes, como o assunto, o ambiente, o enquadramento e qualquer texto que deva estar presente. Uma solicitação pode conter um único prompt ou um array de prompts. Cada prompt gera `count` imagens, e suas URLs são retornadas agrupadas por prompt de entrada.

Controle a saída com estes campos opcionais:

- `size`: as dimensões da imagem, seja como uma string `"1024x1024"` ou como `{ "width": 1024, "height": 1024 }`. O padrão é 1080×1920. O modelo pode ajustar o tamanho para uma dimensão que ele suporte.
- `format`: `png`, `jpeg` ou `webp`. Quando omitido, a imagem mantém o formato produzido pelo modelo.
- `quality`: um número inteiro que define a qualidade de codificação `jpeg` ou `webp`. Não tem efeito em `png`. Quando a imagem é convertida e `quality` é omitido, 90 é usado.

Cada grupo de prompts retorna `images`, as URLs das imagens entregues, e `outputs`, uma entrada por imagem solicitada na ordem da solicitação. Cada entrada tem uma `url` e o `cost` cobrado por ela. Quando uma imagem falha, sua entrada tem uma URL `null` e uma mensagem de `error`. O `cost` do grupo é a soma cobrada para aquele prompt. Uma solicitação pode ser bem-sucedida com algumas imagens com falha, portanto verifique `outputs`.

Forneça imagens de referência quando o modelo selecionado as suportar e a saída precisar seguir um assunto, estilo ou composição existente. Cada entrada é uma URL HTTP(S) pública ou um data URI base64 `data:image/png`, `data:image/jpeg`, `data:image/webp` ou `data:image/gif`. Consulte [Preços e limites](#pricing-and-limits) para os limites de solicitação. As referências orientam o resultado; elas não garantem a preservação de identidade, portanto inspecione a saída antes de publicar.

Trate os ativos gerados como rascunhos e revise-os quanto à precisão, adequação à marca e conteúdo não intencional antes do lançamento. Quando o primeiro resultado estiver próximo, mas não exatamente certo, itere apertando um elemento de cada vez — detalhe do assunto, composição, restrição de estilo — em vez de reescrever todo o prompt de uma vez.

A referência incorporada é a fonte da verdade para o formato da solicitação, as opções suportadas e os campos de resposta.

[API endpoint reference](https://inference.aivax.net/apidocs?embed=iframe&embed-endpoint=Generate%20images)

Para permitir que um agente ou IDE compatível com MCP gere imagens sem chamar esse endpoint diretamente, use o [MCP de geração de mídia](https://docs.aivax.net/pt-br/docs/mcp-utilities/media-generation-mcp.md). Para uma configuração no Claude Code, consulte [gerar imagens no Claude Code com um servidor MCP](https://aivax.net/blog/generate-images-and-speech-from-claude-code-with-mcp/).

## Geração assíncrona

Adicione `"async": true` para colocar a geração na fila em vez de manter a solicitação aberta. A API responde com HTTP `202` e um ID, e você busca o resultado armazenado posteriormente ou recebe um webhook quando ele estiver pronto. Consulte [Gerações assíncronas](https://docs.aivax.net/pt-br/docs/inference/batch/async-generations.md).

```json
{
  "input": "A kitten playing with a ball",
  "model": "@alibaba/wan-image-2.7-pro",
  "async": true
}
```

<span id="pricing-limits-and-errors"></span>

## Preços e limites

Consulte [Preços de geração de imagem](https://docs.aivax.net/pt-br/docs/pricing/product-pricing.md#image-generation) e o [limite diário compartilhado](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#built-in-tools-and-web-search).

As contagens de imagens de referência estão sujeitas ao limite da API e ao limite específico do modelo `maxReferenceImages` informado pelo catálogo de modelos de imagem; use o menor dos dois limites para evitar uma rejeição pelo provedor. As dimensões de saída e `quality` devem atender às faixas de validação em [Limites de geração de imagem](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#image-generation).

Se uma solicitação falhar, revise o problema de validação informado antes de tentar novamente.
