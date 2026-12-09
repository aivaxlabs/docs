---
{title: Agentes de longa duração e assíncronos,linkTitle: Agentes de longa duração e assíncronos,description: "Planeje o trabalho do agente de fundo com progresso durável, reinicializações seguras, notificações honestas e limites de tempo e gastos.",weight: 50,duration: 13,objectives: [Diferencie uma resposta em tempo real de um processo em segundo plano e de uma tarefa agendada.,Crie pontos de verificação e relatórios de progresso que sobrevivam a interrupções.,Explain como a idempotência previne efeitos duplicados durante tentativas de repetição.,"Defina regras de conclusão, notificação, cancelamento e gastos para tarefas longas."],sourceHash: 7528c08fdd66d592}
---

Um cliente que pede os horários de funcionamento espera uma resposta enquanto a conversa está aberta. Um gerente que solicita uma revisão de um grande acervo de documentos pode estar disposto a retornar mais tarde. Ambos são tarefas do agente, mas exigem arranjos de entrega diferentes. Manter uma janela de chat girando por horas não torna o trabalho prolongado confiável. O aplicativo precisa de um registro do trabalho que exista independentemente da conversa.

Tarefas de longa duração incluem pesquisar um mercado, processar uma lista de registros e preparar relatórios a partir de várias fontes. Acompanhamentos agendados adicionam outro tipo de espera: o trabalho deve ocorrer em um futuro acordado. Em cada caso, o agente precisa de um escopo definido, um responsável e uma maneira de relatar o que realmente aconteceu, incluindo conclusão parcial ou falha.

## Trabalho síncrono e assíncrono

O trabalho **síncrono** mantém o chamante aguardando o resultado da solicitação atual. O trabalho **assíncrono** reconhece a solicitação e a conclui separadamente, para que o chamante possa sair e verificar mais tarde. Pense em esperar na fila do balcão por uma cópia versus deixar um pedido de impressão e recolhê-lo quando notificado. Assíncrono não significa mais rápido; significa que o resultado é entregue por meio de um ciclo de vida diferente.

{{< compare >}}
{{< side title="Resposta síncrona" >}}
O usuário aguarda na interação atual. Adequa-se a perguntas curtas e ações delimitadas cujos resultados são necessários imediatamente. Uma dependência lenta pode manter toda a interação aguardando.
{{< /side >}}
{{< side title="Trabalho assíncrono" >}}
O aplicativo retorna um recibo e mantém um registro de trabalho separado. Adequa-se a tarefas mais longas, trabalho em fila e entrega posterior. A interface deve explicar o status, o cancelamento e onde o resultado aparecerá.
{{< /side >}}
{{< /compare >}}

Um **trabalho em segundo plano** é uma unidade de trabalho registrada processada independentemente da solicitação original. Uma **fila** contém trabalhos aguardando para serem executados, e um **processador** (worker) é o processo que pega um trabalho e executa suas etapas. Estas são responsabilidades de software comuns ao redor do modelo. Um modelo dizendo “Vou continuar trabalhando” não é prova de que um trabalho em segundo plano foi criado.

Uma **tarefa agendada** tem um horário ou gatilho acordado para o início. Seja preciso sobre o fuso horário, a recorrência e a regra de parada. Um acompanhamento recorrente com o cliente também precisa de permissão para contato futuro e de uma maneira de cancelá-lo. Verifique o status atual do cliente quando a tarefa for executada; uma mensagem que fazia sentido quando agendada pode se tornar inadequada após a resolução da questão.

## Corresponda as expectativas ao tipo de tarefa

Um trabalho de pesquisa pode gastar tempo encontrando e comparando fontes. Um trabalho em lote repete um processo sobre registros independentes. Um acompanhamento pode passar a maior parte de sua vida útil aguardando seu vencimento em vez de usar um modelo. O usuário deve ser capaz de distinguir o tempo em uma fila, o tempo aguardando aprovação e o tempo processando ativamente.

{{< chart type="bar" title="Durações de processamento ativo de exemplo (ilustrativo)" unit=" minutos" data=`[{"label":"Tarefa breve de pesquisa","value":12},{"label":"Comparação de documentos","value":25},{"label":"Lote de registros independentes","value":90}]` caption="Exemplos de planejamento inventados, não benchmarks, promessas de serviço ou limites de produto. O tempo de fila e a espera agendada estão excluídos; a duração real depende do escopo, das ferramentas e das falhas." >}}

Não apresente esses exemplos como uma estimativa de entrega para uma tarefa real. Estime a partir de cargas de trabalho observadas sempre que possível, declare o que a estimativa inclui e atualize-a quando as condições mudarem. Um horário exato de término é enganoso quando a quantidade de trabalho ainda está sendo descoberta. Um estágio atual claro pode ser mais útil do que uma contagem regressiva aparentemente precisa.

## Dê ao trabalho um ciclo de vida visível

Um **ciclo de vida** é o conjunto de etapas pelas quais um trabalho passa, desde a aceitação até um resultado final. “Aceito” significa que o aplicativo registrou a solicitação, não que a tarefa foi concluída. “Concluído” deve significar que o entregável acordado existe e passou por suas verificações. Torne visíveis os resultados bloqueados, falhados, cancelados e parcialmente concluídos, em vez de agrupar todo o trabalho interrompido sob o sucesso.

{{< timeline >}}
{{< event date="Aceito" title="Registre o acordo" >}}
Armazene o objetivo, o escopo, o proprietário, o canal de entrega, os limites e um recibo que o usuário pode revisar.
{{< /event >}}
{{< event date="Em fila" title="Aguarde sem fingir trabalhar" >}}
Mostre que o trabalho está aguardando capacidade ou seu início agendado. Preserve a capacidade de cancelar.
{{< /event >}}
{{< event date="Em execução" title="Trabalhe e salve o progresso" >}}
Processar a próxima unidade permitida, validar seu resultado e registrar um ponto de verificação antes de prosseguir.
{{< /event >}}
{{< event date="Pausado, se necessário" title="Solicite uma decisão concreta" >}}
Explique informações ausentes, orçamento esgotado ou aprovação necessária. Não continue gastando enquanto uma decisão humana for necessária.
{{< /event >}}
{{< event date="Finalizado" title="Entregue um resultado honesto" >}}
Disponibilize o resultado verificado, divulgue omissões e notifique o usuário pelo canal acordado.
{{< /event >}}
{{< /timeline >}}

Um trabalho precisa de um registro durável: informações armazenadas para que sobrevivam a um navegador fechado, uma conexão perdida ou um reinício do processador. Esse registro deve identificar itens concluídos, trabalho atual, erros não resolvidos, ações aprovadas e orçamento restante. Não confie apenas no histórico de conversas do modelo como único registro. O histórico de conversas pode ser encurtado ou ficar muito grande, enquanto o trabalho ainda precisa de um relato preciso do que mudou.

## Use pontos de verificação para retomar com segurança

Um **ponto de verificação** é uma posição salva a partir da qual o trabalho pode ser retomado. Imagine colocar um marcador após cada seção verificada de um relatório. Para um trabalho de processamento de registros, salve o resultado de cada item concluído ou grupo gerenciável de itens. Após uma interrupção, continue a partir do estado salvo em vez de executar toda a lista novamente.

{{< steps >}}
{{< step title="Defina uma unidade de trabalho" >}}
Escolha um item que possa ser verificado e registrado independentemente, como um documento ou uma linha de entrada. Documente qualquer dependência dos resultados anteriores.
{{< /step >}}
{{< step title="Execute e valide a unidade" >}}
Execute a operação permitida, verifique a saída e distinga o sucesso de um resultado ausente ou inválido.
{{< /step >}}
{{< step title="Salve o resultado e a posição juntos" >}}
Registre o resultado, o estado de conclusão e as informações necessárias para evitar repetir seus efeitos externos. Um contador de progresso sozinho não é suficiente.
{{< /step >}}
{{< step title="Retome a partir do estado confirmado" >}}
Ignore o trabalho concluído e verificado, reconcilie ações incertas e tente novamente apenas os itens restantes elegíveis dentro dos limites originais.
{{< /step >}}
{{< /steps >}}

Algumas operações criam uma lacuna perigosa entre o efeito externo e o ponto de verificação. Um e-mail pode ser enviado logo antes do processador parar, deixando nenhum registro local de conclusão. Retomar cegamente poderia enviá-lo novamente. **Idempotência** significa que o processamento repetido da mesma operação pretendida não cria efeitos adicionais. Um serviço pode suportar isso reconhecendo uma referência de operação estável e retornando o resultado anterior em vez de repetir a ação.

Essa proteção deve existir no sistema receptor ou em um processo de ação cuidadosamente projetado; adicionar um rótulo a um prompt não torna uma operação idempotente. Quando o resultado remoto não pode ser estabelecido, pause para reconciliação em vez de assumir que falhou. Distinja “tentar novamente esta mesma operação” de “o usuário solicitou deliberadamente uma nova operação”. Eles não devem compartilhar acidentalmente o mesmo registro de conclusão.

## Relate o progresso sem inventá-lo

Para uma lista fixa, mostre contagens de itens concluídos, falhos e restantes, com definições claras. Se uma tentativa de novo for realizada, não conte o mesmo registro duas vezes. Para pesquisa de escopo aberto, use estágios e descobertas: “Coleta de fontes concluída; comparando termos de entrega conflitantes” é mais honesto do que uma porcentagem sem suporte. O progresso deve descrever o trabalho verificado, não quanto texto o agente escreveu.

{{< cards >}}
{{< card title="Progresso útil" icon="list-check" >}}
Mostre o trabalho concluído, o estágio atual e qualquer decisão que esteja bloqueando a próxima etapa. Rótule estimativas como estimativas.
{{< /card >}}
{{< card title="Cancelamento controlado" icon="pause" >}}
Pare de iniciar novo trabalho e explique se uma operação já está em andamento. O cancelamento não desfaz uma ação externa concluída.
{{< /card >}}
{{< card title="Notificação confiável" icon="message" >}}
Envie um aviso de conclusão acordado com um link seguro para o resultado. Mantenha o resultado acessível mesmo se a entrega da notificação falhar.
{{< /card >}}
{{< card title="Gastos limitados" icon="coin" >}}
Conte chamadas do modelo, uso de ferramentas, tentativas de novo e trabalho delegado para o mesmo orçamento de tarefa. Pause antes que os recursos autorizados sejam esgotados.
{{< /card >}}
{{< /cards >}}

As notificações merecem seu próprio status. “O relatório está pronto” e “o usuário recebeu a notificação” são fatos diferentes. Evite colocar resultados sensíveis diretamente em um e-mail ou notificação que possa ser visualizado em uma tela compartilhada. Prefira o canal acordado e uma rota autenticada para o resultado completo. Não notifique um novo destinatário apenas porque o contato original falhou.

## Mantenha o trabalho longo dentro de sua autoridade original

O tempo pode mudar o contexto. Antes de uma ação consequential, verifique novamente as permissões, a validade da aprovação e os fatos que podem ter ficado desatualizados. Um rascunho aprovado não é permissão para enviar uma versão substancialmente alterada amanhã. A execução mais longa torna essa separação mais importante, pois as pessoas podem atualizar registros ou cancelar instruções enquanto o trabalho está aguardando.

Um **limite de custo** é um orçamento máximo de gastos imposto para a tarefa. Aplique-o em tentativas de novo e processadores, e verifique a franquia restante antes de iniciar mais trabalho. Defina também um prazo e um limite para processadores simultaneamente ativos. Mais trabalho simultâneo pode encurtar uma fila, mas pode aumentar erros de limite de taxa e tornar os gastos mais difíceis de controlar. Quando um limite for atingido, preserve o progresso e pergunte se deve parar ou estender o escopo autorizado.

**Relacionado:** No AIVAX, [Batch](../../docs/inference/batch.md) processa o mesmo fluxo de trabalho sobre itens independentes em segundo plano. Não é uma substituição geral para trabalhos multi-etapas dependentes. [Pipelines de gateway](../../docs/inference/chat-completions/processing-pipeline.md) descrevem o processamento dentro de solicitações de gateway, não um agendador de trabalhos em segundo plano durável. Use [Webhooks, eventos e automações](../tools-and-integrations/webhooks-events-and-automations.md) para entender a coordenação orientada a eventos em torno desses recursos.

Próximos passos: aprenda a provar que esses designs funcionam em [Testando e avaliando agentes](../quality/testing-and-evaluating-agents.md).

{{< quiz options="Reinicie todo o trabalho porque o trabalho repetido é sempre mais seguro | Retome a partir de pontos de verificação confirmados, reconcilie efeitos externos incertos e preserve os limites originais | Marque o trabalho como concluído porque alguns resultados foram salvos | Remova o limite de custo até que todos os itens tenham sucesso" answer="2" explanation="Pontos de verificação duráveis evitam repetição desnecessária, mas efeitos externos incertos ainda precisam de reconciliação ou proteção de idempotência. Uma reinicialização não concede novos gastos ou autoridade de ação." >}}
Um trabalho em segundo plano reinicia após uma interrupção. Qual abordagem de recuperação é mais confiável?
{{< /quiz >}}
