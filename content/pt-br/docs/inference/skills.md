---
{title: Habilidades,linkTitle: Habilidades,weight: 80,group: Inference,aliases: [/docs/pt-br/platform/skills.html,/docs/pt-br/features/skills.html,/docs/pt-br/inference/skills.html],sourceHash: 453fb5c77ff080b3}
---

# Habilidades

Habilidades (também conhecidas como capacidades) são instruções que seu agente carrega sob demanda para executar tarefas específicas melhor. Use-as para comportamentos especializados que apenas algumas conversas precisam, em vez de manter cada regra nas instruções do sistema.

O agente carrega uma habilidade apenas quando ela é relevante para a tarefa atual. Ele faz isso por meio da ferramenta `read_skill`, que adiciona as instruções da habilidade ao contexto da conversa.

Use [tags](/docs/pt-br/overview.md#organize-resources-with-tags) para encontrar habilidades por equipe ou tarefa na lista de habilidades.

## Como funcionam as habilidades?

Cada habilidade é identificada por um slug e uma breve descrição do que ela faz e quando usá-la. Sua conta pode ter muitas habilidades, e cada [AI Gateway](/docs/pt-br/inference/ai-gateways/concepts.md) habilita apenas o subconjunto de que precisa.

No momento da inferência, o fluxo é:

1. O AIVAX lista o slug e a descrição de cada habilidade habilitada no gateway nas instruções do sistema do modelo e adiciona a função `read_skill` ao contexto. As instruções completas não são incluídas neste ponto.
2. Quando uma tarefa corresponde a uma habilidade, o modelo chama `read_skill` com um array de slugs de habilidades.
3. A chamada retorna as instruções das habilidades correspondentes.

O modelo pode ativar mais de uma habilidade quando uma tarefa abrange vários domínios. Quando a tarefa ativa muda, ele pode chamar `read_skill` novamente com uma lista diferente.

Para isso funcionar, o modelo base escolhido deve suportar **chamadas de função** e **instruções do sistema**.

- Se o seu modelo não suporta chamadas de função, escolha um modelo com chamada de ferramenta nativa. O [interpretador de função](/docs/pt-br/inference/chat-completions/function-interpreter.md) está obsoleto.
- Se o seu modelo não suporta instruções do sistema, considere usar a flag `No system instructions`, que fornece instruções do sistema como uma mensagem do usuário.

Modelos maiores tendem a seguir instruções e chamadas de função com muita rigidez. Execute testes para confirmar que seu modelo carrega as habilidades corretas e alterna entre elas quando a tarefa muda.

## Estrutura e operação

Uma habilidade tem `slug`, `description`, `instructions` e `options`:

- `slug`: O identificador técnico usado pela conta. Deve ter 64 caracteres ou menos, usando letras, números, sublinhados, pontos ou hífens.
- `description`: O texto que ajuda o modelo a decidir quando carregar a habilidade. Explique o cenário de uso em vez de repetir o nome.
- `instructions`: O conteúdo completo inserido quando a habilidade é ativada.

Escreva a descrição como uma regra de roteamento. Uma descrição como “habilidade legal” é fraca porque não diz quando usá-la. Uma descrição melhor seria “use quando o usuário pedir análise, revisão ou explicação de cláusulas contratuais em linguagem simples”.

As instruções, por outro lado, devem ser operacionais: explique como responder, quais perguntas fazer quando faltarem dados, quais ferramentas podem ser úteis, quais limites devem ser respeitados e qual é o formato final esperado. O modelo lê a descrição para escolher a habilidade e lê as instruções para executar a tarefa.

`allowedToolsNames` associa ferramentas a uma habilidade, como `web_search`, `open_url`, `generate_image` ou `generate_web_page`. Quando o gateway oculta ferramentas sem uma habilidade, essas ferramentas ficam disponíveis depois que o modelo ativa a habilidade com `read_skill`.

Apenas as habilidades da chamada `read_skill` mais recente estão ativas. Use a lista geral de ferramentas sempre visíveis para ferramentas que devem permanecer disponíveis independentemente da habilidade ativa.

### Importar e exportar habilidades

Habilidades podem ser importadas e exportadas em JSONL. Este formato é útil para versionamento, migração de configurações entre contas, manter um conjunto de habilidades em um repositório ou revisar alterações antes de publicar. Cada linha deve representar uma habilidade com pelo menos `slug` e `instructions`; `description` e `options` podem complementar a configuração. Ao importar uma habilidade com um `slug` existente, o AIVAX atualiza a habilidade correspondente em vez de criar uma duplicata.

## Como escrever habilidades?

Habilidades eficazes têm uma descrição de roteamento clara e instruções específicas. Use as seguintes diretrizes.

### Estrutura da habilidade

Uma habilidade bem escrita deve conter:

1. **Slug claro e descritivo**: Use um slug curto que identifique imediatamente o propósito da habilidade, como `python_code_analysis`, `customer_support` ou `technical_translation`.

2. **Descrição concisa**: Forneça uma breve descrição (1–2 frases) que explique quando a habilidade deve ser ativada. Esta descrição é crucial porque o modelo a usa para decidir se deve carregar a habilidade.

3. **Instruções detalhadas**: As instruções reais devem incluir:
   - Objetivos claros da tarefa
   - Formato de resposta esperado
   - Regras específicas a seguir
   - Exemplos quando apropriado
   - Restrições ou limitações importantes

### Melhores práticas

- **Seja específico**: Evite instruções vagas. Em vez de “seja útil”, diga “forneça explicações passo a passo com exemplos de código”.
- **Use linguagem imperativa**: Comece as frases com verbos de ação (analise, explique, compare, liste).
- **Mantenha o escopo limitado**: Cada habilidade deve focar em uma área de conhecimento específica ou tipo de tarefa.
- **Teste iterativamente**: Refine suas habilidades com base em como o modelo responde na prática.
- **Evite redundância**: Não repita informações já presentes nas instruções base do sistema.

### Exemplo de habilidade

- Nome: Análise de Desempenho de Código
- Descrição: Use quando o usuário pedir análise de desempenho, otimização ou identificação de gargalos em código.
- Instruções:

```markdown
- Analise o código fornecido identificando possíveis gargalos de desempenho
- Considere a complexidade de tempo (Big O) e o uso de memória
- Sugira otimizações específicas com exemplos de código
- Explique o impacto de cada otimização proposta
- Priorize legibilidade e manutenibilidade junto com o desempenho
```

## Quando usar habilidades?

Habilidades são mais úteis quando o agente precisa de comportamento especializado apenas em algumas conversas.

### Cenários ideais

**1. Expertise específica de domínio**
- Terminologia técnica específica de um setor
- Conformidade com regulamentações ou padrões
- Metodologias específicas (Scrum, ITIL, SOC 2, etc.)

**2. Mudança de tom ou estilo**
- Atendimento formal vs. casual
- Comunicação técnica vs. simplificada
- Personas ou papéis diferentes

**3. Processos complexos e estruturados**
- Fluxos de trabalho em várias etapas
- Análises que seguem frameworks específicos
- Geração de documentos com formatos rigorosos

**4. Tarefas que exigem contexto extenso**
- Quando as instruções são longas demais para incluir sempre
- Conhecimento que é apenas ocasionalmente relevante
- Múltiplos conjuntos de regras mutuamente exclusivos

### Quando NÃO usar habilidades

- **Instruções permanentes**: Se as instruções devem estar sempre ativas, coloque-as nas instruções base do sistema.
- **Tarefas simples**: Para respostas diretas que não exigem contexto especial.
- **Conhecimento geral**: Informações que o modelo já conhece bem não precisam ser reforçadas por meio de habilidades.
- **Poucas ou muitas habilidades**: Procure ter de 3 a 10 habilidades. Menos que isso, considere usar instruções base. Mais que isso pode confundir o modelo.

### Comparação: Habilidades vs. Instruções do Sistema

| Aspecto | Habilidades | Instruções do Sistema |
|--------|--------|----------------------|
| Quando aplicar | Sob demanda, quando relevante | Sempre ativas |
| Tamanho ideal | Pode ser extenso | Deve ser conciso |
| Troca de contexto | Sim, pode alternar | Não, fixo |
| Uso de tokens | Econômico (apenas quando necessário) | Constante |
| Melhor para | Conhecimento especializado | Comportamento base do agente |

### Dicas de implementação

- **Comece pequeno**: Implemente 2–3 habilidades inicialmente e expanda conforme necessário.
- **Monitore o uso**: Verifique se o modelo está ativando as habilidades corretamente.
- **Evite sobreposição**: Habilidades com descrições semelhantes podem confundir o modelo.
- **Teste transições**: Garanta que o modelo alterna entre habilidades quando apropriado.

## Combine habilidades com RAG e pipelines

Use habilidades junto com [coleções](/docs/pt-br/rag/collections) quando a tarefa precisa de conhecimento pesquisável, e com [pipelines](/docs/pt-br/inference/chat-completions/processing-pipeline.md) quando precisa de política em tempo de evento ou reescrita de mensagens. Para contexto mais amplo, consulte o [Guia de Engenharia de Prompt](https://www.promptingguide.ai/), [Construindo agentes eficazes](https://www.anthropic.com/index/building-effective-agents) e a [Documentação do AI Gateway](/docs/pt-br/inference/ai-gateways/concepts.md).
