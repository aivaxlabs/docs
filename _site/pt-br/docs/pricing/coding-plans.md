Source: https://docs.aivax.net/pt-br/docs/pricing/coding-plans.html

# Planos de Codificação

Os planos de codificação são assinaturas mensais baseadas em [modelos de assinatura](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md). Eles incluem uma cota maior para modelos de assinatura, limites de inferência mais altos e uma cota de armazenamento maior do que a versão Gratuita, mantendo os limites da versão Gratuita para todos os outros recursos da plataforma. Use-os para agentes de codificação, editores e ferramentas pessoais. Para cargas de trabalho mais intensas de RAG, armazenamento, processamento de dados e produção, os planos Empresariais (Pro, Max e Ultimate) aumentam os limites de todos os recursos; consulte [Planos e limites](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md).

Uma conta possui apenas um plano por vez. Assinar um plano de codificação substitui o plano atual.

## Planos

| | Coder Lite | Coder Plus |
| --- | --- | --- |
| Preço mensal | $8 | $39 |
| Cota mensal de modelos de assinatura | Cota básica de codificação | 5× a cota do Coder Lite |
| Solicitações de modelos integrados | 30/min | 50/min |
| Tokens de entrada de modelos integrados | 5.000.000/min | 15.000.000/min |
| Solicitações BYOK | 50/min | 50/min |
| Contexto máximo | — | — |
| Cota de armazenamento | 50 MB | 100 MB |

Um travessão (`—`) indica que o plano não impõe limite. As solicitações de modelos integrados não possuem limite diário.

Os preços não incluem os [impostos sobre pagamentos](https://docs.aivax.net/pt-br/docs/pricing/product-pricing.md#taxes-on-payments). A cota funciona como a Empresarial: ela é renovada um mês após seu primeiro uso em cada ciclo, e todos os modelos de assinatura compartilham essa cota. Consulte [Cota mensal de modelos de assinatura](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#cota-mensal-de-modelo-de-assinatura).

O uso que uma cota de plano de codificação permite depende do modelo e dos prompts enviados. Uma cota completa vale sempre mais do que o preço do plano. O [AIVAX Coder](https://coder.aivax.net) mostra o valor atual de cada plano em cada modelo de assinatura.

Recargas de crédito não têm taxa de serviço. Todos os outros limites são os mesmos da [Versão Gratuita Verificada](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#verified-accounts), incluindo acesso a modelos, comissão de inferência, retenção, RAG, processamento de dados e as cotas diárias incluídas.

## Escolhendo entre planos de codificação e Empresariais

Mudar de um plano Empresarial para um plano de codificação reduz todos os limites da plataforma aos valores da Versão Gratuita, exceto o armazenamento, que segue a cota do plano de codificação. Antes de alternar, verifique se a conta atende a esses requisitos: a cota de armazenamento cai para o valor do plano de codificação, e gateways que usam modelos fora do grupo de baixo preço param de funcionar.

## Assinando

Assine ou altere usando a API de assinaturas, enviando `CoderLite` ou `CoderPlus` como o plano para [Alterar Plano](https://inference.aivax.net/apidocs/llms.txt?endpoint=POST%20%2Fapi%2Fv1%2Fsubscriptions%2Fplan). `GET /api/v1/subscriptions` lista todos os planos com sua `category`, `Enterprise` ou `Coding`.

A cobrança segue as mesmas regras dos planos Empresariais. Uma mudança para um plano com preço mensal mais alto é cobrada agora, descontando os dias não utilizados do plano atual. Uma mudança para um plano com preço mensal mais baixo entra em vigor na próxima renovação.

`GET /api/v1/accounts` relata o tipo de plano em `planType`: `Free`, `Enterprise` ou `Coding`.
