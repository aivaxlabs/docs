Source: https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.html

# Planos e Limites

A AIVAX oferece um plano **Gratuito** e três planos Empresariais: **Pro**, **Max** e **Ultimate**. Os [planos de codificação](https://docs.aivax.net/pt-br/docs/pricing/coding-plans.md) constituem uma linha separada, focada no uso do modelo de assinatura. O plano atual controla o acesso aos modelos, os limites de taxa da conta e do produto, a cota de armazenamento, os períodos de retenção e as cotas diárias de serviço incluídas. Todos os limites dos planos estão listados nesta página; as páginas dos produtos linkam para cá em vez de repetir os valores.

Para preços de assinatura, consulte a [página de preços da AIVAX](https://aivax.net/pricing). Os preços e limites dos planos de codificação estão listados em [Planos de codificação](https://docs.aivax.net/pt-br/docs/pricing/coding-plans.md).

Um travessão (`—`) indica que o plano não impõe limite, e `Não disponível` significa que o recurso não está disponível no plano. Podem ainda aplicar-se limites específicos de modelo, gateway, provedor ou produto. Limites que são iguais em todos os planos, como tamanhos de arquivo ou resultados por solicitação, estão documentados em cada página de produto.

## Limites da conta

| Limite | Gratuito | Pro | Max | Ultimate |
| --- | --- | --- | --- | --- |
| **Inferência** |  |  |  |  |
| Acesso ao modelo | Modelos de baixo custo | Todos os modelos | Todos os modelos | Todos os modelos |
| Multiplicador de comissão de inferência | 1,25x | 1,05x | 1,02x | 1,00x |
| Teto diário de comissão de inferência | US$ 1,50 | US$ 1,20 | US$ 1,00 | Sem comissão |
| Solicitações de modelo integrado | 20/min e 500/dia | 150/min | 1.000/min | — |
| Tokens de entrada do modelo integrado | 1.000.000/min | 15.000.000/min | 60.000.000/min | — |
| Solicitações BYOK | 30/min | 150/min | 1.000/min | — |
| Contexto máximo | 64.000 tokens de entrada | — | — | — |
| Cota mensal de modelo de assinatura | Não disponível | Incluído | Incluído | Incluído |
| **Conta e suporte** |  |  |  |  |
| Cota de armazenamento | 30 MB | 2 GB | 10 GB | 20 GB |
| Custo por GB excedente | Não disponível | US$ 0,50/GB/mês | US$ 0,30/GB/mês | US$ 0,20/GB/mês |
| Retenção de conversas | 2 horas | 2 dias | 14 dias | 30 dias |
| Retenção do histórico de pesquisa RAG | 2 horas | 3 dias | 14 dias | 30 dias |
| Taxa de serviço nos recargas de crédito | 5% (mínimo US$ 0,20) | Nenhuma | Nenhuma | Nenhuma |
| Nível de suporte | E-mail | Prioritário | Prioritário | Dedicado |

Os valores do plano Gratuito nesta tabela aplicam-se a contas não verificadas; [contas verificadas](#contas-verificadas) obtêm limites de inferência mais elevados.

O histórico de pesquisa RAG é a lista de pesquisas exibida em [Observabilidade RAG](https://docs.aivax.net/pt-br/docs/rag/observability.md#search-history).

As solicitações de modelo integrado são limitadas tanto pela contagem de solicitações quanto pelos tokens de entrada. Os grupos de limite de taxa do modelo ajustam os limiares de contagem de solicitações:

| Grupo de limite de taxa | Multiplicador do limiar |
| --- | --- |
| Comum | 1,0x |
| Descontado | 0,5x |
| Baixo | 0,3x |
| Gratuito | 0,1x |

Por exemplo, uma conta Pro tem normalmente 150 solicitações de modelo integrado por minuto. Com um grupo de modelo `Descontado`, o limiar ajustado é de 75 solicitações por minuto.

As solicitações BYOK usam uma chave de provedor configurada no gateway e contam para o limite BYOK do plano.

Os limites de taxa são compartilhados entre todas as chaves de API da mesma conta. Uma solicitação que excederia uma janela ativa retorna `429 Too Many Requests`; ajuste as solicitações e use retentativas com limite e backoff.

Contas personalizadas têm limites acordados com a equipe da AIVAX.

## Contas verificadas

Uma conta torna-se verificada quando possui ou teve um plano pago, ou quando tem pelo menos 30 dias de idade e adicionou pelo menos US$ 10 em créditos pagos. A verificação é aplicada automaticamente e mantida posteriormente. `GET /api/v1/accounts` reporta isso em `isVerified`.

Contas verificadas no plano Gratuito obtêm limites de inferência mais elevados. Os [planos de codificação](https://docs.aivax.net/pt-br/docs/pricing/coding-plans.md) baseiam-se nesses limites:

| Limite | Gratuito | Gratuito Verificado |
| --- | --- | --- |
| Solicitações de modelo integrado | 20/min e 500/dia | 30/min e 3.000/dia |
| Tokens de entrada do modelo integrado | 1.000.000/min | 3.000.000/min |
| Solicitações BYOK | 30/min | 50/min |
| Contexto máximo | 64.000 tokens de entrada | — |

Todos os outros limites do plano Gratuito permanecem os mesmos.

## Limites do produto

Os limites de taxa gerais da conta são compartilhados entre as chaves de API da conta. Uma solicitação de API rejeitada por exceder um desses limites de taxa retorna `429 Too Many Requests`. A validação de solicitações e os limites de sessão são separados e aplicam-se conforme descrito abaixo.

### RAG e coleções

| Limite | Gratuito | Pro | Max | Ultimate |
| --- | --- | --- | --- | --- |
| Coleções | 5 | 100 | 1.000 | — |
| Documentos por conta | 2.000 | 200.000 | — | — |
| Documentos por coleção | 1.000 | 50.000 | 250.000 | 500.000 |
| Pesquisas | 20/min | 300/min | 1.500/min | 3.000/min |
| Solicitações de reranking | 30/min | 500/min | 3.000/min | — |
| Tempo de processamento Reflex | 30 minutos/dia | 3 horas/dia | 12 horas/dia | — |
| Inserções de documentos | 500/dia | 5.000/dia | 50.000/dia | — |
| Documentos por importação JSONL multipart | 1.000 | 5.000 | 100.000 | 1.000.000 |
| Documentos por importação JSONL WebSocket | 10.000 | 50.000 | 1.000.000 | 10.000.000 |
| Arquivos do Media Injector | 2/dia | 20/dia | 250/dia | 1.000/dia |

O limite de solicitações de reranking aplica-se ao [endpoint de reranking](https://docs.aivax.net/pt-br/docs/rag/reflex.md) e às pesquisas RAG que utilizam um reranker. Se uma importação exceder o limite por importação, divida-a em múltiplas importações. Os limites de documentos contam os documentos armazenados; atualizar um documento existente não é afetado. Uma vez atingido um limite, a criação de um documento retorna `400 Bad Request`. Consulte [Coleções](https://docs.aivax.net/pt-br/docs/rag/collections.md), [Documentos](https://docs.aivax.net/pt-br/docs/rag/documents.md) e [Reflex](https://docs.aivax.net/pt-br/docs/rag/reflex.md).

### Processamento de dados

| Limite | Gratuito | Pro | Max | Ultimate |
| --- | --- | --- | --- | --- |
| Documentos de classificação de texto | 30/min e 300/dia | 500/min | 2.500/min | 10.000/min |
| Documentos de extração, resumo e refinamento de instrução | 10/min e 300/dia | 100/min | 1.000/min | 2.500/min |
| Documentos de segmentação de texto | 10/min e 100/dia | 300/min | 1.000/min | 2.500/min |
| Solicitações de tradução | 30/min e 300/dia | 100/min | 1.000/min | 2.500/min |
| Solicitações de descrição de mídia | 10/min e 40/hora | 40/min | 100/min | 200/min |
| Solicitações de decisão semântica | 10/min | 30/min | 200/min | — |

Os limites de classificação, extração, resumo e segmentação contam cada item na matriz `documents` da solicitação; extração, resumo e refinamento de instrução compartilham uma única cota. Os limites de tradução, descrição de mídia e decisão semântica contam as solicitações HTTP. Consulte [Classificação](https://docs.aivax.net/pt-br/docs/data-processing/classification.md), [Extração](https://docs.aivax.net/pt-br/docs/data-processing/extraction.md), [Resumo](https://docs.aivax.net/pt-br/docs/data-processing/summarization.md), [Refinamento de Instrução](https://docs.aivax.net/pt-br/docs/data-processing/instruction-refinement.md), [Segmentação de texto](https://docs.aivax.net/pt-br/docs/data-processing/text-segmentation.md), [Traduções](https://docs.aivax.net/pt-br/docs/data-processing/translations.md), [Descrições de mídia](https://docs.aivax.net/pt-br/docs/data-processing/media-descriptions.md) e [Decisões Semânticas](https://docs.aivax.net/pt-br/docs/data-processing/decisions.md).

### Julia-1

| Limite | Valor |
| --- | --- |
| Perguntas por solicitação | 1–32 |
| Escolhas ou níveis de pontuação por pergunta | 2–20 |
| Opções booleanas | Exatamente duas: false e true |
| Contexto combinado por pergunta | 1.024 tokens, incluindo estado, pergunta, opções e tokens especiais |
| Orçamento de pergunta e opções | 256 tokens dentro do contexto combinado |
| Descrição de uma opção individual | No máximo 48 tokens |
| Limite de payload de decisão | 256 KiB |

Estes limites interagem: vinte opções podem exceder o orçamento de pergunta e opções mesmo se cada descrição couber no seu limite individual. Entradas que excedem um limite são rejeitadas, não truncadas; encurte as descrições ou reduza a contagem de opções.

### Fala

| Limite | Gratuito | Pro | Max | Ultimate |
| --- | --- | --- | --- | --- |
| Solicitações standalone de texto-para-fala | 3/min e 40/hora | 20/min | 100/min | 300/min |
| Solicitações standalone de transcrição de áudio | 3/min e 40/hora | 20/min | 100/min | 300/min |

Texto-para-fala e transcrição têm cotas separadas com os mesmos valores. [Sessões de Voz](https://docs.aivax.net/pt-br/docs/inference/voice-session.md) não estão sujeitas a essas cotas standalone. Consulte [Texto-para-fala](https://docs.aivax.net/pt-br/docs/generations/speech.md) e [Fala-para-texto](https://docs.aivax.net/pt-br/docs/generations/audio-transcriptions.md).

### Ferramentas integradas e pesquisa web

| Limite | Gratuito | Pro | Max | Ultimate |
| --- | --- | --- | --- | --- |
| Pesquisa web | 15/dia | 500/dia | 4.000/dia | 10.000/dia |
| Pesquisa X/Twitter | Não disponível | 200/dia | 3.000/dia | 10.000/dia |
| Geração de documentos e páginas web | 5/dia | 500/dia | 15.000/dia | 50.000/dia |
| Geração e edição de imagens | 5/dia | 150/dia | 1.500/dia | 5.000/dia |
| Ações gerais de serviço | 30/dia | 2.500/dia | 30.000/dia | 100.000/dia |
| Comandos Bash | 300/hora | 30.000/hora | 100.000/hora | — |

O limite de geração de imagens é compartilhado pela ferramenta integrada, pela [API de geração de imagens](https://docs.aivax.net/pt-br/docs/generations/images.md) e pelo [Media generation MCP](https://docs.aivax.net/pt-br/docs/mcp-utilities/media-generation-mcp.md). Consulte [Ferramentas integradas](https://docs.aivax.net/pt-br/docs/tools/builtin-tools.md), [Pesquisa Web](https://docs.aivax.net/pt-br/docs/web-foundation/web-search.md) e [Shell](https://docs.aivax.net/pt-br/docs/tools/shell.md).

### Geração de imagens

A API REST de geração de imagens aceita até 16 imagens de referência por solicitação quando o modelo as suporta. Cada referência pode ser uma URL HTTP(S) pública ou um data URI com até 8 MB de dados de imagem. A largura e a altura de saída devem estar entre 64 e 4096 pixels, e `quality` deve ser um inteiro de 1 a 100.

Consulte [Ferramentas integradas e pesquisa web](#ferramentas-integradas-e-pesquisa-web) para o limite diário compartilhado.

### Media generation MCP

A ferramenta `generate_image` aceita até quatro URLs de imagens de referência HTTP(S) públicas por chamada quando o modelo suporta referências. Data URIs não são aceitos. Consulte [Ferramentas integradas e pesquisa web](#ferramentas-integradas-e-pesquisa-web) para o limite diário compartilhado.

### Batch e Testes Agentic

| Limite | Gratuito | Pro | Max | Ultimate |
| --- | --- | --- | --- | --- |
| Itens de fluxo de trabalho Batch processados | 500/dia | 25.000/dia | 250.000/dia | — |
| Novas execuções de Teste Agentic | 5/min | 20/min | 100/min | — |
| Execuções concorrentes de Teste Agentic | 1 | 4 | 6 | 8 |
| Gerações assíncronas em fila | 1.000/hora | 50.000/hora | 250.000/hora | 750.000/hora |

O processamento Batch pausado pela cota diária retoma após o reset da janela. Gerações assíncronas acima do limite horário são rejeitadas quando em fila. Consulte [Batch](https://docs.aivax.net/pt-br/docs/inference/batch/workflows.md#limits), [Gerações assíncronas](https://docs.aivax.net/pt-br/docs/inference/batch/async-generations.md) e [Testes Agentic](https://docs.aivax.net/pt-br/docs/inference/agentic-tests.md#pricing-and-limits).

### Configuração de Teste Agentic

Cada teste aceita até 16 `resources` e 16 `hooks`.

### Solicitações Reflex

Cada solicitação aceita até 15.000 documentos candidatos e retorna até 50 resultados classificados em todos os planos.

### Pesquisa web

Solicitações diretas à API retornam 1–25 resultados por solicitação (`topn`).

### Fetch e OCR

Cada item pode ter até 50 MB.

### Memória

O conteúdo de cada memória é limitado a 10 KB.

### Importações em lote

Estes limites de importação aplicam-se a todos os planos:

| Limite | Valor |
| --- | --- |
| Arquivos por solicitação de importação | 1.000 |
| Tamanho total da importação | 100 MiB/solicitação |
| Tamanho de arquivo único importado | 10 MiB |

### Sessões do cliente de chat

Dois limites aplicam-se a cada sessão do cliente de chat, em todos os canais:

| Limite | Padrão | O que acontece quando é atingido |
|---|---|---|
| `messagesPerHour` | 20 | Novas mensagens dessa sessão são rejeitadas até que a janela horária permita novamente. |
| `maxMessages` | 500 | A sessão não pode receber mais mensagens, e o usuário deve iniciar uma nova conversa. |

### Collections MCP

| Limite | Valor |
| --- | --- |
| Termos de pesquisa por chamada de pesquisa | 10 |
| Caracteres em todos os termos de pesquisa | 500 |
| Caracteres retornados por chamada get document | 100.000 |

### Filtros de documento

Estes limites aplicam-se a cada filtro, incluindo aqueles usados pela pesquisa de memória e pelo Collections MCP.

| Limite | Valor |
| --- | --- |
| Comprimento do filtro | 2.048 caracteres por string |
| Condições | 32 por string |
| Aninhamento de parênteses e `not` | 8 níveis |
| Valores em uma lista `in` | 100 |
| Comprimento de um valor de texto ou chave de metadado | 256 caracteres |
| Chaves em um caminho de metadado | 8 |
| Comprimento mínimo `contains` | 3 caracteres |
| Tempo de execução | 10 segundos |

### Shell

Estes limites aplicam-se a todos os planos. Consulte [Ferramentas integradas e pesquisa web](#ferramentas-integradas-e-pesquisa-web) para o limite horário do plano.

| Limite | Valor |
| --- | --- |
| Tempo por comando | 60 segundos |
| Saída retornada ao modelo | 4.096 caracteres |
| Upload da API de arquivos Shell | Corpo da solicitação máximo de 100 MB |

## Cotás diárias de assinatura incluídas

Todo plano inclui cotas diárias separadas para os serviços abaixo. Cada comparação refere-se ao mesmo serviço no plano Gratuito. A cota não utilizada de um serviço não pode cobrir outro.

| Serviço incluído | Gratuito | Pro | Max | Ultimate |
| --- | --- | --- | --- | --- |
| Embeddings de pesquisa e inserção RAG | 10.000 tokens | 25× Gratuito | 500× Gratuito | 2.500× Gratuito |
| Reranking com Reflex | 2.000 tokens de entrada | 4× Gratuito | 20× Gratuito | 50× Gratuito |
| Decisões semânticas com modelos elegíveis | 20.000 tokens de entrada | 2× Gratuito | 3× Gratuito | 5× Gratuito |
| Extração de Fetch e OCR | 1.000 PUs | 8× Gratuito | 25× Gratuito | 50× Gratuito |

Pesquisas RAG e inserções de documentos compartilham a cota de embedding. Ela não cobre geração de respostas, processamento de mídia, extração, resumo, classificação ou segmentação. A cota de decisão semântica cobre apenas modelos de decisão elegíveis; consulte [Decisões Semânticas](https://docs.aivax.net/pt-br/docs/data-processing/decisions.md#usage-and-cost).

O uso além de uma cota é cobrado nas taxas normais; consulte [Preços](https://docs.aivax.net/pt-br/docs/pricing/product-pricing.md). As cotas são repostas diariamente, e o painel mostra o consumo atual. Elas não cobrem a inferência de modelos de texto; os modelos de assinatura usam uma [cota mensal](#cota-mensal-de-modelo-de-assinatura) separada. Para um tutorial, consulte [Free RAG API on AIVAX Free](https://aivax.net/blog/free-tier-for-rag-reflex-decisions-and-ocr/).

## Cota mensal de modelo de assinatura

Pro, Max e Ultimate incluem uma cota mensal para modelos de assinatura. A cota é renovada um mês após o seu primeiro uso em cada ciclo, e todos os modelos de assinatura a compartilham. Max inclui 5× a cota Pro, e Ultimate inclui 10× a cota Pro. Os [planos de codificação](https://docs.aivax.net/pt-br/docs/pricing/coding-plans.md) têm suas próprias cotas. Para os modelos disponíveis, consulte [Modelos de assinatura](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md).

Os modelos de assinatura são os modelos do catálogo cujos nomes começam com `@aivax-subscription/`. Usá-los nunca debita o saldo da conta; todos os outros modelos são cobrados no saldo como habitualmente. Para identificá-los, verifique `flags.isSubscription` em `GET /api/v1/information/models.json` ou `_details.provider_model.subscription` em `GET /v1/models`.

Quando a cota se esgota, ou o plano não possui nenhuma, uma solicitação a um modelo de assinatura retorna `429 Too Many Requests`. Até a renovação da cota, selecione outro modelo ou faça upgrade do plano.

A resposta do saldo da conta relata a cota como uma porcentagem usada, em um consumo de assinatura do tipo `InferenceMonthly`. Consulte [Get Account Balance](https://inference.aivax.net/apidocs/llms.txt?endpoint=GET%20%2Fapi%2Fv1%2Finformation%2Fbalance).

## Estimando PUs e tokens

O uso é medido em unidades de processamento (PUs) ou tokens, dependendo do serviço. Os exemplos abaixo ajudam a estimar o tamanho de uma carga de trabalho. Eles são aproximações (`≈`), não valores garantidos; o valor exato é relatado nos campos de uso de cada resposta.

**Unidades de processamento de Fetch e OCR**

| Conteúdo | PUs Aproximados |
| --- | --- |
| Arquivo de texto puro ou Markdown | 0 |
| PDF ou DOCX de texto nativo, 10 páginas | ≈ 1 (mínimo de 1 PU por item) |
| Página web que renderiza em 1 a 3 segundos | ≈ 10–30 (10 PUs por segundo de renderização) |
| Foto ou captura de tela com texto | ≈ 40–50 |
| PDF digitalizado, 10 páginas | ≈ 400–500 |

Páginas com uma camada de texto custam quase nada; páginas digitalizadas e imagens passam por OCR e aumentam o total.

**Tokens**

| Conteúdo | Tokens Aproximados |
| --- | --- |
| Consulta de pesquisa RAG, como "como redefino minha senha se perdi acesso ao meu e-mail?" | ≈ 10–30 |
| Uma página de texto em inglês, cerca de 500 palavras | ≈ 650–750 |
| Chunk de documento RAG de 1.500 caracteres | ≈ 350–400 |
| Reranking Reflex de 50 candidatos com cerca de 300 tokens cada | ≈ 15.000–16.000, já que a consulta é pontuada com cada candidato |
| Um livro de 300 páginas, cerca de 300 palavras por página | ≈ 110.000–130.000 |

As estimativas de tokens assumem texto em inglês, onde um token corresponde a cerca de quatro caracteres. Outros idiomas, código e JSON geralmente precisam de mais tokens para o mesmo conteúdo. Em completions de chat, o histórico de conversas e as instruções do sistema são enviados novamente a cada turno.

## Chaves de API públicas

Chaves públicas têm limites adicionais independentes do plano da conta.

| Escopo | Limites de solicitação |
| --- | --- |
| Por endereço remoto | 3/5s, 20/min, 300/hora, 1.000/dia |
| Global por chave | 10/5s, 60/min, 1.500/hora, 10.000/dia |

| Escopo | Limites de tokens |
| --- | --- |
| Por endereço remoto | 100.000/5min, 500.000/30min, 2.000.000/6h, 5.000.000/dia |
| Global por chave | 500.000/5min, 2.000.000/30min, 10.000.000/6h, 25.000.000/dia |

Chaves públicas podem ser usadas para completions de chat, os endpoints `/api/v1/generations/*`, pesquisa semântica RAG e geração de respostas RAG. Para completions de chat, chaves públicas também exigem um UUID completo do AI Gateway, restringem parâmetros de solicitação e omitem superfícies de ferramentas do lado do servidor. Consulte [Autenticação](https://docs.aivax.net/pt-br/docs/authentication.md).
