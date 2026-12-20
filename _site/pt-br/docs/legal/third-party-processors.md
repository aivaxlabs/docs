Source: https://docs.aivax.net/pt-br/docs/legal/third-party-processors.html

# Processadores de Dados

A AIVAX utiliza serviços de terceiros para operações específicas, como infraestrutura, armazenamento de objetos, entrega de e-mail, processamento de pagamentos e pesquisa na web. Os provedores envolvidos em uma solicitação dependem do modelo, gateway, ferramenta e integração selecionados.

Esta página é um inventário técnico, não um aconselhamento jurídico. As políticas dos provedores podem mudar, e os Gerentes de Conta devem revisar os termos do provedor aplicáveis aos modelos e ferramentas selecionados antes de enviar dados pessoais, confidenciais, regulamentados ou sensíveis.

A coluna de lei de proteção de dados resume os principais marcos identificados na política de privacidade atual ou no adendo de processamento de dados de cada provedor. A aplicabilidade pode variar conforme a entidade contratante, a localização do titular dos dados e a região de processamento.

## Operações, Serviços e Infraestrutura

| Provedor | Usado para | Lei de proteção de dados |
| --- | --- | --- |
| [OpenAI Pixel](https://openai.com/) | Atribuição opcional de anúncios para visitas, registros e novas assinaturas com consentimento | [Política de privacidade da OpenAI](https://openai.com/policies/privacy-policy/) |
| [Google Analytics](https://marketingplatform.google.com/about/analytics/) | Análise opcional de sites e documentação, atribuição de campanhas e medição de inscrições com consentimento | [Política de privacidade do Google](https://policies.google.com/privacy) |
| [Cloudflare](https://www.cloudflare.com/) | Proxy reverso e segurança, quando implantado | [GDPR da UE/Reino Unido, FADP suíça e CCPA/CPRA](https://www.cloudflare.com/cloudflare-customer-dpa/) |
| [Hetzner](https://www.hetzner.com/) | Infraestrutura de computação e hospedagem | [GDPR e BDSG](https://docs.hetzner.com/general/company-and-policy/data-protection-at-hetzner/) |
| [netcup](https://www.netcup.com/) | Infraestrutura de computação e hospedagem | [GDPR e BDSG](https://www.netcup.com/en/contact/data-privacy) |
| [Backblaze](https://www.backblaze.com/) | Armazenamento de objetos e arquivos para mídia gerada, mídia enviada, documentos gerados, arquivos expostos e artefatos de erro | [GDPR da UE/Reino Unido e CCPA/CPRA](https://www.backblaze.com/company/privacy) |
| [Brevo](https://www.brevo.com/) | E-mail transacional e notificações | [GDPR, Lei Francesa de Proteção de Dados, CCPA/CPRA, PIPEDA e LGPD](https://www.brevo.com/legal/privacypolicy/) |
| [Despacho](https://despacho.dev.br/) | E-mail transacional e notificações | [LGPD](https://despacho.dev.br/privacidade) |
| [Resend](https://resend.com/) | E-mail transacional e notificações | [Política de privacidade](https://resend.com/legal/privacy-policy) |
| [NOWPayments](https://nowpayments.io/) | Checkout hospedado e confirmação de pagamento para recargas de crédito em criptomoeda | [Política de privacidade](https://nowpayments.io/privacy-policy) |
| [Mixtic](https://mixtic.com.br/) | Links de pagamento, métodos de pagamento salvos, cobranças de crédito e assinatura e confirmação de pagamento | [LGPD (Lei Brasileira nº 13.709/2018)](https://mixtic.com.br/privacidade) |
| [Twitter/X](https://developer.x.com/) | Ferramentas integradas de pesquisa e leitura de postagens no X/Twitter | [GDPR da UE/Reino Unido, FADP suíça, CCPA e LGPD](https://x.com/en/privacy) |
| [Linkup](https://www.linkup.so/) | Pesquisa na web para enriquecimento de contexto | [GDPR, Lei Francesa de Proteção de Dados, Diretiva ePrivacy e CCPA/CPRA](https://www.linkup.so/privacy-policy) |
| [Jina AI](https://jina.ai/) | Pesquisa na web para enriquecimento de contexto | [GDPR e BDSG](https://jina.ai/legal/) |
| [Tavily](https://www.tavily.com/) | Pesquisa na web para enriquecimento de contexto | [GDPR, Lei de Proteção de Dados do Reino Unido de 2018 e leis de privacidade estaduais dos EUA aplicáveis](https://www.tavily.com/privacy) |

## Políticas de Coleta

As tabelas abaixo descrevem o que a própria AIVAX retém para cada serviço e se um provedor terceiro recebe o conteúdo. Cada serviço é classificado em um de três níveis:

| Nível | Significado |
| --- | --- |
| 🟢 **ZDR** | Retenção zero de dados. A AIVAX não armazena a entrada ou saída da solicitação após a resposta ser retornada, e o serviço não a envia a um provedor terceiro. |
| 🟡 **Parcial** | A AIVAX não armazena o conteúdo, mas mantém registros, logs ou metadados sobre a operação por um período indefinido, ou envia o conteúdo a um provedor terceiro que pode coletá-lo ou retê-lo. |
| 🔴 **Total** | A AIVAX armazena o próprio conteúdo, que pode incluir dados pessoais ou sensíveis, por um período indefinido. |

Quando uma configuração altera o nível, a coluna Política de Coleta lista cada condição e seu nível. Todo serviço também produz os registros de uso, faturamento e técnicos descritos na [Política de Privacidade](https://docs.aivax.net/pt-br/docs/legal/privacy-policy.md), e recursos de conta armazenados podem ser incluídos em backups. Provedores terceiros que recebem dados para uma solicitação aplicam suas próprias regras de retenção, portanto um serviço que envia conteúdo a um deles é classificado como Parcial mesmo quando a AIVAX não armazena nada. As classificações de tratamento de dados mostradas nesta página para terceiros, incluindo "retenção zero de dados" e não usar prompts para treinamento, reproduzem o que cada provedor ou agregador declara. A AIVAX não audita, verifica ou garante essas declarações. Cada terceiro trata os dados sob seus próprios termos e práticas de segurança e, na máxima medida permitida por lei, a AIVAX não é responsável pelo descumprimento deles ou por incidentes de segurança nos sistemas de um terceiro. Utilitários MCP seguem a política do serviço que chamam.

## RAG e Coleções

| Descrição | Política de Coleta | Detalhes |
| --- | --- | --- |
| [Coleções e documentos](https://docs.aivax.net/pt-br/docs/rag/collections.md) | 🔴 Total | O texto do documento, embeddings e metadados são armazenados até você excluir o documento ou a coleção. |
| [Pesquisa semântica](https://docs.aivax.net/pt-br/docs/rag/semantic-search.md) | **Registro de RAG ativado:** 🔴 Total<br>**Registro de RAG desativado:** 🟡 Parcial | O **registro de RAG** nas configurações da conta registra termos de consulta, documentos retornados, pontuações, tempo de processamento e custo na aba [Transações](https://docs.aivax.net/pt-br/docs/rag/observability.md) da coleção. Ele é desativado por padrão para novas contas. |
| [Reflex e rerankers](https://docs.aivax.net/pt-br/docs/rag/reranking.md) | **Compartilhamento de Dados desativado:** 🟡 Parcial<br>**Compartilhamento de Dados ativado:** 🔴 Total | A AIVAX não armazena documentos candidatos; o Reflex usa um cache temporário em memória. Dependendo do reranker selecionado, a consulta e os documentos candidatos são enviados a um provedor terceiro. Com o [Compartilhamento de Dados](https://docs.aivax.net/pt-br/docs/pricing/data-sharing.md) ativado, a consulta anonimizada, os documentos e os resultados de classificação são mantidos para desenvolvimento de modelos. O Compartilhamento de Dados é desativado por padrão e também abrange os resultados anonimizados de pesquisas semânticas. |
| [Memórias do usuário](https://docs.aivax.net/pt-br/docs/tools/builtin-tools.md#memory) | 🔴 Total | Memórias salvas pela ferramenta integrada de Memória são armazenadas na coleção `@memories` até serem excluídas ou expirarem. |

## Inferência

Para modelos de texto integrados, a AIVAX envia o conteúdo da solicitação sem adicionar o nome ou endereço de e-mail do seu perfil de conta. Os provedores podem vincular solicitações usando um identificador de conta pseudonimizado. O próprio conteúdo pode identificá-lo ou identificar seus usuários. Com BYOK, o provedor também pode vincular solicitações à conta proprietária da chave. Consulte [o que os provedores de modelo recebem](https://docs.aivax.net/pt-br/docs/inference/providers.md#what-model-providers-receive).

| Descrição | Política de Coleta | Detalhes |
| --- | --- | --- |
| [Conclusões de chat e Gateways de IA](https://docs.aivax.net/pt-br/docs/inference/chat-completions/concepts.md#response-and-conversation-records) | **Registro de conversas ativado:** 🔴 Total<br>**Registro de conversas desativado:** 🟡 Parcial | O **registro de Conversas** nas configurações da conta armazena mensagens, chamadas de ferramenta, metadados, uso e erros como conversas. Ele é desativado por padrão para novas contas. Defina `allow_logging: false` para excluir uma única solicitação. Ative [Somente provedores com retenção zero de dados](https://docs.aivax.net/pt-br/docs/inference/routing/zdr.md) para restringir modelos de texto integrados a provedores com termos de retenção zero de dados. Etapas auxiliares (moderação de conteúdo, roteamento por complexidade, reescrita de consulta RAG, o resumo lido em voz alta por clientes de chat, a reescrita de texto com instruções de voz para geração de fala e o Media Injector) sempre são executadas em provedores com retenção zero de dados, mesmo quando a opção está desativada. |
| Configuração de [AI Gateway](https://docs.aivax.net/pt-br/docs/inference/ai-gateways/concepts.md) e [skill](https://docs.aivax.net/pt-br/docs/inference/skills.md) | 🔴 Total | Instruções, skills, ferramentas e configurações de integração são armazenadas até serem excluídas. |
| Pré-processamento multimodal | 🔴 Total | Quando anexos são convertidos em texto por meio de descrição, OCR ou transcrição durante a inferência, o texto resultante é armazenado em cache por conta para evitar o reprocessamento do mesmo conteúdo. Os arquivos originais não são armazenados. |
| Diagnósticos de erro do provedor | 🔴 Total | Quando um provedor de modelo retorna um erro, a solicitação enviada ao provedor e sua resposta podem ser armazenadas para diagnóstico, independentemente do registro de conversas. |
| [Clientes de Chat](https://docs.aivax.net/pt-br/docs/inference/chat-clients/overview.md) | 🔴 Total | Sessões armazenam histórico de mensagens, contexto extra e metadados até a sessão expirar. Mídia enviada como URLs de dados é carregada para armazenamento de objetos e referenciada por uma URL pública. O áudio gerado é armazenado em cache quando a síntese de áudio está ativada. A inferência também segue a condição de registro de conversas. |
| [Modelos de assinatura](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md) | **Registro de conversas ativado:** 🔴 Total<br>**Registro de conversas desativado:** 🟡 Parcial | Os registros da AIVAX seguem a configuração de **Registro de Conversas** da conta. Modelos de assinatura não têm retenção zero de dados: seus fornecedores coletam prompts e os mantêm por um período indefinido para moderação e controle interno. De acordo com seus termos publicados, os fornecedores não usam prompts para treinamento. Solicitações a esses modelos falham quando **Somente provedores com retenção zero de dados** está ativado. |
| [Voz e Realtime](https://docs.aivax.net/pt-br/docs/inference/voice-session.md) | **Registro de conversas ativado:** 🔴 Total<br>**Registro de conversas desativado:** 🟡 Parcial | Segue a configuração de **Registro de Conversas** da conta. Não pode ser desativado por sessão. |
| [Processamento em lote](https://docs.aivax.net/pt-br/docs/inference/batch/workflows.md) | 🔴 Total | Fluxos de trabalho, trabalhos e entradas e saídas de itens são armazenados até você excluí-los ou limpar os itens do trabalho. |
| [Gerações assíncronas](https://docs.aivax.net/pt-br/docs/inference/batch/async-generations.md#retention) | 🔴 Total | Solicitações enfileiradas e suas respostas são armazenadas até você excluí-las ou expirarem: 15 dias após a criação para itens que nunca foram executados, 1 hora após o cancelamento e 90 dias após a conclusão. |
| [Testes Agênticos](https://docs.aivax.net/pt-br/docs/inference/agentic-tests.md) | 🔴 Total | Definições de teste, execuções, conversas simuladas e resultados do juiz são armazenados. |
| [Sandbox de shell](https://docs.aivax.net/pt-br/docs/tools/shell.md#data-persistence) | **Persistência desativada:** 🟢 ZDR<br>**Persistência ativada:** 🔴 Total | Com `allowDataPersistence` ativado e um ID externo de usuário, os arquivos persistem em um espaço de trabalho por usuário até serem excluídos. Caso contrário, o sistema de arquivos em memória é descartado após a iteração de inferência. A persistência é desativada por padrão. |
| [Funções de protocolo](https://docs.aivax.net/pt-br/docs/tools/protocol-functions.md) | 🟡 Parcial | Chamadas de função são enviadas ao seu callback e não são armazenadas além do registro de conversas. Falhas de callback e suas mensagens de erro são registradas nos logs da conta. |

## Base Web

| Descrição | Política de Coleta | Detalhes |
| --- | --- | --- |
| [Pesquisa na Web](https://docs.aivax.net/pt-br/docs/web-foundation/web-search.md) | 🟡 Parcial | A AIVAX não armazena consultas ou resultados. As consultas são enviadas aos provedores de pesquisa na web listados acima. |
| [Fetch e OCR](https://docs.aivax.net/pt-br/docs/web-foundation/fetch-and-ocr.md) | 🟡 Parcial | A AIVAX não armazena páginas obtidas, arquivos, texto extraído ou saída JSON. O OCR de páginas e imagens digitalizadas e a conversão opcional para JSON são processados por provedores de modelo. |
| [Pesquisa de postagens no X](https://docs.aivax.net/pt-br/docs/tools/builtin-tools.md#x-posts-search) | 🟡 Parcial | A AIVAX não armazena consultas ou postagens. As consultas são enviadas ao X. |

## Geração de Mídia

| Descrição | Política de Coleta | Detalhes |
| --- | --- | --- |
| [Geração de imagens](https://docs.aivax.net/pt-br/docs/generations/images.md) | 🔴 Total | Imagens geradas são carregadas para armazenamento de objetos e servidas a partir de uma URL pública. Qualquer pessoa com a URL pode abrir a imagem. Prompts e imagens de referência são enviados ao provedor do modelo de imagem. |
| Geração de [documentos](https://docs.aivax.net/pt-br/docs/tools/builtin-tools.md#document-generation) e [páginas web](https://docs.aivax.net/pt-br/docs/tools/builtin-tools.md#web-page-generation) | 🔴 Total | Arquivos criados por essas ferramentas integradas são hospedados nos servidores da AIVAX e servidos a partir de uma URL pública. |
| [Texto para fala](https://docs.aivax.net/pt-br/docs/generations/speech.md) | **API:** 🟡 Parcial<br>**[MCP de geração de mídia](https://docs.aivax.net/pt-br/docs/mcp-utilities/media-generation-mcp.md):** 🔴 Total | O texto é enviado ao provedor do modelo de fala. A API retorna áudio na resposta sem armazená-lo. A ferramenta de fala do MCP carrega o MP3 para armazenamento de objetos e retorna uma URL pública. |
| [Fala para texto](https://docs.aivax.net/pt-br/docs/generations/audio-transcriptions.md) | 🟡 Parcial | A AIVAX não armazena áudio ou transcrições. O áudio é enviado ao provedor do modelo de transcrição. |

## Processamento de Dados

| Descrição | Política de Coleta | Detalhes |
| --- | --- | --- |
| [Descrições de Mídia](https://docs.aivax.net/pt-br/docs/data-processing/media-descriptions.md) | 🟡 Parcial | Mídia enviada e descrições geradas não são armazenadas por este endpoint. A mídia é enviada a um provedor de modelo para descrição, OCR ou transcrição. Anexos convertidos durante a inferência seguem a política de pré-processamento multimodal. |
| [Classificação de Texto](https://docs.aivax.net/pt-br/docs/data-processing/classification.md) | 🟡 Parcial | A AIVAX não armazena o texto. Ele é enviado a um provedor de modelo de embedding, e os embeddings usam um cache temporário em memória. |
| [Decisões Semânticas](https://docs.aivax.net/pt-br/docs/data-processing/decisions.md) | 🟡 Parcial | A AIVAX não armazena entradas ou resultados. Dependendo do modelo de decisão selecionado, as entradas são enviadas a um provedor terceiro. |
| [Segmentação de Texto](https://docs.aivax.net/pt-br/docs/data-processing/text-segmentation.md) | 🟡 Parcial | A AIVAX não armazena texto de origem ou segmentos. O texto é enviado a um provedor de modelo de embedding, e a sanitização é processada por um provedor de modelo de linguagem. |

## Utilitários de Conta

| Descrição | Política de Coleta | Detalhes |
| --- | --- | --- |
| Conta e chaves de API | 🟡 Parcial | Dados da conta, configurações e metadados de chaves de API são mantidos enquanto a conta estiver ativa. |
| Faturamento e pagamentos | 🟡 Parcial | Faturas, créditos, recibos e registros de pagamento são mantidos de acordo com requisitos legais, contábeis e contratuais. A Mixtic processa pagamentos com cartão e Pix. A NOWPayments processa recargas em criptomoeda. |
| Registros de uso e técnicos | 🟡 Parcial | Registros de uso com modelo, quantidade, custo e recursos vinculados, e logs de inferência e acesso com metadados como endereços IP e strings de user-agent. |
| Logs da conta | 🟡 Parcial | Avisos e erros operacionais exibidos nos logs da conta. |
| Notificações | 🟡 Parcial | Notificações da conta são armazenadas para o painel. A Brevo, a Despacho ou a Resend podem processar seu endereço de e-mail e o conteúdo da mensagem para entregar e-mails e notificações da conta. |

## Notas sobre Tratamento de Dados

Por padrão, a AIVAX não usa Conteúdo de Entrada do Gerente de Conta, Conteúdo Gerado ou Conversas para treinar modelos proprietários da AIVAX. Registros anonimizados elegíveis de RAG e reranking são usados para desenvolvimento de modelos somente quando um Gerente de Conta autorizado ativa o programa opcional descrito em [Compartilhamento de Dados](https://docs.aivax.net/pt-br/docs/pricing/data-sharing.md). A indexação e o armazenamento de documentos estão excluídos.

Provedores terceiros podem ter suas próprias regras de processamento, retenção, monitoramento de abuso e melhoria de modelos. O modelo, provedor, ferramenta ou integração selecionado determina qual terceiro recebe dados para uma solicitação específica.

Evite enviar informações sensíveis, confidenciais, regulamentadas ou pessoais a um provedor, a menos que você tenha revisado os termos atuais desse provedor e tenha uma base legal apropriada para o processamento.
