Source: https://docs.aivax.net/pt-br/docs/pricing/product-pricing.html

# Precificação de Produtos

A AIVAX cobra o uso do saldo da conta em USD. Encontre as taxas dos produtos e as regras de faturamento nas referências abaixo. Esta página abrange as regras compartilhadas por todos os produtos.

Veja [preços de assinatura](https://aivax.net/pricing) e [Planos de Codificação](https://docs.aivax.net/pt-br/docs/pricing/coding-plans.md) para preços de planos mensais e [Planos e limites](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md) para cotas em nível de conta. **M** significa um milhão de tokens; **1k** significa mil unidades. Preços aproximados (`~`) variam conforme o modelo utilizado e o trabalho realizado.

## Precificação de produtos

| Área | Onde encontrar as taxas |
| --- | --- |
| Inferência e moderação | [Inferência e moderação](#inference-and-moderation) |
| Testes Agentic | [Testes Agentic](#agentic-tests) |
| Voz e Realtime | [Voz e Realtime](https://docs.aivax.net/pt-br/docs/inference/voice-session.md#billing-and-limits) |
| Coleções RAG, busca e respostas | [Coleções RAG](#rag-collections) |
| Media Injector | [Media Injector](#media-injector) |
| Reflex | [Reflex](#reflex) |
| Busca na Web e busca no X | [Busca na Web e no X](#web-and-x-search) |
| Fetch e OCR | [Fetch e OCR](#fetch-and-ocr) |
| Geração de imagens | [Geração de imagens](#image-generation) |
| Texto para fala e fala para texto | [Texto para fala](https://docs.aivax.net/pt-br/docs/generations/speech.md) e [Fala para texto](https://docs.aivax.net/pt-br/docs/generations/audio-transcriptions.md) |
| Descrições de mídia, decisões, classificação e segmentação | [Descrições de mídia](#media-descriptions), [Modelos de decisão](https://aivax.net/models#decisions), [Classificação de texto](#text-classification) e [Segmentação de texto](#text-segmentation) |
| Extração e resumo de documentos | [Extração](#extraction) e [Resumo](#summarization) |
| Traduções | [Traduções](https://docs.aivax.net/pt-br/docs/data-processing/translations.md) |
| Ferramentas integradas e memória | [Ferramentas integradas e memória](#built-in-tools-and-memory) |

### Geração de imagens

Somente as imagens entregues são cobradas. O processamento do prompt está incluído, e alguns modelos cobram separadamente pelas imagens de referência. Nenhum multiplicador de conta ou plano se aplica. Para as taxas atuais, consulte o [Catálogo de Modelos](https://aivax.net/models#image-generation).

### Inferência e moderação

As taxas de inferência dependem do modelo selecionado, do provedor, do tamanho da entrada e do tipo de mídia. A moderação é cobrada separadamente em Unidades de Processamento (PUs); seu preço por PU varia conforme o modelo e o provedor utilizados. O [multiplicador de plano](#plan-multipliers) aplica-se à inferência e moderação de modelos integrados. O BYOK não é afetado por ele.

| Descrição | Precificação |
| --- | ---: |
| Inferência do modelo de IA e do AI Gateway | Taxas do modelo e provedor selecionados |
| Moderação de entrada | Preço variável por PU; separado da cobrança principal de inferência |

### Testes Agentic

Cada teste inclui as cobranças de inferência do modelo selecionado ou do AI Gateway, além do uso de usuário simulado e juiz nas taxas do perfil selecionado. O [multiplicador de plano](#plan-multipliers) aplica-se.

| Descrição | Precificação |
| --- | ---: |
| Modelo ou AI Gateway sob teste | Taxas regulares de inferência |
| Perfil baixo - usuário simulado | Entrada **$0,25/M tokens**; cache **$0,025/M tokens**; saída **$1,50/M tokens** |
| Perfil baixo - juiz | Entrada **$0,30/M tokens**; cache **$0,03/M tokens**; saída **$2,50/M tokens** |
| Perfil médio - usuário simulado | Entrada **$0,75/M tokens**; cache **$0,075/M tokens**; saída **$3,75/M tokens** |
| Perfil médio - juiz | Entrada **$0,75/M tokens**; cache **$0,075/M tokens**; saída **$3,75/M tokens** |
| Perfil alto - usuário simulado | Entrada **$0,75/M tokens**; cache **$0,075/M tokens**; saída **$3,75/M tokens** |
| Perfil alto - juiz | Entrada **$1,25/M tokens**; cache **$0,15/M tokens**; saída **$4,25/M tokens** |

### Coleções RAG

Indexação e busca são cobradas pelo uso de tokens. As respostas geradas pelo RAG são cobradas separadamente do embedding da consulta, e seu preço varia conforme o modelo de resumo. O multiplicador de plano aplica-se.

| Descrição | Precificação |
| --- | ---: |
| Embedding de texto da coleção | **$0,015/M tokens** |
| Busca - falha no cache da consulta | **$0,015/M tokens** |
| Busca - acerto no cache da consulta | Zero |
| Geração de resposta RAG | **~$0,50/M tokens**, excluindo taxas da consulta |
| Deduplicação da coleção | **$0,05/1k PUs** |

### Media Injector

A indexação de documentos é cobrada como embedding de texto de coleção; veja [Coleções](#rag-collections). O Media Injector é cobrado pela entrada, entrada em cache, saída e uso de mídia do trabalho de processamento, além do custo normal de embedding dos documentos gerados. As taxas dependem do tipo de mídia e do volume de tokens de entrada.

| Media Injector | Precificação |
| --- | ---: |
| PDFs e imagens - até 272K tokens de entrada | Entrada **$0,30/M tokens**; cache **$0,03/M tokens**; saída **$1,80/M tokens** |
| PDFs e imagens - acima de 272K tokens de entrada | Entrada **$0,60/M tokens**; cache **$0,06/M tokens**; saída **$3,60/M tokens** |
| Áudio - até 256K tokens de entrada | Entrada/mídia **$0,60/M tokens**; cache **$0,12/M tokens**; saída **$3,00/M tokens** |
| Áudio - acima de 256K tokens de entrada | Entrada/mídia **$1,20/M tokens**; cache **$0,24/M tokens**; saída **$6,00/M tokens** |
| Vídeo | Entrada/mídia **$0,45/M tokens**; cache **$0,045/M tokens**; saída **$3,75/M tokens** |

### Reflex

O Reflex é cobrado por tokens de entrada, com uma taxa menor para entrada em cache. Contas com [Compartilhamento de Dados](https://docs.aivax.net/pt-br/docs/pricing/data-sharing.md) habilitado recebem um desconto em operações de reranking elegíveis.

| Descrição | Precificação |
| --- | ---: |
| Reflex - falha no cache | **$0,015/M tokens** |
| Reflex - acerto no cache | **$0,005/M tokens** |

### Busca na Web e busca no X

A Busca na Web é cobrada por pesquisa. Chamadas através do [Web utilities MCP](https://docs.aivax.net/pt-br/docs/mcp-utilities/web-utilities-mcp.md) usam a mesma precificação da ferramenta integrada correspondente e são cobradas na conta autenticada. A inferência do modelo, quando usada, é cobrada separadamente.

| Descrição | Precificação |
| --- | ---: |
| Busca na Web | **$5/1k pesquisas** |
| Busca no X (Twitter) | **$5/1k pesquisas** |

### Fetch e OCR

A extração de Fetch e OCR é medida em `processingUnits`. Cada extração é coberta pela cota diária incluída ou cobrada nas taxas mostradas aqui. Veja [Cotas diárias incluídas na assinatura](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#included-daily-subscription-allowances) para as regras da cota.

| Descrição | Precificação |
| --- | ---: |
| Extração de Fetch e OCR - Free | Cota diária base; itens não cobertos **$0,15/1k PUs** |
| Extração de Fetch e OCR - Pro | Cota diária **8× Free**; itens não cobertos **$0,05/1k PUs** |
| Extração de Fetch e OCR - Max | Cota diária **25× Free**; itens não cobertos **$0,03/1k PUs** |
| Extração de Fetch e OCR - Ultimate | Cota diária **50× Free**; itens não cobertos **$0,02/1k PUs** |
| Conversão JSON do Fetch (`responseSchema`) | Preço variável baseado em inferência por PU; cobrado separadamente, sem cota diária de extração |

A conversão JSON opcional é medida separadamente em `jsonProcessingUnits` e não tem preço na taxa do OCR. O multiplicador de inferência do plano aplica-se a ela. Omitir `responseSchema` ou defini-lo como `null` desativa a conversão e não gera cobrança de conversão JSON. Não some ambas as contagens e aplique a taxa do OCR ao total.

Exemplos, assumindo itens não cobertos pela cota diária:

- Texto simples e Markdown consomem zero PUs.
- Uma página HTML relatando `processingUnits: 23` custa $0,00115 no Pro.
- Um PDF digitalizado relatando `processingUnits: 400` custa $0,06 no Free, $0,02 no Pro, $0,012 no Max e $0,008 no Ultimate. Os PUs do OCR variam com cada documento.

### Classificação de texto

| Descrição | Precificação |
| --- | ---: |
| Classificação de texto | **$0,015/M tokens** |

### Extração

A extração é cobrada pelos tokens de entrada de cada documento. Tokens de saída não são cobrados.

| Descrição | Precificação |
| --- | ---: |
| Entrada de extração | **$0,04/M tokens** |

### Descrições de mídia

| Descrição | Precificação |
| --- | ---: |
| Descrições de mídia | **~$1,50/M tokens** |

O preço é aproximado e depende do mecanismo selecionado. `InferenceHigh` custa mais que `InferenceLow`; `Ocr` e `Stt` são cobrados como uso de OCR e fala para texto.

### Resumo

O resumo é cobrado pelos tokens de entrada de cada documento. Tokens de saída não são cobrados.

| Descrição | Precificação |
| --- | ---: |
| Entrada de resumo | **$0,04/M tokens** |

### Segmentação de texto

| Descrição | Precificação |
| --- | ---: |
| Sem sanitização | **$0,10/M tokens de entrada** |
| Com `sanitize: true` | Baseado no uso de inferência para o modelo selecionado |

### Ferramentas integradas e memória

Veja [Busca na Web e busca no X](#web-and-x-search) para cobranças de busca. O [multiplicador de plano](#plan-multipliers) aplica-se às cobranças baseadas em tokens. A inferência do modelo usada para invocar uma ferramenta ainda é cobrada em sua taxa regular. A geração de imagens é cobrada nas taxas do modelo selecionado; veja [Geração de imagens](#image-generation).

| Descrição | Precificação |
| --- | ---: |
| [Memória](https://docs.aivax.net/pt-br/docs/tools/builtin-tools.md#memory) | Salvar ou substituir conteúdo: embedding de documento; busca semântica `query`: embedding de consulta RAG; busca `filter`: sem custo |
| Solicitações avançadas | Sem cobrança separada |
| Geração de documento | Sem cobrança separada |
| Geração de página web | Sem cobrança separada |

## Cotas diárias incluídas

Todo plano inclui cotas diárias para embeddings RAG, reranking Reflex, decisões semânticas e extração de Fetch/OCR. O uso além da cota é cobrado nas taxas do produto. Compare as cotas em [Planos e limites](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#included-daily-subscription-allowances). Essas cotas não cobrem a inferência de modelos de texto; veja [Modelos de assinatura](#subscription-models).

## Modelos de assinatura

Pro, Max, Ultimate e os [Planos de Codificação](https://docs.aivax.net/pt-br/docs/pricing/coding-plans.md) incluem uma cota mensal para modelos de assinatura, os modelos do catálogo cujos nomes começam com `@aivax-subscription/`. Usá-los nunca debita o saldo da conta; outros modelos são cobrados em suas taxas. Quando a cota for esgotada, ou em planos sem uma, as solicitações a modelos de assinatura retornarão `429 Too Many Requests`. Veja [Modelos de assinatura](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md) e [Cota mensal de modelos de assinatura](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#monthly-subscription-model-quota).

## Armazenamento

Cada plano inclui armazenamento. No Pro, Max e Ultimate, o armazenamento além do valor incluído é cobrado nas taxas mensais abaixo. [Planos de Codificação](https://docs.aivax.net/pt-br/docs/pricing/coding-plans.md) aceitam armazenamento além do valor incluído sem cobrança adicional, e o armazenamento Free não pode ser expandido.

| Descrição | Precificação |
| --- | ---: |
| Armazenamento Free | **30 MB incluídos**; sem expansão |
| Armazenamento Coder Lite | **50 MB incluídos**; excesso não cobrado |
| Armazenamento Coder Plus | **100 MB incluídos**; excesso não cobrado |
| Armazenamento Pro | **2 GB incluídos**; excesso **$0,50/GB/mês** |
| Armazenamento Max | **10 GB incluídos**; excesso **$0,30/GB/mês** |
| Armazenamento Ultimate | **20 GB incluídos**; excesso **$0,20/GB/mês** |

## Cabeçalho de custo da solicitação

As respostas da API incluem um cabeçalho `Consumed-Credits` com o total cobrado pela solicitação em USD, por exemplo `Consumed-Credits: 0.000184`. O valor inclui o multiplicador de plano e todos os itens cobrados durante a solicitação. O cabeçalho é omitido quando nada foi cobrado; trate um cabeçalho ausente como zero.

Respostas transmitidas e trabalho assíncrono, como [Batch](https://docs.aivax.net/pt-br/docs/inference/batch/workflows.md), não incluem este cabeçalho. Use seus registros de uso da conta como fonte da verdade para faturamento.

## Desconto de Compartilhamento de Dados

Contas que habilitam o [Compartilhamento de Dados](https://docs.aivax.net/pt-br/docs/pricing/data-sharing.md) recebem um desconto de 10% em embeddings de consulta RAG e reranking enquanto o compartilhamento estiver habilitado.

## Multiplicadores de plano

As taxas de uso estão sujeitas ao imposto de inferência do plano:

| Plano | Imposto de inferência | Teto diário na inferência do modelo |
| --- | ---: | ---: |
| Free | +25% | $1,50 |
| Pro | +5% | $1,20 |
| Max | +2% | $1,00 |
| Ultimate | 0% | Não aplicável |

Uma vez que o imposto de inferência do dia atinja o teto, a inferência do modelo restante naquele dia é cobrada apenas nas taxas do modelo. Outros serviços incluem o multiplicador de plano em suas próprias taxas.

O uso BYOK não é afetado pelos impostos de inferência. Veja [Geração de imagens](#image-generation) para sua isenção do multiplicador de plano.

## Pagamentos pendentes de assinatura

Se uma finalização de compra de assinatura estiver pendente, use o link de pagamento mostrado na conta ou no console de Parceiros para completá-la. Se o provedor de pagamento já estiver processando um pagamento de assinatura sem um link de finalização de compra, verifique as faturas da conta antes de iniciar outro pagamento.

## Renovação de assinatura

Assinaturas em contas suspensas pela AIVAX não renovam automaticamente enquanto a conta estiver suspensa. Verifique sua assinatura após o acesso à conta ser restaurado.

## Crédito de boas-vindas de assinatura

Quando sua primeira assinatura paga da AIVAX for confirmada, você receberá US$1,00 em seu saldo de conta regular. Use-o para qualquer uso da AIVAX normalmente cobrado nesse saldo. O crédito é válido por 365 dias, é concedido uma vez por conta e não gera nota fiscal de serviço. A cobrança da assinatura é faturada separadamente.

## Recargas de crédito

Adicionar créditos cobra o valor escolhido por você mais a taxa do processador de pagamentos e os [impostos sobre pagamentos](#taxes-on-payments). Apenas o valor escolhido é adicionado ao seu saldo. No Free, uma taxa de serviço de 5% do valor, com mínimo de $0,20, também é adicionada; planos pagos não pagam taxa de serviço. O recarga mínima antes de taxas e impostos é o equivalente em USD a R$5,00. O painel mostra o mínimo atual e o total antes de você confirmar o pagamento.

## Impostos sobre pagamentos

Todo pagamento, incluindo recargas de crédito e assinaturas, inclui impostos brasileiros adicionados sobre o valor devido: cerca de 11,33% do total em impostos de serviço e 2% em IOF. Por exemplo, um pagamento de assinatura de $19,00 cobra $21,92. Os preços listados dos planos não incluem impostos, e cada recibo os lista.
