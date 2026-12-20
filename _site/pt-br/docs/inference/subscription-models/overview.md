Source: https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.html

# Modelos de assinatura

Modelos de assinatura são modelos de texto incluídos nos planos Pro, Max e Ultimate e nos [planos de Coding](https://docs.aivax.net/pt-br/docs/pricing/coding-plans.md). Seus nomes começam com `@aivax-subscription/`. Eles usam a [cota mensal de modelos de assinatura](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#cota-mensal-de-modelo-de-assinatura) do plano em vez do saldo da conta, portanto uma solicitação a um deles nunca debita seus créditos.

Use-os como qualquer outro modelo integrado: em solicitações de API, em AI Gateways, em agentes de coding e outras ferramentas compatíveis com OpenAI, ou para tarefas do dia a dia. Os planos Free e Custom não incluem a cota.

Escolha Pareto High para priorizar a pontuação do modelo no Artificial Analysis Intelligence Index, ou Pareto Low para priorizar o custo-benefício para a mesma cota. Ambos os roteadores consideram ambos os fatores. O Pareto Low seleciona primeiro, depois o Pareto High escolhe entre os modelos restantes. Se apenas um modelo se qualificar, apenas o Pareto Low estará disponível.

O modelo por trás de qualquer um dos aliases pode mudar ao longo do tempo, e suas entradas suportadas, configurações e limite de saída podem mudar junto; o orçamento de entrada da assinatura não muda. Ambos os roteadores compartilham a cota mensal com os outros modelos de assinatura.

## Modelos disponíveis

Todos os modelos de assinatura compartilham a mesma cota. Consulte [Cota mensal de modelos de assinatura](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#cota-mensal-de-modelo-de-assinatura) para uma comparação por plano.
Os limites de contexto e de saída de cada modelo de assinatura estão listados em [Preços e limites](#pricing-and-limits).

Como nos outros planos, o uso incluído nos [planos de Coding](https://docs.aivax.net/pt-br/docs/pricing/coding-plans.md) é dinâmico, e uma cota completa sempre vale mais do que o preço do plano. O [AIVAX Coder](https://coder.aivax.net/#models) mostra o valor atual de cada plano em cada modelo.

Expanda um modelo para ver as últimas 48 horas em intervalos de duas horas. Os gráficos mostram a taxa de transferência mediana, a latência mediana, verificações de disponibilidade com falha e **Mais barato em** (o valor estimado do catálogo de uma cota completa dividido pelo preço do plano selecionado). Valores estimados são marcados com **≈**.

A janela da cota começa com a primeira solicitação que a utiliza e dura um mês: usá-la pela primeira vez em 15 de outubro renova a cota em 15 de novembro. Consulte [Cota mensal de modelos de assinatura](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#cota-mensal-de-modelo-de-assinatura).

## Preços e limites

Modelos de assinatura não têm preço por token: o uso é retirado da [cota mensal de modelos de assinatura](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#cota-mensal-de-modelo-de-assinatura) do plano e nunca do saldo da conta. Quando a cota se esgota, uma solicitação retorna `429 Too Many Requests` e não é roteada para um modelo fora da assinatura.

### Limites de contexto e de saída

Cada solicitação de assinatura tem um orçamento de entrada de 500.000 tokens antes de quaisquer limites de entrada específicos do plano. A janela de contexto total do catálogo soma o orçamento de saída do modelo a esse orçamento de entrada. A saída é limitada a 262.144 tokens por geração, ou ao limite de saída menor do modelo. O Pareto usa o limite de saída do modelo selecionado para a solicitação.

| Modelo | Orçamento de entrada |
| --- | --- |
| Claude Haiku 5.5 (Preview)<br>`@aivax-subscription/claude-haiku-5-5` | 500K tokens |
| DeepSeek V4.1 Flash 1214 Abliterated (Preview)<br>`@aivax-subscription/deepseek-v4.1-flash-1214-abliterated` | 500K tokens |
| DeepSeek V4.1 Flash (1214)<br>`@aivax-subscription/deepseek-v4.1-flash-1214` | 500K tokens |
| DeepSeek V4.1 Flash (1017)<br>`@aivax-subscription/deepseek-v4.1-flash-1017` | 500K tokens |
| GLM 5.3<br>`@aivax-subscription/glm-5.3` | 500K tokens |
| GLM 5.3 Flash<br>`@aivax-subscription/glm-5.3-flash` | 500K tokens |
| GLM 5.4<br>`@aivax-subscription/glm-5.4` | 500K tokens |
| Kimi K3.1 Pro<br>`@aivax-subscription/kimi-k3.1-pro` | 500K tokens |
| MiniMax M3.1 Flash<br>`@aivax-subscription/minimax-m3.1-flash` | 500K tokens |
| MiniMax M4<br>`@aivax-subscription/minimax-m4` | 500K tokens |
| Qwen3.8 Max<br>`@aivax-subscription/qwen3.8-max` | 500K tokens |
| Qwen 4 Max<br>`@aivax-subscription/qwen4-max` | 500K tokens |
| Grok 4.7<br>`@aivax-subscription/grok-4.7` | 500K tokens |
| Pareto High<br>`@aivax-subscription/pareto-high` | 500K tokens |
| Pareto Low<br>`@aivax-subscription/pareto-low` | 500K tokens |

## Disponibilidade

A AIVAX está testando modelos marcados como **Preview** na assinatura e pode removê-los sem aviso prévio. Para identificá-los em `GET /api/v1/information/models.json`, verifique se tanto `flags.isSubscription` quanto `flags.isPreview` são `true`.

Se você precisa de um modelo de assinatura específico, use o ID do modelo em vez de um alias Pareto. Se uma solicitação falhar, tente novamente mais tarde ou use outro modelo de assinatura ou um modelo integrado regular.

## Quando a cota se esgota

Se você receber um `429` ainda tendo cota restante, verifique a mensagem de erro. Uma [renovação com falha](https://docs.aivax.net/pt-br/docs/pricing/product-pricing.md#renovação-de-assinatura) pausa o acesso mesmo durante o período de tolerância. Pague a fatura de renovação ou mude para outro plano que inclua modelos de assinatura.

Quando a cota se esgota, ou o plano não a inclui, uma solicitação a um modelo de assinatura retorna `429 Too Many Requests`. A solicitação não é roteada para um modelo fora da assinatura e nunca é cobrada do saldo da conta. Para continuar antes da renovação da cota, selecione outro modelo explicitamente; modelos regulares são cobrados do saldo pelas suas tarifas.

## Retenção de dados

A AIVAX não envia aos fornecedores o nome ou o endereço de e-mail do seu perfil AIVAX. Os fornecedores podem reconhecer solicitações da mesma conta por um identificador. Seu agente de coding ainda pode revelar sua identidade por meio do contexto que envia, como um caminho de arquivo contendo seu nome de usuário. Revise [o que os provedores de modelo recebem](https://docs.aivax.net/pt-br/docs/inference/providers.md#what-model-providers-receive) antes de compartilhar arquivos do projeto.

Modelos de assinatura não têm retenção zero de dados. Os fornecedores mantêm os prompts indefinidamente. De acordo com os termos dos provedores, eles não são usados para treinamento.

Com [apenas provedores com retenção zero de dados](https://docs.aivax.net/pt-br/docs/inference/routing/zdr.md) ativado, solicitações a modelos de assinatura falham. Não envie dados pessoais, confidenciais ou regulamentados a esses modelos, a menos que essa retenção seja aceitável. Os próprios registros da AIVAX seguem a configuração de registro de conversas da conta; consulte [Processadores de Dados](https://docs.aivax.net/pt-br/docs/legal/third-party-processors.md#inference).

## Identificar modelos de assinatura

Modelos de assinatura não têm preços por token no catálogo. Para identificá-los a partir de uma aplicação, verifique `flags.isSubscription` em `GET /api/v1/information/models.json` ou `_details.provider_model.subscription` em `GET /v1/models`. Consulte [Modelos e nomes de gateway](https://docs.aivax.net/pt-br/docs/inference/ai-gateways/models-and-gateway-names.md).
