Source: https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.html

# Modelos de assinatura

Modelos de assinatura são modelos de texto incluídos nos planos Pro, Max e Ultimate e nos [planos Coding](https://docs.aivax.net/pt-br/docs/pricing/coding-plans.md). Seus nomes começam com `@aivax-subscription/`. Eles usam a [cota mensal de modelos de assinatura](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#cota-mensal-de-modelo-de-assinatura) do plano em vez do saldo da conta, então uma solicitação a um deles nunca debita seus créditos.

Use-os como qualquer outro modelo integrado: em solicitações de API, em AI Gateways, em agentes de codificação e outras ferramentas compatíveis com OpenAI, ou para tarefas do dia a dia. Os planos Free e Custom não incluem a cota.

Escolha `@aivax-subscription/pareto-high` (Pareto High) para priorizar a pontuação LiveBench do modelo, `@aivax-subscription/pareto-low` (Pareto Low) para priorizar o custo-benefício pela mesma cota, ou `@aivax-subscription/volume` (Volume) para selecionar o modelo de assinatura que atualmente oferece o maior volume de tokens para sua cota mensal. Apenas variantes com medições completas na edição selecionada do LiveBench se qualificam para os roteadores Pareto. O Pareto Low seleciona primeiro, depois o Pareto High escolhe entre os modelos restantes. Se apenas um modelo se qualificar, apenas o Pareto Low estará disponível.

Nenhum dos três roteadores seleciona modelos sem censura.

O modelo por trás de qualquer um desses aliases pode mudar ao longo do tempo, e seus inputs suportados, configurações, janela de contexto e limite de saída podem mudar junto com ele. Todos os três roteadores compartilham a cota mensal com os outros modelos de assinatura.

## Modelos disponíveis

Todos os modelos de assinatura compartilham a mesma cota. Veja [Cota mensal de modelos de assinatura](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#cota-mensal-de-modelo-de-assinatura) para uma comparação por plano.
Consulte o [catálogo de modelos](https://console.aivax.net/dashboard/models) para ver os limites de contexto e saída informados.

Como nos outros planos, o uso incluído nos [planos Coding](https://docs.aivax.net/pt-br/docs/pricing/coding-plans.md) é dinâmico, e uma cota completa sempre vale mais do que o preço do plano. O [AIVAX Coder](https://coder.aivax.net/#models) mostra o valor atual de cada plano em cada modelo.

Expanda um modelo para ver as últimas 48 horas em intervalos de duas horas. Os gráficos mostram a vazão mediana, a latência mediana, as verificações de disponibilidade com falha e **Mais barato por** (o valor estimado do catálogo de uma cota completa dividido pelo preço do plano selecionado). Valores estimados são marcados com **≈**.

A janela da cota começa com a primeira solicitação que a utiliza e dura um mês: usá-la pela primeira vez em 15 de outubro renova a cota em 15 de novembro. Veja [Cota mensal de modelos de assinatura](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#cota-mensal-de-modelo-de-assinatura).

## Preços e limites

Modelos de assinatura não têm preço por token: o uso é retirado da [cota mensal de modelos de assinatura](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#cota-mensal-de-modelo-de-assinatura) do plano e nunca do saldo da conta. Quando a cota se esgota, uma solicitação retorna `429 Too Many Requests` e não é roteada para um modelo fora da assinatura.

### Limites de contexto e saída

Os limites de contexto e saída variam por modelo. Consulte o [catálogo de modelos](https://console.aivax.net/dashboard/models) para ver os limites informados; limites de entrada específicos do plano também podem se aplicar. Para aliases Pareto, o modelo selecionado e seus limites podem mudar ao longo do tempo. Se sua integração depende de um modelo específico, selecione o ID do modelo em vez disso.

## Disponibilidade

A AIVAX está testando modelos marcados como **Preview** na assinatura e pode removê-los sem aviso prévio. Para identificá-los em `GET /api/v1/information/models.json`, verifique se tanto `flags.isSubscription` quanto `flags.isPreview` são `true`.

Se você precisar de um modelo de assinatura específico, use o ID do modelo em vez de um alias Pareto. Se uma solicitação falhar, tente novamente mais tarde ou use outro modelo de assinatura ou um modelo integrado regular.

## Quando a cota se esgota

Se você receber um `429` enquanto ainda tiver cota restante, verifique a mensagem de erro. Uma [renovação com falha](https://docs.aivax.net/pt-br/docs/pricing/product-pricing.md#renovação-de-assinatura) pausa o acesso mesmo durante o período de graça. Pague a fatura de renovação ou mude para outro plano que inclua modelos de assinatura.

Quando a cota se esgota, ou o plano não a inclui, uma solicitação a um modelo de assinatura retorna `429 Too Many Requests`. A solicitação não é roteada para um modelo fora da assinatura e nunca é cobrada do saldo da conta. Para continuar antes que a cota seja renovada, selecione outro modelo explicitamente; modelos regulares são cobrados do saldo em suas tarifas.

## Retenção de dados

A AIVAX não envia aos fornecedores o nome ou o endereço de e-mail do seu perfil AIVAX. Os fornecedores podem reconhecer solicitações da mesma conta por um identificador. Seu agente de codificação ainda pode revelar sua identidade por meio do contexto que ele envia, como um caminho de arquivo contendo seu nome de usuário. Revise [o que os provedores de modelo recebem](https://docs.aivax.net/pt-br/docs/inference/providers.md#what-model-providers-receive) antes de compartilhar arquivos do projeto.

Modelos de assinatura não têm retenção zero de dados. Os fornecedores mantêm os prompts indefinidamente. De acordo com os termos dos provedores, eles não são usados para treinamento.

Com [Apenas provedores com retenção zero de dados](https://docs.aivax.net/pt-br/docs/inference/routing/zdr.md) ativado, as solicitações a modelos de assinatura falham. Não envie dados pessoais, confidenciais ou regulados para esses modelos, a menos que essa retenção seja aceitável. Os próprios registros da AIVAX seguem a configuração de registro de conversas da conta; veja [Processadores de Dados](https://docs.aivax.net/pt-br/docs/legal/third-party-processors.md#inference).

## Identificar modelos de assinatura

Modelos de assinatura não têm preços por token no catálogo. Para identificá-los a partir de um aplicativo, verifique `flags.isSubscription` em `GET /api/v1/information/models.json` ou `_details.provider_model.subscription` em `GET /v1/models`. Veja [Modelos e nomes de gateway](https://docs.aivax.net/pt-br/docs/inference/ai-gateways/models-and-gateway-names.md).
