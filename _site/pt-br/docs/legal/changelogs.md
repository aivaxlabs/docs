Source: https://docs.aivax.net/pt-br/docs/legal/changelogs.html

# Logs de alterações

Alterações nos produtos, serviços e na API pública da AIVAX.

Esta página lista as alterações dos últimos 14 dias. As entradas mais antigas são mantidas no [arquivo de logs de alterações](https://github.com/aivaxlabs/docs/blob/master/archive/changelogs.md).

## Alterações futuras

Alterações anunciadas que entrarão em vigor em uma data futura e podem exigir ação.

Nenhuma alteração futura foi anunciada.

## Quinta-feira, 10 de dezembro de 2026

Alterações com impacto (Breaking changes):

- **Catálogo de modelos — Sinalizador gratuito legado e grupo de limite de taxa removidos.** O catálogo de modelos não inclui mais `flags.isFree` ou `rateLimitGroup`. Para identificar uma oferta gratuita, verifique a camada de preço aplicável de um provedor disponível para preços explícitos de entrada e saída zero e sem preços de entrada em cache ou áudio não nulos.

Alterações:

- **Modelos — Roteamento por assinatura Pareto.** `@aivax-subscription/pareto-high` prioriza capacidade e `@aivax-subscription/pareto-low` prioriza eficiência de custo; após esta atualização de roteamento, qualquer um dos aliases pode selecionar um modelo de assinatura diferente para a mesma solicitação. Se você precisar de um modelo específico, use seu ID de modelo em vez do alias. Consulte [Modelos de assinatura](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md).

- **Inferência — Ofertas de modelos gratuitos.** As rotas de provedor com preço zero permanecem listadas, e o console marca os modelos com oferta gratuita. Solicitações roteadas para uma camada de preço zero estão sujeitas a 10% do limite de taxa de solicitação usual.

- **Parceiros — Ofertas de provedores.** Provedores de inferência interessados em oferecer modelos podem entrar em contato com a AIVAX para uma revisão de integração. O [Guia de provedores](https://docs.aivax.net/pt-br/docs/partners/providers.md) descreve como se inscrever e o que o catálogo deve conter; inscrever-se não ativa o roteamento.

- **Geração de imagens — Limites de referência específicos do modelo.** O catálogo de modelos informa `maxReferenceImages` para ajudar os clientes a permanecerem dentro do limite de imagens de referência suportado por cada modelo. Consulte [Limites de geração de imagens](https://docs.aivax.net/pt-br/docs/generations/images.md#pricing-limits-and-errors).
- **Geração de imagens — Novos modelos.** Nano Banana 3, FLUX 3.1 Image, Stable Diffusion 3.5 Large, Stable Image Core e Lightning Image Turbo estão disponíveis para geração de imagens. Consulte [Geração de imagens](https://docs.aivax.net/pt-br/docs/generations/images.md).
- **Transcrição de áudio — Novos modelos.** Use MAI-Transcribe 2.5, Cohere Transcribe 2, Transcribe 2 Nano e Whisper Large V3 Turbo para transcrição de áudio. Consulte [Transcrição de áudio](https://docs.aivax.net/pt-br/docs/generations/audio-transcriptions.md).
- **Síntese de fala — Novos modelos.** Use AssemblyAI TTS 1.1, Qwen3 TTS 1.7B, Qwen Audio 3.1 TTS Plus, MAI Voice 2.1 e 2.1 Flash, Deepgram Flux TTS e Aura 2, e MiniMax Speech 2.8 HD e Turbo. Consulte [Síntese de fala](https://docs.aivax.net/pt-br/docs/generations/speech.md).

## Wednesday, December 9th, 2026

Wednesday, December 9th, 2026

Alterações com impacto (Breaking changes):

- **Modelos — Step 5 Preview removido dos modelos de assinatura.** `@aivax-subscription/step-5-preview` não está mais no catálogo de modelos de assinatura e solicitações que o nomeiam são rejeitadas. Use `@aivax-subscription/qwen4-max`, que compartilha a mesma cota mensal, ou outro modelo de assinatura; `@stepfun/step-5` permanece disponível como um modelo integrado regular cobrado pelo saldo da conta. Consulte [Modelos de assinatura](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md).

Correções:

- **Modelos — Limites de saída para modelos de assinatura.** O catálogo de modelos informa a janela total como 500.000 tokens de entrada mais o orçamento de saída do modelo. A saída é limitada a 262.144 tokens por geração, ou ao limite de saída inferior do modelo. Consulte [Modelos de assinatura](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md).

Alterações:

- **Console — Status de verificação da conta.** Verifique se sua conta está verificada em **Minha conta → Informações da conta → Verificação da conta**. Consulte [Contas verificadas](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#verified-accounts) para elegibilidade.

- **Parceiros — Contas de cliente gerenciadas.** Parceiros autorizados podem revisar o status da conta do cliente, gerenciar planos, revisar relatórios e faturas, e ganhar comissões sobre assinaturas pagas elegíveis enquanto os clientes retêm a propriedade. Compras ou alterações de plano pago iniciadas pelo parceiro podem cobrar o método de pagamento salvo do cliente; consulte [Parceiros](https://docs.aivax.net/pt-br/docs/partners/partners.md).
- **Legal — Termos de Uso e Política de Privacidade atualizados (Revisão 1.6).** Adicionadas cláusulas cobrindo Parceiros AIVAX, contas de cliente gerenciadas, gerenciamento de assinatura e desvinculação. Consulte [Termos de Uso](https://docs.aivax.net/pt-br/docs/legal/terms-of-service.md) e [Política de Privacidade](https://docs.aivax.net/pt-br/docs/legal/privacy-policy.md).
- **Modelos — Qwen 4 Max em modelos de assinatura.** Use `@aivax-subscription/qwen4-max` para executar o Qwen 4 Max na cota de modelo de assinatura mensal do plano em vez do saldo da conta. Ele compartilha a cota com os outros modelos de assinatura; consulte [Modelos de assinatura](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md).
- **Faturamento — Crédito de boas-vindas para novos assinantes.** Após a confirmação da sua primeira assinatura paga da AIVAX, US$ 1,00 são adicionados ao seu saldo da conta para uso. O crédito não é cobrado e não gera uma fatura de serviço; consulte [Crédito de boas-vindas por assinatura](https://docs.aivax.net/pt-br/docs/pricing/product-pricing.md#subscription-welcome-credit).
- **Faturamento — Valor mínimo de recarga de crédito.** O valor mínimo agora é o equivalente em USD de R$ 5,00 antes de taxas e impostos, em vez de um valor fixo de US$ 3,00. O painel mostra o valor mínimo atual; consulte [Recargas de crédito](https://docs.aivax.net/pt-br/docs/pricing/product-pricing.md#credit-top-ups).
- **Inferência — Mais opções de roteamento.** A página Modelos mostra as rotas disponíveis e os preços por token para os modelos suportados. Algumas rotas do Gemini cobram por tokens de entrada, incluindo entrada em cache, sem cobrança por tokens de saída; consulte [Provedores especiais](https://docs.aivax.net/pt-br/docs/inference/routing/special-providers.md) para saber como selecionar uma rota.

## Sunday, December 6th, 2026

Sunday, December 6th, 2026

Alterações com impacto (Breaking changes):

- **Decisões — Julia-1 removido.** `@supersonic-labs/julia-1` e seu alias `@supersonic-labs/julia:latest` não estão mais no catálogo de decisões semânticas, e solicitações que os nomeiam são rejeitadas. Selecione outro modelo em `GET /api/v1/information/decisions-models.json`, ou envie `@aivax/auto-lite` para seleção automática; consulte [Decisões Semânticas](https://docs.aivax.net/pt-br/docs/data-processing/decisions.md).
- **Planos — Cota diária de decisão semântica removida.** As decisões semânticas agora são cobradas nas taxas normais por token de entrada em todos os planos, e nenhum modelo de decisão reporta `subscriptionUsage: true`. As cotas diárias para embeddings de RAG, reranking Reflex e extração Fetch e OCR permanecem inalteradas; consulte [Cotas de assinatura diárias incluídas](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#included-daily-subscription-allowances).

Alterações:

- **Modelos — Qwen4 35B A3B.** Use `@qwen/qwen4-35b-a3b` para raciocínio multimodal com entrada de texto, imagem e vídeo e uma janela de contexto de 1M de tokens; consulte [Nomes de modelos e gateways](https://docs.aivax.net/pt-br/docs/inference/ai-gateways/models-and-gateway-names.md).

## Saturday, December 5th, 2026

Saturday, December 5th, 2026

Alterações:

- **Modelos — MiniMax M4.** Use `@minimax/m4` para raciocínio multimodal com entrada de texto, imagem e vídeo, ou escolha `@aivax-subscription/minimax-m4` para usar a cota de assinatura; consulte [Nomes de modelos e gateways](https://docs.aivax.net/pt-br/docs/inference/ai-gateways/models-and-gateway-names.md) e [Modelos de assinatura](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md).

## Friday, December 4th, 2026

Friday, December 4th, 2026

Alterações com impacto (Breaking changes):

- **Modelos — Router latest do MiniMax atualizado.** `@model-router/minimax:latest` agora seleciona o MiniMax M4 em vez do MiniMax M3.1 Flash, com preços e comportamento de modelo diferentes. Use `@minimax/m3.1-flash` para manter o modelo anterior; consulte [Nomes de modelos e gateways](https://docs.aivax.net/pt-br/docs/inference/ai-gateways/models-and-gateway-names.md).

Correções:

- **Inferência — Failover para entradas de arquivo.** A AIVAX pode rotear uma solicitação para outro provedor elegível quando o primeiro não puder aceitar sua entrada de arquivo. Se nenhum puder aceitá-la, o erro identifica a entrada não suportada quando essa razão é conhecida; consulte [Roteamento de provedores](https://docs.aivax.net/pt-br/docs/inference/routing/setup-routing.md).

Alterações:

- **Conta — Uso por chave de API.** Em **Minha conta → Chaves de API**, copie o ID de cada chave e veja o uso cobrado atribuído a ela nas últimas 24 horas e no mês calendário atual; cobranças não atribuídas à chave não estão incluídas. Consulte [Gerenciar chaves](https://docs.aivax.net/pt-br/docs/authentication.md#manage-keys).
- **Planos — Armazenamento do plano Coder.** Coder Lite e Coder Plus têm cotas de armazenamento separadas em vez de usar a cota do plano Free; uploads além dessas cotas continuam sendo aceitos e não são cobrados separadamente. Consulte [Planos de codificação](https://docs.aivax.net/pt-br/docs/pricing/coding-plans.md).
- **RAG — Limites de documentos por plano.** Pro permite 100× o limite de documento por conta Free e 50× o limite por coleção Free; Max e Ultimate não têm limite por conta e permitem 250× e 500× o limite por coleção Free. Criar um documento após atingir um limite retorna `400 Bad Request`; exclua documentos ou faça upgrade para continuar. Consulte [Planos e limites](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#rag-and-collections).

## Thursday, December 3rd, 2026

Thursday, December 3rd, 2026

Alterações:
- **OAuth — Escolha qual conta autorizar.** Use **Trocar conta** na tela de consentimento para escolher uma conta salva ou fazer login com uma conta diferente. Após o login, você retorna à mesma solicitação de autorização; consulte [OAuth](https://docs.aivax.net/pt-br/docs/oauth.md).

## Wednesday, December 2nd, 2026

Wednesday, December 2nd, 2026

Alterações com impacto (Breaking changes):

- **Clientes de chat — URLs de webhook de mensagens anteriores param de funcionar.** Desde 1º de dezembro, URLs de webhook sem a chave de integração são rejeitados para Telegram, Z-API, Evolution API e Kapso. Copie o URL atual das configurações de integração e atualize-o no provedor, ou use **Atualizar hooks** para o Telegram; consulte [URLs de Webhook](https://docs.aivax.net/pt-br/docs/inference/chat-clients/integrations.md#webhook-urls).
- **Decisões — O catálogo de modelos inclui roteadores automáticos por padrão.** `@aivax/auto` e `@aivax/auto-lite` relatam `null` para preços de tokens porque o modelo selecionado determina o preço. Se seu cliente exigir preços numéricos, use `?includeRouters=false`; consulte [Decisões Semânticas](https://docs.aivax.net/pt-br/docs/data-processing/decisions.md#discover-models-programmatically).

Correções:

- **Lotes — Itens de fluxo de trabalho rejeitados.** Itens rejeitados devido à sua entrada terminam com um erro de execução sem pausar o fluxo de trabalho. Consulte [Fluxos de trabalho em lote](https://docs.aivax.net/pt-br/docs/inference/batch/workflows.md).

## Tuesday, December 1st, 2026

Tuesday, December 1st, 2026

Alterações com impacto (Breaking changes):

- **Modelos — Nomes de modelos anteriores rejeitados.** Nomes de modelos substituídos na renomeação de 1º de novembro de 2026, aliases de decisão sem `:latest`, `@x-ai/grok-imagine-pro` e `@microsoft/mai-image-2.5-flash` agora são rejeitados, e gateways de IA salvos que ainda armazenam um nome de modelo de linguagem anterior falham até serem atualizados. Gateways que armazenam um nome de modelo de imagem anterior não podem mais ser salvos, e sua ferramenta de imagem de chat muda para `@black-forest-labs/flux-schnell`; substitua os nomes anteriores pelos retornados pelos catálogos de modelos, conforme mostrado na [entrada de 1º de novembro de 2026](https://github.com/aivaxlabs/docs/blob/master/archive/changelogs.md#sunday-november-1st-2026). Solicitações de fala, transcrição, tempo real e geração de imagens também aceitam apenas o nome do catálogo público.

Correções:

- **Conta — Datas de referência para faturas de uso mensal.** Faturas criadas a partir de um relatório de uso mensal mostram o mês cobrado separadamente das datas de emissão e pagamento.

Alterações:

- **Conta — Faturas para pagamentos offline.** Faturas manuais emitidas para pagamento fora da AIVAX aparecem em **Análises → Faturas** sem um link de pagamento online. Após o registro do pagamento, procure **Recibo** ao lado da fatura.

## Monday, November 30th, 2026

Monday, November 30th, 2026

Alterações com impacto (Breaking changes):

- **Modelos — Modelos de assinatura OpenAI removidos.** `@aivax-subscription/gpt-6.2-astra`, `@aivax-subscription/gpt-6.2-sol` e `@aivax-subscription/gpt-6-luna` não estão mais disponíveis; solicitações e gateways de IA salvos que ainda os usam falham até serem atualizados para outro [modelo de assinatura](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md) ou para os modelos integrados `@openai/gpt-6.2-astra`, `@openai/gpt-6.2-sol` e `@openai/gpt-6-luna`.

Correções:

- **Modelos — Busca de modelos Claude.** O **Preenchimento automático** do Avi e o filtro `name` em `GET /api/v1/information/models.json` aceitam `claude-sonnet-5.5` e `claude-sonnet-5-5` para `@anthropic/claude-5.5-sonnet`. Consulte [Nomes de modelos e gateways](https://docs.aivax.net/pt-br/docs/inference/ai-gateways/models-and-gateway-names.md).

Alterações:

- **Conta — Notificações estruturadas.** As notificações agora mostram detalhes estruturados em um modal do painel, que abre automaticamente quando há notificações não lidas. Abrir o modal marca as notificações na lista como lidas.
- **Decisões — Seleção automática de modelo.** Use `@aivax/auto-lite` para o modelo disponível de menor preço que aceite sua entrada, ou `@aivax/auto` para priorizar um preço de entrada próximo a US$ 0,50 por milhão de tokens. O uso segue a precificação e a cota do modelo selecionado. Consulte [Seleção automática de modelo](https://docs.aivax.net/pt-br/docs/data-processing/decisions.md#automatic-model-selection).

## Sunday, November 29th, 2026

Sunday, November 29th, 2026

Alterações:

- **Modelos — Retentativas de modelos de assinatura.** Quando o provedor que serve modelos de assinatura falha antes de começar a responder, a AIVAX tenta novamente esse provedor antes de retornar o erro, em vez de falhar a solicitação imediatamente. Consulte [Modelos de assinatura](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md).
- **Modelos — Novos modelos de assinatura.** Adiciona `@aivax-subscription/gpt-6.2-astra`, `@aivax-subscription/gpt-6.2-sol` e `@aivax-subscription/gpt-6-luna` ao catálogo de modelos de assinatura. Consulte [Modelos de assinatura](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md).
- **Decisões — Bison 1.** Adiciona `@baseten/bison-1`, com contexto de 32K, entrada de imagem e perguntas sim/não, múltipla escolha e pontuação. Consulte [Descobrir modelos programaticamente](https://docs.aivax.net/pt-br/docs/data-processing/decisions.md#discover-models-programmatically).
- **Conta — Contagens de tokens para modelos de assinatura.** A página de Uso mostra os tokens de entrada, tokens em cache e tokens de saída de cada modelo junto com sua parte do uso de assinatura quando o provedor relata o uso de tokens.

## Saturday, November 28th, 2026

Saturday, November 28th, 2026

Alterações com impacto (Breaking changes):

- **RAG — Atualizações de documentos impõem limites de referência e tag.** Atualizar um documento com **Criar ou Atualizar Documento** ou o upload **Indexar Documentos (JSONL)** agora retorna um erro de validação quando sua referência excede 64 caracteres ou tem mais de 128 tags, e um upload com uma linha inválida salva nenhum de seus documentos. Envie a referência e as tags dentro desses limites com cada atualização; consulte [Anatomia de um documento](https://docs.aivax.net/pt-br/docs/rag/documents.md#anatomy-of-a-document).

## Friday, November 27th, 2026

Friday, November 27th, 2026

Alterações com impacto (Breaking changes):

- **Planos — Cotras menores de modelos de assinatura em planos Enterprise.** A cota mensal de modelos de assinatura é reduzida em Pro, Max e Ultimate, efetiva imediatamente para o ciclo atual: cerca de 40% menos em Pro e Max e metade em Ultimate, que agora inclui 10× a cota de Pro (era 12,5×) enquanto Max ainda inclui 5×. Consulte as estimativas atualizadas em [Modelos de assinatura](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md#available-models). Solicitações acima da nova cota retornam `429 Too Many Requests`; para mais uso de modelos de assinatura, consulte os novos planos de codificação. Consulte [Cota mensal de modelo de assinatura](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#monthly-subscription-model-quota).

Alterações:

- **Planos — Planos de codificação.** Coder Lite ($8/mês) e Coder Plus ($39/mês) incluem 3× e 15× a cota de modelo de assinatura Pro com limites de inferência mais altos que o Free, sem taxa de serviço em recargas de crédito, e mantêm os limites do Free para outros recursos; assine através da API de assinaturas e leia o tipo de plano em `planType` em `GET /api/v1/accounts`. Consulte [Planos de codificação](https://docs.aivax.net/pt-br/docs/pricing/coding-plans.md).
- **Planos — Contas verificadas.** Contas que tiveram um plano pago, ou que têm pelo menos 30 dias de idade e adicionaram pelo menos US$ 10 em créditos, tornam-se verificadas e obtêm limites de inferência Free mais altos e sem limite de contexto de entrada; `GET /api/v1/accounts` relata `isVerified`. Consulte [Contas verificadas](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#verified-accounts).
- **Documentação — Nova seção de Preços.** Planos e limites, planos de codificação, preços de produtos e Compartilhamento de Dados agora estão agrupados sob [Preços](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md); os endereços de páginas anteriores redirecionam para os novos.
- **Legal — Revisão 1.5 dos Termos de Uso e Política de Privacidade.** Os [Termos de Uso](https://docs.aivax.net/pt-br/docs/legal/terms-of-service.md) agora estabelecem um limite agregado de responsabilidade, estendem a indenização à sua escolha de modelos, provedores e opções de roteamento, e permitem que a AIVAX suspenda o roteamento para um provedor após um incidente de segurança, o que pode tornar os modelos que dependem dele indisponíveis. A [Política de Privacidade](https://docs.aivax.net/pt-br/docs/legal/privacy-policy.md) e os [Processadores de Dados](https://docs.aivax.net/pt-br/docs/legal/third-party-processors.md) afirmam que as classificações de manipulação de dados do provedor, como retenção zero de dados, são declaradas por cada provedor.
- **Modelos — Novo modelo de assinatura.** Adiciona `@aivax-subscription/glm-5.4`, o GLM-5.4 da Z.ai, ao catálogo de modelos de assinatura. Consulte [Modelos de assinatura](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md).
- **Planos — Cotas maiores de embedding de RAG.** A cota diária para embeddings de pesquisa e inserção de RAG agora é 25× a cota Free em Pro (era 15×), 500× em Max (era 50×) e 2.500× em Ultimate (era 100×); a cota Free permanece inalterada. Consulte [Cotas de assinatura diárias incluídas](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#included-daily-subscription-allowances).
- **Planos — Métricas de modelo de assinatura ao vivo.** A [Página de Preços](https://aivax.net/pricing) agora mostra a taxa de transferência, latência, disponibilidade e uso estimado incluído por plano para cada modelo de assinatura nas últimas 24 horas, com uma tendência para cada um, e permite que você escolha o plano para comparar.

## Thursday, November 26th, 2026

Thursday, November 26th, 2026

Correções:

- **Inferência — `prompt_tokens` inclui entrada em cache.** Nas conclusões de chat, `usage.prompt_tokens` conta a entrada completa, incluindo `prompt_tokens_details.cached_tokens`, como no formato OpenAI, então `total_tokens` é igual a `prompt_tokens` mais `completion_tokens`. Se você adicionou `cached_tokens` a `prompt_tokens`, pare de adicioná-lo. Consulte [Cache](https://docs.aivax.net/pt-br/docs/inference/chat-completions/caching.md).

Alterações:

- **Modelos — Velocidade dos modelos de assinatura.** Os modelos de assinatura agora mostram sua taxa de transferência medida (tokens por segundo, incluindo raciocínio) e latência (segundos até o primeiro token) na [Página de Modelos](https://aivax.net/models) e no catálogo de modelos.

## Wednesday, November 25th, 2026

Wednesday, November 25th, 2026

Alterações:

- **Inferência — Gerações assíncronas.** Adicione `"async": true` às conclusões de chat, Respostas, Mensagens, processamento de dados, geração de imagem e fala, transcrição, Agentic Test, reranking, pesquisa web e solicitações de busca web para colocá-las em fila: a API responde com HTTP `202` e um ID, e você busca o resultado armazenado ou recebe um webhook quando estiver concluído. Gerencie itens enfileirados em `/api/v1/async-generations`; solicitações de streaming e chaves de API públicas não podem ser enfileiradas. Consulte [Gerações assíncronas](https://docs.aivax.net/pt-br/docs/inference/batch/async-generations.md).

## Tuesday, November 24th, 2026

Tuesday, November 24th, 2026

Alterações com impacto (Breaking changes):

- **Geração de imagens — Grok Imagine Pro e MAI-Image-2.5 Flash removidos.** `@x-ai/grok-imagine-pro` e `@microsoft/mai-image-2.5-flash` não estão mais no catálogo. Até 1º de dezembro de 2026, solicitações e gateways que os nomeiam são servidos por `@x-ai/grok-imagine-image-2.0` e `@microsoft/mai-image-2.7-flash`, aos preços desses modelos; atualize-os antes dessa data. Consulte [Geração de imagens](https://docs.aivax.net/pt-br/docs/generations/images.md).

Alterações:

- **Geração de imagens — Novos modelos.** Adiciona `@microsoft/mai-image-2.7` ($0,029 por imagem de saída mais $0,025 por imagem de referência por saída), `@microsoft/mai-image-2.7-flash` ($0,008 mais $0,008), `@bytedance/seedream-5.5` ($0,035 mais $0,008), `@minimax/minimax-h3-image` ($0,004 mais $0,006) e `@minimax/minimax-h3-image-highspeed` ($0,008 mais $0,013). Todos eles suportam edição de imagem de referência. Consulte [Geração de imagens](https://docs.aivax.net/pt-br/docs/generations/images.md).
- **Geração de imagens — Modelos mais antigos descontinuados.** `@microsoft/mai-image-2.6`, `@microsoft/mai-image-2.6-flash` e `@openai/gpt-image-2` agora são marcados como descontinuados. Eles continuam funcionando por enquanto; migre para `@microsoft/mai-image-2.7`, `@microsoft/mai-image-2.7-flash` ou `@openai/gpt-image-2.6-flare`.
- **Geração de imagens — Atualização de preço do Qwen Image 2.1.** `@qwen/qwen-image-2.1` agora custa $0,042 por imagem de saída, abaixo de $0,06, mais $0,035 por imagem de referência por saída, abaixo de $0,13.

## Monday, November 23rd, 2026

Monday, November 23rd, 2026

Alterações:

- **Inferência — Endpoints de Respostas e Mensagens Anthropic.** Adiciona `POST /v1/responses` (também `/api/v1/responses`), seguindo a especificação Open Responses e compatível com clientes da API de Respostas OpenAI, e `POST /v1/messages` (também `/api/v1/messages`), compatível com a API de Mensagens Anthropic, seus SDKs e Claude Code. Ambos aceitam um nome de modelo integrado ou um Gateway de IA como `model`, suportam streaming, ferramentas de função, imagens, arquivos e raciocínio, e são cobrados como conclusões de chat. O endpoint de Respostas é stateless, então envie a conversa completa em `input`. O cabeçalho `x-api-key` também é aceito para autenticação.
- **Observabilidade — Pesquisa de conversas aprimorada.** A pesquisa de texto livre agora pode ser combinada com filtros em `GET /api/v1/conversations`, que também aceita filtros `--id`, `--token` e `--rid` e retorna `conversationToken` e `requestId`. O comando CLI `conversations list` adiciona `--search`, `--id`, `--token` e `--request-id`.

## Friday, November 20th, 2026

Friday, November 20th, 2026

Alterações:

- **Conta — Renovação da cota mensal de modelo de assinatura.** A cota mensal de modelo de assinatura agora se renova um mês após seu primeiro uso em cada ciclo em vez de no dia 1º de cada mês. `resetAt` na resposta do saldo da conta mostra a próxima renovação.
- **Modelos — Novos modelos de assinatura.** Adiciona `@aivax-subscription/qwen3.8-max`, `@aivax-subscription/step-5-preview` e `@aivax-subscription/grok-4.7` ao catálogo de modelos de assinatura. Consulte [Modelos de assinatura](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md).
- **Gateways de IA — Alternância de acesso à internet para a ferramenta Bash virtual.** As configurações do gateway de IA agora incluem uma opção **Permitir acesso à internet** para a ferramenta Bash virtual, ativada por padrão. Desative-a para executar comandos totalmente offline.
