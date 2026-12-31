Source: https://docs.aivax.net/pt-br/docs/rag/collections.html

# Coleções

A AIVAX fornece um serviço de RAG (Retrieval-Augmented Generation) para armazenar conhecimento e recuperá-lo posteriormente por meio de busca semântica. Uma coleção é uma base de conhecimento de propriedade da conta: ela agrupa os [documentos](https://docs.aivax.net/pt-br/docs/rag/documents.md) que pertencem juntos e é a unidade que você pesquisa, anexa a um AI Gateway e mantém.

Compare o armazenamento vetorial com o pipeline de ingestão e recuperação ao redor em [RAG vs banco de dados vetorial](https://aivax.net/blog/a-vector-database-is-not-a-rag-system/).

## Quando criar uma coleção

Use coleções para separar conhecimento que pertence a diferentes bases de conhecimento, produtos, tenants, idiomas ou propósitos operacionais. Por exemplo, uma coleção de suporte pode conter respostas da central de ajuda, uma coleção jurídica pode conter cláusulas de contrato e uma coleção de produto pode conter descrições, políticas e notas de solução de problemas.

Prefira várias coleções focadas a uma única coleção grande quando o conteúdo for pesquisado por diferentes públicos ou aplicações. Uma busca pode incluir várias coleções ao mesmo tempo, enquanto um limite de coleção mantém conteúdo não relacionado fora dos resultados, simplifica a manutenção e mantém os [filtros avançados](https://docs.aivax.net/pt-br/docs/rag/document-filters.md) rápidos.

## O que uma coleção contém

Cada coleção possui:

- Um ID de coleção único.
- Um nome.
- Contexto opcional e tags contextuais.
- Um conjunto de documentos e seu estado de indexação.
- Estatísticas de uso com base nas buscas realizadas nela.

O **contexto da coleção** descreve a base de conhecimento para um AI Gateway quando a coleção é usada para RAG, por exemplo, o público, o escopo e como o conteúdo deve ser usado. Mantenha-o durável e em nível de coleção; orientações de importação específicas da fonte pertencem à própria importação.

## Usar uma coleção

Se você já possui documentos em formato JSONL, use a [Importação em lote](https://docs.aivax.net/pt-br/docs/rag/documents.md#batch-import) para transmiti-los via WebSocket ou manter uma integração multipart existente.

Após adicionar e indexar documentos, você pode:

- Pesquisá-la diretamente com [Busca](https://docs.aivax.net/pt-br/docs/rag/semantic-search.md), opcionalmente restrita com [filtros avançados](https://docs.aivax.net/pt-br/docs/rag/document-filters.md) e reordenada com um [reranker](https://docs.aivax.net/pt-br/docs/rag/reranking.md).
- Anexá-la a um [AI Gateway](https://docs.aivax.net/pt-br/docs/inference/ai-gateways/concepts.md) para que os documentos recuperados sejam inseridos automaticamente no contexto do modelo.
- Expô-la a clientes MCP por meio do [Collections and RAG MCP](https://docs.aivax.net/pt-br/docs/mcp-utilities/collections-mcp.md).
- Monitorar sua qualidade de recuperação e histórico de buscas no Console; consulte [Observabilidade de RAG](https://docs.aivax.net/pt-br/docs/rag/observability.md).

## Manter uma coleção

As configurações da coleção no Console também fornecem ações de manutenção:

- **Atualizar documentos desatualizados** regenera vetores para documentos indexados com um modelo de embedding diferente do modelo atual da coleção. Regenerar vetores incorre em cobranças de embedding de documentos.
- **Redefinir coleção** remove os documentos da coleção, mantendo a própria coleção.
- **Excluir coleção** remove a coleção e seus documentos.

Redefinir e excluir não podem ser desfeitos. Se você puder precisar dos documentos novamente, exporte primeiro a coleção como JSONL por meio da API. A exportação não inclui metadados de documentos; preserve-os separadamente antes de prosseguir.

## Desduplicador

O desduplicador de coleção remove documentos repetidos de uma coleção. Use-o após mesclar várias fontes, reimportar conteúdo com novos nomes de documento ou gerar documentos com o [Media Injector](https://docs.aivax.net/pt-br/docs/rag/documents.md#import-from-files-with-media-injector), quando o mesmo conhecimento pode existir mais de uma vez e lotar os resultados de busca com correspondências quase idênticas.

Inicie-o a partir das configurações da coleção no Console, em **Configurações avançadas > Desduplicar coleção**, ou por meio da API. Escolha o nível de agressividade da comparação:

| Nível | Comportamento |
| --- | --- |
| Baixo | Remove apenas duplicatas exatas e documentos semânticos quase idênticos. |
| Médio | Padrão recomendado. Equilibra recall e segurança. |
| Alto | Correspondência semântica mais agressiva; pode remover documentos que são apenas muito semelhantes. |

O desduplicador remove primeiro cópias exatas, depois documentos cuja similaridade excede o nível selecionado, mantendo um documento de cada grupo de duplicatas. Aguarde a indexação terminar antes de executá-lo, pois documentos ainda aguardando indexação são verificados apenas quanto a cópias exatas.

Antes de iniciar, o Console mostra uma estimativa das unidades de processamento (PUs) e do custo para o número atual de documentos. A tarefa é executada em segundo plano, uma por coleção por vez, e a conta recebe uma notificação quando ela termina ou falha.

Documentos removidos são excluídos. Antes da exclusão, a AIVAX os salva como backups JSONL com seu nome, texto, referência e tags, vinculados a partir da notificação de conclusão. Nem esses backups nem a exportação da coleção incluem metadados de documentos. Preserve os metadados separadamente antes de iniciar, se puder precisar deles posteriormente.

O desduplicador é cobrado pelo tempo de processamento, em PUs.

[API endpoint reference](https://inference.aivax.net/apidocs?embed=iframe&embed-endpoint=Estimate%20Collection%20De-duplication)

[API endpoint reference](https://inference.aivax.net/apidocs?embed=iframe&embed-endpoint=Start%20Collection%20De-duplication)

## Gerenciar coleções por meio da API

Defina `organizationTags` na coleção e use `tags` para [filtrar a lista de coleções](https://docs.aivax.net/pt-br/docs/overview.md#organize-resources-with-tags). Esses rótulos são separados das tags contextuais e das [tags de documento](https://docs.aivax.net/pt-br/docs/rag/documents.md#manage-documents).

Coleções podem ser criadas, listadas, inspecionadas, editadas, redefinidas, exportadas e excluídas por meio da API. Consulte a [referência da API](https://inference.aivax.net/apidocs) para os endpoints de Coleções.

[API endpoint reference](https://inference.aivax.net/apidocs?embed=iframe&embed-endpoint=Create%20Collection)

## Preços e limites

Consulte [Preços de coleções RAG](https://docs.aivax.net/pt-br/docs/pricing/product-pricing.md#rag-collections).

Cada plano inclui uma cota diária de embedding compartilhada por buscas e inserções de documentos; consulte [Cotas diárias incluídas na assinatura](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#included-daily-subscription-allowances). Contas com [Compartilhamento de Dados](https://docs.aivax.net/pt-br/docs/pricing/data-sharing.md) ativado recebem um desconto em embeddings de consulta elegíveis. Reranking e [Reflex](https://docs.aivax.net/pt-br/docs/rag/reflex.md#pricing-and-limits) são cobrados separadamente.

O número de coleções, buscas, solicitações de reranking e inserções de documentos depende do plano; consulte [Limites de RAG e coleções](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#rag-and-collections). Solicitações acima de um limite retornam `429 Too Many Requests`.
