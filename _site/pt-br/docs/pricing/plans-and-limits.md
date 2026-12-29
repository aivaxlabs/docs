Source: https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.html

# Planos e Limites

A AIVAX possui um plano **Free** e três planos Enterprise: **Pro**, **Max** e **Ultimate**. Os [planos de codificação](https://docs.aivax.net/pt-br/docs/pricing/coding-plans.md) são uma linha separada focada no uso do modelo de assinatura. O plano atual controla o acesso a modelos, os limites de taxa da conta e do produto, a cota de armazenamento, os períodos de retenção e as permissões diárias de serviço incluídas. Cada limite de plano está listado nesta página; as páginas de produto vinculam para cá em vez de repetir os valores.

Para preços de assinatura, consulte a [página de preços da AIVAX](https://aivax.net/pricing). Os preços e limites dos planos de codificação estão listados em [Planos de codificação](https://docs.aivax.net/pt-br/docs/pricing/coding-plans.md).

Um traço longo (`—`) significa que o plano não impõe um limite, e `Not available` significa que o recurso está indisponível no plano. Limites específicos de modelo, gateway, provedor ou produto ainda podem se aplicar. Limites que são iguais em todos os planos, como tamanhos de arquivo ou resultados por solicitação, estão listados abaixo.

## Como funcionam esses limites?

### Qual limite você atinge primeiro?

Uma solicitação deve se enquadrar em todos os limites aplicáveis. Para modelos de texto integrados, o plano pode limitar tanto as solicitações por minuto (RPM) quanto os tokens de entrada por minuto (TPM). O Free também limita os tokens de entrada por hora e as solicitações por dia. Se você atingir o limite de tokens por hora, esperar a janela de minuto ser liberada pode não ser suficiente. Uma solicitação pode exceder o limite de tokens enquanto ainda restam solicitações no minuto, ou exceder o limite diário mesmo após a janela de minuto ser liberada.

Pegue uma conta Pro usando um modelo integrado no [grupo de limite de taxa](#account-limits) `Common`: **150 solicitações e 20 milhões de tokens de entrada por minuto**. Em cada exemplo, presuma que todas as solicitações caem na mesma janela de minuto, nenhum outro tráfego usa a conta e cada prompt se encaixa na janela de contexto do modelo:

- **Muitos prompts curtos.** Com 1.000 tokens de entrada cada, 150 solicitações usam apenas 150.000 tokens. A 151ª solicitação atingiria o limite de solicitações, não o limite de tokens.
- **Menos prompts longos.** Com 200.000 tokens de entrada cada, 100 solicitações usam todos os 20 milhões de tokens. Outra solicitação desse tamanho atingiria o limite de tokens mesmo que a conta esteja abaixo de 150 solicitações.

A unidade depende da operação. Enviar dez documentos em uma solicitação de [classificação](#data-processing) conta como dez documentos, não um. E se dois workers usarem chaves de API diferentes na mesma conta, eles ainda compartilham os limites da conta. [Chaves de API públicas](#public-api-keys) também têm limites por chave e por endereço remoto.

### Nem todo limite controla a taxa de solicitações

Uma [janela de contexto](https://docs.aivax.net/pt-br/docs/inference/chat-completions/limits.md#context-window) limita o que cabe em uma solicitação de modelo, não quantos tokens de entrada você pode enviar por minuto. Esperar não fará um prompt grande demais caber. [Trabalho em segundo plano](#batch-and-agentic-tests) tem limites separados: um fluxo de trabalho em lote pausado pela sua cota diária de processamento é retomado após a janela ser reiniciada; uma geração assíncrona acima do limite de enfileiramento por hora é rejeitada no envio.

[As cotas de armazenamento](#account-limits) medem quantos dados a conta mantém, enquanto os períodos de retenção determinam por quanto tempo registros como logs de conversa permanecem disponíveis. Nenhum deles aumenta a taxa na qual você pode enviar solicitações.

[As permissões diárias de serviço](#included-daily-subscription-allowances) determinam o que está incluído no seu plano, não a velocidade com que você pode usá-lo. Quando a permissão diária de um serviço acaba, o uso adicional é cobrado às tarifas normais. A [cota mensal de modelo de assinatura](#monthly-subscription-model-quota) funciona de forma diferente: quando ela acaba, as solicitações para modelos de assinatura retornam `429` em vez de cobrar seu saldo de crédito.

### Limites de geração simultânea

Solicitações por minuto medem com que frequência você envia solicitações. A simultaneidade limita quantas gerações podem ser executadas ao mesmo tempo. Cada linha abaixo é um limite separado, e cada chave de API na mesma conta o compartilha.

| Grupo de modelo | Free | Pro | Max | Ultimate | Coder Lite | Coder Plus |
| --- | --- | --- | --- | --- | --- | --- |
| Global | 3 | 30 | 60 | 250 | 5 | 5 |
| BYOK | 4 | 50 | 150 | 1,000 | 10 | 10 |
| Subscription | Not available | 6 | 8 | 12 | 4 | 8 |

- **Global:** modelos fornecidos pela AIVAX e cobrados do seu saldo de crédito.
- **BYOK:** solicitações que usam sua própria chave de API de provedor configurada no gateway.
- **Subscription:** [modelos de assinatura](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md), incluídos nos planos que vêm com uma cota mensal de modelo de assinatura. O Free não tem cota, então esses modelos não estão disponíveis nele.

Contas [Free verificadas](#verified-accounts) usam 5 gerações simultâneas Global e 10 BYOK; os modelos de assinatura permanecem indisponíveis no Free.

Por exemplo, se quatro gerações de assinatura estiverem em execução no Coder Lite, uma quinta solicitação para um modelo de assinatura aguarda uma delas terminar, mesmo que você esteja abaixo do limite por minuto. Essa espera se soma ao tempo antes de você ver o primeiro token. Cada grupo de modelo tem seu próprio limite: uma solicitação para um modelo Global na mesma conta não é bloqueada pelo limite de assinatura.

Se a espera expirar, a solicitação falha com `429 Too Many Requests`. Para evitar que solicitações interativas aguardem atrás de trabalho em segundo plano, defina o paralelismo combinado dos seus agentes abaixo do limite da conta.

### O que fazer quando você recebe um 429

Leia a mensagem de erro antes de tentar novamente. Um limite de taxa, muitas gerações simultâneas e uma cota de modelo de assinatura esgotada podem retornar `429 Too Many Requests`, mas exigem respostas diferentes:

- **Limite de taxa:** Distribua as solicitações ao longo do tempo. Se você estiver atingindo o limite de tokens, encurte os prompts ou envie menos solicitações longas por minuto. Para um limite diário, aguarde até que a janela diária permita mais solicitações. Para novas tentativas automáticas, respeite `Retry-After` se presente; caso contrário, use atrasos crescentes com um pequeno deslocamento aleatório (jitter) e limite o número de novas tentativas.
- **Gerações simultâneas:** Deixe algumas gerações terminarem e reduza quantas você executa em paralelo. Verifique os [limites de geração simultânea](#concurrent-generation-limits) para o grupo de modelo que você está usando.
- **Cotas de assinatura pausadas:** Verifique seu [pagamento de renovação](https://docs.aivax.net/pt-br/docs/pricing/product-pricing.md#renovação-de-assinatura). Pague a fatura ou aguarde a alteração de plano entrar em vigor antes de tentar novamente.
- **Cota mensal esgotada:** Aguarde a renovação da cota ou escolha explicitamente outro modelo. Modelos regulares são cobrados do seu saldo de crédito; tentar novamente o mesmo modelo de assinatura não restaurará sua cota.

## Limites da conta

| Limite | Free | Pro | Max | Ultimate |
| --- | --- | --- | --- | --- |
| **Inferência** |  |  |  |  |
| Acesso a modelos | Modelos de baixo custo | Todos os modelos | Todos os modelos | Todos os modelos |
| Solicitações de modelo integrado | 20/min e 500/dia | 150/min | 1,000/min | — |
| Tokens de entrada de modelo integrado | 1,000,000/min e 40,000,000/hora | 20,000,000/min | 150,000,000/min | — |
| Solicitações BYOK | 30/min | 150/min | 1,000/min | — |
| Contexto máximo | 64,000 tokens de entrada | — | — | — |
| Cota mensal de modelo de assinatura | Not available | Incluída | Incluída | Incluída |
| **Conta e suporte** |  |  |  |  |
| Cota de armazenamento | 30 MB | 2 GB | 10 GB | 20 GB |
| Custo por GB excedente | Not available | $0.50/GB/mês | $0.30/GB/mês | $0.20/GB/mês |
| Retenção de conversas | 2 horas | 2 dias | 14 dias | 30 dias |
| Retenção do histórico de busca RAG | 2 horas | 3 dias | 14 dias | 30 dias |
| Taxa de serviço em recargas de crédito | 5% (mínimo $0.20) | Nenhuma | Nenhuma | Nenhuma |
| Nível de suporte | E-mail | Prioritário | Prioritário | Dedicado |

Os valores do Free nesta tabela se aplicam a contas não verificadas; [contas verificadas](#verified-accounts) obtêm limites de inferência maiores.

O histórico de busca RAG é a lista de buscas exibidas em [Observabilidade RAG](https://docs.aivax.net/pt-br/docs/rag/observability.md#search-history).

Solicitações de modelo integrado são limitadas tanto pela contagem de solicitações quanto pelos tokens de entrada. Os grupos de limite de taxa de modelo ajustam os limites de contagem de solicitações:

| Grupo de limite de taxa | Multiplicador de limite |
| --- | --- |
| Common | 1.0x |
| Discounted | 0.5x |
| Low | 0.3x |
| Free | 0.1x |

Por exemplo, uma conta Pro normalmente tem 150 solicitações de modelo integrado por minuto. Com um grupo de modelo `Discounted`, o limite ajustado é de 75 solicitações por minuto.

Solicitações BYOK usam uma chave de provedor configurada no gateway e contam para o limite BYOK do plano.

Os limites de taxa são compartilhados entre todas as chaves de API da mesma conta. Uma solicitação que excederia uma janela ativa retorna `429 Too Many Requests`; ajuste o ritmo das solicitações e use novas tentativas limitadas com backoff.

Contas personalizadas têm limites acordados com a equipe da AIVAX.

## Contas verificadas

Uma conta se torna verificada quando ela tem ou teve um plano pago, ou quando tem pelo menos 30 dias e adicionou pelo menos $10 em créditos pagos. A verificação é aplicada automaticamente e mantida posteriormente. `GET /api/v1/accounts` a relata em `isVerified`.

Contas verificadas no Free obtêm limites de inferência maiores. Os [planos de codificação](https://docs.aivax.net/pt-br/docs/pricing/coding-plans.md) se baseiam nesses limites:

| Limite | Free | Free verificado |
| --- | --- | --- |
| Solicitações de modelo integrado | 20/min e 500/dia | 30/min e 3,000/dia |
| Tokens de entrada de modelo integrado | 1,000,000/min e 40,000,000/hora | 3,000,000/min e 100,000,000/hora |
| Solicitações BYOK | 30/min | 50/min |
| Contexto máximo | 64,000 tokens de entrada | — |

Todos os outros limites do Free permanecem os mesmos.

## Limites de produto

Os limites de taxa em toda a conta são compartilhados entre as chaves de API da conta. Uma solicitação de API rejeitada por exceder um desses limites de taxa retorna `429 Too Many Requests`. A validação de solicitação e os limites de sessão são separados e se aplicam conforme descrito abaixo.

### RAG e coleções

| Limite | Free | Pro | Max | Ultimate |
| --- | --- | --- | --- | --- |
| Coleções | 5 | 100 | 1,000 | — |
| Documentos por conta | 2,000 | 200,000 | — | — |
| Documentos por coleção | 1,000 | 50,000 | 250,000 | 500,000 |
| Buscas | 20/min | 300/min | 1,500/min | 3,000/min |
| Solicitações de reranking | 30/min | 500/min | 3,000/min | — |
| Tempo de processamento Reflex | 30 minutos/dia | 3 horas/dia | 12 horas/dia | — |
| Inserções de documentos | 500/dia | 5,000/dia | 50,000/dia | — |
| Arquivos do Media Injector | 2/dia | 20/dia | 250/dia | 1,000/dia |

O limite de solicitações de reranking se aplica ao [endpoint de reranking](https://docs.aivax.net/pt-br/docs/rag/reflex.md) e às buscas RAG que usam um reranker. Os limites de documentos contam documentos armazenados; atualizar um documento existente não é afetado. Quando um limite é atingido, criar um documento retorna `400 Bad Request`. Consulte [Coleções](https://docs.aivax.net/pt-br/docs/rag/collections.md), [Documentos](https://docs.aivax.net/pt-br/docs/rag/documents.md) e [Reflex](https://docs.aivax.net/pt-br/docs/rag/reflex.md).

| Importação JSONL | Free | Pro | Max | Ultimate |
| --- | --- | --- | --- | --- |
| Linhas Multipart (menos de) | 1,000 | 5,000 | 100,000 | 1,000,000 |
| Linhas WebSocket (até) | 10,000 | 50,000 | 1,000,000 | 10,000,000 |

Importações Multipart contam todas as linhas, incluindo linhas em branco, e devem permanecer **abaixo** do limite listado. Por exemplo, um arquivo do plano Free pode conter no máximo 999 linhas. Importações WebSocket contam linhas não em branco, incluindo linhas inválidas, mas excluindo `END`, e aceitam **até e incluindo** o limite listado.

Se a conta atingir o limite diário de inserção, aguarde a janela ser reiniciada ou faça upgrade do plano. Cursores de busca expiram após 10 minutos sem uso.

### Processamento de dados

Downloads de arquivos remotos são limitados a **5 MB por arquivo** em todos os planos. Para `@cloudflare/clef` e `@cloudflare/clef-flash`, mantenha cada imagem abaixo de cerca de 300 KB antes da codificação e o texto em `state` abaixo de aproximadamente 2.000 tokens.

| Limite | Free | Pro | Max | Ultimate |
| --- | --- | --- | --- | --- |
| Documentos de classificação de texto | 30/min e 300/dia | 500/min | 2,500/min | 10,000/min |
| Documentos de extração, sumarização e refinamento de instruções | 10/min e 300/dia | 100/min | 1,000/min | 2,500/min |
| Documentos de segmentação de texto | 10/min e 100/dia | 300/min | 1,000/min | 2,500/min |
| Solicitações de tradução | 30/min e 300/dia | 100/min | 1,000/min | 2,500/min |
| Solicitações de descrição de mídia | 10/min e 30/hora | 40/min | 100/min | 200/min |
| Solicitações de decisão semântica | 10/min | 30/min | 200/min | — |

Os limites de classificação, extração, sumarização e segmentação contam cada item no array `documents` da solicitação; extração, sumarização e refinamento de instruções compartilham uma cota. Os limites de tradução, descrição de mídia e decisão semântica contam solicitações HTTP. Consulte [Classificação](https://docs.aivax.net/pt-br/docs/data-processing/classification.md), [Extração](https://docs.aivax.net/pt-br/docs/data-processing/extraction.md), [Sumarização](https://docs.aivax.net/pt-br/docs/data-processing/summarization.md), [Refinamento de Instruções](https://docs.aivax.net/pt-br/docs/data-processing/instruction-refinement.md), [Segmentação de texto](https://docs.aivax.net/pt-br/docs/data-processing/text-segmentation.md), [Traduções](https://docs.aivax.net/pt-br/docs/data-processing/translations.md), [Descrições de mídia](https://docs.aivax.net/pt-br/docs/data-processing/media-descriptions.md) e [Decisões Semânticas](https://docs.aivax.net/pt-br/docs/data-processing/decisions.md).

### Fala

| Limite | Free | Pro | Max | Ultimate |
| --- | --- | --- | --- | --- |
| Solicitações independentes de texto para fala | 3/min e 40/hora | 20/min | 100/min | 300/min |
| Solicitações independentes de transcrição de áudio | 3/min e 40/hora | 20/min | 100/min | 300/min |

Texto para fala e transcrição têm cotas separadas com os mesmos valores. O áudio decodificado é limitado a 75 MB por solicitação. [Sessões de Voz](https://docs.aivax.net/pt-br/docs/inference/voice-session.md) não estão sujeitas a essas cotas independentes. Consulte [Texto para fala](https://docs.aivax.net/pt-br/docs/generations/speech.md) e [Fala para texto](https://docs.aivax.net/pt-br/docs/generations/audio-transcriptions.md).

### Ferramentas integradas e busca na web

| Limite | Free | Pro | Max | Ultimate |
| --- | --- | --- | --- | --- |
| Busca na web | 15/dia | 500/dia | 4,000/dia | 10,000/dia |
| Busca no X/Twitter | Not available | 200/dia | 3,000/dia | 10,000/dia |
| Geração de documentos e páginas web | 5/dia | 500/dia | 15,000/dia | 50,000/dia |
| Geração e edição de imagens | 5/dia | 150/dia | 1,500/dia | 5,000/dia |
| Ações gerais de serviço | 30/dia | 2,500/dia | 30,000/dia | 100,000/dia |
| Comandos Bash | 300/hora | 30,000/hora | 100,000/hora | — |

O limite de geração de imagens é compartilhado pela ferramenta integrada, pela [API de geração de imagens](https://docs.aivax.net/pt-br/docs/generations/images.md) e pelo [MCP de Geração de Mídia](https://docs.aivax.net/pt-br/docs/mcp-utilities/media-generation-mcp.md). Consulte [Ferramentas integradas](https://docs.aivax.net/pt-br/docs/tools/builtin-tools.md), [Busca na Web](https://docs.aivax.net/pt-br/docs/web-foundation/web-search.md) e [Shell](https://docs.aivax.net/pt-br/docs/tools/shell.md).

### Geração de imagens

Cada data URI pode conter até 8 MB de dados de imagem. A API REST aceita até 16 imagens de referência por solicitação. O catálogo de modelos de imagem relata um limite específico de modelo `maxReferenceImages`; zero significa que o modelo não aceita referências. Use o menor dos dois limites para evitar uma rejeição do provedor. `count` gera de 1 a 4 imagens por prompt. A largura e a altura de saída devem estar cada uma entre 64 e 4096 pixels; `quality` deve ser um número inteiro de 1 a 100. Consulte [Geração de Imagens](https://docs.aivax.net/pt-br/docs/generations/images.md#pricing-and-limits).

Consulte [Ferramentas integradas e busca na web](#built-in-tools-and-web-search) para o limite diário compartilhado.

### MCP de geração de mídia

A ferramenta `generate_image` aceita até quatro URLs públicas de imagem de referência HTTP(S) por chamada. Data URIs não são aceitas. Use o menor entre quatro e o limite do modelo relatado por `list_models`; zero significa que o modelo não aceita referências. Consulte [MCP de Geração de Mídia](https://docs.aivax.net/pt-br/docs/mcp-utilities/media-generation-mcp.md) e [Ferramentas integradas e busca na web](#built-in-tools-and-web-search) para o limite diário compartilhado.

### Testes em lote e agênticos

| Limite | Free | Pro | Max | Ultimate |
| --- | --- | --- | --- | --- |
| Itens de fluxo de trabalho em lote processados | 500/dia | 25,000/dia | 250,000/dia | — |
| Novas execuções de Teste Agêntico | 5/min | 20/min | 100/min | — |
| Execuções simultâneas de Teste Agêntico | 1 | 4 | 6 | 8 |
| Gerações assíncronas enfileiradas | 1,000/hora | 50,000/hora | 250,000/hora | 750,000/hora |

O processamento em lote pausado pela cota diária é retomado após a janela ser reiniciada. Gerações assíncronas acima do limite por hora são rejeitadas quando enfileiradas. Um corpo de solicitação acima de 12 MB é rejeitado com `400`. Uma resposta maior que 12 MB não é armazenada, e o item termina com status `507`. Gerações assíncronas são excluídas 15 dias após a criação enquanto pendentes ou em nova tentativa, 1 hora após o cancelamento e 90 dias após a conclusão. Cada item enfileirado aceita até 16 tags de 1–64 caracteres e até 4 URLs de webhook; `timeout` permite de 10 a 3.600 segundos por tentativa de execução e o padrão é 3.600. Consulte [Lote](https://docs.aivax.net/pt-br/docs/inference/batch/workflows.md#limits), [Gerações assíncronas](https://docs.aivax.net/pt-br/docs/inference/batch/async-generations.md) e [Testes Agênticos](https://docs.aivax.net/pt-br/docs/inference/agentic-tests.md#pricing-and-limits).

### Configuração de Teste Agêntico

Cada teste aceita até 16 `resources` e 16 `hooks`. Execuções agendadas devem usar uma expressão cron com um intervalo de pelo menos cinco minutos.

### Solicitações Reflex

Cada solicitação aceita até 15.000 documentos candidatos e retorna até 50 resultados classificados em todos os planos.

### Busca na web

Solicitações diretas de API aceitam `topn` de 1 a 25. Consulte [Preços e limites de Busca na Web](https://docs.aivax.net/pt-br/docs/web-foundation/web-search.md#pricing-and-limits).

### Fetch e OCR

Cada item pode ter até 50 MB.

### Memória

O conteúdo de cada memória é limitado a 10 KB. A busca de memória retorna até 10 resultados.

### Importações em lote

Estes limites de importação se aplicam a todos os planos:

| Limite | Valor |
| --- | --- |
| Arquivos por solicitação de importação | 1,000 |
| Tamanho total de importação | 100 MiB/solicitação |
| Tamanho de um único arquivo importado | 10 MiB |

### Sessões do cliente de chat

Dois limites se aplicam a cada sessão do cliente de chat, em todos os canais:

| Limite | Padrão | O que acontece quando é atingido |
|---|---|---|
| `messagesPerHour` | 20 | Novas mensagens daquela sessão são rejeitadas até que a janela de hora permita novamente. |
| `maxMessages` | 500 | A sessão não pode receber mais mensagens, e o usuário deve iniciar uma nova conversa. |

A vida útil da sessão (`expires`) aceita de 600 segundos (10 minutos) a 7.776.000 segundos (90 dias) e o padrão é 3.600 segundos (uma hora). Consulte [Gerenciando Sessões do Cliente de Chat](https://docs.aivax.net/pt-br/docs/inference/chat-clients/managing-sessions.md).

### MCP de Coleções

| Limite | Valor |
| --- | --- |
| Termos de busca por chamada de busca | 10 |
| Caracteres em todos os termos de busca | 500 |
| Caracteres retornados por chamada de obtenção de documento | 100,000 |

### MCP de Documentação

`aivax_search_documentation` aceita no máximo 10 termos de busca e 500 caracteres no total por chamada. Consulte [MCP de Documentação](https://docs.aivax.net/pt-br/docs/mcp-utilities/documentation-mcp.md#pricing-and-limits).

### Filtros de documento

Estes limites se aplicam a cada filtro, incluindo filtros usados pela busca de memória e pelo MCP de Coleções.

| Limite | Valor |
| --- | --- |
| Comprimento do filtro | 2.048 caracteres por string |
| Condições | 32 por string |
| Aninhamento de parênteses e `not` | 8 níveis |
| Valores em uma lista `in` | 100 |
| Comprimento de um valor de texto ou chave de metadados | 256 caracteres |
| Chaves em um caminho de metadados | 8 |
| Comprimento mínimo de `contains` | 3 caracteres |
| Tempo de execução | 10 segundos |

Consulte [Preços e limites de Filtros de documento](https://docs.aivax.net/pt-br/docs/rag/document-filters.md#pricing-and-limits).

### Shell

Estes limites se aplicam a todos os planos. Consulte [Ferramentas integradas e busca na web](#built-in-tools-and-web-search) para o limite de plano por hora.

| Limite | Valor |
| --- | --- |
| Tempo por comando | 60 segundos |
| Saída retornada ao modelo | 4.096 caracteres |
| Upload de arquivo da API Shell | Corpo de solicitação máximo de 100 MB |

### Endpoints de provedor

Seu endpoint deve responder em até 20 segundos, e todo o snapshot deve permanecer em ou abaixo de 3 MiB. Cada preço listado deve ser de no máximo 1.000 USD por milhão de tokens. Consulte [Provedores](https://docs.aivax.net/pt-br/docs/partners/providers.md#pricing-and-limits) para o esquema de nível de preço.

### Cache de definições remotas

Fontes de instruções remotas e listas de ferramentas MCP, instruções de servidor e habilidades remotas são armazenadas em cache por 600 segundos por padrão; `cacheDuration` aceita de 0 a 86.400 segundos. Fontes de função de protocolo são reutilizadas por até 10 minutos e não podem ser configuradas. Consulte [Cache](https://docs.aivax.net/pt-br/docs/inference/chat-completions/caching.md#remote-definitions).

## Permissões diárias de assinatura incluídas

Cada plano inclui permissões diárias separadas para os serviços abaixo. Cada comparação se refere ao mesmo serviço no plano Free. A permissão não utilizada de um serviço não pode cobrir outro.

| Serviço incluído | Free | Pro | Max | Ultimate |
| --- | --- | --- | --- | --- |
| Embeddings de busca e inserção RAG | 10,000 tokens | 25× Free | 500× Free | 2,500× Free |
| Reranking com Reflex | 2,000 tokens de entrada | 4× Free | 20× Free | 50× Free |
| Extração Fetch e OCR | 1,000 PUs | 8× Free | 25× Free | 50× Free |

Buscas RAG e inserções de documentos compartilham a permissão de embedding. Ela não cobre geração de respostas, processamento de mídia, extração, sumarização, classificação ou segmentação.

O uso além de uma permissão é cobrado às tarifas normais; consulte [Preços](https://docs.aivax.net/pt-br/docs/pricing/product-pricing.md). As permissões são reiniciadas diariamente, e o painel mostra o consumo atual. Elas não cobrem inferência de modelo de texto; os modelos de assinatura usam uma [cota mensal](#monthly-subscription-model-quota) separada. Para um passo a passo, consulte [API RAG gratuita na AIVAX Free](https://aivax.net/blog/free-tier-for-rag-reflex-decisions-and-ocr/).

## Cota mensal de modelo de assinatura

Pro, Max e Ultimate incluem uma cota mensal para modelos de assinatura. A cota é renovada um mês após seu primeiro uso em cada ciclo, e todos os modelos de assinatura a compartilham. O Max inclui 5× a cota do Pro, e o Ultimate inclui 10× a cota do Pro. Os [planos de codificação](https://docs.aivax.net/pt-br/docs/pricing/coding-plans.md) têm suas próprias cotas. Para os modelos disponíveis, consulte [Modelos de assinatura](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md).

Os modelos de assinatura são os modelos do catálogo cujos nomes começam com `@aivax-subscription/`. Usá-los nunca debita o saldo da conta; todos os outros modelos são cobrados do saldo normalmente. Para identificá-los, verifique `flags.isSubscription` em `GET /api/v1/information/models.json` ou `_details.provider_model.subscription` em `GET /v1/models`.

Quando a cota está esgotada, ou o plano não tem nenhuma, uma solicitação para um modelo de assinatura retorna `429 Too Many Requests`. Até a cota ser renovada, selecione outro modelo ou faça upgrade do plano.

Em **Uso e limites**, o gráfico de área mostra tokens de entrada e saída diários por modelo de assinatura. A entrada em cache conta uma vez. As barras mostram a porcentagem da cota compartilhada usada desde o início do ciclo. Um dia sem solicitações não adiciona tokens e deixa a porcentagem inalterada. Solicitações sem contagens de tokens ainda contam para a cota.

A resposta de saldo da conta relata a cota como uma porcentagem usada, em um consumo de assinatura do tipo `InferenceMonthly`. Defina `includeDailyUsage=true` para solicitar `subscriptionModelUsage.dailyUsage`. O array `tokens` de cada modelo segue as datas em `days`, onde `usedPercent` é cumulativo. Se `isPartial` for verdadeiro, algumas contagens de tokens estão faltando. Consulte [Obter Saldo da Conta](https://inference.aivax.net/apidocs/llms.txt?endpoint=GET%20%2Fapi%2Fv1%2Finformation%2Fbalance).

## Estimando PUs e tokens

O uso é medido em unidades de processamento (PUs) ou tokens, dependendo do serviço. Os exemplos abaixo ajudam você a estimar o tamanho de uma carga de trabalho. São aproximações (`≈`), não valores garantidos: a quantidade exata é relatada nos campos de uso de cada resposta.

**Unidades de processamento de Fetch e OCR**

| Conteúdo | PUs aproximadas |
| --- | --- |
| Arquivo de texto simples ou Markdown | 0 |
| PDF ou DOCX com texto nativo, 10 páginas | ≈ 1 (mínimo de 1 PU por item) |
| Página web que renderiza em 1 a 3 segundos | ≈ 10–30 (10 PUs por segundo de renderização) |
| Foto ou captura de tela com texto | ≈ 40–50 |
| PDF escaneado, 10 páginas | ≈ 400–500 |

Páginas com camada de texto custam quase nada; páginas escaneadas e imagens passam por OCR e impulsionam o total.

**Tokens**

| Conteúdo | Tokens aproximados |
| --- | --- |
| Consulta de busca RAG, como "como redefino minha senha se perdi o acesso ao meu e-mail?" | ≈ 10–30 |
| Uma página de texto em inglês, cerca de 500 palavras | ≈ 650–750 |
| Fragmento de documento RAG de 1.500 caracteres | ≈ 350–400 |
| Reranking Reflex de 50 candidatos com cerca de 300 tokens cada | ≈ 15.000–16.000, já que a consulta é pontuada com cada candidato |
| Um livro de 300 páginas, cerca de 300 palavras por página | ≈ 110.000–130.000 |

As estimativas de tokens assumem texto em inglês, onde um token tem cerca de quatro caracteres. Outros idiomas, código e JSON geralmente precisam de mais tokens para o mesmo conteúdo. Em conclusões de chat, o histórico da conversa e as instruções do sistema são enviados novamente a cada turno.

## Chaves de API públicas

Chaves públicas têm limites adicionais independentes do plano da conta.

| Escopo | Limites de solicitação |
| --- | --- |
| Por endereço remoto | 3/5s, 20/min, 300/hora, 1,000/dia |
| Global por chave | 10/5s, 60/min, 1,500/hora, 10,000/dia |

| Escopo | Limites de token |
| --- | --- |
| Por endereço remoto | 100,000/5min, 500,000/30min, 2,000,000/6h, 5,000,000/dia |
| Global por chave | 500,000/5min, 2,000,000/30min, 10,000,000/6h, 25,000,000/dia |

Chaves públicas podem ser usadas para conclusões de chat, os endpoints `/api/v1/generations/*`, busca semântica RAG e geração de respostas RAG. Para conclusões de chat, as chaves públicas também exigem um UUID completo de AI Gateway, restringem parâmetros de solicitação e omitem superfícies de ferramentas do lado do servidor. Consulte [Autenticação](https://docs.aivax.net/pt-br/docs/authentication.md).
