Source: https://docs.aivax.net/pt-br/docs/inference/chat-completions/troubleshooting.html

# Solução de problemas de inferência

A AIVAX usa dois estilos de resposta:

- Endpoints compatíveis com OpenAI retornam um objeto `error` no estilo OpenAI.
- Endpoints de conta e administrativos retornam um envelope de resposta da AIVAX com um erro ou um valor `data` bem-sucedido.

| Status | O que verificar |
| --- | --- |
| `400 Bad Request` | Confirme o identificador do modelo ou do gateway e remova parâmetros não suportados da solicitação. |
| `401 Unauthorized` | Confirme que a chave privada está presente, completa, ativa e enviada por meio da configuração do SDK. |
| `402 Payment Required` | Consulte [Preços](https://docs.aivax.net/pt-br/docs/pricing/product-pricing.md) e confirme que a conta está pronta para uma solicitação faturável. |
| `403 Forbidden` | Confirme que o tipo de chave, o modelo ou o recurso selecionado permite esta operação. |
| `429 Too Many Requests` | Tente novamente mais tarde e consulte [Planos e limites](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md) antes de aumentar o volume de solicitações. Se a mensagem disser que a cota do modelo de assinatura foi esgotada, ela será renovada um mês após a primeira solicitação que a utilizou; use outro modelo enquanto isso. Consulte [Cota mensal do modelo de assinatura](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#cota-mensal-de-modelo-de-assinatura). |
| `500 Internal Server Error` | Ocorreu um erro inesperado. Tente novamente mais tarde. |
| `503 Service Unavailable` | Um serviço do qual a AIVAX depende está temporariamente indisponível. Tente novamente após o intervalo indicado no cabeçalho `Retry-After`. |
| `524` ou timeout do proxy | A solicitação demorou mais do que o proxy permite enquanto a AIVAX ainda a processava. Envie-a para o [host de inferência direta](https://docs.aivax.net/pt-br/docs/overview.md#long-running-inference) com um timeout de cliente maior. |

Se a solicitação ainda falhar, verifique nesta ordem:

1. `base_url` é `https://inference.aivax.net/v1`.
2. A chave de API está disponível para o seu processo e é uma chave privada.
3. O modelo ou gateway selecionado existe e está disponível para a conta.
4. Para um gateway, teste um prompt simples antes de adicionar RAG, ferramentas, mídia ou saída estruturada para que você possa isolar problemas de configuração.

## Erros durante o streaming

Após o início de um stream, o status HTTP já é `200`. Uma falha é relatada como um chunk final com `finish_reason: "error"` e um objeto `error` com `code` e `message`, seguido por `[DONE]`. Verifique esse chunk em vez de confiar no código de status; consulte [Streaming](https://docs.aivax.net/pt-br/docs/inference/chat-completions/streaming.md#errors-during-a-stream).

## Códigos de erro

Use `error.code` para decidir o que fazer tanto em respostas de erro HTTP quanto em chunks de stream de Chat Completions. A AIVAX mapeia falhas reconhecidas de provedores para códigos comuns no objeto `error` compatível com OpenAI. Use `error.message` para diagnóstico, não para correspondência de strings.

Por exemplo, uma solicitação bloqueada por uma política de conteúdo pode retornar esta resposta. O `type` amplo é o mesmo que para um parâmetro inválido, mas o `code` indica ao seu aplicativo qual problema deve ser tratado.

```json
{
    "error": {
        "message": "The request was rejected by the content policy.",
        "type": "invalid_request_error",
        "param": null,
        "code": "content_policy_violation"
    }
}
```

Para outras falhas, `error.type` pode manter o tipo original ou ser `null` em um stream. Por exemplo, trate `context_length_exceeded` independentemente do valor de `error.type`.

| `error.code` | O que aconteceu | O que fazer |
| --- | --- | --- |
| `invalid_request_error` | A solicitação foi rejeitada. | Verifique o status HTTP e a mensagem. Corrija a solicitação ou as credenciais antes de reenviar. |
| `content_policy_violation` | Uma política de conteúdo bloqueou a solicitação. | Explique a restrição ao usuário. Não reenvie a mesma entrada. |
| `context_length_exceeded` | A solicitação excedeu a janela de contexto do modelo. | Encurte a conversa, remova anexos ou reduza o limite de saída. |
| `rate_limit_error` | Um limite de taxa ou cota foi atingido. | Reduza a concorrência. Se uma cota foi esgotada, aguarde sua redefinição em vez de tentar repetidamente. |
| `overloaded` | O serviço está em capacidade máxima. | Aguarde antes de tentar novamente e reduza as solicitações paralelas. |
| `gateway_request_timeout` | A solicitação expirou, possivelmente antes do primeiro token. | Verifique se alguma ferramenta foi executada antes de iniciar outra solicitação. |
| `stream_read_timeout` | O stream parou de entregar dados a tempo. | Marque a saída parcial como incompleta. Não anexe uma nova resposta a ela. |
| `service_unavailable` | Um serviço necessário não conseguiu concluir a solicitação. | Respeite `Retry-After` quando presente. Um HTTP `503` pode usar este código mesmo quando um stream relataria uma falha mais específica. |
| `server_error` | A AIVAX encontrou um erro inesperado. | Tente novamente mais tarde, se for seguro. Se persistir, informe o horário, o modelo e o código de erro ao suporte. |

Para falhas temporárias, limite o número de tentativas e aumente o atraso entre elas. Antes de repetir uma solicitação, verifique se há ações que podem ser executadas duas vezes, como enviar uma mensagem.

### Erros não reconhecidos

Quando a AIVAX não reconhece a rejeição de uma solicitação de um provedor, ela encaminha a mensagem original e qualquer código disponível para o seu aplicativo. Se nenhum código estiver disponível, uma solicitação rejeitada pode retornar `invalid_request_error`. Para um código desconhecido, use a tabela de status HTTP acima. Se o stream já tiver começado, trate o erro como uma geração com falha, não como uma resposta `200` bem-sucedida.

Isso não significa que toda resposta de provedor é repassada. Para modelos integrados, uma indisponibilidade pode retornar uma mensagem genérica de disponibilidade. Durante o streaming de Chat Completions, um gateway que usa sua própria chave de provedor (BYOK) pode retornar a mensagem original do provedor. Revise as mensagens quanto a informações sensíveis antes de registrá-las ou exibi-las.

## Respostas interrompidas

Para modelos de assinatura, o Chat Completions pode tentar automaticamente novamente algumas interrupções antes que você receba qualquer saída. Se o stream parar depois que você receber parte da resposta, trate essa resposta como incompleta. Verifique quais ferramentas foram executadas antes de enviar uma nova solicitação para não repetir ações como enviar uma mensagem.

## Problemas comuns

| Sintoma | O que verificar |
| --- | --- |
| O modelo ignora uma imagem, áudio ou arquivo. | O modelo pode não suportar essa modalidade, ou o gateway tem `DisableMultiModalInput`. Consulte [Entrada e multimodalidade](https://docs.aivax.net/pt-br/docs/inference/chat-completions/input-and-multimodality.md#when-a-multimodal-request-fails). |
| `Failed to generate a valid JSON response.` | O JSON Healing atingiu seu limite de tentativas. Simplifique o esquema ou as instruções antes de aumentar `max_attempts`; consulte [JSON Healing](https://docs.aivax.net/pt-br/docs/inference/structured-responses/json-healing.md). |
| O modelo repete chamadas de ferramenta de turnos anteriores. | A solicitação não reutiliza o mesmo `conversation_token`, ou o estado expirou. Consulte [Reutilização de sessão](https://docs.aivax.net/pt-br/docs/inference/chat-completions/session-reuse.md). |
| `The 'X' parameter is not allowed with public API keys.` | Chaves públicas aceitam um conjunto reduzido de campos. Consulte [Limites](https://docs.aivax.net/pt-br/docs/inference/chat-completions/limits.md#public-api-keys). |
| Uma conversa falha repentinamente com um erro de tamanho de mensagem. | A conversa excedeu o limite de contexto do gateway ou o limite do plano Free. Consulte [Limites](https://docs.aivax.net/pt-br/docs/inference/chat-completions/limits.md#context-window). |
| Uma solicitação roteada falha embora o modelo exista. | Nenhum provedor elegível permanece após o roteamento, ZDR ou regras de provedor especial. Consulte [Configurar roteamento](https://docs.aivax.net/pt-br/docs/inference/routing/setup-routing.md). |
