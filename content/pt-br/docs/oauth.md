---
{title: OAuth,linkTitle: OAuth,weight: 22,group: Introduction,sourceHash: d3404293ef4249d0,aliases: [/docs/pt-br/oauth.html]}
---

# OAuth

O OAuth permite que sua aplicação use a conta AIVAX de uma pessoa para seus recursos de IA. Em vez de criar seu próprio acesso a modelos, faturamento e limites, sua aplicação pede permissão ao titular da conta, e a AIVAX lhe fornece um token de acesso limitado ao que a pessoa aprovou.

Ele foi projetado para aplicações que precisam de recursos de IA, mas não devem possuí-los: apps de desktop e mobile, plugins de editor, extensões de navegador, ferramentas de automação e produtos SaaS em que cada usuário traz sua própria conta AIVAX. O titular da conta mantém o controle sobre a conta. As solicitações feitas com o token usam os modelos, gateways de IA, coleções e saldo dessa conta, e a pessoa pode revogar o acesso a qualquer momento.

## Quando usá-lo

Use o OAuth quando a pessoa que possui a conta AIVAX não é a desenvolvedora da aplicação. Ela nunca precisa copiar uma chave de API para um produto de terceiros, e a aplicação recebe apenas as permissões de que precisa.

Use uma [chave de API privada ou pública](authentication.md#api-key-types) quando a aplicação e a conta AIVAX pertencem a você. Por exemplo, um backend que atende seus próprios usuários com sua própria conta AIVAX deve usar uma chave privada.

## Como funciona

A autorização é uma transferência pelo navegador. Sua aplicação cria uma solicitação, a pessoa a revisa no console, e a AIVAX devolve o resultado para seu callback.

1. Sua aplicação cria uma solicitação de autorização com seu nome, o motivo pelo qual precisa de acesso, as permissões que deseja e o endereço que recebe o resultado.
2. Sua aplicação envia a pessoa para o endereço de autorização retornado pela AIVAX.
3. A pessoa faz login no console da AIVAX, se necessário, revisa a solicitação e escolhe por quanto tempo o acesso dura: 1 dia, 7 dias, 90 dias ou 1 ano.
4. A AIVAX redireciona a pessoa de volta para sua aplicação com um token de acesso — ou, para [provedores verificados](#verified-providers-exchange-a-code-for-the-token), com um código de autorização de curta duração — ou com um erro se o acesso foi negado.
5. Sua aplicação chama a API da AIVAX com o token, como qualquer outra chave de API.

Provedores verificados registrados usam um fluxo de código de autorização mais rigoroso em vez de receber o token no redirecionamento. Consulte [Provedores verificados: troque um código pelo token](#verified-providers-exchange-a-code-for-the-token). O fluxo comum acima permanece inalterado para aplicações que não o utilizam.

Nenhum token de atualização é emitido. Quando o token expirar ou for revogado, inicie uma nova autorização.

## Criar uma solicitação de autorização

Use esta chamada quando sua aplicação estiver pronta para enviar uma pessoa ao console da AIVAX. Este endpoint não requer autenticação.

O endpoint documenta um período de retenção de dez minutos para solicitações pendentes, embora `expiresIn` informe 3600 segundos. Conclua a autorização em dez minutos; se a solicitação expirar antes da aprovação, crie uma nova e envie a pessoa para o novo endereço.

<script src="https://inference.aivax.net/apidocs?embed-target=Create%20OAuth%20Authorization%20Request&r=https%3A%2F%2Finference.aivax.net%2Fapidocs"></script>

### Corpo da solicitação

O corpo da solicitação contém:

- `clientName`: o nome exibido para a pessoa, de 3 a 64 caracteres.
- `reason`: por que sua aplicação precisa de acesso, de 3 a 500 caracteres e no máximo 6 linhas. Seja específico, por exemplo "Summarize your meeting notes with your AI gateways".
- `permissions`: as [permissões](#permissions) de que sua aplicação precisa.
- `returnUrl`: o endereço que recebe o resultado.
- `state` (somente provedores verificados): um valor aleatório obrigatório de 32 a 128 caracteres usando apenas caracteres base64url. Mantenha-o vinculado à sessão da pessoa em sua aplicação. A AIVAX o vincula à solicitação de autorização, o devolve no callback e verifica o mesmo valor quando o código é trocado.

### URL de retorno

O `returnUrl` deve:

- ser um endereço absoluto `http` ou `https`;
- não conter credenciais;
- não conter fragmento;
- não apontar para o console da AIVAX;
- não repetir parâmetros de consulta;
- ainda não conter `access_token`, `expires_in` ou `error` em sua consulta.

Provedores verificados têm requisitos de registro mais rigorosos: o nome exibido para a pessoa é sempre o nome do provedor registrado, substituindo o `clientName` que você envia, e o `returnUrl` deve ser o endereço de callback registrado exato via HTTPS, sem parâmetros `code` ou `state` já presentes. Uma variação do endereço registrado não é aceita.

### Resposta

A resposta contém:

- `authorizationUrl`: o endereço do console onde a pessoa aprova a solicitação.
- `expiresIn`: tempo de vida da solicitação informado, em segundos.

Cada solicitação pode ser aprovada ou negada uma vez.

## Enviar a pessoa para o console

Abra o endereço retornado no navegador da pessoa. Faça isso antes que a solicitação expire.

1. Abra `authorizationUrl` no navegador da pessoa.
2. O console pede que ela faça login quando não estiver logada e retorna à solicitação em seguida.
3. O console mostra o nome da sua aplicação, o motivo, as permissões solicitadas e o endereço de retorno completo.

## Receber o token

Seu `returnUrl` recebe a decisão como parâmetros de consulta. Trate esse callback no seu servidor e, em seguida, armazene o token como um segredo.

### Parâmetros de consulta

Após a aprovação, a AIVAX redireciona a pessoa para `returnUrl` com estes parâmetros de consulta:

- `access_token`: a chave da aplicação, começando com `sk-aiv-apk`.
- `expires_in`: o tempo de vida do token, em segundos.

Se a pessoa negar o acesso, a consulta terá `error=access_denied` em vez disso.

Parâmetros de consulta já presentes em `returnUrl` são mantidos.

### Verificar o state (fluxo padrão)

No fluxo padrão, adicione seu próprio valor aleatório de `state` quando criar a solicitação. Essa verificação confirma que o callback pertence a uma solicitação iniciada pela sua aplicação.

1. Armazene `state` na sessão da pessoa.
2. Compare-o no callback.
3. Aceite o resultado somente quando os valores coincidirem.

### Armazenar o token no servidor

O token chega em uma URL. Trate o callback como sensível:

1. Leia o token no seu servidor.
2. Armazene-o como um segredo.
3. Redirecione o navegador para um endereço sem ele.
4. Não registre URLs de callback nem envie o token para o navegador.

```javascript
app.get("/oauth/callback", async (req, res) => {
  if (!req.query.state || req.query.state !== req.session.oauthState) {
    return res.status(400).send("Invalid state.");
  }

  if (req.query.error) {
    return res.redirect("/settings?aivax=denied");
  }

  if (!req.query.access_token) {
    return res.status(400).send("Missing token.");
  }

  await saveAivaxToken(req.session.userId, {
    token: req.query.access_token,
    expiresAt: Date.now() + Number(req.query.expires_in) * 1000
  });

  res.redirect("/settings?aivax=connected");
});
```

## Provedores verificados: troque um código pelo token

Este fluxo é para provedores verificados registrados. Ele mantém o token de acesso fora do redirecionamento do navegador: o callback recebe um código de curta duração, e somente o seu servidor troca esse código pelo token.

### Criar a solicitação a partir do seu servidor

Envie o segredo do provedor somente a partir do seu servidor, nunca de um navegador, pacote de cliente, log ou repositório público. Envie-o no cabeçalho `X-OAuth-Provider-Secret` quando criar a solicitação de autorização com `POST /api/v1/auth/oauth`, usando o mesmo corpo de solicitação do fluxo comum mais o `state` obrigatório descrito acima. O navegador recebe apenas o `authorizationUrl` retornado; envie a pessoa para esse endereço como no fluxo comum.

### Receber o código

Após a aprovação, a AIVAX redireciona a pessoa para o callback HTTPS registrado exato com:

- `code`: um código de autorização de uso único que expira após 60 segundos;
- `state`: o mesmo valor de `state` vinculado à solicitação de autorização e à sessão em sua aplicação.

Se a pessoa negar o acesso, o callback terá `error` e o mesmo `state` em vez de um código. Verifique se o `state` retornado corresponde ao valor armazenado para a sessão antes de fazer qualquer outra coisa e não troque um callback que contenha um erro.

### Trocar o código no seu servidor

Troque o código prontamente, a partir do seu servidor, com `POST /api/v1/auth/oauth/token`. Envie o mesmo cabeçalho `X-OAuth-Provider-Secret` e um corpo JSON com `code` e `state`:

<script src="https://inference.aivax.net/apidocs?embed-target=Exchange%20OAuth%20Authorization%20Code&r=https%3A%2F%2Finference.aivax.net%2Fapidocs"></script>

```javascript
const response = await fetch("https://inference.aivax.net/api/v1/auth/oauth/token", {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
    "X-OAuth-Provider-Secret": process.env.AIVAX_OAUTH_PROVIDER_SECRET
  },
  body: JSON.stringify({ code, state })
});

if (!response.ok) {
  throw new Error("Authorization failed. Start a new login.");
}

const { data } = await response.json();
await saveAivaxToken(req.session.userId, {
  token: data.access_token,
  tokenType: data.token_type,
  expiresAt: Date.now() + data.expires_in * 1000
});
```

O objeto `data` da resposta contém `data.access_token`, `data.token_type` (`Bearer`) e `data.expires_in`. Armazene o token como um segredo no seu servidor e use-o conforme descrito abaixo. Se o código tiver expirado, já tiver sido usado ou o `state` não corresponder, inicie uma nova autorização em vez de tentar a troca novamente.

## Usar o token

Envie o token como qualquer outra chave de API, de preferência no cabeçalho `Authorization`. Para SDKs compatíveis com OpenAI, passe-o como a chave de API e defina a URL base como `https://inference.aivax.net/v1`.

```python
from openai import OpenAI

client = OpenAI(
    base_url="https://inference.aivax.net/v1",
    api_key="<ACCESS_TOKEN>"
)
```

O uso feito com o token é cobrado da conta que autorizou sua aplicação. Cada chave de aplicação pode chamar `GET /api/v1/accounts` para ler o identificador da conta, o nome e o e-mail, para que sua aplicação possa mostrar a qual conta está conectada.

Uma solicitação que precisa de uma permissão que o token não possui retorna `403 Forbidden`, e a mensagem de erro indica as permissões ausentes. Um token revogado ou expirado retorna `401 Unauthorized`; peça à pessoa para se conectar novamente.

## Permissões

Solicite apenas o que sua aplicação usa. O console mostra cada permissão para a pessoa antes que ela a aprove.

- `InferenceText`: conclusões de chat com modelos e gateways de IA.
- `InferenceGenerations`: gerações de imagem, fala, transcrição, decisão, extração e outras gerações.
- `InferenceRealtime`: sessões de voz em tempo real.
- `ResourcesRead`: ler gateways de IA, clientes de chat, batch, skills, arquivos de sandbox de shell e outros recursos, e listar modelos.
- `ResourcesWrite`: criar, editar e excluir esses recursos.
- `RagRead`: busca semântica e leitura de documentos de coleções RAG.
- `RagWrite`: criar, editar e excluir coleções e documentos RAG.
- `ManagementAnalytics`: ler informações de saldo, consumo e faturamento.
- `Account`: pagamentos, assinaturas, alterações de plano, notificações e outras operações em nível de conta.
- `WebUtilities`: busca na web e obtenção de URLs.
- `AccountRole`: somente provedores verificados, e apenas quando o registro do provedor permite essa concessão; uma solicitação sem essa permissão é rejeitada. Ela concede acesso a informações adicionais protegidas da conta: `GET /api/v1/accounts` inclui o booleano `isAdmin`, que informa se o titular da conta possui uma conta de administrador. Sem a concessão, o campo é omitido por completo, portanto um campo ausente significa "não concedido", não `false`. É apenas informativo e não concede acesso de administrador à API.

`ManagementKeys` não pode ser solicitado, portanto chaves de aplicação nunca podem listar, criar ou excluir chaves de API nem gerenciar as credenciais da conta.

## Revogar o acesso

O titular da conta revoga uma aplicação a partir do console. Use esta seção para dizer a ele onde revisar ou remover o acesso.

Em **Minha conta**, **Aplicações autorizadas**, o titular da conta pode ver:

- cada aplicação autorizada;
- suas permissões;
- sua expiração;
- seu último uso.

Revogar uma aplicação invalida o token imediatamente.
