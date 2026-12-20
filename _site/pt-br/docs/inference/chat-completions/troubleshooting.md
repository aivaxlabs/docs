Source: https://docs.aivax.net/pt-br/docs/inference/chat-completions/troubleshooting.html

# Solução de problemas de inferência

A AIVAX usa dois estilos de resposta:

- Endpoints compatíveis com a OpenAI retornam um objeto `error` no estilo da OpenAI.
- Endpoints de conta e administrativos retornam um envelope de resposta da AIVAX com um erro ou um valor `data` bem-sucedido.

| Status | O que verificar |
| --- | --- |
| `400 Bad Request` | Confirme o identificador do modelo ou do gateway e remova parâmetros não suportados da solicitação. |
| `401 Unauthorized` | Confirme que a chave privada está presente, completa, ativa e enviada por meio da configuração do SDK. |
| `402 Payment Required` | Consulte [Preços](https://docs.aivax.net/pt-br/docs/pricing/product-pricing.md) e confirme que a conta está pronta para uma solicitação faturável. |
| `403 Forbidden` | Confirme que o tipo de chave, o modelo ou o recurso selecionado permite esta operação. |
| `429 Too Many Requests` | Tente novamente mais tarde e consulte [Planos e limites](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md) antes de aumentar o volume de solicitações. Se a mensagem disser que a cota do modelo de assinatura foi esgotada, ela é renovada um mês após a primeira solicitação que a utilizou; use outro modelo enquanto isso. Consulte [Cota mensal do modelo de assinatura](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#cota-mensal-de-modelo-de-assinatura). |
| `500 Internal Server Error` | Ocorreu um erro inesperado. Tente novamente mais tarde. |
| `503 Service Unavailable` | Um serviço do qual a AIVAX depende está temporariamente indisponível. Tente novamente após o intervalo indicado no cabeçalho `Retry-After`. |
| `524` ou timeout do proxy | A solicitação demorou mais do que o proxy permite enquanto a AIVAX ainda a processava. Envie-a para o [host de inferência direta](https://docs.aivax.net/pt-br/docs/overview.md#long-running-inference) com um timeout de cliente maior. |

Se a solicitação ainda falhar, verifique nesta ordem:

1. `base_url` é `https://inference.aivax.net/v1`.
2. A chave de API está disponível para o seu processo e é uma chave privada.
3. O modelo ou gateway selecionado existe e está disponível para a conta.
4. Para um gateway, teste um prompt simples antes de adicionar RAG, ferramentas, mídia ou saída estruturada para poder isolar problemas de configuração.

## Erros durante o streaming

Depois que um stream começa, o status HTTP já é `200`. Uma falha é relatada como um chunk final com `finish_reason: "error"` e um objeto `error` com `code` e `message`, seguido por `[DONE]`. Verifique esse chunk em vez de confiar no código de status; consulte [Streaming](https://docs.aivax.net/pt-br/docs/inference/chat-completions/streaming.md#errors-during-a-stream).

Para overflow de contexto, verifique tanto `error.type` quanto `error.code` nas respostas de erro HTTP e nos chunks de erro em streaming. Qualquer um dos campos pode ser `context_too_large` ou `context_length_exceeded`; a AIVAX preserva a mensagem de rejeição e quaisquer campos `type` e `code` originais fornecidos pelo provedor. Encurte a conversa, reduza anexos ou diminua o limite de saída antes de tentar novamente.

Para interrupções de provedor em modelos integrados, os detalhes do erro do provedor não são retornados; a mensagem diz que o provedor está indisponível. Para gateways que usam sua própria chave de provedor, a mensagem de erro do provedor é retornada como está.

## Respostas interrompidas

Para modelos de assinatura, o Chat Completions pode tentar automaticamente novamente algumas interrupções antes de você receber qualquer saída. Se o stream parar depois que você receber parte da resposta, trate essa resposta como incompleta. Verifique quais ferramentas foram executadas antes de enviar uma nova solicitação para não repetir ações como enviar uma mensagem.

## Problemas comuns

| Sintoma | O que verificar |
| --- | --- |
| O modelo ignora uma imagem, áudio ou arquivo. | O modelo pode não suportar essa modalidade, ou o gateway tem `DisableMultiModalInput`. Consulte [Entrada e multimodalidade](https://docs.aivax.net/pt-br/docs/inference/chat-completions/input-and-multimodality.md#when-a-multimodal-request-fails). |
| `Failed to generate a valid JSON response.` | O JSON Healing atingiu seu limite de tentativas. Simplifique o schema ou as instruções antes de aumentar `max_attempts`; consulte [JSON Healing](https://docs.aivax.net/pt-br/docs/inference/structured-responses/json-healing.md). |
| O modelo repete chamadas de ferramenta de turnos anteriores. | A solicitação não reutiliza o mesmo `conversation_token`, ou o estado expirou. Consulte [Reutilização de sessão](https://docs.aivax.net/pt-br/docs/inference/chat-completions/session-reuse.md). |
| `The 'X' parameter is not allowed with public API keys.` | Chaves públicas aceitam um conjunto reduzido de campos. Consulte [Limites](https://docs.aivax.net/pt-br/docs/inference/chat-completions/limits.md#public-api-keys). |
| Uma conversa falha repentinamente com um erro de tamanho de mensagem. | A conversa excedeu o limite de contexto do gateway ou o limite do plano Free. Consulte [Limites](https://docs.aivax.net/pt-br/docs/inference/chat-completions/limits.md#context-window). |
| Uma solicitação roteada falha embora o modelo exista. | Não resta nenhum provedor elegível após o roteamento, ZDR ou regras de provedor especial. Consulte [Configurar roteamento](https://docs.aivax.net/pt-br/docs/inference/routing/setup-routing.md). |
