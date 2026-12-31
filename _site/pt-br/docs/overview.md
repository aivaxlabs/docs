Source: https://docs.aivax.net/pt-br/docs/overview.html

# Bem-vindo

AIVAX é uma plataforma de orquestração de IA para construir, operar e avaliar aplicações de IA. Ela oferece uma conta, uma superfície de API e uma carteira de cobrança.

Ela combina:

- Modelos hospedados e modelos com chave própria (BYOK).
- Configuração reutilizável de assistentes.
- Recuperação de conhecimento e ferramentas.
- Processamento de texto e mídia.
- Canais voltados ao usuário.
- Trabalhos em segundo plano.
- Avaliação conversacional.

Você não precisa de todos os produtos para cada aplicação. Comece com inferência direta quando precisar apenas de uma resposta. Adicione outros produtos quando precisar:

- Reutilizar configurações de assistente.
- Pesquisar seus documentos.
- Conectar ferramentas ou canais.
- Processar muitos registros.
- Avaliar comportamento.

## Escolha o ponto de partida certo

Use esta tabela quando souber qual é o trabalho e precisar do primeiro produto a abrir. Cada linha é um ponto de partida, não uma arquitetura completa.

| Objetivo | Comece com | Por quê |
| --- | --- | --- |
| Gerar ou analisar texto em uma única solicitação | [Inferência](https://docs.aivax.net/pt-br/docs/inference/chat-completions/concepts.md) | Chame um modelo hospedado ou BYOK por meio da API compatível com OpenAI sem criar configuração reutilizável de assistente. |
| Reutilizar instruções, conhecimento, ferramentas e configurações de modelo | [AI Gateway](https://docs.aivax.net/pt-br/docs/inference/ai-gateways/concepts.md) | Dê à sua aplicação um runtime de assistente estável que pode evoluir sem reconstruir cada solicitação. |
| Pesquisar seus próprios documentos ou gerar respostas fundamentadas | [Coleções RAG](https://docs.aivax.net/pt-br/docs/rag/collections.md) | Armazene e indexe conhecimento para recuperação semântica, citações e contexto do gateway. |
| Reordenar candidatos que sua aplicação já recuperou | [Reordenadores](https://docs.aivax.net/pt-br/docs/rag/reranking.md) | Melhore a relevância sem exigir uma coleção gerenciada da AIVAX. |
| Publicar um assistente para usuários finais | [Clientes de chat](https://docs.aivax.net/pt-br/docs/inference/chat-clients/overview.md) | Conecte um gateway a chat web ou integrações de mensagens suportadas com controles de sessão e canal. |
| Processar muitos registros independentes | [Lote](https://docs.aivax.net/pt-br/docs/inference/batch/workflows.md) | Execute um fluxo de trabalho repetível de forma assíncrona com estado por item, validação, novas tentativas, custo e exportação. |
| Testar uma conversa completa de assistente | [Testes Agênticos](https://docs.aivax.net/pt-br/docs/inference/agentic-tests.md) | Simule um usuário orientado a objetivos e julgue o gateway ao longo de várias interações. |
| Construir uma experiência de voz bidirecional de baixa latência | [Sessões de Voz](https://docs.aivax.net/pt-br/docs/inference/voice-session.md) | Transmita áudio do usuário e do assistente em uma sessão interativa em vez de combinar trabalhos de áudio separados. |

## Construa o runtime do assistente

Este é o caminho principal para um assistente que responde aos usuários. Comece aqui quando a aplicação precisar de uma chamada de modelo, configurações reutilizáveis, conhecimento ou ferramentas.

### Inferência e AI Gateways

Escolha a API que corresponde ao seu cliente: [Chat Completions](https://docs.aivax.net/pt-br/docs/inference/chat-completions/concepts.md) para `chat.completions.create`, [OpenAI Responses](https://docs.aivax.net/pt-br/docs/inference/transports/responses.md) para `responses.create` ou Codex, e [Anthropic Messages](https://docs.aivax.net/pt-br/docs/inference/transports/messages.md) para `messages.create` ou Claude Code.

- Use uma **chamada direta de modelo** para exploração, geração pontual ou configuração que não precisa ser reutilizada.
- Use um **AI Gateway** quando o mesmo modelo, instruções, coleções RAG, habilidades, ferramentas, moderação ou comportamento de saída devem servir a várias chamadas ou usuários.

A maioria dos assistentes em produção usa um gateway. A aplicação pode continuar chamando um único identificador enquanto a configuração do assistente muda de forma independente. Os gateways podem usar modelos integrados da AIVAX ou provedores externos compatíveis com OpenAI.

URL base da API de produção:

```text
https://inference.aivax.net
```

URL base do SDK compatível com OpenAI:

```text
https://inference.aivax.net/v1
```

Referência de Chat Completions:

[API endpoint reference](https://inference.aivax.net/apidocs?embed=iframe&embed-endpoint=Inference%20(chat%20completions))

### Conhecimento, recuperação e reordenação

Uma [coleção RAG](https://docs.aivax.net/pt-br/docs/rag/collections.md) é uma biblioteca semântica de conhecimento. Use-a quando as respostas devem vir dos seus próprios documentos.

1. Adicione documentos.
2. Teste-os com [Busca Semântica](https://docs.aivax.net/pt-br/docs/rag/semantic-search.md).
3. Anexe a coleção a um AI Gateway quando o assistente deve responder a partir desse conhecimento.

A AIVAX também pode gerar respostas fundamentadas diretamente a partir de coleções e expor a busca de coleções por meio do [Collections MCP](https://docs.aivax.net/pt-br/docs/mcp-utilities/collections-mcp.md).

A reordenação é uma etapa separada. Ela recebe uma consulta e documentos candidatos e, em seguida, retorna os candidatos em uma ordem mais relevante.

- Use uma coleção para armazenamento e recuperação gerenciados.
- Use a geração de [reordenação](https://docs.aivax.net/pt-br/docs/rag/reranking.md) independente quando sua aplicação já possui os candidatos.

### Habilidades e ferramentas

[Habilidades](https://docs.aivax.net/pt-br/docs/inference/skills.md) empacotam instruções reutilizáveis e conhecimento operacional. Use-as quando o mesmo procedimento deve se aplicar em várias solicitações.

- Use uma habilidade quando o assistente precisa saber **como** executar uma tarefa.
- Use RAG quando ele precisa recuperar **fatos ou material de origem** que podem crescer ou mudar de forma independente.
- Use uma ferramenta quando o assistente deve executar uma ação ou recuperar informações em tempo real.

Escolha entre:

- [Ferramentas integradas](https://docs.aivax.net/pt-br/docs/tools/builtin-tools.md) para recursos fornecidos pela AIVAX.
- [MCP](https://docs.aivax.net/pt-br/docs/tools/mcp.md) para servidores Model Context Protocol e ecossistemas reutilizáveis de ferramentas.
- [Funções de protocolo](https://docs.aivax.net/pt-br/docs/tools/protocol-functions.md) para funções HTTP definidas pela sua aplicação.
- [Shell](https://docs.aivax.net/pt-br/docs/tools/shell.md) para execução controlada de comandos quando o caso de uso exigir.

Mantenha a superfície de ferramentas o menor possível para o trabalho do assistente. Cada ferramenta adicional amplia custo, latência, permissões e caminhos de falha.

## Processe texto, documentos e mídia

Use estes produtos quando o trabalho é uma transformação focada e não precisa de uma conversa completa de chat:

- [Classificação de texto](https://docs.aivax.net/pt-br/docs/data-processing/classification.md) atribui rótulos a um ou mais documentos.
- [Segmentação de texto](https://docs.aivax.net/pt-br/docs/data-processing/text-segmentation.md) divide conteúdo longo em partes úteis para indexação ou processamento posterior.
- [Descrições de mídia](https://docs.aivax.net/pt-br/docs/data-processing/media-descriptions.md) convertem imagens, áudio, vídeo e arquivos em texto que outro modelo ou fluxo de trabalho pode usar.
- [Geração de imagens](https://docs.aivax.net/pt-br/docs/generations/images.md) cria ou edita imagens.
- [Geração de fala](https://docs.aivax.net/pt-br/docs/generations/speech.md) transforma texto em áudio.
- [Transcrição de áudio](https://docs.aivax.net/pt-br/docs/generations/audio-transcriptions.md) transforma áudio em texto.

Escolha o caminho pelo que você precisa receber de volta:

- Use inferência multimodal direta quando o modelo de chat selecionado suporta a entrada e deve raciocinar sobre ela na mesma solicitação.
- Use um endpoint de geração focado quando precisar de um artefato reutilizável, uma transcrição, uma descrição ou uma etapa de pré-processamento.
- Para grandes conjuntos de entradas independentes, execute a operação apropriada por meio do [Lote](https://docs.aivax.net/pt-br/docs/inference/batch/workflows.md).

Para áudio bidirecional interativo, use [Sessões de Voz](https://docs.aivax.net/pt-br/docs/inference/voice-session.md) em vez de encadear manualmente transcrição, inferência de texto e geração de fala.

## Entregue, escale e avalie

Use estes produtos depois que o runtime do assistente estiver funcionando. Eles o publicam para usuários, o executam em muitos registros ou verificam se ele se comporta como pretendido.

### Clientes de chat

Um [cliente de chat](https://docs.aivax.net/pt-br/docs/inference/chat-clients/overview.md) conecta um AI Gateway a um canal de usuário final. Use-o para um widget de navegador ou uma integração de mensagens suportada. Use a API de inferência diretamente quando seu próprio backend ou interface já gerencia usuários, estado da conversa e entrega.

Um cliente de chat é responsável pela apresentação, comportamento da sessão, origens permitidas, uploads, respostas de áudio, integrações de canal e limites voltados ao usuário. O gateway continua sendo responsável pelo comportamento do assistente, como modelo, instruções, RAG e ferramentas.

### Lote

O [Lote](https://docs.aivax.net/pt-br/docs/inference/batch/workflows.md) aplica um fluxo de trabalho a dezenas ou milhares de registros independentes. Use-o quando cada registro é independente e o chamador não precisa de uma resposta imediata.

Um fluxo de trabalho define a instrução, o modelo ou gateway, a saída estruturada, a validação, as ferramentas e a política de novas tentativas. Um trabalho então:

1. Importa itens.
2. Processa-os em segundo plano.
3. Expõe o progresso e o custo por item.
4. Exporta resultados.

Não use o Lote quando um item depende de outro ou quando um usuário precisa de uma resposta imediata. Use inferência direta para um resultado síncrono e RAG para conhecimento pesquisável.

### Testes Agênticos

Os [Testes Agênticos](https://docs.aivax.net/pt-br/docs/inference/agentic-tests.md) avaliam o comportamento configurado de um AI Gateway ao longo de uma conversa limitada. Um usuário simulado persegue um objetivo enquanto um juiz independente avalia o progresso.

- Use testes persistidos para cobertura de regressão reutilizável e agendada.
- Use uma avaliação efêmera para uma execução imediata única.

Uma execução de teste concluída não é automaticamente um resultado de comportamento bem-sucedido. Analise estes elementos juntos:

- Resultado da execução.
- Resultado do juiz.
- Conversa retida.
- Uso.
- Custo.

## Opere e conecte a AIVAX

Use esta seção para rastrear custos, conectar um agente compatível ou operar a conta a partir de scripts.

A AIVAX registra o uso e, quando o registro está ativado, as conversas, para que você possa rastrear o comportamento, atribuir custos e diagnosticar falhas. O painel e as APIs da conta expõem:

- Saldo da conta.
- Uso.
- Conversas.
- Recursos de gateway.
- Transações de coleção.
- Itens de lote.
- Execuções de Teste Agêntico.

Comece com [Preços](https://docs.aivax.net/pt-br/docs/pricing/product-pricing.md) e [Planos e limites](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md) antes de ativar um fluxo de trabalho de alto volume ou com muita mídia.

A AIVAX também fornece utilitários MCP para agentes compatíveis:

- [MCP de gerenciamento de conta](https://docs.aivax.net/pt-br/docs/mcp-utilities/account-management-mcp.md)
- [Collections MCP](https://docs.aivax.net/pt-br/docs/mcp-utilities/collections-mcp.md)
- [MCP de documentação](https://docs.aivax.net/pt-br/docs/mcp-utilities/documentation-mcp.md)
- [MCP de utilitários web](https://docs.aivax.net/pt-br/docs/mcp-utilities/web-utilities-mcp.md)
- [MCP de geração de mídia](https://docs.aivax.net/pt-br/docs/mcp-utilities/media-generation-mcp.md)
- [MCP de inferência](https://docs.aivax.net/pt-br/docs/mcp-utilities/inference-mcp.md)

Esses utilitários expõem recursos existentes da AIVAX por meio de MCP. Eles não substituem os produtos subjacentes de conta, coleção ou inferência.

Para operar uma conta a partir do terminal ou de scripts, instale a [AIVAX CLI](https://docs.aivax.net/pt-br/docs/cli.md) com `npm install -g @aivax/cli`.

## Faça sua primeira solicitação

Use este caminho para a primeira conclusão de chat bem-sucedida. Ele chama um modelo hospedado ou um AI Gateway por meio da API compatível com OpenAI.

1. Crie uma chave **privada** na área de Chaves de API do painel da AIVAX.
2. Armazene-a como um segredo, por exemplo em uma variável de ambiente chamada `AIVAX_API_KEY`.
3. Instale o SDK da OpenAI com `python -m pip install openai`.
4. Crie `quickstart.py`:

```python
import os

from openai import OpenAI

client = OpenAI(
    base_url="https://inference.aivax.net/v1",
    api_key=os.environ["AIVAX_API_KEY"],
)

response = client.chat.completions.create(
    model="<MODEL_OR_GATEWAY_ID>",
    messages=[
        {"role": "user", "content": "Write a one-sentence welcome message."}
    ],
)

print(response.choices[0].message.content)
```

Substitua `<MODEL_OR_GATEWAY_ID>` por um nome de modelo hospedado da listagem de modelos ou por um identificador de AI Gateway. Em seguida, execute `python quickstart.py`.

Uma solicitação bem-sucedida imprime uma frase gerada. Se falhar, consulte [Solução de problemas de solicitações](https://docs.aivax.net/pt-br/docs/inference/chat-completions/troubleshooting.md).

[API endpoint reference](https://inference.aivax.net/apidocs?embed=iframe&embed-endpoint=Model%20listing)

## Organize recursos com tags

Adicione tags a AI Gateways, coleções RAG, clientes de chat, sessões de chat e habilidades. No Console, filtre uma lista por `support` e `production` para ver apenas recursos com **ambas** as tags. Selecione **Carregar mais itens** para ver até 150 correspondências adicionais.

### Editar tags

Envie `tags` como um array de strings, como `["support", "production"]`. Para coleções, use `organizationTags`. Cada recurso aceita até 128 tags de até 128 caracteres cada. A AIVAX remove espaços ao redor e ignora maiúsculas e minúsculas ao remover duplicatas. As [tags de documentos](https://docs.aivax.net/pt-br/docs/rag/documents.md#manage-documents) têm regras separadas.

### Filtrar e paginar listas

Nas cinco listas de recursos acima, adicionar qualquer um dos parâmetros `page`, `per-page` ou `tags` a uma solicitação v1 muda para uma resposta paginada. Omita os três para manter o array `data` existente e os limites da lista.

- `tags` é um array JSON codificado em URL. Por exemplo, `?tags=%5B%22support%22%2C%22production%22%5D` exige ambas as tags, mesmo na lista de coleções.
- `page` começa em 1. `per-page` tem padrão 150 e aceita de 1 a 1.000.
- Leia os resultados em `data.items`. Em `data.pagination`, `currentPage` é o número da página e `items` conta os resultados apenas desta página. Enquanto `hasMore` for verdadeiro, incremente `page` e mantenha os mesmos filtros e tamanho de página.

### Encontrar tags em uso

O editor e o filtro sugerem até 20 tags, as mais usadas primeiro. A API retorna esses nomes como um array de strings em `data`. Defina `type` como `ai-gateway`, `collection`, `chat-client`, `chat-client-session`, `skill` ou `document`. Para documentos, inclua `collection-id`. Para sessões, opcionalmente especifique `chat-client-id` para limitar as sugestões a um cliente.

[API endpoint reference](https://inference.aivax.net/apidocs?embed=iframe&embed-endpoint=List%20Resource%20Tags)

## Inferência de longa duração

Use o host de inferência direta quando uma solicitação termina com HTTP `524` ou um timeout de proxy enquanto a AIVAX ainda está processando-a:

```text
https://direct.inference.aivax.net/v1
```

A solicitação permanece síncrona, não um trabalho em segundo plano.

1. Mantenha a conexão do cliente aberta até a conclusão terminar.
2. Configure um timeout do cliente que cubra o tempo de processamento esperado.
3. Use a mesma chave de API privada, identificador de modelo ou AI Gateway, mensagens e parâmetros de solicitação.
4. Altere a URL base do SDK e o timeout:

```python
import os

from openai import OpenAI

client = OpenAI(
    base_url="https://direct.inference.aivax.net/v1",
    api_key=os.environ["AIVAX_API_KEY"],
    timeout=300.0,
)

response = client.chat.completions.create(
    model="<MODEL_OR_GATEWAY_ID>",
    messages=[
        {
            "role": "user",
            "content": "Analyze this case carefully and provide a detailed recommendation.",
        }
    ],
)

print(response.choices[0].message.content)
```

### Endpoints disponíveis no host direto

Use esta lista para confirmar que o host direto atende à chamada de que você precisa. Ele atende apenas aos endpoints abaixo. Caminhos, autenticação, corpos de solicitação e respostas são os mesmos que em `https://inference.aivax.net`; apenas o host muda.

| Método | Caminho | Endpoint |
|---|---|---|
| `POST` | `/v1/chat/completions` ou `/api/v1/chat/completions` | [Conclusões de chat](https://docs.aivax.net/pt-br/docs/inference/chat-completions/concepts.md) com um modelo integrado ou um AI Gateway |
| `GET` | `/v1/models` ou `/api/v1/models` | [Listagem de modelos](#make-your-first-request) |
| `POST` | `/api/v1/public/chat-clients/<access-key>/prompt` | [Enviar um prompt para uma sessão de cliente de chat](https://docs.aivax.net/pt-br/docs/inference/chat-clients/web-client.md#sending-prompts-from-your-application) |
| `POST` | `/api/v2/query`, `/api/v2/query/similar` ou `/api/v2/query/browse` | [Pesquisa](https://docs.aivax.net/pt-br/docs/rag/semantic-search.md) |
| `POST` | `/api/v1/answer` | [Geração de respostas RAG](https://docs.aivax.net/pt-br/docs/rag/document-filters.md#where-filters-are-supported) |
| `POST` | `/api/v1/generations/images` | [Geração de imagens](https://docs.aivax.net/pt-br/docs/generations/images.md) |
| `POST` | `/api/v1/generations/speech` | [Síntese de fala](https://docs.aivax.net/pt-br/docs/generations/speech.md) |
| `POST` | `/api/v1/generations/audio/transcriptions` | [Transcrição de áudio](https://docs.aivax.net/pt-br/docs/generations/audio-transcriptions.md) |
| `POST` | `/api/v1/generations/descriptions` | [Descrições de mídia](https://docs.aivax.net/pt-br/docs/data-processing/media-descriptions.md) |
| `POST` | `/api/v1/generations/classify` | [Classificação](https://docs.aivax.net/pt-br/docs/data-processing/classification.md) |
| `POST` | `/api/v1/generations/segment` | [Segmentação de texto](https://docs.aivax.net/pt-br/docs/data-processing/text-segmentation.md) |
| `POST` | `/api/v1/generations/decisions` | [Decisões](https://docs.aivax.net/pt-br/docs/data-processing/decisions.md) |
| `POST` | `/api/v1/generations/rerank` | [Reordenação](https://docs.aivax.net/pt-br/docs/rag/reranking.md) |
| `POST` | `/api/v1/generations/agentic-tests` | [Avaliação efêmera de teste agêntico](https://docs.aivax.net/pt-br/docs/inference/agentic-tests.md) |
| `POST` | `/api/v1/generations/teach-skill` | Ensinar habilidade a partir de um vídeo tutorial |
| `POST` | `/api/v1/web/fetch` | [Busca web e OCR](https://docs.aivax.net/pt-br/docs/web-foundation/fetch-and-ocr.md) |

Qualquer outro caminho retorna `404 Not Found` no host direto. APIs de gerenciamento de conta, AI Gateway, coleção, documento, lote e outras APIs administrativas, incluindo busca web, estão disponíveis apenas em `https://inference.aivax.net`.

Os endpoints com maior probabilidade de precisar do host direto são:

- Conclusões de chat sem streaming com raciocínio longo ou muitas chamadas de ferramenta.
- Geração de imagens em modelos mais lentos.
- Descrições de mídia e transcrições de arquivos grandes.
- Ensinar habilidade.
- Prompts de cliente de chat que executam cadeias longas de ferramentas.

Conclusões de chat com streaming enviam dados continuamente e raramente precisam dele.

## Próximas etapas

Depois que a primeira solicitação for bem-sucedida, continue nesta ordem:

1. Faça sua primeira solicitação com o exemplo acima e, em seguida, leia [Inferência](https://docs.aivax.net/pt-br/docs/inference/chat-completions/concepts.md) para o contrato completo da solicitação.
2. Leia [Autenticação](https://docs.aivax.net/pt-br/docs/authentication.md) antes de escolher chaves privadas, chaves públicas ou sessões de chat para um limite de aplicação.
3. Revise [Preços](https://docs.aivax.net/pt-br/docs/pricing/product-pricing.md) e [Planos e limites](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md) antes de aumentar o tráfego ou processar coleções grandes, mídia, testes ou trabalhos de Lote.
4. Mova o comportamento reutilizável do assistente para um [AI Gateway](https://docs.aivax.net/pt-br/docs/inference/ai-gateways/concepts.md) e, em seguida, adicione RAG, habilidades, ferramentas e um cliente de chat apenas quando o caso de uso exigir.
