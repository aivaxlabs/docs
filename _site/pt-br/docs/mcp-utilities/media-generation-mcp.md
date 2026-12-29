Source: https://docs.aivax.net/pt-br/docs/mcp-utilities/media-generation-mcp.html

# MCP de geração de mídia

O MCP de geração de mídia oferece a um cliente MCP hospedado geração de imagens e geração de fala (texto para fala). Use-o quando um agente, IDE, assistente de desktop ou ambiente de automação precisar criar imagens ou áudio falado sem chamar as APIs de geração diretamente ou executar inferência de modelo AIVAX.

A AIVAX hospeda este servidor MCP e realiza as gerações para a conta autenticada. As ferramentas usam os mesmos modelos, cobrança e limites aplicáveis de [Geração de Imagens](https://docs.aivax.net/pt-br/docs/generations/images.md) e [Geração de Fala](https://docs.aivax.net/pt-br/docs/generations/speech.md).

Com as ferramentas habilitadas, um cliente pode:

- listar modelos de imagem ou fala disponíveis;
- gerar imagens a partir de um prompt;
- sintetizar fala e receber uma URL de MP3.

## Endpoint

Este é o endereço HTTP Streamable para o MCP de geração de mídia. Aponte um cliente MCP confiável para cá quando ele deve criar imagens ou fala para uma conta AIVAX.

```text
https://inference.aivax.net/v1/mcp/media-generation
```

Autentique as solicitações com uma chave de API da conta:

```text
Authorization: Bearer <AIVAX_API_KEY>
```

Para tipos de chave e opções de autenticação, consulte [Autenticação](https://docs.aivax.net/pt-br/docs/authentication.md).

## Exemplo de configuração

A configuração do cliente informa ao cliente MCP onde se conectar e quais ferramentas habilitar. O formato exato depende do cliente; para o Claude Code, consulte [como gerar imagens no Claude Code com este MCP](https://aivax.net/blog/generate-images-and-speech-from-claude-code-with-mcp/). Use o exemplo a seguir quando o cliente deve ver todas as ferramentas:

```json
{
  "servers": {
    "aivax-media": {
      "type": "http",
      "url": "https://inference.aivax.net/v1/mcp/media-generation",
      "headers": {
        "Authorization": "Bearer <AIVAX_API_KEY>",
        "X-Mcp-Enabled-Tools": "list_models, generate_image, generate_speech"
      }
    }
  }
}
```

Depois que o cliente se conectar, ele poderá descobrir e chamar as ferramentas habilitadas por meio dos métodos padrão do MCP `tools/list` e `tools/call`.

## Selecione quais ferramentas são expostas

`X-Mcp-Enabled-Tools` é um cabeçalho de solicitação opcional. Use-o quando um cliente deve ver apenas geração de imagens, apenas geração de fala ou um conjunto menor de ferramentas.

Forneça uma lista de permissão separada por vírgulas contendo qualquer um de `list_models`, `generate_image` e `generate_speech`.

Exponha apenas geração de imagens:

```text
X-Mcp-Enabled-Tools: list_models, generate_image
```

Exponha apenas geração de fala:

```text
X-Mcp-Enabled-Tools: list_models, generate_speech
```

Se o cabeçalho for omitido, todas as ferramentas são expostas. Mantenha `list_models` habilitado junto com uma ferramenta de geração para que o agente possa descobrir nomes de modelo válidos. Clientes MCP podem armazenar em cache a descoberta de ferramentas, portanto reconecte ou atualize o servidor após alterar este cabeçalho.

## Ferramentas

Estas são as operações que o servidor pode expor. Chame uma quando o cliente precisar de uma lista de modelos, uma imagem ou áudio falado.

### `list_models`

`list_models` lista os modelos disponíveis para geração de imagens ou geração de fala. Use-o antes de uma chamada de geração quando o agente precisar de um nome de modelo válido, uma descrição ou preços.

Cada resultado inclui a descrição e o preço do modelo. Modelos de imagem também informam um limite de imagem de referência informativo; zero significa que referências não são suportadas. A ferramenta `generate_image` aceita um número limitado de referências (consulte [Preços e limites](#pricing-and-limits)); o provedor pode rejeitar solicitações que excedam o limite do modelo.

Entrada:

| Campo | Tipo | Obrigatório | Descrição |
| --- | --- | --- | --- |
| `type` | string | Sim | `image` para listar modelos de geração de imagens, ou `audio` para listar modelos de geração de fala. |

Exemplo de argumentos:

```json
{
  "type": "audio"
}
```

A ferramenta retorna a lista de modelos como texto MCP. Use o nome do modelo retornado como o argumento `model` da ferramenta de geração correspondente. Chamar esta ferramenta não tem custo.

### `generate_image`

`generate_image` cria imagens a partir de um prompt e retorna suas URLs. Consulte [Preços e limites](#pricing-and-limits) para a contagem por chamada. Use-o quando o cliente precisar de imagens e já tiver um nome de modelo de imagem de `list_models`.

Entrada:

| Campo | Tipo | Obrigatório | Descrição |
| --- | --- | --- | --- |
| `prompt` | string | Sim | Uma descrição não vazia da imagem a ser gerada. |
| `model` | string | Sim | Um nome de modelo de imagem retornado por `list_models` com `type` definido como `image`. Não diferencia maiúsculas e minúsculas. |
| `count` | integer | Não | Quantas imagens gerar, de 1 a 4. O padrão é 1. |
| `reference_images` | array of strings | Não | URLs públicas de imagens que orientam o resultado em modelos que suportam referências. Consulte [Preços e limites](#pricing-and-limits). |
| `size` | string | Não | Tamanho de saída como `<width>x<height>`, como `1024x1024`. Cada lado de 64 a 4096 pixels. O padrão é 1080x1920. |
| `format` | string | Não | `png`, `jpeg` ou `webp`. O padrão é o formato produzido pelo modelo. |
| `quality` | integer | Não | Qualidade de codificação de 1 a 100 para `jpeg` e `webp`. |

Exemplo de argumentos:

```json
{
  "prompt": "A flat illustration of a lighthouse at dusk, warm palette, no text",
  "model": "<IMAGE_MODEL_NAME>",
  "count": 2
}
```

A ferramenta retorna texto MCP com:

- a URL e o custo de cada imagem gerada;
- o erro de cada imagem com falha;
- o custo total.

Imagens com falha não são cobradas. As URLs são publicamente acessíveis, portanto qualquer pessoa com uma URL pode abrir a imagem. Baixe e armazene as imagens se o seu fluxo de trabalho precisar mantê-las sob seu próprio controle de acesso.

Para orientação sobre prompts e comportamento de imagens de referência, consulte [Geração de Imagens](https://docs.aivax.net/pt-br/docs/generations/images.md).

### `generate_speech`

`generate_speech` sintetiza fala a partir de texto e retorna a URL do áudio MP3 gerado. Use-o quando o cliente precisar de áudio falado e já tiver um nome de modelo de fala de `list_models`.

Entrada:

| Campo | Tipo | Obrigatório | Descrição |
| --- | --- | --- | --- |
| `input` | string | Sim | O texto não vazio a ser sintetizado. |
| `model` | string | Sim | Um nome de modelo de fala retornado por `list_models` com `type` definido como `audio`. Não diferencia maiúsculas e minúsculas. |
| `voice` | string | Não | Uma voz suportada pelo modelo selecionado. A voz padrão do modelo é usada quando omitida. |
| `instructions` | string | Não | Orientação sobre tom, emoção ou ritmo para a fala gerada. |

Exemplo de argumentos:

```json
{
  "input": "Your order has shipped and should arrive on Thursday.",
  "model": "<SPEECH_MODEL_NAME>",
  "instructions": "Friendly and calm, moderate pace."
}
```

A ferramenta retorna a URL do áudio MP3 como texto MCP. A URL é publicamente acessível, portanto qualquer pessoa com ela pode reproduzir o áudio.

Ao contrário da API de Geração de Fala, a ferramenta retorna apenas uma URL de MP3, não áudio em linha ou outros formatos. Converta o arquivo baixado se o seu fluxo de trabalho precisar de WAV ou OGG.

As vozes diferem por modelo de fala. Para orientação sobre seleção de voz e preparação de texto, consulte [Geração de Fala](https://docs.aivax.net/pt-br/docs/generations/speech.md).

## Preços e limites {#pricing-and-limits}

A ferramenta `generate_image` aceita URLs públicas de imagens de referência HTTP(S) por chamada, sujeitas ao limite da ferramenta em [Limites do MCP de geração de mídia](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#media-generation-mcp) e ao limite do modelo informado por `list_models`; use o menor dos dois limites. Data URIs não são aceitas.

As chamadas de geração usam os mesmos preços e cotas das APIs de geração, e a AIVAX cobra a conta autenticada. Consulte as referências abaixo para tarifas e cotas:

- [Preços de geração de imagens](https://docs.aivax.net/pt-br/docs/pricing/product-pricing.md#image-generation) e [Limites do MCP de geração de mídia](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#media-generation-mcp) para `generate_image`.
- [Geração de Fala](https://docs.aivax.net/pt-br/docs/generations/speech.md#pricing-limits-and-errors) para `generate_speech`.
- [Preços](https://docs.aivax.net/pt-br/docs/pricing/product-pricing.md) para regras gerais de cobrança.

É necessário um saldo positivo na conta para usar estas ferramentas.

## Orientação de segurança

Use esta orientação antes de conectar um cliente ou publicar um arquivo gerado. O MCP é executado com a sua chave de API, e as URLs de mídia que ele retorna são públicas.

- Use o MCP apenas a partir de clientes confiáveis.
- Mantenha a chave de API no armazenamento seguro de segredos do cliente.
- Não coloque a chave em controle de código-fonte, código do lado do navegador, prompts compartilhados ou logs.

As URLs de mídia geradas são públicas. Não gere imagens ou áudio contendo informações pessoais, confidenciais ou de outra forma sensíveis, a menos que o fluxo de trabalho leve em conta essa exposição. Revise os ativos gerados quanto à precisão e adequação antes de publicá-los.
