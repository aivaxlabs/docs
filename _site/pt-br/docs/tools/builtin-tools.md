Source: https://docs.aivax.net/pt-br/docs/tools/builtin-tools.html

# Ferramentas Integradas

Ferramentas integradas são recursos mantidos pela AIVAX, como busca na web, leitura de URL, execução de código, memória e geração de arquivos, que você pode habilitar para um modelo sem escrever seu próprio callback. Você pode combiná-las com suas próprias ferramentas de [funções de protocolo](https://docs.aivax.net/pt-br/docs/tools/protocol-functions.md) e ferramentas [MCP](https://docs.aivax.net/pt-br/docs/tools/mcp.md).

Algumas ferramentas têm custos de uso. Consulte [Preços e limites](#pricing-and-limits) antes de habilitar em um fluxo de trabalho de produção.

O modelo decide qual ferramenta chamar e quais argumentos enviar.

## Como Escolher e Combinar Ferramentas

Habilite apenas as ferramentas de que seu caso de uso precisa. Cada ferramenta adiciona uma decisão para o modelo, e ferramentas semelhantes habilitadas juntas podem levar a escolhas redundantes ou ruins. Comece com o menor conjunto que resolve o caso de uso e escreva instruções claras sobre quando usar cada uma.

Escolha cada ferramenta pelo tipo de necessidade que ela cobre:

- `WebSearch`: a resposta depende de informações públicas, recentes ou em mudança.
- `OpenUrl`: o usuário já forneceu uma URL e quer que o assistente analise esse conteúdo específico.
- `Code`: cálculos, transformações de dados e pequenas tarefas algorítmicas.
- `Request`: o modelo deve chamar uma API HTTP com um método, cabeçalho ou corpo específico.
- `Remember`: apenas em clientes de chat ou chamadas com um usuário identificável, porque as ferramentas de memória armazenam e recuperam informações persistentes para esse usuário.

Trate ferramentas de geração (imagem, documento e página web) como ações de saída. Elas fazem mais do que melhorar uma resposta: criam artefatos hospedados ou anexados à conversa. Informe ao modelo quando gerar um artefato e quando responder em texto. No suporte, por exemplo, um documento se encaixa em uma cotação, proposta ou resumo formal; uma página web se encaixa em um relatório visual; uma imagem se encaixa em ideação criativa. Quando o usuário pede apenas uma explicação, texto simples geralmente é suficiente.

Você pode habilitar ferramentas em dois lugares:

- **Na solicitação**, por meio de `builtin_tools`. A aplicação chamadora escolhe a lista para cada inferência. Use para testes, rotinas internas e fluxos em que a aplicação realmente precisa escolher ferramentas dinamicamente.
- **No [AI Gateway](https://docs.aivax.net/pt-br/docs/inference/ai-gateways/concepts.md)**. A lista é centralizada e pode ser combinada com skills, workers, MCP, funções de protocolo e shell. Prefira o gateway para políticas permanentes de produção, porque ele evita que diferentes clientes habilitem ferramentas diferentes sem controle.

Os valores em `builtin_tools.tools` são flags de configuração como `WebSearch`, `Code` e `OpenUrl`. O modelo vê nomes de função em tempo de execução como `web_search`, `evaluate_code` e `open_url`. Use nomes de função em tempo de execução ao configurar listas de permissão de ferramentas de skill ou listas de permissão de ferramentas de shell.

## Data e Hora Atuais

Habilite `DateTime` para expor `get_date_time`. Esta ferramenta não recebe argumentos e lê a hora atual quando é chamada. Ela retorna a data, a hora, o dia da semana, o fuso horário, o deslocamento UTC e um carimbo de data/hora ISO 8601.

A ferramenta relata o fuso horário do gateway, definido nos `parameters.timeZone` do gateway com um identificador IANA. O padrão é `America/Sao_Paulo`. No painel, edite **Fuso horário** em **Data e hora** na aba **Parâmetros + Ajuste** do gateway. As ferramentas de agendamento e a ferramenta Bash usam a mesma zona.

Para usar outra zona em uma única solicitação para `/v1/chat/completions`, envie `time_zone`, como `"time_zone": "Asia/Tokyo"`. Fluxos de trabalho em lote usam o fuso horário do AI Gateway em que são executados, ou `America/Sao_Paulo` quando nomeiam um modelo diretamente.

Ativação via `builtin_tools`:

```json
{
    "tools": ["DateTime"]
}
```

Para um gateway salvo, inclua `DateTime` em `parameters.sentinelOptions.enabledFunctions`. Para um fluxo de trabalho em Batch, use `enabledTools.enabledFunctions`.

Exemplo de resultado da ferramenta:

```json
{
    "date": "2026-07-15",
    "time": "09:30:00",
    "day_of_week": "Wednesday",
    "time_zone": "America/Los_Angeles",
    "utc_offset": "-07:00",
    "date_time": "2026-07-15T09:30:00-07:00"
}
```

A data usa `yyyy-MM-dd`, a hora usa o formato de 24 horas `HH:mm:ss`, e os nomes dos dias da semana são retornados em inglês.

## Busca na Internet

Habilite `WebSearch` para permitir que o modelo pesquise na internet informações específicas ou em tempo real, como previsão do tempo, notícias ou resultados de jogos.

Você pode escolher entre dois modos de busca no painel:

- **Completo**: insere resultados individuais no contexto da conversa. O conteúdo fornecido para cada resultado pode variar; use [OpenUrl](#url-context) para ler uma página quando necessário.
- **Resumido**: insere um resumo gerado por IA dos resultados.

O modo `Completo` pode fornecer resultados mais precisos, mas pode consumir mais tokens de entrada. Consulte [Preços e limites](#pricing-and-limits) antes de habilitar a busca na internet em produção.

> [!NOTE]
>
> O modo `Completo` nem sempre está disponível.

Ativação via `builtin_tools`:

```json
{
    "tools": [
        "WebSearch"
    ],
    "options": {
        "web_search_max_results": 10,
        "web_search_mode": "full"
    }
}
```

## Execução de Código

Habilite `Code` para permitir que o modelo execute JavaScript e inspecione o resultado. Use para expressões matemáticas e outros problemas que são mais fáceis de resolver com código do que com texto.

O código é executado em um ambiente JavaScript protegido. Ele se destina a cálculos e pequenas transformações, não a E/S de arquivos, acesso à rede ou importação de scripts externos.

Ativação via `builtin_tools`:

```json
{
    "tools": [
        "Code"
    ],
    "options": {
    }
}
```

## Contexto de URL

Habilite `OpenUrl` para permitir que o modelo leia o conteúdo de URLs e links fornecidos pelo usuário.

A ferramenta envia uma solicitação `GET` simples ao destino; não faz crawling. Alguns sites bloqueiam o acesso automatizado.

Páginas HTML são reduzidas ao seu texto simples, outros textos são lidos como estão, e arquivos como documentos são convertidos em texto quando possível.

Ativação via `builtin_tools`:

```json
{
    "tools": [
        "OpenUrl"
    ],
    "options": {
    }
}
```

## Memória

Habilite `Remember` quando o assistente precisar salvar informações entre conversas e recuperá-las quando relevante. Ela expõe exatamente duas ferramentas: `memory_save` e `memory_search`.

Ambas as ferramentas exigem um usuário identificado: defina uma `tag` estável em um [cliente de chat](https://docs.aivax.net/pt-br/docs/inference/chat-clients/managing-sessions.md#identify-users-with-a-tag), ou `$.user` em uma solicitação chat/completions. Sem esse identificador, as ferramentas retornam um erro. As buscas de memória são automaticamente restritas ao usuário atual. Cada memória registra o gateway que a salvou, e `parameters.builtinFunctionsOptions.allowSharedMemory` controla a visibilidade:

| `allowSharedMemory` | Comportamento |
| --- | --- |
| `true` (padrão) | O gateway lê, substitui e exclui as memórias do usuário salvas por qualquer gateway da conta. |
| `false` | O gateway só lê, substitui e exclui as memórias do usuário que ele mesmo salvou. |

No painel, esta é a opção **Visibilidade da memória** nas configurações de ferramentas do gateway. Memórias salvas fora de um gateway salvo são visíveis apenas para gateways com memória compartilhada.

Ativação via `builtin_tools`:

```json
{
    "tools": [
        "Remember"
    ]
}
```

As memórias **não são adicionadas automaticamente às instruções do sistema**. Informe ao modelo quando chamar `memory_search`, como antes de responder a uma pergunta sobre uma preferência salva.

### Salvar, Substituir ou Excluir uma Memória

`memory_save(id?, content?, expiresInDays?)` combina criação, substituição e exclusão. `id` é o ID da memória; `content` é o texto a ser salvo, dentro do limite de tamanho da memória em [Preços e limites](#pricing-and-limits); `expiresInDays` é um número inteiro opcional de dias, de 1 a 365, após o qual a memória é excluída automaticamente.

| Argumentos | Resultado |
| --- | --- |
| `content`, com `id` omitido ou `null` | Cria uma memória e retorna seu ID. Sem `expiresInDays`, ela nunca expira. |
| `id` e `content` | Substitui o conteúdo dessa memória. Sem `expiresInDays`, a expiração atual é mantida. |
| `id` e `expiresInDays`, com `content` omitido ou `null` | Altera apenas a expiração dessa memória, contada a partir de agora. |
| Apenas `id` | Exclui essa memória. |
| `id` e `content` ambos omitidos ou `null` | Retorna um erro. |

Apenas memórias pertencentes ao usuário atual podem ser substituídas ou excluídas. As antigas ferramentas `memory_update`, `memory_remove` e `memory_clear` não estão mais disponíveis; use `memory_save`.

### Pesquisar Memórias

`memory_search(query?, filter?)` exige **exatamente um** argumento: `query` ou `filter`. Enviar ambos, ou nenhum, retorna um erro.

| Argumento | Comportamento |
| --- | --- |
| `query` | Uma consulta de texto para busca semântica nas memórias do usuário atual. Consulte [Limites de memória](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#memory) para o limite de resultados. |
| `filter` | Uma string usando a [sintaxe de filtro de documentos AIVAX](https://docs.aivax.net/pt-br/docs/rag/document-filters.md). Retorna memórias correspondentes, da mais recente à mais antiga; consulte [Limites de memória](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#memory) para o limite de resultados. |

Cada resultado contém `id`, `content`, `createdAt`, `updatedAt` e `expiresAt` (`null` quando a memória nunca expira). Memórias expiradas nunca são retornadas. Use `query` para encontrar significado; use `filter` para texto exato, metadados ou datas de criação e atualização:

| Objetivo | `filter` |
| --- | --- |
| Criadas nos últimos 7 dias | `createdAt >= now-7d` |
| Alteradas nas últimas 24 horas | `updatedAt >= now-24h` |
| Criadas em outubro de 2026 | `createdAt >= "2026-10-01" and createdAt < "2026-11-01"` |
| Não atualizadas há 90 dias, por exemplo, candidatas obsoletas para revisão | `updatedAt < now-90d` |
| Mencionam um aniversário e foram criadas nos últimos 30 dias | `content contains "birthday" and createdAt >= now-30d` |
| Salvas em uma conversa específica | `metadata.conversation_token = "<conversation token>"` |

Para saber como datas sem deslocamento são interpretadas, consulte [Filtros de documentos — Datas](https://docs.aivax.net/pt-br/docs/rag/document-filters.md#dates).

### Armazenamento e Gerenciamento

Memórias são documentos na coleção RAG `@memories` da sua conta AIVAX. A coleção é criada automaticamente no primeiro salvamento. O conteúdo de cada documento é o texto da memória, e seus metadados identificam o usuário e a conversa de origem:

```json
{
    "external_user_id": "<user tag>",
    "conversation_token": "<conversation token>",
    "gateway_id": "<gateway ID>",
    "expires_at": 1791580376
}
```

`gateway_id` é `null` quando a memória não foi salva por um gateway salvo, e `expires_at` é um carimbo de data/hora Unix em segundos, ou `null` quando a memória nunca expira. Novas memórias ou memórias atualizadas se tornam pesquisáveis em poucos segundos.

Memórias expiradas são ocultadas de `memory_search` e removidas automaticamente. Memórias sem expiração são mantidas até serem excluídas. Inspecione e gerencie memórias nas páginas Coleções e Documentos do painel ou por meio das [APIs de Coleções e Documentos](https://docs.aivax.net/pt-br/docs/rag/collections.md). **Excluir a coleção `@memories` apaga as memórias de todos os usuários da conta**; a coleção é recriada no próximo salvamento.

A restrição automática de usuário se aplica apenas às ferramentas de memória. Ao gerenciar a coleção diretamente, use `metadata.external_user_id` para selecionar os registros do usuário pretendido e preserve os metadados do usuário.

### Cobrança, Limites e Erros

A memória não tem cobrança separada de ferramenta; consulte [Preços e limites](#pricing-and-limits). Ambas as ferramentas de memória usam os limites de taxa de RAG da conta](https://docs.aivax.net/pt-br/docs/rag/collections.md#pricing-and-limits). Se a conta não tiver saldo ou atingir um limite de taxa, a ferramenta retorna um erro ao modelo. Instrua o modelo a relatar a falha em vez de afirmar que salvou ou recuperou informações.

### Migração das Antigas Ferramentas de Memória e Calendário

Memórias não expiradas existentes foram movidas para a coleção `@memories` de cada conta, mantendo seus IDs, identificadores de usuário, datas de criação e datas de expiração. Gateways com memória privada não as veem, porque memórias migradas não pertencem a nenhum gateway.

A ferramenta integrada `Calendar` foi removida. Solicitações que ainda incluem `Calendar` em `builtin_tools.tools` falham: remova-a das suas solicitações. Lembretes de calendário existentes foram migrados para memórias de texto.

A antiga API de Memórias não está mais disponível. Mova o gerenciamento de memória em nível de aplicação para as APIs de Coleções e Documentos e atualize as instruções do gateway para pesquisar explicitamente. O antigo argumento `retentionDays` agora é `expiresInDays`; omiti-lo cria uma memória que nunca expira, onde o padrão antigo era de 30 dias.

Para controles em nível de aplicação em torno de gravações de memória, políticas de exclusão e revisão, consulte [Como proteger a memória de agentes LLM contra envenenamento](https://aivax.net/blog/persistent-memory-is-a-write-path/).

## Geração de Imagem

Habilite `ImageGeneration` para permitir que o modelo crie imagens. Os modelos de geração de imagem disponíveis estão listados no console AIVAX.

Imagens geradas são anexadas ao contexto da conversa, mas o assistente não pode vê-las diretamente. Elas são armazenadas nos servidores AIVAX por alguns meses antes de serem removidas permanentemente.

A geração de imagem pode incorrer em custos de uso. Consulte [Preços e limites](#pricing-and-limits) antes de habilitar em produção.

Você pode permitir imagens adultas com `image_generation_allow_mature_content`. O modelo selecionado também deve aceitar gerar esse conteúdo.

Você é sempre responsável pelo [material que gera](https://docs.aivax.net/pt-br/docs/legal/terms-of-service.md), e ele deve estar em conformidade com nossos termos de serviço.

Ativação via `builtin_tools`:

```json
{
    "tools": [
        "ImageGeneration"
    ],
    "options": {
        "image_generation_model_name": "@x-ai/grok-imagine",
        "image_generation_allow_reference_usage": true,
        "image_generation_quality": "high",
        "image_generation_max_results": 2,
        "image_generation_allow_mature_content": false
    }
}
```

## Busca de Posts no X

Habilite `XPostsSearch` para permitir que o modelo pesquise posts no X (antigo Twitter) e leia um post específico quando tiver o ID do post.

É uma alternativa direta à [busca na internet](#internet-search) (`web_search`) para informações em tempo real, como notícias ou resultados de jogos, e retorna resultados muito mais recentes. Evite habilitar ambas as ferramentas juntas, porque elas servem ao mesmo propósito.

Esta função pode incorrer em custos de uso. Consulte [Preços e limites](#pricing-and-limits) antes de habilitar em produção.

Ativação via `builtin_tools`:

```json
{
    "tools": [
        "XPostsSearch"
    ],
    "options": {
    }
}
```

## Geração de Documentos

Habilite `GenerateDocument` para permitir que o modelo crie PDFs a partir de HTML.

A AIVAX hospeda os arquivos criados e o assistente os compartilha na conversa. Eles são mantidos por alguns meses antes de serem excluídos permanentemente.

Ativação via `builtin_tools`:

```json
{
    "tools": [
        "GenerateDocument"
    ],
    "options": {
    }
}
```

## Geração de Página Web

Habilite `GenerateWebPage` para permitir que o modelo hospede páginas HTML nos servidores AIVAX, como relatórios, páginas de destino e infográficos.

As páginas são mantidas por alguns meses antes de serem excluídas permanentemente.

Ativação via `builtin_tools`:

```json
{
    "tools": [
        "GenerateWebPage"
    ],
    "options": {
    }
}
```

## Solicitação Avançada

Habilite `Request` para dar ao modelo uma ferramenta completa de solicitação HTTP. O modelo pode definir o método, os cabeçalho, os campos de formulário e o corpo de cada solicitação.

Respostas de texto são retornadas ao modelo; respostas binárias não, e a ferramenta relata apenas seu tipo de conteúdo e tamanho.

Ativação via `builtin_tools`:

```json
{
    "tools": [
        "Request"
    ],
    "options": {
    }
}
```

## Preços e limites

Consulte [Preços de ferramentas integradas e memória](https://docs.aivax.net/pt-br/docs/pricing/product-pricing.md#built-in-tools-and-memory) e [Limites de memória](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#memory).

Busca na web, busca no X/Twitter, geração de documentos e páginas web, geração e edição de imagens, ações gerais de serviço e [comandos Bash](https://docs.aivax.net/pt-br/docs/tools/shell.md#pricing-and-limits) têm limites de plano; consulte [Limites de ferramentas integradas e busca na web](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#built-in-tools-and-web-search). A busca no X/Twitter não está disponível no Free. Ações gerais de serviço compartilham uma cota diária única de ações de serviço.

## Diagnóstico de Ferramentas

Use estas verificações quando uma ferramenta não é chamada, é chamada com muita frequência ou falha.

### A ferramenta não é chamada

1. Confirme que a ferramenta está habilitada no gateway ou no campo `builtin_tools` da solicitação.
2. Verifique se o modelo selecionado suporta chamadas de função, ou se um manipulador de ferramentas está configurado para modelos sem suporte nativo.
3. Revise as instruções. Se elas não disserem quando pesquisar, abrir uma URL, gerar uma imagem ou consultar a memória, o modelo pode responder apenas a partir de seu próprio conhecimento.
4. Teste uma pergunta direta que claramente requer a ferramenta, como pedir um artigo de notícia recente para `WebSearch` ou pedir para abrir uma URL específica para `OpenUrl`.

### A ferramenta é chamada com muita frequência

Reduza a ambiguidade. Ferramentas como `WebSearch` e `XPostsSearch` competem por informações recentes; `OpenUrl` e `Request` podem parecer semelhantes quando o usuário envia um link. Para `Remember`, distinga uma solicitação para salvar informações de uma pergunta que requer recuperar uma memória existente. Remova ferramentas desnecessárias, torne as descrições de instruções do gateway mais restritivas e, quando possível, use [workers](https://docs.aivax.net/pt-br/docs/inference/workers.md) para bloquear ou substituir chamadas em cenários específicos.

### A ferramenta falha

Trate falhas de ferramentas como uma parte normal da experiência. Pesquisas podem retornar pouco conteúdo, URLs podem bloquear bots, APIs podem negar autorização, a geração de imagem pode recusar conteúdo e a execução de código pode receber entrada ambígua. Instrua o modelo a explicar a limitação objetivamente e oferecer o próximo passo, como solicitar outro link, tentar uma consulta mais específica, pedir autorização ou responder com base apenas no contexto disponível. Não dependa de uma ferramenta externa como única forma de concluir uma conversa crítica sem uma experiência de fallback.
