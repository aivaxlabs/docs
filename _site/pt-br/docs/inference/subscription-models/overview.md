Source: https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.html

# Modelos de assinatura

Os modelos de assinatura são modelos de texto incluídos nos planos Pro, Max e Ultimate, bem como nos [planos de codificação](https://docs.aivax.net/pt-br/docs/pricing/coding-plans.md). Seus nomes começam com `@aivax-subscription/`. Eles utilizam a [cota mensal do modelo de assinatura](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#monthly-subscription-model-quota) do plano em vez do saldo da conta, portanto, uma solicitação a um deles nunca debita seus créditos.

Use-os como qualquer outro modelo integrado: em solicitações de API, em AI Gateways, em agentes de codificação e outras ferramentas compatíveis com OpenAI, ou para tarefas cotidianas. Os planos Free e Custom não incluem a cota.

O Pareto High prioriza a capacidade, enquanto o Pareto Low prioriza a eficiência de custos. Ambos podem oferecer melhor valor pela mesma cota quando a qualidade e os tempos de resposta observados forem comparáveis. O modelo subjacente a cada alias pode mudar ao longo do tempo, e suas entradas suportadas, configurações e limite de saída podem alterar-se junto; o orçamento de entrada da assinatura não muda. Ambos os roteadores compartilham a cota mensal com os outros modelos de assinatura.

## Modelos disponíveis

Todos os modelos de assinatura compartilham a mesma cota. Consulte [Cota mensal do modelo de assinatura](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#monthly-subscription-model-quota) para uma comparação por plano.

Cada solicitação de assinatura tem um orçamento de entrada de 500.000 tokens antes de quaisquer limites de entrada específicos do plano. A janela de contexto total do catálogo soma o orçamento de saída do modelo a esse orçamento de entrada. A saída é limitada a 262.144 tokens por geração, ou ao limite de saída inferior do modelo. O Pareto utiliza o limite de saída do modelo selecionado para a solicitação.

| Modelo | Orçamento de entrada |
| --- | --- |
| DeepSeek V4.1 Flash<br>`@aivax-subscription/deepseek-v4.1-flash-1017` | 500K tokens |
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

Assim como nos outros planos, o uso incluído nos [planos de codificação](https://docs.aivax.net/pt-br/docs/pricing/coding-plans.md) é dinâmico, e uma cota completa vale sempre mais que o preço do plano. O [AIVAX Coder](https://coder.aivax.net) mostra o valor atual de cada plano em cada modelo.

A janela da cota começa com a primeira solicitação que a utiliza e dura um mês: usá-la pela primeira vez em 15 de outubro renova a cota em 15 de novembro. Consulte [Cota mensal do modelo de assinatura](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#monthly-subscription-model-quota).

## Disponibilidade

Se você precisar de um modelo de assinatura específico, use seu ID de modelo em vez de um alias Pareto. Se uma solicitação falhar, tente novamente mais tarde ou use outro modelo de assinatura ou um modelo integrado regular.

## Quando a cota se esgota

Quando a cota se esgota, ou o plano não a inclui, uma solicitação a um modelo de assinatura retorna `429 Too Many Requests`. A solicitação não é roteada para um modelo fora da assinatura e nunca é cobrada no saldo da conta. Para continuar antes da renovação da cota, selecione outro modelo explicitamente; os modelos regulares são cobrados no saldo conforme suas tarifas.

## Retenção de dados

Os modelos de assinatura não possuem retenção zero de dados. As prompts enviadas a eles são coletadas e mantidas por período indeterminado. De acordo com os termos dos provedores, elas não são usadas para treinamento.

Com apenas [provedores de retenção zero de dados](https://docs.aivax.net/pt-br/docs/inference/routing/zdr.md) habilitado, as solicitações aos modelos de assinatura falham. Não envie dados pessoais, confidenciais ou regulamentados a esses modelos, a menos que essa retenção seja aceitável. Os registros próprios da AIVAX seguem a configuração de registro de conversas da conta; consulte [Processadores de Dados](https://docs.aivax.net/pt-br/docs/legal/third-party-processors.md#inference).

## Identificar modelos de assinatura

Os modelos de assinatura não têm preços por token no catálogo. Para identificá-los a partir de um aplicativo, verifique `flags.isSubscription` em `GET /api/v1/information/models.json` ou `_details.provider_model.subscription` em `GET /v1/models`. Consulte [Nomes de modelos e gateways](https://docs.aivax.net/pt-br/docs/inference/ai-gateways/models-and-gateway-names.md).
