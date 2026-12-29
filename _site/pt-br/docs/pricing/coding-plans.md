Source: https://docs.aivax.net/pt-br/docs/pricing/coding-plans.html

# Planos de Codificação

Planos de codificação são assinaturas mensais construídas em torno de [modelos de assinatura](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md). Eles incluem uma cota maior de modelos de assinatura, limites de inferência mais altos e uma cota de armazenamento maior do que o Free, e mantêm os limites do Free para todos os outros recursos da plataforma. Use-os para agentes de codificação, editores e ferramentas pessoais. Para RAG mais pesado, armazenamento, processamento de dados e cargas de trabalho de produção, os planos Enterprise (Pro, Max e Ultimate) aumentam os limites de todos os recursos; consulte [Planos e limites](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md).

Uma conta tem um plano por vez. Assinar um plano de codificação substitui o plano atual.

## Planos

| | Coder Lite | Coder Plus |
| --- | --- | --- |
| Preço mensal | $8 | $39 |
| Cota mensal de modelos de assinatura | Cota base de codificação | 5× a cota do Coder Lite |
| Gerações simultâneas: Modelos globais | 5 | 5 |
| Gerações simultâneas: Modelos BYOK | 10 | 10 |
| Gerações simultâneas: Modelos de assinatura | 4 | 8 |
| Solicitações de modelo integrado | 30/min | 50/min |
| Tokens de entrada de modelo integrado | 10.000.000/min | 30.000.000/min |
| Solicitações BYOK | 50/min | 50/min |
| Contexto máximo | — | — |
| Cota de armazenamento | 50 MB | 100 MB |

Um travessão (`—`) significa que o plano não impõe um limite. Planos de codificação não têm limite diário de solicitações nem limite horário de tokens de entrada para modelos integrados. Gerações simultâneas são limitadas por grupo de modelos; consulte [Limites de geração simultânea](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#concurrent-generation-limits).

Os preços não incluem os [impostos sobre pagamentos](https://docs.aivax.net/pt-br/docs/pricing/product-pricing.md#taxes-on-payments). A cota funciona como a do Enterprise: ela é renovada um mês após seu primeiro uso em cada ciclo, e todos os modelos de assinatura a compartilham. Consulte [Cota mensal de modelos de assinatura](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#cota-mensal-de-modelo-de-assinatura).

O uso que uma cota de plano de codificação compra depende do modelo e dos prompts que você envia. Uma cota completa sempre vale mais do que o preço do plano. [AIVAX Coder](https://coder.aivax.net) mostra o valor atual de cada plano em cada modelo de assinatura.

Recargas de crédito não têm taxa de serviço. Todos os outros limites são os mesmos do [Verified Free](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#verified-accounts), incluindo acesso a modelos, retenção, RAG, processamento de dados e as cotas diárias incluídas.

## Escolhendo entre planos de codificação e Enterprise

Mudar de um plano Enterprise para um plano de codificação reduz todos os limites da plataforma para os valores do Free, exceto o armazenamento, que segue a cota do plano de codificação. Antes de trocar, verifique se a conta se encaixa neles: a cota de armazenamento cai para o valor do plano de codificação, e gateways que usam modelos fora do grupo de baixo preço param de funcionar.

## Assinando

Assine ou troque com a API de assinaturas, enviando `CoderLite` ou `CoderPlus` como o plano para [Change Plan](https://inference.aivax.net/apidocs/llms.txt?endpoint=POST%20%2Fapi%2Fv1%2Fsubscriptions%2Fplan). `GET /api/v1/subscriptions` lista todos os planos com sua `category` (`Enterprise` ou `Coding`) e `availability` (`AllowPurchases`, `AllowRenewals` ou `NotRenewable`).

A cobrança segue as mesmas regras dos planos Enterprise. Uma nova assinatura cobra o preço mensal integral e é renovada um mês após a confirmação do pagamento; uma mudança no meio do ciclo para um plano com preço mensal mais alto é cobrada agora pelos dias restantes do ciclo atual, descontando os dias não utilizados já pagos; uma mudança para um plano com preço mensal mais baixo entra em vigor na próxima renovação. Consulte [Renovação de assinatura](https://docs.aivax.net/pt-br/docs/pricing/product-pricing.md#renovação-de-assinatura).

`GET /api/v1/accounts` informa o tipo de plano em `planType`: `Free`, `Enterprise` ou `Coding`.
