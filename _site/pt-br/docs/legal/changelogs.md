Source: https://docs.aivax.net/pt-br/docs/legal/changelogs.html

# Logs de alterações

Alterações nos produtos, serviços e na API pública da AIVAX.

Esta página lista as alterações dos últimos 14 dias. As entradas mais antigas são mantidas no [arquivo de logs de alterações](https://github.com/aivaxlabs/docs/blob/master/archive/changelogs.md).

## Alterações futuras

Alterações anunciadas que entrarão em vigor em uma data futura e podem exigir ação.

Nenhuma alteração futura foi anunciada.

## Sábado, 5 de dezembro de 2026

Alterações:

- **Modelos — MiniMax M4.** Use `@minimax/m4` para raciocínio multimodal com entrada de texto, imagem e vídeo, ou escolha `@aivax-subscription/minimax-m4` para usar a cota de assinatura; consulte [Modelos e nomes de gateways](https://docs.aivax.net/pt-br/docs/inference/ai-gateways/models-and-gateway-names.md) e [Modelos de assinatura](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md).

## Sexta-feira, 4 de dezembro de 2026

Alterações incompatíveis (Breaking changes):

- **Modelos — Router MiniMax latest atualizado.** `@model-router/minimax:latest` agora seleciona o MiniMax M4 em vez do MiniMax M3.1 Flash, com preços e comportamento de modelo diferentes. Use `@minimax/m3.1-flash` para manter o modelo anterior; consulte [Modelos e nomes de gateways](https://docs.aivax.net/pt-br/docs/inference/ai-gateways/models-and-gateway-names.md).

Correções:

- **Inferência — Failover para entradas de arquivo.** A AIVAX pode rotear uma solicitação para outro provedor elegível quando o primeiro não puder aceitar sua entrada de arquivo. Se nenhum puder aceitá-la, o erro identifica a entrada não suportada quando essa razão é conhecida; consulte [Roteamento de provedores](https://docs.aivax.net/pt-br/docs/inference/routing/setup-routing.md).

Alterações:

- **Conta — Uso por chave de API.** Em **Minha conta → Chaves de API**, copie o ID de cada chave e veja o uso cobrado atribuído a ela nas últimas 24 horas e no mês calendário atual; os encargos não atribuídos à chave não estão incluídos. Consulte [Gerenciar chaves](https://docs.aivax.net/pt-br/docs/authentication.md#manage-keys).
- **Planos — Armazenamento do plano Coder.** Os planos Coder Lite e Coder Plus têm cotas de armazenamento separadas em vez de usar a cota do plano Free; uploads além dessas cotas continuam sendo aceitos e não são cobrados separadamente. Consulte [Planos de codificação](https://docs.aivax.net/pt-br/docs/pricing/coding-plans.md).
- **RAG — Limites de documentos por plano.** O plano Pro permite 100× o limite de documento por conta do Free e 50× o limite por coleção do Free; Max e Ultimate não têm limite por conta e permitem 250× e 500× o limite por coleção do Free. Criar um documento após atingir um limite retorna `400 Bad Request`; exclua documentos ou faça upgrade para continuar. Consulte [Planos e limites](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#rag-and-collections).

## Quinta-feira, 3 de dezembro de 2026

Alterações:
- **OAuth — Escolher qual conta autorizar.** Use **Trocar conta** na tela de consentimento para escolher uma conta salva ou fazer login com uma conta diferente. Após o login, você retorna à mesma solicitação de autorização; consulte [OAuth](https://docs.aivax.net/pt-br/docs/oauth.md).

## Quarta-feira, 2 de dezembro de 2026

Alterações incompatíveis (Breaking changes):

- **Clientes de chat — URLs de webhook de mensagens anteriores param de funcionar.** Desde 1º de dezembro, URLs de webhook sem a chave de integração são rejeitados para Telegram, Z-API, Evolution API e Kapso. Copie a URL atual das configurações de integração e atualize-a no provedor, ou use **Atualizar hooks** para o Telegram; consulte [URLs de Webhook](https://docs.aivax.net/pt-br/docs/inference/chat-clients/integrations.md#webhook-urls).
- **Decisões — O catálogo de modelos inclui roteadores automáticos por padrão.** `@aivax/auto` e `@aivax/auto-lite` relatam `null` para os preços de tokens porque o modelo selecionado determina o preço. Se seu cliente exigir preços numéricos, use `?includeRouters=false`; consulte [Decisões Semânticas](https://docs.aivax.net/pt-br/docs/data-processing/decisions.md#discover-models-programmatically).

Correções:

- **Lote — Itens de fluxo de trabalho rejeitados.** Itens rejeitados devido à sua entrada terminam com um erro de execução sem pausar o fluxo de trabalho. Consulte [Fluxos de trabalho em lote](https://docs.aivax.net/pt-br/docs/inference/batch/workflows.md).

## Terça-feira, 1º de dezembro de 2026

Alterações incompatíveis (Breaking changes):

- **Modelos — Nomes de modelos anteriores rejeitados.** Nomes de modelos substituídos no renomeamento de 1º de novembro de 2026, aliases de decisão sem `:latest`, `@x-ai/grok-imagine-pro` e `@microsoft/mai-image-2.5-flash` são agora rejeitados, e gateways de IA salvos que ainda armazenam um nome de modelo de linguagem anterior falham até serem atualizados. Gateways que armazenam um nome de modelo de imagem anterior não podem mais ser salvos, e sua ferramenta de imagem de chat muda para `@black-forest-labs/flux-schnell`; substitua os nomes anteriores pelos retornados pelos catálogos de modelos, conforme mostrado na [entrada de 1º de novembro de 2026](https://github.com/aivaxlabs/docs/blob/master/archive/changelogs.md#sunday-november-1st-2026). Solicitações de fala, transcrição, tempo real e geração de imagem também aceitam apenas o nome público do catálogo.

Correções:

- **Conta — Datas de referência para faturas de uso mensal.** Faturas criadas a partir de um relatório de uso mensal mostram o mês cobrado separadamente das datas de emissão e pagamento.

Alterações:

- **Conta — Faturas para pagamentos offline.** Faturas manuais emitidas para pagamento fora da AIVAX aparecem em **Análises → Faturas** sem um link de pagamento online. Após o registro do pagamento, procure **Recibo** ao lado da fatura.

## Segunda-feira, 30 de novembro de 2026

Alterações incompatíveis (Breaking changes):

- **Modelos — Modelos de assinatura OpenAI removidos.** `@aivax-subscription/gpt-6.2-astra`, `@aivax-subscription/gpt-6.2-sol` e `@aivax-subscription/gpt-6-luna` não estão mais disponíveis; solicitações e gateways de IA salvos que ainda os usam falham até serem atualizados para outro [modelo de assinatura](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md) ou para os modelos integrados `@openai/gpt-6.2-astra`, `@openai/gpt-6.2-sol` e `@openai/gpt-6-luna`.

Correções:

- **Modelos — Busca de modelos Claude.** O **Preenchimento automático** do Avi e o filtro `name` em `GET /api/v1/information/models.json` aceitam `claude-sonnet-5.5` e `claude-sonnet-5-5` para `@anthropic/claude-5.5-sonnet`. Consulte [Modelos e nomes de gateways](https://docs.aivax.net/pt-br/docs/inference/ai-gateways/models-and-gateway-names.md).

Alterações:

- **Conta — Notificações estruturadas.** As notificações agora mostram detalhes estruturados em um modal do painel, que abre automaticamente quando há notificações não lidas. Abrir o modal marca as notificações na lista como lidas.
- **Decisões — Seleção automática de modelo.** Use `@aivax/auto-lite` para o modelo disponível de menor preço que aceite sua entrada, ou `@aivax/auto` para priorizar um preço de entrada próximo a US$ 0,50 por milhão de tokens. O uso segue o preço e a permissão do modelo selecionado. Consulte [Seleção automática de modelo](https://docs.aivax.net/pt-br/docs/data-processing/decisions.md#automatic-model-selection).

## Domingo, 29 de novembro de 2026

Alterações:

- **Modelos — Retentativas de modelos de assinatura.** Quando o provedor que serve modelos de assinatura falha antes de começar a responder, a AIVAX tenta novamente esse provedor antes de retornar o erro, em vez de falhar a solicitação imediatamente. Consulte [Modelos de assinatura](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md).
- **Modelos — Novos modelos de assinatura.** Adiciona `@aivax-subscription/gpt-6.2-astra`, `@aivax-subscription/gpt-6.2-sol` e `@aivax-subscription/gpt-6-luna` ao catálogo de modelos de assinatura. Consulte [Modelos de assinatura](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md).
- **Decisões — Bison 1.** Adiciona `@baseten/bison-1`, com contexto de 32K, entrada de imagem e perguntas de sim/não, múltipla escolha e pontuação. Consulte [Descobrir modelos programaticamente](https://docs.aivax.net/pt-br/docs/data-processing/decisions.md#discover-models-programmatically).
- **Conta — Contagens de tokens para modelos de assinatura.** A página de Uso mostra os tokens de entrada, tokens em cache e tokens de saída de cada modelo junto com sua parte do uso de assinatura quando o provedor relata o uso de tokens.

## Sábado, 28 de novembro de 2026

Alterações incompatíveis (Breaking changes):

- **RAG — Atualizações de documentos aplicam limites de referência e tags.** Atualizar um documento com **Criar ou Atualizar Documento** ou o upload **Indexar Documentos (JSONL)** agora retorna um erro de validação quando sua referência excede 64 caracteres ou tem mais de 128 tags, e um upload com uma linha inválida salva nenhum de seus documentos. Envie a referência e as tags dentro desses limites com cada atualização; consulte [Anatomia de um documento](https://docs.aivax.net/pt-br/docs/rag/documents.md#anatomy-of-a-document).

## Sexta-feira, 27 de novembro de 2026

Alterações incompatíveis (Breaking changes):

- **Planos — Cotasm menores de modelos de assinatura em planos Enterprise.** A cota mensal de modelos de assinatura é reduzida nos planos Pro, Max e Ultimate, efetiva imediatamente para o ciclo atual: cerca de 40% menos no Pro e Max e metade no Ultimate, que agora inclui 10× a cota do Pro (era 12,5×) enquanto o Max ainda inclui 5×. Consulte as estimativas atualizadas em [Modelos de assinatura](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md#available-models). Solicitações acima da nova cota retornam `429 Too Many Requests`; para mais uso de modelos de assinatura, consulte os novos planos de codificação. Consulte [Cota mensal de modelos de assinatura](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#monthly-subscription-model-quota).

Alterações:

- **Planos — Planos de codificação.** Coder Lite (US$ 8/mês) e Coder Plus (US$ 39/mês) incluem 3× e 15× a cota de modelos de assinatura do Pro com limites de inferência mais altos que o Free, sem taxa de serviço em recargas de crédito, e mantêm os limites do Free para outros recursos; assine através da API de assinaturas e leia o tipo de plano em `planType` em `GET /api/v1/accounts`. Consulte [Planos de codificação](https://docs.aivax.net/pt-br/docs/pricing/coding-plans.md).
- **Planos — Contas verificadas.** Contas que tiveram um plano pago, ou que têm pelo menos 30 dias de idade e adicionaram pelo menos US$ 10 em créditos, tornam-se verificadas e obtêm limites de inferência Free mais altos e sem limite de contexto de entrada; `GET /api/v1/accounts` relata `isVerified`. Consulte [Contas verificadas](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#verified-accounts).
- **Documentação — Nova seção de Preços.** Planos e limites, planos de codificação, preços de produtos e Compartilhamento de Dados agora estão agrupados sob [Preços](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md); os endereços de páginas anteriores redirecionam para os novos.
- **Legal — Revisão 1.5 dos Termos de Uso e Política de Privacidade.** Os [Termos de Uso](https://docs.aivax.net/pt-br/docs/legal/terms-of-service.md) agora estabelecem um limite agregado de responsabilidade, estendem a indenização à sua escolha de modelos, provedores e opções de roteamento, e permitem que a AIVAX suspenda o roteamento para um provedor após um incidente de segurança, o que pode tornar os modelos que dependem dele indisponíveis. A [Política de Privacidade](https://docs.aivax.net/pt-br/docs/legal/privacy-policy.md) e os [Processadores de Dados](https://docs.aivax.net/pt-br/docs/legal/third-party-processors.md) declaram que as classificações de manipulação de dados do provedor, como retenção zero de dados, são declaradas por cada provedor.
- **Modelos — Novo modelo de assinatura.** Adiciona `@aivax-subscription/glm-5.4`, o GLM-5.4 da Z.ai, ao catálogo de modelos de assinatura. Consulte [Modelos de assinatura](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md).
- **Planos — Maiores permissões de incorporação RAG.** A permissão diária para incorporações de pesquisa e inserção RAG é agora 25× a permissão do Free no Pro (era 15×), 500× no Max (era 50×) e 2.500× no Ultimate (era 100×); a permissão do Free permanece inalterada. Consulte [Permissões diárias de assinatura incluídas](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#included-daily-subscription-allowances).
- **Planos — Métricas de modelos de assinatura ao vivo.** A [Página de Preços](https://aivax.net/pricing) agora mostra a taxa de transferência, latência, disponibilidade e uso estimado incluído por plano para cada modelo de assinatura nas últimas 24 horas, com uma tendência para cada um, e permite escolher o plano para comparar.

## Quinta-feira, 26 de novembro de 2026

Correções:

- **Inferência — `prompt_tokens` inclui entrada em cache.** Nas conclusões de chat, `usage.prompt_tokens` conta a entrada completa, incluindo `prompt_tokens_details.cached_tokens`, como no formato OpenAI, então `total_tokens` é igual a `prompt_tokens` mais `completion_tokens`. Se você adicionou `cached_tokens` a `prompt_tokens`, pare de adicioná-lo. Consulte [Cache](https://docs.aivax.net/pt-br/docs/inference/chat-completions/caching.md).

Alterações:

- **Modelos — Velocidade de modelos de assinatura.** Modelos de assinatura agora mostram sua taxa de transferência medida (tokens por segundo, incluindo raciocínio) e latência (segundos até o primeiro token) na [Página de Modelos](https://aivax.net/models) e no catálogo de modelos.

## Quarta-feira, 25 de novembro de 2026

Alterações:

- **Inferência — Gerações assíncronas.** Adicione `"async": true` às conclusões de chat, Respostas, Mensagens, processamento de dados, geração de imagem e fala, transcrição, Agentic Test, reranking, busca web e solicitações de busca web para colocá-las em fila: a API responde com HTTP `202` e um ID, e você busca o resultado armazenado ou recebe um webhook quando estiver concluído. Gerencie itens em fila em `/api/v1/async-generations`; solicitações em streaming e chaves de API públicas não podem ser colocadas em fila. Consulte [Gerações assíncronas](https://docs.aivax.net/pt-br/docs/inference/batch/async-generations.md).

## Terça-feira, 24 de novembro de 2026

Alterações incompatíveis (Breaking changes):

- **Geração de imagem — Grok Imagine Pro e MAI-Image-2.5 Flash removidos.** `@x-ai/grok-imagine-pro` e `@microsoft/mai-image-2.5-flash` não estão mais no catálogo. Até 1º de dezembro de 2026, solicitações e gateways que os nomeiam são servidos por `@x-ai/grok-imagine-image-2.0` e `@microsoft/mai-image-2.7-flash`, aos preços desses modelos; atualize-os antes dessa data. Consulte [Geração de imagem](https://docs.aivax.net/pt-br/docs/generations/images.md).

Alterações:

- **Geração de imagem — Novos modelos.** Adiciona `@microsoft/mai-image-2.7` (US$ 0,029 por imagem de saída mais US$ 0,025 por imagem de referência por saída), `@microsoft/mai-image-2.7-flash` (US$ 0,008 mais US$ 0,008), `@bytedance/seedream-5.5` (US$ 0,035 mais US$ 0,008), `@minimax/minimax-h3-image` (US$ 0,004 mais US$ 0,006) e `@minimax/minimax-h3-image-highspeed` (US$ 0,008 mais US$ 0,013). Todos eles suportam edição de imagem de referência. Consulte [Geração de imagem](https://docs.aivax.net/pt-br/docs/generations/images.md).
- **Geração de imagem — Modelos mais antigos descontinuados.** `@microsoft/mai-image-2.6`, `@microsoft/mai-image-2.6-flash` e `@openai/gpt-image-2` agora são marcados como descontinuados. Eles continuam funcionando por enquanto; migre para `@microsoft/mai-image-2.7`, `@microsoft/mai-image-2.7-flash` ou `@openai/gpt-image-2.6-flare`.
- **Geração de imagem — Atualização de preço do Qwen Image 2.1.** `@qwen/qwen-image-2.1` agora custa US$ 0,042 por imagem de saída, abaixo de US$ 0,06, mais US$ 0,035 por imagem de referência por saída, abaixo de US$ 0,13.

## Segunda-feira, 23 de novembro de 2026

Alterações:

- **Inferência — Endpoints de Respostas e Mensagens Anthropic.** Adiciona `POST /v1/responses` (também `/api/v1/responses`), seguindo a especificação Open Responses e compatível com clientes da API de Respostas da OpenAI, e `POST /v1/messages` (também `/api/v1/messages`), compatível com a API de Mensagens da Anthropic, seus SDKs e Claude Code. Ambos aceitam um nome de modelo integrado ou um Gateway de IA como `model`, suportam streaming, ferramentas de função, imagens, arquivos e raciocínio, e são cobrados como conclusões de chat. O endpoint de Respostas é stateless, então envie a conversa completa em `input`. O cabeçalho `x-api-key` também é aceito para autenticação.
- **Observabilidade — Pesquisa de conversas aprimorada.** A pesquisa de texto livre agora pode ser combinada com filtros em `GET /api/v1/conversations`, que também aceita filtros `--id`, `--token` e `--rid` e retorna `conversationToken` e `requestId`. O comando CLI `conversations list` adiciona `--search`, `--id`, `--token` e `--request-id`.

## Sexta-feira, 20 de novembro de 2026

Alterações:

- **Conta — Renovação da cota mensal de modelos de assinatura.** A cota mensal de modelos de assinatura agora se renova um mês após seu primeiro uso em cada ciclo, em vez de no dia 1º de cada mês. `resetAt` na resposta do saldo da conta mostra a próxima renovação.
- **Modelos — Novos modelos de assinatura.** Adiciona `@aivax-subscription/qwen3.8-max`, `@aivax-subscription/step-5-preview` e `@aivax-subscription/grok-4.7` ao catálogo de modelos de assinatura. Consulte [Modelos de assinatura](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md).
- **Gateways de IA — Alternância de acesso à internet para a ferramenta Bash virtual.** As configurações do gateway de IA agora incluem uma opção **Permitir acesso à internet** para a ferramenta Bash virtual, habilitada por padrão. Desative-a para executar comandos totalmente offline.
