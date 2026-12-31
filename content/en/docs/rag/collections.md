---
{title: Collections,linkTitle: Collections,weight: 10,group: RAG and collections,aliases: [/docs/platform/rag-collections.html]}
---

# Collections

AIVAX provides a RAG (Retrieval-Augmented Generation) service for storing knowledge and retrieving it later through semantic search. A collection is an account-owned knowledge base: it groups the [documents](documents.md) that belong together and is the unit you search, attach to an AI Gateway, and maintain.

Compare vector storage with the surrounding ingestion and retrieval pipeline in [RAG vs vector database](https://aivax.net/blog/a-vector-database-is-not-a-rag-system/).

## When to create a collection

Use collections to separate knowledge that belongs to different knowledge bases, products, tenants, languages, or operational purposes. For example, a support collection can hold help-center answers, a legal collection can hold contract clauses, and a product collection can hold descriptions, policies, and troubleshooting notes.

Prefer several focused collections over one large collection when the content is searched by different audiences or applications. A search can include several collections at once, while a collection boundary keeps unrelated content out of results, simplifies maintenance, and keeps [advanced filters](document-filters.md) fast.

## What a collection contains

Each collection has:

- A unique collection ID.
- A name.
- Optional context and contextual tags.
- A set of documents and their indexing state.
- Usage statistics based on the searches performed on it.

The **collection context** describes the knowledge base to an AI Gateway when the collection is used for RAG, for example the audience, scope, and how the content should be used. Keep it durable and collection-wide; source-specific import guidance belongs in the import itself.

## Use a collection

If you already have documents in JSONL format, use [Batch import](documents.md#batch-import) to stream them over WebSocket or maintain an existing multipart integration.

After adding and indexing documents, you can:

- Search it directly with [Search](semantic-search.md), optionally narrowed with [advanced filters](document-filters.md) and reordered with a [reranker](reranking.md).
- Attach it to an [AI Gateway](/docs/inference/ai-gateways/concepts.md) so retrieved documents are placed into the model context automatically.
- Expose it to MCP clients through the [Collections and RAG MCP](../mcp-utilities/collections-mcp.md).
- Monitor its retrieval quality and search history in the Console; see [RAG Observability](observability.md).

## Maintain a collection

Collection settings in the Console also provide maintenance actions:

- **Update outdated documents** regenerates vectors for documents indexed with an embedding model that differs from the collection's current model. Regenerating vectors incurs document-embedding charges.
- **Reset collection** removes the collection's documents while keeping the collection itself.
- **Delete collection** removes the collection and its documents.

Reset and delete cannot be undone. If you may need the documents again, export the collection as JSONL through the API first. The export does not include document metadata; preserve it separately before proceeding.

## De-duplicator

The collection de-duplicator removes repeated documents from a collection. Use it after merging several sources, re-importing content under new document names, or generating documents with [Media Injector](documents.md#import-from-files-with-media-injector), when the same knowledge may exist more than once and crowd search results with near-identical matches.

Start it from the collection settings in the Console, under **Advanced settings > De-duplicate collection**, or through the API. Choose how aggressive the comparison should be:

| Level | Behavior |
| --- | --- |
| Low | Removes only exact duplicates and near-identical semantic documents. |
| Medium | Recommended default. Balances recall and safety. |
| High | More aggressive semantic matching; can remove documents that are only very similar. |

The de-duplicator removes exact copies first, then documents whose similarity exceeds the selected level, keeping one document of each duplicate group. Wait for indexing to finish before running it, because documents still waiting for indexing are only checked for exact copies.

Before starting, the Console shows an estimate of the processing units (PUs) and cost for the current number of documents. The task runs in the background, one per collection at a time, and the account receives a notification when it finishes or fails.

Removed documents are deleted. Before deletion, AIVAX saves them as JSONL backups with their name, text, reference, and tags, linked from the completion notification. Neither these backups nor the collection export include document metadata. Preserve metadata separately before starting if you may need it later.

The de-duplicator is billed by processing time, in PUs.

<script src="https://inference.aivax.net/apidocs?embed-target=Estimate%20Collection%20De-duplication&r=https%3A%2F%2Finference.aivax.net%2Fapidocs"></script>

<script src="https://inference.aivax.net/apidocs?embed-target=Start%20Collection%20De-duplication&r=https%3A%2F%2Finference.aivax.net%2Fapidocs"></script>

## Manage collections through the API

Set `organizationTags` on the collection and use `tags` to [filter the collection list](/docs/overview.md#organize-resources-with-tags). These labels are separate from contextual tags and [document tags](documents.md#manage-documents).

Collections can be created, listed, inspected, edited, reset, exported, and deleted through the API. See the [API reference](https://inference.aivax.net/apidocs) for the Collections endpoints.

<script src="https://inference.aivax.net/apidocs?embed-target=Create%20Collection&r=https%3A%2F%2Finference.aivax.net%2Fapidocs"></script>

## Pricing and limits

See [RAG collections pricing](/docs/pricing/product-pricing.md#rag-collections).

Every plan includes a daily embedding allowance shared by searches and document insertions; see [Included daily subscription allowances](../pricing/plans-and-limits.md#included-daily-subscription-allowances). Accounts with [Data Sharing](../pricing/data-sharing.md) enabled receive a discount on eligible query embeddings. Reranking and [Reflex](reflex.md#pricing-and-limits) are billed separately.

The number of collections, searches, reranking requests, and document insertions depends on the plan; see [RAG and collections limits](../pricing/plans-and-limits.md#rag-and-collections). Requests above a limit return `429 Too Many Requests`.
