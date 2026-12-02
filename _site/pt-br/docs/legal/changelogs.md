Source: https://docs.aivax.net/pt-br/docs/legal/changelogs.html

# Logs de alterações

Alterações nos produtos, serviços e na API pública da AIVAX.

Esta página lista as alterações dos últimos 14 dias. As entradas mais antigas são mantidas no [arquivo de logs de alterações](https://github.com/aivaxlabs/docs/blob/master/archive/changelogs.md).

## Alterações futuras

Alterações anunciadas que entrarão em vigor em uma data futura e podem exigir ação.

Nenhuma alteração futura foi anunciada.

## Wednesday, December 2nd, 2026

Alterações com quebra de compatibilidade (Breaking changes):

- **Decisions — O catálogo de modelos inclui roteadores automáticos por padrão.** `@aivax/auto` e `@aivax/auto-lite` retornam preços de token como `null` porque o modelo selecionado determina o preço. Se seu cliente exigir preços numéricos, use `?includeRouters=false`; consulte [Semantic Decisions](https://docs.aivax.net/pt-br/docs/data-processing/decisions.md#discover-models-programmatically).

## Tuesday, December 1st, 2026

Alterações com quebra de compatibilidade (Breaking changes):

- **Chat clients — URLs de webhook de mensagens anteriores deixam de funcionar.** URLs de webhook sem a chave de integração agora são rejeitados para Telegram, Z-API, Evolution API e Kapso. Copie a URL atual nas configurações de integração e atualize-a no provedor, ou use **Update hooks** para o Telegram; consulte [Webhook URLs](https://docs.aivax.net/pt-br/docs/inference/chat-clients/integrations.md#webhook-urls).
- **Models — Nomes de modelos anteriores rejeitados.** Nomes de modelos substituídos na renomeação de 1º de novembro de 2026, aliases de decisão sem `:latest`, `@x-ai/grok-imagine-pro` e `@microsoft/mai-image-2.5-flash` agora são rejeitados, e gateways de IA salvos que ainda armazenam um nome de modelo de linguagem anterior falham até serem atualizados. Gateways que armazenam um nome de modelo de imagem anterior não podem mais ser salvos, e sua ferramenta de chat de imagens muda para `@black-forest-labs/flux-schnell`; substitua os nomes anteriores pelos retornados pelos catálogos de modelos, conforme mostrado na [entrada de 1º de novembro de 2026](https://github.com/aivaxlabs/docs/blob/master/archive/changelogs.md#sunday-november-1st-2026). Solicitações de fala, transcrição, tempo real e geração de imagens também aceitam apenas o nome público do catálogo.

Correções (Fixes):

- **Account — Datas de referência para faturas de uso mensal.** Faturas criadas a partir de um relatório de uso mensal mostram o mês cobrado separadamente das datas de emissão e pagamento.

Alterações (Changes):

- **Account — Faturas para pagamentos offline.** Faturas manuais emitidas para pagamento fora da AIVAX aparecem em **Analytics → Invoices** sem um link de pagamento online. Após o registro do pagamento, procure por **Receipt** ao lado da fatura.

## Monday, November 30th, 2026

Alterações com quebra de compatibilidade (Breaking changes):

- **Models — Modelos de assinatura OpenAI removidos.** `@aivax-subscription/gpt-6.2-astra`, `@aivax-subscription/gpt-6.2-sol` e `@aivax-subscription/gpt-6-luna` não estão mais disponíveis; solicitações e gateways de IA salvos que ainda os usam falham até serem atualizados para outro [modelo de assinatura](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md) ou para os modelos integrados `@openai/gpt-6.2-astra`, `@openai/gpt-6.2-sol` e `@openai/gpt-6-luna`.

Correções (Fixes):

- **Models — Busca de modelos Claude.** O **Auto fill** do Avi e o filtro `name` em `GET /api/v1/information/models.json` aceitam `claude-sonnet-5.5` e `claude-sonnet-5-5` para `@anthropic/claude-5.5-sonnet`. Consulte [Models and gateway names](https://docs.aivax.net/pt-br/docs/inference/ai-gateways/models-and-gateway-names.md).

Alterações (Changes):

- **Account — Notificações estruturadas.** As notificações agora mostram detalhes estruturados em um modal do painel, que abre automaticamente quando há notificações não lidas. Abrir o modal marca as notificações na lista como lidas.
- **Decisions — Seleção automática de modelo.** Use `@aivax/auto-lite` para o modelo disponível de menor preço que aceite sua entrada, ou `@aivax/auto` para priorizar um preço de entrada próximo a $0,50 por milhão de tokens. O uso segue o preço e a cota do modelo selecionado. Consulte [Seleção automática de modelo](https://docs.aivax.net/pt-br/docs/data-processing/decisions.md#automatic-model-selection).

## Sunday, November 29th, 2026

Alterações (Changes):

- **Models — Retentativas de modelos de assinatura.** Quando o provedor que serve modelos de assinatura falha antes de começar a responder, a AIVAX tenta novamente esse provedor antes de retornar o erro, em vez de falhar a solicitação imediatamente. Consulte [Subscription models](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md).
- **Models — Novos modelos de assinatura.** Adiciona `@aivax-subscription/gpt-6.2-astra`, `@aivax-subscription/gpt-6.2-sol` e `@aivax-subscription/gpt-6-luna` ao catálogo de modelos de assinatura. Consulte [Subscription models](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md).
- **Decisions — Bison 1.** Adiciona `@baseten/bison-1`, com contexto de 32K, entrada de imagem e perguntas de sim/não, múltipla escolha e pontuação. Consulte [Descubra modelos programaticamente](https://docs.aivax.net/pt-br/docs/data-processing/decisions.md#discover-models-programmatically).
- **Account — Contagens de tokens para modelos de assinatura.** A página de Uso mostra os tokens de entrada, tokens em cache e tokens de saída de cada modelo junto com sua parte do uso de assinatura quando o provedor relata o uso de tokens.
- **Plans — Armazenamento do plano Coding.** Coder Lite e Coder Plus agora incluem sua própria cota de armazenamento, 50 MB e 100 MB, respectivamente, em vez da cota Free. O armazenamento além da cota é aceito e não cobrado separadamente.

## Saturday, November 28th, 2026

Alterações com quebra de compatibilidade (Breaking changes):

- **RAG — Atualizações de documentos aplicam limites de referência e tags.** Atualizar um documento com **Create or Update Document** ou o upload **Index Documents (JSONL)** agora retorna um erro de validação quando sua referência excede 64 caracteres ou possui mais de 128 tags, e um upload com uma linha inválida salva nenhum de seus documentos. Envie a referência e as tags dentro desses limites com cada atualização; consulte [Anatomia de um documento](https://docs.aivax.net/pt-br/docs/rag/documents.md#anatomy-of-a-document).

## Friday, November 27th, 2026

Alterações com quebra de compatibilidade (Breaking changes):

- **Plans — Menores cotas de modelos de assinatura em planos Enterprise.** A cota mensal de modelos de assinatura é reduzida em Pro, Max e Ultimate, efetiva imediatamente para o ciclo atual: cerca de 40% menos em Pro e Max e metade em Ultimate, que agora inclui 10× a cota Pro (era 12,5×), enquanto Max ainda inclui 5×. Consulte as estimativas atualizadas em [Subscription models](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md#available-models). Solicitações acima da nova cota retornam `429 Too Many Requests`; para mais uso de modelos de assinatura, consulte os novos planos de codificação. Consulte [Cota mensal de modelos de assinatura](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#monthly-subscription-model-quota).

Alterações (Changes):

- **Plans — Planos Coding.** Coder Lite ($8/mês) e Coder Plus ($39/mês) incluem 3× e 15× a cota de modelos de assinatura Pro, com limites de inferência mais altos que Free, sem taxa de serviço em recargas de crédito e mantendo os limites Free para outros recursos; assine através da API de assinaturas e leia o tipo de plano em `planType` em `GET /api/v1/accounts`. Consulte [Coding plans](https://docs.aivax.net/pt-br/docs/pricing/coding-plans.md).
- **Plans — Contas verificadas.** Contas que tiveram um plano pago, ou que têm pelo menos 30 dias de idade e adicionaram pelo menos $10 em créditos, tornam-se verificadas e obtêm limites de inferência Free mais altos e sem limite de contexto de entrada; `GET /api/v1/accounts` relata `isVerified`. Consulte [Verified accounts](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#verified-accounts).
- **Documentation — Nova seção de Preços.** Planos e limites, planos de codificação, preços de produtos e Compartilhamento de Dados agora estão agrupados sob [Pricing](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md); os endereços de páginas anteriores redirecionam para os novos.
- **Legal — Revisão 1.5 dos Termos de Uso e Política de Privacidade.** Os [Termos de Uso](https://docs.aivax.net/pt-br/docs/legal/terms-of-service.md) agora estabelecem um limite agregado de responsabilidade, estendem a indenização à sua escolha de modelos, provedores e opções de roteamento, e permitem que a AIVAX suspenda o roteamento para um provedor após um incidente de segurança, o que pode tornar os modelos que dependem dele indisponíveis. A [Política de Privacidade](https://docs.aivax.net/pt-br/docs/legal/privacy-policy.md) e os [Processadores de Dados](https://docs.aivax.net/pt-br/docs/legal/third-party-processors.md) declaram que as classificações de manipulação de dados do provedor, como retenção zero de dados, são declaradas por cada provedor.
- **Models — Novo modelo de assinatura.** Adiciona `@aivax-subscription/glm-5.4`, o GLM-5.4 da Z.ai, ao catálogo de modelos de assinatura. Consulte [Subscription models](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md).
- **Plans — Maiores permissões de incorporação RAG.** A cota diária para incorporações de pesquisa e inserção RAG é agora 25× a cota Free em Pro (era 15×), 500× em Max (era 50×) e 2.500× em Ultimate (era 100×); a cota Free permanece inalterada. Consulte [Inclusão de cotas diárias de assinatura](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#included-daily-subscription-allowances).
- **Plans — Métricas de modelos de assinatura ao vivo.** A [Página de Preços](https://aivax.net/pricing) agora mostra a taxa de transferência, latência, disponibilidade e uso estimado incluído por plano para cada modelo de assinatura nas últimas 24 horas, com uma tendência para cada um, e permite escolher o plano para comparar.

## Thursday, November 26th, 2026

Correções (Fixes):

- **Inference — `prompt_tokens` inclui entrada em cache.** Em conclusões de chat, `usage.prompt_tokens` conta a entrada completa, incluindo `prompt_tokens_details.cached_tokens`, como no formato OpenAI, então `total_tokens` é igual a `prompt_tokens` mais `completion_tokens`. Se você adicionou `cached_tokens` a `prompt_tokens`, pare de adicioná-lo. Consulte [Caching](https://docs.aivax.net/pt-br/docs/inference/chat-completions/caching.md).

Alterações (Changes):

- **Models — Velocidade dos modelos de assinatura.** Modelos de assinatura agora mostram sua taxa de transferência medida (tokens por segundo, incluindo raciocínio) e latência (segundos até o primeiro token) na [Página de Modelos](https://aivax.net/models) e no catálogo de modelos.

## Wednesday, November 25th, 2026

Alterações (Changes):

- **Inference — Gerações assíncronas.** Adicione `"async": true` a conclusões de chat, Respostas, Mensagens, processamento de dados, geração de imagem e fala, transcrição, Agentic Test, reranking, web search e web fetch para colocá-los em fila: a API responde com HTTP `202` e um ID, e você busca o resultado armazenado ou recebe um webhook quando terminar. Gerencie itens enfileirados em `/api/v1/async-generations`; solicitações de streaming e chaves de API pública não podem ser enfileiradas. Consulte [Async generations](https://docs.aivax.net/pt-br/docs/inference/batch/async-generations.md).

## Tuesday, November 24th, 2026

Alterações com quebra de compatibilidade (Breaking changes):

- **Image generation — Grok Imagine Pro e MAI-Image-2.5 Flash removidos.** `@x-ai/grok-imagine-pro` e `@microsoft/mai-image-2.5-flash` não estão mais no catálogo. Até 1º de dezembro de 2026, solicitações e gateways que os nomeiam são servidos por `@x-ai/grok-imagine-image-2.0` e `@microsoft/mai-image-2.7-flash`, aos preços desses modelos; atualize-os antes dessa data. Consulte [Image generation](https://docs.aivax.net/pt-br/docs/generations/images.md).

Alterações (Changes):

- **Image generation — Novos modelos.** Adiciona `@microsoft/mai-image-2.7` ($0,029 por imagem de saída mais $0,025 por imagem de referência por saída), `@microsoft/mai-image-2.7-flash` ($0,008 mais $0,008), `@bytedance/seedream-5.5` ($0,035 mais $0,008), `@minimax/minimax-h3-image` ($0,004 mais $0,006) e `@minimax/minimax-h3-image-highspeed` ($0,008 mais $0,013). Todos eles suportam edição de imagem de referência. Consulte [Image generation](https://docs.aivax.net/pt-br/docs/generations/images.md).
- **Image generation — Modelos mais antigos descontinuados.** `@microsoft/mai-image-2.6`, `@microsoft/mai-image-2.6-flash` e `@openai/gpt-image-2` agora são marcados como descontinuados. Eles continuam funcionando por enquanto; migre para `@microsoft/mai-image-2.7`, `@microsoft/mai-image-2.7-flash` ou `@openai/gpt-image-2.6-flare`.
- **Image generation — Atualização de preço do Qwen Image 2.1.** `@qwen/qwen-image-2.1` agora custa $0,042 por imagem de saída, abaixo de $0,06, mais $0,035 por imagem de referência por saída, abaixo de $0,13.

## Monday, November 23rd, 2026

Alterações (Changes):

- **Inference — Endpoints de Respostas e Anthropic Messages.** Adiciona `POST /v1/responses` (também `/api/v1/responses`), seguindo a especificação Open Responses e compatível com clientes da API de Respostas OpenAI, e `POST /v1/messages` (também `/api/v1/messages`), compatível com a API de Mensagens Anthropic, seus SDKs e Claude Code. Ambos aceitam um nome de modelo integrado ou um Gateway de IA como `model`, suportam streaming, ferramentas de função, imagens, arquivos e raciocínio, e são cobrados como conclusões de chat. O endpoint de Respostas é stateless, então envie a conversa completa em `input`. O cabeçalho `x-api-key` também é aceito para autenticação.
- **Observability — Pesquisa de conversas aprimorada.** A pesquisa de texto livre agora pode ser combinada com filtros em `GET /api/v1/conversations`, que também aceita filtros `--id`, `--token` e `--rid` e retorna `conversationToken` e `requestId`. O comando CLI `conversations list` adiciona `--search`, `--id`, `--token` e `--request-id`.

## Friday, November 20th, 2026

Alterações (Changes):

- **Account — Renovação da cota mensal de modelos de assinatura.** A cota mensal de modelos de assinatura agora se renova um mês após seu primeiro uso em cada ciclo, em vez de no dia 1º de cada mês. `resetAt` na resposta do saldo da conta mostra a próxima renovação.
- **Models — Novos modelos de assinatura.** Adiciona `@aivax-subscription/qwen3.8-max`, `@aivax-subscription/step-5-preview` e `@aivax-subscription/grok-4.7` ao catálogo de modelos de assinatura. Consulte [Subscription models](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md).
- **AI gateways — Alternância de acesso à internet para a ferramenta Bash virtual.** As configurações do gateway de IA agora incluem uma opção **Allow internet access** para a ferramenta Bash virtual, ativada por padrão. Desative-a para executar comandos totalmente offline.

## Thursday, November 19th, 2026

Alterações (Changes):

- **RAG — Limites de documentos por conta e por coleção.** Cada plano agora limita o número de documentos armazenados por conta e por coleção: Free 2.000 por conta e 1.000 por coleção, Pro 200.000 e 50.000, Max 250.000 por coleção sem limite de conta, e Ultimate 500.000 por coleção sem limite de conta. Quando um limite é atingido, criar um documento retorna `400 Bad Request`; exclua documentos ou faça upgrade do plano para continuar. Consulte [Plans and Limits](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#rag-and-collections).

## Wednesday, November 18th, 2026

Alterações com quebra de compatibilidade (Breaking changes):

- **Models — Campos de modelos de assinatura.** `GET /api/v1/information/models.json` não retorna mais `pricing[].subscriptionMultiplier` e agora retorna `flags.isSubscription`. Em `GET /v1/models`, `_details.provider_model.subscription_multiplier` é substituído pelo booleano `_details.provider_model.subscription`. Modelos de assinatura retornam arrays de precificação vazios. Atualize clientes que leem os campos removidos para usar os novos; consulte [Models and gateway names](https://docs.aivax.net/pt-br/docs/inference/ai-gateways/models-and-gateway-names.md).
- **Audio transcriptions — Grok STT 1.0 removido.** `@x-ai/grok-stt-1.0` (também aceito como `x-ai/grok-stt-1.0`) chegou ao fim da vida útil e não está mais disponível; solicitações que o nomeiam agora falham. `@x-ai/grok-stt-2.0` o substitui como o modelo padrão de fala para texto ao mesmo preço de $0,10 por hora. Atualize solicitações que nomeiam o modelo antigo para usar `@x-ai/grok-stt-2.0`, ou omita o modelo para usar o padrão; consulte [Audio transcriptions](https://docs.aivax.net/pt-br/docs/generations/audio-transcriptions.md).

Correções (Fixes):

- **Speech — Rótulos de preço no painel.** O painel agora mostra o preço correto para `@elevenlabs/eleven-v3`, `@elevenlabs/eleven-multilingual-v2` e TTS GPT-4o mini.
- **Models — Busca de modelos por ID com prefixo de fornecedor.** O filtro `name` em `GET /api/v1/information/models.json` e o parâmetro `filter` em `GET /v1/models` agora reconhecem nomes como `minimax-m3.1-flash` para `@minimax/m3.1-flash`.

Alterações (Changes):

- **Account — Cota mensal de modelos de assinatura.** Pro, Max e Ultimate agora incluem uma cota mensal para modelos de assinatura, cujos nomes começam com `@aivax-subscription/`. Usar esses modelos nunca debita o saldo da conta. Quando a cota é esgotada, ou o plano não tem nenhuma, solicitações a modelos de assinatura retornam `429 Too Many Requests`. Modelos de assinatura não estão disponíveis quando **Zero data retention providers only** está habilitado. Consulte [Subscription models](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md).
- **Summarization and Extraction — URLs de PDF.** Uma parte `file` agora pode apontar para um URL HTTP(S) público de um PDF.
- **Audio transcriptions — Novos modelos e preço menor do Parakeet.** Adicionado `@nvidia/nemotron-3.5-transcribe` ($0,001 por minuto, gravações de até uma hora, 40 idiomas) e `@qwen/qwen3-asr-1.7b` ($0,027 por hora). `@nvidia/parakeet-tdt-0.6b-v3` agora custa $0,001 por minuto, abaixo de $0,0015.
- **Speech — Speechify Simba 3.5 e preços atualizados.** Adicionado `@speechify/simba-3.5`, um modelo de texto para fala que cobre 48 idiomas, a $0,0075 por 1.000 caracteres. `@fish-audio/drama-3` agora custa $0,01 por 1.000 caracteres, acima de $0,002, e `@elevenlabs/eleven-flash-v2.5` custa $0,02, acima de $0,01.

## Tuesday, November 17th, 2026

Correções (Fixes):

- **Chat clients — Metadados de sessão em integrações de mensagens.** Respostas e mensagens agendadas do WhatsApp, Telegram e outras integrações de mensagens agora carregam os metadados da sessão para servidores MCP, funções de protocolo, workers de gateway e conversas salvas, assim como as sessões de chat web já faziam.
- **Gateways — Chaves de metadados reservadas do MCP.** Chaves de metadados personalizadas começando com `_aiv` não fazem mais chamadas de ferramenta MCP falharem.
- **Tools — Explicações de ferramentas com servidores MCP estritos.** Com explicações de ferramentas habilitadas, servidores MCP e funções de protocolo que rejeitam argumentos desconhecidos agora funcionam conforme esperado. Consulte [Tool explanations](https://docs.aivax.net/pt-br/docs/inference/response-rendering/tool-explanations.md).
- **Models — Busca de modelos com sufixos.** O filtro `name` de `GET /api/v1/information/models.json` agora ignora uma tag de provedor `#` ou um sufixo de variante `:` e retorna o modelo base correspondente.

Alterações (Changes):

- **Models — GPT-6.2 Astra e GPT-6.2 Sol.** Adiciona `@openai/gpt-6.2-astra`, `@openai/gpt-6.2-astra:pro`, `@openai/gpt-6.2-sol` e `@openai/gpt-6.2-sol:pro`, com raciocínio, entrada de imagem e arquivo, chamada de ferramentas e saída estruturada. `@model-router/openai:frontier` agora roteia para `@openai/gpt-6.2-astra` em vez de `@openai/gpt-6-astra`; selecione `@openai/gpt-6-astra` diretamente para manter o modelo anterior.
- **Decisions — Liquid d1.2 e d1.2-ultra.** Adiciona `@liquid/d1.2` e `@liquid/d1.2-ultra`, com contexto de 64K, entrada de imagem e perguntas de sim/não, múltipla escolha e pontuação. `@liquid/d:latest` agora resolve para `@liquid/d1.2` em vez de `@liquid/d1.1`. Verifique os preços na [lista de modelos de decisão](https://docs.aivax.net/pt-br/docs/data-processing/decisions.md#discover-models-programmatically).
- **Gateways — Metadados em toda solicitação MCP.** A AIVAX agora envia o contexto de chamada e metadados personalizados em `params._meta` de toda solicitação a um servidor MCP, incluindo `initialize`, `tools/list`, `skills/list` e `resources/read`, não apenas `tools/call`. Consulte [Metadata sent with MCP requests](https://docs.aivax.net/pt-br/docs/tools/mcp.md#metadata-sent-with-mcp-requests).
- **Chat clients — Raciocínio e atividade de ferramentas no chat hospedado.** O chat web hospedado agora mostra raciocínio e chamadas de ferramentas em blocos recolhíveis, ocultos quando a **Visibilidade de chamada de ferramenta** (`showToolCalls`) está desligada. Consulte [Publish the hosted chat](https://docs.aivax.net/pt-br/docs/inference/chat-clients/web-client.md#publish-the-hosted-chat) e [Tool explanations](https://docs.aivax.net/pt-br/docs/inference/response-rendering/tool-explanations.md).

## Monday, November 16th, 2026

Correções (Fixes):

- **Account — Recargas pagas com método de pagamento salvo.** Adicionar créditos não abre mais uma aba de navegador vazia quando um método de pagamento salvo liquida o pagamento imediatamente. O painel confirma o pagamento.

Alterações (Changes):

- **Account — Impostos brasileiros sobre pagamentos.** Novos pagamentos, incluindo recargas de crédito e assinaturas, agora incluem impostos brasileiros adicionados sobre o valor devido. O painel mostra o total antes de você confirmar, e os recibos listam cada imposto. Consulte [Taxes on payments](https://docs.aivax.net/pt-br/docs/pricing/product-pricing.md#taxes-on-payments).
- **Account — Faturas de serviço.** Faturas de serviço (nota fiscal de serviços) podem ser baixadas na aba Invoices de Analytics, e você é notificado quando uma é emitida. Os dados de uso retornam o link em `serviceInvoiceLocation`.
- **Decisions — Entrada de conversa e mídia.** Solicitações de decisão agora aceitam `input`, um array de mensagens de conversa, em vez de `state`. Partes de imagem, áudio, vídeo e documento são avaliadas em modelos que as suportam. Consulte [Send media](https://docs.aivax.net/pt-br/docs/data-processing/decisions.md#send-media).
- **Routing — Etapas auxiliares em provedores de retenção zero de dados.** Moderação de conteúdo, roteador de complexidade, reescrita de consulta RAG, resumos de áudio do cliente de chat, instruções de voz de fala e Media Injector agora sempre executam em provedores de retenção zero de dados. Consulte [Zero data retention providers only](https://docs.aivax.net/pt-br/docs/inference/routing/zdr.md).
- **Analytics — Totais de pagamento no relatório mensal.** O relatório mensal agora soma os pagamentos confirmados no mês, com seus impostos e taxas, retornados em `payments` por Get Monthly Usage Report.
- **RAG — Reranker Reflex v1.5.** O endpoint de rerank aceita `@aivax/reflex-v1.5`, uma opção de maior precisão para `@aivax/reflex-v1`. Ele classifica até 15.000 documentos por solicitação, retorna até 50 resultados e custa $0,015 por 1M de tokens de entrada. Consulte [Reranking](https://docs.aivax.net/pt-br/docs/rag/reranking.md).

## Friday, November 13th, 2026

Alterações com quebra de compatibilidade (Breaking changes):

- **Chat clients — `allowedFrameOrigins` removido.** A opção obsoleta `allowedFrameOrigins` do cliente de chat não é mais retornada quando você lê um cliente de chat. Solicitações que ainda a enviam continuam funcionando, e o valor é ignorado. Consulte [Publish the hosted chat](https://docs.aivax.net/pt-br/docs/inference/chat-clients/web-client.md#publish-the-hosted-chat).

Correções (Fixes):

- **Batch — Trabalhos retomam após o limite diário de itens.** Trabalhos pausados pelo limite diário de itens do plano agora retomam automaticamente após a reinicialização do limite. Consulte [Batch and Agentic Tests limits](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#batch-and-agentic-tests).
- **Chat clients — Contagem de tokens de sessão após Send Prompt.** Sessões que recebem mensagens através do Send Prompt agora relatam sua contagem de tokens na listagem de sessões.

Alterações (Changes):

- **Chat clients — Inserir mensagens em uma sessão.** O novo endpoint `POST /api/v1/web-chat-client/<chat-client-id>/sessions/insert-message` anexa mensagens de usuário, assistente ou ferramenta a uma sessão ativa, identificada por `sessionId` ou `tag`, sem executar inferência. As mensagens inseridas são usadas como contexto pela próxima prompt.

## Thursday, November 12th, 2026

Alterações com quebra de compatibilidade (Breaking changes):

- **Image generation — DreamShaper 8 LCM removido.** `@lykon/dreamshaper-8-lcm` não está mais disponível, e solicitações que o nomeiam são rejeitadas. Escolha outro modelo de texto para imagem, como `@black-forest-labs/flux-schnell`. Consulte [Image generation](https://docs.aivax.net/pt-br/docs/generations/images.md).

Alterações (Changes):

- **Chat clients — Contexto descartável no Send Prompt.** Send Prompt aceita um novo campo `context` com partes de conteúdo de texto ou compatíveis com OpenAI, incluindo imagens, áudio, vídeo e arquivos. O contexto se aplica apenas a essa solicitação e não é salvo no histórico da sessão. Consulte [Add disposable context to the last user message](https://docs.aivax.net/pt-br/docs/inference/chat-clients/web-client.md#add-disposable-context-to-the-last-user-message).
- **Image generation — GPT Image 2.6 Flare e Sunburst.** Adiciona `@openai/gpt-image-2.6-flare`, para geração rápida, e `@openai/gpt-image-2.6-sunburst`, para composições detalhadas. Ambos suportam edição de imagem de referência e são precificados em $0,025 por imagem de saída mais $0,025 por imagem de referência por saída.
- **Image generation — Modelos mais antigos descontinuados.** `@openai/gpt-image-2.5-flare`, `@openai/gpt-image-2.5-sunburst` e `@openai/gpt-image-1-mini` agora são marcados como descontinuados. Eles continuam funcionando por enquanto; migre para `@openai/gpt-image-2.6-flare`, `@openai/gpt-image-2.6-sunburst` ou `@openai/gpt-image-2`.
- **Image generation — Preços menores.** `@bytedance/seedream-5-pro` agora custa $0,035 por imagem de saída, abaixo de $0,09, e `@recraft/recraft-v4.1-flash` custa $0,007, abaixo de $0,008.

## Wednesday, November 11th, 2026

Correções (Fixes):

- **Account — Recargas de crédito adicionam o valor escolhido ao saldo.** Uma recarga agora adiciona exatamente o valor que você escolhe ao seu saldo; as taxas são cobradas separadamente. Consulte [Credit top-ups](https://docs.aivax.net/pt-br/docs/pricing/product-pricing.md#credit-top-ups).

Alterações (Changes):

- **Dashboard — Página inicial redesenhada.** A página inicial do painel agora mostra seu saldo de crédito, tendências de uso das últimas 24 horas a 90 dias e atalhos para os principais produtos.
- **AI Gateways — Novos eventos de worker `tool.fetched` e `message.completed`.** Workers de gateway agora recebem `tool.fetched` após uma ferramenta do lado do servidor retornar seu resultado, e podem manter, bloquear ou substituir esse resultado com uma ação `tool.fetched.response`. Workers também recebem `message.completed` após cada inferência terminar, com as mensagens, erros e uso. Consulte [Gateway Workers](https://docs.aivax.net/pt-br/docs/inference/workers.md).
- **Account — Sem taxa de serviço em recargas de crédito para Pro, Max e Ultimate.** Adicionar créditos no Pro, Max e Ultimate não inclui mais a taxa de serviço. Consulte [Credit top-ups](https://docs.aivax.net/pt-br/docs/pricing/product-pricing.md#credit-top-ups).
- **Account — Teto diário na comissão de inferência.** A comissão de inferência do plano na inferência de modelos integrados é agora limitada a $1,50 por dia no Free, $1,20 no Pro e $1,00 no Max. Após atingir o teto, a inferência de modelos naquele dia é cobrada apenas às taxas do modelo. Consulte [Plan multipliers](https://docs.aivax.net/pt-br/docs/pricing/product-pricing.md#plan-multipliers).
