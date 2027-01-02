Source: https://docs.aivax.net/pt-br/docs/legal/changelogs.html

# Registros de alterações

Alterações nos produtos, serviços e na API pública da AIVAX.

Esta página lista as alterações dos últimos 14 dias. Entradas mais antigas são mantidas no [arquivo de registros de alterações](https://github.com/aivaxlabs/docs/blob/master/archive/changelogs.md).

## Alterações futuras

Alterações anunciadas que entrarão em vigor em uma data futura e podem exigir ação.

- **Modelos de assinatura — Qwen 3.8 Max removido em 4 de janeiro de 2027.** `@aivax-subscription/qwen3.8-max` será removido do catálogo de assinaturas após essa data, então mude para `@aivax-subscription/qwen4-max` (mesma cota mensal) ou outro [modelo de assinatura](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md). Solicitações e gateways salvos que nomeiam `@qwen/qwen3.8-max` não são afetados porque o modelo regular permanece disponível nas taxas de saldo.

## Sábado, 2 de janeiro de 2027

Alterações:

- **Gateways de IA — Validação opcional de JSON de chamadas de ferramentas.** A preferência da conta `validateToolCalls` (desativada por padrão) valida os argumentos JSON de ferramentas que declaram um esquema JSON, corrigindo primeiro os argumentos malformados. Argumentos que permanecem inválidos são retornados ao modelo como um resultado de ferramenta de erro para nova tentativa. Chamadas para ferramentas não declaradas, ou ferramentas sem um esquema JSON declarado, são sempre encaminhadas sem alterações mesmo quando ativado. Consulte [Validação de JSON de chamadas de ferramentas](https://docs.aivax.net/pt-br/docs/inference/ai-gateways/concepts.md#tool-call-json-validation).

## Sexta-feira, 1º de janeiro de 2027

Alterações incompatíveis:

- **Shell — Comando `tool` unificado.** Ferramentas movidas para o shell virtual não se tornam mais comandos individuais; invoque-as por meio de `tool <name>`, como `tool my_tool -d '{"query": "..."}'`, envie JSON por pipe para `tool <name>`, ou chame `tool <name>` diretamente quando ela não recebe argumentos. Atualize prompts salvos e scripts de shell para a nova sintaxe; execute `tool --help` para listar as ferramentas disponíveis e `tool <name> --help` para ver o esquema de argumentos de uma ferramenta. Consulte [Sandboxing do shell](https://docs.aivax.net/pt-br/docs/tools/shell.md#adapting-tools-for-shell).

Correções:

- **Clientes de chat — Arquivos não suportados no Telegram e na Evolution API.** Quando `uploadUnsupportedFiles` está ativado no cliente de chat, documentos não-PDF não suportados enviados pelo Telegram ou pela Evolution API são passados ao modelo como um link para download. Sem isso, o assistente responde que o formato não é suportado e pede texto, uma imagem, áudio ou um PDF.

Alterações:

- **Modelos de assinatura — Roteador de volume.** `@aivax-subscription/volume` seleciona automaticamente o modelo de assinatura que atualmente entrega o maior volume mensal de tokens para a cota do seu plano, e usa a mesma cota mensal que outros modelos de assinatura. Consulte [Modelos de assinatura](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md).
- **Decisões — Preço do Raven 1.** `@langchain/raven-1` agora cobra tokens de entrada a US$0,001875 por milhão; tokens de saída permanecem gratuitos. Consulte [Decisões semânticas](https://docs.aivax.net/pt-br/docs/data-processing/decisions.md).
- **Decisões — Fallback de modelo para endpoints ausentes.** Quando o provedor relata que um endpoint de modelo de decisão está indisponível (HTTP 404), a solicitação é atendida por outro modelo compatível, e a cobrança segue o modelo que responde. Nomear um modelo específico, caso contrário, mantém o fallback automático desativado. Consulte [Decisões semânticas](https://docs.aivax.net/pt-br/docs/data-processing/decisions.md).
- **Conta — Preferências de notificação.** Use o link de cancelamento de inscrição em um e-mail de notificação opcional para desativar todos os alertas opcionais no console e por e-mail sem fazer login. Mensagens essenciais de segurança, cobrança e conta permanecem ativadas; você pode reativar alertas individuais em **Conta → Notificações**.
- **Console — Anúncios.** Anúncios podem incluir uma imagem e botões de ação no console e por e-mail.

## Quinta-feira, 31 de dezembro de 2026

Correções:

- **AIVAX Coder — Leituras ausentes.** A [tabela de modelos](https://coder.aivax.net/#models) marca a última leitura disponível com um asterisco quando uma nova está ausente. Nos gráficos de 48 horas, **≈** marca uma leitura anterior mantida até a próxima medição.

Alterações:

- **AIVAX Coder — Pontuações de inteligência.** Ordene a [tabela de modelos](https://coder.aivax.net/#models) por Inteligência para comparar as pontuações gerais do [LiveBench 2.0](https://docs.aivax.net/pt-br/docs/inference/ai-gateways/models-and-gateway-names.md#benchmark-quality-metrics) onde disponíveis.

- **AIVAX Coder — Estimativas mensais.** A [tabela de modelos](https://coder.aivax.net/#models) mostra janelas de contexto e estima solicitações mensais, tokens e créditos equivalentes do catálogo.

- **AIVAX Coder — Picos de 30 dias.** Os [cartões Lite e Plus](https://coder.aivax.net/#plans) mostram cada um os três maiores valores estimados do catálogo para a cota mensal nos últimos 30 dias, e o recibo do Lite mostra cinco. Os cartões também listam limites de solicitações simultâneas e esclarecem que as janelas de contexto variam por modelo.

## Quarta-feira, 30 de dezembro de 2026

Alterações incompatíveis:

- **Modelos — Nomes legados aposentados antecipadamente.** Solicitações, gateways e fluxos de trabalho que usam nomes de modelos aposentados ou aliases de roteamento não redirecionam mais para substitutos, antes do prazo anteriormente anunciado de 15 de janeiro de 2027. Substitua `@upstage/solar-mini4.5-preview` por `@upstage/solar-mini4.5`, `@qwen/qwen3.8-27b-abliterated` por `@huihui/qwen3.8-27b-abliterated`, e outros nomes aposentados por um [modelo atual do catálogo](https://docs.aivax.net/pt-br/docs/inference/ai-gateways/models-and-gateway-names.md).

- **Modelos de assinatura — Qwen 3.8 Max anunciado para remoção em 4 de janeiro de 2027.** `@aivax-subscription/qwen3.8-max` está obsoleto e será removido após essa data; mude para `@aivax-subscription/qwen4-max` ou outro [modelo de assinatura](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md) antes disso.

Correções:

- **Conclusões de chat — Cache de prompt.** Relatórios de uso incluem tokens de entrada em cache relatados pelo provedor, incluindo aqueles de respostas em streaming do DeepSeek. Modelos com uma [taxa de cache de prompt](https://docs.aivax.net/pt-br/docs/inference/chat-completions/caching.md#prompt-caching) cobram esses tokens a essa taxa.

- **Decisões — Roteamento automático.** Com `@aivax/auto` ou `@aivax/auto-lite`, outro modelo compatível pode processar entradas que um modelo rejeita. Consulte [Decisões](https://docs.aivax.net/pt-br/docs/data-processing/decisions.md).

- **Modelos — Rankings de benchmark.** Benchmarks de modelos no Discover agora incluem todos os modelos do catálogo medidos na edição do LiveBench exibida pela AIVAX, incluindo variantes recém-lançadas como o Kimi K3.2 Flash. Consulte [Métricas de qualidade de benchmark](https://docs.aivax.net/pt-br/docs/inference/ai-gateways/models-and-gateway-names.md#benchmark-quality-metrics).

- **Uso e limites — Totais de entrada em cache.** O [detalhamento mensal da assinatura](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#cota-mensal-de-modelo-de-assinatura) soma os tokens de entrada em cache relatados para cada modelo, mesmo quando algumas solicitações não têm contagens de cache. Um traço significa que nenhuma solicitação para aquele modelo relatou uma contagem.

- **Modelos de assinatura — Indisponibilidade temporária.** Solicitações para [modelos de assinatura](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md) ainda podem ser concluídas durante problemas temporários de disponibilidade. A AIVAX não reinicia um stream parcialmente gerado.

Alterações:

- **Modelos — Gemini Helium renomeado.** Use `@google/gemini-4-helium` em solicitações e em [configurações de gateway](https://docs.aivax.net/pt-br/docs/inference/ai-gateways/models-and-gateway-names.md) salvas. O nome anterior `@google/gemini-helium` ainda resolve para o mesmo modelo.

- **Console e API — Tags de recursos.** [Marque e filtre](https://docs.aivax.net/pt-br/docs/overview.md#organize-resources-with-tags) Gateways de IA, coleções RAG, clientes de chat, sessões e habilidades. Suas listas de API suportam paginação opcional e mantêm o formato de resposta existente quando você omite `page`, `per-page` e `tags`.

- **Cobrança — Reembolsos no histórico de faturas.** Em Analytics → Faturas, [pagamentos reembolsados](https://docs.aivax.net/pt-br/docs/pricing/product-pricing.md#refunds-in-invoice-history) mostram o status **Reembolsado**, o valor devolvido e a data do reembolso ao lado do valor original.

- **Modelos de assinatura — Kimi K3.2 Flash.** Use `@aivax-subscription/kimi-k3.2-flash` com sua [cota de assinatura](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md). Ele compartilha a cota com os outros modelos de assinatura; consulte [Modelos de assinatura](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md).

- **Modelos — Métricas de benchmark no catálogo de modelos.** `GET /api/v1/information/models.json` agora inclui `qualityMetrics` (medições de inteligência, tempo, custo e tokens de saída do LiveBench) e `qualityMetricsReleaseDate` para modelos com resultados completos de benchmark, para que os aplicativos possam ler as mesmas pontuações exibidas nos benchmarks de modelos do console. Consulte [Métricas de qualidade de benchmark](https://docs.aivax.net/pt-br/docs/inference/ai-gateways/models-and-gateway-names.md#benchmark-quality-metrics).

## Terça-feira, 29 de dezembro de 2026

Alterações:

- **AIVAX Coder — Métricas da rota Balanced.** A [tabela de modelos](https://coder.aivax.net/#models) usa a rota Balanced atual de cada modelo para vazão, latência, tempo de atividade, tokens mensais estimados e equivalência de catálogo. Os gráficos ainda mostram observações históricas entre rotas.
- **Conta — Alertas de segurança não suspendem contas.** A AIVAX continua enviando alertas por e-mail e notificações no console para logins incomuns, uso de chave de API e picos de consumo. Esses alertas não suspendem mais sua conta; [revise qualquer atividade que você não reconheça](https://docs.aivax.net/pt-br/docs/authentication.md#security-alerts).
- **OAuth — Troca segura de código para provedores verificados.** Provedores registrados podem trocar um código de uso único em seu servidor dentro de 60 segundos, em vez de receber um token de acesso no redirecionamento. Com permissão e consentimento do usuário, eles podem solicitar informações adicionais protegidas da conta por meio de `AccountRole`, que relata `isAdmin` sem conceder acesso administrativo; consulte [OAuth](https://docs.aivax.net/pt-br/docs/oauth.md#verified-providers-exchange-a-code-for-the-token).

## Segunda-feira, 28 de dezembro de 2026

Alterações incompatíveis:

- **Clientes de chat — Contexto de prompt nos logs de conversa.** Quando o registro de conversas está ativado, [Enviar Prompt `context`](https://docs.aivax.net/pt-br/docs/inference/chat-clients/web-client.md#add-disposable-context-to-the-last-user-message) agora aparece em Conversas e exportações, mesmo com `commit: false`. Omita ou redija dados que devem ficar fora dos logs; o histórico da sessão ainda exclui `context`.

Correções:

- **Batch — Resultados salvos.** Itens concluídos mantêm sua saída e pontuação de confiança se um [fluxo de trabalho em lote](https://docs.aivax.net/pt-br/docs/inference/batch/workflows.md) levar mais tempo para terminar devido a um erro temporário de serviço.
- **RAG — Termos de busca.** Para [buscas semânticas](https://docs.aivax.net/pt-br/docs/rag/semantic-search.md) v1 e geração de respostas, um tipo de campo `terms` inválido retorna `400 Bad Request`. Envie uma string ou um array de strings.
- **Conta — Verificação CAPTCHA.** Durante o registro e a [autorização OAuth](https://docs.aivax.net/pt-br/docs/oauth.md), uma interrupção temporária de verificação retorna `503 Service Unavailable`. Tente novamente mais tarde.
- **Inferência — Erros de resposta.** Se o serviço do modelo enviar JSON malformado, as [conclusões de chat](https://docs.aivax.net/pt-br/docs/inference/chat-completions/streaming.md) relatam um erro de serviço em um stream aberto ou retornam `503 Service Unavailable` antes do início da resposta.

## Domingo, 27 de dezembro de 2026

Alterações incompatíveis:

- **Cobrança — Limite de links de recarga de créditos.** Cada conta agora pode criar até 3 links de recarga de créditos por hora, compartilhados entre métodos de pagamento, em vez de 3 por minuto e 10 a cada 2 horas. Solicitações acima do limite retornam `429 Too Many Requests`; aguarde antes de criar outro link em vez de tentar em loop. Consulte [Recargas de créditos](https://docs.aivax.net/pt-br/docs/pricing/product-pricing.md#credit-top-ups).

Correções:

- **RAG — Atrasos de busca.** [Buscas semânticas](https://docs.aivax.net/pt-br/docs/rag/semantic-search.md) são concluídas mais rapidamente. [Reordenação Reflex](https://docs.aivax.net/pt-br/docs/rag/reflex.md) e [resumo](https://docs.aivax.net/pt-br/docs/data-processing/summarization.md) continuam quando um serviço de suporte está indisponível.

Alterações:

- **Conta — Alertas de segurança.** A AIVAX envia um alerta por e-mail e uma notificação no console quando detecta um login ou uso de chave de API de um país incomum, ou um pico incomum de consumo. Se você não reconhecer a atividade, revogue as chaves de API afetadas, redefina a chave de login e entre em contato com o suporte; consulte [Alertas de segurança](https://docs.aivax.net/pt-br/docs/authentication.md#security-alerts).
- **Modelos de assinatura — Roteamento Pareto.** [Pareto High e Low](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md) agora classificam apenas variantes com resultados completos na edição selecionada do LiveBench. Isso pode mudar qual modelo trata uma solicitação sem alterar as configurações do seu gateway.
- **Modelos — Discover.** Compare modelos por inteligência, tempo, custo e tokens de saída por tarefa no [Discover](https://console.aivax.net/dashboard/models). Você também pode navegar pelos modelos mais recentes de texto, áudio, imagem e decisão e verificar descontos disponíveis.

## Sábado, 26 de dezembro de 2026

Alterações incompatíveis:

- **Modelos — Modelos removidos.** Os seguintes modelos não são mais oferecidos para novas seleções: `@unbiased/pareto-26.10`, `@unbiased/pareto-26.9`, `@meituan/longcat-2.0`, `@minimax/m2`, `@minimax/m2.1`, `@nex-agi/nex-n2.6`, `@nex-agi/nex-n2.5-pro`, `@nex-agi/nex-n2.5-mini`, `@thinkingmachines/inkling-small`, `@z-ai/glm-5-turbo`, `@tencent/hy3`, `@tencent/hy4-preview`, `@moonshotai/kimi-k2`, `@moonshotai/kimi-k2-thinking`, `@qwen/qwen3.8-flash-next`, `@qwen/qwen3-next-80b-a3b-think`, `@inclusionai/ling-3.0-flash-vl`, `@upstage/solar-mini4`, `@x-ai/grok-build-0.1`, Inception Mercury 2, 2.5 e 3, MiMo-V2.5 e V2.5 Pro, o3, o3-mini, o4-mini, Gemini 2.5 Pro, Gemini 2.5 Flash e Step 5 Preview. Os aliases de roteamento `@model-router/pareto:latest` e `@model-router/mercury:latest` também foram removidos do catálogo. Gateways e fluxos de trabalho existentes que ainda nomeiam um modelo ou alias removido continuam resolvendo para um sucessor atual até 15 de janeiro de 2027; após essa data, eles param de resolver. Aponte os gateways para um modelo atual do [catálogo de modelos](https://docs.aivax.net/pt-br/docs/inference/ai-gateways/models-and-gateway-names.md) antes disso.
- **Modelos — Ember-1 e Savant 1.4 obsoletos.** `@fireworks/ember-1` e `@subq/savant-1.4` estão obsoletos e não são mais oferecidos por padrão. Para o Savant, use `@subq/savant-1.5`.
- **Decisões semânticas — Modelos removidos.** `@liquid/d1`, `@liquid/d1.1`, `@liquid/d1.2-ultra`, `@nace-ai/drex-v1.5`, `@nace-ai/drex-max`, `@nace-ai/drex-v2.0` e `@inception/mercury-decide` não são mais oferecidos como modelos de decisão. Seleções existentes continuam resolvendo para um sucessor atual até 15 de janeiro de 2027.

Correções:

- **Transcrição — Preço do Whisper Large v3 Turbo.** `@openai/whisper-large-v3-turbo` agora é cobrado a $0,012/hora.

Alterações:

- **Modelos — Novos modelos de texto.** Você pode selecionar `@moonshotai/kimi-k3.2-flash`, `@meta/muse-ember-1.1`, `@thinkingmachines/inkling-2-small`, `@inclusionai/ling-3.2-flash` e `@inclusionai/ling-3.2-air` por [nome do modelo](https://docs.aivax.net/pt-br/docs/inference/ai-gateways/models-and-gateway-names.md).
- **Modelos — Opções de esforço de raciocínio.** Claude Sonnet 5.5 e Fable 5.1 não oferecem mais o nível de esforço `none`, o GLM 5.2 agora oferece a lista completa de esforços, incluindo `minimal` e `none`, o Beam 1.0 não oferece mais `minimal`, e o Ember-1 agora oferece `none`.
- **Modelos de imagem — Novos modelos e preços corrigidos.** `@sourceful/riverflow-v2.7-pro`, `@meta/muse-image-2` e `@openmoss/moss-image` estão disponíveis, e os preços de vários modelos de imagem existentes foram corrigidos. Consulte [Preços de geração de imagens](https://docs.aivax.net/pt-br/docs/pricing/product-pricing.md).
- **Transcrição — Novos modelos.** Inworld STT 1.5, Voxtral Small e Mini Transcribe 3.1, Azure LLM Speech, Parakeet Ultra e Muse Voice Transcribe 1.0 estão disponíveis.
- **Texto para fala — Novos modelos.** Inworld TTS 2, Inworld TTS 2 Flash, Chatterbox Multilingual e Chatterbox Turbo estão disponíveis como fontes de áudio de gateway.
- **Reordenação — Voyage Rerank 2.5.** `@voyageai/rerank-2.5` e `@voyageai/rerank-2.5-lite` estão disponíveis.
- **Decisões semânticas — Novo modelo e suporte mais amplo a imagens.** `@subquadratic/subq-snap-1.3` está disponível, e vários modelos de decisão agora aceitam entrada de imagem.

## Sexta-feira, 25 de dezembro de 2026

Alterações:

- **Assinaturas — Disponibilidade de planos.** Planos de assinatura agora relatam um valor `availability` em `GET /api/v1/subscriptions` e `GET /api/v1/information/plans.json`: `AllowPurchases` aceita novas assinaturas e renovações, `AllowRenewals` renova apenas assinaturas existentes, e `NotRenewable` encerra a assinatura no final do ciclo pago e retorna a conta para o Free. Consulte [Renovação de assinatura](https://docs.aivax.net/pt-br/docs/pricing/product-pricing.md#renovação-de-assinatura).

## Quinta-feira, 24 de dezembro de 2026

Alterações incompatíveis:

- **Modelos de assinatura — Limites de contexto e saída.** Os limites agora variam por modelo, e algumas solicitações podem ser rejeitadas ou produzir saída mais curta. Verifique o [catálogo de modelos](https://console.aivax.net/dashboard/models) e ajuste os tamanhos das solicitações; os limites do Pareto podem mudar com o modelo selecionado. Consulte [Modelos de assinatura](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md#context-and-output-limits).

Correções:

- **Inferência — Roteamento Balanced.** [`Balanced`](https://docs.aivax.net/pt-br/docs/inference/routing/setup-routing.md) considera preço e desempenho do provedor ao selecionar uma rota.

Alterações:

- **Modelos — HY4.1 Flash.** Use `@tencent/hy4.1-flash` para um modelo multimodal de raciocínio de pesos abertos com uma janela de contexto de 1M de tokens, entrada de imagem e raciocínio que pode ser ativado ou desativado. O roteamento usa os provedores disponíveis para o modelo; consulte [Provedores](https://docs.aivax.net/pt-br/docs/inference/providers.md).
- **Modelos — GLM 5.4 Abliterated.** Use `@z-ai/glm-5.4-abliterated` para uma variante sem restrições do GLM 5.4 com a capacidade `Uncensored`. Verifique os provedores disponíveis do modelo antes de usar, e leia [Modelos abliterados](https://docs.aivax.net/pt-br/docs/inference/providers.md#abliterated-models) antes de enviar dados.

## Quarta-feira, 23 de dezembro de 2026

Alterações incompatíveis:

- **Inferência — Códigos de erro padronizados.** Para falhas reconhecidas, `error.code` e `error.type` podem diferir dos valores originais do provedor em respostas HTTP e streams. Mude para [códigos de erro da AIVAX](https://docs.aivax.net/pt-br/docs/inference/chat-completions/troubleshooting.md#error-codes) como `context_length_exceeded` e mantenha um fallback para erros não reconhecidos.

Correções:

- **Inferência — Disponibilidade do provedor.** A disponibilidade do provedor pode afetar a rota selecionada e seu preço, incluindo com `Cheapest`. Consulte [Roteamento de provedores](https://docs.aivax.net/pt-br/docs/inference/routing/setup-routing.md).

- **Decisões semânticas — Nome do modelo Flash.** `@perplexity/pplx-decider-flash` resolve para o modelo Flash atual, correspondendo ao seu alias versionado.

Alterações:

- **Inferência — Seleção de endpoint GPT-OSS.** Em `@openai/gpt-oss-120b` e `@openai/gpt-oss-20b`, `groq` ainda corresponde a ambos os endpoints. Use `groq-alt` para [selecionar apenas o endpoint alternativo](https://docs.aivax.net/pt-br/docs/inference/routing/setup-routing.md#override-routing-per-request).
- **Inferência — Preferências de roteamento de provedores.** Mudanças em latência, vazão e disponibilidade podem afetar qual provedor trata sua solicitação. Consulte [roteamento de provedores](https://docs.aivax.net/pt-br/docs/inference/routing/setup-routing.md).

## Terça-feira, 22 de dezembro de 2026

Alterações incompatíveis:

- **Inferência — Limites de geração simultânea mais baixos.** Cada conta agora tem um limite separado de geração simultânea para Global, BYOK e [modelos de assinatura](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md): o limite de assinatura cai de 12, 64 e 256 para 6, 8 e 12 no Pro, Max e Ultimate, e contas Free não verificadas caem de 5 e 10 para 3 Global e 4 BYOK. Reduza o paralelismo dos seus agentes e trabalhadores para os novos limites, porque solicitações acima deles aguardam e depois falham com `429 Too Many Requests`. Consulte [Limites de geração simultânea](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#concurrent-generation-limits).
- **Modelos — Aliases de roteamento Claude.** `@model-router/claude:frontier` agora seleciona o Opus 5.6 e `@model-router/claude:mid` seleciona o Sonnet 5.6. Para permanecer no 5.5, [especifique o nome do modelo](https://docs.aivax.net/pt-br/docs/inference/ai-gateways/models-and-gateway-names.md) `@anthropic/claude-5.5-opus` ou `@anthropic/claude-5.5-sonnet`, respectivamente.
- **Modelos — Qwen 3.8 27B abliterated renomeado.** O modelo agora é listado como `@huihui/qwen3.8-27b-abliterated`. Solicitações e gateways que usam o nome anterior `@qwen/qwen3.8-27b-abliterated` continuam funcionando até 15 de janeiro de 2027; consulte [Modelos e nomes de gateway](https://docs.aivax.net/pt-br/docs/inference/ai-gateways/models-and-gateway-names.md).

Correções:

- **Console — Formatação de notificações.** Notificações administrativas escritas em Markdown agora mantêm sua formatação no painel e no e-mail: parágrafos separados por uma linha em branco, ênfase, listas e links.

Alterações:

- **Inferência — Limites de geração simultânea mais altos no Ultimate.** O Ultimate agora executa até 250 gerações Global e 1.000 BYOK ao mesmo tempo, acima de 80 e 250. Consulte [Limites de geração simultânea](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#concurrent-generation-limits).
- **Modelos — Novos modelos de texto.** Você pode selecionar `@anthropic/claude-5.6-opus`, `@anthropic/claude-5.6-sonnet`, `@subq/savant-1.5` e `@prime-intellect/intellect-4` por [nome do modelo](https://docs.aivax.net/pt-br/docs/inference/ai-gateways/models-and-gateway-names.md).

## Segunda-feira, 21 de dezembro de 2026

Correções:

- **Gateways — Unicode inválido em resultados de ferramentas.** Se uma [ferramenta MCP](https://docs.aivax.net/pt-br/docs/tools/mcp.md) retornar um caractere Unicode incompleto, os logs da sua conta identificam o servidor e a ferramenta para que você possa verificar a resposta.
- **Assinaturas — Atualizações de uso atrasadas.** Sua [cota do plano de codificação](https://docs.aivax.net/pt-br/docs/pricing/coding-plans.md) reflete o uso confirmado mesmo quando os relatórios de uso chegam atrasados.

Alterações:

- **AIVAX Coder — Comparações de modelos.** A [tabela de modelos](https://coder.aivax.net/#models) agora mostra estimativas atuais de equivalência e tokens mensais. Vazão, tempo até o primeiro token e tempo de atividade horário mostram o percentil 99 das últimas seis horas.

## Domingo, 20 de dezembro de 2026

Alterações incompatíveis:

- **RAG — Nomes de documentos duplicados.** Uploads multipart JSONL (v1) retornam HTTP 400 se um arquivo repetir um `docId`. [Use uma linha por documento](https://docs.aivax.net/pt-br/docs/rag/documents.md#batch-import) e dê nomes distintos a documentos distintos.
- **Chat Completions — Erros de contexto.** Para estouro de contexto, erros HTTP e em streaming preservam a mensagem de rejeição do provedor e quaisquer campos originais `type` e `code`; verifique ambos os campos para `context_too_large` ou `context_length_exceeded` antes de encurtar automaticamente uma conversa. Consulte [Solução de problemas](https://docs.aivax.net/pt-br/docs/inference/chat-completions/troubleshooting.md).

Alterações:

- **Coder — Métricas de modelos.** A [tabela de modelos](https://coder.aivax.net/#models) usa os últimos sete dias para tempo mediano até o primeiro token, tokens medianos por segundo e equivalência de plano. O tempo de atividade ainda cobre as últimas 24 horas.
- **Modelos de assinatura — Claude Haiku 5.5 Preview.** O Claude Haiku 5.5 usa sua cota compartilhada de assinatura. A AIVAX pode remover modelos Preview sem aviso prévio. Consulte [Modelos de assinatura](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md#availability).
- **Inferência — Mais rotas Grand Anak.** Para modelos suportados, você pode selecionar rotas adicionais com preço por token usando `allowed_providers`. Consulte [Roteamento de provedores](https://docs.aivax.net/pt-br/docs/inference/routing/setup-routing.md).

## Sábado, 19 de dezembro de 2026

Alterações incompatíveis:

- **Modelos — Alias econômico do Google.** `@model-router/google:budget` agora seleciona o Gemini Helium em vez do Gemini 4 Hydrogen. Especifique `@google/gemini-4-hydrogen` para manter o modelo anterior e seus preços. Consulte [Modelos e nomes de gateway](https://docs.aivax.net/pt-br/docs/inference/ai-gateways/models-and-gateway-names.md).
- **Assinaturas — Datas de cobrança mensal.** Novas assinaturas pagas são cobradas por um mês completo e renovam um mês após a confirmação do pagamento. Se você já assina, verifique **Minha conta → Assinatura → Próxima renovação** em vez de presumir uma cobrança no primeiro dia do mês. Consulte [Renovação de assinatura](https://docs.aivax.net/pt-br/docs/pricing/product-pricing.md#renovação-de-assinatura).

Correções:

- **Chat Completions — Motivos finais de conclusão.** O `finish_reason` final reflete o motivo do provedor tanto em respostas em streaming quanto não em streaming, incluindo `length` e `content_filter` quando fornecidos; o fallback existente é usado quando nenhum motivo é fornecido. Consulte [Streaming](https://docs.aivax.net/pt-br/docs/inference/chat-completions/streaming.md).

Alterações:

- **Roteamento de modelos — Modelos abliterados.** Algumas ofertas agora usam uma tag de roteamento prefixada com `openproviders.` no catálogo de modelos. [Listas de provedores permitidos](https://docs.aivax.net/pt-br/docs/inference/routing/setup-routing.md) existentes ainda aceitam a tag anterior.
- **Modelos — Gemini Helium e Muse Glimmer 1.5.** Use `@google/gemini-helium` para entrada de texto, imagem, áudio, vídeo e arquivo com uma janela de contexto de 1M de tokens; use `@meta/muse-glimmer-1.5` para o modelo de pesos abertos de 30B com entrada de texto, imagem e vídeo e uma janela de contexto de 1M de tokens. Preços e disponibilidade atuais dos provedores são mostrados por rota; consulte [Modelos e nomes de gateway](https://docs.aivax.net/pt-br/docs/inference/ai-gateways/models-and-gateway-names.md).

## Sexta-feira, 18 de dezembro de 2026

Alterações incompatíveis:

- **AIVAX Partners — Comissões de assinatura.** Para pagamentos recém-confirmados, incluindo faturas anteriormente pendentes, o valor elegível por fatura é limitado a $10 para o Pro, $40 para o Max e $100 para o Ultimate. Coder Lite e Coder Plus permanecem sem limite. Use [o valor elegível](https://docs.aivax.net/pt-br/docs/partners/partners.md#subscription-commissions) (`commissionBaseUsd`) em vez do subtotal completo para calcular comissões.

Correções:

- **RAG — Atrasos de busca.** [Buscas semânticas](https://docs.aivax.net/pt-br/docs/rag/semantic-search.md) podem se recuperar automaticamente quando a geração de um embedding de consulta demora muito.
- **Chat Completions — Respostas interrompidas.** Solicitações para modelos de assinatura podem se recuperar automaticamente de algumas interrupções antes que você receba qualquer saída. Consulte [Respostas interrompidas](https://docs.aivax.net/pt-br/docs/inference/chat-completions/troubleshooting.md#interrupted-responses).
- **Modelos de assinatura — Cota mensal.** Quando uma solicitação usa um modelo mais de uma vez, sua [cota mensal](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md#pricing-and-limits) reflete o uso combinado. O saldo da sua conta não é afetado.

Alterações:

- **Cobrança — Preços de uso.** Nenhum acréscimo baseado em plano se aplica às cobranças de uso em nenhum plano. Taxas de processamento de pagamento, impostos, cobranças de assinatura e qualquer taxa de serviço de recarga aplicável continuam se aplicando; consulte [Preços de produtos](https://docs.aivax.net/pt-br/docs/pricing/product-pricing.md).
- **RAG — Resumos de resultados de busca.** Defina `includeSummary: true` em `POST /api/v2/query` para receber um [resumo da página](https://docs.aivax.net/pt-br/docs/rag/semantic-search.md#page-summaries) focado nos seus termos de busca em `data.summary`. Cada resumo gerado é cobrado separadamente.
- **Privacidade — Medição opcional de anúncios.** Se você aceitou anteriormente a análise, pode revisar as [configurações de cookies](https://aivax.net/#cookie-settings) atualizadas antes que o Pixel da OpenAI meça visitas, registros e novas assinaturas. Você pode recusar sem perder o acesso à AIVAX.
- **Cobrança — Recargas com criptomoeda.** Quando disponível, escolha **Crypto** em **Adicionar créditos** para adicionar $10,00 ou mais sem cobrar um cartão salvo. Para novas [recargas com cripto](https://docs.aivax.net/pt-br/docs/pricing/product-pricing.md#credit-top-ups), você paga as taxas de processamento e de rede da NOWPayments além da fatura da AIVAX.

## Quinta-feira, 17 de dezembro de 2026

Alterações incompatíveis:
- **Free — Limite horário de tokens de entrada.** Modelos integrados agora permitem 40 milhões de tokens de entrada por hora no Free e 100 milhões por hora no [Free Verificado](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#verified-accounts). Se você atingir o limite horário, aguarde as solicitações anteriores saírem da janela horária antes de tentar novamente.
- **Decisões — Alias mais recente do Jev.** `@typesafe/jev:latest` agora seleciona o Jev 1.16, que suporta entrada de imagem e perguntas de caixa delimitadora. Use `@typesafe/jev-1.14` para fixar a versão anterior. Consulte [Decisões semânticas](https://docs.aivax.net/pt-br/docs/data-processing/decisions.md).
- **Modelos de assinatura — Modelos Pareto distintos.** [Pareto Low](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md) seleciona primeiro, e o Pareto High deve usar um modelo diferente. Se apenas um modelo se qualificar, o High fica indisponível; tente novamente mais tarde ou use um ID de modelo de assinatura que suporte sua solicitação.
- **Decisões — Alias Gemini Decision.** `@google/gemini-decision:latest` agora seleciona o Gemini Decision 2. Use `@google/gemini-decision-1` para manter a versão anterior; consulte [Decisões semânticas](https://docs.aivax.net/pt-br/docs/data-processing/decisions.md).

Alterações:

- **Inferência — Limites mais altos de tokens de entrada.** Pro, Max e ambos os [planos de codificação](https://docs.aivax.net/pt-br/docs/pricing/coding-plans.md) suportam mais tokens de entrada por minuto em modelos integrados. Consulte [Planos e limites](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#account-limits).
- **Gateway de modelos — Labs e Provedores.** Navegue por modelos de texto por criador ou provedor de inferência, compare preços de entrada e saída por milhão de tokens, e abra [detalhes do modelo](https://docs.aivax.net/pt-br/docs/inference/ai-gateways/models-and-gateway-names.md) a partir de qualquer lista. O endpoint público Get Model Profiles fornece descrições, países de sede e links para sites e políticas oficiais quando disponíveis.
- **Modelos — Mistral 5 Nano e Flash.** O catálogo agora inclui ambos os modelos multimodais de raciocínio, ambos com entrada de imagem. Preços e disponibilidade atuais dos provedores são mostrados por rota; consulte [Modelos e nomes de gateway](https://docs.aivax.net/pt-br/docs/inference/ai-gateways/models-and-gateway-names.md).

## Quarta-feira, 16 de dezembro de 2026

Alterações incompatíveis:

- **Assinaturas — Renovações com falha.** Se um pagamento de renovação falhar, os modelos de assinatura param de aceitar solicitações imediatamente e as taxas normais se aplicam a OCR, embeddings RAG e reordenação Reflex durante o período de graça. [Pague a fatura de renovação ou mude de plano](https://docs.aivax.net/pt-br/docs/pricing/product-pricing.md#renovação-de-assinatura) para usar as cotas incluídas no seu plano.
- **Decisões — Aliases mais recentes selecionam modelos mais novos.** `@liquid/d:latest`, `@nace-ai/drex:latest`, `@perplexity/pplx-decider:latest` e `@perplexity/pplx-decider-flash:latest` agora selecionam seus respectivos modelos mais novos, com preços e capacidades diferentes. Fixe um nome de modelo canônico para manter uma versão específica; consulte [Decisões semânticas](https://docs.aivax.net/pt-br/docs/data-processing/decisions.md).
- **Modelos — Nome estável do Solar Mini 4.5.** Use `@upstage/solar-mini4.5` em vez de `@upstage/solar-mini4.5-preview`. O nome anterior permanece disponível até 15 de janeiro de 2027; consulte [Modelos e nomes de gateway](https://docs.aivax.net/pt-br/docs/inference/ai-gateways/models-and-gateway-names.md).
- **Decisões — Preço e obsolescência do Drex Max.** O preço de entrada de `@nace-ai/drex-max` aumenta de US$0,06 para US$0,12 por milhão de tokens, e o modelo está obsoleto. Revise os preços e migre para um modelo adequado; o Drex Max v2 suporta apenas texto e não é um substituto para entradas de imagem. Consulte [Decisões semânticas](https://docs.aivax.net/pt-br/docs/data-processing/decisions.md).
- **Modelos — Preço direto do GPT OSS.** Os preços diretos de rota por milhão de tokens de entrada/saída/entrada em cache aumentam de US$0,15/0,60/0,075 para US$0,33/0,71/0,17 para o GPT OSS 120B, e de US$0,075/0,30/0,037 para US$0,17/0,36/0,09 para o GPT OSS 20B. Revise sua rota e orçamento ou escolha outro modelo; consulte [Modelos e nomes de gateway](https://docs.aivax.net/pt-br/docs/inference/ai-gateways/models-and-gateway-names.md).
- **Reordenação — Limites de contexto do Voyage.** O limite de contexto do Voyage Rerank 3 e 3 Lite diminui de 32.768 para 32.000 tokens. Encurte entradas que excedam o novo limite; consulte [Reordenação](https://docs.aivax.net/pt-br/docs/rag/reranking.md).

Correções:

- **Conversas — Raciocínio separado.** A linha do tempo mostra o raciocínio armazenado em mensagens do assistente separadamente de respostas e chamadas de ferramentas. Consulte [Chat Completions](https://docs.aivax.net/pt-br/docs/inference/chat-completions/concepts.md).
- **Chat Completions — Contagens de tokens em streaming.** O bloco final inclui dados de uso disponíveis quando uma resposta termina com chamadas de ferramentas. Esses tokens contam para os limites aplicáveis da chave de API pública. Consulte [Chat Completions](https://docs.aivax.net/pt-br/docs/inference/chat-completions/concepts.md).
- **Modelos — Capacidades e metadados de ciclo de vida.** Capacidades de modelos, opções de esforço de raciocínio, datas de lançamento e rótulos de preview ou obsolescência corrigidos; consulte [Modelos e nomes de gateway](https://docs.aivax.net/pt-br/docs/inference/ai-gateways/models-and-gateway-names.md).
- **Reordenação — Informações do modelo.** Faixas de preço da rota Cohere e limites por documento do Jina agora são descritos corretamente; consulte [Reordenação](https://docs.aivax.net/pt-br/docs/rag/reranking.md).

Alterações:

- **Testes Agênticos — Perfil rápido opcional.** Escolha o perfil opcional `fast`, apenas texto, para avaliações; seu juiz retorna um resumo numérico conciso em `reasoning` enquanto preserva o contrato existente de pontuação e resultado. Consulte [Testes Agênticos](https://docs.aivax.net/pt-br/docs/inference/agentic-tests.md#evaluation-settings).
- **Cobrança — Crédito de boas-vindas por plano.** O [crédito único](https://docs.aivax.net/pt-br/docs/pricing/product-pricing.md#crédito-de-boas-vindas-da-assinatura) para sua primeira assinatura paga agora é de US$0,05 para o Coder Lite e US$0,50 para o Coder Plus. Ele permanece em US$1,00 para Pro, Max e Ultimate.
- **Assinaturas — Gráficos de uso diário.** Em **Uso e limites**, compare contagens diárias de tokens por modelo e acompanhe a porcentagem da sua [cota mensal](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#cota-mensal-de-modelo-de-assinatura) usada em cada dia do ciclo atual.
- **Conversas — Visualização em linha do tempo.** A linha do tempo substitui o modo Chat no inspetor de conversas e renderiza mensagens conforme você rola. Para buscar em todo o registro, use **Exportar como JSON**. Consulte [Chat Completions](https://docs.aivax.net/pt-br/docs/inference/chat-completions/concepts.md).
- **Modelos — Qwen 3.8 Flash Next.** Use `@qwen/qwen3.8-flash-next` para entradas de texto, imagem e vídeo em [Chat Completions](https://docs.aivax.net/pt-br/docs/inference/chat-completions/concepts.md).
- **Decisões — Avaliação de agentes e entradas multimodais.** Use `@langchain/raven-1` para avaliar execuções de agentes ou `@google/gemini-decision-2` para texto, imagens, áudio, vídeo e documentos. O Liquid d1.3 também aceita imagens; consulte [Decisões semânticas](https://docs.aivax.net/pt-br/docs/data-processing/decisions.md).
- **Decisões — Novos modelos e opções gratuitas.** Adicionados Liquid d1.3 e d1.3 Ultra, Nace Drex Max v2, Cloudflare Clef 2, Ant Digital LingDT Decision Fast 1.0, Baseten Groundhog 1, Microsoft Decision 1.1, Perplexity Decider v1.3 e Flash v1.3, e Baseten Mammoth 1. As opções Ant Digital e Perplexity têm preços base de token zero; um saldo na conta ainda é necessário. Consulte [Decisões semânticas](https://docs.aivax.net/pt-br/docs/data-processing/decisions.md).
- **Decisões — Mais opções de mídia.** Adicionado suporte documentado a imagem, áudio, vídeo ou documento a modelos selecionados. Consulte [Decisões semânticas](https://docs.aivax.net/pt-br/docs/data-processing/decisions.md).
- **Decisões — Extração e caixas delimitadoras.** Use modelos suportados para extrair valores estruturados ou localizar objetos em imagens, incluindo coordenadas normalizadas de caixa. Consulte [Decisões semânticas](https://docs.aivax.net/pt-br/docs/data-processing/decisions.md).
- **Reordenação — Amazon Rerank 1.0.** Use `@amazon/rerank-v1` para reordenação de texto com até 1.000 documentos por solicitação; consulte [Reordenação](https://docs.aivax.net/pt-br/docs/rag/reranking.md).

## Terça-feira, 15 de dezembro de 2026

Correções:

- **Inferência de texto — Cancelamento e primeira saída.** Chat Completions, Responses e Messages cancelam a geração pendente quando a AIVAX detecta uma desconexão do cliente. Keep-alives não estendem o [limite de 180 segundos para a primeira saída do modelo](https://docs.aivax.net/pt-br/docs/inference/chat-completions/streaming.md#pricing-and-limits).

## Segunda-feira, 14 de dezembro de 2026

Correções:

- **Modelos de assinatura — Vazão.** Estimativas de desempenho no [AIVAX Coder](https://coder.aivax.net/#models) refletem o desempenho recente dos modelos; cobrança e uso de cota não são afetados.

Alterações:

- **Console — Uso e limites na Conta.** Veja seu plano atual, saldo, armazenamento e uso da assinatura na aba Uso e limites da sua conta. A página de Uso anterior agora abre essa aba. Consulte [Planos e limites](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md).
- **AIVAX Coder — Histórico de modelos de 48 horas.** Expanda um modelo na [tabela de comparação](https://coder.aivax.net/#models) para comparar vazão, latência, verificações de disponibilidade com falha e economia para o plano selecionado nas últimas 48 horas. Os gráficos marcam [valores estimados](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md) com **≈**.
- **Chat Completions — Busca em coleções e Bash virtual.** Com uma chave de API privada, você pode [buscar coleções com `knowledge`](https://docs.aivax.net/pt-br/docs/inference/chat-completions/processing-pipeline.md#rag) e [ativar o Bash virtual com `sandboxing`](https://docs.aivax.net/pt-br/docs/tools/shell.md#enable-virtual-bash-for-one-request) para uma única solicitação, com ou sem um Gateway de IA. A busca em coleções requer permissão `RagRead`.
- **Modelos de assinatura — DeepSeek V4.1 Flash 1214.** Use `@aivax-subscription/deepseek-v4.1-flash-1214` com sua [cota de assinatura](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md). A versão 1017 permanece disponível sob seu ID existente.
- **Modelos — DeepSeek V4.1 Flash 1214.** `@model-router/deepseek:latest` e `@model-router/deepseek:budget` agora selecionam `@deepseek/deepseek-v4.1-flash-1214` para [conclusões de chat](https://docs.aivax.net/pt-br/docs/inference/chat-completions/concepts.md). Para manter a versão anterior e seus preços, especifique `@deepseek/deepseek-v4.1-flash-1017`.
- **Modelos — DeepSeek V4.1 Flash 1214 Abliterated.** O catálogo lista `@deepseek/deepseek-v4.1-flash-1214-abliterated` separadamente com a capacidade `Uncensored`. Verifique uma [rota de provedor](https://docs.aivax.net/pt-br/docs/inference/routing/special-providers.md) disponível antes de enviar solicitações.
- **RAG — Validação de importação por WebSocket.** [Importações JSONL](https://docs.aivax.net/pt-br/docs/rag/documents.md#batch-import) podem relatar erros de criação de documentos quando um bloco atinge 300 linhas não em branco ou quando você envia `END`, em vez de após cada mensagem. Use `progress.committed` para acompanhar as linhas salvas e aguarde `completed` antes de tratar a importação como bem-sucedida.

## Domingo, 13 de dezembro de 2026

Correções:

- **Contas — Confirmação de registro.** O console mostra as [instruções da chave de login](https://docs.aivax.net/pt-br/docs/authentication.md#console-sign-in) apenas após o serviço confirmar o registro.
- **Modelos — Selos de desconto.** O [catálogo do console](https://console.aivax.net/dashboard/models) e o seletor de modelos mostram o menor desconto disponível. O selo Relay compara o menor preço de saída do Relay com o preço base de saída do modelo.

Alterações:

- **Privacidade — Entrega de e-mails da conta.** Além da Brevo, a Despacho e a Resend podem processar seu endereço de e-mail e o conteúdo da mensagem para entregar links de login, e-mails de recuperação de conta e notificações. Consulte [Processadores de dados](https://docs.aivax.net/pt-br/docs/legal/third-party-processors.md).
- **Privacidade — Análise opcional.** Você pode aceitar, rejeitar ou alterar a análise para o site, a documentação e o registro no console em [Configurações de cookies](https://aivax.net/#cookie-settings). Consulte a [política de privacidade](https://docs.aivax.net/pt-br/docs/legal/privacy-policy.md).

## Sábado, 12 de dezembro de 2026

Correções:

- **Assinaturas — Crédito de upgrade.** Seja você ou seu parceiro a mudar seu plano, o preço do upgrade credita a parte não utilizada de cada pagamento de assinatura no mês atual, incluindo upgrades anteriores. Consulte [Preços de produtos](https://docs.aivax.net/pt-br/docs/pricing/product-pricing.md).
- **Cobrança — Confirmação de pagamento.** Recargas de créditos e faturas únicas pagas perto do vencimento do checkout ainda podem ser confirmadas se a notificação de pagamento estiver atrasada. O prazo do checkout permanece o mesmo. Consulte [Preços de produtos](https://docs.aivax.net/pt-br/docs/pricing/product-pricing.md).
- **Parceiros — Datas de relatórios.** Relatórios de portfólio e uso do cliente mostram o intervalo de datas selecionado desde o primeiro carregamento, com a semana passada selecionada por padrão. Consulte [Parceiros](https://docs.aivax.net/pt-br/docs/partners/partners.md).

Alterações:

- **Modelos — Nex N2.5 Mini está obsoleto.** Se suas solicitações ou gateways usam `@nex-agi/nex-n2.5-mini`, mude para um modelo ativo que suporte sua carga de trabalho.

## Sexta-feira, 11 de dezembro de 2026

Alterações incompatíveis:

- **Cobrança — Faturas não pagas no histórico da conta.** Seu histórico de faturas mostra faturas não pagas apenas nos primeiros três dias após a criação; faturas pagas permanecem visíveis. Se uma fatura não paga não estiver mais listada, entre em contato com o suporte antes de pagar ou tentar o pagamento novamente.

Correções:

- **Cobrança — Níveis de preço de tokens.** Para modelos com níveis de preço por tamanho de entrada, cada chamada de modelo com uso de tokens relatado é precificada pelo seu próprio tamanho de entrada, incluindo quando ferramentas acionam múltiplas chamadas em uma geração.

Alterações:

- **Modelos — GPT-6.3 Astra.** Use `@openai/gpt-6.3-astra` para entrada de texto, imagem e arquivo com uma janela de contexto de 1.050.000 tokens. O alias `@model-router/openai:frontier` agora seleciona o GPT-6.3 Astra; use `@openai/gpt-6.2-astra` para permanecer na versão anterior. Consulte [Modelos e nomes de gateway](https://docs.aivax.net/pt-br/docs/inference/ai-gateways/models-and-gateway-names.md).

- **Cobrança — Detalhes de pagamento e taxa de câmbio.** Novos links de checkout identificam pelo que você está pagando e mostram a taxa de câmbio USD-para-BRL usada na cobrança. Consulte [Impostos sobre pagamentos](https://docs.aivax.net/pt-br/docs/pricing/product-pricing.md#taxes-on-payments).

- **Modelos — Variantes abliteradas.** O catálogo lista as seguintes variantes com a capacidade `Uncensored`: `@z-ai/glm-5.3-abliterated`, `@z-ai/glm-5.3-flash-abliterated`, `@moonshotai/kimi-k3.1-pro-abliterated`, `@deepseek/deepseek-v4.1-flash-abliterated`, `@qwen/qwen4-45b-abliterated` e `@huihui/qwen3.8-27b-abliterated`. Verifique os provedores disponíveis de cada modelo antes de usar, e selecione [Roteamento especial](https://docs.aivax.net/pt-br/docs/inference/routing/special-providers.md) se ele listar apenas provedores especiais.

- **Processamento de dados — Modelos de tradução e refinamento de instruções.** [Tradução](https://docs.aivax.net/pt-br/docs/data-processing/translations.md) e [Refinamento de Instruções](https://docs.aivax.net/pt-br/docs/data-processing/instruction-refinement.md) usam um novo conjunto de modelos, então a redação e as sugestões podem diferir. Os formatos da API permanecem os mesmos, e as cobranças ainda dependem do modelo e dos tokens usados.

## Quinta-feira, 10 de dezembro de 2026

Alterações incompatíveis:

- **Modelos — Roteamento de assinatura Pareto.** A oferta por trás de cada alias pode mudar, então entradas e configurações suportadas podem mudar com ela; se sua integração exige uma capacidade específica, use um ID de modelo que a suporte em vez do alias. Ambos os aliases podem favorecer melhor valor para a mesma cota com base em tempos de resposta observados e qualidade do modelo. Consulte [Modelos de assinatura](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md).

- **Catálogo de modelos — Flag legado de gratuito e grupo de limite de taxa removidos.** O catálogo de modelos não inclui mais `flags.isFree` ou `rateLimitGroup`. Para identificar uma oferta gratuita, verifique o nível de preço aplicável de um provedor disponível para preços explícitos de entrada e saída zero e nenhum preço não zero de entrada em cache ou áudio.

Correções:

- **Inferência — Fallback de provedor para entrada rejeitada.** Quando um provedor integrado rejeita uma solicitação com `422`, a AIVAX pode tentar outro provedor elegível para aquela solicitação sem afetar o roteamento de outras solicitações. Consulte [Roteamento de provedores](https://docs.aivax.net/pt-br/docs/inference/routing/setup-routing.md).

Alterações:

- **Inferência — Ofertas gratuitas de modelos.** Rotas de provedores com preço zero permanecem listadas, e o console marca modelos com uma oferta gratuita. Solicitações roteadas para um nível com preço zero estão sujeitas a 10% do limite de taxa de solicitações usual.

- **Parceiros — Ofertas de provedores.** Provedores de inferência interessados em oferecer modelos podem entrar em contato com a AIVAX para uma revisão de integração. O [Guia de Provedores](https://docs.aivax.net/pt-br/docs/partners/providers.md) descreve como se candidatar e o que o catálogo deve conter; candidatar-se não ativa o roteamento.

- **Geração de imagens — Limites de referência específicos por modelo.** O catálogo de modelos relata `maxReferenceImages` para ajudar os clientes a permanecerem dentro do limite de imagens de referência suportado por cada modelo. Consulte [Limites de geração de imagens](https://docs.aivax.net/pt-br/docs/generations/images.md#pricing-and-limits).
- **Geração de imagens — Novos modelos.** Nano Banana 3, FLUX 3.1 Image, Stable Diffusion 3.5 Large, Stable Image Core e Lightning Image Turbo estão disponíveis para geração de imagens. Consulte [Geração de imagens](https://docs.aivax.net/pt-br/docs/generations/images.md).
- **Transcrição de áudio — Novos modelos.** Use MAI-Transcribe 2.5, Cohere Transcribe 2, Transcribe 2 Nano e Whisper Large V3 Turbo para transcrição de áudio. Consulte [Transcrição de áudio](https://docs.aivax.net/pt-br/docs/generations/audio-transcriptions.md).
- **Síntese de fala — Novos modelos.** Use AssemblyAI TTS 1.1, Qwen3 TTS 1.7B, Qwen Audio 3.1 TTS Plus, MAI Voice 2.1 e 2.1 Flash, Deepgram Flux TTS e Aura 2, e MiniMax Speech 2.8 HD e Turbo. Consulte [Síntese de fala](https://docs.aivax.net/pt-br/docs/generations/speech.md).

## Quarta-feira, 9 de dezembro de 2026

Alterações incompatíveis:

- **Modelos — Step 5 Preview removido dos modelos de assinatura.** `@aivax-subscription/step-5-preview` não está mais no catálogo de modelos de assinatura e solicitações que o nomeiam são rejeitadas. Use `@aivax-subscription/qwen4-max`, que compartilha a mesma cota mensal, ou outro modelo de assinatura; `@stepfun/step-5` permanece disponível como um modelo integrado regular cobrado do saldo da conta. Consulte [Modelos de assinatura](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md).

Correções:

- **Modelos — Limites de saída para modelos de assinatura.** O catálogo de modelos relata a janela total como 500.000 tokens de entrada mais o orçamento de saída do modelo. A saída é limitada a 262.144 tokens por geração, ou ao limite de saída menor do modelo. Consulte [Modelos de assinatura](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md).

Alterações:

- **Console — Status de verificação da conta.** Verifique se sua conta está verificada em **Minha conta → Informações da conta → Verificação da conta**. Consulte [Contas verificadas](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#verified-accounts) para elegibilidade.

- **Parceiros — Contas de clientes gerenciadas.** Parceiros autorizados podem revisar o status da conta do cliente, gerenciar planos, revisar relatórios e faturas, e ganhar comissões em assinaturas pagas elegíveis enquanto os clientes mantêm a propriedade. Compras ou alterações de plano pago iniciadas pelo parceiro podem cobrar o método de pagamento salvo do cliente; consulte [Parceiros](https://docs.aivax.net/pt-br/docs/partners/partners.md).
- **Legal — Termos de Uso e Política de Privacidade atualizados (Revisão 1.6).** Adicionadas cláusulas cobrindo AIVAX Partners, contas de clientes gerenciadas, gerenciamento de assinaturas e desvinculação. Consulte [Termos de Uso](https://docs.aivax.net/pt-br/docs/legal/terms-of-service.md) e [Política de Privacidade](https://docs.aivax.net/pt-br/docs/legal/privacy-policy.md).
- **Modelos — Qwen 4 Max em modelos de assinatura.** Use `@aivax-subscription/qwen4-max` para executar o Qwen 4 Max na cota mensal de modelos de assinatura do plano em vez do saldo da conta. Ele compartilha a cota com os outros modelos de assinatura; consulte [Modelos de assinatura](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md).
- **Cobrança — Mínimo de recarga de créditos.** O mínimo agora é o equivalente em USD a R$5,00 antes de taxas e impostos, em vez de um valor fixo de US$3,00. O painel mostra o mínimo atual; consulte [Recargas de créditos](https://docs.aivax.net/pt-br/docs/pricing/product-pricing.md#credit-top-ups).
- **Inferência — Mais opções de roteamento.** A página de Modelos mostra rotas disponíveis e preços por token para modelos suportados. Algumas rotas Gemini cobram por tokens de entrada, incluindo entrada em cache, sem cobrança por tokens de saída; consulte [Provedores especiais](https://docs.aivax.net/pt-br/docs/inference/routing/special-providers.md) para saber como selecionar uma rota.

## Domingo, 6 de dezembro de 2026

Alterações incompatíveis:

- **Decisões — Julia-1 removido.** `@supersonic-labs/julia-1` e seu alias `@supersonic-labs/julia:latest` não estão mais no catálogo de decisões semânticas, e solicitações que os nomeiam são rejeitadas. Selecione outro modelo de `GET /api/v1/information/decisions-models.json`, ou envie `@aivax/auto-lite` para seleção automática; consulte [Decisões semânticas](https://docs.aivax.net/pt-br/docs/data-processing/decisions.md).
- **Planos — Cota diária de decisões semânticas removida.** Decisões semânticas agora são cobradas nas taxas normais por token de entrada em todos os planos, e nenhum modelo de decisão relata `subscriptionUsage: true`. As cotas diárias para embeddings RAG, reordenação Reflex e extração Fetch e OCR permanecem inalteradas; consulte [Cotas diárias incluídas na assinatura](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#included-daily-subscription-allowances).

Alterações:

- **Modelos — Qwen4 35B A3B.** Use `@qwen/qwen4-35b-a3b` para raciocínio multimodal com entrada de texto, imagem e vídeo e uma janela de contexto de 1M de tokens; consulte [Modelos e nomes de gateway](https://docs.aivax.net/pt-br/docs/inference/ai-gateways/models-and-gateway-names.md).

## Sábado, 5 de dezembro de 2026

Alterações:

- **Modelos — MiniMax M4.** Use `@minimax/m4` para raciocínio multimodal com entrada de texto, imagem e vídeo, ou escolha `@aivax-subscription/minimax-m4` para usar a cota de assinatura; consulte [Modelos e nomes de gateway](https://docs.aivax.net/pt-br/docs/inference/ai-gateways/models-and-gateway-names.md) e [Modelos de assinatura](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md).

## Sexta-feira, 4 de dezembro de 2026

Alterações incompatíveis:

- **Modelos — Roteador mais recente do MiniMax atualizado.** `@model-router/minimax:latest` agora seleciona o MiniMax M4 em vez do MiniMax M3.1 Flash, com preços e comportamento de modelo diferentes. Use `@minimax/m3.1-flash` para manter o modelo anterior; consulte [Modelos e nomes de gateway](https://docs.aivax.net/pt-br/docs/inference/ai-gateways/models-and-gateway-names.md).

Correções:

- **Inferência — Failover para entradas de arquivo.** A AIVAX pode rotear uma solicitação para outro provedor elegível quando o primeiro não pode aceitar sua entrada de arquivo. Se nenhum puder aceitá-la, o erro identifica a entrada não suportada quando esse motivo é conhecido; consulte [Roteamento de provedores](https://docs.aivax.net/pt-br/docs/inference/routing/setup-routing.md).

Alterações:

- **Conta — Uso por chave de API.** Em **Minha conta → Chaves de API**, copie o ID de cada chave e veja o uso cobrado atribuído a ela nas últimas 24 horas e no mês civil atual; cobranças não atribuídas à chave não são incluídas. Consulte [Gerenciar chaves](https://docs.aivax.net/pt-br/docs/authentication.md#manage-keys).
- **Planos — Armazenamento do plano Coder.** Coder Lite e Coder Plus têm cotas de armazenamento separadas em vez de usar a cota do plano Free; uploads além dessas cotas permanecem aceitos e não são cobrados separadamente. Consulte [Planos de codificação](https://docs.aivax.net/pt-br/docs/pricing/coding-plans.md).
- **RAG — Limites de documentos por plano.** O Pro permite 100× o limite de documentos por conta do Free e 50× o limite por coleção do Free; Max e Ultimate não têm limite por conta e permitem 250× e 500× o limite por coleção do Free. Criar um documento após atingir um limite retorna `400 Bad Request`; exclua documentos ou faça upgrade para continuar. Consulte [Planos e limites](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#rag-and-collections).

## Quinta-feira, 3 de dezembro de 2026

Alterações:
- **OAuth — Escolha qual conta autorizar.** Use **Trocar de conta** na tela de consentimento para escolher uma conta salva ou fazer login com uma conta diferente. Após fazer login, você retorna à mesma solicitação de autorização; consulte [OAuth](https://docs.aivax.net/pt-br/docs/oauth.md).

## Quarta-feira, 2 de dezembro de 2026

Alterações incompatíveis:

- **Clientes de chat — URLs anteriores de webhook de mensagens param de funcionar.** Desde 1º de dezembro, URLs de webhook sem a chave de integração são rejeitadas para Telegram, Z-API, Evolution API e Kapso. Copie a URL atual das configurações de integração e atualize-a no provedor, ou use **Atualizar hooks** para o Telegram; consulte [URLs de webhook](https://docs.aivax.net/pt-br/docs/inference/chat-clients/integrations.md#webhook-urls).
- **Decisões — O catálogo de modelos inclui roteadores automáticos por padrão.** `@aivax/auto` e `@aivax/auto-lite` relatam preços de token `null` porque o modelo selecionado determina o preço. Se seu cliente exige preços numéricos, use `?includeRouters=false`; consulte [Decisões semânticas](https://docs.aivax.net/pt-br/docs/data-processing/decisions.md#discover-models-programmatically).

Correções:

- **Batch — Itens de fluxo de trabalho rejeitados.** Itens rejeitados devido à sua entrada terminam com um erro de execução sem pausar o fluxo de trabalho. Consulte [Fluxos de trabalho em lote](https://docs.aivax.net/pt-br/docs/inference/batch/workflows.md).
