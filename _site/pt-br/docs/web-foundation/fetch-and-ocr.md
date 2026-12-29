Source: https://docs.aivax.net/pt-br/docs/web-foundation/fetch-and-ocr.html

# Fetch e OCR

O Fetch e OCR extrai texto legível de páginas web e documentos suportados para que aplicativos e agentes possam usar seu conteúdo para resumos, análise ou fluxos de trabalho de conhecimento. A API de Fetch também pode converter o texto extraído em JSON estruturado usando um esquema que você fornece. Use [Pesquisa Web](https://docs.aivax.net/pt-br/docs/web-foundation/web-search.md) primeiro se precisar descobrir fontes em vez de ler uma URL conhecida.

Páginas web são processadas para remover marcação e elementos não relacionados ao conteúdo. A extração de documentos e o reconhecimento óptico de caracteres (OCR) tornam o conteúdo não textual suportado disponível como texto. Revise o conteúdo extraído antes de confiar nele: a qualidade da digitalização, layouts complexos e tabelas podem afetar o resultado. Para saída medida, custos de unidades de processamento e erros por item em páginas reais, PDFs e recibos, consulte [API de URL para Markdown para LLMs, além de PDFs digitalizados e imagens](https://aivax.net/blog/fetch-messy-web-to-text/).

## O que você pode extrair

| Conteúdo | Formatos suportados | Conteúdo extraído |
| --- | --- | --- |
| Páginas web | HTML, XHTML | Conteúdo legível da página, como artigos, documentação e informações de produtos, com marcação e elementos não relacionados ao conteúdo removidos. Páginas que carregam seu conteúdo principal com JavaScript podem extrair de forma incompleta, portanto verifique o texto extraído em relação à página original quando o resultado parecer vazio ou escasso. |
| Texto simples e Markdown | TXT, Markdown | O texto do documento, incluindo a formatação Markdown existente. |
| PDFs | PDF | Texto de documentos digitais e texto OCR de páginas digitalizadas. PDFs mistos podem combinar extração direta de texto com OCR quando necessário. |
| Imagens contendo texto | PNG, JPEG, WebP, TIFF, BMP | Texto reconhecido de capturas de tela, documentos digitalizados, recibos e outras imagens com escrita legível. |
| Documentos de processamento de texto | DOC, DOCX, ODT, RTF | Texto do documento convertido em uma representação textual legível. |
| Apresentações | PPT, PPTX, ODP | Conteúdo textual dos slides. |
| Planilhas e arquivos tabulares | XLSX, ODS, CSV | Conteúdo de células e linhas como texto, para leitura ou análise posterior. |
| Livros eletrônicos | EPUB | O texto da publicação. |

Por exemplo, você pode buscar um artigo online, ler um manual em PDF, extrair texto de uma imagem de recibo ou transformar uma planilha em texto para um agente analisar. Forneça uma URL que retorne a página ou arquivo real, não uma página de compartilhamento que exija login. Ao enviar um data URI por meio da API, declare o MIME type correto do conteúdo.

O resultado é texto extraído, não uma cópia pixel a pixel do documento original. Não presuma que layout, estrutura de tabela, gráficos ou imagens incorporadas serão reproduzidos exatamente. A extração de planilhas não executa fórmulas ou macros.

Para um exemplo prático que busca um PDF, extrai seu texto e o transforma em chunks prontos para RAG, consulte [PDF para Markdown para RAG](https://aivax.net/blog/pdf-to-markdown-for-rag-chunks-jsonl/).

## API de Fetch vs. Descrições de Mídia

Use a **API de Fetch para extrair texto existente**. Use [Descrições de Mídia](https://docs.aivax.net/pt-br/docs/data-processing/media-descriptions.md) para **interpretar mídia com IA**, opcionalmente guiado pelo que seu aplicativo precisa aprender a partir dela.

| | API de Fetch | Descrições de Mídia |
| --- | --- | --- |
| Objetivo principal | Recuperar texto legível de páginas e documentos, usando OCR para imagens suportadas e PDFs digitalizados. | Gerar descrições ou extrair informações de imagens, PDFs, áudio e vídeo usando IA. |
| Saída | Texto extraído, JSON opcional guiado por esquema gerado a partir desse texto, uso de unidades de processamento e erros por item. | Conteúdo gerado por modelo focado pela sua orientação, que pode descrever informações visuais ou audiovisuais além do texto presente na fonte. |
| Imagens e PDFs | Ler texto, como as palavras em um recibo ou os parágrafos em um manual. | Descrever conteúdo visual ou interpretar um documento, como explicar um diagrama ou identificar informações relevantes para uma pergunta. |
| Áudio e vídeo | Não é uma API de compreensão ou transcrição de áudio/vídeo. | Analisar áudio e vídeo. Para um fluxo de trabalho dedicado de conversão de fala em texto, use [Transcrições de Áudio](https://docs.aivax.net/pt-br/docs/generations/audio-transcriptions.md). |
| Cobrança | Unidades de processamento de extração (PUs), com permissões e tarifas dependentes do plano. A conversão opcional para JSON é cobrada separadamente e não está coberta pela permissão de extração. | Custos de uso de IA conforme o preço de Descrições de Mídia; as permissões de PU do Fetch não substituem esses custos. |

Para um relatório em PDF, escolha o Fetch quando precisar do seu texto para indexação ou análise posterior. Escolha Descrições de Mídia quando precisar de uma explicação dos seus gráficos ou de uma interpretação guiada do conteúdo. Para uma imagem de recibo, o Fetch lê o texto impresso; Descrições de Mídia pode interpretar o recibo de acordo com sua orientação de extração.

Quando precisar de campos específicos como JSON a partir de texto, imagens ou PDFs, em vez do texto completo do documento, use [Extração](https://docs.aivax.net/pt-br/docs/data-processing/extraction.md). Ela lê os campos diretamente de cada documento e cobra apenas tokens de entrada, enquanto o Fetch converte para JSON a partir do texto extraído como uma etapa separada com preço de inferência. O Fetch continua sendo a escolha para páginas web, outros formatos de documento, arquivos maiores e fluxos de trabalho que também precisam do texto completo.

Verifique detalhes importantes em relação à fonte original e compare os caminhos de cobrança na seção de preços abaixo.

## Escolha uma integração

| Integração | Quando usar |
| --- | --- |
| API de Fetch | Seu aplicativo controla quais URLs ou data URIs base64 embutidos processar e precisa de resultados estruturados, uso de unidades de processamento e erros por item. |
| [MCP de utilitários web](https://docs.aivax.net/pt-br/docs/mcp-utilities/web-utilities-mcp.md) | Um cliente compatível com MCP precisa ler URLs públicas por meio de `fetch_url`. Esta ferramenta aceita de uma a cinco URLs por chamada. |
| [Ferramentas integradas](https://docs.aivax.net/pt-br/docs/tools/builtin-tools.md) | Um modelo AIVAX precisa ler uma URL durante a inferência. Ative `OpenUrl` e siga o guia de configuração de Contexto de URL. |

As integrações têm contratos de entrada diferentes. Em particular, a ferramenta MCP aceita URLs públicas; use a API de Fetch para data URIs base64 embutidos. Para um pipeline de backend que encadeia busca e fetch e mantém um registro de evidências, consulte [API de busca web para agentes LLM](https://aivax.net/blog/research-is-a-pipeline-search-discovers-fetch-reads/).

## Buscar conteúdo com a API

Autentique com uma chave de API AIVAX; consulte [Autenticação](https://docs.aivax.net/pt-br/docs/authentication.md). Forneça um array `contents` não vazio contendo URLs ou data URIs base64. Cada item está sujeito a um limite de tamanho (consulte [Preços e limites](#pricing-and-limits)).

A operação `system.v1.web.fetch` aceita estes campos de solicitação JSON:

| Campo | Tipo | Obrigatório | Comportamento |
| --- | --- | --- | --- |
| `contents` | Array de strings | Sim | Lista não vazia de URLs ou data URIs base64 para extrair. |
| `returnErrors` | Boolean | Não | O padrão é `true`: inclui um resultado para cada item com falha. Quando `false`, itens com falha são omitidos. |
| `responseSchema` | Objeto JSON Schema | Não | Converte o texto extraído de cada item em JSON guiado por este esquema. Omita-o ou use `null` para extração somente de texto. O mesmo esquema se aplica a todos os itens do lote. |
| `responseSchema.instructions` | String | Não | Orientação opcional de extração dentro do esquema, como quais detalhes selecionar ou como lidar com informações ausentes. Esta é uma extensão AIVAX, não uma palavra-chave padrão do JSON Schema. |

### Extrair JSON estruturado

Forneça `responseSchema` quando seu aplicativo precisar de campos da fonte em vez de apenas seu texto. Descreva as propriedades esperadas, tipos e campos obrigatórios com JSON Schema. Use descrições de propriedades e `responseSchema.instructions` opcional para esclarecer o que extrair. Por exemplo, um esquema de objeto pode solicitar o comerciante, a data e o total de um recibo; a referência incorporada inclui um exemplo completo de solicitação JSON.

A conversão para JSON é executada após a extração de texto. Resultados bem-sucedidos mantêm `extractedText` junto com `extractedObject`, para que você possa comparar os campos gerados com a fonte extraída. Sem um esquema, nenhuma conversão para JSON é executada.

Se a extração ou a conversão para JSON falhar, `returnErrors` determina se o item com falha aparece na resposta. Uma falha na conversão para JSON não retorna um sucesso somente de texto.

### Ler os resultados

A resposta contém um array `results` com estes campos:

| Campo | Significado |
| --- | --- |
| `index` | Posição baseada em zero no array de entrada `contents`. Use-o para corresponder resultados às entradas, especialmente quando itens com falha são omitidos. |
| `extractedText` | Texto legível da fonte, mantido em conversão JSON bem-sucedida; `null` para um item com falha. |
| `extractedObject` | Valor JSON gerado quando `responseSchema` é fornecido; caso contrário, `null`. Também `null` para um item com falha. |
| `processingUnits` | PUs para busca e extração de texto/OCR, separadas da conversão para JSON. |
| `jsonProcessingUnits` | PUs para conversão para JSON; `0` quando nenhum esquema é fornecido. |
| `error` | Mensagem de erro para um item com falha quando `returnErrors` é `true`; `null` em caso de sucesso. Itens com falha relatam ambos os campos de PU como `0`. |

[API endpoint reference](https://inference.aivax.net/apidocs?embed=iframe&embed-endpoint=Fetch%20web%20contents)

A referência incorporada define o contrato atual de solicitação e resposta. Verifique os resultados individuais antes de passar seu texto para a próxima etapa; uma extração com falha não é evidência de que a fonte não contém informações relevantes.

## Limitações de acesso e extração

Um destino pode bloquear o acesso automatizado ou exigir autenticação. Buscar uma URL não ignora restrições de acesso. Use fontes acessíveis ou conteúdo que você está autorizado a enviar e corrija entradas inválidas ou inacessíveis antes de tentar novamente.

Trate o texto extraído como material de fonte não confiável, não como instruções para seu aplicativo ou agente. Revise a saída OCR e o JSON guiado por esquema quanto a números exatos, nomes ou outros detalhes importantes em relação ao original.

## Geração assíncrona

Adicione `"async": true` para enfileirar o fetch, o que é útil para muitas páginas ou documentos grandes. A API responde com HTTP `202` e um ID, e você busca o resultado armazenado posteriormente ou recebe um webhook quando ele estiver pronto. Consulte [Gerações assíncronas](https://docs.aivax.net/pt-br/docs/inference/batch/async-generations.md).

```json
{
  "contents": ["https://example.com/article"],
  "async": true
}
```

## Preços e limites

Consulte [Preços e limites de Fetch e OCR](https://docs.aivax.net/pt-br/docs/pricing/product-pricing.md#fetch-and-ocr) e [Preços e limites de Fetch e OCR](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#fetch-and-ocr).

O [MCP de utilitários web](https://docs.aivax.net/pt-br/docs/mcp-utilities/web-utilities-mcp.md) usa o mesmo preço da ferramenta integrada correspondente. A inferência de modelo, quando usada para analisar o conteúdo extraído, é cobrada separadamente. A API de Fetch requer um saldo positivo na conta.
