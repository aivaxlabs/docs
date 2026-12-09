---
{title: O que é Learn,linkTitle: O que é Aprender,description: "Uma orientação: para quem o Learn é destinado, como os módulos e percursos de aprendizagem estão organizados, o que significam os blocos visuais e como acompanhar o seu progresso.",weight: 10,duration: 8,objectives: [Reconheça para quem Learn foi escrito e o que ele não tenta ser.,"Navegue por módulos, unidades, percursos de aprendizagem, verificações de conhecimento e progresso.",Leia os blocos visuais que você encontrará em cada unidade.],sourceHash: 65084229e8d6d18e}
---

A seção Learn é parte da documentação do AIVAX que ensina conceitos em vez de funcionalidades do produto. Ela existe porque a maioria das pessoas que precisa tomar decisões sobre agentes de IA — fundadores, diretores, proprietários de produtos e desenvolvedores vindos de outras áreas — nunca teve motivo para estudar como os modelos de linguagem funcionam. A documentação de referência assume que você já sabe o que é um token; o Learn assume que não.

Essa premissa molda cada página. Os termos são definidos na primeira vez em que aparecem, os exemplos vêm de situações comerciais comuns, como balcões de suporte, equipes de vendas e ajuda interna, e nada exige que você abra um terminal ou leia código. Quando uma unidade mostra um pequeno trecho, é para tornar uma ideia concreta, não para ser copiada.

## Para quem é o Learn

{{< cards >}}
{{< card title="Empreendedores e diretores" icon="briefcase" >}}
Você decide onde os agentes criam valor, qual é seu custo e quais riscos são aceitáveis. O Learn oferece vocabulário e discernimento sem pedir que você escreva código.
{{< /card >}}
{{< card title="Desenvolvedores" icon="cpu" >}}
Você já constrói software e precisa do modelo mental por trás de prompts, ferramentas, recuperação de dados e avaliação para que seu primeiro agente não seja seu último.
{{< /card >}}
{{< card title="Pessoas curiosas" icon="lightbulb" >}}
Você continua ouvindo falar em *agente*, *RAG* e *janela de contexto* e quer o significado real, explicado uma vez, corretamente.
{{< /card >}}
{{< /cards >}}

Esses três públicos compartilham uma necessidade: um vocabulário comum. Um diretor que entende o que é uma janela de contexto pode fazer ao desenvolvedor uma pergunta precisa sobre custos; um desenvolvedor que entende por que um sistema de recuperação ainda pode produzir uma resposta errada pode explicar um risco a um diretor sem rodeios. O Learn foi escrito para que ambos possam ler a mesma unidade e sair com a mesma visão.

O Learn é deliberadamente neutro. As unidades descrevem como os agentes funcionam em geral; quando algo mapeia para uma funcionalidade que você pode usar hoje no AIVAX, a unidade faz link para a página correspondente na [Documentação](../../docs/overview.md). Você pode ler todas as unidades sem uma conta, e nada nas explicações depende de um fornecedor ou modelo específico.

## Como o conteúdo está organizado

{{< flow "Módulo | Unidade | Seção | Verificação de conhecimento" >}}

Um **módulo** é um tema, como *Agentes* ou *Segurança, ética e conformidade*. Cada módulo tem uma página de capa que lista suas **unidades** em uma ordem recomendada e mostra quanto dele você concluiu.

Uma **unidade** explica uma ideia do início ao fim. A maioria das unidades leva de oito a quinze minutos; as episódios do Learn com Pipi levam cerca de cinco. Toda unidade começa com os objetivos que você deve ser capaz de atingir ao final, desenvolve a ideia com blocos visuais e encerra com uma **verificação de conhecimento** e um botão para marcá-la como concluída. Dentro de uma unidade, as **seções** dividem a ideia em etapas às quais você pode voltar depois, por meio do índice mostrado em telas largas.

Você não precisa seguir os módulos em ordem. A página inicial propõe três percursos de aprendizado, e toda unidade faz link para as unidades das quais depende, então você pode começar onde sua dúvida estiver e seguir os links para trás quando algo for desconhecido.

## Os três percursos de aprendizado

Um **percurso de aprendizado** é uma sequência sugerida de módulos para um tipo específico de leitor. Os percursos se sobrepõem de propósito: o módulo Agentes, por exemplo, é a espinha dorsal tanto do percurso iniciante quanto do de desenvolvedor, porque as mesmas ideias são necessárias independentemente do papel que você desempenha.

{{< cards >}}
{{< card title="Iniciante" icon="graduation" >}}
Introdução; Agentes; Engenharia de prompt e contexto; Segurança, ética e conformidade. Comece aqui se nunca construiu nada com IA e quer entender o que é um agente, peça por peça.
{{< /card >}}
{{< card title="Desenvolvedor" icon="cpu" >}}
Agentes; Modelos e parâmetros; Ferramentas e integrações; Agentes avançados e fluxos de trabalho; Qualidade, avaliação e observabilidade; Produção e escala. Siga este se você vai projetar, conectar, testar e lançar agentes.
{{< /card >}}
{{< card title="Negócios" icon="briefcase" >}}
Introdução; Ensino de agentes; Qualidade, avaliação e observabilidade; Segurança, ética e conformidade; Guias práticos e estudos de caso. Siga este se você precisa decidir onde os agentes criam valor, qual é seu custo e quais riscos gerenciar.
{{< /card >}}
{{< /cards >}}

Os percursos são uma recomendação, não uma barreira. Nada está bloqueado, e o módulo Guias práticos é especialmente útil para todos: ele aplica as ideias dos outros módulos a cenários completos, como um agente de atendimento ao cliente ou um assistente de conhecimento interno.

## Os blocos visuais que você encontrará

{{< steps >}}
{{< step title="Animações passo a passo" >}}
Blocos como este percorrem um processo um passo de cada vez. Pressione **Reproduzir** para avançar automaticamente, use as setas ou clique em qualquer etapa.
{{< /step >}}
{{< step title="Linhas do tempo" >}}
Linhas do tempo mostram como uma ideia evoluiu, para que você entenda *por que* a abordagem atual existe e não apenas *o que* ela é.
{{< /step >}}
{{< step title="Gráficos e tabelas" >}}
Gráficos de barras, linhas e pizza comparam números; tabelas comparam opções. Os valores no Learn são ilustrativos, a menos que a unidade diga o contrário.
{{< /step >}}
{{< step title="Demonstrações interativas" >}}
Pequenas simulações permitem mover um controle deslizante ou digitar uma frase e ver o que muda. Elas rodam inteiramente no seu navegador e nunca chamam um modelo.
{{< /step >}}
{{< step title="Verificações de conhecimento" >}}
Uma pergunta no final de cada unidade. Não há pontuação; ela serve para confirmar que você consegue aplicar a ideia.
{{< /step >}}
{{< /steps >}}

Dois outros blocos aparecem frequentemente. Uma **comparação** coloca dois exemplos curtos lado a lado, geralmente uma versão fraca e uma melhor, para que você veja a diferença em vez de ler sobre ela. Um **fluxo** é a cadeia horizontal de caixas que você viu acima; ele mostra uma ordem ou um pipeline de relance.

As ideias nunca vivem apenas dentro de um bloco visual. Se você prefere ler, ou se usa um leitor de tela, os parágrafos ao redor carregam os mesmos fatos, e os blocos de etapa e linha do tempo podem ser lidos de cima para baixo sem pressionar nada. As demonstrações interativas são a exceção: elas existem para serem experimentadas, e sua legenda diz o que observar.

## Acompanhando seu progresso

O progresso é armazenado apenas no seu navegador. Se você trocar de dispositivo, começará do zero.

{{< compare >}}
{{< side title="Marcado automaticamente" tone="good" >}}
Quando você clica em **Próxima unidade** na parte inferior de uma página, a unidade atual é marcada como concluída.
{{< /side >}}
{{< side title="Marcado por você" tone="good" >}}
Clique em **Marcar como concluído** no final de uma unidade a qualquer momento. Clique novamente para desfazer.
{{< /side >}}
{{< /compare >}}

A barra lateral mostra um check ao lado de cada unidade concluída, e os cartões de módulo na página inicial mostram uma barra de progresso. Se seu navegador bloquear o armazenamento local, você ainda pode marcar unidades e ler todas as páginas; você simplesmente perde os checks ao sair da página.

## Como tirar o máximo proveito de uma unidade

Leia os objetivos primeiro. Eles dizem qual pergunta a unidade responde, e se você já consegue respondê-la, pule para frente. Experimente as demonstrações interativas em vez de apenas ler suas legendas; mover o controle deslizante por conta própria é o que transforma uma definição em intuição. Responda à verificação de conhecimento antes de revelar a explicação, mesmo quando a resposta parecer óbvia, porque a explicação muitas vezes adiciona a nuance que a pergunta foi projetada para destacar.

Quando uma unidade faz link para outra, siga o link apenas se o termo for desconhecido. Os links existem para permitir que você preencha lacunas sob demanda, não para mandá-lo em um desvio toda vez. E quando uma unidade faz link para a documentação do produto, trate isso como opcional: o conceito sustenta-se por si só, e a página da documentação está lá para o momento em que você quiser experimentar a ideia na prática.

## O que o Learn não é

O Learn não é uma referência de API, não é um curso com certificados e não é uma comparação de fornecedores. Ele evita benchmarks que ficam obsoletos em meses e evita afirmações sobre modelos específicos. Onde preços ou tamanhos aparecem, eles são arredondados, valores típicos escolhidos para tornar uma ideia concreta, e a unidade diz isso.

O Learn também não substitui o julgamento. As unidades explicam como os agentes se comportam e por quê, para que as decisões sobre onde usar um, quanto confiar nele e quando envolver uma pessoa permaneçam suas, tomadas com uma visão clara das compensações envolvidas.

{{< quiz options="Apenas empreendedores e diretores | Apenas desenvolvedores | Qualquer pessoa que precise entender agentes, independentemente da formação técnica" answer="3" explanation="O Learn não pressupõe formação em computação e mantém a escrita neutra para que leitores de negócios e técnicos compartilhem o mesmo vocabulário." >}}
Para quem o Learn foi escrito?
{{< /quiz >}}
