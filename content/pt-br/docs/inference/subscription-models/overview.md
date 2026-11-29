---
{title: Visão Geral dos Modelos de Assinatura,linkTitle: Visão geral,weight: 10,group: Inference,aliases: [/docs/pt-br/inference/subscription-models.html,/docs/pt-br/inference/subscription-models/overview.html],sourceHash: 3beb3bbda7fe15bc}
---

# Modelos de assinatura

Os modelos de assinatura são modelos de texto incluídos nos planos Pro, Max e Ultimate, bem como nos [planos de codificação](/docs/pt-br/pricing/coding-plans.md). Seus nomes começam com `@aivax-subscription/`. Eles utilizam a [cota mensal do modelo de assinatura](/docs/pt-br/pricing/plans-and-limits.md#monthly-subscription-model-quota) do plano em vez do saldo da conta, portanto, uma solicitação a um deles nunca debita seus créditos.

Use-os como qualquer outro modelo integrado: em solicitações de API, em AI Gateways, em agentes de codificação e outras ferramentas compatíveis com OpenAI, ou para tarefas cotidianas. Os planos Free e Custom não incluem a cota.

## Modelos disponíveis

A tabela lista a janela de contexto de cada modelo e o uso incluído mensalmente, expresso como o equivalente ao preço do catálogo integrado do modelo. Todos os modelos de assinatura compartilham a mesma cota.

| Modelo | Janela de contexto | Pro | Max | Ultimate |
| --- | --- | --- | --- | --- |
| DeepSeek V4.1 Flash<br>`@aivax-subscription/deepseek-v4.1-flash-1017` | 500K tokens | ≈ $19 | ≈ $95 | ≈ $190 |
| GLM 5.3<br>`@aivax-subscription/glm-5.3` | 500K tokens | ≈ $20 | ≈ $100 | ≈ $200 |
| GLM 5.3 Flash<br>`@aivax-subscription/glm-5.3-flash` | 500K tokens | ≈ $20 | ≈ $100 | ≈ $200 |
| GLM 5.4<br>`@aivax-subscription/glm-5.4` | 500K tokens | ≈ $16 | ≈ $80 | ≈ $160 |
| Kimi K3.1 Pro<br>`@aivax-subscription/kimi-k3.1-pro` | 500K tokens | ≈ $24 | ≈ $120 | ≈ $240 |
| MiniMax M3.1 Flash<br>`@aivax-subscription/minimax-m3.1-flash` | 500K tokens | ≈ $20 | ≈ $100 | ≈ $200 |
| Qwen3.8 Max<br>`@aivax-subscription/qwen3.8-max` | 500K tokens | ≈ $23 | ≈ $115 | ≈ $230 |
| Step 5 Preview<br>`@aivax-subscription/step-5-preview` | 500K tokens | ≈ $24 | ≈ $120 | ≈ $240 |
| Grok 4.7<br>`@aivax-subscription/grok-4.7` | 500K tokens | ≈ $40 | ≈ $200 | ≈ $400 |
| GPT-6.2 Astra<br>`@aivax-subscription/gpt-6.2-astra` | 500K tokens | ≈ $380 | ≈ $1,900 | ≈ $3,800 |
| GPT-6.2 Sol<br>`@aivax-subscription/gpt-6.2-sol` | 500K tokens | ≈ $400 | ≈ $2,000 | ≈ $4,000 |
| GPT-6 Luna<br>`@aivax-subscription/gpt-6-luna` | 500K tokens | ≈ $40 | ≈ $170 | ≈ $340 |

Os valores são aproximados. Distribuir o uso entre vários modelos de assinatura divide a mesma cota entre eles.

Assim como nos outros planos, o uso incluído nos [planos de codificação](/docs/pt-br/pricing/coding-plans.md) é dinâmico, e uma cota completa vale sempre mais do que o preço do plano. O [AIVAX Coder](https://coder.aivax.net) mostra o valor atual de cada plano em cada modelo.

A janela da cota começa com a primeira solicitação que a utiliza e dura um mês: usá-la pela primeira vez em 15 de outubro renova a cota em 15 de novembro. Consulte [Cota mensal do modelo de assinatura](/docs/pt-br/pricing/plans-and-limits.md#monthly-subscription-model-quota).

## Disponibilidade

Um modelo de assinatura executa o modelo que nomeia. Se uma solicitação falhar, tente novamente mais tarde ou use outro modelo de assinatura ou um modelo integrado regular.

## Quando a cota se esgota

Quando a cota se esgota, ou o plano não a inclui, uma solicitação a um modelo de assinatura retorna `429 Too Many Requests`. A solicitação não é roteada para um modelo fora da assinatura e nunca é cobrada no saldo da conta. Para continuar antes da renovação da cota, selecione outro modelo explicitamente; os modelos regulares são cobrados no saldo às suas tarifas.

## Retenção de dados

Os modelos de assinatura não possuem retenção zero de dados. As prompts enviadas a eles são coletadas e mantidas por um período indeterminado. De acordo com os termos dos provedores, elas não são usadas para treinamento.

Com apenas os [provedores de retenção zero de dados](/docs/pt-br/inference/routing/zdr.md) habilitados, as solicitações aos modelos de assinatura falham. Não envie dados pessoais, confidenciais ou regulamentados a esses modelos, a menos que essa retenção seja aceitável. Os registros próprios da AIVAX seguem a configuração de registro de conversas da conta; consulte [Processadores de Dados](/docs/pt-br/legal/third-party-processors.md#inference).

## Identificar modelos de assinatura

Os modelos de assinatura não têm preços por token no catálogo. Para identificá-los a partir de um aplicativo, verifique `flags.isSubscription` em `GET /api/v1/information/models.json` ou `_details.provider_model.subscription` em `GET /v1/models`. Consulte [Nomes de modelos e gateways](/docs/pt-br/inference/ai-gateways/models-and-gateway-names.md).
