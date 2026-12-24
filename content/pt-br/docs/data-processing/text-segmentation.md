---
{title: Segmentação de Texto,linkTitle: Segmentação de Texto,weight: 40,group: Data processing,aliases: [/docs/pt-br/rag/text-segmentation.html,/docs/pt-br/data-processing/text-segmentation.html],sourceHash: 0a245375cf8a799c}
---

# Segmentação de Texto

A segmentação de texto divide documentos de origem em strings semanticamente coesas que podem ser incorporadas ou indexadas em uma coleção RAG. Ela retorna segmentos para a sua aplicação; não cria embeddings nem armazena os documentos enviados.

Use-a quando um documento de origem precisa de limites revisáveis e prontos para recuperação antes de você criar ou atualizar documentos de coleção. Se você já tem texto focado e autossuficiente, pode importá-lo diretamente. Se quiser que a AIVAX processe arquivos de origem em documentos de coleção, consulte [Media Injector](../rag/documents.md#import-from-files-with-media-injector). Para um passo a passo completo que transforma um PDF em chunks segmentados e importáveis, consulte [PDF to Markdown for RAG](https://aivax.net/blog/pdf-to-markdown-for-rag-chunks-jsonl/).

Para ver como a segmentação se relaciona com armazenamento, atualizações e recuperação, leia [where segmentation fits in a RAG pipeline](https://aivax.net/blog/a-vector-database-is-not-a-rag-system/).

## Pule a segmentação quando o texto já estiver focado

A segmentação se justifica em fontes longas e com vários tópicos — manuais, artigos, transcrições — onde um embedding por página misturaria assuntos distintos. Não segmente texto que já é uma ideia por unidade: respostas de FAQ, descrições de produtos, políticas curtas ou passagens já divididas em chunks podem ir direto para a coleção. Cada divisão desnecessária adiciona trabalho de indexação e corre o risco de separar afirmações que só fazem sentido juntas.

## O que torna um bom segmento

Um bom segmento é o menor trecho que ainda responde a uma pergunta por si só: uma afirmação completa ou um grupo coeso de afirmações sobre um subtópico, normalmente um parágrafo ou uma seção curta. Segmentos são mais úteis quando a fonte tem títulos claros, parágrafos e afirmações completas — o segmentador preserva esses limites em vez de cortar no meio de um pensamento.

Fontes confusas, como tabelas sem cabeçalhos, saída de OCR, transcrições prolixas e exportações que repetem cabeçalhos de página, se beneficiam de uma limpeza prévia. Corrija os títulos e remova o texto padrão, depois revise os resultados antes de indexar.

## Prepare o texto de origem

Forneça o texto de origem completo sempre que possível. Corrija os títulos e remova o texto padrão antes de enviar fontes confusas.

Sem sanitização, os segmentos têm como alvo cerca de 300 tokens e cobrem o documento na ordem de origem. Os limites seguem a estrutura do documento e o significado das passagens vizinhas; documentos com cerca desse tamanho ou menores são retornados como um único segmento.

A sanitização pode omitir passagens ou documentos inteiros que são menos úteis para recuperação, e solicitações sanitizadas demoram mais. Use-a apenas quando o conteúdo omitido for genuinamente irrelevante. Quando a redação exata da fonte ou a rastreabilidade total for importante, retenha e revise o texto de origem.

Para o contrato de solicitação, resposta, autenticação e erro suportado, use a Referência da API:

<script src="https://inference.aivax.net/apidocs?embed-target=Segment%20text&r=https%3A%2F%2Finference.aivax.net%2Fapidocs"></script>

## Geração assíncrona

Adicione `"async": true` para enfileirar a segmentação, o que é útil para documentos longos e solicitações sanitizadas. A API responde com HTTP `202` e um ID, e você busca o resultado armazenado depois ou recebe um webhook quando ele estiver pronto. Consulte [Async generations](/docs/pt-br/inference/batch/async-generations.md).

```json
{
  "documents": ["<long document text>"],
  "sanitize": true,
  "async": true
}
```

## Preços e limites

Consulte [Text segmentation pricing](/docs/pt-br/pricing/product-pricing.md#text-segmentation).

O número de documentos segmentados por minuto e por dia depende do plano; consulte [Data processing limits](../pricing/plans-and-limits.md#data-processing). A cota conta cada item no array `documents` da solicitação, não cada solicitação HTTP. Uma solicitação que exceda qualquer janela ativa retorna `429 Too Many Requests`.
