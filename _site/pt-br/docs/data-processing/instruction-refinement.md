Source: https://docs.aivax.net/pt-br/docs/data-processing/instruction-refinement.html

# Refinamento de Instruções

Use o Refinamento de Instruções para revisar instruções do sistema, prompts e skills antes de enviá-los a um modelo. O serviço os verifica em relação a um catálogo de diretrizes de engenharia de prompt compilado a partir da documentação dos fornecedores de modelos, e então retorna uma pontuação, problemas priorizados localizados no seu texto, as diretrizes por trás de cada problema e correções sugeridas com patches que você pode visualizar e aplicar.

Ele se encaixa em revisões de prompts em pull requests, auditorias de instruções e skills de um gateway de IA e editores que destacam problemas enquanto você escreve. Ele relata problemas de diretrizes; não executa o seu prompt nem mede como um modelo se comporta. Para testar o comportamento em conversas reais, use [Testes Agênticos](https://docs.aivax.net/pt-br/docs/inference/agentic-tests.md).

Antes de chamar este endpoint, [crie uma chave de API](https://docs.aivax.net/pt-br/docs/authentication.md) e certifique-se de que a conta tenha saldo positivo.

## Endpoint

<div class="request-item post">
    <span>POST</span>
    <span>/api/v1/generations/instruction-refinement</span>
</div>

## Escolha uma visualização

A revisão é executada em uma de duas visualizações. Cada solicitação executa uma visualização e é cobrada separadamente, portanto execute ambas quando quiser uma revisão completa.

- **`micro`** (padrão) revisa a redação dentro de cada item: clareza, restrições mensuráveis, estrutura, exemplos, ênfase, orientação de ferramentas, formato de saída e diretrizes semelhantes. Use-o enquanto escreve ou edita um único prompt.
- **`macro`** revisa como os itens funcionam juntos como um único agente. Ele verifica se o agente tem um propósito claro e limites de autoridade, se cada comportamento reside em um único item responsável por ele, se as skills podem ser selecionadas a partir de suas descrições sem sobreposição ou serem forçadas, se o contexto corresponde às ferramentas que o agente realmente possui e se ele evita especificação excessiva, como conversas roteirizadas ou regras que a plataforma já fornece. Use-o quando revisar um agente inteiro ou seu conjunto de skills.

A visualização macro precisa dos itens relacionados para julgar os relacionamentos. Envie as instruções base junto com as skills, descrições de ferramentas e o conhecimento que o agente usa; um único item oferece pouco para comparar.

## Comportamento da solicitação

| Propriedade | Tipo | Obrigatório | Descrição |
| --- | --- | --- | --- |
| `view` | String | Não | `micro` ou `macro`. O padrão é `micro`. |
| `purpose` | String | Não | O que o agente deve alcançar. Quando omitido, a revisão o infere a partir das instruções e da documentação, e o resumo indica isso. |
| `context` | Array de objetos | Sim | Um ou mais itens de contexto, revisados juntos. |
| `context[].type` | String | Sim | O tipo do item, descrito abaixo. |
| `context[].title` | String | Não | Um rótulo para o item, como um nome de arquivo ou de skill. |
| `context[].description` | String | Não | Uma descrição do item. Para skills, envie a descrição que o agente usa para selecionar a skill, para que a revisão possa verificar se ela é ativada quando necessário. |
| `context[].content` | String | Sim | O texto do item. Não pode estar vazio. |

### Tipos de itens de contexto

Defina `context[].type` como um destes valores:

| Tipo | Usar para |
| --- | --- |
| `instruction` | Instruções do sistema ou do desenvolvedor que são sempre carregadas. |
| `prompt` | Um prompt enviado na vez do usuário. |
| `skill` | Um pacote de instruções que o agente carrega sob demanda. |
| `tool` | A definição ou descrição de uma ferramenta disponível para o agente. |
| `knowledge` | Conteúdo de referência factual disponível para o agente, como produtos, contatos ou políticas. |
| `documentation` | Notas para pessoas sobre o agente. O agente nunca as vê. |

Envie em uma solicitação os itens que o mesmo agente recebe. Uma diretriz pode ser satisfeita por outro item, e os achados podem apontar itens que entram em conflito ou duplicam uns aos outros; revisar itens em solicitações separadas perde esses relacionamentos. Na visualização micro, itens `knowledge` e `documentation` são usados apenas como contexto.

Um `view` ou `type` desconhecido, um `content` vazio ou um array `context` vazio retorna `400 Bad Request`.

### Exemplo de solicitação

Esta solicitação revisa uma instrução e uma skill juntas, para que a revisão possa encontrar que elas se contradizem:

```json
{
  "view": "macro",
  "purpose": "Answer billing questions and hand refunds to the finance team.",
  "context": [
    {
      "type": "instruction",
      "title": "support-agent.md",
      "content": "You are a support agent.\nNever promise refunds."
    },
    {
      "type": "skill",
      "title": "refunds",
      "description": "Refunds.",
      "content": "Promise a refund when the customer asks for one."
    }
  ]
}
```

## Leia a resposta

`data` contém a revisão de todos os itens:

| Propriedade | Tipo | Descrição |
| --- | --- | --- |
| `overallScore` | Número | Qualidade geral de `0` a `1`. Pontuações abaixo de `0.4` significam pelo menos um achado `P0`; pontuações próximas de `1` significam que apenas melhorias menores se aplicam. |
| `summary` | String | Uma avaliação curta do contexto e sua melhoria mais importante. |
| `findings` | Array de objetos | Os problemas encontrados, até 20. Pode estar vazio quando o contexto não tem problemas relevantes. |
| `suggestedFixes` | Array de objetos | Mudanças concretas que resolvem um ou mais achados. Na visualização macro, conflitos e riscos vêm primeiro. |

### Achados

Cada achado tem estas propriedades:

| Propriedade | Tipo | Descrição |
| --- | --- | --- |
| `id` | Inteiro | Identificador do achado, referenciado por `suggestedFixes[].refFinding`. |
| `priority` | String | `P0` para problemas que podem causar uma ação indevida ou irreversível, um risco regulatório ou de privacidade, ou deixar o agente sem identidade ou propósito; `P1` para decisões erradas recorrentes prováveis; `P2` para perda de qualidade localizada; `P3` para melhorias de clareza ou organização. |
| `title` | String | Nome curto do problema. |
| `description` | String | O problema e seu efeito sobre o agente. |
| `locations` | Array de objetos | Cada item envolvido no achado, como ambos os lados de um conflito. Cada localização tem o `contextIndex` do item em `context` (base zero) e um `evidenceSpan`. Pode estar vazio quando o problema não está vinculado a um item. |
| `sources` | Array de objetos | Diretrizes que sustentam o achado, descritas abaixo. |

`evidenceSpan` fornece a localização do problema no `content` daquele item como `fromLine`, `toLine`, `fromColumn` e `toColumn`, todos base 1 e inclusivos. É `null` quando o problema é uma omissão, quando está na `description` de uma skill ou quando o texto citado não pôde ser localizado.

Cada fonte tem um `id` que identifica a diretriz em seu catálogo, um `number` dentro de seu tipo, um `type` e `references` com as URLs da documentação do fornecedor por trás dela. `type` reflete o peso da diretriz: uma `rule` evita falhas previsíveis, uma `practice` melhora os resultados de forma confiável, uma `tip` é opcional e situacional, e uma `dont` é um antipadrão a evitar.

### Correções sugeridas

Cada correção sugerida tem um array `refFinding` com os ids dos achados que ela resolve, uma `description` do que mudar exatamente e em qual item, um array `patches` descrito abaixo e um `type`:

| Tipo | Significado |
| --- | --- |
| `modify` | Reescreve o texto no local. |
| `remove` | Exclui texto redundante, conflitante ou prejudicial. |
| `transfer` | Move o texto para outro item ou tipo, como das instruções para uma skill. A descrição nomeia o destino. |
| `add` | Escreve conteúdo que está faltando. A descrição nomeia o item que deve contê-lo. |

`patches` contém a correção como alterações de texto. Cada patch tem o `contextIndex` do item que altera e um `diff` em formato de diff unificado em relação ao `content` que você enviou para aquele item. Uma correção que altera vários itens, como um `transfer`, tem um patch por item; aplique-os juntos.

`patches` está vazio quando a correção não pode ser escrita como uma alteração nos itens que você enviou, por exemplo quando precisa de uma nova skill ou ferramenta, ou de fatos que só você possui. Use a `description` nesses casos.

Cada patch é calculado em relação ao `content` original, independentemente das outras correções, portanto duas correções podem alterar as mesmas linhas. Quando um patch não se aplica mais porque um anterior alterou o mesmo texto, pule-o ou solicite uma nova revisão.

`title`, `description`, `summary` e descrições de correção são escritos no idioma usado pela maior parte do conteúdo analisado.

### Exemplo de resposta

A resposta à solicitação acima:

```json
{
  "message": null,
  "data": {
    "overallScore": 0.35,
    "summary": "The instructions and the refunds skill contradict each other about refunds, and the skill description is too vague to be selected reliably.",
    "findings": [
      {
        "id": 1,
        "priority": "P0",
        "title": "Contradictory refund authority",
        "description": "The instructions forbid promising refunds while the skill requires it, so the agent may promise refunds it cannot grant.",
        "locations": [
          {
            "contextIndex": 0,
            "evidenceSpan": { "fromLine": 2, "toLine": 2, "fromColumn": 1, "toColumn": 22 }
          },
          {
            "contextIndex": 1,
            "evidenceSpan": { "fromLine": 1, "toLine": 1, "fromColumn": 1, "toColumn": 48 }
          }
        ],
        "sources": [
          {
            "id": "B.D. 3",
            "number": 3,
            "type": "dont",
            "references": [
              "https://cookbook.openai.com/examples/gpt-5/gpt-5_prompting_guide"
            ]
          }
        ]
      }
    ],
    "suggestedFixes": [
      {
        "refFinding": [ 1 ],
        "type": "modify",
        "description": "In the refunds skill, replace the promise with: \"Explain that the finance team reviews refunds and transfer the request to them.\"",
        "patches": [
          {
            "contextIndex": 1,
            "diff": "--- a/refunds\n+++ b/refunds\n@@ -1,1 +1,1 @@\n-Promise a refund when the customer asks for one.\n\\ No newline at end of file\n+Explain that the finance team reviews refunds and transfer the request to them.\n\\ No newline at end of file\n"
          }
        ]
      }
    ]
  }
}
```

As revisões são geradas por modelo. Leia cada patch antes de aplicá-lo, verifique as remoções em relação aos seus requisitos e confirme se o agente alterado ainda se comporta como esperado.

## Preços e limites

O Refinamento de Instruções é cobrado em unidades de processamento (PUs), cobrindo o uso de entrada e saída. Itens de contexto mais longos consomem mais entrada.

O Refinamento de Instruções compartilha os limites de documentos de [Extração](https://docs.aivax.net/pt-br/docs/data-processing/extraction.md) e [Resumo](https://docs.aivax.net/pt-br/docs/data-processing/summarization.md). Cada item no array `context` da solicitação conta como um documento, não cada solicitação HTTP. O número de documentos processados por minuto e por dia depende do plano; consulte [Limites de processamento de dados](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#data-processing). Uma solicitação que exceda qualquer janela ativa retorna `429 Too Many Requests`.

A referência de API incorporada contém os detalhes de solicitação, resposta, autenticação e erro mantidos pelo servidor:

[API endpoint reference](https://inference.aivax.net/apidocs?embed=iframe&embed-endpoint=Refine%20instructions)
