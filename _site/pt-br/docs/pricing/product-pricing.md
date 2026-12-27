Source: https://docs.aivax.net/pt-br/docs/pricing/product-pricing.html

# Preços dos produtos

A AIVAX cobra o uso do saldo da conta em USD. Encontre as tarifas dos produtos e as regras de cobrança nas referências abaixo. Esta página abrange as regras compartilhadas por todos os produtos.

Consulte [preços de assinatura](https://aivax.net/pricing) e [Planos de Coding](https://docs.aivax.net/pt-br/docs/pricing/coding-plans.md) para os preços mensais dos planos e [Planos e limites](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md) para as cotas em nível de conta. **M** significa um milhão de tokens; **1k** significa mil unidades. Preços aproximados (`~`) variam conforme o modelo utilizado e o trabalho realizado.

## Preços dos produtos

| Área | Onde encontrar as tarifas |
| --- | --- |
| Inferência e moderação | [Inferência e moderação](#inference-and-moderation) |
| Testes Agênticos | [Testes Agênticos](#agentic-tests) |
| Voz e Tempo Real | [Voz e Tempo Real](https://docs.aivax.net/pt-br/docs/inference/voice-session.md#pricing-and-limits) |
| Coleções RAG, busca e respostas | [Coleções RAG](#rag-collections) |
| Media Injector | [Media Injector](#media-injector) |
| Reflex | [Reflex](#reflex) |
| Busca na Web e no X | [Busca na Web e no X](#web-and-x-search) |
| Fetch e OCR | [Fetch e OCR](#fetch-and-ocr) |
| Geração de imagens | [Geração de imagens](#image-generation) |
| Texto para fala e fala para texto | [Texto para fala](https://docs.aivax.net/pt-br/docs/generations/speech.md) e [Fala para texto](https://docs.aivax.net/pt-br/docs/generations/audio-transcriptions.md) |
| Descrições de mídia, decisões, classificação e segmentação | [Descrições de mídia](#media-descriptions), [Modelos de decisão](https://aivax.net/models#decisions), [Classificação de texto](#text-classification) e [Segmentação de texto](#text-segmentation) |
| Extração e sumarização de documentos | [Extração](#extraction) e [Sumarização](#summarization) |
| Traduções | [Traduções](https://docs.aivax.net/pt-br/docs/data-processing/translations.md) |
| Ferramentas integradas e memória | [Ferramentas integradas e memória](#built-in-tools-and-memory) |

### Geração de imagens

Somente imagens entregues são cobradas. O processamento do prompt está incluído, e alguns modelos cobram separadamente por imagens de referência. Para as tarifas atuais, consulte o [Catálogo de Modelos](https://aivax.net/models#image-generation).

### Inferência e moderação

As tarifas de inferência dependem do modelo selecionado, do provedor, do tamanho da entrada e do tipo de mídia. A moderação é cobrada separadamente em Unidades de Processamento (PUs); o preço da PU varia conforme o modelo e o provedor utilizados.

| Descrição | Preço |
| --- | ---: |
| Inferência do modelo de IA e do AI Gateway | Tarifas do modelo e do provedor selecionados |
| Moderação de entrada | Preço variável por PU; separado da cobrança principal de inferência |

### Testes Agênticos

Cada teste inclui as cobranças de inferência do modelo selecionado ou do AI Gateway, além do uso do usuário simulado e do juiz nas tarifas do perfil selecionado.

| Descrição | Preço |
| --- | ---: |
| Modelo ou AI Gateway em teste | Tarifas normais de inferência |
| Perfil Low - usuário simulado | Entrada **US$ 0,25/M tokens**; cache **US$ 0,025/M tokens**; saída **US$ 1,50/M tokens** |
| Perfil Low - juiz | Entrada **US$ 0,30/M tokens**; cache **US$ 0,03/M tokens**; saída **US$ 2,50/M tokens** |
| Perfil Medium - usuário simulado | Entrada **US$ 0,75/M tokens**; cache **US$ 0,075/M tokens**; saída **US$ 3,75/M tokens** |
| Perfil Medium - juiz | Entrada **US$ 0,75/M tokens**; cache **US$ 0,075/M tokens**; saída **US$ 3,75/M tokens** |
| Perfil High - usuário simulado | Entrada **US$ 0,75/M tokens**; cache **US$ 0,075/M tokens**; saída **US$ 3,75/M tokens** |
| Perfil High - juiz | Entrada **US$ 1,25/M tokens**; cache **US$ 0,15/M tokens**; saída **US$ 4,25/M tokens** |

### Coleções RAG

A indexação e a busca são cobradas pelo uso de tokens. As respostas RAG geradas são cobradas separadamente do embedding da consulta, e seu preço varia conforme o modelo de sumarização.

| Descrição | Preço |
| --- | ---: |
| Embedding de texto da coleção | **US$ 0,015/M tokens** |
| Busca - cache miss da consulta | **US$ 0,015/M tokens** |
| Busca - cache hit da consulta | Zero |
| Geração de resposta RAG | **~US$ 0,50/M tokens**, excluindo as tarifas de consulta |
| Deduplicação de coleção | **US$ 0,05/1k PUs** |

### Media Injector

A indexação de documentos é cobrada como embedding de texto de coleção; consulte [Coleções](#rag-collections). O Media Injector é cobrado pela entrada, entrada em cache, saída e uso de mídia do trabalho de processamento, além do custo normal de embedding dos documentos gerados. As tarifas dependem do tipo de mídia e do volume de tokens de entrada.

| Media Injector | Preço |
| --- | ---: |
| PDFs e imagens - até 272K tokens de entrada | Entrada **US$ 0,30/M tokens**; cache **US$ 0,03/M tokens**; saída **US$ 1,80/M tokens** |
| PDFs e imagens - acima de 272K tokens de entrada | Entrada **US$ 0,60/M tokens**; cache **US$ 0,06/M tokens**; saída **US$ 3,60/M tokens** |
| Áudio - até 256K tokens de entrada | Entrada/mídia **US$ 0,60/M tokens**; cache **US$ 0,12/M tokens**; saída **US$ 3,00/M tokens** |
| Áudio - acima de 256K tokens de entrada | Entrada/mídia **US$ 1,20/M tokens**; cache **US$ 0,24/M tokens**; saída **US$ 6,00/M tokens** |
| Vídeo | Entrada/mídia **US$ 0,45/M tokens**; cache **US$ 0,045/M tokens**; saída **US$ 3,75/M tokens** |

### Reflex

O Reflex é cobrado por tokens de entrada, com uma tarifa menor para entrada em cache. Contas com [Compartilhamento de Dados](https://docs.aivax.net/pt-br/docs/pricing/data-sharing.md) ativado recebem um desconto em operações de reranking elegíveis.

| Descrição | Preço |
| --- | ---: |
| Reflex - cache miss | **US$ 0,015/M tokens** |
| Reflex - cache hit | **US$ 0,005/M tokens** |

### Busca na Web e no X

A Busca na Web é cobrada por busca. Chamadas através do [MCP de Utilitários da Web](https://docs.aivax.net/pt-br/docs/mcp-utilities/web-utilities-mcp.md) utilizam o mesmo preço da ferramenta integrada correspondente e são cobradas na conta autenticada. A inferência do modelo, quando utilizada, é cobrada separadamente.

| Descrição | Preço |
| --- | ---: |
| Busca na Web | **US$ 5/1k buscas** |
| Busca no X (Twitter) | **US$ 5/1k buscas** |

### Fetch e OCR

A extração com Fetch e OCR é medida em `processingUnits`. Cada extração é coberta pela franquia diária incluída ou cobrada nas tarifas mostradas aqui. Consulte [Franquias diárias incluídas na assinatura](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#included-daily-subscription-allowances) para as regras da franquia.

| Descrição | Preço |
| --- | ---: |
| Extração com Fetch e OCR - Free | Franquia diária base; itens não cobertos **US$ 0,15/1k PUs** |
| Extração com Fetch e OCR - Pro | Franquia diária **8× Free**; itens não cobertos **US$ 0,05/1k PUs** |
| Extração com Fetch e OCR - Max | Franquia diária **25× Free**; itens não cobertos **US$ 0,03/1k PUs** |
| Extração com Fetch e OCR - Ultimate | Franquia diária **50× Free**; itens não cobertos **US$ 0,02/1k PUs** |
| Conversão JSON do Fetch (`responseSchema`) | Preço variável por PU baseado em inferência; cobrado separadamente, sem franquia diária de extração |

A conversão JSON opcional é medida separadamente em `jsonProcessingUnits` e não tem o preço da tarifa de OCR. Omitir `responseSchema` ou defini-lo como `null` desativa a conversão e não gera cobrança de conversão JSON. Não some as duas contagens e aplique a tarifa de OCR ao total.

Exemplos, assumindo itens não cobertos pela franquia diária:

- Texto simples e Markdown não consomem PUs.
- Uma página HTML informando `processingUnits: 23` custa US$ 0,00115 no Pro.
- Um PDF escaneado informando `processingUnits: 400` custa US$ 0,06 no Free, US$ 0,02 no Pro, US$ 0,012 no Max e US$ 0,008 no Ultimate. As PUs de OCR variam conforme cada documento.

### Classificação de texto

| Descrição | Preço |
| --- | ---: |
| Classificação de texto | **US$ 0,015/M tokens** |

### Extração

A extração é cobrada pelos tokens de entrada de cada documento. Tokens de saída não são cobrados.

| Descrição | Preço |
| --- | ---: |
| Entrada de extração | **US$ 0,04/M tokens** |

### Descrições de mídia

| Descrição | Preço |
| --- | ---: |
| Descrições de mídia | **~US$ 1,50/M tokens** |

O preço é aproximado e depende do mecanismo selecionado. `InferenceHigh` custa mais que `InferenceLow`; `Ocr` e `Stt` são cobrados como uso de OCR e de fala para texto.

### Sumarização

A sumarização é cobrada pelos tokens de entrada de cada documento. Tokens de saída não são cobrados.

| Descrição | Preço |
| --- | ---: |
| Entrada de sumarização | **US$ 0,04/M tokens** |

### Segmentação de texto

| Descrição | Preço |
| --- | ---: |
| Sem sanitização | **US$ 0,10/M tokens de entrada** |
| Com `sanitize: true` | Com base no uso de inferência do modelo selecionado |

### Ferramentas integradas e memória

Consulte [Busca na Web e no X](#web-and-x-search) para as cobranças de busca. A inferência do modelo usada para invocar uma ferramenta ainda é cobrada em sua tarifa normal. A geração de imagens é cobrada nas tarifas do modelo selecionado; consulte [Geração de imagens](#image-generation).

| Descrição | Preço |
| --- | ---: |
| [Memória](https://docs.aivax.net/pt-br/docs/tools/builtin-tools.md#memory) | Salvar ou substituir conteúdo: embedding de documento; busca semântica por `query`: embedding de consulta RAG; busca por `filter`: sem custo |
| Solicitações avançadas | Sem cobrança separada |
| Geração de documentos | Sem cobrança separada |
| Geração de páginas da Web | Sem cobrança separada |

## Franquias diárias incluídas

Todos os planos incluem franquias diárias para embeddings RAG, reranking do Reflex e extração com Fetch/OCR. O uso além da franquia é cobrado nas tarifas dos produtos. Compare as franquias em [Planos e limites](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#included-daily-subscription-allowances). Essas franquias não cobrem inferência de modelos de texto; consulte [Modelos de assinatura](#subscription-models).

## Modelos de assinatura

Pro, Max, Ultimate e os [Planos de Coding](https://docs.aivax.net/pt-br/docs/pricing/coding-plans.md) incluem uma cota mensal para modelos de assinatura, os modelos do catálogo cujos nomes começam com `@aivax-subscription/`. Utilizá-los nunca debita o saldo da conta; outros modelos são cobrados em suas tarifas. Quando a cota se esgota, ou em planos sem cota, solicitações a modelos de assinatura retornam `429 Too Many Requests`. Consulte [Modelos de assinatura](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md) e [Cota mensal de modelos de assinatura](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#cota-mensal-de-modelo-de-assinatura).

## Armazenamento

Cada plano inclui armazenamento. No Pro, Max e Ultimate, o armazenamento além da quantidade incluída é cobrado nas tarifas mensais abaixo. Os [Planos de Coding](https://docs.aivax.net/pt-br/docs/pricing/coding-plans.md) aceitam armazenamento além da quantidade incluída sem cobrança adicional, e o armazenamento Free não pode ser expandido.

| Descrição | Preço |
| --- | --- |
| Armazenamento Free | **30 MB incluídos**; sem expansão |
| Armazenamento Coder Lite | **50 MB incluídos**; excedente não cobrado |
| Armazenamento Coder Plus | **100 MB incluídos**; excedente não cobrado |
| Armazenamento Pro | **2 GB incluídos**; excedente **US$ 0,50/GB/mês** |
| Armazenamento Max | **10 GB incluídos**; excedente **US$ 0,30/GB/mês** |
| Armazenamento Ultimate | **20 GB incluídos**; excedente **US$ 0,20/GB/mês** |

## Cabeçalho de custo da solicitação

Quando disponível, o cabeçalho de resposta `Consumed-Credits` informa o total cobrado pela solicitação em USD, por exemplo `Consumed-Credits: 0.000184`. O valor inclui todos os itens cobrados durante a solicitação.

Um cabeçalho ausente não significa necessariamente que a solicitação foi gratuita. Respostas em streaming e trabalhos assíncronos, como [Batch](https://docs.aivax.net/pt-br/docs/inference/batch/workflows.md), não incluem este cabeçalho. Use os registros de uso da sua conta como fonte confiável para cobrança.

## Desconto de Compartilhamento de Dados

Contas que ativam o [Compartilhamento de Dados](https://docs.aivax.net/pt-br/docs/pricing/data-sharing.md) recebem um desconto de 10% em embeddings de consulta RAG e reranking enquanto o compartilhamento estiver ativado.

## Pagamentos de assinatura pendentes

Se um checkout de assinatura estiver pendente, use o link de pagamento exibido na conta ou no console de Parceiros para concluí-lo. Se o provedor de pagamento já estiver processando um pagamento de assinatura sem um link de checkout, verifique as faturas da conta antes de iniciar outro pagamento.

## Renovação de assinatura

Planos pagos são cobrados por um mês completo e renovam um mês após a confirmação do pagamento de cada ciclo. Fazer upgrade no meio do ciclo cobra os dias restantes do ciclo atual menos os dias não utilizados já pagos, mantendo a mesma data de renovação; downgrades e cancelamentos entram em vigor na próxima renovação.

A `availability` de um plano em `GET /api/v1/subscriptions` e `GET /api/v1/information/plans.json` mostra se ele aceita novas assinaturas e renovações. `AllowPurchases` aceita ambos, `AllowRenewals` continua renovando assinaturas existentes sem aceitar novas, e `NotRenewable` não renova e retorna a conta ao Free ao final do ciclo pago. Novas assinaturas e mudanças para outro plano exigem `AllowPurchases`.

Se o pagamento da renovação falhar, todas as cotas incluídas são pausadas imediatamente, mesmo durante o período de graça. Modelos de assinatura param de aceitar solicitações sem cobrar seu saldo. OCR, embeddings RAG e reranking do Reflex são cobrados do seu saldo nas tarifas normais.

Pague a fatura de renovação na sua conta para voltar a usar suas cotas restantes. Se você mudar de plano, as franquias do novo plano se aplicam quando a mudança entrar em vigor.

Assinaturas em contas suspensas pela AIVAX não são renovadas automaticamente enquanto a conta estiver suspensa. Verifique sua assinatura após o acesso à conta ser restaurado.

## Crédito de boas-vindas da assinatura

Quando a AIVAX confirma seu primeiro pagamento de assinatura, você recebe um crédito único no saldo regular da sua conta. O valor depende daquele primeiro plano:

- **Coder Lite:** US$ 0,05
- **Coder Plus:** US$ 0,50
- **Planos Enterprise (Pro, Max e Ultimate):** US$ 1,00

Você pode usar o crédito por 365 dias para qualquer uso normalmente cobrado do seu saldo. Renovações e mudanças de plano não concedem outro crédito. O crédito não gera nota fiscal de serviço. A assinatura é cobrada separadamente.

## Comissões de parceiros

Quando um cliente paga por uma assinatura ou renovação, sua taxa de comissão se aplica ao valor pago antes dos impostos, sujeito ao limite do plano abaixo. A AIVAX usa as regras em vigor quando confirma o pagamento, mesmo que a fatura tenha sido emitida anteriormente. Mudanças nesses limites não afetam comissões já registradas.

| Plano do cliente | Valor máximo elegível por fatura (USD) |
| --- | --- |
| Coder Lite | Sem limite |
| Coder Plus | Sem limite |
| Pro | US$ 10 |
| Max | US$ 40 |
| Ultimate | US$ 100 |

Por exemplo, com uma taxa de comissão de 50%, uma assinatura Max de US$ 99 rende **US$ 20** (US$ 40 × 50%) para você. Se um desconto reduzir o valor antes dos impostos para US$ 30, você ganha **US$ 15** (US$ 30 × 50%).

Consulte [Parceiros](https://docs.aivax.net/pt-br/docs/partners/partners.md#subscription-commissions) para o console e os campos da API que informam o valor elegível.

## Recargas de crédito

Adicionar créditos cobra o valor escolhido mais a taxa do processador de pagamento e os [impostos sobre pagamentos](#taxes-on-payments). Apenas o valor escolhido é adicionado ao seu saldo. No Free, também é adicionada uma taxa de serviço de 5% do valor, com mínimo de US$ 0,20; planos pagos não pagam taxa de serviço. Para cartões e Pix, a recarga mínima antes de taxas e impostos é o equivalente em USD a R$ 5,00. O painel mostra o mínimo atual e o total antes de você confirmar o pagamento. Cada conta pode criar até 3 links de recarga de crédito por hora, compartilhados entre todos os métodos de pagamento; solicitações acima desse limite retornam `429 Too Many Requests`, portanto aguarde antes de tentar novamente.

Quando disponível, selecione **Crypto** em **Adicionar créditos** para uma recarga única de pelo menos US$ 10,00. O **Subtotal** exclui impostos. A **fatura da AIVAX** já inclui os créditos, qualquer taxa de serviço da AIVAX e impostos. Você paga as taxas de processamento e de rede da NOWPayments além dessa fatura. Por exemplo, uma recarga de US$ 10,00 no Free dá a você US$ 10,00 em créditos e uma fatura da AIVAX de US$ 12,11 antes das taxas de cripto.

Escolha sua moeda e rede no checkout para ver o valor final. Algumas redes exigem um mínimo maior. Verifique se sua carteira entregará o valor total antes do vencimento da cotação, mesmo que cobre uma taxa de transferência separada. A AIVAX adiciona créditos somente após verificar o pagamento integral. Esta opção não cobra um cartão salvo nem altera a cobrança da assinatura.

## Impostos sobre pagamentos

Todo pagamento, incluindo recargas de crédito e assinaturas, inclui impostos brasileiros adicionados sobre o valor devido: cerca de 11,33% do total em impostos sobre serviços e 2% de IOF. Por exemplo, um pagamento de assinatura de US$ 19,00 cobra US$ 21,92. Os preços dos planos listados não incluem impostos, e cada recibo os detalha.
