Source: https://docs.aivax.net/pt-br/docs/tools/protocol-functions.html

# Funções de protocolo

Funções de protocolo são ferramentas do lado do servidor do AIVAX. O modelo solicita uma ação nomeada, e o AIVAX a executa a partir do servidor chamando seu callback HTTP ou uma URL de callback interna do AIVAX.

Use-as quando um assistente precisar de uma maneira controlada de interagir com seu aplicativo, como verificar um pedido, abrir um ticket de suporte ou consultar um serviço privado. O modelo vê o nome da ferramenta, a descrição e o esquema JSON de argumentos. Ele não vê a URL de callback nem os cabeççalhos.

<img src="/assets/diagrams/protocol-functions-1.drawio.svg">

Uma função de protocolo tem dois contratos:

- **O contrato do modelo:** o nome público da ferramenta, a descrição e o JSON Schema que orientam a chamada da ferramenta pelo modelo.
- **O contrato de callback:** a URL oculta e os cabeçalhos opcionais que o AIVAX usa para executar a ferramenta após o modelo chamá-la.

Essa separação mantém os detalhes de implementação fora do prompt, ao mesmo tempo em que oferece ao modelo uma capacidade precisa para usar.

## Quando usar funções de protocolo

Use funções de protocolo para expor uma ação HTTP específica a um AI Gateway sem construir um servidor MCP completo. Elas são adequadas para integrações pontuais, como buscar um usuário, registrar um lead ou invocar uma automação interna. O AIVAX mantém a URL oculta do modelo, envia a solicitação a partir do lado do servidor e adiciona o resultado textual ao contexto da conversa.

Funções de protocolo ficam entre outros tipos de ferramentas: são mais simples que [MCP](https://docs.aivax.net/pt-br/docs/tools/mcp.md) e mais específicas que [workers](https://docs.aivax.net/pt-br/docs/inference/workers.md), ao mesmo tempo em que oferecem ao modelo uma ferramenta controlada para uma ação externa. Use esta regra prática:

| Necessidade | Prefira |
|---|---|
| Um ou poucos callbacks HTTP estáveis de propriedade do seu aplicativo | Funções de protocolo |
| Um catálogo maior de ferramentas, descoberta padronizada ou um servidor MCP existente | [MCP](https://docs.aivax.net/pt-br/docs/tools/mcp.md) |
| Ferramentas de busca na web, leitura de URL, execução de código, geração de imagem, memória ou solicitação HTTP mantidas pelo AIVAX | [Ferramentas integradas](https://docs.aivax.net/pt-br/docs/tools/builtin-tools.md) |
| Política em tempo de evento, reescrita de mensagens, injeção dinâmica de ferramentas ou bloqueio de uma chamada de ferramenta antes da execução | [Workers](https://docs.aivax.net/pt-br/docs/inference/workers.md) |
| Definições de ferramentas nativas do provedor que seu próprio cliente executará | `tools` brutos em uma solicitação compatível com OpenAI |

Toda função de protocolo tem quatro partes:

- **Nome**: ajuda o modelo a reconhecer a ação. Deve ser um identificador JavaScript válido com pelo menos três caracteres.
- **Descrição**: informa ao modelo quando chamar a função.
- **Esquema de argumentos** (`contentFormat`): limita o formato dos argumentos.
- **URL de callback** (`callbackUrl`): para onde o AIVAX envia a chamada. O modelo nunca a vê nem seus detalhes de autenticação.

Como o callback permanece oculto, você pode criar ferramentas especializadas sem expor endpoints internos. Seu serviço ainda deve validar o `X-Request-Nonce`, validar os argumentos recebidos e aplicar sua própria autorização quando a chamada depender do usuário.

### Escolhendo o nome da função

O nome da função deve ser simples e específico sobre o que a função faz. Evite nomes difíceis de adivinhar ou que não reflitam o papel da função, pois o assistente pode não chamar a função quando deveria.

Por exemplo, considere uma função que consulta um usuário em um banco de dados externo. Bons nomes incluem:

- `search_user`
- `query_user`

Nomes fracos incluem:

- `search` (muito amplo)
- `query_user_in_database_data` (longo e ruidoso)
- `pesquisa-usuario` (nome não em inglês)
- `search user` (nome com caracteres inadequados)

### Escolhendo a descrição da função

A descrição da função deve explicar o que a função faz, quando o assistente deve chamá-la e quando não deve chamá-la. Boas descrições incluem a entrada esperada, o tipo de resultado retornado e qualquer regra de decisão que o assistente deve seguir antes de chamar a ferramenta.

Por exemplo, uma descrição útil é:

> Use esta ferramenta para buscar um perfil de cliente pelo ID do cliente quando o usuário perguntar sobre status da conta, pedidos recentes ou elegibilidade para suporte. Não a chame quando o usuário fornecer apenas um nome ou e-mail; peça primeiro o ID do cliente.

Isso oferece ao modelo uma ação, um gatilho e uma limitação claros. Uma descrição vaga como "Search customers" oferece muito menos orientação ao modelo.

## Definindo funções de protocolo

Funções de protocolo são definidas no [AI Gateway](https://docs.aivax.net/pt-br/docs/inference/ai-gateways/concepts.md). Você pode declará-las diretamente no gateway quando a lista é estável, ou fornecer uma fonte remota que retorna a lista de funções quando o catálogo é gerenciado por outro serviço.

A forma direta é a opção mais simples. Use-a quando a lista de funções muda raramente e pertence à própria configuração do gateway.

Referência:

[API endpoint reference](https://inference.aivax.net/apidocs?embed=iframe&embed-endpoint=Create%20AI%20Gateway)

```json
{
    "name": "my-ai-gateway",
    "parameters": {
        "baseAddress": "@integrated",
        "modelName": "@openai/gpt-5-mini",
        "protocolFunctions": [
            {
                "name": "list_clients",
                "description": "Use this tool to list and search for the user's clients.",
                "callbackUrl": "https://my-external-api.com/api/scp/users",
                "contentFormat": {
                    "type": "object",
                    "properties": {}
                }
            },
            {
                "name": "view_client",
                "description": "Use this tool to obtain details and orders of a client via its ID.",
                "callbackUrl": "https://my-external-api.com/api/scp/users",
                "contentFormat": {
                    "type": "object",
                    "properties": {
                        "user_id": {
                            "type": "string",
                            "format": "uuid"
                        }
                    },
                    "required": ["user_id"]
                }
            }
        ]
    }
}
```

No trecho acima, o gateway expõe `list_clients` e `view_client` ao modelo. O modelo decide se deve chamar uma delas durante a geração. Se chamar `view_client`, o AIVAX valida os argumentos em relação a `contentFormat`, depois envia a solicitação de callback para o seu serviço, conforme descrito em [Handling function calls](#handling-function-calls).

> [!IMPORTANT]
>
> Cada definição de função, incluindo seu nome, descrição e esquema, consome tokens de entrada. Quanto mais funções você definir, mais tokens de entrada você consome.

## Fontes de funções de protocolo

Fontes de funções de protocolo permitem que um gateway carregue suas funções de protocolo de um ou mais endpoints remotos em vez de armazenar cada função inline. Use fontes quando o catálogo de funções pertence a outro serviço, muda independentemente do gateway ou é compartilhado por vários gateways.

- Use `protocolFunctions` inline para ferramentas estáveis e de propriedade do gateway.
- Use `protocolFunctionSources` para catálogos gerenciados remotamente. É um array de strings de URL, não um array de objetos de fonte.

Você pode usar ambos no mesmo gateway. Os nomes das funções devem permanecer únicos após a combinação de funções inline, funções de origem, ferramentas MCP, ferramentas integradas e ferramentas brutas.

Cada URL de origem é um endpoint HTTP que retorna um objeto JSON com um array `functions`. O AIVAX busca a origem antes de cada inferência e converte cada definição retornada em uma ferramenta do lado do servidor. As definições são reutilizadas pelo período em [Remote definition caching limits](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#remote-definition-caching), portanto alterações no catálogo podem levar esse tempo para aparecer.

<img src="/assets/diagrams/protocol-functions-2.drawio.svg">

Defina os endpoints de listagem de funções no seu AI Gateway:

```json
{
    "name": "my-ai-gateway",
    "parameters": {
        "baseAddress": "@integrated",
        "modelName": "@openai/gpt-5-mini",
        "protocolFunctionSources": [
            "https://my-external-api.com/api/scp/listings"
        ]
    }
}
```

O endpoint de origem da função recebe uma solicitação `GET`. Ele deve retornar um status HTTP bem-sucedido e um objeto JSON neste formato:

<div class="request-item get">
    <span>GET</span>
    <span>
        https://my-external-api.com/api/scp/listings
    </span>
</div>

```json
{
    "functions": [
        {
            "name": "list_clients",
            "description": "Use this tool to list and search for the user's clients.",
            "callbackUrl": "https://my-external-api.com/api/scp/users",
            "contentFormat": {
                "type": "object",
                "properties": {}
            }
        },
        {
            "name": "view_client",
            "description": "Use this tool to obtain details and orders of a client via its ID.",
            "callbackUrl": "https://my-external-api.com/api/scp/users",
            "contentFormat": {
                "type": "object",
                "properties": {
                    "user_id": {
                        "type": "string",
                        "format": "uuid"
                    }
                },
                "required": ["user_id"]
            }
        }
    ]
}
```

Os objetos de função retornados usam a mesma forma que `protocolFunctions` inline: `name`, `description`, `callbackUrl`, `headers` opcionais e `contentFormat`.

Se o endpoint de origem retornar um status não bem-sucedido, a solicitação de inferência falha. Torne o endpoint de origem rápido, estável e pequeno o suficiente para retornar apenas as funções que o gateway deve expor. Se o catálogo for específico do usuário ou do tenant, use o nonce da solicitação e suas próprias regras de autorização para decidir quais funções retornar.

## Tratando chamadas de função

Quando o modelo chama uma função, inline ou de origem, o AIVAX envia uma solicitação HTTP `POST` para sua `callbackUrl` com `Content-Type: application/json` e um corpo equivalente a:

```json
{
    "type": "tool_call",
    "function": {
        "name": "view_client",
        "content": {
            "user_id": "example-user-id"
        }
    },
    "context": {
        "externalUserId": "<EXTERNAL_USER_ID>",
        "metadata": {
            "tenant_id": "<TENANT_ID>",
            "request_id": "<APPLICATION_REQUEST_ID>"
        },
        "callSource": "WebChatClient",
        "conversationToken": "<CONVERSATION_TOKEN>",
        "moment": "2025-05-18T03:36:27+00:00"
    }
}
```

`function.content` contém os argumentos gerados pelo modelo, e `context` descreve a inferência que acionou a chamada.

Seu callback deve retornar um status HTTP bem-sucedido (2xx), mesmo quando o assistente cometeu um erro na chamada. Em uma resposta não bem-sucedida, o modelo recebe um erro genérico de chamada de ferramenta em vez do corpo da sua resposta.

### Campos de contexto

`context` é construído pelo AIVAX, separadamente dos argumentos gerados pelo modelo em `function.content`. Use-o para correlacionar a solicitação com seu aplicativo.

| Campo | Tipo JSON | Significado e disponibilidade |
| --- | --- | --- |
| `context.externalUserId` | `string` ou `null` | Identificador de usuário externo do contexto de inferência. Para uma [sessão de chat](https://docs.aivax.net/pt-br/docs/inference/chat-clients/managing-sessions.md#identify-users-with-a-tag), é o ID de usuário externo da sessão; para conclusões de chat, vem do campo `user` da solicitação. Pode ser `null` quando nenhum usuário foi identificado. Não é um ID de conta do AIVAX nem uma credencial de autenticação. |
| `context.metadata` | `object` | Pares chave/valor de string fornecidos pelo aplicativo a partir da solicitação de inferência ou da sessão de chat. Para conclusões de chat, são as entradas `metadata` da solicitação. O objeto está vazio (`{}`) quando nenhuma é fornecida. Os exemplos `tenant_id` e `request_id` são campos personalizados, não nomes gerados pelo AIVAX. |
| `context.callSource` | `string` | Origem da inferência, como `WebChatClient`, `ChatCompletionsApi` ou `IntegrationBot`. Não descreve o transporte do callback. Consulte os [valores de origem de chamada](https://docs.aivax.net/pt-br/docs/tools/mcp.md#call-source-values) compartilhados para todos os valores atuais. |
| `context.conversationToken` | `string` ou `null` | Token de correlação da conversa. Para conclusões de chat, é o `conversation_token` da solicitação, ou o token que o AIVAX gerou quando nenhum foi enviado. Pode ser `null`. Não é uma credencial nem um ID de callback único; chamadas na mesma conversa podem compartilhá-lo. |
| `context.moment` | `string` | Carimbo de data e hora JSON, com deslocamento UTC, de quando o AIVAX preparou o callback. Não é a hora local do usuário. |

Metadados personalizados permanecem aninhados sob `context.metadata`; não são mesclados em `context`. Isso difere dos [metadados MCP](https://docs.aivax.net/pt-br/docs/tools/mcp.md#metadata-sent-with-mcp-requests), onde as mesmas entradas personalizadas ficam ao lado de campos reservados `_aiv_*` em `params._meta`.

O nonce de autenticação **não** é um campo de `context` ou `metadata`. Funções de protocolo o recebem no cabeçalho HTTP `X-Request-Nonce` quando a conta tem uma chave de hook. Chamadas de ferramentas MCP carregam o valor equivalente em `params._meta._aiv_nonce`. Esses campos de contexto descrevem solicitações POST de execução; não presuma que solicitações de listagem de origem de função tenham este corpo JSON.

### Formato de resposta

Retorne um corpo de resposta textual. O AIVAX o anexa à conversa como o resultado da função exatamente como seu endpoint o retorna. Nenhuma estrutura JSON é necessária, mas uma resposta curta e legível por humanos é mais fácil para o assistente usar.

Escreva a resposta para o modelo, não para o usuário final. Ela pode conter dados, avisos e instruções curtas sobre como usar o resultado. Por exemplo:

- Se uma busca de pedido encontrar o pedido, retorne seu status, data esperada e restrições relevantes.
- Se o pedido não for encontrado, diga isso e indique quais dados o assistente deve pedir ao usuário.

Erros esperados, como um ID de cliente que não existe ou um campo em formato incorreto, são comuns. Retorne-os com status 2xx e descreva o erro e como o assistente pode contorná-lo no corpo da resposta.

Evite retornar objetos enormes, HTML, logs brutos ou mensagens internas. Este conteúdo entra no contexto e pode confundir a próxima resposta.

O AIVAX valida os argumentos em relação ao JSON Schema antes da execução. Seu callback ainda deve validá-los, pois um esquema limita a estrutura, mas não pode substituir verificações de autorização de negócio ou de consistência. Funções que não aceitam argumentos devem usar um esquema de objeto vazio.

### Autenticação

A autenticação da solicitação é feita por meio do cabeçalho `X-Request-Nonce` enviado em chamadas de função de protocolo e solicitações de listagem de origem.

Consulte o manual de [autenticação](https://docs.aivax.net/pt-br/docs/authentication.md) para entender como autenticar solicitações reversas do AIVAX.

### Autenticação do usuário

Use `context.externalUserId` para buscar o chamador no seu aplicativo e, em seguida, verifique se esse usuário pode acessar o recurso solicitado ou executar a ação solicitada. Se uma função exigir um usuário identificado, rejeite chamadas sem um identificador utilizável em vez de conceder silenciosamente acesso anônimo.

Valide o nonce e aplique suas próprias regras de autorização de usuário e tenant. Metadados de solicitação e sessão podem conter valores fornecidos pelo chamador: um `tenant_id`, `callSource` ou `conversationToken` não é prova de permissão. Evite colocar segredos em metadados porque eles são encaminhados para seu callback. O nonce verifica a chave de hook da conta, não as permissões do usuário individual, e não assina o corpo nem impede replay; use seus próprios controles de duplicação de operação para gravações. Para um padrão prático que deriva uma chave de operação e retorna o resultado armazenado em repetições, consulte [how to make LLM tool calls idempotent](https://aivax.net/blog/make-llm-tool-calls-idempotent-protocol-functions/).

### Considerações de segurança

O modelo vê apenas o nome, a descrição e o esquema de argumentos da função. Ele não pode ver o endpoint de callback nem os cabeçalhos de callback configurados para a função. Trate todas as solicitações de callback como chamadas privilegiadas de servidor para servidor: valide o nonce, valide os argumentos, aplique autorização e evite expor ações amplas de gravação, a menos que seu aplicativo tenha suas próprias regras de aprovação.

## Funções especialistas

Funções especialistas são funções de protocolo cujo callback é uma capacidade do AIVAX em vez do seu próprio endpoint. Diferente das [ferramentas integradas](https://docs.aivax.net/pt-br/docs/tools/builtin-tools.md), você as nomeia e descreve, para poder apontar várias funções para recursos diferentes na sua conta do AIVAX.

Defina uma função especialista definindo `callbackUrl` como uma URL `aivax://`:

```json
{
    "name": "my-ai-gateway",
    "parameters": {
        "baseAddress": "@integrated",
        "modelName": "@openai/gpt-5-mini",
        "protocolFunctions": [
            {
                "name": "search_disease",
                "description": "Use this tool to search for diseases, treatments, and symptoms.",
                "callbackUrl": "aivax://query-collection?collection-id=your-collection-id&top=5&min=0.4",
                "contentFormat": {
                    "type": "object",
                    "properties": {
                        "query": {
                            "type": "string",
                            "description": "Name of the disease, treatment, or symptoms."
                        }
                    },
                    "required": [
                        "query"
                    ]
                }
            }
        ]
    }
}
```

Esta função permite que o modelo consulte uma [coleção de documentos](https://docs.aivax.net/pt-br/docs/rag/collections.md) específica. Sua descrição informa ao assistente o que pesquisar naquela coleção e o que esperar de volta. Defina uma função por coleção para oferecer a um assistente várias fontes de conteúdo especializado.

A estrutura do JSON Schema de uma função especialista é fixa, mas você pode personalizar as descrições de suas propriedades. As configurações da função especialista são passadas como parâmetros de consulta na URL.

Atualmente, existe apenas uma função especialista:

- `query-collection`: executa uma busca RAG em uma coleção especificada.

Parâmetros de consulta:

- `collection-id`: o UUID da coleção a ser pesquisada.
- `top`: um número indicando quantos documentos devem ser retornados na busca.
- `min`: um decimal indicando a pontuação mínima de similaridade da busca.
- `refs`: quando presente, inclui documentos pai referenciados no resultado RAG.

Formato JSON da função:

```json
{
    "type": "object",
    "properties": {
        "query": {
            "type": "string",
            "description": "Search content."
        }
    },
    "required": [
        "query"
    ]
}
```
