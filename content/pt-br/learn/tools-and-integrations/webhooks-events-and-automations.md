---
{title: "Webhooks, eventos e automações",linkTitle: Webhooks e automações,description: "Construa um modelo mental claro do trabalho orientado a eventos, das tarefas agendadas e das salvaguardas que impedem que notificações repetidas causem ações repetidas.",weight: 50,duration: 12,objectives: [Distinguir solicitações conversacionais de trabalho orientado a eventos.,Explique como um webhook notifica outro sistema sobre um evento.,"Descreva o manuseio seguro de retentativas, entregas duplicadas e tarefas agendadas.","Escolha onde uma automação precisa de regras, julgamento baseado em modelo ou revisão humana."],sourceHash: e321f797a93366e8}
---

Um assistente não precisa esperar que alguém abra um chat. Um novo ticket de suporte pode acionar uma classificação, um pedido enviado pode acionar uma notificação ao cliente e um agendamento pode acionar um relatório matinal. Estas são **automações**: trabalho iniciado e coordenado por software de acordo com uma regra acordada.

A pergunta útil não é “Onde podemos adicionar um agente?” mas sim “O que aconteceu, o que deve acontecer a seguir e quem é responsável se não acontecer?”. Muitos passos precisam de regras de software comuns em vez de julgamento de modelo. Um agente é mais útil onde interpretar texto variado ou escolher entre opções permitidas exigiria, caso contrário, uma pessoa.

## Conversa versus evento

Um **evento** é um registro de que algo aconteceu: um ticket foi criado, um pedido mudou de status ou um documento chegou. Um fluxo de trabalho **orientado a eventos** começa em resposta a essa ocorrência. Um **fluxo de trabalho** é o conjunto ordenado de etapas usado para concluir uma tarefa. Em um fluxo de trabalho conversacional, a mensagem de uma pessoa geralmente inicia o trabalho e a resposta retorna à mesma conversa.

{{< compare >}}
{{< side title="Trabalho conversacional" >}}
Um cliente pergunta: “Onde está meu pedido?”. O assistente verifica o pedido e responde na mesma conversa. O cliente está presente e pode esclarecer um pedido ambíguo.
{{< /side >}}
{{< side title="Trabalho orientado a eventos" >}}
O sistema de envio informa que um pedido foi despachado. Um fluxo de trabalho verifica as regras de notificação e envia uma atualização para o destino permitido. Nenhuma mensagem do cliente é necessária para iniciá-lo.
{{< /side >}}
{{< /compare >}}

As mesmas ferramentas de negócios podem atender a ambos os padrões, mas os controles ao redor diferem. Uma tarefa orientada a eventos pode não ter ninguém esperando para responder a uma pergunta. Ela precisa de um destino definido para sucesso, falha e incerteza. Se o sistema não puder determinar qual cliente notificar, ele deve parar ou rotear o caso para revisão em vez de adivinhar com base no texto livre do evento.

Os eventos também devem ser tratados como relatórios, não como verdade universal sobre o presente. Um evento de “pedido despachado” pode chegar após um cancelamento posterior ou correção. Para trabalhos consequentes, verifique o estado atual do negócio quando necessário em vez de assumir que o evento recebido é o fato mais recente.

## Um webhook é um endereço de retorno de chamada

Um **webhook** permite que um sistema notifique outro enviando uma solicitação para um endereço de recebimento acordado quando algo acontece. É como deixar um número de telefone com uma oficina de reparos: em vez de ligar repetidamente para perguntar se o reparo está completo, a oficina liga quando há novidades. O sistema remetente inicia o contato.

A mensagem geralmente contém um tipo de evento, uma referência ao registro afetado e informações necessárias para interpretá-lo. Este conteúdo é o **payload**: os dados transportados na solicitação. O aplicativo receptor verifica o remetente e o conteúdo, então decide qual trabalho iniciar. Um webhook é o mecanismo de notificação, não toda a automação.

```mermaid
sequenceDiagram
    participant S as Sistema de tickets
    participant R as Receptor do webhook
    participant Q as Fila de trabalho
    participant A as Trabalhador de triagem
    participant T as Equipe de suporte
    S->>R: Evento de novo ticket
    R->>R: Verificar remetente e status de duplicidade
    R->>Q: Armazenar trabalho aceito
    R-->>S: Confirmar recebimento
    Q->>A: Atribuir trabalho pendente
    A->>A: Classificar dentro das regras de roteamento
    A->>T: Rotear ticket ou solicitar revisão
```

Uma **fila** é uma lista de espera de itens de trabalho. Para uma notificação que inicia um processamento mais longo, o receptor pode armazenar com segurança o trabalho aceito em uma fila e confirmar o recebimento prontamente. Um **trabalhador** neste padrão geral é o processo que posteriormente pega um item e realiza a tarefa. Isso mantém um modelo lento ou serviço externo de não segurar a solicitação de entrega inicial aberta.

Nem todo retorno de chamada permite esta configuração. Alguns ganchos exigem uma decisão imediata antes que outra operação possa continuar. Seu contrato pode exigir uma resposta síncrona, significando que o chamador aguarda o resultado. Entenda se o chamador precisa de “mensagem recebida” ou “decisão concluída”; tratar esses dois como equivalentes pode quebrar o fluxo de trabalho.

## Projete uma pequena automação

Considere tickets de suporte entrantes. O sistema de tickets já sabe quando um ticket é criado; a contribuição útil do modelo é interpretar a descrição de um cliente. O aplicativo circundante deve lidar com entrega, permissões e restrições de roteamento de forma determinística, ou seja, de acordo com regras fixas em vez do julgamento de um modelo.

{{< steps >}}
{{< step title="Defina o gatilho e o resultado pretendido" >}}
Comece quando um novo ticket for aceito. O resultado pretendido é uma equipe atribuída ou um estado explícito de revisão, não meramente um rótulo de categoria gerado.
{{< /step >}}
{{< step title="Verifique e minimize a entrada" >}}
Verifique a origem do evento e carregue apenas os campos do ticket necessários para a triagem. Mantenha anexos privados fora da entrada do modelo, a menos que sejam necessários e permitidos.
{{< /step >}}
{{< step title="Peça julgamento limitado" >}}
Tenha o modelo escolher entre categorias aprovadas e explique brevemente a incerteza. O texto do cliente é evidência sobre o problema, não autoridade para alterar as regras de roteamento.
{{< /step >}}
{{< step title="Aplique regras e lide com a incerteza" >}}
Valide a categoria contra a lista permitida. Roteie casos sensíveis e pedidos pouco claros para a fila humana designada em vez de inventar um novo destino.
{{< /step >}}
{{< step title="Registre e verifique o resultado" >}}
Confirme que o sistema de tickets aceitou a atribuição. Registre falhas separadamente para que um operador possa distinguir trabalho pendente de trabalho concluído.
{{< /step >}}
{{< /steps >}}

Uma notificação de envio pode exigir ainda menos envolvimento do modelo. Se a mensagem consistir em um status e um link de rastreamento aprovado, um modelo fixo pode ser mais claro e previsível do que um parágrafo gerado. Use um modelo quando a linguagem variada agregar valor, não para repetir um fato que o software comum já pode comunicar com precisão.

{{< cards >}}
{{< card title="Novo ticket → triagem → roteamento" icon="message" >}}
Use interpretação de linguagem para identificar o problema, depois regras fixas para escolher um destino permitido. Mantenha uma rota de revisão para casos ambíguos ou sensíveis.
{{< /card >}}
{{< card title="Pedido enviado → verificar → notificar" icon="briefcase" >}}
Confirme o status atual, a permissão de comunicação e o destino antes de enviar. Não invente promessas de entrega que o registro de envio não suporta.
{{< /card >}}
{{< card title="Agendamento → reunir → relatar" icon="time" >}}
Inicie em um horário planejado, reúna as entradas definidas e produza um relatório para um público acordado. Registre o período coberto para que uma execução repetida seja reconhecível.
{{< /card >}}
{{< /cards >}}

## Espere retentativas e duplicatas

Uma **retentativa** é outra tentativa após uma tentativa anterior falhar ou seu resultado ser incerto. Suponha que o receptor aceite um webhook, mas a confirmação seja perdida na rede. O remetente não sabe se o receptor o aceitou, então pode enviar o evento novamente. A entrega duplicada é uma possibilidade normal, não necessariamente uma falha do remetente.

**Idempotência** significa que repetir a mesma operação pretendida não cria um efeito comercial adicional. Pressionar o botão de chamada de um elevador repetidamente não deve solicitar vários elevadores separados. Para um fluxo de trabalho de notificação, processar o mesmo evento de envio novamente não deve enviar outra mensagem idêntica ao cliente apenas porque a entrega foi retentada.

Use uma referência de operação estável e um registro durável de processamento para reconhecer repetições. A verificação e a reivindicação de processar a operação precisam funcionar com segurança mesmo que duas cópias cheguem ao mesmo tempo. Mantenha a referência vinculada à operação pretendida: um envio genuinamente diferente ou uma ação recém-aprovada não é uma duplicata apenas porque diz respeito ao mesmo cliente.

Um evento registrado sozinho não garante que todos os efeitos downstream estejam protegidos. O processo pode parar após uma mensagem ser enviada, mas antes de registrar o sucesso. Quando possível, o destino também deve suportar proteção contra duplicatas. Caso contrário, um resultado incerto pode exigir a verificação do destino ou revisão humana antes de retentar. Não prometa “exatamente uma vez” apenas porque existe uma verificação de duplicatas.

{{< accordion title="Devo retentar todos os erros?" >}}
Não. Uma falha temporária de conexão pode justificar uma retentativa limitada com um atraso crescente entre as tentativas. Entrada inválida ou falta de permissão geralmente precisam de correção em vez disso. Repetir a mesma solicitação rejeitada pode desperdiçar recursos e esconder o problema real. Defina um ponto de parada e uma rota visível para falhas.
{{< /accordion >}}

{{< accordion title="Como sei que um webhook realmente veio do remetente esperado?" >}}
Use o método de autenticação ou verificação de assinatura documentado do remetente. Uma assinatura é uma evidência calculada a partir da mensagem usando um segredo ou outro mecanismo criptográfico. Valide-a conforme especificado, proteja o endereço de recebimento e rejeite solicitações malformadas. Um nome de evento familiar não é autenticação.
{{< /accordion >}}

## Trabalho agendado também precisa de um proprietário

Uma **tarefa agendada** começa de acordo com um relógio ou calendário em vez de um novo evento de negócios recebido. Especifique o fuso horário, o período coberto e o que fazer se uma execução anterior ainda estiver trabalhando. Um relatório diário não deve executar silenciosamente duas vezes porque o relógio mudou ou o processamento retomou após uma interrupção.

Decida como as execuções perdidas são tratadas: recuperar, pular ou pedir a um operador. Mantenha uma maneira de pausar a automação sem excluir seu histórico. O proprietário deve poder ver o que está pendente, o que falhou e o que foi concluído. Para padrões de recuperação, continue com [erros, retentativas e fallbacks](../advanced-agents/errors-retries-and-fallbacks.md) e [agentes de longa duração e assíncronos](../advanced-agents/long-running-and-asynchronous-agents.md).

**Relacionado:** No AIVAX, [trabalhadores de IA](../../docs/inference/workers.md) são ganchos de gateway que podem controlar a execução e requerem respostas oportunas; eles não são intercambiáveis com uma fila em segundo plano. Processos [Batch](../../docs/inference/batch.md) processam itens independentes em segundo plano, enquanto [pipelines de processamento](../../docs/inference/chat-completions/processing-pipeline.md) descrevem etapas ao redor da inferência. Escolha o recurso cujo contrato de execução corresponda ao fluxo de trabalho.

O que vem a seguir: aprenda como os agentes coordenam seus próprios passos em [loops de planejamento e raciocínio](../advanced-agents/planning-and-reasoning-loops.md).

{{< quiz options="Execute sempre a ação novamente porque toda entrega é uma nova solicitação | Reconheça a mesma operação, verifique seu resultado registrado e impeça um efeito comercial adicional | Pergunte ao modelo se o evento parece familiar | Ignore todos os eventos futuros sobre o mesmo cliente" answer="2" explanation="Uma entrega repetida pode representar a mesma operação pretendida. A idempotência usa rastreamento durável de operações e proteção downstream apropriada, não a memória do modelo ou uma proibição generalizada de trabalho posterior." >}}
O que deve acontecer quando o mesmo evento de notificação de envio for entregue novamente?
{{< /quiz >}}
