Source: https://docs.aivax.net/docs/rag/semantic-search.html

# Search

Search returns indexed documents from one or more collections. Use managed search when AIVAX should store and search a persistent corpus, or when the corpus is too large to submit as candidates with every request.

AIVAX searches through three endpoints:

| Endpoint | Path | Use it to | Cost |
| --- | --- | --- | --- |
| Query collections | `POST /api/v2/query` | Find the documents that best answer a question. | Query embedding, plus reranking and summarization when used. |
| Find similar documents | `POST /api/v2/query/similar` | Find documents close in meaning to a document you already have. | No embedding or reranking cost. |
| Browse documents | `POST /api/v2/query/browse` | List documents in a fixed order, optionally filtered, without relevance. | No embedding or reranking cost. |

RAG answer generation and collections attached to an AI Gateway use the same retrieval engine.

If your application already owns the candidate document strings, consider [Reflex](https://docs.aivax.net/docs/rag/reflex.md). Reflex is a collection-less search that ranks supplied documents without indexing or storage.

Before searching:

1. Add [documents](https://docs.aivax.net/docs/rag/documents.md) to a [collection](https://docs.aivax.net/docs/rag/collections.md).
2. Wait for indexing. Only indexed documents are returned.
3. Compare [vector search with the complete RAG pipeline](https://aivax.net/blog/a-vector-database-is-not-a-rag-system/) before deciding what to build.

## Query collections

Use this endpoint to find the documents that best answer a question.

[API endpoint reference](https://inference.aivax.net/apidocs?embed=iframe&embed-endpoint=Query%20collections)

A query runs in this order:

1. If a filter is set, AIVAX restricts each collection to the documents that match it.
2. Each search term is embedded and compared with the remaining documents.
3. Documents below `minScore` are discarded, and the closest `candidates` documents form the candidate pool.
4. The reranker reorders the pool, unless reranking is disabled.
5. The pool is sorted and returned in pages of `limit` results.

```json
{
  "collections": [ "<collection-id>" ],
  "terms": "How do I request a refund?"
}
```

Use these options to narrow the corpus, size the pool, and page the results.

| Option | Default | Description |
| --- | --- | --- |
| `collections` | Required | Collection IDs owned by the account. An item can also be `{ "id": "<collection-id>", "filter": "..." }` to filter only that collection. |
| `terms` | Required | One search text or a list of alternative texts. At least one non-empty text is required; an absent, empty, or whitespace-only value returns `400 Bad Request`. To list documents without search terms, use [Browse documents](#browse-documents). |
| `filter` | — | An [advanced filter](https://docs.aivax.net/docs/rag/document-filters.md) expression, or a list of expressions that must all match. |
| `minScore` | 0.2 | Minimum vector similarity, from 0 to 0.99, for a document to enter the candidate pool. Raise it to drop weak matches; lower it when relevant documents are missing. |
| `candidates` | `limit` × 3 | Size of the candidate pool, from `limit` to 1000. A larger pool gives the reranker and later pages more documents to work with. |
| `reranker` | `smart` (Reflex) | Reranker that orders the pool: `smart`, `lexical`, `rrf`, `none`, or a full reranker name. See [Rerankers](https://docs.aivax.net/docs/rag/reranking.md). |
| `sort` | Score, descending | `{ "by": "score" \| "createdAt" \| "updatedAt" \| "indexedAt" \| "name", "dir": "asc" \| "desc" }`. Without `dir`, score sorts descending and the other fields ascending. |
| `limit` | 10 | Results per page, from 1 to 128. |
| `cursor` | — | `page.cursor` from the previous response, to read the next page. |
| `include` | `content`, `metadata` | Optional document fields: `content`, `metadata`, and `references`. `references` attaches the other documents that share the reference of each result. |
| `includeSummary` | `false` | Return one summary of the current page in `data.summary`. |

### Sorting and reranking

Use this table when you need to know whether a reranker runs. A reranker orders by relevance, so it only applies when results are sorted by score:

| Request | Behavior |
| --- | --- |
| No `sort` and no `reranker` | Reflex reranks the pool; results are sorted by score. |
| `reranker` without `sort` | That reranker reranks the pool; results are sorted by score. |
| `sort` other than score, without `reranker` | Reranking is disabled. The pool is selected by similarity and then sorted by the requested field. |
| `sort` other than score with `reranker: "none"` | Same as above. |
| `sort` other than score with any other `reranker` | Rejected with `400 Bad Request`. |

To get the most recent relevant documents, select a pool by meaning and sort it by date:

```json
{
  "collections": [ "<collection-id>" ],
  "terms": "pricing change",
  "candidates": 100,
  "sort": { "by": "createdAt", "dir": "desc" }
}
```

### Results

Each result tells you which document matched and how it scored. It has a `rank`, a `document`, and `scores`:

- `document` contains `id`, `collectionId`, `name`, `reference`, `tags`, `createdAt`, `updatedAt`, `indexedAt`, and the fields requested in `include`.
- `scores.similarity` is the vector similarity, `scores.rerank` is the reranker score (or `null`), and `scores.final` is the rerank score when a reranker ran, otherwise the similarity.

The response also contains `page.cursor`, `page.hasMore`, `page.candidates` (the size of the pool), and the `reranker` that ran.

### Page summaries

Set `includeSummary: true` to get one summary of the current page. The model uses `terms` to focus on relevant details in the returned documents, excluding expanded references. Your key needs `InferenceGenerations` in addition to `RagRead`. To receive the summary without the full document text, also set `include: []`. The model still processes the document text.

If the page has no text, `data.summary` is `null` and there is no summarization charge. If you omit `includeSummary` or set it to `false`, the response omits `summary`.

If summarization fails or exceeds your document processing limit, the request returns an error instead of results. Embedding and reranking charges for work already completed still apply.

### Pages

Use a cursor when the first page is not enough and you want the next slice of the same pool.

1. The first request computes the candidate pool and returns its first page.
2. To read the next page, send the same request body with `cursor` set to the previous `page.cursor`.

Later pages keep the same order without additional embedding or reranking charges. With `includeSummary: true`, each request generates a new summary when the page has text, even if you reuse a cursor. Each summary counts as one document and is billed at the [summarization rate](https://docs.aivax.net/docs/data-processing/summarization.md#pricing-and-limits).

A cursor expires without use after the period in [RAG and collections limits](https://docs.aivax.net/docs/pricing/plans-and-limits.md#rag-and-collections) and then returns `410 Gone`; repeat the request without `cursor` to run the query again. A cursor sent with a different request body is rejected with `400 Bad Request`. To see more than `candidates` results, raise `candidates`.

## Find similar documents

Use this endpoint for a "more like this" feature. It searches with the stored vector of an indexed document you already have.

[API endpoint reference](https://inference.aivax.net/apidocs?embed=iframe&embed-endpoint=Find%20similar%20documents)

The source document is never returned. The request accepts `documentId` and the same `collections`, `filter`, `minScore`, `candidates`, `sort`, `limit`, `cursor`, and `include` options as a query. Without `collections`, it searches the collection of the source document.

```json
{
  "documentId": "<document-id>",
  "limit": 5
}
```

Nothing is embedded or reranked.

- `scores.rerank` is always `null`.
- The source document must be indexed.
- A document still waiting for indexing is rejected with `400 Bad Request`.

## Browse documents

Use this endpoint to list indexed documents in a fixed order, without ranking by meaning.

[API endpoint reference](https://inference.aivax.net/apidocs?embed=iframe&embed-endpoint=Browse%20documents)

By default, documents are returned in insertion order, oldest first. Without a filter, every indexed document of the collections is listed.

```json
{
  "collections": [ "<collection-id>" ],
  "filter": "createdAt >= now-7d",
  "sort": { "by": "createdAt", "dir": "desc" },
  "limit": 50
}
```

It accepts `collections`, `filter`, `sort`, `limit`, `cursor`, and `include`.

- `sort.by` can be `createdAt`, `updatedAt`, `indexedAt`, or `name`.
- Sorting by score is rejected.
- Results contain only `document`, without `rank` or `scores`.

Browse cursors do not expire.

### Retrieve neighboring chunks

A semantic match may need the preceding or following chunk for context. To retrieve a bounded window instead of expanding the whole reference, assign each chunk a shared source reference and a consecutive numeric position in metadata when importing it. Keep positions unique within each source version and collection. See [Documents](https://docs.aivax.net/docs/rag/documents.md#chunking-larger-sources) for preparing chunks.

After querying, read the match's `collectionId`, `reference`, and `metadata.chunk_index`. For example, if the matched index is `5`, browse the same collection with the source reference and the range `4` through `6`:

```json
{
  "collections": [ "<collection-id>" ],
  "filter": "reference = \"manual-v2\" and metadata.chunk_index >= 4 and metadata.chunk_index <= 6"
}
```

Replace the example reference and bounds with the matched source and the window your application needs. Follow `page.cursor` while `page.hasMore` is true, then sort the returned chunks by `metadata.chunk_index` in your application; browse does not sort by metadata. A window can be incomplete at source boundaries or when chunks are missing or not yet indexed. Compare the returned positions with the expected range before using the context.

Do not use `include: ["references"]` as a substitute for this window: reference expansion attaches other documents sharing the reference, not just adjacent chunks, and does not reapply the search filter. Keep the appropriate access constraints on both the initial query and the browse request; filters are not a replacement for authorization.

## Filter results

Filters narrow the primary documents a search can return, using exact conditions on document fields rather than semantic similarity. Use them when the answer must come from a known subset, such as one product, tenant, language, document type, or period.

| Filter on | Example | Use for |
| --- | --- | --- |
| Name | `name startswith "policy-"` | Document families that follow a naming convention. |
| Tags | `tags has "finance"` | Operational labels assigned on import. |
| Metadata | `metadata.region = "br"` | Structured values stored with each document, such as region, version, or author. |
| Contents | `content contains "refund"` | Required words or identifiers in the text. |
| Dates | `updatedAt >= now-30d` | Recently created or updated documents. |

How filters combine:

- Combine conditions with `and`, `or`, `not`, and parentheses, for example `tags has "finance" and createdAt >= now-30d`.
- When `filter` is a list, every expression must match.
- A filter set on a collection item is combined with the top-level `filter` for that collection.
- Filters run before the search terms are embedded.
- Only matching documents are ranked. However, [reference expansion](#retrieve-neighboring-chunks) can attach documents that do not match the filter.
- When no document matches, a query returns an empty result at no charge.

Filters do not replace good document text. The meaning a user searches for must appear in the contents. See [Advanced filters](https://docs.aivax.net/docs/rag/document-filters.md) for the complete syntax, operators, limits, and errors, or [How to filter RAG results by metadata, tags and date](https://aivax.net/blog/filter-rag-results-by-metadata-tags-date/) for a worked guide.

## Multiple terms

Use multiple terms for synonyms, alternative phrasings, or several acceptable ways to find an answer. They cover alternative retrieval paths. They do not require every term to match the same document. Each document is scored by its best match among the terms.

If the user's question combines several related conditions, keep them together in one search term. Prefer:

```text
How do I cancel an annual subscription without a penalty?
```

Do not split that question into disconnected keywords:

```text
cancellation
annual subscription
penalty
```

A complete query usually performs better than a list of disconnected keywords because it preserves the relationship between concepts. If users search by product codes, policy IDs, plan names, or procedure names, include those identifiers in the document text.

## Reranking

Use a reranker when vector search already returned a candidate pool and you want a more relevant order. It adjusts that order. It does not search additional documents or recover text that the retrieval stage did not select. Raise `candidates` to give it more documents. See [Rerankers](https://docs.aivax.net/docs/rag/reranking.md) for selection guidance.

## Errors

Use this table to match a failed search to the next action.

| Status | Cause |
| --- | --- |
| `400 Bad Request` | Invalid field, unknown collection or document, [invalid filter](https://docs.aivax.net/docs/rag/document-filters.md#errors), a reranker combined with a sort other than score, or a cursor sent with a different request body. |
| `403 Forbidden` | The key lacks `RagRead` or, for `includeSummary: true`, `InferenceGenerations`. |
| `410 Gone` | The query cursor expired. Repeat the request without `cursor`. |
| `429 Too Many Requests` | The plan's search, reranking, or document processing limit was exceeded. |

## Search quality

Use this checklist when search returns poor results:

1. Confirm that the documents are indexed.
2. Query the collection directly before testing through an AI Gateway.
3. Compare complete questions with alternative phrasings.
4. Check whether the relevant document is too short, too long, or not self-contained; see [Write good documents](https://docs.aivax.net/docs/rag/documents.md#write-good-documents).
5. Check whether the query language matches the document language.
6. If the gateway rewrites questions before searching, test with the plain query path to isolate rewriting issues.
7. Review low-scoring searches and query coverage in [RAG Observability](https://docs.aivax.net/docs/rag/observability.md).

To expose collections as tools for an external MCP client, see [Collections and RAG MCP](https://docs.aivax.net/docs/mcp-utilities/collections-mcp.md). For search pricing and rate limits, see [Collections](https://docs.aivax.net/docs/rag/collections.md#pricing-and-limits).
