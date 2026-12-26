---
{title: Parceiros,linkTitle: Parceiros,weight: 10,group: Partners,sourceHash: 12197b1810787798,aliases: [/docs/pt-br/partners/partners.html]}
---

# Parceiros

Provedores de inferência interessados em oferecer modelos por meio da AIVAX devem consultar [Provedores](/docs/pt-br/partners/providers.md).

## O que é um parceiro?

Parceiros da AIVAX são parceiros estratégicos, como agências de marketing digital, consultorias de tecnologia, revendedores de software e integradores de sistemas, que registram e gerenciam contas da AIVAX para seus clientes. Os parceiros podem revisar relatórios de desempenho, uso, faturamento e engajamento em todas as contas gerenciadas, receber suporte técnico e comercial dedicado e ganhar comissões sobre faturas elegíveis de assinaturas pagas de clientes. As comissões não alteram o preço do cliente nem suas obrigações de fatura.

Um parceiro pode criar uma nova conta de cliente ou convidar uma conta existente para se vincular. Quando um parceiro cria uma nova conta, o vínculo fica ativo imediatamente, e a AIVAX envia ao cliente sua chave de login junto com a identidade do parceiro, as ações permitidas e as informações de propriedade da conta. Quando um parceiro convida uma conta existente, o vínculo permanece pendente até que o proprietário da conta o aceite em **Informações da conta**; nenhum acesso de parceiro ou chave de integração fica ativo antes da aprovação. O cliente permanece o único proprietário da conta e mantém o acesso normal enquanto a conta estiver ativa. Em **Informações da conta**, o cliente pode ver o nome, o logotipo, o site do parceiro vinculado e um resumo das permissões do parceiro. Para desvincular uma conta, o cliente solicita a remoção diretamente ao parceiro; a desvinculação revoga a chave de integração do parceiro sem excluir a conta.

### Acesso operacional

A partir do console do parceiro, os parceiros podem revisar o status da conta do cliente, atualizar nomes de exibição, gerenciar planos de assinatura e visualizar relatórios e faturas. Uma compra de plano pago iniciada pelo parceiro ou uma alteração para um plano pago pode cobrar o método de pagamento salvo do cliente. Os parceiros não podem suspender ou reativar contas de clientes.

Os parceiros não podem excluir a conta do cliente, aceitar documentos legais ou alterar o consentimento de coleta de dados em nome do cliente, alterar o e-mail ou a chave de login do cliente, gerenciar as chaves de API do cliente, autorizar aplicativos OAuth ou reter a propriedade da conta.

### Acesso de integração

Cada conta de cliente gerenciada possui uma chave de API de integração de parceiro dedicada para inferência, gerações, recursos e relatórios. A chave pode acessar conversas armazenadas por meio da API. A chave não pode ser usada para gerenciamento em nível de conta, não pode ser excluída pelo cliente nem pelo parceiro e pode ser rotacionada pelo parceiro a qualquer momento. Quando você rotaciona a chave, a chave anterior para de funcionar e o console exibe a nova chave uma única vez. Copie-a antes de fechar a caixa de diálogo. Desvincular o cliente revoga esta chave.

## Preços e limites

### Comissões de assinatura

Quando um cliente paga por uma assinatura ou renovação, sua taxa de comissão se aplica ao valor pago antes de impostos, sujeita ao valor máximo elegível do plano. A AIVAX usa as regras em vigor quando confirma o pagamento, mesmo que a fatura tenha sido emitida anteriormente. Alterações nesses limites não afetam comissões já registradas. Consulte [Comissões de parceiro](/docs/pt-br/pricing/product-pricing.md#partner-commissions) para ver o valor máximo elegível por plano e exemplos de cálculo.

Em **Comissões recebidas**, verifique **Valor elegível (USD)** para ver a base de cada comissão. Na API, `commissionBaseUsd` fornece esse valor e `invoiceSubtotalUsd` fornece o subtotal completo antes de impostos.

## Como se tornar um parceiro

A equipe da AIVAX habilita o status de parceiro em uma conta AIVAX existente. A conta mantém seu plano, limites e recursos normais enquanto ganha privilégios de parceiro.

Agências, consultorias, revendedores e integradores podem se candidatar por meio da [página de contato](https://aivax.net/contact/) ou enviando um e-mail para [wm@aivax.net](mailto:wm@aivax.net). Para ajudar a equipe a analisar sua candidatura, inclua o nome da sua organização, site, logotipo e perfil de cliente esperado.
