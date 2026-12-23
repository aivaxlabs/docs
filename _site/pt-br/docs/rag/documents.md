Source: https://docs.aivax.net/pt-br/docs/rag/documents.html

# Documentos

Um documento é a unidade que o AIVAX indexa e recupera dentro de uma [coleção](https://docs.aivax.net/pt-br/docs/rag/collections.md). Cada documento armazena texto, uma referência opcional, tags opcionais, metadados opcionais e os vetores gerados pelo trabalho de indexação. A qualidade da busca depende muito de quão claro, focado e autossuficiente cada documento é.

## Anatomia de um documento

| Campo | Descrição |
| --- | --- |
| Nome | Identificador estável obrigatório, com até 256 caracteres. Documentos existentes são correspondidos pelo nome, portanto reutilize o mesmo nome para atualizar um documento. |
| Conteúdo | Texto obrigatório que é incorporado e pesquisado semanticamente. |
| Referência | ID opcional, com até 64 caracteres, que agrupa trechos pertencentes à mesma fonte lógica. |
| Tags | Rótulos opcionais para filtragem, navegação e manutenção, até 128 por documento. |
| Metadados | Objeto opcional retornado com os resultados, como URL de origem, versão, autor ou data de publicação. |

Apenas o conteúdo é incorporado. Metadados e tags são retornados com os resultados e podem ser usados em [filtros avançados](https://docs.aivax.net/pt-br/docs/rag/document-filters.md), mas não influenciam a correspondência semântica. Se os usuários puderem pesquisar por "política de reembolso", essas palavras devem aparecer no conteúdo, não apenas em uma tag.

Use referências quando vários documentos representarem partes da mesma fonte, como seções de um contrato, cláusulas de uma política ou trechos de um PDF. Quando uma busca ativa a expansão de referência, um documento correspondente pode trazer os outros documentos que compartilham sua referência.

## Escreva bons documentos

Um documento deve representar uma única parte limitada de conhecimento. Como meta prática, mantenha a maioria dos documentos entre 20 e 700 palavras. Esta não é uma regra da API, mas geralmente dá ao modelo de incorporação contexto suficiente sem misturar tópicos não relacionados. Divida conteúdos mais longos em limites lógicos, como seções, cláusulas, entradas de FAQ ou descrições de produtos.

Faça:

- Dê a cada documento um nome claro e texto focado.
- Coloque o assunto próximo ao início do documento.
- Use linguagem natural semelhante à forma como os usuários fazem perguntas.
- Repita identificadores importantes, nomes de produtos, nomes de políticas, siglas e termos quando forem relevantes.
- Inclua contexto suficiente para que o texto seja compreendido por si só.

Evite:

- Documentos vazios, minúsculos ou apenas com título.
- PDFs inteiros, capítulos, registros ou manuais inteiros como um único documento.
- Vários assuntos não relacionados em um único documento.
- Texto que depende das páginas ao redor para fazer sentido.
- Idiomas misturados dentro do mesmo documento, a menos que os usuários devam pesquisar dessa forma.
- JSON bruto, código, tabelas ou registros sem uma breve explicação em linguagem natural.
- Pronomes como "ele" ou "o produto" quando o documento não identifica o assunto.

Por exemplo, prefira:

```text
A cor do Honda Civic 2015 registrado no registro da frota CAR-123 é amarela.
```

em vez de:

```text
O carro é amarelo.
```

A primeira versão pode ser recuperada e compreendida sem contexto externo.

### Dividindo fontes maiores em trechos

Ao importar PDFs, planilhas, páginas da web ou manuais, inspecione os trechos resultantes antes de confiar na coleção. Remova cabeçalhos repetidos, rodapés, menus de navegação, tabelas quebradas, texto padrão e avisos irrelevantes quando possível.

Um bom trecho inclui um título ou cabeçalho de origem, o contexto imediato da seção e a regra, resposta ou explicação completa. Um trecho ruim contém metade de uma linha de tabela, uma frase que depende da página anterior ou várias políticas misturadas.

[Segmentação de Texto](https://docs.aivax.net/pt-br/docs/data-processing/text-segmentation.md) pode dividir o texto de origem em segmentos coesos antes da importação. Para um script de ponta a ponta que converte um PDF com Fetch, segmenta-o e grava JSONL com valores estáveis de `docid`, consulte [como converter um PDF para Markdown para RAG e dividi-lo em trechos](https://aivax.net/blog/pdf-to-markdown-for-rag-chunks-jsonl/).

### Tamanho do documento

Documentos muito pequenos, abaixo de cerca de 32 tokens, podem não ser recuperados de forma confiável. Documentos acima de cerca de 4.096 tokens são indexados, mas um único vetor representa seu texto com menos precisão, e texto muito além desse tamanho é truncado. Divida documentos grandes.

## Importar documentos

O AIVAX suporta várias maneiras de adicionar documentos. Todas elas enfileiram novos documentos ou documentos alterados para indexação; um documento se torna pesquisável depois que seu estado muda de **Na fila** para **Indexado**.

| Método | Use quando |
| --- | --- |
| Criar ou atualizar um documento | Sua aplicação gerencia documentos um de cada vez, como uma tela de administração que salva uma entrada de FAQ. |
| Importação em lote via WebSocket | Você tem muitos documentos preparados, como trechos gerados a partir de PDFs, catálogos, políticas ou artigos da central de ajuda. |
| Importar de arquivos com Media Injector | Você tem arquivos de origem cujo conhecimento ainda não foi dividido em texto pronto para recuperação. |

### Atualizações e reindexação

Documentos são correspondidos pelo nome. Um novo documento é enfileirado para indexação; quando seu conteúdo muda, ele é enfileirado novamente e seus vetores são regenerados. Documentos inalterados são ignorados.

- **Atualização de documento único:** altera a referência, as tags ou os metadados sem reindexar. Campos omitidos mantêm seus valores atuais.
- **Importação em lote:** atualiza apenas os metadados sem reindexar. A referência e as tags são atualizadas junto com o conteúdo alterado, substituídas pelos valores enviados.

> [!WARNING]
> A indexação incorre em custo com base nos tokens do texto do documento quando documentos são criados ou quando seu conteúdo muda.

### Importação em lote

Use **WebSocket (v2)** para novas integrações. Ele relata o progresso. Consulte [Preços e limites](#pricing-and-limits) para limites de importação JSONL.

O upload multipart descontinuado (v1) retorna HTTP 400 se um `docId` estiver ausente ou repetido no arquivo. Nomes que diferem apenas em maiúsculas/minúsculas, acentos ou espaços finais contam como duplicados.

WebSocket (v2) e o upload multipart descontinuado (v1) aceitam JSONL com um documento por linha. Use nomes estáveis para que importações posteriores atualizem os mesmos documentos:

```jsonl
{"docId":"returns","text":"Return unused items within 30 days.","__tags":["orders"],"__meta":{"language":"en"}}
{"docId":"shipping","text":"Orders ship within two business days."}
```

| Propriedade | Obrigatória | Descrição |
| --- | --- | --- |
| `docId` | Sim | Nome do documento. Documentos existentes são correspondidos por este valor. |
| `text` | Sim | Conteúdo a ser indexado. |
| `__ref` | Não | ID de referência. |
| `__tags` | Não | Tags. Consulte [filtragem de metadados de RAG](https://aivax.net/blog/filter-rag-results-by-metadata-tags-date/) para saber como tags, metadados e datas pré-filtram os resultados da busca. |
| `__meta` | Não | Objeto de metadados. Omita-o ou envie `null` para manter os metadados existentes. |

> [!WARNING]
> Por padrão, ambos os métodos mantêm documentos ausentes da importação. Use `insert-mode=sync` apenas ao enviar a **coleção inteira**. Uma sincronização pode excluir documentos ausentes dessa solicitação. Nunca divida uma sincronização entre solicitações nem a repita apenas com as linhas restantes.

#### Enviar JSONL via WebSocket (v2)

1. Abra um WebSocket autenticado. Para uma sincronização completa, adicione `insert-mode=sync` à string de consulta. Se outra importação via WebSocket estiver em execução para esta coleção, a conexão aguarda até 30 segundos antes de retornar `409 Conflict`.
2. Envie mensagens de texto UTF-8 com no máximo 30 segundos de intervalo. Cada mensagem deve conter linhas JSONL completas separadas por `\n`. Linhas em branco não contam.
3. Salve a contagem `committed` de cada mensagem `progress`. Continue enviando linhas sem aguardar uma resposta para cada mensagem.
4. Envie `END` em uma linha sozinha. O AIVAX salva o bloco final e, em seguida, aplica qualquer sincronização solicitada. Documentos criados ou atualizados desde o início da importação estão protegidos contra exclusão por sincronização.
5. Aguarde `completed` e verifique `received`, `updated`, `skipped` e `removed`. Isso confirma a importação, não a conclusão da indexação.

Se a conexão fechar antes de `END`, os blocos confirmados permanecem salvos, mas o AIVAX descarta linhas não salvas e ignora a exclusão. Uma mensagem `error` inclui `message`, `line` e `committed`. Corrija o erro antes de reconectar. Para uma **importação padrão**, retome após a última contagem `committed` confirmada (por exemplo, comece na linha não em branco 301 após 300). Para **sincronização**, reenvie a coleção inteira.

[API endpoint reference](https://inference.aivax.net/apidocs?embed=iframe&embed-endpoint=Index%20Documents%20(JSONL%20WebSocket))

#### Enviar um arquivo JSONL (v1, descontinuado)

Para integrações existentes, envie um POST `multipart/form-data` com o arquivo JSONL no campo `documents`. Para uma sincronização completa, adicione `insert-mode` como um campo de formulário separado com o valor `sync`. Não anexe `END` ao arquivo. Verifique a resposta HTTP em vez de aguardar eventos do WebSocket.

[API endpoint reference](https://inference.aivax.net/apidocs?embed=iframe&embed-endpoint=Index%20Documents%20(JSONL))

### Importar de arquivos com Media Injector

O Media Injector transforma um arquivo de origem em documentos focados e autossuficientes. Ele examina a origem, identifica conhecimento materialmente útil, escreve documentos factuais concisos no idioma predominante da origem e os enfileira para indexação. Use a importação direta quando precisar da redação exata da origem, limites determinísticos, nomes de documentos estáveis ou metadados controlados pela aplicação.

O Media Injector é útil para PDFs que contêm vários tópicos independentes, imagens ou páginas digitalizadas cujo conteúdo visível deve se tornar pesquisável, e áudio ou vídeo cujos fatos devem estar disponíveis via RAG. Ele não preserva a origem como um único documento pesquisável. Revise os documentos gerados quando redação, cobertura, fidelidade legal ou tratamento de dados sensíveis forem importantes.

No Console:

1. Abra a coleção de destino e escolha **Importar de arquivos**.
2. Selecione um ou mais arquivos de origem.
3. Opcionalmente, forneça contexto de processamento. O mesmo contexto é aplicado a cada arquivo selecionado.
4. Confirme a importação. O AIVAX cria um trabalho por arquivo.
5. Acompanhe os trabalhos em **Lote > Processamento de Mídia**.
6. Após cada trabalho concluir, revise os documentos gerados e aguarde a indexação antes de testar a [Busca](https://docs.aivax.net/pt-br/docs/rag/semantic-search.md).

Um trabalho pode estar `queued`, `processing`, `completed`, `failed` ou `cancelled`. Trabalhos com falha ou cancelados podem ser repetidos. Se nenhum trabalho aparecer, repita o upload e verifique o erro exibido.

| Grupo de origem | Comportamento de processamento |
| --- | --- |
| Documentos PDF | Lê estrutura do documento, texto e conteúdo visual relevante. |
| Imagens | Interpreta texto e conteúdo visíveis. |
| Áudio | Interpreta conteúdo falado e outro conteúdo audível relevante; arquivos grandes são segmentados automaticamente. |
| Vídeo | Interpreta conteúdo visual e audível relevante; arquivos grandes são segmentados automaticamente. |

Use a extensão de arquivo original e precisa, pois ela identifica o tipo de mídia. Se um arquivo de áudio ou vídeo falhar, converta-o para um formato comum e tente novamente.

**Contexto de processamento** é uma instrução opcional que ajuda o Media Injector a decidir quais fatos são mais valiosos. Ele não é tratado como fonte factual e não pode adicionar fatos ausentes do arquivo. Descreva a identidade e o propósito da origem, o público, os tópicos que importam, a terminologia ambígua e o conteúdo a ser despriorizado:

```text
Esta é a política de suporte de 2026 para clientes Acme Cloud no Brasil. Priorize regras de elegibilidade, prazos, diferenças de planos, exceções e as etapas que um agente de suporte deve comunicar. Ignore cabeçalhos de página repetidos e blocos de assinatura.
```

Não peça para inferir conclusões, fornecer informações ausentes ou calcular valores que a origem não relata.

Documentos gerados:

- Priorizam identidade da origem, escopo, fatos principais, relações e exceções.
- Combinam fatos intimamente relacionados.
- Ignoram texto decorativo e paginação.
- Preservam o idioma, a terminologia, as datas e os formatos de número da origem.
- São marcados como conteúdo produzido automaticamente e indexados como outros documentos.

Inspecione documentos gerados a partir de tabelas, digitalizações e layouts repetidos antes de confiar neles em produção. Para um procedimento de amostragem que avalia cada documento gerado em relação a fatos que você anotou de antemão, consulte [como verificar a qualidade da ingestão de PDF e digitalização antes de incorporar para RAG](https://aivax.net/blog/check-pdf-ingestion-quality-before-embedding-for-rag/).

## Gerenciar documentos

Você pode gerenciar documentos no Console, na aba **Navegar documentos** da coleção ou por meio da API. Os recursos de gerenciamento incluem:

- **Navegar e filtrar** por tag, referência, conteúdo, nome ou ID, por estado de indexação (na fila ou indexado) e ordenados por data de criação, atualização ou indexação.
- **Inspecionar** o conteúdo, a referência, as tags, os metadados, os carimbos de data/hora e a contagem aproximada de tokens de um documento. O editor do Console também avisa quando um documento tem palavras demais ou de menos.
- **Editar** conteúdo, referência, tags e metadados. Alterar o conteúdo reindexa o documento.
- **Excluir** documentos individuais ou remover documentos que não foram enviados em uma importação em lote sincronizada com `insert-mode=sync`.
- **Exportar** todos os documentos de uma coleção como JSONL.
- **Remover duplicados** com o [deduplicador de coleção](https://docs.aivax.net/pt-br/docs/rag/collections.md#de-duplicator).

Consulte os grupos Documentos e Coleções da [referência da API](https://inference.aivax.net/apidocs) para os endpoints, incluindo **Criar ou Atualizar Documento**, **Navegar Documentos**, **Obter Documento**, **Excluir Documento** e **Exportar Coleção**.

## Solucionar problemas de recuperação

Escolha uma pergunta e identifique a passagem que deve respondê-la. Assim que o documento estiver **Indexado**, execute a pergunta original na coleção com [Busca](https://docs.aivax.net/pt-br/docs/rag/semantic-search.md) ou o [playground do Console](https://docs.aivax.net/pt-br/docs/rag/observability.md#test-searches-in-the-playground). Leia o texto retornado antes de alterar os documentos.

- **O documento esperado está ausente.** Verifique se um filtro o exclui. Em seguida, tente uma pergunta completa no idioma do documento e compare os resultados.
- **O texto retornado contém apenas parte da resposta.** Verifique os [limites dos trechos](#chunking-larger-sources). Por exemplo, mantenha um prazo de reembolso e suas exceções juntos para que o leitor obtenha a regra completa.
- **A passagem responde à pergunta, mas o AI Gateway não.** Confirme que o gateway usa a mesma coleção. Se a busca do gateway aparecer no [histórico de buscas](https://docs.aivax.net/pt-br/docs/rag/observability.md#search-history), compare sua consulta e resultados com sua busca direta.

## Preços e limites

Consulte [Preços do Media Injector](https://docs.aivax.net/pt-br/docs/pricing/product-pricing.md#media-injector).

| Importação JSONL | Grátis | Pro | Max | Ultimate |
| --- | --- | --- | --- | --- |
| Linhas multipart (menos de) | 1.000 | 5.000 | 100.000 | 1.000.000 |
| Linhas WebSocket (até) | 10.000 | 50.000 | 1.000.000 | 10.000.000 |

Importações multipart contam todas as linhas, incluindo linhas em branco, e devem permanecer **abaixo** do limite listado. Por exemplo, um arquivo do plano Grátis pode conter no máximo 999 linhas. Importações WebSocket contam linhas não em branco, incluindo linhas inválidas, mas excluindo `END`, e aceitam **até e incluindo** o limite listado.

Se uma importação padrão exceder o limite por importação, divida-a em várias importações. Nunca divida uma sincronização entre solicitações: cada sincronização deve conter a coleção inteira, pois pode excluir documentos ausentes dessa solicitação.

Consulte [Limites de RAG e coleções](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#rag-and-collections) para inserções diárias de documentos e arquivos do Media Injector.
