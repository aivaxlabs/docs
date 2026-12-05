Source: https://docs.aivax.net/pt-br/docs/rag/semantic-search.html

# Pesquisa

A pesquisa retorna documentos indexados de uma ou mais coleções. Use a pesquisa gerenciada quando o AIVAX deve armazenar e pesquisar um corpus persistente, ou quando o corpus é grande demais para ser enviado como candidatos em cada solicitação.

O AIVAX realiza pesquisas por meio de três endpoints:

| Endpoint | Caminho | Use-o para | Custo |
| --- | --- | --- | --- |
| Consultar coleções | `POST /api/v2/query` | Encontrar os documentos que melhor respondem a uma pergunta. | Embedding da consulta e, quando usado, reranking. |
| Encontrar documentos semelhantes | `POST /api/v2/query/similar` | Encontrar documentos próximos em significado a um documento que você já possui. | Sem custo de embedding ou reranking. |
| Navegar por documentos | `POST /api/v2/query/browse` | Listar documentos em uma ordem fixa, opcionalmente filtrados, sem relevância. | Sem custo de embedding ou reranking. |

A geração de respostas RAG e as coleções anexadas a um Gateway de IA usam o mesmo mecanismo de recuperação.

Se seu aplicativo já possui as strings dos documentos candidatos, considere o [Reflex](https://docs.aivax.net/pt-br/docs/rag/reflex.md). O Reflex é uma pesquisa sem coleções que classifica documentos fornecidos sem indexação ou armazenamento.

Antes de pesquisar:

1. Adicione [documentos](https://docs.aivax.net/pt-br/docs/rag/documents.md) a uma [coleção](https://docs.aivax.net/pt-br/docs/rag/collections.md).
2. Aguarde a indexação. Apenas documentos indexados são retornados.
3. Compare [pesquisa vetorial com o pipeline RAG completo](https://aivax.net/blog/a-vector-database-is-not-a-rag-system/) antes de decidir o que construir.

## Consultar coleções

Use este endpoint para encontrar os documentos que melhor respondem a uma pergunta.

[API endpoint reference](https://inference.aivax.net/apidocs?embed=iframe&embed-endpoint=Query%20collections)

Uma consulta é executada nesta ordem:

1. Se um filtro estiver definido, o AIVAX restringe cada coleção aos documentos que correspondem a ele.
2. Cada termo de busca é incorporado (embedded) e comparado com os documentos restantes.
3. Documentos abaixo de `minScore` são descartados, e os `candidates` documentos mais próximos formam o pool de candidatos.
4. O reranker reordena o pool, a menos que o reranking esteja desabilitado.
5. O pool é ordenado e retornado em páginas de `limit` resultados.

```json
{
  "collections": [ "<collection-id>" ],
  "terms": "Como solicito um reembolso?"
}
```

Use estas opções para restringir o corpus, dimensionar o pool e paginar os resultados.

| Opção | Padrão | Descrição |
| --- | --- | --- |
| `collections` | Obrigatório | IDs de coleções de propriedade da conta. Um item também pode ser `{ "id": "<collection-id>", "filter": "..." }` para filtrar apenas essa coleção. |
| `terms` | Obrigatório | Um texto de busca ou uma lista de textos alternativos. |
| `filter` | — | Uma expressão de [filtro avançado](https://docs.aivax.net/pt-br/docs/rag/document-filters.md) ou uma lista de expressões que devem corresponder todas. |
| `minScore` | 0.2 | Similaridade vetorial mínima, de 0 a 0.99, para que um documento entre no pool de candidatos. Aumente para eliminar correspondências fracas; diminua quando documentos relevantes estiverem faltando. |
| `candidates` | `limit` × 3 | Tamanho do pool de candidatos, de `limit` a 1000. Um pool maior oferece mais documentos ao reranker e às páginas subsequentes para processamento. |
| `reranker` | `smart` (Reflex) | Reranker que ordena o pool: `smart`, `lexical`, `rrf`, `none` ou um nome completo de reranker. Consulte [Rerankers](https://docs.aivax.net/pt-br/docs/rag/reranking.md). |
| `sort` | Score, descendente | `{ "by": "score" \| "createdAt" \| "updatedAt" \| "indexedAt" \| "name", "dir": "asc" \| "desc" }`. Sem `dir`, score ordena em descendente e os outros campos em ascendente. |
| `limit` | 10 | Resultados por página, de 1 a 128. |
| `cursor` | — | `page.cursor` da resposta anterior, para ler a próxima página. |
| `include` | `content`, `metadata` | Campos opcionais do documento: `content`, `metadata` e `references`. `references` anexa os outros documentos que compartilham a referência de cada resultado. |

### Ordenação e reranking

Use esta tabela quando precisar saber se um reranker será executado. Um reranker ordena por relevância, portanto, só se aplica quando os resultados são ordenados por score:

| Solicitação | Comportamento |
| --- | --- |
| Sem `sort` e sem `reranker` | O Reflex reranca o pool; os resultados são ordenados por score. |
| `reranker` sem `sort` | Esse reranker reranca o pool; os resultados são ordenados por score. |
| `sort` diferente de score, sem `reranker` | O reranking é desabilitado. O pool é selecionado por similaridade e depois ordenado pelo campo solicitado. |
| `sort` diferente de score com `reranker: "none"` | Igual ao acima. |
| `sort` diferente de score com qualquer outro `reranker` | Rejeitado com `400 Bad Request`. |

Para obter os documentos relevantes mais recentes, selecione um pool por significado e ordene-o por data:

```json
{
  "collections": [ "<collection-id>" ],
  "terms": "mudança de preço",
  "candidates": 100,
  "sort": { "by": "createdAt", "dir": "desc" }
}
```

### Resultados

Cada resultado informa qual documento correspondeu e qual foi sua pontuação. Ele possui um `rank`, um `document` e `scores`:

- `document` contém `id`, `collectionId`, `name`, `reference`, `tags`, `createdAt`, `updatedAt`, `indexedAt` e os campos solicitados em `include`.
- `scores.similarity` é a similaridade vetorial, `scores.rerank` é o score do reranker (ou `null`), e `scores.final` é o score do rerank quando um reranker foi executado, caso contrário, é a similaridade.

A resposta também contém `page.cursor`, `page.hasMore`, `page.candidates` (o tamanho do pool) e o `reranker` que foi executado.

### Páginas

Use um cursor quando a primeira página não for suficiente e você quiser a próxima fatia do mesmo pool.

1. A primeira solicitação calcula o pool de candidatos e retorna sua primeira página.
2. Para ler a próxima página, envie o mesmo corpo da solicitação com `cursor` definido como o `page.cursor` anterior.

Páginas posteriores mantêm a mesma ordem e não são cobradas novamente. Um cursor expira após 10 minutos sem uso e então retorna `410 Gone`; repita a solicitação sem `cursor` para executar a consulta novamente. Um cursor enviado com um corpo de solicitação diferente é rejeitado com `400 Bad Request`. Para ver mais de `candidates` resultados, aumente `candidates`.

## Encontrar documentos semelhantes

Use este endpoint para um recurso "mais como este". Ele pesquisa com o vetor armazenado de um documento indexado que você já possui.

[API endpoint reference](https://inference.aivax.net/apidocs?embed=iframe&embed-endpoint=Find%20similar%20documents)

O documento fonte nunca é retornado. A solicitação aceita `documentId` e as mesmas opções `collections`, `filter`, `minScore`, `candidates`, `sort`, `limit`, `cursor` e `include` de uma consulta. Sem `collections`, ela pesquisa a coleção do documento fonte.

```json
{
  "documentId": "<document-id>",
  "limit": 5
}
```

Nada é incorporado (embedded) ou rerancado.

- `scores.rerank` é sempre `null`.
- O documento fonte deve estar indexado.
- Um documento ainda aguardando indexação é rejeitado com `400 Bad Request`.

## Navegar por documentos

Use este endpoint para listar documentos indexados em uma ordem fixa, sem classificação por significado.

[API endpoint reference](https://inference.aivax.net/apidocs?embed=iframe&embed-endpoint=Browse%20documents)

Por padrão, os documentos são retornados na ordem de inserção, mais antigos primeiro. Sem um filtro, todos os documentos indexados das coleções são listados.

```json
{
  "collections": [ "<collection-id>" ],
  "filter": "createdAt >= now-7d",
  "sort": { "by": "createdAt", "dir": "desc" },
  "limit": 50
}
```

Ele aceita `collections`, `filter`, `sort`, `limit`, `cursor` e `include`.

- `sort.by` pode ser `createdAt`, `updatedAt`, `indexedAt` ou `name`.
- Ordenar por score é rejeitado.
- Os resultados contêm apenas `document`, sem `rank` ou `scores`.

Cursors de navegação não expiram.

### Recuperar chunks vizinhos

Uma correspondência semântica pode precisar do chunk precedente ou seguinte para contexto. Para recuperar uma janela delimitada em vez de expandir toda a referência, atribua a cada chunk uma referência de origem compartilhada e uma posição numérica consecutiva nos metadados ao importá-lo. Mantenha as posições únicas dentro de cada versão de origem e coleção. Consulte [Documentos](https://docs.aivax.net/pt-br/docs/rag/documents.md#chunking-larger-sources) para preparar chunks.

Após consultar, leia o `collectionId`, `reference` e `metadata.chunk_index` da correspondência. Por exemplo, se o índice correspondido for `5`, navegue pela mesma coleção com a referência de origem e o intervalo de `4` a `6`:

```json
{
  "collections": [ "<collection-id>" ],
  "filter": "reference = \"manual-v2\" and metadata.chunk_index >= 4 and metadata.chunk_index <= 6"
}
```

Substitua a referência de exemplo e os limites pela origem correspondida e pela janela que seu aplicativo precisa. Siga `page.cursor` enquanto `page.hasMore` for true, depois ordene os chunks retornados por `metadata.chunk_index` no seu aplicativo; a navegação não ordena por metadados. Uma janela pode estar incompleta nos limites da origem ou quando chunks estão ausentes ou ainda não indexados. Compare as posições retornadas com o intervalo esperado antes de usar o contexto.

Não use `include: ["references"]` como substituto para esta janela: a expansão de referência anexa outros documentos que compartilham a referência, não apenas chunks adjacentes, e não reaplica o filtro de busca. Mantenha as restrições de acesso apropriadas tanto na consulta inicial quanto na solicitação de navegação; filtros não substituem autorização.

## Filtrar resultados

Os filtros restringem os documentos que uma busca pode retornar, usando condições exatas nos campos do documento em vez de similaridade semântica. Use-os quando a resposta deve vir de um subconjunto conhecido, como um produto, tenant, idioma, tipo de documento ou período.

| Filtro em | Exemplo | Use para |
| --- | --- | --- |
| Nome | `name startswith "policy-"` | Famílias de documentos que seguem uma convenção de nomenclatura. |
| Tags | `tags has "finance"` | Rótulos operacionais atribuídos na importação. |
| Metadados | `metadata.region = "br"` | Valores estruturados armazenados com cada documento, como região, versão ou autor. |
| Conteúdos | `content contains "refund"` | Palavras ou identificadores obrigatórios no texto. |
| Datas | `updatedAt >= now-30d` | Documentos criados ou atualizados recentemente. |

Como os filtros combinam:

- Combine condições com `and`, `or`, `not` e parênteses, por exemplo `tags has "finance" and createdAt >= now-30d`.
- Quando `filter` é uma lista, todas as expressões devem corresponder.
- Um filtro definido em um item de coleção é combinado com o `filter` de nível superior para essa coleção.
- Os filtros são executados antes que os termos de busca sejam incorporados (embedded).
- Apenas documentos correspondentes são classificados, portanto, os resultados nunca incluem documentos fora do filtro.
- Quando nenhum documento corresponde, uma consulta retorna um resultado vazio sem cobrança.

Filtros não substituem bom texto de documento. O significado que o usuário pesquisa deve aparecer nos conteúdos. Consulte [Filtros avançados](https://docs.aivax.net/pt-br/docs/rag/document-filters.md) para a sintaxe completa, operadores, limites e erros, ou [Como filtrar resultados RAG por metadados, tags e data](https://aivax.net/blog/filter-rag-results-by-metadata-tags-date/) para um guia prático.

## Múltiplos termos

Use múltiplos termos para sinônimos, formulações alternativas ou várias maneiras aceitáveis de encontrar uma resposta. Eles cobrem caminhos de recuperação alternativos. Não exigem que cada termo corresponda ao mesmo documento. Cada documento é pontuado por sua melhor correspondência entre os termos.

Se a pergunta do usuário combina várias condições relacionadas, mantenha-as juntas em um único termo de busca. Prefira:

```text
Como cancelo uma assinatura anual sem penalidade?
```

Não divida essa pergunta em palavras-chave desconectadas:

```text
cancelamento
assinatura anual
penalidade
```

Uma consulta completa geralmente tem desempenho melhor do que uma lista de palavras-chave desconectadas porque preserva a relação entre conceitos. Se os usuários pesquisarem por códigos de produto, IDs de política, nomes de plano ou nomes de procedimento, inclua esses identificadores no texto do documento.

## Reranking

Use um reranker quando a busca vetorial já retornou um pool de candidatos e você deseja uma ordem mais relevante. Ele ajusta essa ordem. Ele não pesquisa documentos adicionais nem recupera texto que a etapa de recuperação não selecionou. Aumente `candidates` para fornecer mais documentos a ele. Consulte [Rerankers](https://docs.aivax.net/pt-br/docs/rag/reranking.md) para orientação de seleção.

## Erros

Use esta tabela para corresponder uma busca falhada à próxima ação.

| Status | Causa |
| --- | --- |
| `400 Bad Request` | Campo inválido, coleção ou documento desconhecido, [filtro inválido](https://docs.aivax.net/pt-br/docs/rag/document-filters.md#errors), um reranker combinado com uma ordenação diferente de score, ou um cursor enviado com um corpo de solicitação diferente. |
| `410 Gone` | O cursor da consulta expirou. Repita a solicitação sem `cursor`. |
| `429 Too Many Requests` | O limite de taxa de busca ou reranking do plano foi excedido. |

## Qualidade da busca

Use esta lista de verificação quando a busca retornar resultados ruins:

1. Confirme que os documentos estão indexados.
2. Consulte a coleção diretamente antes de testar por meio de um Gateway de IA.
3. Compare perguntas completas com formulações alternativas.
4. Verifique se o documento relevante é muito curto, muito longo ou não autocontido; consulte [Escreva bons documentos](https://docs.aivax.net/pt-br/docs/rag/documents.md#write-good-documents).
5. Verifique se o idioma da consulta corresponde ao idioma do documento.
6. Se o gateway reescreve perguntas antes de pesquisar, teste com o caminho de consulta simples para isolar problemas de reescrita.
7. Revise buscas de baixa pontuação e cobertura de consulta em [Observabilidade RAG](https://docs.aivax.net/pt-br/docs/rag/observability.md).

Para expor coleções como ferramentas para um cliente MCP externo, consulte [Coleções e RAG MCP](https://docs.aivax.net/pt-br/docs/mcp-utilities/collections-mcp.md). Para preços e limites de taxa de busca, consulte [Coleções](https://docs.aivax.net/pt-br/docs/rag/collections.md#pricing-and-limits).
