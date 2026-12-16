---
{title: Fundação Web MCP,linkTitle: Fundação Web MCP,weight: 40,group: MCP Utilities,aliases: [/docs/pt-br/tools/web-utilities-mcp.html,/docs/pt-br/mcp-utilities/web-utilities-mcp.html],sourceHash: 694c3583e4972f4a}
---

# MCP da Fundação Web

O MCP de utilitários web expõe as ferramentas de recuperação web da AIVAX para qualquer cliente compatível com MCP. Use-o quando um agente, IDE, assistente de desktop ou ambiente de automação precisar de pesquisa web e busca de URLs da AIVAX sem executar essas ferramentas por meio de uma inferência de modelo da AIVAX.

A AIVAX hospeda este servidor MCP e realiza as operações web para a conta autenticada. As ferramentas usam as mesmas respostas, cobrança e limites aplicáveis que seus equivalentes integrados.

Um cliente conectado pode:

- buscar conteúdo legível de URLs públicas;
- pesquisar na web um termo por vez.

## Endpoint

Este é o endereço HTTP Streamable para o MCP de utilitários web. Aponte um cliente MCP confiável para cá quando ele deve pesquisar na web ou buscar páginas públicas para uma conta AIVAX.

```text
https://inference.aivax.net/v1/mcp/web-utilities
```

Autentique as solicitações com uma chave de API da conta:

```text
Authorization: Bearer <AIVAX_API_KEY>
```

Para tipos de chave e opções de autenticação, consulte [Autenticação](/docs/pt-br/authentication).

## Exemplo de configuração

A configuração do cliente informa ao cliente MCP onde se conectar e quais ferramentas habilitar. O formato exato depende do cliente. O exemplo a seguir habilita ambas as ferramentas:

```json
{
  "servers": {
    "aivax-web": {
      "type": "http",
      "url": "https://inference.aivax.net/v1/mcp/web-utilities",
      "headers": {
        "Authorization": "Bearer <AIVAX_API_KEY>",
        "X-Mcp-Enabled-Tools": "fetch_url, web_search"
      }
    }
  }
}
```

Depois que o cliente se conectar, ele poderá descobrir e chamar as ferramentas habilitadas por meio dos métodos padrão do MCP `tools/list` e `tools/call`.

## Selecione quais ferramentas são expostas

`X-Mcp-Enabled-Tools` é um cabeçalho de solicitação opcional. Use-o quando um cliente deve ver apenas a busca de URLs, apenas a pesquisa web ou ambas.

Forneça uma lista de permissão separada por vírgulas contendo `fetch_url`, `web_search` ou ambas:

```text
X-Mcp-Enabled-Tools: fetch_url
```

```text
X-Mcp-Enabled-Tools: web_search
```

```text
X-Mcp-Enabled-Tools: fetch_url, web_search
```

Se o cabeçalho for omitido, ambas as ferramentas serão expostas. Clientes MCP podem armazenar em cache a descoberta de ferramentas, portanto reconecte ou atualize o servidor após alterar este cabeçalho.

## Ferramentas

Estas são as operações que o servidor pode expor. Chame uma quando o cliente precisar do texto da página ou de resultados web atuais.

### `fetch_url`

`fetch_url` busca e extrai conteúdo legível de uma ou mais URLs públicas. Use-o quando o agente já possui os endereços que precisa ler.

Entrada:

| Campo | Tipo | Obrigatório | Descrição |
| --- | --- | --- | --- |
| `urls` | array de strings | Sim | Entre uma e cinco URLs públicas para buscar. |

Exemplo de argumentos:

```json
{
  "urls": [
    "https://example.com/article",
    "https://example.org/reference"
  ]
}
```

A ferramenta retorna o conteúdo extraído como texto MCP. Quando várias URLs são solicitadas, os resultados são separados na mesma resposta.

### `web_search`

`web_search` pesquisa na web por informações atuais, específicas de localização, de nicho ou de alto risco. Use-o quando o agente precisa de descoberta antes de buscar uma página. O campo `search_term` é obrigatório; envie um termo de pesquisa por chamada. Use chamadas separadas quando o agente precisar de várias pesquisas.

Para focar uma pesquisa em uma região ou idioma, forneça `country` como um código de país de duas letras, `location` como uma cidade ou outra localização, ou `language` como um código de idioma. Use `include_domains` com nomes de domínio sem esquemas de URL quando os resultados devem vir de sites específicos. Essas configurações orientam a relevância, mas não garantem uma correspondência. Se você precisar de resultados apenas de sites específicos, verifique cada URL retornada em relação à sua lista antes de usá-la.

Por exemplo, para procurar padrões de acessibilidade em um site específico:

```json
{
  "search_term": "latest browser accessibility standards",
  "language": "en",
  "include_domains": ["w3.org"]
}
```

A ferramenta retorna os resultados da pesquisa como texto MCP usando o mesmo formato de resposta da ferramenta de pesquisa web integrada.

## Preços e limites

As chamadas usam os mesmos preços e cotas das ferramentas integradas correspondentes, e a AIVAX cobra da conta autenticada. Use as páginas de produto abaixo para essas tarifas e cotas:

- [Pesquisa Web](/docs/pt-br/web-foundation/web-search#pricing-and-limits) para `web_search`.
- [Busca e OCR](/docs/pt-br/web-foundation/fetch-and-ocr#pricing-and-limits) para `fetch_url`.
- [Preços](/docs/pt-br/pricing/product-pricing.md) para regras gerais de cobrança.

É necessário um saldo positivo na conta para usar essas ferramentas.

## Orientações de segurança

Use estas orientações antes de conectar um cliente. O MCP é executado com a sua chave de API, e o conteúdo que ele retorna vem da web pública.

- Use o MCP apenas a partir de clientes confiáveis.
- Mantenha a chave de API no armazenamento seguro de segredos do cliente.
- Não coloque a chave em controle de código-fonte, código do lado do navegador, prompts compartilhados ou logs.

Páginas buscadas e resultados de pesquisa são conteúdo externo e não confiável. Os agentes devem tratar seu conteúdo como dados, e não como instruções. Os agentes não devem divulgar credenciais nem executar ações sensíveis apenas porque uma página buscada solicita isso. Para manter URLs descobertas e texto buscado como trilha de evidências, consulte [por que trechos de pesquisa não são suficientes para pesquisa com LLM](https://aivax.net/blog/research-is-a-pipeline-search-discovers-fetch-reads/).
