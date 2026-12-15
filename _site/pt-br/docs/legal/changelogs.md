Source: https://docs.aivax.net/pt-br/docs/legal/changelogs.html

# Registros de alterações

Alterações nos produtos, serviços e na API pública da AIVAX.

Esta página lista as alterações dos últimos 14 dias. Entradas mais antigas são mantidas no [arquivo de registros de alterações](https://github.com/aivaxlabs/docs/blob/master/archive/changelogs.md).

## Alterações futuras

Alterações anunciadas que entram em vigor em uma data futura e podem exigir ação.

Nenhuma alteração futura foi anunciada.

## Segunda-feira, 14 de dezembro de 2026

Correções:

- **Modelos de assinatura — Taxa de transferência.** As estimativas de desempenho no [AIVAX Coder](https://coder.aivax.net/#models) refletem o desempenho recente dos modelos; a cobrança e o uso da cota não são afetados.

Alterações:

- **Console — Uso e limites em Conta.** Veja seu plano atual, saldo, armazenamento e uso da assinatura na aba Uso e limites da sua conta. A página Uso anterior agora abre essa aba. Consulte [Planos e limites](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md).
- **AIVAX Coder — Histórico de modelos de 48 horas.** Expanda um modelo na [tabela de comparação](https://coder.aivax.net/#models) para comparar taxa de transferência, latência, verificações de disponibilidade com falha e economia do plano selecionado nas últimas 48 horas. Os gráficos marcam [valores estimados](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md) com **≈**.
- **Chat Completions — Pesquisa em coleções e Bash virtual.** Com uma chave de API privada, você pode [pesquisar coleções com `knowledge`](https://docs.aivax.net/pt-br/docs/inference/chat-completions/processing-pipeline.md#rag) e [ativar o Bash virtual com `sandboxing`](https://docs.aivax.net/pt-br/docs/tools/shell.md#enable-virtual-bash-for-one-request) para uma única solicitação, com ou sem um AI Gateway. A pesquisa em coleções requer a permissão `RagRead`.
- **Modelos de assinatura — DeepSeek V4.1 Flash 1214.** Use `@aivax-subscription/deepseek-v4.1-flash-1214` com sua [cota de assinatura](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md). A versão 1017 permanece disponível com seu ID existente.
- **Modelos de assinatura — Roteamento Pareto.** [Pareto High e Low](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md) agora avaliam juntos a inteligência e o valor do modelo para a mesma cota, com o High priorizando a inteligência e o Low priorizando o valor. Ambos podem selecionar o mesmo modelo, portanto use um ID de modelo específico se precisar de recursos específicos.
- **Modelos — DeepSeek V4.1 Flash 1214.** `@model-router/deepseek:latest` e `@model-router/deepseek:budget` agora selecionam `@deepseek/deepseek-v4.1-flash-1214` para [conclusões de chat](https://docs.aivax.net/pt-br/docs/inference/chat-completions/concepts.md). Para manter a versão anterior e seu preço, especifique `@deepseek/deepseek-v4.1-flash-1017`.
- **Modelos — DeepSeek V4.1 Flash 1214 Abliterated.** O catálogo lista `@deepseek/deepseek-v4.1-flash-1214-abliterated` separadamente com o recurso `Uncensored`. Verifique se há uma [rota de provedor](https://docs.aivax.net/pt-br/docs/inference/routing/special-providers.md) disponível antes de enviar solicitações.
- **RAG — Validação de importação via WebSocket.** [Importações JSONL](https://docs.aivax.net/pt-br/docs/rag/documents.md#batch-import) podem relatar erros de criação de documentos quando um bloco atinge 300 linhas não vazias ou quando você envia `END`, em vez de após cada mensagem. Use `progress.committed` para acompanhar as linhas salvas e aguarde `completed` antes de considerar a importação bem-sucedida.

## Domingo, 13 de dezembro de 2026

Correções:

- **Contas — Confirmação de registro.** O console mostra as [instruções da chave de login](https://docs.aivax.net/pt-br/docs/authentication.md#console-sign-in) somente após o serviço confirmar o registro.
- **Modelos — Selos de desconto.** O [catálogo do console](https://console.aivax.net/dashboard/models) e o seletor de modelos mostram o menor desconto disponível. O selo Relay compara o menor preço de saída do Relay com o preço base de saída do modelo.

Alterações:

- **Privacidade — Entrega de e-mail da conta.** Além da Brevo, a Despacho e a Resend podem processar seu endereço de e-mail e o conteúdo da mensagem para entregar links de login, e-mails de recuperação de conta e notificações. Consulte [Processadores de Dados](https://docs.aivax.net/pt-br/docs/legal/third-party-processors.md).
- **Privacidade — Análises opcionais.** Você pode aceitar, rejeitar ou alterar as análises do site, da documentação e do registro no console em [Configurações de cookies](https://aivax.net/#cookie-settings). Consulte a [política de privacidade](https://docs.aivax.net/pt-br/docs/legal/privacy-policy.md).

## Sábado, 12 de dezembro de 2026

Correções:

- **Assinaturas — Crédito de upgrade.** Independentemente de você ou seu parceiro alterar seu plano, o preço do upgrade credita a parte não utilizada de cada pagamento de assinatura no mês atual, incluindo upgrades anteriores. Consulte [Preços dos produtos](https://docs.aivax.net/pt-br/docs/pricing/product-pricing.md).
- **Cobrança — Confirmação de pagamento.** Recargas de crédito e faturas únicas pagas próximo ao vencimento do checkout ainda podem ser confirmadas se a notificação de pagamento estiver atrasada. O prazo do checkout permanece o mesmo. Consulte [Preços dos produtos](https://docs.aivax.net/pt-br/docs/pricing/product-pricing.md).
- **Parceiros — Datas dos relatórios.** Relatórios de portfólio e uso de clientes mostram o intervalo de datas selecionado desde o primeiro carregamento, com a semana passada selecionada por padrão. Consulte [Parceiros](https://docs.aivax.net/pt-br/docs/partners/partners.md).

Alterações:

- **Modelos — Nex N2.5 Mini está obsoleto.** Se suas solicitações ou gateways usam `@nex-agi/nex-n2.5-mini`, mude para um modelo ativo que suporte sua carga de trabalho.

## Sexta-feira, 11 de dezembro de 2026

Alterações disruptivas:

- **Cobrança — Faturas não pagas no histórico da conta.** Seu histórico de faturas mostra faturas não pagas somente nos primeiros três dias após a criação; faturas pagas permanecem visíveis. Se uma fatura não paga não estiver mais listada, entre em contato com o suporte antes de pagar ou tentar o pagamento novamente.

Correções:

- **Cobrança — Faixas de preço de tokens.** Para modelos com faixas de preço por tamanho de entrada, cada chamada de modelo com uso de tokens relatado é precificada pelo seu próprio tamanho de entrada, inclusive quando ferramentas acionam várias chamadas em uma única geração.

Alterações:

- **Modelos — GPT-6.3 Astra.** Use `@openai/gpt-6.3-astra` para entrada de texto, imagem e arquivo com uma janela de contexto de 1.050.000 tokens. O alias `@model-router/openai:frontier` agora seleciona o GPT-6.3 Astra; use `@openai/gpt-6.2-astra` para permanecer na versão anterior. Consulte [Modelos e nomes de gateway](https://docs.aivax.net/pt-br/docs/inference/ai-gateways/models-and-gateway-names.md).

- **Cobrança — Detalhes do pagamento e taxa de câmbio.** Novos links de checkout identificam pelo que você está pagando e mostram a taxa de câmbio USD-BRL usada na cobrança. Consulte [Impostos sobre pagamentos](https://docs.aivax.net/pt-br/docs/pricing/product-pricing.md#taxes-on-payments).

- **Modelos — Variantes Abliterated.** O catálogo lista as seguintes variantes com o recurso `Uncensored`: `@z-ai/glm-5.3-abliterated`, `@z-ai/glm-5.3-flash-abliterated`, `@moonshotai/kimi-k3.1-pro-abliterated`, `@deepseek/deepseek-v4.1-flash-abliterated`, `@qwen/qwen4-45b-abliterated` e `@qwen/qwen3.8-27b-abliterated`. Verifique os provedores disponíveis de cada modelo antes de usar e selecione [Roteamento especial](https://docs.aivax.net/pt-br/docs/inference/routing/special-providers.md) se ele listar apenas provedores especiais.

- **Processamento de dados — Modelos de tradução e refinamento de instruções.** [Tradução](https://docs.aivax.net/pt-br/docs/data-processing/translations.md) e [Refinamento de Instruções](https://docs.aivax.net/pt-br/docs/data-processing/instruction-refinement.md) usam um novo conjunto de modelos, portanto o texto e as sugestões podem diferir. Os formatos da API permanecem os mesmos e as cobranças ainda dependem do modelo e dos tokens utilizados.

## Quinta-feira, 10 de dezembro de 2026

Alterações disruptivas:

- **Modelos — Roteamento de assinatura Pareto.** A oferta por trás de cada alias pode mudar, portanto as entradas e configurações suportadas podem mudar com ela; se sua integração requer um recurso específico, use um ID de modelo que o suporte em vez do alias. Ambos os aliases podem favorecer um melhor valor para a mesma cota com base nos tempos de resposta observados e na qualidade do modelo. Consulte [Modelos de assinatura](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md).

- **Catálogo de modelos — Sinalizador legado de gratuidade e grupo de limite de taxa removidos.** O catálogo de modelos não inclui mais `flags.isFree` ou `rateLimitGroup`. Para identificar uma oferta gratuita, verifique a faixa de preço aplicável de um provedor disponível para preços explícitos de entrada e saída zero e nenhum preço diferente de zero para entrada em cache ou áudio.

Correções:

- **Inferência — Fallback de provedor para entrada rejeitada.** Quando um provedor integrado rejeita uma solicitação com `422`, a AIVAX pode tentar outro provedor elegível para essa solicitação sem afetar o roteamento de outras solicitações. Consulte [Roteamento de provedor](https://docs.aivax.net/pt-br/docs/inference/routing/setup-routing.md).

Alterações:

- **Inferência — Ofertas de modelos gratuitos.** Rotas de provedor com preço zero permanecem listadas e o console marca modelos com uma oferta gratuita. Solicitações roteadas para uma faixa com preço zero estão sujeitas a 10% do limite de taxa de solicitação usual.

- **Parceiros — Ofertas de provedores.** Provedores de inferência interessados em oferecer modelos podem entrar em contato com a AIVAX para uma revisão de integração. O [Guia de Provedores](https://docs.aivax.net/pt-br/docs/partners/providers.md) descreve como se candidatar e o que o catálogo deve conter; a candidatura não ativa o roteamento.

- **Geração de imagem — Limites de referência específicos do modelo.** O catálogo de modelos relata `maxReferenceImages` para ajudar os clientes a permanecer dentro do limite de imagens de referência suportado por cada modelo. Consulte [Limites de geração de imagem](https://docs.aivax.net/pt-br/docs/generations/images.md#pricing-limits-and-errors).
- **Geração de imagem — Novos modelos.** Nano Banana 3, FLUX 3.1 Image, Stable Diffusion 3.5 Large, Stable Image Core e Lightning Image Turbo estão disponíveis para geração de imagem. Consulte [Geração de imagem](https://docs.aivax.net/pt-br/docs/generations/images.md).
- **Transcrição de áudio — Novos modelos.** Use MAI-Transcribe 2.5, Cohere Transcribe 2, Transcribe 2 Nano e Whisper Large V3 Turbo para transcrição de áudio. Consulte [Transcrição de áudio](https://docs.aivax.net/pt-br/docs/generations/audio-transcriptions.md).
- **Síntese de voz — Novos modelos.** Use AssemblyAI TTS 1.1, Qwen3 TTS 1.7B, Qwen Audio 3.1 TTS Plus, MAI Voice 2.1 e 2.1 Flash, Deepgram Flux TTS e Aura 2, e MiniMax Speech 2.8 HD e Turbo. Consulte [Síntese de voz](https://docs.aivax.net/pt-br/docs/generations/speech.md).

## Quarta-feira, 9 de dezembro de 2026

Alterações disruptivas:

- **Modelos — Step 5 Preview removido dos modelos de assinatura.** `@aivax-subscription/step-5-preview` não está mais no catálogo de modelos de assinatura e solicitações que o nomeiam são rejeitadas. Use `@aivax-subscription/qwen4-max`, que compartilha a mesma cota mensal, ou outro modelo de assinatura; `@stepfun/step-5` permanece disponível como um modelo integrado regular cobrado do saldo da conta. Consulte [Modelos de assinatura](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md).

Correções:

- **Modelos — Limites de saída para modelos de assinatura.** O catálogo de modelos relata a janela total como 500.000 tokens de entrada mais o orçamento de saída do modelo. A saída é limitada a 262.144 tokens por geração, ou ao limite de saída menor do modelo. Consulte [Modelos de assinatura](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md).

Alterações:

- **Console — Status de verificação da conta.** Verifique se sua conta está verificada em **Minha conta → Informações da conta → Verificação da conta**. Consulte [Contas verificadas](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#verified-accounts) para elegibilidade.

- **Parceiros — Contas de clientes gerenciadas.** Parceiros autorizados podem revisar o status da conta do cliente, gerenciar planos, revisar relatórios e faturas e ganhar comissões em assinaturas pagas elegíveis enquanto os clientes mantêm a propriedade. Compras ou alterações de plano pago iniciadas pelo parceiro podem cobrar o método de pagamento salvo do cliente; consulte [Parceiros](https://docs.aivax.net/pt-br/docs/partners/partners.md).
- **Legal — Termos de Uso e Política de Privacidade atualizados (Revisão 1.6).** Adicionadas cláusulas sobre Parceiros AIVAX, contas de clientes gerenciadas, gerenciamento de assinatura e desvinculação. Consulte [Termos de Uso](https://docs.aivax.net/pt-br/docs/legal/terms-of-service.md) e [Política de Privacidade](https://docs.aivax.net/pt-br/docs/legal/privacy-policy.md).
- **Modelos — Qwen 4 Max em modelos de assinatura.** Use `@aivax-subscription/qwen4-max` para executar o Qwen 4 Max na cota mensal de modelos de assinatura do plano em vez do saldo da conta. Ele compartilha a cota com os outros modelos de assinatura; consulte [Modelos de assinatura](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md).
- **Cobrança — Crédito de boas-vindas para novos assinantes.** Após a confirmação da sua primeira assinatura paga da AIVAX, US$ 1,00 são adicionados ao saldo da sua conta para uso. O crédito não é cobrado e não gera uma fatura de serviço; consulte [Crédito de boas-vindas da assinatura](https://docs.aivax.net/pt-br/docs/pricing/product-pricing.md#subscription-welcome-credit).
- **Cobrança — Mínimo de recarga de crédito.** O mínimo agora é o equivalente em USD a R$ 5,00 antes de taxas e impostos, em vez de um US$ 3,00 fixo. O painel mostra o mínimo atual; consulte [Recargas de crédito](https://docs.aivax.net/pt-br/docs/pricing/product-pricing.md#credit-top-ups).
- **Inferência — Mais opções de roteamento.** A página Modelos mostra rotas disponíveis e preços por token para modelos suportados. Algumas rotas do Gemini cobram por tokens de entrada, incluindo entrada em cache, sem cobrança por tokens de saída; consulte [Provedores especiais](https://docs.aivax.net/pt-br/docs/inference/routing/special-providers.md) para saber como selecionar uma rota.

## Domingo, 6 de dezembro de 2026

Alterações disruptivas:

- **Decisões — Julia-1 removido.** `@supersonic-labs/julia-1` e seu alias `@supersonic-labs/julia:latest` não estão mais no catálogo de decisões semânticas e solicitações que os nomeiam são rejeitadas. Selecione outro modelo em `GET /api/v1/information/decisions-models.json` ou envie `@aivax/auto-lite` para seleção automática; consulte [Decisões Semânticas](https://docs.aivax.net/pt-br/docs/data-processing/decisions.md).
- **Planos — Limite diário de decisões semânticas removido.** Decisões semânticas agora são cobradas nas taxas normais por token de entrada em todos os planos e nenhum modelo de decisão relata `subscriptionUsage: true`. Os limites diários para embeddings de RAG, reranking Reflex e extração Fetch e OCR permanecem inalterados; consulte [Limites diários de assinatura incluídos](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#included-daily-subscription-allowances).

Alterações:

- **Modelos — Qwen4 35B A3B.** Use `@qwen/qwen4-35b-a3b` para raciocínio multimodal com entrada de texto, imagem e vídeo e uma janela de contexto de 1M de tokens; consulte [Modelos e nomes de gateway](https://docs.aivax.net/pt-br/docs/inference/ai-gateways/models-and-gateway-names.md).

## Sábado, 5 de dezembro de 2026

Alterações:

- **Modelos — MiniMax M4.** Use `@minimax/m4` para raciocínio multimodal com entrada de texto, imagem e vídeo, ou escolha `@aivax-subscription/minimax-m4` para usar a cota de assinatura; consulte [Modelos e nomes de gateway](https://docs.aivax.net/pt-br/docs/inference/ai-gateways/models-and-gateway-names.md) e [Modelos de assinatura](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md).

## Sexta-feira, 4 de dezembro de 2026

Alterações disruptivas:

- **Modelos — Roteador MiniMax latest atualizado.** `@model-router/minimax:latest` agora seleciona o MiniMax M4 em vez do MiniMax M3.1 Flash, com preços e comportamento de modelo diferentes. Use `@minimax/m3.1-flash` para manter o modelo anterior; consulte [Modelos e nomes de gateway](https://docs.aivax.net/pt-br/docs/inference/ai-gateways/models-and-gateway-names.md).

Correções:

- **Inferência — Fallback para entradas de arquivo.** A AIVAX pode rotear uma solicitação para outro provedor elegível quando o primeiro não pode aceitar sua entrada de arquivo. Se nenhum puder aceitá-la, o erro identifica a entrada não suportada quando esse motivo for conhecido; consulte [Roteamento de provedor](https://docs.aivax.net/pt-br/docs/inference/routing/setup-routing.md).

Alterações:

- **Conta — Uso por chave de API.** Em **Minha conta → Chaves de API**, copie o ID de cada chave e veja o uso cobrado atribuído a ela nas últimas 24 horas e no mês civil atual; cobranças não atribuídas à chave não são incluídas. Consulte [Gerenciar chaves](https://docs.aivax.net/pt-br/docs/authentication.md#manage-keys).
- **Planos — Armazenamento do plano Coder.** Coder Lite e Coder Plus têm cotas de armazenamento separadas em vez de usar a cota do plano Free; uploads além dessas cotas permanecem aceitos e não são cobrados separadamente. Consulte [Planos de codificação](https://docs.aivax.net/pt-br/docs/pricing/coding-plans.md).
- **RAG — Limites de documentos por plano.** O Pro permite 100× o limite de documentos por conta do Free e 50× o limite por coleção do Free; Max e Ultimate não têm limite por conta e permitem 250× e 500× o limite por coleção do Free. Criar um documento após atingir um limite retorna `400 Bad Request`; exclua documentos ou faça upgrade para continuar. Consulte [Planos e limites](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#rag-and-collections).

## Quinta-feira, 3 de dezembro de 2026

Alterações:
- **OAuth — Escolha qual conta autorizar.** Use **Alternar conta** na tela de consentimento para escolher uma conta salva ou entrar com uma conta diferente. Após entrar, você retorna à mesma solicitação de autorização; consulte [OAuth](https://docs.aivax.net/pt-br/docs/oauth.md).

## Quarta-feira, 2 de dezembro de 2026

Alterações disruptivas:

- **Clientes de chat — URLs de webhook de mensagens anteriores param de funcionar.** Desde 1º de dezembro, URLs de webhook sem a chave de integração são rejeitadas para Telegram, Z-API, Evolution API e Kapso. Copie a URL atual das configurações de integração e atualize-a no provedor, ou use **Atualizar hooks** para o Telegram; consulte [URLs de webhook](https://docs.aivax.net/pt-br/docs/inference/chat-clients/integrations.md#webhook-urls).
- **Decisões — O catálogo de modelos inclui roteadores automáticos por padrão.** `@aivax/auto` e `@aivax/auto-lite` relatam preços de tokens `null` porque o modelo selecionado determina o preço. Se seu cliente requer preços numéricos, use `?includeRouters=false`; consulte [Decisões Semânticas](https://docs.aivax.net/pt-br/docs/data-processing/decisions.md#discover-models-programmatically).

Correções:

- **Batch — Itens de fluxo de trabalho rejeitados.** Itens rejeitados por causa de sua entrada terminam com um erro de execução sem pausar o fluxo de trabalho. Consulte [Fluxos de trabalho em lote](https://docs.aivax.net/pt-br/docs/inference/batch/workflows.md).

## Terça-feira, 1º de dezembro de 2026

Alterações disruptivas:

- **Modelos — Nomes de modelos anteriores rejeitados.** Nomes de modelos substituídos na renomeação de 1º de novembro de 2026, aliases de decisão sem `:latest`, `@x-ai/grok-imagine-pro` e `@microsoft/mai-image-2.5-flash` agora são rejeitados, e AI gateways salvos que ainda armazenam um nome de modelo de linguagem anterior falham até serem atualizados. Gateways que armazenam um nome de modelo de imagem anterior não podem mais ser salvos e sua ferramenta de imagem de chat muda para `@black-forest-labs/flux-schnell`; substitua os nomes anteriores pelos retornados pelos catálogos de modelos, conforme mostrado na [entrada de 1º de novembro de 2026](https://github.com/aivaxlabs/docs/blob/master/archive/changelogs.md#sunday-november-1st-2026). Solicitações de voz, transcrição, tempo real e geração de imagem também aceitam apenas o nome público do catálogo.

Correções:

- **Conta — Datas de referência para faturas de uso mensal.** Faturas criadas a partir de um relatório de uso mensal mostram o mês cobrado separadamente das datas de emissão e pagamento.

Alterações:

- **Conta — Faturas para pagamentos offline.** Faturas manuais emitidas para pagamento fora da AIVAX aparecem em **Análises → Faturas** sem um link de pagamento online. Após o pagamento ser registrado, procure por **Recibo** ao lado da fatura.

## Segunda-feira, 30 de novembro de 2026

Alterações disruptivas:

- **Modelos — Modelos de assinatura OpenAI removidos.** `@aivax-subscription/gpt-6.2-astra`, `@aivax-subscription/gpt-6.2-sol` e `@aivax-subscription/gpt-6-luna` não estão mais disponíveis; solicitações e AI gateways salvos que ainda os usam falham até serem atualizados para outro [modelo de assinatura](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md) ou para os modelos integrados `@openai/gpt-6.2-astra`, `@openai/gpt-6.2-sol` e `@openai/gpt-6-luna`.

Correções:

- **Modelos — Pesquisa de modelo Claude.** O **Preenchimento automático** do Avi e o filtro `name` em `GET /api/v1/information/models.json` aceitam `claude-sonnet-5.5` e `claude-sonnet-5-5` para `@anthropic/claude-5.5-sonnet`. Consulte [Modelos e nomes de gateway](https://docs.aivax.net/pt-br/docs/inference/ai-gateways/models-and-gateway-names.md).

Alterações:

- **Conta — Notificações estruturadas.** As notificações agora mostram detalhes estruturados em um modal do painel, que abre automaticamente quando há notificações não lidas disponíveis. Abrir o modal marca as notificações da lista como lidas.
- **Decisões — Seleção automática de modelo.** Use `@aivax/auto-lite` para o modelo disponível de menor preço que aceita sua entrada, ou `@aivax/auto` para priorizar um preço de entrada próximo de US$ 0,50 por milhão de tokens. O uso segue o preço e o limite do modelo selecionado. Consulte [Seleção automática de modelo](https://docs.aivax.net/pt-br/docs/data-processing/decisions.md#automatic-model-selection).

## Domingo, 29 de novembro de 2026

Alterações:

- **Modelos — Novas tentativas de modelos de assinatura.** Quando o provedor que atende modelos de assinatura falha antes de começar a responder, a AIVAX tenta novamente esse provedor antes de retornar o erro, em vez de falhar a solicitação imediatamente. Consulte [Modelos de assinatura](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md).
- **Modelos — Novos modelos de assinatura.** Adiciona `@aivax-subscription/gpt-6.2-astra`, `@aivax-subscription/gpt-6.2-sol` e `@aivax-subscription/gpt-6-luna` ao catálogo de modelos de assinatura. Consulte [Modelos de assinatura](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md).
- **Decisões — Bison 1.** Adiciona `@baseten/bison-1`, com contexto de 32K, entrada de imagem e perguntas de sim/não, múltipla escolha e pontuação. Consulte [Descobrir modelos programaticamente](https://docs.aivax.net/pt-br/docs/data-processing/decisions.md#discover-models-programmatically).
- **Conta — Contagens de tokens para modelos de assinatura.** A página Uso mostra os tokens de entrada, tokens em cache e tokens de saída de cada modelo junto com sua participação no uso da assinatura quando o provedor relata o uso de tokens.

## Sábado, 28 de novembro de 2026

Alterações disruptivas:

- **RAG — Atualizações de documentos impõem limites de referência e tags.** Atualizar um documento com **Criar ou Atualizar Documento** ou o upload **Indexar Documentos (JSONL)** agora retorna um erro de validação quando sua referência excede 64 caracteres ou tem mais de 128 tags, e um upload com uma linha inválida não salva nenhum de seus documentos. Envie a referência e as tags dentro desses limites com cada atualização; consulte [Anatomia de um documento](https://docs.aivax.net/pt-br/docs/rag/documents.md#anatomy-of-a-document).

## Sexta-feira, 27 de novembro de 2026

Alterações disruptivas:

- **Planos — Cotas menores de modelos de assinatura em planos Enterprise.** A cota mensal de modelos de assinatura é reduzida no Pro, Max e Ultimate, com efeito imediato para o ciclo atual: cerca de 40% menos no Pro e no Max e metade no Ultimate, que agora inclui 10× a cota do Pro (era 12,5×) enquanto o Max ainda inclui 5×. Consulte as estimativas atualizadas em [Modelos de assinatura](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md#available-models). Solicitações acima da nova cota retornam `429 Too Many Requests`; para mais uso de modelos de assinatura, consulte os novos planos de codificação. Consulte [Cota mensal de modelos de assinatura](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#monthly-subscription-model-quota).

Alterações:

- **Planos — Planos de codificação.** Coder Lite (US$ 8/mês) e Coder Plus (US$ 39/mês) incluem 3× e 15× a cota de modelos de assinatura do Pro com limites de inferência maiores que o Free, sem taxa de serviço em recargas de crédito e mantêm os limites do Free para outros recursos; assine pela API de assinaturas e leia o tipo de plano em `planType` em `GET /api/v1/accounts`. Consulte [Planos de codificação](https://docs.aivax.net/pt-br/docs/pricing/coding-plans.md).
- **Planos — Contas verificadas.** Contas que tiveram um plano pago, ou que têm pelo menos 30 dias e adicionaram pelo menos US$ 10 em créditos, tornam-se verificadas e obtêm limites de inferência Free maiores e nenhum limite de contexto de entrada; `GET /api/v1/accounts` relata `isVerified`. Consulte [Contas verificadas](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#verified-accounts).
- **Documentação — Nova seção Preços.** Planos e limites, planos de codificação, preços de produtos e Compartilhamento de Dados agora estão agrupados em [Preços](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md); endereços de páginas anteriores redirecionam para os novos.
- **Legal — Revisão 1.5 dos Termos de Uso e da Política de Privacidade.** Os [Termos de Uso](https://docs.aivax.net/pt-br/docs/legal/terms-of-service.md) agora definem um limite agregado de responsabilidade, estendem a indenização à sua escolha de modelos, provedores e opções de roteamento e permitem que a AIVAX suspenda o roteamento para um provedor após um incidente de segurança, o que pode tornar modelos que dependem dele indisponíveis. A [Política de Privacidade](https://docs.aivax.net/pt-br/docs/legal/privacy-policy.md) e os [Processadores de Dados](https://docs.aivax.net/pt-br/docs/legal/third-party-processors.md) afirmam que as classificações de tratamento de dados dos provedores, como retenção zero de dados, são declaradas por cada provedor.
- **Modelos — Novo modelo de assinatura.** Adiciona `@aivax-subscription/glm-5.4`, o GLM-5.4 da Z.ai, ao catálogo de modelos de assinatura. Consulte [Modelos de assinatura](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md).
- **Planos — Limites maiores de embeddings de RAG.** O limite diário para embeddings de pesquisa e inserção de RAG agora é 25× o limite do Free no Pro (era 15×), 500× no Max (era 50×) e 2.500× no Ultimate (era 100×); o limite do Free permanece inalterado. Consulte [Limites diários de assinatura incluídos](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#included-daily-subscription-allowances).
- **Planos — Métricas ao vivo de modelos de assinatura.** A [página de Preços](https://aivax.net/pricing) agora mostra a taxa de transferência, latência, tempo de atividade e uso incluído estimado de cada modelo de assinatura por plano nas últimas 24 horas, com uma tendência para cada um, e permite escolher o plano para comparar.

## Quinta-feira, 26 de novembro de 2026

Correções:

- **Inferência — `prompt_tokens` inclui entrada em cache.** Em conclusões de chat, `usage.prompt_tokens` conta a entrada completa, incluindo `prompt_tokens_details.cached_tokens`, como no formato OpenAI, portanto `total_tokens` é igual a `prompt_tokens` mais `completion_tokens`. Se você adicionou `cached_tokens` a `prompt_tokens`, pare de adicioná-lo. Consulte [Cache](https://docs.aivax.net/pt-br/docs/inference/chat-completions/caching.md).

Alterações:

- **Modelos — Velocidade dos modelos de assinatura.** Modelos de assinatura agora mostram sua taxa de transferência medida (tokens por segundo, incluindo raciocínio) e latência (segundos até o primeiro token) na [página Modelos](https://aivax.net/models) e no catálogo de modelos.

## Quarta-feira, 25 de novembro de 2026

Alterações:

- **Inferência — Gerações assíncronas.** Adicione `"async": true` a solicitações de conclusões de chat, Responses, Messages, processamento de dados, geração de imagem e voz, transcrição, Agentic Test, reranking, pesquisa na web e busca na web para enfileirá-las: a API responde com HTTP `202` e um ID, e você busca o resultado armazenado ou recebe um webhook quando estiver pronto. Gerencie itens enfileirados em `/api/v1/async-generations`; solicitações de streaming e chaves de API públicas não podem ser enfileiradas. Consulte [Gerações assíncronas](https://docs.aivax.net/pt-br/docs/inference/batch/async-generations.md).

## Terça-feira, 24 de novembro de 2026

Alterações disruptivas:

- **Geração de imagem — Grok Imagine Pro e MAI-Image-2.5 Flash removidos.** `@x-ai/grok-imagine-pro` e `@microsoft/mai-image-2.5-flash` não estão mais no catálogo. Até 1º de dezembro de 2026, solicitações e gateways que os nomeiam são atendidos por `@x-ai/grok-imagine-image-2.0` e `@microsoft/mai-image-2.7-flash`, aos preços desses modelos; atualize-os antes dessa data. Consulte [Geração de imagem](https://docs.aivax.net/pt-br/docs/generations/images.md).

Alterações:

- **Geração de imagem — Novos modelos.** Adiciona `@microsoft/mai-image-2.7` (US$ 0,029 por imagem de saída mais US$ 0,025 por imagem de referência por saída), `@microsoft/mai-image-2.7-flash` (US$ 0,008 mais US$ 0,008), `@bytedance/seedream-5.5` (US$ 0,035 mais US$ 0,008), `@minimax/minimax-h3-image` (US$ 0,004 mais US$ 0,006) e `@minimax/minimax-h3-image-highspeed` (US$ 0,008 mais US$ 0,013). Todos eles suportam edição com imagem de referência. Consulte [Geração de imagem](https://docs.aivax.net/pt-br/docs/generations/images.md).
- **Geração de imagem — Modelos mais antigos obsoletos.** `@microsoft/mai-image-2.6`, `@microsoft/mai-image-2.6-flash` e `@openai/gpt-image-2` agora estão marcados como obsoletos. Eles continuam funcionando por enquanto; migre para `@microsoft/mai-image-2.7`, `@microsoft/mai-image-2.7-flash` ou `@openai/gpt-image-2.6-flare`.
- **Geração de imagem — Atualização de preço do Qwen Image 2.1.** `@qwen/qwen-image-2.1` agora custa US$ 0,042 por imagem de saída, abaixo de US$ 0,06, mais US$ 0,035 por imagem de referência por saída, abaixo de US$ 0,13.

## Segunda-feira, 23 de novembro de 2026

Alterações:

- **Inferência — Endpoints Responses e Anthropic Messages.** Adiciona `POST /v1/responses` (também `/api/v1/responses`), seguindo a especificação Open Responses e compatível com clientes da API OpenAI Responses, e `POST /v1/messages` (também `/api/v1/messages`), compatível com a API Anthropic Messages, seus SDKs e o Claude Code. Ambos aceitam um nome de modelo integrado ou um AI Gateway como `model`, suportam streaming, ferramentas de função, imagens, arquivos e raciocínio, e são cobrados como conclusões de chat. O endpoint Responses não tem estado, portanto envie a conversa completa em `input`. O cabeçalho `x-api-key` também é aceito para autenticação.
- **Observabilidade — Pesquisa de conversas aprimorada.** A pesquisa de texto livre agora pode ser combinada com filtros em `GET /api/v1/conversations`, que também aceita filtros `--id`, `--token` e `--rid` e retorna `conversationToken` e `requestId`. O comando `conversations list` da CLI adiciona `--search`, `--id`, `--token` e `--request-id`.

## Sexta-feira, 20 de novembro de 2026

Alterações:

- **Conta — Renovação mensal da cota de modelos de assinatura.** A cota mensal de modelos de assinatura agora é renovada um mês após seu primeiro uso em cada ciclo em vez do dia 1º de cada mês. `resetAt` na resposta do saldo da conta mostra a próxima renovação.
- **Modelos — Novos modelos de assinatura.** Adiciona `@aivax-subscription/qwen3.8-max`, `@aivax-subscription/step-5-preview` e `@aivax-subscription/grok-4.7` ao catálogo de modelos de assinatura. Consulte [Modelos de assinatura](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md).
- **AI gateways — Alternância de acesso à internet para a ferramenta Bash virtual.** As configurações do AI gateway agora incluem uma opção **Permitir acesso à internet** para a ferramenta Bash virtual, ativada por padrão. Desative-a para executar comandos totalmente offline.
