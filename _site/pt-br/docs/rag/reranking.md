Source: https://docs.aivax.net/pt-br/docs/rag/reranking.html

# Rerankers

Rerankers reordenam um conjunto existente de documentos candidatos para uma consulta. Eles não pesquisam uma coleção nem recuperam texto que esteja ausente da entrada. Use a API de reranking autônoma quando sua aplicação já possui os candidatos, ou use [Busca Semântica](https://docs.aivax.net/pt-br/docs/rag/semantic-search.md) para recuperar candidatos de uma coleção AIVAX antes de reordená-los.

[Reflex](https://docs.aivax.net/pt-br/docs/rag/reflex.md) é a experiência de busca sem coleção da AIVAX e o rankeador padrão para a API de reranking autônoma. Consulte o guia do Reflex para ranking em estilo de recuperação sem gerenciar uma coleção.

## Reordene documentos diretamente

Autentique-se com uma [chave de API AIVAX](https://docs.aivax.net/pt-br/docs/authentication.md) e envie uma consulta com as strings dos documentos candidatos. A API retorna os candidatos em ordem de relevância. Cada resultado inclui sua posição original de entrada, para que você possa mapeá-lo de volta aos dados da sua aplicação.

Use o reranking direto quando os candidatos forem dinâmicos, vierem de outro sistema de busca ou não precisarem ser armazenados em uma coleção AIVAX. Use a busca semântica gerenciada quando a AIVAX deve recuperar candidatos de um corpus persistente.

Para o contrato de solicitação, resposta, autenticação e erro suportado, use a Referência da API:

[API endpoint reference](https://inference.aivax.net/apidocs?embed=iframe&embed-endpoint=Rerank%20documents)

## Construa candidatos que valham a pena reordenar

O reranking apenas reordena o que recebe, portanto a qualidade dos candidatos define o teto. Mantenha cada string de candidato focada em uma ideia — um parágrafo ou uma seção curta, em vez de uma página inteira — para que a pontuação de relevância reflita um tópico em vez de uma média sobre muitos. Quando os candidatos vierem de chunking, prefira limites que preservem declarações completas; consulte [Segmentação de texto](https://docs.aivax.net/pt-br/docs/data-processing/text-segmentation.md).

Use a [lista de verificação do pipeline de RAG](https://aivax.net/blog/a-vector-database-is-not-a-rag-system/) para distinguir falhas de preparação, recuperação e ordenação.

Envie candidatos suficientes para cobrir respostas plausíveis: recupere em excesso primeiro, depois ordene com precisão. Use `top_n` para manter apenas o início da lista ordenada e `min_score` para descartar resultados de cauda com baixa relevância. Calibre esse limite nas suas próprias consultas, porque as escalas de pontuação diferem entre rankeadores e um corte ajustado em uma carga de trabalho raramente se transfere para outra.

## Geração assíncrona

Adicione `"async": true` para enfileirar o reranking. A API responde com HTTP `202` e um ID, e você busca o resultado armazenado posteriormente ou recebe um webhook quando ele estiver pronto. Consulte [Gerações assíncronas](https://docs.aivax.net/pt-br/docs/inference/batch/async-generations.md).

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

Quando os resultados chegarem, use sua ordem para exibir os documentos mais relevantes primeiro. Use a posição original de entrada de cada resultado para buscar o registro correspondente na sua aplicação. Por exemplo, se a frase sobre Paris ficar em primeiro lugar, seu registro ainda é o segundo da lista de entrada.

## Escolhendo um reranker

Comece com o reranker padrão, a menos que você tenha um motivo mensurável para selecionar outra opção disponível. O padrão é o Reflex; as alternativas incluem correspondência lexical, fusão de classificação recíproca de vários sinais e cross-encoders de terceiros. A fusão (`rrf`) é apenas para recuperação e é rejeitada por este endpoint: ela existe para combinar sinais dentro da busca em coleção, não para ranking autônomo.

Para comparar opções, defina um conjunto de consultas representativas com documentos relevantes conhecidos da sua própria carga de trabalho — cobrindo seus idiomas, comprimentos de documentos e jargões — e meça se a troca de rankeadores move o documento correto para cima. Se o documento relevante estiver totalmente ausente dos candidatos, nenhum rankeador pode recuperá-lo; melhore a recuperação de candidatos, o chunking, a formulação da consulta ou a quantidade de candidatos antes de comparar rerankadores.

Para separar falhas de candidatos ausentes de falhas de ordenação ruim antes de adicionar um reranker, consulte [Preciso de um reranker para RAG?](https://aivax.net/blog/semantic-search-vs-reranking/). Para avaliar quando o Reflex é suficiente, consulte [como o Reflex se compara com os outros rerankadores neste endpoint](https://aivax.net/blog/reflex-retrieval-built-for-recurring-documents/).

Para disponibilidade atual, opções suportadas e limites da conta, consulte a Referência da API e [Planos e Limites](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md).
