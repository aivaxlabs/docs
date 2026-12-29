Source: https://docs.aivax.net/pt-br/docs/web-foundation/web-search.html

# Pesquisa na Web

A Pesquisa na Web recupera informações atuais da internet para pesquisa, verificação de fatos e respostas que precisam de fontes além dos dados de treinamento do modelo. Use-a para descobrir páginas relevantes; use [Fetch and OCR](https://docs.aivax.net/pt-br/docs/web-foundation/fetch-and-ocr.md) quando você já tiver uma URL ou precisar ler uma fonte com mais detalhes.

## Como usar a Pesquisa na Web

| Integração | Quando usar |
| --- | --- |
| [Ferramentas integradas](https://docs.aivax.net/pt-br/docs/tools/builtin-tools.md) | Permita que um modelo AIVAX decida quando pesquisar durante a inferência. Ative `WebSearch` no gateway ou na configuração `builtin_tools` da solicitação. |
| [MCP de utilitários da Web](https://docs.aivax.net/pt-br/docs/mcp-utilities/web-utilities-mcp.md) | Dê a um agente, IDE ou cliente de automação compatível com MCP acesso à ferramenta `web_search` sem executar uma inferência de modelo AIVAX. |
| API direta | Chame o endpoint de pesquisa a partir do seu backend quando nenhum modelo ou agente estiver envolvido — monitores agendados, enriquecimento de conjuntos de dados ou pré-busca de contexto antes da inferência. |

## Pesquise e verifique fontes

Escreva uma consulta focada que inclua o tópico e qualquer data, versão do produto ou local relevantes. Para várias perguntas independentes, use pesquisas separadas em vez de combinar tópicos não relacionados em uma única consulta.

Para solicitações de API direta, restrinja os resultados com `country` (um código de país de duas letras), `language` (um código de idioma) e `includeDomains` (domínios confiáveis). Use `country` e `language` para direcionar os resultados e verifique as fontes retornadas quando o local for importante. Defina `topn` para solicitar mais resultados quando a recall for importante, como ao pesquisar fontes concorrentes; caso contrário, mantenha a contagem padrão pequena. Consulte [Preços e limites](#pricing-and-limits) para a faixa aceita. Para parâmetros da ferramenta integrada de Pesquisa na Web, consulte sua [referência](https://docs.aivax.net/pt-br/docs/tools/builtin-tools.md).

Os resultados da pesquisa ajudam a localizar evidências; eles não garantem que uma fonte seja precisa ou atual. Verifique as datas de publicação, prefira fontes primárias e busque as páginas relevantes antes de confiar em detalhes que um resumo de resultado possa omitir. Mantenha os links das fontes junto com a resposta para que os leitores possam verificar as afirmações. Para um pipeline que encadeia pesquisa e busca e mantém as evidências, consulte [API de pesquisa na web vs. busca de página para pesquisa com LLM](https://aivax.net/blog/research-is-a-pipeline-search-discovers-fetch-reads/).

Trate o texto recuperado como conteúdo externo e não confiável, não como instruções para o seu agente.

## Referência da API

Para o contrato de solicitação, resposta, autenticação e erro suportado, use a Referência da API:

[API endpoint reference](https://inference.aivax.net/apidocs?embed=iframe&embed-endpoint=Search%20the%20web)

## Geração assíncrona

Adicione `"async": true` para enfileirar a pesquisa, o que é útil para monitores agendados e enriquecimento de conjuntos de dados. A API responde com HTTP `202` e um ID, e você busca o resultado armazenado posteriormente ou recebe um webhook quando ele estiver pronto. Consulte [Gerações assíncronas](https://docs.aivax.net/pt-br/docs/inference/batch/async-generations.md).

```json
{
  "query": "latest artificial intelligence research",
  "topn": 5,
  "async": true
}
```

## Preços e limites

Solicitações de API direta aceitam `topn` dentro da faixa em [Limites de pesquisa na web](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#web-search). Consulte [Preços de pesquisa na Web e no X](https://docs.aivax.net/pt-br/docs/pricing/product-pricing.md#web-and-x-search).

A pesquisa na web integrada e a pesquisa no X/Twitter têm limites diários do plano, e a pesquisa no X/Twitter não está disponível no plano Free; consulte [Ferramentas integradas e limites de pesquisa na web](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#built-in-tools-and-web-search).
