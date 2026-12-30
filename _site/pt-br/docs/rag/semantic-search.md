Source: https://docs.aivax.net/pt-br/docs/rag/semantic-search.html

# Pesquisa

A pesquisa retorna documentos indexados de uma ou mais coleções. Use a pesquisa gerenciada quando o AIVAX deve armazenar e pesquisar um corpus persistente, ou quando o corpus é grande demais para ser enviado como candidatos a cada solicitação.

O AIVAX pesquisa por meio de três endpoints:

| Endpoint | Caminho | Use-o para | Custo |
| --- | --- | --- | --- |
| Consultar coleções | `POST /api/v2/query` | Encontrar os documentos que melhor respondem a uma pergunta. | Incorporação da consulta, além de reordenação e sumarização quando usados. |
| Encontrar documentos semelhantes | `POST /api/v2/query/similar` | Encontrar documentos próximos em significado a um documento que você já possui. | Sem custo de incorporação ou reordenação. |
| Navegar documentos | `POST /api/v2/query/browse` | Listar documentos em uma ordem fixa, opcionalmente filtrados, sem relevância. | Sem custo de incorporação ou reordenação. |

A geração de respostas RAG e as coleções anexadas a um AI Gateway usam o mesmo mecanismo de recuperação.

Se a sua aplicação já possui as strings dos documentos candidatos, considere o [Reflex](https://docs.aivax.net/pt-br/docs/rag/reflex.md). O Reflex é uma pesquisa sem coleção que classifica documentos fornecidos sem indexação ou armazenamento.

Antes de pesquisar:

1. Adicione [documentos](https://docs.aivax.net/pt-br/docs/rag/documents.md) a uma [coleção](https://docs.aivax.net/pt-br/docs/rag/collections.md).
2. Aguarde a indexação. Somente documentos indexados são retornados.
3. Compare [pesquisa vetorial com o pipeline RAG completo](https://aivax.net/blog/a-vector-database-is-not-a-rag-system/) antes de decidir o que construir.

## Consultar coleções

Use este endpoint para encontrar os documentos que melhor respondem a uma pergunta.

[API endpoint reference](https://inference.aivax.net/apidocs?embed=iframe&embed-endpoint=Query%20collections)

Uma consulta é executada nesta ordem:

1. Se um filtro estiver definido, o AIVAX restringe cada coleção aos documentos que correspondem a ele.
2. Cada termo de pesquisa é incorporado e comparado com os documentos restantes.
3. Documentos abaixo de `minScore` são descartados, e os documentos `candidates` mais próximos formam o conjunto de candidatos.
4. O reordenador reordena o conjunto, a menos que a reordenação esteja desativada.
5. O conjunto é ordenado e retornado em páginas de resultados `limit`.

```json
{
  "collections": [ "<collection-id>" ],
  "terms": "How do I request a refund?"
}
```

Use estas opções para restringir o corpus, dimensionar o conjunto e paginar os resultados.

| Opção | Padrão | Descrição |
| --- | --- | --- |
| `collections` | Obrigatório | IDs de coleções pertencentes à conta. Um item também pode ser `{ "id": "<collection-id>", "filter": "..." }` para filtrar apenas aquela coleção. |
| `terms` | Obrigatório | Um texto de pesquisa ou uma lista de textos alternativos. Pelo menos um texto não vazio é necessário; um valor ausente, vazio ou contendo apenas espaços retorna `400 Bad Request`. Para listar documentos sem termos de pesquisa, use [Navegar documentos](#browse-documents). |
| `filter` | — | Uma expressão de [filtro avançado](https://docs.aivax.net/pt-br/docs/rag/document-filters.md), ou uma lista de expressões que devem corresponder todas. |
| `minScore` | 0.2 | Similaridade vetorial mínima, de 0 a 0,99, para um documento entrar no conjunto de candidatos. Aumente-o para descartar correspondências fracas; diminua-o quando documentos relevantes estiverem faltando. |
| `candidates` | `limit` × 3 | Tamanho do conjunto de candidatos, de `limit` a 1000. Um conjunto maior dá ao reordenador e às páginas posteriores mais documentos para trabalhar. |
| `reranker` | `smart` (Reflex) | Reordenador que ordena o conjunto: `smart`, `lexical`, `rrf`, `none`, ou um nome completo de reordenador. Consulte [Reordenadores](https://docs.aivax.net/pt-br/docs/rag/reranking.md). |
| `sort` | Pontuação, decrescente | `{ "by": "score" \| "createdAt" \| "updatedAt" \| "indexedAt" \| "name", "dir": "asc" \| "desc" }`. Sem `dir`, a pontuação ordena em ordem decrescente e os outros campos em ordem crescente. |
| `limit` | 10 | Resultados por página, de 1 a 128. |
| `cursor` | — | `page.cursor` da resposta anterior, para ler a próxima página. |
| `include` | `content`, `metadata` | Campos opcionais do documento: `content`, `metadata` e `references`. `references` anexa os outros documentos que compartilham a referência de cada resultado. |
| `includeSummary` | `false` | Retorna um resumo da página atual em `data.summary`. |

### Ordenação e reordenação

Use esta tabela quando precisar saber se um reordenador é executado. Um reordenador ordena por relevância, portanto só se aplica quando os resultados são ordenados por pontuação:

| Solicitação | Comportamento |
| --- | --- |
| Sem `sort` e sem `reranker` | O Reflex reordena o conjunto; os resultados são ordenados por pontuação. |
| `reranker` sem `sort` | Aquele reordenador reordena o conjunto; os resultados são ordenados por pontuação. |
| `sort` diferente de pontuação, sem `reranker` | A reordenação é desativada. O conjunto é selecionado por similaridade e depois ordenado pelo campo solicitado. |
| `sort` diferente de pontuação com `reranker: "none"` | Igual ao acima. |
| `sort` diferente de pontuação com qualquer outro `reranker` | Rejeitado com `400 Bad Request`. |

Para obter os documentos relevantes mais recentes, selecione um conjunto por significado e ordene-o por data:

```json
{
  "collections": [ "<collection-id>" ],
  "terms": "pricing change",
  "candidates": 100,
  "sort": { "by": "createdAt", "dir": "desc" }
}
```

### Resultados

Cada resultado indica qual documento correspondeu e como pontuou. Ele possui um `rank`, um `document` e `scores`:

- `document` contém `id`, `collectionId`, `name`, `reference`, `tags`, `createdAt`, `updatedAt`, `indexedAt` e os campos solicitados em `include`.
- `scores.similarity` é a similaridade vetorial, `scores.rerank` é a pontuação do reordenador (ou `null`), e `scores.final` é a pontuação de reordenação quando um reordenador foi executado, caso contrário é a similaridade.

A resposta também contém `page.cursor`, `page.hasMore`, `page.candidates` (o tamanho do conjunto) e o `reranker` que foi executado.

### Resumos de página

Defina `includeSummary: true` para obter um resumo da página atual. O modelo usa `terms` para focar nos detalhes relevantes nos documentos retornados, excluindo referências expandidas. Sua chave precisa de `InferenceGenerations` além de `RagRead`. Para receber o resumo sem o texto completo do documento, também defina `include: []`. O modelo ainda processa o texto do documento.

Se a página não tiver texto, `data.summary` é `null` e não há cobrança de sumarização. Se você omitir `includeSummary` ou defini-lo como `false`, a resposta omite `summary`.

Se a sumarização falhar ou exceder seu limite de processamento de documentos, a solicitação retorna um erro em vez de resultados. As cobranças de incorporação e reordenação pelo trabalho já concluído ainda se aplicam.

### Páginas

Use um cursor quando a primeira página não for suficiente e você quiser a próxima parte do mesmo conjunto.

1. A primeira solicitação calcula o conjunto de candidatos e retorna sua primeira página.
2. Para ler a próxima página, envie o mesmo corpo de solicitação com `cursor` definido como o `page.cursor` anterior.

As páginas posteriores mantêm a mesma ordem sem cobranças adicionais de incorporação ou reordenação. Com `includeSummary: true`, cada solicitação gera um novo resumo quando a página tem texto, mesmo se você reutilizar um cursor. Cada resumo conta como um documento e é cobrado à [taxa de sumarização](https://docs.aivax.net/pt-br/docs/data-processing/summarization.md#pricing-and-limits).

Um cursor expira sem uso após o período em [Limites de RAG e coleções](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#rag-and-collections) e então retorna `410 Gone`; repita a solicitação sem `cursor` para executar a consulta novamente. Um cursor enviado com um corpo de solicitação diferente é rejeitado com `400 Bad Request`. Para ver mais de `candidates` resultados, aumente `candidates`.

## Encontrar documentos semelhantes

Use este endpoint para um recurso "mais como este". Ele pesquisa com o vetor armazenado de um documento indexado que você já possui.

[API endpoint reference](https://inference.aivax.net/apidocs?embed=iframe&embed-endpoint=Find%20similar%20documents)

O documento de origem nunca é retornado. A solicitação aceita `documentId` e as mesmas opções `collections`, `filter`, `minScore`, `candidates`, `sort`, `limit`, `cursor` e `include` de uma consulta. Sem `collections`, ele pesquisa na coleção do documento de origem.

```json
{
  "documentId": "<document-id>",
  "limit": 5
}
```

Nada é incorporado ou reordenado.

- `scores.rerank` é sempre `null`.
- O documento de origem deve estar indexado.
- Um documento ainda aguardando indexação é rejeitado com `400 Bad Request`.

## Navegar documentos

Use este endpoint para listar documentos indexados em uma ordem fixa, sem classificá-los por significado.

[API endpoint reference](https://inference.aivax.net/apidocs?embed=iframe&embed-endpoint=Browse%20documents)

Por padrão, os documentos são retornados em ordem de inserção, do mais antigo ao mais recente. Sem um filtro, todos os documentos indexados das coleções são listados.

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
- Ordenar por pontuação é rejeitado.
- Os resultados contêm apenas `document`, sem `rank` ou `scores`.

Cursores de navegação não expiram.

### Recuperar chunks vizinhos

Uma correspondência semântica pode precisar do chunk anterior ou seguinte para contexto. Para recuperar uma janela limitada em vez de expandir toda a referência, atribua a cada chunk uma referência de origem compartilhada e uma posição numérica consecutiva em metadados ao importá-lo. Mantenha as posições únicas dentro de cada versão da origem e coleção. Consulte [Documentos](https://docs.aivax.net/pt-br/docs/rag/documents.md#chunking-larger-sources) para preparar chunks.

Após consultar, leia o `collectionId`, a `reference` e o `metadata.chunk_index` da correspondência. Por exemplo, se o índice correspondente for `5`, navegue na mesma coleção com a referência de origem e o intervalo de `4` a `6`:

```json
{
  "collections": [ "<collection-id>" ],
  "filter": "reference = \"manual-v2\" and metadata.chunk_index >= 4 and metadata.chunk_index <= 6"
}
```

Substitua a referência de exemplo e os limites pela origem correspondente e pela janela de que sua aplicação precisa. Siga `page.cursor` enquanto `page.hasMore` for verdadeiro, depois ordene os chunks retornados por `metadata.chunk_index` na sua aplicação; a navegação não ordena por metadados. Uma janela pode estar incompleta nas fronteiras da origem ou quando chunks estiverem faltando ou ainda não indexados. Compare as posições retornadas com o intervalo esperado antes de usar o contexto.

Não use `include: ["references"]` como substituto para esta janela: a expansão de referência anexa outros documentos que compartilham a referência, não apenas chunks adjacentes, e não reaplica o filtro de pesquisa. Mantenha as restrições de acesso apropriadas tanto na consulta inicial quanto na solicitação de navegação; filtros não substituem a autorização.

## Filtrar resultados

Filtros restringem os documentos primários que uma pesquisa pode retornar, usando condições exatas em campos do documento em vez de similaridade semântica. Use-os quando a resposta deve vir de um subconjunto conhecido, como um produto, inquilino, idioma, tipo de documento ou período específico.

| Filtrar por | Exemplo | Use para |
| --- | --- | --- |
| Nome | `name startswith "policy-"` | Famílias de documentos que seguem uma convenção de nomenclatura. |
| Tags | `tags has "finance"` | Rótulos operacionais atribuídos na importação. |
| Metadados | `metadata.region = "br"` | Valores estruturados armazenados com cada documento, como região, versão ou autor. |
| Conteúdos | `content contains "refund"` | Palavras ou identificadores obrigatórios no texto. |
| Datas | `updatedAt >= now-30d` | Documentos criados ou atualizados recentemente. |

Como os filtros se combinam:

- Combine condições com `and`, `or`, `not` e parênteses, por exemplo `tags has "finance" and createdAt >= now-30d`.
- Quando `filter` é uma lista, cada expressão deve corresponder.
- Um filtro definido em um item de coleção é combinado com o `filter` de nível superior para aquela coleção.
- Os filtros são executados antes que os termos de pesquisa sejam incorporados.
- Somente documentos correspondentes são classificados. No entanto, a [expansão de referência](#retrieve-neighboring-chunks) pode anexar documentos que não correspondem ao filtro.
- Quando nenhum documento corresponde, uma consulta retorna um resultado vazio sem cobrança.

Filtros não substituem um bom texto de documento. O significado que um usuário pesquisa deve aparecer nos conteúdos. Consulte [Filtros avançados](https://docs.aivax.net/pt-br/docs/rag/document-filters.md) para a sintaxe completa, operadores, limites e erros, ou [Como filtrar resultados RAG por metadados, tags e data](https://aivax.net/blog/filter-rag-results-by-metadata-tags-date/) para um guia prático.

## Múltiplos termos

Use múltiplos termos para sinônimos, formulações alternativas ou várias maneiras aceitáveis de encontrar uma resposta. Eles cobrem caminhos alternativos de recuperação. Eles não exigem que cada termo corresponda ao mesmo documento. Cada documento é pontuado pela sua melhor correspondência entre os termos.

Se a pergunta do usuário combina várias condições relacionadas, mantenha-as juntas em um único termo de pesquisa. Prefira:

```text
How do I cancel an annual subscription without a penalty?
```

Não divida essa pergunta em palavras-chave desconectadas:

```text
cancellation
annual subscription
penalty
```

Uma consulta completa geralmente tem desempenho melhor do que uma lista de palavras-chave desconectadas porque preserva a relação entre os conceitos. Se os usuários pesquisam por códigos de produto, IDs de política, nomes de planos ou nomes de procedimentos, inclua esses identificadores no texto do documento.

## Reordenação

Use um reordenador quando a pesquisa vetorial já retornou um conjunto de candidatos e você quer uma ordem mais relevante. Ele ajusta essa ordem. Ele não pesquisa documentos adicionais nem recupera texto que a etapa de recuperação não selecionou. Aumente `candidates` para dar a ele mais documentos. Consulte [Reordenadores](https://docs.aivax.net/pt-br/docs/rag/reranking.md) para orientação de seleção.

## Erros

Use esta tabela para associar uma pesquisa com falha à próxima ação.

| Status | Causa |
| --- | --- |
| `400 Bad Request` | Campo inválido, coleção ou documento desconhecido, [filtro inválido](https://docs.aivax.net/pt-br/docs/rag/document-filters.md#errors), um reordenador combinado com uma ordenação diferente de pontuação, ou um cursor enviado com um corpo de solicitação diferente. |
| `403 Forbidden` | A chave não possui `RagRead` ou, para `includeSummary: true`, `InferenceGenerations`. |
| `410 Gone` | O cursor da consulta expirou. Repita a solicitação sem `cursor`. |
| `429 Too Many Requests` | O limite de pesquisa, reordenação ou processamento de documentos do plano foi excedido. |

## Qualidade da pesquisa

Use esta lista de verificação quando a pesquisa retornar resultados ruins:

1. Confirme que os documentos estão indexados.
2. Consulte a coleção diretamente antes de testar por meio de um AI Gateway.
3. Compare perguntas completas com formulações alternativas.
4. Verifique se o documento relevante é muito curto, muito longo ou não é autossuficiente; consulte [Escrever bons documentos](https://docs.aivax.net/pt-br/docs/rag/documents.md#write-good-documents).
5. Verifique se o idioma da consulta corresponde ao idioma do documento.
6. Se o gateway reescrever perguntas antes de pesquisar, teste com o caminho de consulta simples para isolar problemas de reescrita.
7. Revise pesquisas com pontuação baixa e cobertura de consulta em [Observabilidade RAG](https://docs.aivax.net/pt-br/docs/rag/observability.md).

Para expor coleções como ferramentas para um cliente MCP externo, consulte [Coleções e MCP RAG](https://docs.aivax.net/pt-br/docs/mcp-utilities/collections-mcp.md). Para preços de pesquisa e limites de taxa, consulte [Coleções](https://docs.aivax.net/pt-br/docs/rag/collections.md#pricing-and-limits).
