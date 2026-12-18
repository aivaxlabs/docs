---
{title: Modelos e Nomes de Gateway,linkTitle: Modelos e nomes de gateway,weight: 20,group: AI Gateways,sourceHash: 667d386915bd2ce8,aliases: [/docs/pt-br/inference/ai-gateways/models-and-gateway-names.html]}
---

# Nomes de modelos e gateways

O campo `model` de `/v1/chat/completions` seleciona o que executa a solicitação. Ele aceita três tipos de valor:

| Valor | Exemplo | Executa |
| --- | --- | --- |
| Nome de modelo integrado | `@openai/gpt-5-mini` | O modelo diretamente, sem configuração de gateway. |
| ID completo do gateway | `<GATEWAY_UUID>` | O AI Gateway com esse ID. |
| Slug do gateway | `support:50c3` | O AI Gateway cujo slug corresponde, no formato `name:final-id`. |

Nomes de modelos integrados começam com `@` e seguem `@creator/model-name`. Liste-os com `GET /v1/models`; a mesma lista inclui os gateways da sua conta.

<script src="https://inference.aivax.net/apidocs?embed-target=Model%20listing&r=https%3A%2F%2Finference.aivax.net%2Fapidocs"></script>

Modelos sob o prefixo `@aivax-subscription/` são modelos de assinatura: `_details.provider_model.subscription` é `true` na listagem e o preço deles está vazio. Eles usam a cota mensal do plano em vez do saldo da conta; consulte [Modelos de assinatura](/docs/pt-br/inference/subscription-models/overview.md).

Chaves de API públicas aceitam apenas o ID completo de um gateway. Slugs e nomes de modelos integrados são rejeitados; consulte [Autenticação](/docs/pt-br/authentication.md).

Um nome de modelo integrado pode ter um sufixo de roteamento de provedor, como `@openai/gpt-6-luna#cheapest`. Consulte [Roteamento em linha](/docs/pt-br/inference/routing/inline-routing.md).

## Explore laboratórios e provedores

Em **Model Gateway**, abra **Labs** para encontrar modelos de texto por criador ou **Providers** para ver quais modelos um provedor oferece. Selecione um laboratório ou provedor para comparar preços de entrada e saída por milhão de tokens e, em seguida, abra um modelo para ver detalhes.

Use **Get Model Profiles** para buscar descrições e links sem fazer login. Para um laboratório, use a parte do criador do nome do modelo sem o `@`. Para um provedor, use a `tag` dele de `models.json`.

<script src="https://inference.aivax.net/apidocs?embed-target=Get%20Model%20Profiles&r=https%3A%2F%2Finference.aivax.net%2Fapidocs"></script>

## Escolha um modelo para um gateway

Valide três pontos antes de colocar um modelo em produção:

- O modelo suporta as modalidades de entrada que você pretende enviar, como imagem, áudio, vídeo ou arquivo. Caso contrário, ative o [pré-processamento multimodal](/docs/pt-br/inference/chat-completions/multimodal-pre-processing.md).
- O modelo suporta chamada de função se o gateway usa ferramentas, RAG `QueryFunction`, MCP, funções de protocolo, skills ou ferramentas integradas.
- O modelo aceita os parâmetros que você configura. Alguns modelos integrados rejeitam prefill do assistente, temperatura, sequências de parada ou esforço de raciocínio.

## Substitua um modelo

Um gateway permite alterar o modelo por trás de um nome estável, para que os aplicativos clientes não mudem quando um modelo é aposentado. Ainda assim, você precisa qualificar o substituto com seus próprios prompts e ferramentas antes de trocar. Para distinguir um modelo atual de um antigo, consulte [Modelos obsoletos](/docs/pt-br/inference/routing/setup-routing.md#deprecated-models).

Consulte [fixar um ID de modelo versus usar um alias](https://aivax.net/blog/pin-llm-model-id-or-use-alias-model-deprecations/) para uma lista de verificação de substituição. Para o desligamento do GPT-4o e do GPT-4.1 em 14 de janeiro de 2027, consulte [como migrar para o gpt-6-luna](https://aivax.net/blog/migrate-gpt-4o-and-gpt-4-1-to-gpt-6-luna/). Para o desligamento do GPT-5 e do o3 em 11 de dezembro de 2026, consulte [como migrar para o GPT-6.1 Sol, Terra e GPT-6 Luna](https://aivax.net/blog/migrate-gpt-5-and-o3-to-gpt-5-6-before-december-11/).
