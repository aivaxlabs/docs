Source: https://docs.aivax.net/docs/rag/reranking.html

# Rerankers

Rerankers reorder an existing set of candidate documents for a query. They do not search a collection or recover text that is absent from the input. Use the autonomous reranking API when your application already owns the candidates, or use [Semantic Search](https://docs.aivax.net/docs/rag/semantic-search.md) to retrieve candidates from an AIVAX collection before reranking them.

[Reflex](https://docs.aivax.net/docs/rag/reflex.md) is AIVAX's collection-less search experience and the default ranker for the autonomous reranking API. See the Reflex guide for retrieval-style ranking without managing a collection.

## Rerank documents directly

Authenticate with an [AIVAX API key](https://docs.aivax.net/docs/authentication.md) and send a query with the candidate document strings. The API returns the candidates in relevance order. Each result includes its original input position, so you can map it back to your application data.

Use direct reranking when candidates are dynamic, come from another search system, or do not need to be stored in an AIVAX collection. Use managed semantic search when AIVAX should retrieve candidates from a persistent corpus.

For the supported request, response, authentication, and error contract, use the API Reference:

[API endpoint reference](https://inference.aivax.net/apidocs?embed=iframe&embed-endpoint=Rerank%20documents)

## Build candidates worth ranking

Reranking only reorders what it receives, so candidate quality decides the ceiling. Keep each candidate string focused on one idea — a paragraph or a short section rather than a whole page — so the relevance score reflects one topic instead of an average over many. When candidates come from chunking, prefer boundaries that preserve complete statements; see [Text segmentation](https://docs.aivax.net/docs/data-processing/text-segmentation.md).

Use the [RAG pipeline checklist](https://aivax.net/blog/a-vector-database-is-not-a-rag-system/) to distinguish preparation, retrieval, and ordering failures.

Send enough candidates to cover plausible answers: over-retrieve first, then rank precisely. Use `top_n` to keep only the head of the ranked list, and `min_score` to drop low-relevance tail results. Calibrate that threshold on your own queries, because score scales differ between rankers and a cutoff tuned on one workload rarely transfers to another.

## Async generation

Add `"async": true` to queue the reranking. The API answers with HTTP `202` and an ID, and you fetch the stored result later or receive a webhook when it is done. See [Async generations](https://docs.aivax.net/docs/inference/batch/async-generations.md).

```json
{
  "query": "What is the capital of France?",
  "documents": [
    "London is the capital of England.",
    "Paris is the capital of France."
  ],
  "async": true
}
```

When the results arrive, use their order to display the most relevant documents first. Use each result’s original input position to look up the corresponding record in your application. For example, if the Paris sentence ranks first, its record is still the second one in the input list.

## Choosing a reranker

Start with the default reranker unless you have a measured reason to select another available option. The default is Reflex; alternatives include lexical matching, reciprocal-rank fusion of several signals, and third-party cross-encoders. Fusion (`rrf`) is retrieval-only and is rejected by this endpoint: it exists for combining signals inside collection search, not for autonomous ranking.

To compare options, fix a set of representative queries with known relevant documents from your own workload — covering your languages, document lengths, and jargon — and measure whether swapping rankers moves the right document upward. If the relevant document is missing from the candidates entirely, no ranker can recover it; improve candidate retrieval, chunking, query formulation, or candidate count before comparing rerankers.

To separate missing-candidate failures from poor-ordering failures before you add a reranker, see [Do I need a reranker for RAG?](https://aivax.net/blog/semantic-search-vs-reranking/). To judge when Reflex is enough, see [how Reflex compares with the other rerankers on this endpoint](https://aivax.net/blog/reflex-retrieval-built-for-recurring-documents/).

For current availability, supported options, and account limits, see the API Reference and [Plans and Limits](https://docs.aivax.net/docs/pricing/plans-and-limits.md).
