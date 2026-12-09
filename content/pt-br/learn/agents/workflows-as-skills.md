---
{title: Fluxos de trabalho como habilidades,linkTitle: Fluxos de trabalho como habilidades,description: "Transforme um procedimento de negócio recorrente em orientação reutilizável com etapas explícitas, pontos de verificação, aprovações e uma clara distinção entre o julgamento do modelo e as regras do software.",weight: 120,duration: 11,objectives: [Descreva um fluxo de trabalho como um procedimento comercial reutilizável.,Distinguir a flexibilidade conversacional do controle de processo previsível.,"Adicione pré-requisitos, pontos de verificação e aprovações a um fluxo de trabalho.",Decida quando o software deve impor uma etapa em vez de pedir ao modelo que a lembre.],sourceHash: 31d0a6c3fafa99b2}
---

Um agente útil não deve inventar um novo processo de integração de clientes toda vez que uma venda for concluída. Ele deve saber quais informações coletar, o que verificar, quem deve aprovar a configuração e quando o cliente pode receber uma mensagem de boas-vindas. Um **fluxo de trabalho** descreve essa sequência de tarefas e as condições para avançar por ela.

Um fluxo de trabalho pode ser escrito como uma habilidade reutilizável: um procedimento que o agente segue quando surge uma tarefa relevante. Pense na diferença entre dizer a um colega “ajude este cliente” e entregar a ele uma lista de verificação de integração com responsabilidades claras. Ambos exigem julgamento, mas a lista preserva as etapas que a empresa não pode se dar ao luxo de esquecer.

## De uma capacidade para um procedimento

Em [Adicionando habilidades](adding-skills.md), uma habilidade é um corpo reutilizável de orientações para um tipo específico de trabalho. Uma habilidade estruturada como fluxo de trabalho vai além de descrever expertise. Ela define quando começar, quais informações são necessárias, quais etapas dependem de resultados anteriores e o que conta como concluído.

Por exemplo, “escrever mensagens de boas-vindas amigáveis” descreve uma capacidade. “Verificar se a conta está aprovada, confirmar o canal de contato, rascunhar a mensagem de boas-vindas, obter revisão e então enviar pela ferramenta autorizada” descreve um procedimento. O procedimento torna as dependências visíveis. Uma boa mensagem não é útil se for enviada antes de o acesso do cliente existir.

Um procedimento escrito ainda deixa espaço para o julgamento linguístico. O agente pode explicar um campo faltante de maneira amigável ou adaptar um resumo para um gerente ocupado. O que deve permanecer estável é o significado de negócio: quais verificações foram feitas, se existe uma aprovação e se a ação alegada realmente teve sucesso.

{{< compare >}}
{{< side title="Conversa livre" >}}
O próximo passo segue as perguntas do usuário e as informações que surgem. Útil para exploração, explicação e descoberta de requisitos. A conclusão pode ser uma resposta satisfatória em vez de um registro alterado.
{{< /side >}}
{{< side title="Fluxo de trabalho definido" >}}
O próximo passo depende de um procedimento declarado e do progresso registrado. Útil para operações repetíveis com verificações obrigatórias. A conclusão tem evidências explícitas, como uma configuração aprovada e um resultado confirmado.
{{< /side >}}
{{< /compare >}}

Nenhum dos estilos deve substituir o outro em todos os lugares. Um cliente pode precisar de uma conversa aberta para entender suas opções antes de iniciar a integração. Uma vez que a integração começa, o sistema deve saber qual procedimento está ativo e não deve pular verificações obrigatórias apenas porque a conversa muda de direção.

## Defina as condições de início e fim

Um fluxo de trabalho precisa de um **gatilho**, ou seja, o evento ou solicitação que o inicia. “Um funcionário autorizado solicita a integração de um cliente” é mais específico do que “um cliente é mencionado”. Ele também precisa de pré-requisitos: fatos ou permissões que já devem existir. Por exemplo, o contrato pode precisar ser aceito antes que a criação da conta seja permitida.

Defina a linha de chegada antes de escrever o meio. “Cliente integrado” pode significar coisas diferentes para vendas, operações e suporte. Decida se o fluxo de trabalho termina na criação da conta aprovada, na entrega confirmada da mensagem de boas-vindas ou na conclusão de uma sessão de treinamento posterior. Se uma equipe separada é responsável por essa etapa posterior, torne a transferência explícita em vez de afirmar que todo o trabalho foi concluído.

Separe então as etapas obrigatórias dos ramos opcionais. Um **ramo** é um caminho alternativo escolhido sob uma condição declarada. Um cliente que já possui uma conta pode precisar de uma revisão de acesso em vez de uma nova conta. O fluxo de trabalho deve verificar essa condição em vez de permitir que o agente crie um duplicado porque a lista principal diz “criar conta”.

## Um exemplo de integração de clientes

A sequência abaixo é ilustrativa e deve ser adaptada às políticas reais da organização. É um exemplo de design, não uma afirmação de que qualquer plataforma específica executa automaticamente essas etapas ou concede essas permissões.

{{< steps >}}
{{< step title="Confirme a solicitação e os pré-requisitos" >}}
Identifique o solicitante autorizado e o cliente pretendido. Verifique se a aprovação comercial necessária existe e procure por uma conta existente.
{{< /step >}}
{{< step title="Colete e valide os detalhes da configuração" >}}
Pegue apenas as informações necessárias. Verifique os campos obrigatórios e resolva ambiguidades antes de preparar uma alteração.
{{< /step >}}
{{< step title="Apresente a configuração proposta" >}}
Mostre o registro do cliente, o nível de acesso e a comunicação planejada em um resumo passível de revisão. Torne as informações faltantes visíveis.
{{< /step >}}
{{< step title="Obtenha a aprovação necessária" >}}
Registre quem aprovou qual versão da alteração proposta. Se detalhes importantes mudarem depois, solicite uma nova aprovação.
{{< /step >}}
{{< step title="Execute e verifique" >}}
Use ferramentas autorizadas, inspecione seus resultados e registre o que realmente teve sucesso. Não anuncie a conclusão apenas porque uma solicitação foi enviada.
{{< /step >}}
{{< /steps >}}

O procedimento também deve dizer o que não fazer. Se a aprovação for recusada, pare em vez de encontrar outra rota para a mesma alteração. Se o registro do cliente for ambíguo, peça esclarecimentos em vez de escolher o nome mais próximo. Se uma ferramenta estiver indisponível, preserve as verificações concluídas e explique qual etapa permanece pendente.

## Pontos de verificação são mais do que frases tranquilizadoras

Um **ponto de verificação** é um momento em que o processo verifica evidências antes de continuar. Uma aprovação é um tipo de ponto de verificação, mas outros incluem validar um campo obrigatório, confirmar que um registro existe ou verificar o resultado de uma ação. “Garantir que tudo pareça certo” não é um ponto de verificação útil porque não define as evidências necessárias.

Para aprovações, especifique a decisão, o aprovador autorizado e a ação proposta. O entusiasmo geral de um cliente não é aprovação para alterar um contrato. Um gerente que aprova um rascunho não necessariamente autoriza enviá-lo para todos os contatos. A unidade [humano no loop](../advanced-agents/human-in-the-loop.md) explica como projetar a participação humana sem tornar a responsabilidade pouco clara.

{{< flow "Comece com os pré-requisitos | Prepare o trabalho | Verifique as evidências | Obtenha aprovação | Execute | Verifique a conclusão" >}}

Registre o progresso em algum lugar onde o aplicativo possa consultar de forma confiável. esse **estado** registrado informa ao sistema quais etapas estão concluídas, pendentes ou falharam. Apenas o texto da conversa é uma lista de verificação frágil: pode ficar longa, ser resumida ou conter declarações contraditórias. Um processo confiável não deve esquecer um limite de aprovação porque uma mensagem anterior não está mais visível para o modelo.

Para um fluxo de trabalho de fechamento de fim de mês, isso é especialmente importante. Uma conta pode estar conciliada enquanto outra ainda precisa de revisão. O fluxo de trabalho deve preservar essa distinção em vez de reiniciar tudo ou relatar o fechamento inteiro como concluído. Se o processo for retomado mais tarde, ele deve revalidar quaisquer informações que possam ter mudado em vez de assumir que todas as observações anteriores permanecem atuais.

## Quando preferir execução determinística

**Determinístico** significa que as mesmas entradas e regras definidas levam à mesma decisão ou ação. O software comum pode garantir que um total esteja correto, que um campo obrigatório esteja presente ou que uma aprovação exista antes de uma operação de gravação. Um modelo é útil para interpretar linguagem variada, mas não deve ser o único mecanismo que aplica essas regras.

Uma habilidade contendo passos numerados não é automaticamente um mecanismo de fluxo de trabalho determinístico. Ela orienta o modelo; por si só, não garante ordem de etapas, progresso duradouro ou verificações de permissão. Para procedimentos importantes, combine a habilidade com controles do aplicativo que aplicam transições e aprovações necessárias. O modelo pode ajudar a redigir e explicar, enquanto o software controla se o processo pode avançar.

{{< accordion title="Quando uma habilidade escrita é suficiente?" >}}
Para uma tarefa de baixo impacto, como redigir um breve de reunião, instruções reutilizáveis e revisão humana podem ser suficientes. A consequência de uma etapa perdida é limitada e a saída é fácil de inspecionar. Ainda assim, defina o que um rascunho completo deve conter.
{{< /accordion >}}

{{< accordion title="Quando o software deve impor o fluxo de trabalho?" >}}
Use controles mais fortes quando as etapas alteram registros, envolvem dinheiro, exigem verificações regulamentadas ou precisam ser retomadas após uma interrupção. Aprovações obrigatórias e cálculos comerciais não devem depender apenas do modelo escolher seguir uma lista de verificação.
{{< /accordion >}}

A unidade [loops de planejamento e raciocínio](../advanced-agents/planning-and-reasoning-loops.md) explora casos em que um agente decide seu próximo movimento com base em observações. Essa flexibilidade é valiosa para trabalhos incertos. É menos apropriada quando o negócio já conhece a sequência necessária e precisa de evidências de que cada condição foi atendida.

## Como isso se mapeia para o AIVAX

No AIVAX, [habilidades](../../docs/inference/skills.md) contêm instruções reutilizáveis. [Pipelines de processamento](../../docs/inference/chat-completions/processing-pipeline.md) configuram o processamento em torno das solicitações do modelo; eles não são o mesmo conceito que um processo completo de aprovação comercial. Mantenha o procedimento comercial e seus controles externos necessários explícitos em vez de assumir que a palavra “pipeline” os fornece automaticamente.

[Batch](../../docs/inference/batch.md) aplica um fluxo de trabalho de IA a muitas entradas independentes em segundo plano. Pode ser adequado para tarefas como preparar resumos separados para muitos clientes. Não é um substituto para uma sequência dependente em que o próximo passo de um cliente aguarda a aprovação ou o resultado de outro passo. Escolha o mecanismo de execução de acordo com as dependências do trabalho.

O que vem a seguir: aprenda a expressar papéis, limites e procedimentos claramente em [Escrevendo prompts e instruções bons](writing-good-prompts-and-instructions.md).

{{< quiz options="Uma habilidade numerada garante automaticamente que todas as aprovações sejam aplicadas | O modelo deve decidir se as aprovações necessárias valem a pena ser solicitadas | Uma habilidade orienta o agente, enquanto o software deve impor permissões importantes e pontos de verificação do processo" answer="3" explanation="Orientações escritas ajudam o agente a seguir o procedimento, mas requisitos de alto impacto precisam de controles que não podem ser ignorados simplesmente porque um modelo produz um próximo passo diferente." >}}
Qual afirmação descreve corretamente um fluxo de trabalho escrito como uma habilidade?
{{< /quiz >}}
