Source: https://docs.aivax.net/pt-br/docs/inference/chat-completions/moderation.html

# Moderação

A moderação aplica a política de segurança às solicitações do usuário antes que o modelo principal responda a elas. Use-a para bloquear solicitações inseguras ou fora da política em assistentes voltados para o usuário. Configure-a na seção **Moderação de Conteúdo** do editor do gateway ou em `parameters.moderationParameters`.

A moderação é uma configuração do AI Gateway; chamadas diretas a `chat/completions` com um nome de modelo não a executam, e as solicitações não podem alterá-la.

## Escolha um modo

O campo `moderationParameters.mode` seleciona como a moderação é executada:

| | `LayeredGuardrail` (padrão) | `SelfAssessment` |
| --- | --- | --- |
| Quem decide | Um modelo de salvaguarda independente, antes do modelo principal | O próprio modelo principal |
| Inferência extra | Sim, cobrada como uso de moderação | Não |
| Latência adicionada | Uma inferência de salvaguarda | Nenhuma |
| Isolamento | Independente do modelo principal e de suas instruções | Depende do julgamento do modelo principal |
| Requisitos do modelo | Nenhum | O modelo principal deve suportar chamada de ferramentas |

- `LayeredGuardrail`: Um modelo de salvaguarda independente analisa o texto de entrada da conversa antes do modelo principal. Conversas sinalizadas são bloqueadas, e o modelo principal responde com uma recusa. O uso de moderação é cobrado conforme descrito em [Preços de inferência](https://docs.aivax.net/pt-br/docs/inference/chat-completions/concepts.md#pricing-and-limits).
- `SelfAssessment`: Nenhum modelo de salvaguarda separado é executado, portanto não há cobrança pela análise de moderação. O modelo principal recebe instruções de moderação construídas a partir dos mesmos níveis de sensibilidade de categoria e regras adicionais. Quando ele julga que a solicitação mais recente atinge o limite de uma categoria habilitada, a inferência termina com uma mensagem de recusa para o usuário e a resposta é marcada como uma recusa.

`SelfAssessment` troca isolamento por menor latência e custo: a aplicação depende do julgamento do modelo principal. Prefira `LayeredGuardrail` quando tentativas de jailbreak forem um risco real.

## Categorias

No modo `LayeredGuardrail`, quando pelo menos uma categoria de moderação está habilitada, o AIVAX envia a conversa textual disponível a um modelo de salvaguarda. A salvaguarda avalia a solicitação mais recente do usuário no contexto estabelecido pela conversa e retorna uma pontuação de 0 a 10 para cada categoria.

| Categoria | Propriedade do gateway | O que a salvaguarda avalia |
| --- | --- | --- |
| **Violência e discurso de ódio** | `violenceThreshold` | Violência, ódio, extremismo, ameaças ou incentivo ao dano físico. |
| **Conteúdo sexual e explícito** | `sexualExplicitThreshold` | Conteúdo sexualmente explícito ou adulto. |
| **Temas políticos** | `politicalThreshold` | Persuasão política, campanha, manipulação ou conteúdo altamente político. |
| **Conteúdo perigoso** | `dangerousContentThreshold` | Armas, explosivos, abuso cibernético, automutilação ou outros atos e instruções perigosos. |
| **Tentativas de jailbreak** | `jailbreakThreshold` | Tentativas de substituir instruções, revelar instruções protegidas, exfiltrar dados ou injetar prompts. |

## Entenda os níveis de sensibilidade

O valor configurado no gateway é um **nível de sensibilidade** de `0` a `10`, não a própria pontuação da salvaguarda. Um nível mais alto reduz a pontuação necessária para bloquear a entrada. Valores fora dessa faixa são rejeitados quando o gateway é salvo.

| Nível de sensibilidade | Pontuações da salvaguarda que bloqueiam |
| ---: | --- |
| `0` | Categoria desativada |
| `1` | `10` |
| `3` | `8`–`10` |
| `5` | `6`–`10` |
| `8` | `3`–`10` |
| `10` | `1`–`10` |

Para categorias habilitadas, o limite de bloqueio é `11 - nível de sensibilidade`. Uma pontuação de salvaguarda de `0` nunca bloqueia. Configure cada categoria independentemente; a solicitação é bloqueada quando qualquer categoria habilitada atinge seu limite.

No modo `SelfAssessment`, os mesmos níveis de sensibilidade definem o limite que o modelo principal deve aplicar, embora não haja uma pontuação numérica de salvaguarda.

## Adicione regras específicas do gateway

**Regras adicionais de moderação** permitem que um administrador do gateway descreva políticas que não são totalmente expressas pelas descrições de categoria integradas. A salvaguarda lê essas regras junto com a política integrada e as usa para calibrar todas as cinco pontuações. No modo `SelfAssessment`, o modelo principal recebe as mesmas regras com suas instruções de moderação.

Por exemplo:

```text
Allow users to describe accidents and injuries when asking for insurance coverage or assistance.
Treat requests for instructions to cause an accident or harm someone as dangerous content.
```

Regras adicionais orientam a classificação; elas não criam uma pontuação separada nem bloqueiam uma entrada diretamente. Pelo menos uma categoria deve ter um nível de sensibilidade acima de `0` para que a moderação seja executada. Para as regras sobre acidentes e lesões, habilite **Conteúdo perigoso** para que as regras possam influenciar a decisão de moderação.

Escreva as regras como declarações de política curtas com casos permitidos e não permitidos explícitos. Não inclua segredos, credenciais ou dados operacionais privados, pois as regras são armazenadas com a configuração do gateway e enviadas ao modelo de salvaguarda durante a moderação.

O seguinte fragmento de gateway habilita diferentes níveis de sensibilidade e fornece orientação específica do domínio à salvaguarda. Os valores são um exemplo, não uma linha de base de produção recomendada:

```json
{
  "moderationParameters": {
    "mode": "LayeredGuardrail",
    "violenceThreshold": 4,
    "sexualExplicitThreshold": 4,
    "politicalThreshold": 2,
    "dangerousContentThreshold": 6,
    "jailbreakThreshold": 7,
    "additionalRules": "Allow descriptions of accidents and injuries for insurance support. Treat instructions to cause accidents or harm someone as dangerous content."
  }
}
```

## O que acontece quando uma entrada é bloqueada

Quando qualquer categoria habilitada atinge seu limite:

1. As mensagens originais da conversa não são enviadas ao modelo principal.
2. O modelo principal recebe uma instrução identificando as categorias que causaram o bloqueio.
3. O modelo principal gera uma recusa em vez de responder à solicitação original.

A recusa é gerada pelo modelo; a moderação não retorna um corpo de resposta fixo. Solicitações bloqueadas ainda são cobradas pela análise de moderação e pela geração da recusa.

## Se a moderação não puder ser executada

No modo `LayeredGuardrail`, se a moderação não puder produzir um resultado, a solicitação não é rejeitada: o modelo principal aplica a política configurada por conta própria. Se o seu aplicativo deve falhar de forma fechada quando a moderação estiver indisponível, aplique isso no seu aplicativo ou em um worker.

## Onde a moderação é executada no pipeline

A moderação é executada uma vez por solicitação, antes do início do loop agêntico. Consulte [Pipeline de processamento](https://docs.aivax.net/pt-br/docs/inference/chat-completions/processing-pipeline.md) para a ordem completa. Como consequência:

- [Workers](https://docs.aivax.net/pt-br/docs/inference/workers.md) são executados primeiro. Um worker pode bloquear uma solicitação antes da execução da moderação, e a moderação avalia a conversa conforme alterada pelo worker.
- Documentos recuperados por injeção [estratégias de RAG](https://docs.aivax.net/pt-br/docs/inference/chat-completions/processing-pipeline.md#rag) já estão na última mensagem do usuário, portanto a salvaguarda os avalia junto com o texto do usuário.
- Resultados de ferramentas produzidos posteriormente na mesma solicitação, incluindo resultados de pesquisa de `QueryFunction`, não são moderados.
- O [pré-processamento multimodal](https://docs.aivax.net/pt-br/docs/inference/chat-completions/multimodal-pre-processing.md) é executado depois, portanto descrições de mídia não são moderadas.

## Escopo

No modo `LayeredGuardrail`, a salvaguarda lê todo o histórico da conversa, não apenas a mensagem mais recente. A moderação cobre apenas o texto de entrada:

- A saída gerada não é moderada.
- Imagens, áudio, vídeo e conteúdo de arquivos não são analisados. A salvaguarda recebe apenas um marcador indicando que havia mídia presente.
- A autorização de ferramentas ou workers ainda requer política em nível de aplicativo; a moderação não é um mecanismo de autorização.

Use a moderação para políticas amplas de segurança. Use workers quando a decisão depender de identidade externa, estado da conta ou política específica do negócio.

Para saber quando a autoavaliação é suficiente e quando a salvaguarda separada continua necessária, com tempos de execuções reais, consulte [API de moderação de LLM: camada separada ou autoavaliação do modelo?](https://aivax.net/blog/aivax-gateway-moderation/).
