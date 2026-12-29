Source: https://docs.aivax.net/pt-br/docs/inference/agentic-tests.html

# Testes Agênticos

Testes Agênticos avaliam como um AI Gateway se comporta ao longo de uma conversa completa e orientada a objetivos, em vez de avaliar uma única resposta isolada. Em cada turno, a AIVAX:

1. simula a próxima mensagem do usuário;
2. a envia para o gateway selecionado;
3. pergunta a um juiz independente se a conversa alcançou seu objetivo, permanece recuperável ou se afastou persistentemente do resultado esperado.

Você pode executar testes de duas maneiras: como [testes persistentes no painel](#persistent-tests-in-the-dashboard), com histórico, agendamentos e notificações, ou como avaliações efêmeras por meio de [execução direta via API](#direct-api-execution).

Use Testes Agênticos para criar verificações de regressão repetíveis para suporte, vendas, integração (onboarding), uso de ferramentas, RAG e outros fluxos de agentes com múltiplos turnos. Como um teste é executado por meio do AI Gateway configurado, ele exercita juntos o modelo, as instruções, as ferramentas, as habilidades, o conhecimento e as configurações de inferência do gateway.

## Testes persistentes no painel

Abra **Testes Agênticos** no painel da AIVAX para criar e gerenciar casos de teste reutilizáveis. Um teste armazena:

- o AI Gateway em teste;
- um objetivo que descreve o resultado conversacional esperado e é compartilhado com o usuário simulado e o juiz;
- critérios de validação opcionais usados apenas pelo juiz;
- mensagens iniciais opcionais, recursos externos e um identificador de usuário externo;
- amostragem do usuário simulado, limites de turnos, comportamento de saída e limiares de avaliação;
- um agendamento recorrente opcional;
- configurações de notificação de falha e recuperação.

A definição do teste é reutilizável. Cada execução cria uma execução separada, portanto alterar um teste posteriormente não substitui o histórico já coletado das execuções anteriores.

### Crie um teste útil

Escreva o objetivo a partir da perspectiva do usuário simulado: descreva quem ele é, o que deseja e como deve progredir na conversa. Não o escreva como instruções para o assistente. O objetivo é compartilhado tanto com o usuário simulado, que o persegue, quanto com o juiz, que o avalia. Por exemplo:

> Você está escolhendo um plano para sua equipe. Explique o tamanho e as necessidades da sua equipe quando perguntarem, pergunte qual plano se encaixa e continue até entender a recomendação e como se cadastrar.

Use **Critérios de validação** para requisitos opcionais que devem afetar apenas a avaliação do juiz, e não o comportamento do usuário simulado. Por exemplo:

> A recomendação deve mencionar o plano selecionado e conectá-lo ao tamanho da equipe informado. A resposta final deve incluir uma etapa direta de cadastro.

Manter esses critérios separados evita que o usuário simulado direcione artificialmente a conversa para as verificações que o juiz aplicará.

Use **Mensagens iniciais** quando o cenário exigir um contexto estabelecido, como uma objeção do cliente, uma resposta anterior do assistente ou um ponto específico em um fluxo existente.

Use `external_user_id` quando o comportamento do gateway depender de uma identidade da sua própria aplicação. O valor é encaminhado para a inferência do gateway em cada execução desse teste.

Use `resources` para fornecer contexto fora da conversa inicial. A `visibility` de cada recurso controla se ele vai para o usuário simulado e o juiz, para o gateway ou para ambos. Forneça objetos com um `type` e um valor `data` não vazio; o número máximo de recursos por teste está listado em [Preços e limites](#pricing-and-limits). `Text` usa `data` como contexto literal; `RemoteResource` recupera o conteúdo da URL em `data`. Por exemplo:

```json
{
  "resources": [
    {
      "type": "Text",
      "data": "The customer has a 14-day refund window."
    },
    {
      "type": "RemoteResource",
      "data": "https://example.com/refund-policy"
    }
  ]
}
```

Tenha em mente como os recursos são usados:

- `visibility` decide quem recebe um recurso: `Internal` (o padrão) mostra-o apenas ao usuário simulado e ao juiz, `Gateway` mostra-o apenas ao gateway em teste e `Both` mostra-o a todos os três. Um recurso `Internal` não é enviado ao gateway e não adiciona conhecimento a ele. Um recurso `Gateway` ou `Both` fornece contexto extra ao gateway durante o teste, portanto use-o apenas para material que sua aplicação também fornece em tempo de execução, como o estado atual da conta. Se o assistente precisar recuperar o mesmo material em produção, disponibilize-o por meio do conhecimento ou das ferramentas do próprio gateway.
- O usuário simulado ainda pode revelar informações do recurso naturalmente em suas mensagens, portanto não trate recursos como critérios ocultos apenas para o juiz. Use **Critérios de validação** para isso.

O conteúdo remoto pode mudar entre execuções de teste e contribui para o uso. Use apenas URLs confiáveis e publicamente acessíveis cujo conteúdo seja apropriado para o teste.

Um teste focado geralmente fornece resultados mais acionáveis do que um cenário amplo. Separe objetivos não relacionados em testes diferentes para que uma falha identifique o comportamento que regrediu.

Siga [avaliação em múltiplos turnos para agentes de LLM com usuário simulado e juiz](https://aivax.net/blog/introducing-agentic-tests/) para definir objetivos observáveis, executar uma conversa simulada e inspecionar a recuperação, incluindo como um objetivo que vaza a resposta pode terminar em perda. Migrando testes do OpenAI Evals antes que ele seja encerrado? Consulte [alternativas ao OpenAI Evals e para onde vão os testes de agentes em múltiplos turnos](https://aivax.net/blog/openai-evals-shutdown-multi-turn-agent-tests/).

### Hooks de validação

Hooks de validação permitem que seu próprio serviço observe uma execução persistida e a interrompa quando uma verificação falhar, por exemplo, para inspecionar a conversa após cada resposta do gateway. Configure o array `hooks` ao criar ou atualizar um teste:

```json
{
  "hooks": [
    {
      "event": "before-test",
      "url": "https://validator.example/hooks/agentic-tests"
    },
    {
      "event": "after-test",
      "url": "https://validator.example/hooks/agentic-tests"
    },
    {
      "event": "before-inference",
      "url": "https://validator.example/hooks/gateway"
    },
    {
      "event": "after-inference",
      "url": "https://validator.example/hooks/gateway"
    },
    {
      "event": "context-changed",
      "url": "https://validator.example/hooks/agentic-tests"
    }
  ]
}
```

Os eventos suportados são:

| Evento | Quando é enviado | Dados do evento |
|---|---|---|
| `before-test` | Antes do primeiro turno simulado. | `gateway`, `goal` e `metadata`. |
| `after-test` | Depois que o teste alcança um resultado terminal normal e antes que o evento final seja emitido. | O resultado final, motivo, estado, número do turno, pontuação, delta da conversa e sequência de perdas. |
| `before-inference` | Uma vez antes da inferência principal do gateway de cada turno. | `turn_number` e o array atual de `messages`. |
| `after-inference` | Uma vez após a inferência principal do gateway de cada turno. | `turn_number` e o array atual de `messages`. |
| `context-changed` | Uma vez por turno após a conclusão da resposta do gateway. | `turn_number` e o array atual de `messages`. |

`before-inference` e `after-inference` estão disponíveis apenas quando o teste tem como alvo um AI Gateway. Hooks são suportados para testes persistidos no painel e execuções agendadas; o endpoint direto de validação SSE não aceita `hooks`.

Cada hook recebe um envelope JSON compatível com worker:

```json
{
  "testId": "<AGENTIC_TEST_ID>",
  "runId": "<AGENTIC_TEST_RUN_ID>",
  "gatewayId": "<GATEWAY_ID>",
  "moment": "2026-08-16T03:00:00Z",
  "event": {
    "name": "before-inference",
    "data": {
      "turn_number": 1,
      "messages": []
    }
  }
}
```

A URL do hook deve ser uma URL pública HTTP ou HTTPS sem credenciais embutidas. Quando a conta possui uma chave de hook, a AIVAX também envia `X-Request-Nonce`; valide-a antes de confiar no payload. As solicitações de hook usam `POST` com `Content-Type: application/json`.

As respostas de hook seguem a convenção de [worker](https://docs.aivax.net/pt-br/docs/inference/workers.md):

- Qualquer resposta `2xx` continua a execução.
- Uma resposta não-`2xx` ou uma falha na solicitação HTTP interrompe a execução imediatamente.
- O corpo da resposta não seleciona outra ação.

Uma execução interrompida é armazenada como `failed` e emite um resultado terminal com `reason: "validation_hook_interrupted"`. O array `result.hooks` da execução registra uma entrada de auditoria para cada chamada de hook, com o evento, a URL, o timestamp, o status ou erro e se a execução continuou.

### Execute e inspecione um teste

Selecione **Executar teste** para enfileirar uma execução. As execuções podem estar `pending`, `running`, `succeeded`, `failed` ou `cancelled`. Tanto a taxa de novas execuções quanto a concorrência no nível da conta dependem do plano atual. Consulte [Preços e limites](#pricing-and-limits) para valores atuais.

Execuções manuais, execuções agendadas e avaliações diretas via API compartilham uma cota de novas execuções entre as chaves de API da conta. Cada execução conta uma vez, quando é enfileirada; turnos de conversa não consomem unidades adicionais de execução. Uma solicitação de execução manual acima da cota retorna HTTP 429 sem criar uma execução; aguarde a janela de limite de taxa ser liberada antes de tentar novamente.

Uma execução pode falhar se o saldo estiver esgotado ou se a inferência não puder continuar. Você pode cancelar uma execução pendente ou em andamento a partir do painel.

O inspetor de execução retém:

- mensagens do usuário simulado, do assistente e do juiz em ordem cronológica;
- um timestamp para cada mensagem;
- uso de tokens de prompt, prompt em cache e conclusão por mensagem;
- cada opinião do juiz, incluindo seu raciocínio, pontuação, estado e valores de trajetória;
- o resultado final da avaliação, informações de falha e o custo total cobrado pela execução.

Use as opiniões do juiz para identificar o turno em que a conversa melhorou, ficou em risco, teve sucesso ou entrou em perda persistente. O detalhe da execução também pode ser exportado como JSON para revisão offline.

### Agende testes recorrentes

Um teste pode ser executado automaticamente a partir de uma expressão cron padrão de cinco campos. Por exemplo, `*/15 * * * *` é executado a cada 15 minutos.

Execuções agendadas usam a mesma cota de novas execuções que execuções manuais e avaliações diretas. Se a cota estiver esgotada quando um teste estiver programado, nenhuma execução é criada.

Enquanto a conta estiver suspensa, a AIVAX não cria uma execução agendada quando um teste se torna devido, e uma execução que já está pendente não inicia. Após o término da suspensão, uma execução agendada em atraso pode ser criada e execuções pendentes podem iniciar.

Desative o agendamento quando quiser preservar a definição do teste sem criar novas execuções agendadas. Execuções manuais permanecem disponíveis a partir da página do teste.

### Notificações de falha e recuperação

Ative notificações de falha quando falhas repetidas de execução devem alertar o proprietário da conta. **Limiar de notificação** controla quantas execuções consecutivas no estado `failed` são necessárias antes que a AIVAX envie um alerta. O padrão é `1`.

Essas notificações acompanham erros de execução, não falhas comportamentais de teste. Uma execução no estado `succeeded` foi concluída sem erro de execução, mas seu resultado comportamental ainda pode ser `loss` ou `incomplete`. Esses resultados não contam para o limiar de notificação de falha.

Quando a **notificação de recuperação** está ativada, a AIVAX também notifica a conta após uma execução ser concluída com sucesso após falhas de execução consecutivas suficientes para atingir o limiar configurado. Uma execução concluída com sucesso redefine o contador de falhas consecutivas, mesmo que seu resultado comportamental seja `loss` ou `incomplete`. Portanto, recuperação significa que a execução se recuperou, não que o assistente passou nas verificações comportamentais.

### Retenção

Execuções com sucesso e com falha são retidas por um mês. Execuções canceladas são retidas por um dia. Exporte qualquer resultado que precise permanecer disponível além desses períodos.

## Configurações de avaliação

Essas configurações controlam a conversa simulada e o juiz. Testes persistentes as utilizam; a [execução direta via API](#direct-api-execution) aceita as mesmas configurações principais, mas não `hooks`.

| Configuração | Padrão | Valores aceitos | Descrição |
| --- | --- | --- | --- |
| `validation_criteria` | `null` | String, parte de mensagem ou lista de partes de mensagem | Requisitos opcionais fornecidos apenas ao juiz. Eles não orientam o usuário simulado nem o gateway em teste. |
| `resources` | `[]` | Objetos `{ "type", "data", "visibility" }` | Contexto adicional. `visibility` seleciona os destinatários: `Internal` (padrão) para o usuário simulado e o juiz, `Gateway` apenas para o gateway em teste ou `Both`. Use `Text` para `data` literal ou `RemoteResource` para conteúdo recuperado da URL em `data`. |
| `hooks` | `[]` | Objetos `{ "event", "url" }` | Callbacks externos para execuções persistidas. Eventos suportados são `before-test`, `after-test`, `before-inference`, `after-inference` e `context-changed`; `before-inference` e `after-inference` exigem um AI Gateway. |
| `profile` | `medium` | `low`, `medium`, `high`, `fast` | Seleciona o nível de capacidade e preço usado pelo usuário simulado e pelo juiz. `fast` é um perfil opcional, apenas texto: o usuário simulado corresponde a `low`, enquanto o juiz usa `@langchain/raven-1` e retorna um resumo numérico conciso de `goal_reached`, `trajectory` e `irrecoverable` em `reasoning`, não uma explicação em texto livre. Ele preserva o mesmo contrato de pontuação e resultado. Use outro perfil quando o juiz precisar interpretar conteúdo não textual. Esta configuração não substitui o modelo configurado no gateway em teste. |
| `max_turns` | `10` | `2`–`64` | Número máximo de turnos do usuário simulado antes do término da execução. |
| `minimum_turns` | `1` | `1`–`63`, menor que `max_turns` | Primeiro turno em que o usuário simulado pode receber a opção de encerrar a conversa. |
| `allow_user_exit` | `true` | Booleano | Quando ativado, o prompt do usuário simulado expõe o token de saída da conversa a partir de `minimum_turns`. Quando desativado, essa opção é omitida de todos os prompts do usuário simulado. |
| `judge_start_turn` | `1` | `1`–`63`, menor que `max_turns` | Primeiro turno avaliado pelo juiz. O turno final é sempre avaliado. |
| `loss_threshold` | `0.2` | `0.01`–`0.99` | Limite usado para identificar uma trajetória persistentemente sem sucesso. |
| `base_threshold` | `0.9` | `0.01`–`0.99` | Pontuação a partir da qual o objetivo é considerado alcançado. Deve ser maior que `loss_threshold`, com mais de `0.1` entre eles. |
| `user_sampling.top_k` | `0.4` | `0`–`2` | Controla quantas características de comunicação amostradas orientam o usuário simulado. Valores maiores aumentam a variação. |
| `user_sampling.max_decay` | `0.02` | `0`–`1` | Controla como as características amostradas do usuário podem mudar entre turnos. |

Orientação de ajuste:

- **`max_turns`**: reduza-o para verificações de regressão rápidas e limitadas; aumente-o para fluxos que naturalmente exigem descoberta ou várias chamadas de ferramenta.
- **`minimum_turns` e `judge_start_turn`**: cada um deve ser menor que `max_turns`; caso contrário, são independentes. `minimum_turns` controla apenas quando o usuário simulado vê sua opção de saída e não atrasa as decisões do juiz.
- **`judge_start_turn`**: atrase-o quando um esclarecimento inicial for esperado e pontuações intermediárias não forem úteis.
- **`allow_user_exit`**: desative-o quando apenas o juiz ou o orçamento de turnos deve encerrar o teste.
- **`loss_threshold` e `base_threshold`**: mantenha uma ampla diferença entre eles, a menos que a política tenha sido calibrada com conversas representativas.

## Preços e limites

Consulte [Preços de Testes Agênticos](https://docs.aivax.net/pt-br/docs/pricing/product-pricing.md#agentic-tests) e [Limites de configuração de Testes Agênticos](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#agentic-test-configuration). Execuções agendadas devem usar uma expressão cron que atenda ao intervalo mínimo listado lá.

Novas execuções por minuto e execuções simultâneas por conta dependem do plano; consulte [Limites de Batch e Testes Agênticos](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#batch-and-agentic-tests). Ambos são compartilhados entre as chaves de API da conta. Execuções manuais e avaliações diretas acima da cota de novas execuções retornam `429 Too Many Requests`; use novas tentativas limitadas com backoff.

## Execução direta via API

Use o endpoint de avaliação direta quando uma aplicação precisar executar um teste efêmero e consumir seus eventos imediatamente como um fluxo Server-Sent Events (SSE). Uma execução direta **não** cria um caso de teste persistente nem uma execução no painel.

Autentique-se com uma chave de API privada da AIVAX, envie `Accept: text/event-stream` e mantenha a chave em um backend confiável. Não exponha uma chave privada em código de navegador ou em um pacote de aplicação distribuído.

Cada avaliação direta consome uma unidade da mesma cota de novas execuções que execuções persistidas. Se a cota for excedida, a solicitação retorna HTTP 429 antes da abertura do fluxo SSE, portanto verifique o status HTTP antes de processar eventos. Consulte [Preços e limites](#pricing-and-limits).

[API endpoint reference](https://inference.aivax.net/apidocs?embed=iframe&embed-endpoint=Evaluate%20Agentic%20Test)

A solicitação aceita as mesmas [configurações de avaliação](#evaluation-settings) principais de um teste persistente, exceto `hooks`. Os campos principais são:

- `model`: o slug do AI Gateway.
- `goal`: o resultado desejado, compartilhado com o usuário simulado e o juiz.
- `validation_criteria`: requisitos opcionais apenas para o juiz.
- `minimum_turns` e `allow_user_exit`: quando o usuário simulado vê sua opção de saída.
- `judge_start_turn`: quando a avaliação do juiz começa.
- `start`: mensagens iniciais opcionais.
- `resources`: contexto adicional `Text` ou `RemoteResource`.
- `external_user_id`: uma identidade encaminhada para a inferência do gateway.

### Eventos do fluxo

Cada mensagem Server-Sent Events contém este envelope:

```json
{
  "timestamp": 1786329000000,
  "event": {
    "type": "chat.start",
    "data": {
      "turn_number": 1,
      "max_remaining_turns": 10
    }
  }
}
```

Roteie mensagens por `event.type` e concatene os trechos de conteúdo transmitidos em ordem. Os exemplos abaixo mostram o objeto `event` dentro do envelope SSE. Marcadores de ciclo de vida (`start_generation`, `end_generation`, `turn_analysis_start`, `turn_analysis_end`) carregam um objeto vazio (`data: {}`); trechos de raciocínio compartilham o formato `{ "reasoning_content": "..." }`. Apenas eventos que carregam conteúdo são mostrados por completo.

- **`chat.start`** — Inicia um turno e informa seu número e o orçamento restante de turnos.

  ```json
  {
    "type": "chat.start",
    "data": {
      "turn_number": 1,
      "max_remaining_turns": 10
    }
  }
  ```

- **`chat.user_message.start_generation`** — Marca o início da geração da mensagem do usuário simulado (`data: {}`).

- **`chat.user_message.reasoning`** — Transmite um trecho de raciocínio exposto pelo modelo do usuário simulado. Use apenas para depuração.

- **`chat.user_message.content`** — Transmite um trecho de conteúdo da mensagem do usuário simulado. Concatene trechos consecutivos na ordem de chegada.

  ```json
  {
    "type": "chat.user_message.content",
    "data": {
      "content": "Can you explain the refund policy?"
    }
  }
  ```

- **`chat.user_message.end_generation`** — Marca o fim da geração da mensagem do usuário simulado (`data: {}`).

- **`chat.user_message.end_conversation`** — Informa uma saída permitida do usuário simulado após `minimum_turns`. Este evento não é emitido quando `allow_user_exit` está desativado.

  ```json
  {
    "type": "chat.user_message.end_conversation",
    "data": {
      "reason": "simulated_user_ended_conversation"
    }
  }
  ```

- **`chat.assistant_message.start_generation`** — Marca o início da resposta do gateway selecionado (`data: {}`).

- **`chat.assistant_message.reasoning`** — Transmite um trecho de raciocínio exposto pelo modelo do gateway (mesmo formato `reasoning_content`).

- **`chat.assistant_message.refusal`** — Informa uma recusa retornada pelo modelo do gateway.

- **`chat.assistant_message.tool_call`** — Informa uma chamada de ferramenta do assistente, incluindo seu ID, nome e argumentos.

- **`chat.assistant_message.tool_result`** — Informa um resultado de ferramenta, incluindo o ID da chamada associado, nome e conteúdo.

- **`chat.assistant_message.content`** — Transmite um trecho de conteúdo da resposta do assistente. Concatene trechos consecutivos na ordem de chegada.

  ```json
  {
    "type": "chat.assistant_message.content",
    "data": {
      "content": "Refunds are available within 30 days."
    }
  }
  ```

- **`chat.assistant_message.end_generation`** — Marca o fim da resposta do gateway selecionado (`data: {}`).

- **`chat.judge.turn_analysis_start`** — Marca o início de uma avaliação contra o objetivo e quaisquer critérios de validação apenas para o juiz (`data: {}`).

- **`chat.judge.turn_analysis_result_ready`** — Retorna o raciocínio do juiz, a pontuação normalizada, o estado atual, as medidas de trajetória e a decisão de continuação. `score` varia de `0.001` a `0.999`; `pass` é falso apenas após o estabelecimento de uma perda persistente.

  ```json
  {
    "type": "chat.judge.turn_analysis_result_ready",
    "data": {
      "result": {
        "reasoning": "The response satisfied the requested outcome and validation criteria.",
        "score": 0.92,
        "pass": true,
        "should_continue": false,
        "state": "success",
        "turn_delta": 0.84,
        "conversation_delta": 1.0,
        "loss_streak": 0,
        "required_loss_streak": 2
      }
    }
  }
  ```

- **`chat.judge.turn_analysis_end`** — Marca o fim da avaliação do turno atual (`data: {}`).

- **`usage_updated`** — Informa o uso de tokens de prompt, prompt em cache e conclusão. `role` é `user`, `assistant` ou `judge`, dependendo da inferência que produziu o uso.

  ```json
  {
    "type": "usage_updated",
    "data": {
      "role": "judge",
      "usage": {
        "prompt_tokens": 1240,
        "cached_prompt_tokens": 320,
        "completion_tokens": 180
      }
    }
  }
  ```

- **`unhandled_error`** — Informa um erro de inferência, seu escopo e se a operação será repetida. `scope` é `user_inference`, `gateway_inference` ou `judge_analysis`.

  ```json
  {
    "type": "unhandled_error",
    "data": {
      "error": "The inference provider is temporarily unavailable.",
      "scope": "gateway_inference",
      "will_retry": true
    }
  }
  ```

- **`chat.validation.end`** — Informa o resultado final e encerra a avaliação. `score` é incluído quando o resultado final segue uma avaliação do juiz, mas pode estar ausente quando o orçamento de turnos é esgotado.

  ```json
  {
    "type": "chat.validation.end",
    "data": {
      "outcome": "success",
      "reason": "baseline_reached",
      "state": "success",
      "turn_number": 3,
      "score": 0.92,
      "conversation_delta": 1.0,
      "loss_streak": 0
    }
  }
  ```

### Estados e resultados do juiz

O estado do juiz pode ser `active`, `at_risk`, `success` ou `loss`. Um turno fraco não reprova imediatamente uma conversa recuperável: a pontuação baixa e a trajetória cumulativa devem permanecer em ou abaixo do limiar de perda configurado pelas avaliações consecutivas exigidas.

Os resultados finais são:

| Resultado | Significado |
| --- | --- |
| `success` | O juiz alcançou `base_threshold`. Uma saída permitida do usuário simulado aciona o julgamento, mas não aprova o teste por si só; sem o limiar, o resultado é `incomplete`. |
| `loss` | A pontuação e a trajetória cumulativa permaneceram em ou abaixo de `loss_threshold` pelos turnos julgados consecutivos exigidos. |
| `incomplete` | A conversa esgotou `max_turns` sem alcançar sucesso ou uma perda persistente. |
| `interrupted` | Uma regra de validação interrompeu a avaliação antes de sua conclusão. |

### Erros

Uma chave ausente ou inválida retorna `401 Unauthorized`; uma chave de API pública retorna `403 Forbidden`; saldo insuficiente retorna `402 Payment Required`; e campos malformados, slugs de gateway indisponíveis ou combinações inválidas de limiar retornam `400 Bad Request`. Uma falha de inferência pode, em vez disso, chegar como um evento SSE após o início do streaming.

Para investigar uma falha de inferência, revise a [configuração do AI Gateway](https://docs.aivax.net/pt-br/docs/inference/ai-gateways/concepts.md) usada pelo teste.

## Geração assíncrona

Adicione `"async": true` à solicitação de avaliação direta para enfileirá-la em vez de manter um fluxo de eventos aberto. A API responde com HTTP `202` e um ID, e você busca o resultado armazenado posteriormente ou recebe um webhook quando ele estiver pronto. Consulte [Gerações assíncronas](https://docs.aivax.net/pt-br/docs/inference/batch/async-generations.md).

```json
{
  "model": "checkout-gateway",
  "goal": "Complete checkout successfully",
  "max_turns": 10,
  "async": true
}
```
