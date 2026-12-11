Source: https://docs.aivax.net/pt-br/docs/legal/changelogs.html

# Logs de alterações

Alterações nos produtos, serviços e na API pública da AIVAX.

Esta página lista as alterações dos últimos 14 dias. As entradas mais antigas são mantidas no [arquivo de logs de alterações](https://github.com/aivaxlabs/docs/blob/master/archive/changelogs.md).

## Alterações futuras

Alterações anunciadas que entrarão em vigor em uma data futura e podem exigir ação.

Nenhuma alteração futura foi anunciada.

## Quinta-feira, 10 de dezembro de 2026

Alterações incompatíveis (Breaking changes):

- **Modelos — Roteamento de assinatura Pareto.** A oferta por trás de cada alias pode mudar, então os inputs e configurações suportados podem mudar junto; se sua integração requer uma capacidade específica, use um ID de modelo que a suporte em vez do alias. Ambos os aliases podem favorecer melhor valor pela mesma cota com base nos tempos de resposta observados e na qualidade do modelo. Veja [Modelos de assinatura](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md).

- **Catálogo de modelos — Sinalizador legado gratuito e grupo de limite de taxa removidos.** O catálogo de modelos não inclui mais `flags.isFree` ou `rateLimitGroup`. Para identificar uma oferta gratuita, verifique o nível de preço aplicável de um provedor disponível para preços explícitos zero de input e output e sem preços não nulos de input em cache ou áudio.

Correções:

- **Inferência — Fallback do provedor para input rejeitado.** Quando um provedor integrado rejeita uma solicitação com `422`, a AIVAX pode tentar outro provedor elegível para essa solicitação sem afetar o roteamento para outras solicitações. Veja [Roteamento de provedores](https://docs.aivax.net/pt-br/docs/inference/routing/setup-routing.md).

Alterações:

- **Inferência — Ofertas de modelos gratuitos.** Rotas de provedor com preço zero permanecem listadas, e o console marca modelos com uma oferta gratuita. Solicitações roteadas para um nível de preço zero estão sujeitas a 10% do limite de taxa de solicitação usual.

- **Parceiros — Ofertas de provedores.** Provedores de inferência interessados em oferecer modelos podem entrar em contato com a AIVAX para uma revisão de integração. O [Guia de Provedores](https://docs.aivax.net/pt-br/docs/partners/providers.md) descreve como aplicar e o que o catálogo deve conter; aplicar não ativa o roteamento.

- **Geração de imagens — Limites de referência específicos do modelo.** O catálogo de modelos relata `maxReferenceImages` para ajudar os clientes a permanecerem dentro do limite de imagem de referência suportado por cada modelo. Veja [Limites de geração de imagens](https://docs.aivax.net/pt-br/docs/generations/images.md#pricing-limits-and-errors).
- **Geração de imagens — Novos modelos.** Nano Banana 3, FLUX 3.1 Image, Stable Diffusion 3.5 Large, Stable Image Core e Lightning Image Turbo estão disponíveis para geração de imagens. Veja [Geração de imagens](https://docs.aivax.net/pt-br/docs/generations/images.md).
- **Transcrição de áudio — Novos modelos.** Use MAI-Transcribe 2.5, Cohere Transcribe 2, Transcribe 2 Nano e Whisper Large V3 Turbo para transcrição de áudio. Veja [Transcrição de áudio](https://docs.aivax.net/pt-br/docs/generations/audio-transcriptions.md).
- **Síntese de fala — Novos modelos.** Use AssemblyAI TTS 1.1, Qwen3 TTS 1.7B, Qwen Audio 3.1 TTS Plus, MAI Voice 2.1 e 2.1 Flash, Deepgram Flux TTS e Aura 2, e MiniMax Speech 2.8 HD e Turbo. Veja [Síntese de fala](https://docs.aivax.net/pt-br/docs/generations/speech.md).

## Wednesday, December 9th, 2026

Alterações incompatíveis (Breaking changes):

- **Modelos — Step 5 Preview removido dos modelos de assinatura.** `@aivax-subscription/step-5-preview` não está mais no catálogo de modelos de assinatura e solicitações que o nomeiam são rejeitadas. Use `@aivax-subscription/qwen4-max`, que compartilha a mesma cota mensal, ou outro modelo de assinatura; `@stepfun/step-5` permanece disponível como um modelo integrado regular cobrado no saldo da conta. Veja [Modelos de assinatura](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md).

Correções:

- **Modelos — Limites de saída para modelos de assinatura.** O catálogo de modelos relata a janela total como 500.000 tokens de input mais o orçamento de saída do modelo. A saída é limitada a 262.144 tokens por geração, ou ao limite de saída inferior do modelo. Veja [Modelos de assinatura](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md).

Alterações:

- **Console — Status de verificação da conta.** Verifique se sua conta está verificada em **Minha conta → Informações da conta → Verificação da conta**. Veja [Contas verificadas](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#verified-accounts) para elegibilidade.

- **Parceiros — Contas de cliente gerenciadas.** Parceiros autorizados podem revisar o status da conta do cliente, gerenciar planos, revisar relatórios e faturas, e ganhar comissões em assinaturas pagas elegíveis enquanto os clientes retêm a propriedade. Compras ou alterações de plano pago iniciadas pelo parceiro podem cobrar o método de pagamento salvo do cliente; veja [Parceiros](https://docs.aivax.net/pt-br/docs/partners/partners.md).
- **Legal — Termos de Uso e Política de Privacidade atualizados (Revisão 1.6).** Adicionadas cláusulas cobrindo Parceiros AIVAX, contas de cliente gerenciadas, gerenciamento de assinatura e desvinculação. Veja [Termos de Uso](https://docs.aivax.net/pt-br/docs/legal/terms-of-service.md) e [Política de Privacidade](https://docs.aivax.net/pt-br/docs/legal/privacy-policy.md).
- **Modelos — Qwen 4 Max em modelos de assinatura.** Use `@aivax-subscription/qwen4-max` para executar o Qwen 4 Max na cota de modelo de assinatura mensal do plano em vez do saldo da conta. Ele compartilha a cota com os outros modelos de assinatura; veja [Modelos de assinatura](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md).
- **Faturamento — Crédito de boas-vindas para novos assinantes.** Após a confirmação da sua primeira assinatura paga da AIVAX, US$ 1,00 são adicionados ao seu saldo da conta para uso. O crédito não é cobrado e não gera uma fatura de serviço; veja [Crédito de boas-vindas de assinatura](https://docs.aivax.net/pt-br/docs/pricing/product-pricing.md#subscription-welcome-credit).
- **Faturamento — Top-up mínimo de crédito.** O mínimo agora é o equivalente em USD de R$ 5,00 antes de taxas e impostos, em vez de um valor fixo de US$ 3,00. O painel mostra o mínimo atual; veja [Top-ups de crédito](https://docs.aivax.net/pt-br/docs/pricing/product-pricing.md#credit-top-ups).
- **Inferência — Mais opções de roteamento.** A página Modelos mostra rotas disponíveis e preços por token para modelos suportados. Algumas rotas do Gemini cobram por tokens de input, incluindo input em cache, sem cobrança por tokens de output; veja [Provedores especiais](https://docs.aivax.net/pt-br/docs/inference/routing/special-providers.md) para selecionar uma rota.

## Sunday, December 6th, 2026

Alterações incompatíveis (Breaking changes):

- **Decisões — Julia-1 removido.** `@supersonic-labs/julia-1` e seu alias `@supersonic-labs/julia:latest` não estão mais no catálogo de decisões semânticas, e solicitações que os nomeiam são rejeitadas. Selecione outro modelo de `GET /api/v1/information/decisions-models.json`, ou envie `@aivax/auto-lite` para seleção automática; veja [Decisões Semânticas](https://docs.aivax.net/pt-br/docs/data-processing/decisions.md).
- **Planos — Cota diária de decisão semântica removida.** Decisões semânticas agora são cobradas nas taxas normais por token de input em todos os planos, e nenhum modelo de decisão relata `subscriptionUsage: true`. As cotas diárias para embeddings RAG, reranking Reflex e extração Fetch e OCR permanecem inalteradas; veja [Cotas de assinatura diárias incluídas](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#included-daily-subscription-allowances).

Alterações:

- **Modelos — Qwen4 35B A3B.** Use `@qwen/qwen4-35b-a3b` para raciocínio multimodal com input de texto, imagem e vídeo e janela de contexto de 1M de tokens; veja [Modelos e nomes de gateway](https://docs.aivax.net/pt-br/docs/inference/ai-gateways/models-and-gateway-names.md).

## Saturday, December 5th, 2026

Alterações:

- **Modelos — MiniMax M4.** Use `@minimax/m4` para raciocínio multimodal com input de texto, imagem e vídeo, ou escolha `@aivax-subscription/minimax-m4` para usar a cota de assinatura; veja [Modelos e nomes de gateway](https://docs.aivax.net/pt-br/docs/inference/ai-gateways/models-and-gateway-names.md) e [Modelos de assinatura](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md).

## Friday, December 4th, 2026

Alterações incompatíveis (Breaking changes):

- **Modelos — Router latest do MiniMax atualizado.** `@model-router/minimax:latest` agora seleciona o MiniMax M4 em vez do MiniMax M3.1 Flash, com preços e comportamento de modelo diferentes. Use `@minimax/m3.1-flash` para manter o modelo anterior; veja [Modelos e nomes de gateway](https://docs.aivax.net/pt-br/docs/inference/ai-gateways/models-and-gateway-names.md).

Correções:

- **Inferência — Failover para inputs de arquivo.** A AIVAX pode rotear uma solicitação para outro provedor elegível quando o primeiro não puder aceitar seu input de arquivo. Se nenhum puder aceitá-lo, o erro identifica o input não suportado quando esse motivo é conhecido; veja [Roteamento de provedores](https://docs.aivax.net/pt-br/docs/inference/routing/setup-routing.md).

Alterações:

- **Conta — Uso por chave de API.** Em **Minha conta → Chaves de API**, copie o ID de cada chave e veja o uso cobrado atribuído a ela nas últimas 24 horas e no mês calendário atual; cobranças não atribuídas à chave não estão incluídas. Veja [Gerenciar chaves](https://docs.aivax.net/pt-br/docs/authentication.md#manage-keys).
- **Planos — Armazenamento do plano Coder.** Coder Lite e Coder Plus têm cotas de armazenamento separadas em vez de usar a cota do plano Free; uploads além dessas cotas continuam sendo aceitos e não são cobrados separadamente. Veja [Planos de codificação](https://docs.aivax.net/pt-br/docs/pricing/coding-plans.md).
- **RAG — Limites de documentos por plano.** Pro permite 100× o limite de documento por conta Free e 50× o limite por coleção Free; Max e Ultimate não têm limite por conta e permitem 250× e 500× o limite por coleção Free. Criar um documento após atingir um limite retorna `400 Bad Request`; exclua documentos ou faça upgrade para continuar. Veja [Planos e limites](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#rag-and-collections).

## Thursday, December 3rd, 2026

Alterações:
- **OAuth — Escolher qual conta autorizar.** Use **Trocar conta** na tela de consentimento para escolher uma conta salva ou fazer login com uma conta diferente. Após o login, você retorna à mesma solicitação de autorização; veja [OAuth](https://docs.aivax.net/pt-br/docs/oauth.md).

## Wednesday, December 2nd, 2026

Alterações incompatíveis (Breaking changes):

- **Clientes de chat — URLs de webhook de mensagens anteriores param de funcionar.** Desde 1º de dezembro, URLs de webhook sem a chave de integração são rejeitados para Telegram, Z-API, Evolution API e Kapso. Copie a URL atual das configurações de integração e atualize-a no provedor, ou use **Atualizar hooks** para o Telegram; veja [URLs de Webhook](https://docs.aivax.net/pt-br/docs/inference/chat-clients/integrations.md#webhook-urls).
- **Decisões — O catálogo de modelos inclui roteadores automáticos por padrão.** `@aivax/auto` e `@aivax/auto-lite` relatam `null` para preços de tokens porque o modelo selecionado determina o preço. Se seu cliente requer preços numéricos, use `?includeRouters=false`; veja [Decisões Semânticas](https://docs.aivax.net/pt-br/docs/data-processing/decisions.md#discover-models-programmatically).

Correções:

- **Batch — Itens de workflow rejeitados.** Itens rejeitados devido ao seu input terminam com um erro de execução sem pausar o workflow. Veja [Workflows em lote](https://docs.aivax.net/pt-br/docs/inference/batch/workflows.md).

## Tuesday, December 1st, 2026

Alterações incompatíveis (Breaking changes):

- **Modelos — Nomes de modelo anteriores rejeitados.** Nomes de modelo substituídos no renomeamento de 1º de novembro de 2026, aliases de decisão sem `:latest`, `@x-ai/grok-imagine-pro` e `@microsoft/mai-image-2.5-flash` agora são rejeitados, e gateways de IA salvos que ainda armazenam um nome de modelo de linguagem anterior falham até serem atualizados. Gateways que armazenam um nome de modelo de imagem anterior não podem mais ser salvos, e sua ferramenta de imagem de chat muda para `@black-forest-labs/flux-schnell`; substitua os nomes anteriores pelos retornados pelos catálogos de modelos, conforme mostrado na [entrada de 1º de novembro de 2026](https://github.com/aivaxlabs/docs/blob/master/archive/changelogs.md#sunday-november-1st-2026). Solicitações de fala, transcrição, tempo real e geração de imagens também aceitam apenas o nome do catálogo público.

Correções:

- **Conta — Datas de referência para faturas mensais de uso.** Faturas criadas a partir de um relatório de uso mensal mostram o mês cobrado separadamente das datas de emissão e pagamento.

Alterações:

- **Conta — Faturas para pagamentos offline.** Faturas manuais emitidas para pagamento fora da AIVAX aparecem em **Analytics → Invoices** sem um link de pagamento online. Após o registro do pagamento, procure **Receipt** ao lado da fatura.

## Monday, November 30th, 2026

Alterações incompatíveis (Breaking changes):

- **Modelos — Modelos de assinatura OpenAI removidos.** `@aivax-subscription/gpt-6.2-astra`, `@aivax-subscription/gpt-6.2-sol` e `@aivax-subscription/gpt-6-luna` não estão mais disponíveis; solicitações e gateways de IA salvos que ainda os usam falham até serem atualizados para outro [modelo de assinatura](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md) ou para os modelos integrados `@openai/gpt-6.2-astra`, `@openai/gpt-6.2-sol` e `@openai/gpt-6-luna`.

Correções:

- **Modelos — Busca de modelo Claude.** O **Auto fill** do Avi e o filtro `name` em `GET /api/v1/information/models.json` aceitam `claude-sonnet-5.5` e `claude-sonnet-5-5` para `@anthropic/claude-5.5-sonnet`. Veja [Modelos e nomes de gateway](https://docs.aivax.net/pt-br/docs/inference/ai-gateways/models-and-gateway-names.md).

Alterações:

- **Conta — Notificações estruturadas.** As notificações agora mostram detalhes estruturados em um modal do painel, que abre automaticamente quando há notificações não lidas. Abrir o modal marca as notificações na lista como lidas.
- **Decisões — Seleção automática de modelo.** Use `@aivax/auto-lite` para o modelo disponível de menor preço que aceite seu input, ou `@aivax/auto` para priorizar um preço de input próximo a $0,50 por milhão de tokens. O uso segue o preço e a permissão do modelo selecionado. Veja [Seleção automática de modelo](https://docs.aivax.net/pt-br/docs/data-processing/decisions.md#automatic-model-selection).

## Sunday, November 29th, 2026

Alterações:

- **Modelos — Retentativas de modelos de assinatura.** Quando o provedor que serve modelos de assinatura falha antes de começar a responder, a AIVAX tenta novamente esse provedor antes de retornar o erro, em vez de falhar a solicitação imediatamente. Veja [Modelos de assinatura](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md).
- **Modelos — Novos modelos de assinatura.** Adiciona `@aivax-subscription/gpt-6.2-astra`, `@aivax-subscription/gpt-6.2-sol` e `@aivax-subscription/gpt-6-luna` ao catálogo de modelos de assinatura. Veja [Modelos de assinatura](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md).
- **Decisões — Bison 1.** Adiciona `@baseten/bison-1`, com contexto de 32K, input de imagem e perguntas sim/não, múltipla escolha e pontuação. Veja [Descobrir modelos programaticamente](https://docs.aivax.net/pt-br/docs/data-processing/decisions.md#discover-models-programmatically).
- **Conta — Contagens de tokens para modelos de assinatura.** A página de Uso mostra os tokens de input, tokens em cache e tokens de output de cada modelo junto com sua parte do uso de assinatura quando o provedor relata o uso de tokens.

## Saturday, November 28th, 2026

Alterações incompatíveis (Breaking changes):

- **RAG — Atualizações de documentos impõem limites de referência e tag.** Atualizar um documento com **Criar ou Atualizar Documento** ou o upload **Indexar Documentos (JSONL)** agora retorna um erro de validação quando sua referência excede 64 caracteres ou tem mais de 128 tags, e um upload com uma linha inválida salva nenhum de seus documentos. Envie a referência e as tags dentro desses limites com cada atualização; veja [Anatomia de um documento](https://docs.aivax.net/pt-br/docs/rag/documents.md#anatomy-of-a-document).

## Friday, November 27th, 2026

Alterações incompatíveis (Breaking changes):

- **Planos — Cotás menores de modelos de assinatura em planos Enterprise.** A cota mensal de modelos de assinatura é reduzida em Pro, Max e Ultimate, efetiva imediatamente para o ciclo atual: cerca de 40% menos em Pro e Max e metade em Ultimate, que agora inclui 10× a cota Pro (era 12,5×) enquanto Max ainda inclui 5×. Veja as estimativas atualizadas em [Modelos de assinatura](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md#available-models). Solicitações acima da nova cota retornam `429 Too Many Requests`; para mais uso de modelos de assinatura, veja os novos planos de codificação. Veja [Cota mensal de modelo de assinatura](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#monthly-subscription-model-quota).

Alterações:

- **Planos — Planos de codificação.** Coder Lite ($8/mês) e Coder Plus ($39/mês) incluem 3× e 15× a cota de modelo de assinatura Pro com limites de inferência mais altos que Free, sem taxa de serviço em top-ups de crédito, e mantêm os limites Free para outros recursos; assine através da API de assinaturas e leia o tipo de plano de `planType` em `GET /api/v1/accounts`. Veja [Planos de codificação](https://docs.aivax.net/pt-br/docs/pricing/coding-plans.md).
- **Planos — Contas verificadas.** Contas que tiveram um plano pago, ou que têm pelo menos 30 dias de idade e adicionaram pelo menos $10 em créditos, tornam-se verificadas e obtêm limites de inferência Free mais altos e sem limite de contexto de input; `GET /api/v1/accounts` relata `isVerified`. Veja [Contas verificadas](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#verified-accounts).
- **Documentação — Nova seção de Preços.** Planos e limites, planos de codificação, preços de produto e Compartilhamento de Dados agora estão agrupados sob [Preços](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md); endereços de páginas anteriores redirecionam para os novos.
- **Legal — Revisão 1.5 dos Termos de Uso e Política de Privacidade.** Os [Termos de Uso](https://docs.aivax.net/pt-br/docs/legal/terms-of-service.md) agora definem um limite de responsabilidade agregado, estendem a indenização à sua escolha de modelos, provedores e opções de roteamento, e permitem que a AIVAX suspenda o roteamento para um provedor após um incidente de segurança, o que pode tornar os modelos que dependem dele indisponíveis. A [Política de Privacidade](https://docs.aivax.net/pt-br/docs/legal/privacy-policy.md) e os [Processadores de Dados](https://docs.aivax.net/pt-br/docs/legal/third-party-processors.md) declaram que as classificações de manipulação de dados do provedor, como retenção zero de dados, são declaradas por cada provedor.
- **Modelos — Novo modelo de assinatura.** Adiciona `@aivax-subscription/glm-5.4`, o GLM-5.4 da Z.ai, ao catálogo de modelos de assinatura. Veja [Modelos de assinatura](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md).
- **Planos — Maiores cotas de embedding RAG.** A cota diária para embeddings de pesquisa e inserção RAG agora é 25× a cota Free em Pro (era 15×), 500× em Max (era 50×) e 2.500× em Ultimate (era 100×); a cota Free permanece inalterada. Veja [Cotas de assinatura diárias incluídas](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#included-daily-subscription-allowances).
- **Planos — Métricas de modelo de assinatura ao vivo.** A [Página de Preços](https://aivax.net/pricing) agora mostra a taxa de transferência, latência, disponibilidade e uso estimado incluído por plano de cada modelo de assinatura nas últimas 24 horas, com uma tendência para cada um, e permite escolher o plano para comparar.

## Thursday, November 26th, 2026

Correções:

- **Inferência — `prompt_tokens` inclui input em cache.** Nas conclusões de chat, `usage.prompt_tokens` conta o input completo, incluindo `prompt_tokens_details.cached_tokens`, como no formato OpenAI, então `total_tokens` é igual a `prompt_tokens` mais `completion_tokens`. Se você adicionou `cached_tokens` a `prompt_tokens`, pare de adicioná-lo. Veja [Cache](https://docs.aivax.net/pt-br/docs/inference/chat-completions/caching.md).

Alterações:

- **Modelos — Velocidade dos modelos de assinatura.** Modelos de assinatura agora mostram sua taxa de transferência medida (tokens por segundo, incluindo raciocínio) e latência (segundos até o primeiro token) na [Página de Modelos](https://aivax.net/models) e no catálogo de modelos.

## Wednesday, November 25th, 2026

Alterações:

- **Inferência — Gerações assíncronas.** Adicione `"async": true` às conclusões de chat, Respostas, Mensagens, processamento de dados, geração de imagem e fala, transcrição, Agentic Test, reranking, pesquisa web e solicitações de busca web para colocá-las em fila: a API responde com HTTP `202` e um ID, e você busca o resultado armazenado ou recebe um webhook quando terminar. Gerencie itens em fila em `/api/v1/async-generations`; solicitações em streaming e chaves de API públicas não podem ser colocadas em fila. Veja [Gerações assíncronas](https://docs.aivax.net/pt-br/docs/inference/batch/async-generations.md).

## Tuesday, November 24th, 2026

Alterações incompatíveis (Breaking changes):

- **Geração de imagens — Grok Imagine Pro e MAI-Image-2.5 Flash removidos.** `@x-ai/grok-imagine-pro` e `@microsoft/mai-image-2.5-flash` não estão mais no catálogo. Até 1º de dezembro de 2026, solicitações e gateways que os nomeiam são servidos por `@x-ai/grok-imagine-image-2.0` e `@microsoft/mai-image-2.7-flash`, aos preços desses modelos; atualize-os antes dessa data. Veja [Geração de imagens](https://docs.aivax.net/pt-br/docs/generations/images.md).

Alterações:

- **Geração de imagens — Novos modelos.** Adiciona `@microsoft/mai-image-2.7` ($0,029 por imagem de output mais $0,025 por imagem de referência por output), `@microsoft/mai-image-2.7-flash` ($0,008 mais $0,008), `@bytedance/seedream-5.5` ($0,035 mais $0,008), `@minimax/minimax-h3-image` ($0,004 mais $0,006) e `@minimax/minimax-h3-image-highspeed` ($0,008 mais $0,013). Todos eles suportam edição de imagem de referência. Veja [Geração de imagens](https://docs.aivax.net/pt-br/docs/generations/images.md).
- **Geração de imagens — Modelos mais antigos depreciados.** `@microsoft/mai-image-2.6`, `@microsoft/mai-image-2.6-flash` e `@openai/gpt-image-2` agora são marcados como depreciados. Eles continuam funcionando por enquanto; mova-se para `@microsoft/mai-image-2.7`, `@microsoft/mai-image-2.7-flash` ou `@openai/gpt-image-2.6-flare`.
- **Geração de imagens — Atualização de preço do Qwen Image 2.1.** `@qwen/qwen-image-2.1` agora custa $0,042 por imagem de output, abaixo de $0,06, mais $0,035 por imagem de referência por output, abaixo de $0,13.

## Monday, November 23rd, 2026

Alterações:

- **Inferência — Endpoints de Respostas e Mensagens Anthropic.** Adiciona `POST /v1/responses` (também `/api/v1/responses`), seguindo a especificação Open Responses e compatível com clientes da API de Respostas OpenAI, e `POST /v1/messages` (também `/api/v1/messages`), compatível com a API de Mensagens Anthropic, seus SDKs e Claude Code. Ambos aceitam um nome de modelo integrado ou um Gateway de IA como `model`, suportam streaming, ferramentas de função, imagens, arquivos e raciocínio, e são cobrados como conclusões de chat. O endpoint de Respostas é stateless, então envie a conversa completa em `input`. O cabeçalho `x-api-key` também é aceito para autenticação.
- **Observabilidade — Pesquisa de conversas aprimorada.** A pesquisa de texto livre agora pode ser combinada com filtros em `GET /api/v1/conversations`, que também aceita filtros `--id`, `--token` e `--rid` e retorna `conversationToken` e `requestId`. O comando CLI `conversations list` adiciona `--search`, `--id`, `--token` e `--request-id`.

## Friday, November 20th, 2026

Alterações:

- **Conta — Renovação da cota mensal de modelo de assinatura.** A cota mensal de modelo de assinatura agora se renova um mês após seu primeiro uso em cada ciclo em vez de no dia 1º de cada mês. `resetAt` na resposta do saldo da conta mostra a próxima renovação.
- **Modelos — Novos modelos de assinatura.** Adiciona `@aivax-subscription/qwen3.8-max`, `@aivax-subscription/step-5-preview` e `@aivax-subscription/grok-4.7` ao catálogo de modelos de assinatura. Veja [Modelos de assinatura](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md).
- **Gateways de IA — Alternância de acesso à internet para a ferramenta Bash virtual.** As configurações do gateway de IA agora incluem uma opção **Permitir acesso à internet** para a ferramenta Bash virtual, habilitada por padrão. Desative-a para executar comandos totalmente offline.
