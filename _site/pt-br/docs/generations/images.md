Source: https://docs.aivax.net/pt-br/docs/generations/images.html

# Geração de Imagens

Use a Geração de Imagens para criar imagens a partir de um prompt de texto em um fluxo de trabalho de aplicativo. Os usos típicos incluem ilustrações rascunho para revisão editorial, mockups de produtos, variações de marketing para testes A/B e arte temporária que um designer refina posteriormente.

Autentique as solicitações com uma chave de API da AIVAX. Consulte [Autenticação](https://docs.aivax.net/pt-br/docs/authentication.md) para orientações de autorização.

## Escolha um modelo

Selecione um modelo de geração de imagem disponível para a conta autenticada. A disponibilidade e as capacidades dos modelos podem mudar, então obtenha as opções atuais da plataforma em vez de depender de uma lista fixa neste guia.

Quando vários modelos estão disponíveis, compare-os por capacidade:

- **Imagens de referência:** apenas alguns modelos aceitam `referenceImages`.
- **Variações:** decida quantas imagens você precisa por prompt; `count` aceita de 1 a 4.
- **Tempo de espera:** as solicitações de imagem em alguns modelos demoram um pouco. Para esses casos, envie a solicitação para `https://direct.inference.aivax.net` e aumente o tempo limite do cliente, conforme descrito em [inferência de longa duração](https://docs.aivax.net/pt-br/docs/overview.md#long-running-inference).

## Gerar uma imagem

Use prompts que descrevam o resultado necessário, em vez de confiar em rótulos visuais vagos. Inclua os detalhes importantes, como o assunto, o ambiente, o enquadramento e qualquer texto que deva estar presente. Uma solicitação pode conter um único prompt ou um array de prompts. Cada prompt gera `count` imagens, e seus URLs retornam agrupados por prompt de entrada.

Controle a saída com estes campos opcionais:

- `size`: as dimensões da imagem, seja como uma string `"1024x1024"` ou como `{ "width": 1024, "height": 1024 }`. O padrão é 1080×1920. O modelo pode ajustar o tamanho para uma dimensão que suporte.
- `format`: `png`, `jpeg` ou `webp`. Quando omitido, a imagem mantém o formato produzido pelo modelo.
- `quality`: um inteiro que define a qualidade de codificação do `jpeg` ou `webp`. Não tem efeito sobre `png`. Quando a imagem é convertida e `quality` é omitido, usa-se 90.

Cada grupo de prompt retorna `images`, os URLs das imagens entregues, e `outputs`, uma entrada por imagem solicitada na ordem da solicitação. Cada entrada possui o `url` da imagem, o `cost` cobrado por ela e, quando falhou, uma mensagem de `error` com um URL `null`. O `cost` do grupo é a soma cobrada para aquele prompt. Uma solicitação pode ser bem-sucedida com algumas imagens falhas, então verifique `outputs`.

Forneça imagens de referência quando o modelo selecionado as suportar e a saída deve seguir um assunto, estilo ou composição existentes. Cada entrada é um URL HTTP(S) público ou um URI de dados base64 do tipo `data:image/png`, `data:image/jpeg`, `data:image/webp` ou `data:image/gif`. Consulte [Preços e limites](#pricing-limits-and-errors) para os limites de solicitação. As referências orientam o resultado; elas não garantem a preservação da identidade, então inspecione a saída antes de publicar.

Trate os ativos gerados como rascunhos e revise-os quanto à precisão, adequação à marca e conteúdo não intencional antes do lançamento. Quando o primeiro resultado está próximo, mas não está correto, itere ajustando um elemento de cada vez — detalhe do assunto, composição, restrição de estilo — em vez de reescrever todo o prompt de uma vez.

A referência incorporada é a fonte da verdade para a forma da solicitação, as opções suportadas e os campos de resposta.

[API endpoint reference](https://inference.aivax.net/apidocs?embed=iframe&embed-endpoint=Generate%20images)

Para permitir que um agente ou IDE compatível com MCP gere imagens sem chamar este endpoint diretamente, use o [Media generation MCP](https://docs.aivax.net/pt-br/docs/mcp-utilities/media-generation-mcp.md). Para uma configuração do Claude Code, consulte [gerar imagens no Claude Code com um servidor MCP](https://aivax.net/blog/generate-images-and-speech-from-claude-code-with-mcp/).

## Geração assíncrona

Adicione `"async": true` para colocar a geração em fila em vez de manter a solicitação aberta. A API responde com HTTP `202` e um ID, e você busca o resultado armazenado mais tarde ou recebe um webhook quando estiver concluído. Consulte [Gerações assíncronas](https://docs.aivax.net/pt-br/docs/inference/batch/async-generations.md).

```json
{
  "input": "Um gatinho brincando com uma bola",
  "model": "@alibaba/wan-image-2.7-pro",
  "async": true
}
```

## Preços e limites {#pricing-limits-and-errors}

Consulte [Preços de geração de imagem](https://docs.aivax.net/pt-br/docs/pricing/product-pricing.md#image-generation) e o [limite diário compartilhado](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#built-in-tools-and-web-search).

A API REST aceita até 16 imagens de referência por solicitação. O catálogo de modelos de imagem relata um limite específico do modelo `maxReferenceImages`; zero significa que o modelo não aceita referências. Use o menor dos dois limites para evitar uma rejeição do provedor. Cada URI de dados pode conter até 8 MB de dados de imagem. A largura e a altura de saída devem ser entre 64 e 4096 pixels; `quality` deve ser um inteiro de 1 a 100.

Se uma solicitação falhar, revise o problema de validação relatado antes de tentar novamente.
