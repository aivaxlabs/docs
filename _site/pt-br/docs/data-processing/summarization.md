Source: https://docs.aivax.net/pt-br/docs/data-processing/summarization.html

# Resumo

Use o Resumo para condensar textos, imagens e PDFs em resumos curtos, opcionalmente orientados por instruções sobre formato, foco, idioma ou comprimento. Ele é adequado para relatórios, artigos, contratos e documentos digitalizados que precisam de uma visão geral rápida antes de revisão, busca ou uma etapa posterior do fluxo de trabalho.

Um resumo reformula o documento com outras palavras, sem adicionar informações ou comentários. Para obter campos específicos como JSON, use [Extração](https://docs.aivax.net/pt-br/docs/data-processing/extraction.md) em vez disso. Para fazer perguntas abertas sobre mídia ou descrever conteúdo visual, use [Descrições de Mídia](https://docs.aivax.net/pt-br/docs/data-processing/media-descriptions.md).

Antes de chamar este endpoint, [crie uma chave de API](https://docs.aivax.net/pt-br/docs/authentication.md) e certifique-se de que a conta tenha saldo positivo.

## Endpoint

<div class="request-item post">
    <span>POST</span>
    <span>/api/v1/generations/summarize</span>
</div>

## Comportamento da solicitação

| Propriedade | Tipo | Obrigatória | Descrição |
| --- | --- | --- | --- |
| `documents` | Array de partes de conteúdo | Sim | Um ou mais documentos como partes de conteúdo compatíveis com OpenAI: `text`, `image_url` ou `file`. |
| `instructions` | String | Não | Orientação que se aplica a todos os resumos, como formato, idioma, foco ou comprimento. |

Imagens e arquivos aceitam URLs de dados em base64 ou URLs HTTP(S) públicas. Formatos suportados são JPEG, PNG, TIFF e PDF, incluindo PDFs de várias páginas. O recurso deve ser acessível sem login. Outros tipos de conteúdo, como áudio ou vídeo, retornam `400 Bad Request`.

```json
{
  "instructions": "Answer in three bullet points, in English.",
  "documents": [
    {
      "type": "file",
      "file": {
        "filename": "bitcoin.pdf",
        "file_data": "https://bitcoin.org/bitcoin.pdf"
      }
    }
  ]
}
```

## Leitura da resposta

`data` contém uma string de resumo por documento, na mesma ordem que `documents`. Os documentos são resumidos de forma independente; para obter um único resumo de vários documentos, envie-os como um único documento de texto ou resuma os resumos individuais em uma segunda solicitação.

```json
{
  "message": null,
  "data": [
    "- Proposes a peer-to-peer electronic cash system that works without a trusted third party.\n- Prevents double spending with a proof-of-work chain of timestamped transactions.\n- Stays secure while honest nodes control most of the computing power."
  ]
}
```

Se algum documento falhar, a solicitação retorna um erro em vez de resultados parciais. Os documentos que foram concluídos antes da falha ainda são cobrados e contam para sua cota, portanto corrija ou remova o documento com falha antes de tentar novamente. Os resumos são gerados por modelo; verifique as informações importantes em relação ao documento original.

## Geração assíncrona

Adicione `"async": true` para colocar o resumo na fila, o que é útil para arquivos grandes. A API responde com HTTP `202` e um ID, e você busca o resultado armazenado posteriormente ou recebe um webhook quando ele estiver pronto. Consulte [Gerações assíncronas](https://docs.aivax.net/pt-br/docs/inference/batch/async-generations.md).

```json
{
  "instructions": "Answer in three bullet points, in English.",
  "documents": [
    {
      "type": "file",
      "file": {
        "filename": "report.pdf",
        "file_data": "https://example.com/report.pdf"
      }
    }
  ],
  "async": true
}
```

## Preços e limites

Consulte [Preços de Resumo](https://docs.aivax.net/pt-br/docs/pricing/product-pricing.md#summarization).

Downloads de arquivos remotos são limitados a **5 MB por arquivo** em todos os planos. Resumo e [Extração](https://docs.aivax.net/pt-br/docs/data-processing/extraction.md) compartilham as mesmas cotas de documentos; consulte [Limites de processamento de dados](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#data-processing).

A cota conta cada item no array `documents` da solicitação, não cada solicitação HTTP. Uma solicitação que exceda qualquer janela ativa retorna `429 Too Many Requests`.

A referência de API incorporada contém os detalhes de solicitação, resposta, autenticação e erro mantidos pelo servidor:

[API endpoint reference](https://inference.aivax.net/apidocs?embed=iframe&embed-endpoint=Summarize%20documents)
