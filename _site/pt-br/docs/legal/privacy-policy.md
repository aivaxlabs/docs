Source: https://docs.aivax.net/pt-br/docs/legal/privacy-policy.html

# Política de Privacidade

Revisão: 1.10
Data de vigência: Após a publicação da revisão 1.10
Atualização anterior: 18 de dezembro de 2026
Última atualização: 20 de dezembro de 2026

---

Bem-vindo à AIVAX. Esta Política de Privacidade descreve como a AIVAX coleta, utiliza, armazena, compartilha e protege informações em seus serviços de inferência de IA. Ela foi elaborada para transparência e clareza técnica, e não constitui aconselhamento jurídico. Os Gerentes de Conta devem revisá-la com seu próprio departamento jurídico quando necessário.

Ao utilizar os serviços da AIVAX, o Gerente de Conta reconhece e concorda com os termos desta política.

### 1. Definições

- **AIVAX:** Empresa que fornece a plataforma e os serviços de orquestração de modelos de IA.
- **Gerente de Conta da AIVAX ("Gerente de Conta"):** Pessoa física ou jurídica que cria e administra a conta e integra a API.
- **Usuário Final:** Indivíduo que interage com a aplicação do Gerente de Conta que consome a API da AIVAX.
- **Dados da Conta:** Dados de registro e administrativos, como nome, e-mail, empresa, função, identificadores internos, preferências e configurações de chave de API.
- **Dados de Cobrança:** Dados necessários para faturas, recibos, saldo da conta, créditos, eventos de pagamento e processamento de pagamentos por meio de processadores terceirizados.
- **Dados de Inferência:** Entradas enviadas aos modelos e saídas resultantes. Nos Termos de Uso, isso corresponde ao Conteúdo de Entrada e ao Conteúdo Gerado.
- **Dados Semânticos de Treinamento:** Conteúdo elegível de RAG e reranking anonimizado coletado após o Gerente de Conta ativar a coleta de dados semânticos, conforme descrito em [Compartilhamento de Dados](https://docs.aivax.net/pt-br/docs/pricing/data-sharing.md). A indexação e o armazenamento de documentos estão excluídos.
- **Conversas:** Sequências armazenadas de interações de inferência, incluindo mensagens, metadados, nome do modelo, objeto de uso, ferramentas, recursos e informações de erro quando o registro de conversas estiver ativado.
- **Metadados Técnicos:** Logs de inferência e de acesso, endereços IP ou informações de encaminhamento, strings de user-agent, carimbos de data/hora, latência, identificadores de sessão, uso de tokens, códigos de resposta, identificadores de solicitação e sinais de segurança ou abuso.
- **Operador:** A AIVAX quando processa dados de acordo com as instruções do Gerente de Conta.
- **Controlador:** A AIVAX quando define finalidades para dados de conta, cobrança, segurança e conformidade.
- **Suboperador:** Terceiro contratado ou configurado pela AIVAX para apoiar o processamento, como infraestrutura, e-mail, cobrança, provedores de modelos, provedores de busca ou armazenamento de objetos.

---

### 2. Papéis de Processamento

| Tipo de Dado | Papel da AIVAX | Papel do Gerente de Conta |
| --- | --- | --- |
| Dados da Conta | Controlador | Titular dos dados ou controlador de sua própria relação interna |
| Dados de Cobrança | Controlador para fins legais, contratuais e operacionais de cobrança | Fornece e verifica |
| Dados de Inferência / Conversas | Operador para processamento direcionado pelo cliente; Controlador para segurança, prevenção de abuso e logs operacionais quando aplicável | Controlador do conteúdo e da finalidade |
| Dados Semânticos de Treinamento | Controlador para desenvolvimento de modelos e sistemas semânticos com base no consentimento do Gerente de Conta | Controlador do conteúdo de origem e responsável pela base legal e pelos avisos necessários aos usuários finais |
| Metadados Técnicos | Controlador para segurança, confiabilidade, prevenção de abuso e operações da plataforma; Operador quando gerados como parte da execução do serviço | Controlador do contexto de origem da aplicação |

Ao atuar como Operador, a AIVAX segue as instruções do Gerente de Conta expressas por meio de chamadas de API, configurações do painel, seleção de modelo e integrações configuradas.

Para consistência contratual, os Dados de Inferência nesta política correspondem ao Conteúdo de Entrada e ao Conteúdo Gerado nos Termos de Uso.

---

### 3. Categorias de Dados Coletados

1. **Fornecidos diretamente pelo Gerente de Conta:** Dados da Conta, preferências, configurações da conta, informações da organização, chaves de API geradas e credenciais armazenadas como hashes ou tokens quando aplicável.
2. **Gerados pelo uso:** Metadados técnicos, registros de uso, contagens de tokens, latência, uso de modelos, recursos de solicitação, informações de erro e eventos de cobrança.
3. **Dados de Inferência e Conversas:** Texto e outro conteúdo enviados aos modelos e saídas dos modelos são processados para executar solicitações. O conteúdo das conversas e o histórico de mensagens são coletados e registrados somente quando o Gerente de Conta ativa o recurso de observabilidade ("Conversas") para a solicitação ou globalmente para a conta, conforme descrito na Seção 5.
4. **Dados Semânticos de Treinamento:** Termos de consulta de RAG anonimizados, conteúdos e pontuações de relevância de documentos retornados por uma busca, reranker selecionado, consultas de reranking, documentos enviados e resultados de classificação coletados enquanto a coleta de dados semânticos estiver ativada. A indexação e o armazenamento de documentos não são coletados. Esses registros anonimizados excluem identificadores de conta, chave de API, solicitação, coleta e documento, nomes de documentos, dados de cobrança e carimbos de data/hora de coleta.
5. **Suporte e Comunicação:** Mensagens de tickets, e-mails enviados ao suporte ou aos canais de contato e comunicações operacionais.
6. **Cobrança:** Dados fiscais, de pagamento, de fatura, de crédito, de saldo da conta, de intenção de pagamento e de webhook de pagamento.
7. **Dados Agregados ou Anonimizados:** Métricas derivadas que não identificam o Gerente de Conta ou os usuários finais.

A AIVAX não exige categorias especiais de dados pessoais sensíveis. Se o Gerente de Conta enviar dados pessoais sensíveis nos Dados de Inferência, o Gerente de Conta é responsável por ter a base legal apropriada e os avisos necessários.

---

### 4. Finalidades, Bases Legais e Retenção

| Categoria | Finalidade Principal | Base Legal (LGPD) | Retenção ou Limite Técnico |
| --- | --- | --- | --- |
| Dados da Conta | Criação de conta, autenticação, gerenciamento de conta, comunicações operacionais | Execução de contrato / interesse legítimo | Enquanto a conta estiver ativa; contas desativadas ou inativas podem ser excluídas por limpeza programada de acordo com as regras da plataforma |
| Dados de Cobrança | Faturas, créditos, confirmação de pagamento, prevenção de fraude, registros fiscais e contábeis | Obrigações legais / execução de contrato | De acordo com requisitos legais, contábeis e contratuais |
| Metadados Técnicos | Segurança, prevenção de abuso, depuração, confiabilidade, limitação de taxa, contabilidade de custos | Interesse legítimo / execução de contrato | Logs de inferência e de acesso e metadados, incluindo endereços IP e strings de user-agent, são retidos por até 1 ano |
| Dados de Inferência | Execução da inferência solicitada e das integrações configuradas | Execução de contrato | Processados para a solicitação e podem ser armazenados dentro de Conversas quando o registro de conversas estiver ativado |
| Dados Semânticos de Treinamento | Desenvolver, treinar, ajustar, avaliar, testar e melhorar modelos e sistemas semânticos de recuperação ou classificação | Consentimento | Retidos na forma anonimizada enquanto forem razoavelmente necessários para essas finalidades, obrigações legais, segurança e auditorias; depois excluídos |
| Conversas | Monitoramento, suporte, exportação, depuração, revisão de uso e histórico voltado ao usuário | Interesse legítimo / execução de contrato | Visíveis/exportáveis de acordo com a retenção do plano: Free até 2 horas, Pro até 2 dias, Max até 14 dias, Ultimate até 30 dias |
| Suporte | Resolver dúvidas, incidentes e solicitações de conformidade | Execução de contrato / interesse legítimo | Retidos conforme necessário para resolver a solicitação e manter registros comerciais |
| Dados Agregados ou Anonimizados | Planejamento de capacidade, confiabilidade, prevenção de abuso, melhoria do serviço | Fora do escopo da LGPD quando irreversivelmente anonimizados | Indeterminado enquanto anonimizados |

Os períodos de exportação de conversas são de 2 horas, 1 dia, 7 dias e 30 dias, limitados pelo período de retenção do plano da conta.

---

### 5. Registro e Exclusão de Conversas

A AIVAX coleta e registra conversas somente quando o Gerente de Conta ativa o recurso de observabilidade ("Conversas"), seja para a solicitação individual ou globalmente para a conta. Se não estiver ativado para a solicitação ou por meio da configuração em toda a conta, a AIVAX não coleta, registra ou armazena o conteúdo da conversa dessa solicitação. O processamento de entradas e saídas para executar a inferência não cria um registro de conversa armazenado.

A AIVAX não pode recuperar ou fornecer conversas que não foram coletadas porque esse recurso não estava ativado, inclusive em resposta a uma ordem judicial. Logs técnicos e metadados descritos na Seção 4 são separados do conteúdo das conversas. A divulgação de conversas armazenadas às autoridades está sujeita aos requisitos de ordem judicial da Seção 7.1.

O Gerente de Conta autenticado pode listar, visualizar, exportar e excluir conversas armazenadas por meio da API de conversas, sujeito a autorização e janelas de retenção. A exclusão de uma conversa remove o registro de conversa correspondente para aquela conta do armazenamento de produção.

---

### 6. RAG, Memórias e Armazenamento

A AIVAX pode armazenar coleções de RAG, documentos, embeddings, metadados de documentos, memórias de usuários, descrições de mídia, dados de sessão de chat web e arquivos de workspace de shell quando esses recursos forem utilizados.

A contabilidade atual de armazenamento inclui:

- Texto de documentos de RAG e bytes de embedding.
- Informações persistentes do usuário.
- Descrições de mídia.
- Mensagens de sessão de chat web, contexto adicional e metadados.
- Arquivos de shell da conta.

As cotas de armazenamento são baseadas no plano. O armazenamento incluído atual é de 30 MB para Free, 2 GB para Pro, 10 GB para Max e 20 GB para Ultimate.

---

### 7. Coleta Opcional de Dados Semânticos e Treinamento de Modelos

Por padrão, a AIVAX não utiliza Dados de Inferência ou Conversas do Gerente de Conta para treinar modelos proprietários da AIVAX. Quando um Gerente de Conta autorizado ativa a coleta de dados semânticos, a AIVAX pode utilizar registros elegíveis anonimizados de RAG e reranking gerados enquanto a configuração estiver ativada para as finalidades descritas em [Compartilhamento de Dados](https://docs.aivax.net/pt-br/docs/pricing/data-sharing.md). A indexação e o armazenamento de documentos de RAG não estão incluídos e não recebem desconto no programa.

Antes do armazenamento, a AIVAX anonimiza esses registros removendo a relação com a conta e excluindo identificadores operacionais, nomes de documentos, dados de cobrança e carimbos de data/hora de coleta. A conta é consultada apenas para verificar o consentimento e aplicar o desconto elegível. A AIVAX não mantém um mapeamento de conta para registro.

A configuração está desativada por padrão. Desativá-la interrompe novas coletas, mas não exclui automaticamente registros coletados enquanto o consentimento estava ativo nem reverte treinamentos já concluídos. Como mapeamentos de conta para registro não são armazenados, a AIVAX não pode localizar um registro de treinamento apenas a partir de um ID de conta. O Gerente de Conta permanece responsável pela base legal, avisos e permissões necessários para dados pessoais enviados por seus usuários finais. Solicitações relativas a dados pessoais presentes dentro de conteúdo semântico podem ser enviadas para **privacy@aivax.net** ou **wm@aivax.net** com informações suficientes para localizar o conteúdo quando aplicável.

Provedores e agregadores de modelos de terceiros podem ter seus próprios termos de processamento, termos de retenção e políticas de melhoria de modelos, independentemente deste programa opcional. O Gerente de Conta deve revisar a política do provedor selecionado antes de enviar dados pessoais ou sensíveis.

---

### 7.1. Ordens Judiciais e Solicitações de Autoridades Estrangeiras

Para divulgação judicial de dados de conta, a AIVAX executa apenas ordens emitidas por tribunais brasileiros competentes. Ordens emitidas em outros países devem ser apresentadas por meio dos tribunais brasileiros e resultar em uma ordem judicial brasileira antes que a AIVAX divulgue dados. Uma ordem estrangeira, por si só, não autoriza a divulgação.

Autoridades judiciais estrangeiras podem solicitar a preservação de logs existentes por até 1 ano enquanto buscam os procedimentos aplicáveis por meio dos tribunais brasileiros. A preservação não é divulgação e não autoriza a coleta ou reconstrução de conteúdo de conversas que não foi registrado.

Para cumprir uma ordem judicial brasileira, a AIVAX pode fornecer os seguintes dados, limitados ao escopo da ordem e aos registros efetivamente disponíveis:

- **Logs e metadados técnicos:** Até 1 ano de logs de inferência e de acesso e metadados, incluindo endereços IP e strings de user-agent. Esses registros não implicam que o conteúdo das conversas foi coletado.
- **Conversas armazenadas:** Apenas conversas coletadas enquanto o Gerente de Conta tinha "Conversas" ativado para a solicitação ou globalmente para a conta, e que permanecem disponíveis. A AIVAX fornece essas conversas às autoridades apenas sob uma ordem judicial brasileira; não pode fornecer conversas que nunca foram coletadas.
- **Outras informações de conta e recursos armazenados:** Informações de conta, memórias de usuários, gateways de IA e suas configurações, coleções e documentos de RAG e outros recursos de conta armazenados. Registros disponíveis podem incluir backups de até 3 meses atrás, conforme descrito na Seção 21.

Esses períodos descrevem os limites da retenção disponível, não uma garantia de que cada registro exista durante todo o período. Uma solicitação de preservação não restaura registros que nunca foram coletados ou que não estão mais disponíveis.

---

### 8. Direitos dos Titulares dos Dados (Art. 18, LGPD)

Quando a AIVAX atua como Controladora, os titulares dos dados podem solicitar confirmação de processamento, acesso, correção, anonimização, bloqueio ou eliminação, portabilidade, informações sobre compartilhamento, revogação de consentimento quando aplicável, oposição ao processamento com base em interesse legítimo e revisão de decisões automatizadas quando aplicável.

Canal: **privacy@aivax.net** ou **wm@aivax.net** (Encarregado de Proteção de Dados). Podemos solicitar verificação de identidade. Para dados em que a AIVAX atua como Operadora, a AIVAX pode direcionar o titular dos dados ao Gerente de Conta Controlador.

---

### 9. Encarregado de Proteção de Dados (DPO)

Encarregado de Proteção de Dados (Art. 41): **(Identidade anonimizada)**
Contato: **wm@aivax.net**

As funções incluem comunicação com titulares dos dados e com a ANPD, orientação interna de conformidade e apoio a avaliações de impacto à privacidade.

---

### 10. Suboperadores e Provedores Terceirizados

A AIVAX utiliza serviços de terceiros para infraestrutura, armazenamento de objetos, e-mail transacional, cobrança, busca web, geração de imagens, reranking e inferência de modelos de IA. Provedores de infraestrutura, pagamento, e-mail e busca estão listados em [Processadores de Dados](https://docs.aivax.net/pt-br/docs/legal/third-party-processors.md). Os provedores disponíveis para cada modelo integrado são mostrados na [Página de Modelos](https://aivax.net/models) com a classificação de tratamento de dados que cada um declara. A identidade de provedores especiais e de fornecedores de modelos de assinatura não é publicada.

Ao selecionar um modelo ou ativar uma ferramenta, o Gerente de Conta pode fazer com que conteúdo seja enviado ao provedor de modelo, agregador ou provedor de ferramenta selecionado. A AIVAX não controla políticas de terceiros e recomenda revisão prévia.

**O que os provedores de modelos aprendem sobre os usuários.** Para modelos de texto integrados, incluindo modelos de assinatura AIVAX Coder, a AIVAX limita os Dados da Conta que compartilha com provedores. A AIVAX autentica solicitações com suas próprias credenciais de provedor e não inclui o nome ou endereço de e-mail do perfil de conta da AIVAX. Um provedor pode receber um identificador pseudonimizado que permite vincular solicitações da mesma conta sem informar quem é o proprietário da conta.

Isso não garante anonimato. Prompts, anexos e contexto adicionados por uma aplicação ou ferramenta podem identificar o Gerente de Conta ou um usuário final. Com Bring Your Own Key (BYOK), o provedor também pode associar solicitações à conta de provedor vinculada àquela chave.

As classificações de tratamento de dados que a AIVAX mostra para um provedor ou modelo, incluindo "retenção zero de dados" e não utilizar prompts para treinamento, reproduzem o que o provedor ou agregador declara. A AIVAX não audita, verifica ou garante essas declarações. Cada terceiro trata os dados sob seus próprios termos e práticas de segurança e, na máxima medida permitida por lei, a AIVAX não é responsável pela falha de um terceiro em cumprir esses termos ou por incidentes de segurança que ocorram nos sistemas de um terceiro.

Quando a AIVAX toma conhecimento de um incidente de segurança que envolva direta ou indiretamente um provedor de modelo ou ferramenta, a AIVAX pode suspender o roteamento para esse provedor até que o provedor esclareça o incidente. Modelos ou recursos que dependem desse provedor podem ficar indisponíveis durante a suspensão.

Provedores especiais não têm retenção zero de dados e podem manter os prompts e respostas que recebem. Consulte [Provedores especiais](https://docs.aivax.net/pt-br/docs/inference/routing/special-providers.md#data-retention).

Modelos de assinatura, cujos nomes começam com `@aivax-subscription/`, não têm retenção zero de dados. Seus fornecedores coletam prompts e os retêm por período indefinido para moderação e controle interno. De acordo com seus termos publicados, os fornecedores não utilizam prompts para treinamento. O Gerente de Conta não deve enviar dados pessoais, confidenciais ou regulados para esses modelos, a menos que essa retenção seja aceitável. Consulte [Modelos de assinatura](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md#data-retention).

---

### 10.1. Parceiros AIVAX e Contas Gerenciadas

Um Parceiro AIVAX vinculado atua em nome do cliente sob sua relação comercial. O cliente mantém a propriedade da conta e o acesso normal enquanto a conta estiver ativa, e pode ver a identidade do parceiro e um resumo de suas permissões em **Informações da conta**. Contas existentes exigem a aprovação do proprietário da conta antes que o acesso do parceiro se torne ativo. Contas gerenciadas por parceiro recém-criadas são vinculadas imediatamente, e o cliente é notificado por e-mail com sua chave de login e divulgação do parceiro.

A partir do console do parceiro, o parceiro pode revisar o status da conta, atualizar o nome de exibição da conta, gerenciar planos de assinatura e visualizar relatórios de uso e cobrança e faturas de clientes. Uma compra de plano pago ou alteração de plano pago iniciada pelo parceiro pode cobrar o método de pagamento salvo do cliente. O parceiro não pode suspender ou reativar a conta do cliente. Uma chave de API de integração de parceiro dedicada fornece acesso a inferência, gerações, recursos e relatórios, incluindo acesso a conversas armazenadas por meio da API, mas não gerenciamento em nível de conta. Para desvincular a conta, o cliente solicita a remoção diretamente ao parceiro. A desvinculação revoga a chave de integração do parceiro, mantendo a conta do cliente intacta. Consulte [Parceiros](https://docs.aivax.net/pt-br/docs/partners/partners.md).

---

### 11. Transferências Internacionais de Dados

Os dados podem ser processados ou armazenados fora do Brasil, dependendo da infraestrutura selecionada, provedor de modelo, provedor de busca, provedor de armazenamento de objetos ou provedor de pagamento. A AIVAX aplica salvaguardas técnicas apropriadas ao serviço, incluindo controles de acesso, criptografia em trânsito, minimização e segregação lógica quando aplicável, e pode suspender o roteamento para um provedor conforme descrito na Seção 10. A AIVAX não controla a infraestrutura ou a segurança de terceiros.

---

### 12. Segurança da Informação

As principais medidas incluem:

- Criptografia em trânsito com HTTPS/TLS.
- Autenticação por chave de API e autorização com escopo de conta.
- Acesso administrativo baseado em funções.
- Limitação de taxa para inferência, busca de RAG, inserção de documentos, ferramentas e operações de pagamento.
- Verificações de saldo, saldo mínimo e cota de armazenamento antes de operações que geram custos.
- Logs operacionais e relatórios de erro para solução de problemas e prevenção de abuso.
- Separação entre recursos de propriedade da conta, como coleções, documentos, conversas, memórias e arquivos de shell.
- Tratamento seguro de credenciais de serviço.

Nenhuma medida de segurança é absoluta; a AIVAX mantém um processo de melhoria contínua.

---

### 13. Gerenciamento de Incidentes

Incidentes de segurança relevantes são avaliados com base no impacto, na natureza dos dados e no risco para os titulares dos dados. Quando necessário, a AIVAX notificará Gerentes de Conta afetados e autoridades competentes com as informações disponíveis sobre o evento, categorias de dados afetados, medidas de mitigação e ações recomendadas. Para incidentes originados em um provedor terceiro, a AIVAX depende das informações divulgadas por esse provedor e pode suspender o roteamento para esse provedor conforme descrito na Seção 10.

---

### 14. Decisões Automatizadas

A AIVAX utiliza automação para limitação de taxa, verificações de saldo, verificações de cota de armazenamento, prevenção de abuso, prevenção de fraude, indexação, roteamento e monitoramento operacional. Essas automações podem restringir temporariamente solicitações ou chaves. O Gerente de Conta pode solicitar revisão por meio dos canais de suporte.

---

### 15. Cookies e Tecnologias de Rastreamento

A AIVAX utiliza cookies necessários ou armazenamento equivalente no navegador para sessões, autenticação e preferências. Cookies de primeira parte lembram sua escolha sobre análises e medição de anúncios por 180 dias em aivax.net, coder.aivax.net, docs.aivax.net e console.aivax.net neste navegador. Rejeitar a medição não impede o registro ou o uso do serviço.

Somente com seu consentimento, quando ativado, o Google Analytics 4 utiliza identificadores de navegador e de sessão para medir visitas a páginas públicas, sites de referência, campanhas, cliques em links, rolagem, visualizações de seção e registros concluídos. O Google recebe informações de rede e dispositivo quando o navegador entra em contato com seus serviços. O evento de registro informa o método de cadastro, não o conteúdo do formulário de registro. A AIVAX não utiliza esses eventos para publicidade comportamental.

Com sua permissão, a AIVAX utiliza o Pixel da OpenAI para medir visitas, registros concluídos e novas assinaturas pagas atribuídas a anúncios. A OpenAI pode receber identificadores de navegador, informações de rede e dispositivo e URLs de páginas públicas. A AIVAX não inclui campos de registro ou detalhes de pagamento em eventos de conversão. O consentimento anterior apenas para análises não ativa o pixel.

Cookies de análise podem durar até dois anos e são renovados em visitas. Um cookie separado de primeira parte retém os primeiros rótulos de campanha qualificados por 30 dias. Esses rótulos também podem ser incluídos em links de cadastro. Você pode retirar o consentimento para medições futuras a qualquer momento em [Configurações de cookies](https://aivax.net/#cookie-settings). A retirada não apaga dados já recebidos pelo Google ou pela OpenAI.

---

### 16. Crianças, Adolescentes e Menores Emancipados

Os serviços não são destinados a pessoas com menos de 18 anos, exceto menores legalmente emancipados com 16 anos ou mais sob a lei brasileira. O Gerente de Conta é responsável por implementar verificações apropriadas quando seu caso de uso pode envolver menores.

---

### 17. Dados Sensíveis

A AIVAX não exige dados sensíveis para utilizar a plataforma. O Gerente de Conta deve evitar enviar dados de saúde, biométricos, genéticos, de crença religiosa, de opinião política ou outros dados sensíveis, a menos que tenha uma base legal apropriada e avisos claros para os titulares dos dados.

---

### 18. Limitações de Uso e Conteúdo Proibido

É proibido utilizar a plataforma para armazenar ou processar conteúdo ilegal, material que infrinja direitos, malware, material difamatório ou conteúdo que infrinja direitos de terceiros. A AIVAX pode suspender, restringir ou bloquear chaves mediante suspeita razoável de violação, preservando logs necessários para investigação.

Ao utilizar um [modelo abliterado](https://docs.aivax.net/pt-br/docs/inference/providers.md#abliterated-models), o Gerente de Conta declara que o utilizará apenas para finalidades lícitas e autorizadas e em ambiente controlado. Esses modelos podem responder a solicitações que o modelo original recusaria, portanto o Gerente de Conta deve tomar cuidado extra para evitar acesso não autorizado a dados pessoais ou sua divulgação.

O Gerente de Conta permanece responsável por estabelecer uma base legal para o processamento de dados pessoais, limitar o acesso a usuários autorizados e revisar respostas de modelos abliterados antes de compartilhá-las. A resposta de um modelo não concede permissão para processar ou divulgar dados pessoais além da finalidade autorizada.

---

### 19. Dados Agregados

A AIVAX pode gerar estatísticas agregadas, como volume de tokens, taxa de erro, distribuição de modelos, uso de armazenamento e latência. Estatísticas agregadas são utilizadas para planejamento de capacidade, confiabilidade, cobrança e prevenção de abuso.

---

### 20. Exportação e Portabilidade

A AIVAX fornece APIs para exportar o histórico de conversas em JSON ou JSONL dentro da janela de retenção configurada. Documentos de coleta podem ser exportados em formato JSONL. A disponibilidade da exportação está sujeita a autenticação, autorização, retenção e estado da conta.

---

### 21. Backups e Recuperação de Desastres

A AIVAX mantém backups para continuidade operacional e recuperação de desastres, com cópias históricas de até 3 meses atrás. Esses backups podem conter informações de conta e recursos armazenados, incluindo memórias de usuários, gateways de IA e coleções e documentos de RAG. Dados de produção excluídos podem permanecer em backups dentro desse período até que a rotação de backups seja concluída. Dados de backup disponíveis podem ser fornecidos para cumprir uma ordem judicial brasileira sob a Seção 7.1. Backups não contêm conversas que nunca foram coletadas porque "Conversas" não estava ativado.

---

### 22. Alterações a Esta Política

Alterações materiais podem ser notificadas por e-mail, aviso no painel ou publicação de uma política atualizada. O uso continuado após a data de vigência constitui aceitação quando permitido por lei e contrato.

---

### 23. Canal de Contato e Reclamações

Dúvidas, solicitações de direitos ou reclamações: **privacy@aivax.net** / **wm@aivax.net**.
Se não estiver satisfeito, o titular dos dados pode recorrer à **ANPD** (Autoridade Nacional de Proteção de Dados).

---

### 24. Histórico de Revisões

| Versão | Data de Vigência | Principais Alterações |
| --- | --- | --- |
| 1.0 | 30/07/2025 | Versão inicial publicada |
| 1.1 | 05/10/2025 | Adicionadas bases legais, direitos, retenção detalhada, suboperadores, transferências, segurança expandida, incidentes, decisões automatizadas, cookies, dados sensíveis, versionamento |
| 1.5 | 27/11/2026 | Classificações de tratamento de dados de provedores descritas como declaradas pelo provedor; suspensão de provedor após incidentes de segurança; incidentes de terceiros |
| 1.6 | 08/12/2026 | Adicionados acesso a dados de Parceiros AIVAX e contas de clientes gerenciadas, aprovação, gerenciamento de assinatura e disposições de desvinculação |
| 1.7 | Após publicação | Esclarecidas as condições para uso de modelos abliterados e as responsabilidades do Gerente de Conta para proteger dados pessoais |
| 1.8 | Após publicação | Descritas análises opcionais, atribuição de campanhas e escolhas de cookies |
| 1.9 | Após publicação | Adicionada medição opcional de anúncios com o Pixel da OpenAI |
| 1.10 | Após publicação | Esclarecido o que provedores de modelos podem aprender sobre usuários a partir de identificadores de conta, conteúdo de solicitações e credenciais BYOK |

---

### 25. Contato Geral

Jurídico / Privacidade: **legal@aivax.net**
Encarregado de Proteção de Dados: **wm@aivax.net**

Utilize sempre canais oficiais para evitar engenharia social.

---

### 26. Disposições Finais

Se qualquer cláusula desta política for considerada inválida, as demais disposições permanecem em pleno vigor. Em caso de conflito entre esta política e termos específicos de produto, prevalecerá a disposição mais protetiva para os titulares dos dados, a menos que uma obrigação legal diferente se aplique.

> Observação: Esta política pode ser complementada por um Acordo de Processamento de Dados (DPA) específico entre a AIVAX e o Gerente de Conta, quando aplicável.
