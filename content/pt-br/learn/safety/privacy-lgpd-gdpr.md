---
{title: "Privacidade, LGPD/GDPR e dados sensíveis",linkTitle: Privacidade e dados sensíveis,description: "Planeje como um agente coleta, usa, armazena e exclui informações pessoais sem enviar mais dados do que o necessário para a tarefa.",weight: 20,duration: 13,objectives: [Reconhecer informações pessoais e sensíveis em um fluxo de trabalho de agente.,Explicar as bases legais e responsabilidades em linguagem do dia a dia.,"Aplique as decisões de minimização, mascaramento e retenção antes da implantação.",Prepare-se para solicitações de acesso e exclusão em serviços conectados.],sourceHash: dd3fa456847cf216}
---

Um cliente solicita a um assistente de suporte que remarcie uma entrega. A mensagem dele inclui nome, endereço residencial e uma explicação envolvendo um compromisso médico. Apenas parte dessas informações é necessária para organizar a entrega. Copiar toda a conversa para cada sistema conectado aumenta a exposição sem melhorar o serviço.

A privacidade começa com essa pergunta comum: o que cada parte do fluxo de trabalho realmente precisa saber? Não se trata apenas de uma caixa de seleção na página de configurações de um provedor de modelo. As mensagens podem passar por um canal de chat, seu aplicativo, um provedor de modelo, um sistema empresarial e um registro de suporte. Cada cópia precisa ter um propósito, proteção adequada e um prazo definido.

> [!IMPORTANT]
> Esta unidade é educacional, não aconselhamento jurídico. As obrigações da LGPD e do GDPR dependem da sua organização, usuários, finalidades e jurisdição. Consulte um profissional de privagem qualificado para decisões sobre sua implementação.

## Saiba quais informações você manipula

**Dados pessoais** são informações relacionadas a uma pessoa identificada ou identificável. Um nome é um exemplo óbvio, mas um histórico de pedidos, identificador de dispositivo ou descrição de trabalho incomum também podem identificar alguém quando combinados com outras informações. Remover um nome não necessariamente remove a conexão com uma pessoa.

Algumas informações pessoais recebem proteção adicional. Sob a **LGPD**, Lei Geral de Proteção de Dados do Brasil, isso inclui categorias como dados de saúde e biométricos em circunstâncias definidas. O **GDPR** (Regulamento Geral sobre a Proteção de Dados) da União Europeia tem **categorias especiais** comparáveis com suas próprias definições e condições. Não assuma que as categorias ou exceções são idênticas.

{{< cards >}}
{{< card title="Informações visíveis" icon="chat" >}}
Uma mensagem, fotografia ou anexo pode conter detalhes pessoais. Peça aos usuários apenas as informações mínimas necessárias em vez de convidá-los a carregar tudo.
{{< /card >}}
{{< card title="Informações ao redor da mensagem" icon="database" >}}
Referências de conta, históricos de conversas e registros técnicos podem revelar quem é uma pessoa ou o que ela fez. Os controles de privacidade devem cobrir esses registros também.
{{< /card >}}
{{< card title="Inferências sobre pessoas" icon="eye" >}}
Um resumo do agente pode inferir saúde, circunstâncias financeiras ou preferências pessoais. Informações geradas ainda podem ser dados pessoais e também podem estar erradas.
{{< /card >}}
{{< /cards >}}

Segredos comerciais e senhas também exigem proteção, mesmo quando não são dados pessoais. Uma revisão de privacidade e uma revisão de segurança se sobrepõem, mas nenhuma substitui a outra. Por exemplo, criptografar um registro protege-o contra alguns acessos não autorizados; não estabelece uma razão válida para coletar o registro em primeiro lugar.

## Comece com o propósito e a base legal

Uma **base legal** é a razão pela qual a lei permite um uso específico de dados pessoais. Em palavras simples, responde à pergunta “Por que temos permissão para fazer isso?” Dependendo da lei e das circunstâncias, os exemplos incluem cumprir um contrato, atender a uma obrigação legal, consentimento válido ou interesse legítimo devidamente avaliado. Estes não são rótulos intercambiáveis para escolher após coletar os dados.

Consentimento significa que uma pessoa faz uma escolha válida e informada sob os requisitos aplicáveis. Não é um atalho universal, e uma frase vaga como “Ao conversar, você aceita tudo” não resolve a questão. O processamento de dados sensíveis pode exigir condições adicionais além da base usada para dados pessoais comuns.

Um **controlador** decide por que e como os dados pessoais são processados. Um **operador** (ou processador) os manipula conforme as instruções do controlador. Uma empresa que implementa um assistente de clientes atuará comumente como controladora para esse fluxo de trabalho do cliente, enquanto prestadores de serviços podem atuar como operadores para atividades especificadas. As responsabilidades dependem dos papéis reais e acordos, não apenas do rótulo em um folheto de vendas.

| Preocupação compartilhada | LGPD, em palavras simples | GDPR, em palavras simples |
| --- | --- | --- |
| Finalidade e necessidade | Explique a finalidade e limite o processamento ao necessário. | Declare uma finalidade específica e minimize os dados usados. |
| Justificativa legal | Identifique uma base legal aplicável e condições para dados sensíveis. | Identifique uma base legal aplicável e qualquer condição adicional para categoria especial. |
| Direitos individuais | Forneça meios para exercer direitos aplicáveis, incluindo acesso e exclusão, onde disponíveis. | Forneça meios para exercer direitos aplicáveis, incluindo acesso e apagamento, onde disponíveis. |
| Prestação de contas | Seja capaz de demonstrar medidas e responsabilidades apropriadas. | Seja capaz de demonstrar conformidade e salvaguardas apropriadas. |
| Transferências internacionais | Avalie as regras e salvaguardas de transferência aplicáveis. | Avalie as regras e salvaguardas de transferência aplicáveis. |

Essas semelhanças ajudam a organizar perguntas; a tabela não significa que as leis tenham escopo, prazos, exceções ou aplicação idênticos. Seu responsável pela privacidade deve documentar os detalhes que se aplicam ao seu serviço antes que ele manipule conversas reais.

## Minimize antes de enviar

**Minimização de dados** significa usar apenas os dados pessoais necessários para a finalidade declarada. Um modelo solicitado a classificar um problema de entrega geralmente precisa da descrição do problema, não do endereço completo do cliente. Uma ferramenta empresarial autenticada pode usar o endereço mais tarde, se a alteração real da entrega exigir isso.

**Mascarar** substitui detalhes identificadores por marcadores. **Pseudonimização** substitui identificadores enquanto preserva uma maneira de reconectar o registro a uma pessoa, como uma tabela de consulta separada. Esses dados geralmente permanecem como dados pessoais. **Anonimização** visa impedir a identificação sob o padrão legal aplicável; substituir apenas um nome não é suficiente para reivindicar anonimato.

{{< compare >}}
{{< side title="Mensagem bruta: marcadores ilustrativos" tone="bad" >}}
“Meu nome é [NOME COMPLETO], e moro no [ENDEREÇO RESIDENCIAL]. Por favor, mova minha entrega porque tenho [DETALHE MÉDICO]. Meu pedido é [REFERÊNCIA DO PEDIDO].” Enviar tudo isso para um modelo para classificação de tópicos é desnecessário.
{{< /side >}}
{{< side title="Mensagem mascarada para classificação" tone="good" >}}
“O cliente deseja remarcar uma entrega por um motivo pessoal.” O aplicativo retém a referência verificada do pedido separadamente para uma ferramenta de entrega autorizada. O modelo pode identificar a tarefa sem ver os detalhes omitidos.
{{< /side >}}
{{< /compare >}}

Realize a mascaramento antes da transmissão, não apenas ao exibir logs posteriormente. Revise anexos e resumos de conversas também: ambos podem reintroduzir um detalhe removido da mensagem mais recente. Se os marcadores precisarem ser restaurados, mantenha esse mapeamento em um sistema protegido e restaure apenas os campos necessários para a saída autorizada.

A remoção excessiva também pode prejudicar a tarefa. Uma preferência de idioma pode ser necessária para responder claramente, e um pedido de acessibilidade pode ser essencial para organizar um serviço adequado. O objetivo é um mínimo justificado, não excluir contexto indiscriminadamente. Teste se a mensagem reduzida ainda suporta uma resposta correta.

## Faça uma lista de verificação de manipulação de dados

{{< steps >}}
{{< step title="Mapeie a jornada" >}}
Liste onde mensagens, anexos, entradas e saídas de modelos e logs viajam. Inclua serviços externos e acesso da equipe, não apenas a interface de chat.
{{< /step >}}
{{< step title="Justifique cada campo" >}}
Registre a finalidade, base legal, aviso necessário e proprietário responsável. Remova informações que não ajudem a concluir a tarefa autorizada.
{{< /step >}}
{{< step title="Proteja o que resta" >}}
Aplique mascaramento antes da transmissão, restrinja o acesso e revise as configurações do provedor. Evite copiar mensagens sensíveis em sistemas amplos de depuração ou análise.
{{< /step >}}
{{< step title="Defina retenção e exclusão" >}}
Escolha quanto tempo cada categoria deve ser mantida, documente exceções e implemente a exclusão. Inclua backups, exportações, índices de pesquisa e cópias mantidas pelo provedor, quando aplicável.
{{< /step >}}
{{< step title="Ensaie um pedido de direitos" >}}
Verifique a identidade do solicitante de forma proporcional, encontre os registros relevantes e encaminhe o pedido ao seu proprietário. Teste o manuseio de acesso e exclusão sem expor os dados de outra pessoa.
{{< /step >}}
{{< /steps >}}

**Retenção** é o tempo durante o qual as informações são mantidas. Diferentes finalidades podem justificar períodos diferentes: um caso de suporte não resolvido e um registro contábil legal não precisam compartilhar um cronograma único. “Manter tudo por precaução” não é uma política útil. Prometer exclusão imediata quando um dever legal documentado exige que alguns registros permaneçam também não é.

## Verifique provedores, localizações e acordos

**Residência de dados** descreve onde os dados são armazenados ou processados. Não é o mesmo que uma avaliação completa de transferência internacional. Uma região de armazenamento escolhida pode não descrever acesso de suporte remoto, processamento de modelos, backups ou subcontratados. Pergunte quais serviços tocam os dados e verifique os compromissos escritos atuais para a configuração que você realmente usa.

Um **acordo de processamento de dados** (DPA) registra responsabilidades entre um controlador e um operador. Revise instruções, medidas de segurança, suboperadores, assistência com pedidos de direitos, tratamento de incidentes e exclusão ao fim do serviço. Um **suboperador** é outro serviço contratado para processar dados em nome de um operador. Uma lista de provedores é uma evidência útil, mas não substitui as verificações contratuais e operacionais obrigatórias.

{{< accordion title="Desativar o treinamento significa que nada é retido?" >}}
Não. Treinamento, armazenamento de conversas, registro de segurança e processamento temporário são atividades diferentes. Revise cada uma separadamente. Uma configuração que interrompe a coleta futura pode não excluir registros passados ou reverter o treinamento de modelo concluído. Ofereça aos usuários apenas os controles e direitos que seu serviço completo pode realmente entregar.
{{< /accordion >}}

Relacionado na AIVAX: leia a [Política de Privacidade](../../docs/legal/privacy-policy.md), [Operadores de Terceiros](../../docs/legal/third-party-processors.md) e [Compartilhamento de Dados](../../docs/pricing/data-sharing.md) juntos. O programa opcional de coleta de dados semântico tem um escopo específico e está desativado por padrão; revise suas condições em vez de tratá-lo como uma configuração universal para todo o processamento.

Próximos passos: examine resultados desiguais em [Viés, justiça e IA responsável](bias-fairness-responsible-ai.md).

{{< quiz options="Remover nomes e assumir que todo o texto restante é anônimo | Enviar a mensagem completa e ocultar detalhes apenas no painel | Enviar apenas as informações necessárias para classificação e manter identificadores autorizados separados | Manter todas as conversas para sempre caso um cliente retorne" answer="3" explanation="A minimização reduz a exposição antes do processamento. Remover um nome não garante anonimato, e mascarar apenas a exibição deixa a transmissão original inalterada." >}}
Um modelo só precisa classificar um problema de entrega. Qual abordagem segue melhor a minimização de dados?
{{< /quiz >}}
