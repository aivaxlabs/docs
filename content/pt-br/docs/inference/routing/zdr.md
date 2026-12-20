---
{title: Provedores de Retenção Zero de Dados,linkTitle: ZDR,weight: 30,group: Routing,sourceHash: 9d664840470b2636,aliases: [/docs/pt-br/inference/routing/zdr.html]}
---

# Somente provedores com retenção zero de dados

Ative **Somente provedores com retenção zero de dados** nas configurações da conta no painel para direcionar a inferência de texto com modelos integrados apenas para provedores que declaram retenção zero de dados para prompts. A classificação é baseada na política de retenção de dados que cada provedor declara.

## Como isso afeta o roteamento

Provedores que não são classificados como retenção zero de dados são excluídos antes que `allowed_providers` e `preset` sejam aplicados. Quando o modelo não tem nenhum provedor com retenção zero de dados disponível, a solicitação falha em vez de recorrer a outro provedor. Nesse caso, escolha um modelo com um provedor com retenção zero de dados ou desative a opção.

## O que isso não muda

Um provedor com retenção zero ainda vê o prompt e quaisquer detalhes de identificação nele. Consulte [o que os provedores de modelo recebem](/docs/pt-br/inference/providers.md#what-model-providers-receive).

A opção se aplica à inferência de texto. Ela não altera o registro de conversas; use `allow_logging` ou a configuração de registro de conversas da conta para isso.

## Etapas da plataforma

Etapas da plataforma que são executadas em torno de uma solicitação, como moderação de conteúdo, o roteador de complexidade e a reescrita de consultas RAG, sempre usam um provedor com retenção zero de dados, independentemente de a opção da conta estar ativada ou não. Se nenhum estiver disponível para uma delas, a solicitação falha.
