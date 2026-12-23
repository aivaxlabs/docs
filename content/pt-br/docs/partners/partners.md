---
{title: Parceiros,linkTitle: Parceiros,weight: 10,group: Partners,sourceHash: 9406cb5830be8b99,aliases: [/docs/pt-br/partners/partners.html]}
---

# Parceiros

Provedores de inferência interessados em oferecer modelos através da AIVAX devem consultar [Provedores](/docs/pt-br/partners/providers.md).

## O que é um parceiro?

Parceiros AIVAX são parceiros estratégicos, como agências de marketing digital, consultorias de tecnologia, revendedores de software e integradores de sistemas, que registram e gerenciam contas AIVAX para seus clientes. Parceiros podem revisar relatórios de desempenho, uso, faturamento e engajamento em contas gerenciadas, receber suporte técnico e comercial dedicado e ganhar comissões sobre faturas elegíveis de assinaturas pagas de clientes. As comissões não alteram o preço do cliente nem suas obrigações de fatura.

Um parceiro pode criar uma nova conta de cliente ou convidar uma conta existente para se vincular. Quando um parceiro cria uma nova conta, o vínculo fica ativo imediatamente, e a AIVAX envia ao cliente sua chave de login junto com a identidade do parceiro, as ações permitidas e as informações de propriedade da conta. Quando um parceiro convida uma conta existente, o vínculo permanece pendente até que o proprietário da conta o aceite em **Informações da conta**; nenhum acesso de parceiro ou chave de integração fica ativo antes da aprovação. O cliente permanece o único proprietário da conta e mantém acesso normal enquanto a conta estiver ativa. Em **Informações da conta**, o cliente pode ver o nome, o logotipo, o site do parceiro vinculado e um resumo das permissões do parceiro. Para desvincular uma conta, o cliente solicita a remoção diretamente ao parceiro; o desvinculamento revoga a chave de integração do parceiro sem excluir a conta.

### Acesso operacional

A partir do console do parceiro, os parceiros podem revisar o status da conta do cliente, atualizar nomes de exibição, gerenciar planos de assinatura e visualizar relatórios e faturas. Uma compra de plano pago iniciada pelo parceiro ou uma alteração para um plano pago pode cobrar o método de pagamento salvo do cliente. Parceiros não podem suspender ou reativar contas de clientes.

Parceiros não podem excluir a conta do cliente, aceitar documentos legais ou alterar o consentimento de coleta de dados em nome do cliente, alterar o e-mail ou a chave de login do cliente, gerenciar as chaves de API do cliente, autorizar aplicativos OAuth ou reter a propriedade da conta.

### Acesso de integração

Cada conta de cliente gerenciada possui uma chave de API de integração de parceiro dedicada para inferência, gerações, recursos e relatórios. A chave pode acessar conversas armazenadas através da API. A chave não pode ser usada para gerenciamento em nível de conta, não pode ser excluída nem pelo cliente nem pelo parceiro, e pode ser rotacionada pelo parceiro a qualquer momento. Quando você rotaciona a chave, a chave anterior para de funcionar e o console exibe a nova chave uma vez. Copie-a antes de fechar a caixa de diálogo. Desvincular o cliente revoga esta chave.

## Preços e limites

### Comissões de assinatura

Quando um cliente paga por uma assinatura ou renovação, sua taxa de comissão se aplica ao valor pago antes de impostos, sujeito ao limite do plano abaixo. A AIVAX usa as regras em vigor quando confirma o pagamento, mesmo que a fatura tenha sido emitida anteriormente. Alterações a esses limites não afetam comissões já registradas.

| Plano do cliente | Valor máximo elegível por fatura (USD) |
| --- | --- |
| Coder Lite | Sem limite |
| Coder Plus | Sem limite |
| Pro | $10 |
| Max | $40 |
| Ultimate | $100 |

Por exemplo, com uma taxa de comissão de 50%, uma assinatura Max de $99 rende a você **$20** ($40 × 50%). Se um desconto reduzir o valor antes de impostos para $30, você ganha **$15** ($30 × 50%).

Em **Comissões recebidas**, verifique **Valor elegível (USD)** para ver a base de cada comissão. Na API, `commissionBaseUsd` fornece esse valor e `invoiceSubtotalUsd` fornece o subtotal completo antes de impostos.

## Como se tornar um parceiro

A equipe AIVAX habilita o status de parceiro em uma conta AIVAX existente. A conta mantém seu plano, limites e recursos normais enquanto ganha privilégios de parceiro.

Agências, consultorias, revendedores e integradores podem se candidatar através da [página de contato](https://aivax.net/contact/) ou enviando um e-mail para [wm@aivax.net](mailto:wm@aivax.net). Para ajudar a equipe a revisar sua candidatura, inclua o nome da sua organização, site, logotipo e perfil de cliente esperado.
