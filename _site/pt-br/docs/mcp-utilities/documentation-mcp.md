Source: https://docs.aivax.net/pt-br/docs/mcp-utilities/documentation-mcp.html

# MCP de Documentação

O MCP de documentação da AIVAX expõe a documentação da AIVAX, o conteúdo da referência da API e os metadados de modelos para clientes compatíveis com MCP. Ele foi projetado para assistentes, IDEs, agentes internos e fluxos de trabalho de implementação que precisam do contexto atual da AIVAX antes de responder, escrever código, configurar um gateway ou solucionar um problema de integração.

Este MCP é orientado à leitura. Ele não expõe uma ferramenta genérica de invocação da API da conta. Use-o quando um agente precisar entender os recursos da AIVAX, encontrar a rota de API correta, comparar as capacidades dos modelos ou fundamentar sua resposta no manual do produto. Use o [MCP de gerenciamento de conta](https://docs.aivax.net/pt-br/docs/mcp-utilities/account-management-mcp.md) somente quando o cliente também precisar inspecionar ou alterar recursos de conta autenticados por meio de chamadas de API.

> [!NOTE]
> Não configure o MCP de documentação junto com o [MCP de gerenciamento de conta](https://docs.aivax.net/pt-br/docs/mcp-utilities/account-management-mcp.md) no mesmo cliente, a menos que você tenha um motivo específico para duplicar ferramentas. O MCP de gerenciamento de conta já inclui funções de busca na documentação. Adicionar ambos os servidores geralmente cria ferramentas de documentação redundantes e pode tornar a seleção de ferramentas menos previsível.

## Endpoint

Este é o endereço do MCP de documentação. Conecte um cliente aqui quando ele deve pesquisar no manual do produto, na referência da API ou nos modelos de chat integrados para o plano da conta.

```text
https://inference.aivax.net/v1/mcp/documentation
```

Autentique com uma chave de API de conta da AIVAX:

```text
Authorization: Bearer <AIVAX_PRIVATE_API_KEY>
```

Para tipos de chave e opções de autenticação, consulte [Autenticação](https://docs.aivax.net/pt-br/docs/authentication.md).

## Exemplo de configuração

A configuração do cliente informa ao cliente MCP onde se conectar. O formato exato depende do cliente. Para clientes que aceitam uma entrada de servidor HTTP Streamable, configure o endpoint de documentação da AIVAX e passe a chave de API como cabeçalho.

```json
{
  "servers": {
    "aivax-docs": {
      "type": "http",
      "url": "https://inference.aivax.net/v1/mcp/documentation",
      "headers": {
        "Authorization": "Bearer <AIVAX_PRIVATE_API_KEY>"
      }
    }
  }
}
```

Depois que o cliente se conecta, ele pode descobrir as ferramentas expostas pelo servidor. Os nomes das ferramentas são prefixados com `aivax_` para permanecerem claros quando o cliente também tiver ferramentas de projeto, banco de dados, navegador ou código disponíveis.

## Ferramentas disponíveis

O servidor expõe duas ferramentas de leitura. Use-as quando o assistente precisar de contexto do produto ou de uma lista de modelos antes de responder ou agir.

### `aivax_search_documentation`

`aivax_search_documentation` pesquisa a documentação da AIVAX e o conteúdo da referência da API. Use esta ferramenta quando o assistente precisar de contexto do produto antes de responder ou agir.

A ferramenta aceita:

| Argumento | Tipo | Obrigatório | Descrição |
| --- | --- | --- | --- |
| `search_terms` | `string[]` | Sim | Termos de pesquisa para consultar na documentação da AIVAX e na referência da API. |
| `search_type` | `string` | Não | Escopo da pesquisa. Use `documentation-manual`, `api-function-reference` ou `all`. |

A pesquisa pode consultar o manual de documentação, a referência de funções da API ou ambos. Ela retorna trechos relevantes da documentação em formato de texto para que o cliente possa usá-los diretamente como contexto. O número de termos e caracteres por chamada é limitado; consulte [Preços e limites](#pricing-and-limits).

Exemplo de argumentos:

```json
{
  "search_terms": [
    "AI Gateway MCP headers",
    "tool metadata"
  ],
  "search_type": "all"
}
```

Escolha termos que correspondam à pergunta:

- Use uma frase completa quando a intenção estiver clara, como `semantic search reranker settings` ou `public key chat completion restrictions`.
- Use vários termos para cobrir conceitos vizinhos, nomes alternativos ou prováveis termos da referência da API.

As chamadas de pesquisa têm limite de taxa por conta e retornam `429 Too Many Requests` quando o limite é excedido.

### `aivax_list_models`

`aivax_list_models` lista os modelos de chat integrados da AIVAX e retorna um resumo legível por modelo para cada correspondência. Use-o quando o assistente precisar escolher um modelo, explicar se um modelo está disponível para o plano atual, comparar capacidades ou entender preços (consulte [Preços](https://docs.aivax.net/pt-br/docs/pricing/product-pricing.md)).

A ferramenta aceita:

| Argumento | Tipo | Obrigatório | Descrição |
| --- | --- | --- | --- |
| `name_filter` | `string` | Não | Filtro difuso opcional para nomes de modelos, como `gpt 5`, `sonnet`, `qwen coder` ou `@openai/gpt-5-mini`. |

A resposta inclui a descrição, a estabilidade, o tipo, as capacidades, as flags e a disponibilidade de cada modelo para o plano da conta autenticada. Para preços atuais, consulte [Preços](https://docs.aivax.net/pt-br/docs/pricing/product-pricing.md).

Exemplo de argumentos:

```json
{
  "name_filter": "gemini flash"
}
```

As chamadas de listagem de modelos têm limite de taxa por conta e retornam `429 Too Many Requests` quando o limite é excedido.

## Quando usá-lo

Use o MCP de documentação quando quiser que um assistente responda a perguntas sobre a AIVAX a partir de um contexto respaldado pela fonte, em vez da memória. As seções abaixo correspondem aos trabalhos usuais.

### Responder a partir do manual

Use-o em IDEs, ferramentas de suporte, agentes de integração e copilotos de implementação. O assistente deve pesquisar no manual antes de recomendar uma rota, parâmetro, recurso, modelo ou etapa de depuração.

### Projetar um gateway

Antes de criar ou editar um [AI Gateway](https://docs.aivax.net/pt-br/docs/inference/ai-gateways/concepts.md), o assistente pode pesquisar o recurso relevante, verificar as capacidades dos modelos e, em seguida, explicar qual configuração usar e por quê: ferramentas integradas, funções MCP, funções do lado do servidor, workers, coleções RAG, respostas estruturadas ou pré-processamento multimodal.

### Solucionar um erro

O assistente pode pesquisar regras de autenticação, limites do plano, parâmetros de pesquisa RAG, comportamento do gateway ou restrições de chave pública e, em seguida, produzir uma lista de verificação focada para o erro.

### Escolher um modelo

Combine `aivax_search_documentation` com `aivax_list_models`:

1. Pesquise no manual o requisito do recurso, como chamada de ferramentas, entrada de vídeo, saída estruturada ou contexto longo.
2. Liste os modelos correspondentes.
3. Escolha um que esteja disponível para o plano da conta.

## Escolhendo termos de pesquisa

Bons termos de pesquisa descrevem o objetivo do usuário, não apenas uma palavra-chave. Use esta seção quando uma pesquisa retornar ruído ou não encontrar a página esperada.

Prefira:

```text
public key chat completion restrictions
semantic search include references
AI Gateway MCP source headers
multimodal preprocess video
```

Em vez de:

```text
key
search
headers
video
```

Escolha `search_type` a partir do tipo de resposta de que você precisa:

- Use `search_type: "all"` quando o assistente não tiver certeza de qual página contém a resposta.
- Use `api-function-reference` quando ele precisar de nomes de rotas, corpos de requisição ou comportamento de endpoint.
- Use `documentation-manual` quando ele precisar de orientação conceitual, compromissos ou explicações de fluxo de trabalho.

## Preços e limites

Ambas as ferramentas têm limite de taxa por conta e retornam `429 Too Many Requests` quando o limite é excedido. `aivax_search_documentation` também possui limites de pesquisa por chamada; consulte [Limites do MCP de documentação](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#documentation-mcp).

## Orientações de segurança

O MCP de documentação é mais seguro do que uma ferramenta de gerenciamento porque é orientado à leitura, mas ainda autentica como uma conta AIVAX. Conecte-o apenas a clientes que devem conhecer os modelos disponíveis da conta e o contexto da documentação. Ele pode expor a disponibilidade de modelos sensível ao plano da conta.

- Use uma chave de API dedicada para cada cliente MCP.
- Armazene a chave no mecanismo de segredos do cliente ou no armazenamento de configuração local.
- Não armazene a chave no controle de código-fonte.

Se um cliente precisar apenas da documentação pública e não precisar da disponibilidade de modelos específica da conta, prefira vincular diretamente ao site de documentação pública em vez de conectar um servidor MCP autenticado.
