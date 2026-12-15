---
{title: Sandboxing de Shell,linkTitle: Sandboxing de shell,weight: 40,group: Tools,sourceHash: 84f233de67666883,aliases: [/docs/pt-br/tools/shell.html]}
---

# Shell Sandboxing

AIVAX oferece um ambiente de shell virtual que pode ser usado por assistentes de agentes para executar comandos de terminal durante a inferência. Esse recurso é especialmente útil para tarefas como manipulação de dados, chamadas de API, execução de scripts e fluxos de trabalho que são mais fáceis de expressar como operações de linha de comando.

O ambiente de shell permite mover ferramentas de modelo selecionadas para o lado do shell, transformando-as em comandos CLI. Isso é útil quando você tem muitas ferramentas e não quer expor todas elas diretamente ao modelo, ou quando uma ferramenta é mais fácil de usar por meio de argumentos de linha de comando e pipes.

Quando você habilita o Bash virtual em um AI Gateway ou em uma solicitação de Chat Completions, o modelo vê uma ferramenta `shell` com um argumento: `command`. Os comandos são executados em um shell em sandbox com um workspace montado em `/home/workspace`. Cada comando tem um limite de tempo e um limite no output retornado ao modelo; consulte [Preços e limites](#pricing-and-limits).

## Habilitar o Bash virtual para uma solicitação

Com uma chave de API privada, adicione `sandboxing` a uma [solicitação de Chat Completions](/docs/pt-br/inference/chat-completions/concepts.md#endpoint). O `mode` necessário aceita apenas `virtualbash`. Este exemplo dá ao modelo um workspace temporário sem comandos de rede:

```json
{
    "model": "@openai/gpt-6-luna",
    "messages": [
        { "role": "user", "content": "Use the shell to sort these names: Zoe, Ana, Luca." }
    ],
    "sandboxing": {
        "mode": "virtualbash",
        "options": { "allowInternetAccess": false }
    }
}
```

Se `model` nomear um AI Gateway, omita `options` para manter as configurações de shell dele. Fornecer `options` substitui essas configurações para esta solicitação. Por exemplo, se o gateway desabilita comandos de rede e você envia apenas `culture`, os comandos de rede são habilitados novamente por padrão. Inclua `allowInternetAccess: false` para mantê-los desabilitados.

| Campo em `sandboxing.options` | Padrão | Efeito |
| --- | --- | --- |
| `allowInternetAccess` | `true` | Habilita [comandos de rede](#internet-access). |
| `allowDataPersistence` | `false` | Defina como `true` e envie um `user` de nível superior não vazio para [manter arquivos](#data-persistence) entre solicitações para esse usuário. |
| `toolList` | `[]` | Corresponde a nomes de ferramentas do lado do servidor, ignorando maiúsculas e minúsculas. Use `*` para qualquer sequência de caracteres e `?` para um caractere. |
| `toolExclusionMode` | `WhiteList` | Move ferramentas correspondentes para o shell. Use `BlackList` para mover ferramentas elegíveis que não correspondem. Consulte [Adaptando ferramentas para o shell](#adapting-tools-for-shell). |
| `culture` | `""` (invariante) | Define o idioma para nomes de dias e meses, por exemplo `pt-BR`. |

## Projetar para os limites

O timeout do comando e o limite de output moldam como as ferramentas de shell devem se comportar. Mantenha os comandos rápidos e o output estreito: filtre no lado do servidor com `grep`, `awk` ou flags de consulta antes de imprimir, e prefira ferramentas que retornam CSV ou linhas delimitadas que o modelo pode fatiar com pipes. Quando um resultado excede legitimamente o limite, divida o trabalho — um comando para listar ou contar, comandos seguintes para buscar fatias — ou grave o output completo em um arquivo do workspace e leia a parte relevante de volta por meio da API de arquivos do Shell abaixo.

Operações de longa duração não pertencem a um comando de inferência. Mova exportações, transformações em massa e loops de polling para [Batch](../inference/batch/workflows.md) ou um job externo, e deixe o shell lidar com as fatias interativas.

## Adaptando ferramentas para o shell

Na interface de shell virtual, utilitários de linha de comando padrão e módulos de shell registrados estão disponíveis. Dessa forma, você pode adaptar suas ferramentas para retornar outputs brutos ou longos, e o modelo pode usar as ferramentas de manipulação de texto do shell para extrair as informações relevantes, por exemplo:

```bash
get-users --filter active --format csv | grep "John Doe" | awk -F, '{print $1, $2}'
```

Na linha acima, `get-users` é uma ferramenta personalizada que retorna uma lista de usuários em formato CSV. O comando `grep` filtra os resultados para encontrar "John Doe", e o `awk` extrai e formata as colunas desejadas. Essa ferramenta pode ter sido definida por [MCP](/docs/pt-br/tools/mcp), [ferramentas integradas](/docs/pt-br/tools/builtin-tools) ou uma [ferramenta de protocolo](/docs/pt-br/tools/protocol-functions).

Ferramentas movidas para o shell não são mais expostas como funções diretas do modelo, exceto ferramentas reservadas como `shell` e `read_skill`. Configure a lista de ferramentas do shell como:

- `WhiteList`: apenas as ferramentas listadas são expostas como comandos de shell.
- `BlackList`: as ferramentas listadas permanecem como ferramentas diretas do modelo, e as outras ferramentas não reservadas são expostas como comandos de shell.

Use o nome da função de runtime ao listar ferramentas, como `web_search`, `open_url`, `request` ou um nome de função de protocolo/MCP. Cada comando de shell gerado a partir de uma ferramenta suporta `--help` e mapeia propriedades do JSON Schema para opções de linha de comando.

Prefira a whitelist quando o modelo precisa de um conjunto pequeno e previsível de comandos. Prefira a blacklist quando a maioria das ferramentas é compatível com shell e apenas algumas devem permanecer como funções diretas.

## Persistência de dados

É possível definir persistência de dados para o ambiente de shell. Quando `allowDataPersistence` está habilitado e o contexto de inferência tem um ID externo de usuário, a AIVAX monta um workspace persistente com escopo na conta e no usuário. Isso permite que o agente mantenha arquivos entre conversas e sessões para esse usuário identificado.

Se a persistência estiver desabilitada, ou se o contexto de inferência não tiver um ID externo de usuário, o shell usa um sistema de arquivos em memória e o workspace é descartado após a iteração de inferência.

Habilite a persistência apenas para dados que o usuário espera que sobrevivam — documentos de trabalho, relatórios gerados, configurações que ele gerencia. Mantenha segredos, credenciais e dados de outros usuários fora do workspace persistente: qualquer coisa gravada lá permanece além da sessão que a criou.

## Acesso à internet

Por padrão, o shell tem acesso à internet por meio de `curl`, `wget` e `ping`. Para remover esses comandos, defina `sandboxing.options.allowInternetAccess` como `false` na solicitação ou `bashOptions.allowInternetAccess` como `false` no gateway. `toolList` controla quais ferramentas são movidas para o shell, não quais comandos nativos estão disponíveis.

## Preços e limites

Consulte [Limites do Shell](/docs/pt-br/pricing/plans-and-limits.md#shell).

## API de arquivos do Shell

A AIVAX também expõe endpoints de E/S do Shell em `/api/v1/shell/io` para contas autenticadas. Cada solicitação requer o cabeçalho `X-Shell-User-Id`, que define o escopo do sandbox do sistema de arquivos no qual o endpoint opera.

Com esses endpoints, você pode listar diretórios, baixar arquivos, inspecionar metadados de arquivos, criar endereços públicos temporários de arquivos, fazer upload de arquivos, criar diretórios e excluir arquivos ou diretórios. Uploads têm um tamanho máximo de corpo de solicitação; consulte [Preços e limites](#pricing-and-limits).

Referência:

<script src="https://inference.aivax.net/apidocs?embed-target=List%20Directory&r=https%3A%2F%2Finference.aivax.net%2Fapidocs"></script>
<script src="https://inference.aivax.net/apidocs?embed-target=Download%20File&r=https%3A%2F%2Finference.aivax.net%2Fapidocs"></script>
<script src="https://inference.aivax.net/apidocs?embed-target=Get%20File%20Details&r=https%3A%2F%2Finference.aivax.net%2Fapidocs"></script>
<script src="https://inference.aivax.net/apidocs?embed-target=Get%20File%20Public%20Address&r=https%3A%2F%2Finference.aivax.net%2Fapidocs"></script>
<script src="https://inference.aivax.net/apidocs?embed-target=Upload%20File&r=https%3A%2F%2Finference.aivax.net%2Fapidocs"></script>
<script src="https://inference.aivax.net/apidocs?embed-target=Create%20Directory&r=https%3A%2F%2Finference.aivax.net%2Fapidocs"></script>
<script src="https://inference.aivax.net/apidocs?embed-target=Delete%20File&r=https%3A%2F%2Finference.aivax.net%2Fapidocs"></script>
<script src="https://inference.aivax.net/apidocs?embed-target=Delete%20Directory&r=https%3A%2F%2Finference.aivax.net%2Fapidocs"></script>
