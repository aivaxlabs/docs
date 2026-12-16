Source: https://docs.aivax.net/pt-br/docs/inference/providers.html

# Provedores

Provedores são os serviços que realmente executam os modelos integrados que você chama através da AIVAX. Um único modelo pode ser oferecido por vários provedores, cada um com seu próprio preço, velocidade, capacidade e política de coleta de dados. A AIVAX escolhe entre eles de acordo com suas [preferências de roteamento](https://docs.aivax.net/pt-br/docs/inference/routing/setup-routing.md) e configurações da conta.

## De onde vêm os provedores

Os provedores de cada modelo estão listados na [página de Modelos](https://aivax.net/models). A AIVAX funciona como um marketplace: os provedores oferecem os modelos que distribuem, e a AIVAX lista essas ofertas. Como os provedores decidem o que oferecem, um provedor pode ser adicionado ou removido de um modelo sem aviso prévio.

Alguns provedores são negociados diretamente com a AIVAX. Outros são agregadores de outros serviços, e a AIVAX lista os provedores disponíveis através deles. Em ambos os casos, as regras da sua conta AIVAX se aplicam a todos os provedores. Por exemplo, [somente provedores com retenção zero de dados](https://docs.aivax.net/pt-br/docs/inference/routing/zdr.md) exclui qualquer provedor que não declare retenção zero de dados, independentemente de como ele é acessado.

## Coleta de dados

Os provedores podem ver o conteúdo das suas solicitações. Dependendo do provedor, prompts e respostas podem ser moderados, coletados, retidos ou usados para treinamento.

A página de Modelos mostra a política de coleta de dados de cada provedor. A política é declarada pelo próprio provedor; quando um provedor não declara uma, a plataforma a classifica como **desconhecida**.

Para manter conteúdo sensível longe de provedores que retêm dados, você controla quais provedores são elegíveis:

- Ative [somente provedores com retenção zero de dados](https://docs.aivax.net/pt-br/docs/inference/routing/zdr.md) nas configurações da conta.
- Restrinja os provedores elegíveis com `allowed_providers`; consulte [Configurar roteamento de provedores](https://docs.aivax.net/pt-br/docs/inference/routing/setup-routing.md).
- Revise as políticas dos provedores listadas na página de Modelos antes de enviar dados pessoais, confidenciais ou regulamentados. Consulte também [Processadores de Dados](https://docs.aivax.net/pt-br/docs/legal/third-party-processors.md#inference).

## Modelos abliterados

Um **modelo abliterado** é uma versão de um modelo de linguagem modificada para reduzir ou remover algumas de suas restrições de segurança integradas. Ele pode responder a solicitações que o modelo original recusaria. Isso coloca maior responsabilidade sobre você para controlar o que o modelo pode acessar e como suas respostas são usadas.

Ao usar um modelo abliterado, você declara que o usará **apenas para fins lícitos e autorizados e em um ambiente controlado**. Limite o acesso a usuários autorizados e forneça ao modelo apenas os dados e ferramentas necessários para a tarefa. Por exemplo, se o modelo redigir uma resposta para um cliente, verifique se a resposta não contém dados pessoais de nenhum outro cliente antes de enviá-la.

A disposição do modelo para responder não lhe dá permissão para usar ou divulgar as informações em sua resposta. A [Política de Privacidade](https://docs.aivax.net/pt-br/docs/legal/privacy-policy.md#18-use-limitations-and-prohibited-content), os [Termos de Uso](https://docs.aivax.net/pt-br/docs/legal/terms-of-service.md) e a [política de coleta de dados](#data-collection) do provedor ainda se aplicam.

## Provedores de menor custo

Alguns provedores oferecem um modelo a um custo menor que o habitual, através de acordos especiais ou hardware dedicado.

Essas ofertas geralmente são servidas por [provedores especiais](https://docs.aivax.net/pt-br/docs/inference/routing/special-providers.md), que são usados apenas quando sua preferência de roteamento e as configurações da conta permitem.

## Autenticidade do modelo

A AIVAX coleta continuamente métricas anônimas sobre o desempenho, a latência e a capacidade de resolução de problemas de cada provedor, inclusive enviando tarefas aleatórias, para verificar se o modelo servido é o anunciado. Essas verificações são aplicadas com muito mais rigor a provedores especiais e aos provedores por trás de modelos de assinatura.

Quando um provedor é suspeito de servir um modelo diferente, a AIVAX o verifica e audita imediatamente. Provedores considerados não genuínos são removidos do pool de provedores imediatamente.

## Provedores especiais

[Provedores especiais](https://docs.aivax.net/pt-br/docs/inference/routing/special-providers.md) são frequentemente endpoints dedicados cujos operadores concordaram diretamente com a AIVAX em fornecer os modelos. Por esse motivo, eles são classificados como **ocultos**, e sua identidade não é divulgada. A AIVAX permanece comprometida com a qualidade e a autenticidade desses provedores, que estão sujeitos às verificações descritas em [Autenticidade do modelo](#model-authenticity).

## Provedores de modelos de assinatura

[Modelos de assinatura](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md) são servidos por endpoints dedicados especiais de um pool interno de provedores. Eles usam a [cota mensal de modelos de assinatura](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#cota-mensal-de-modelo-de-assinatura) do seu plano e estão sujeitos às verificações descritas em [Autenticidade do modelo](#model-authenticity).
