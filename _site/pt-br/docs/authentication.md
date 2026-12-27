Source: https://docs.aivax.net/pt-br/docs/authentication.html

# Autenticação

A AIVAX autentica solicitações de API com chaves de API da conta. Uma chave de login é uma credencial separada e só abre o console.

A AIVAX aceita chaves de API via:

- `Authorization: Bearer <API_KEY>` (recomendado para chamadas de servidor para servidor)
- `Authorization: Basic <BASE64_USERNAME_COLON_API_KEY>`
- `x-api-key: <API_KEY>`
- `?api-key=<API_KEY>` (use apenas quando um cliente ou integração não puder enviar cabeçalhos, pois URLs podem ser registradas por proxies, navegadores e ferramentas de monitoramento)

## Tipos de chave de API

Um tipo de chave decide quais rotas o chamador pode usar. Escolha-o a partir de onde o código é executado e de quem é o proprietário da conta.

Se o seu código é executado no seu servidor, use uma chave privada e mantenha-a fora de pacotes de cliente, registros e repositórios públicos. Se o seu código é executado em um navegador ou em outro ambiente em que o usuário final pode inspecionar a chave, use uma chave pública, que é limitada a rotas projetadas para acesso público. Chaves de aplicativo são um terceiro tipo: um titular da conta as aprova para um aplicativo de terceiros por meio de [OAuth](https://docs.aivax.net/pt-br/docs/oauth.md).

| Tipo | Prefixo | Uso pretendido | Acesso |
| --- | --- | --- | --- |
| Chave privada | `sk-aiv-acc` | Integrações do lado do servidor e chamadas administrativas à API. | Todas as APIs de conta autenticadas, exceto gerenciamento de chaves de API e credenciais. |
| Chave pública | `pk-aiv-` | Chamadas restritas do lado do cliente. | Inferência de texto, gerações e recuperação RAG. |
| Chave de aplicativo | `sk-aiv-apk` | Aplicativos de terceiros autorizados pelo titular da conta. | As permissões aprovadas por meio de [OAuth](https://docs.aivax.net/pt-br/docs/oauth.md), além da identidade da conta. |

Cada tipo de chave concede um conjunto fixo de permissões, e cada rota requer algumas delas. Uma solicitação cuja chave não possui uma permissão exigida pela rota retorna `403 Forbidden`, e a mensagem de erro indica as permissões ausentes.

### Chaves privadas

Use uma chave privada para serviços de back-end, gerenciamento de conta, listagem de modelos, gerenciamento de coleções, operações em lote e qualquer fluxo que precise de toda a superfície de ferramentas do gateway.

Chaves privadas não podem listar, criar ou excluir chaves de API, rotacionar o salt da conta, gerenciar autenticadores ou redefinir a chave de login. Use o painel para essas operações.

Para uma primeira solicitação do lado do servidor, continue com [Faça sua primeira solicitação](https://docs.aivax.net/pt-br/docs/overview.md#make-your-first-request).

### Chaves públicas

Use uma chave pública apenas para rotas projetadas para acesso público. Uma chave pública pode chamar:

- conclusões de chat;
- os endpoints `/api/v1/generations/*`;
- busca semântica RAG;
- geração de respostas RAG.

Uma chave pública não pode:

- ler ou alterar recursos da conta;
- abrir sessões de voz;
- usar os endpoints de busca na web e de recuperação.

Quando uma chave pública chama conclusões de chat:

- O `model` deve ser um UUID completo do AI Gateway; chamadas diretas a modelos integrados e pesquisa por slug do gateway não estão disponíveis.
- Fontes MCP, funções de protocolo, ferramentas integradas, Bash, habilidades e outras opções avançadas são removidas da solicitação.
- Apenas estes parâmetros de solicitação são aceitos: `model`, `messages`, `prompt`, `temperature`, `top_p`, `top_k`, `seed`, `tools`, `reasoning_effort`, `max_completion_tokens`, `conversation_token`, `idempotency_key` e `stream`.
- Limites de taxa de solicitação e de tokens são aplicados tanto globalmente por chave quanto por endereço remoto. Consulte [Chaves de API públicas](https://docs.aivax.net/pt-br/docs/pricing/plans-and-limits.md#public-api-keys) para os valores atuais.

Se você está expondo uma experiência de navegador ou widget para usuários finais, revise [Clientes de Chat](https://docs.aivax.net/pt-br/docs/inference/chat-clients/overview.md) antes de decidir se uma chave pública é o limite adequado.

### Chaves de aplicativo

Use uma chave de aplicativo quando um aplicativo de terceiros deve chamar a AIVAX com a permissão do titular da conta. A chave recebe as permissões aprovadas por meio de [OAuth](https://docs.aivax.net/pt-br/docs/oauth.md), além da identidade da conta. Consulte [Autorização OAuth](#oauth-authorization) para a versão resumida e [OAuth](https://docs.aivax.net/pt-br/docs/oauth.md) para o fluxo completo.

## Gerenciar chaves

Crie e revogue chaves de API em **Minha conta → Chaves de API** no painel da AIVAX. A coluna **ID** permite copiar o identificador da chave sem expor a própria chave. **Uso** mostra as cobranças faturáveis atribuídas à chave em USD nas últimas 24 horas e no mês civil atual. Cobranças não atribuídas à chave não são incluídas.

As chaves pertencem a uma conta e podem ter um rótulo, data de expiração e tipo. Chaves expiradas são rejeitadas.

Crie chaves separadas para aplicativos separados. Se uma integração for comprometida, você pode revogar apenas aquela chave sem afetar outros serviços. Use rótulos para identificar o proprietário e o aplicativo de cada chave e datas de expiração para planejar renovações.

## Alertas de segurança

A AIVAX envia um alerta por e-mail e uma notificação no console quando detecta um login ou uso de chave de API de um país incomum, ou um pico incomum no consumo. Verifique os detalhes do alerta para confirmar se a atividade foi sua.

Se você não reconhecer a atividade:

1. Revogue as chaves de API afetadas em **Minha conta → Chaves de API**.
2. [Redefina a chave de login](#reset-the-login-key-in-security) e revise os autenticadores em **Minha conta → Segurança**.
3. Entre em contato com o [suporte da AIVAX](https://aivax.net/contact/).

## Autorização OAuth

O OAuth permite que um aplicativo de terceiros peça a um titular de conta da AIVAX uma chave de aplicativo em vez de pedir que ele copie uma chave de API. Use-o quando a pessoa que possui a conta não é a desenvolvedora do aplicativo.

O titular da conta revisa a solicitação no console, escolhe por quanto tempo o acesso dura e pode revogá-lo a qualquer momento. Consulte [OAuth](https://docs.aivax.net/pt-br/docs/oauth.md) para o fluxo completo, permissões e tratamento de callback.

## Enviar uma chave com autenticação Bearer

Use este padrão quando um SDK compatível com OpenAI deve chamar a AIVAX. Passe a chave da AIVAX como a chave de API do SDK e defina a URL base como `https://inference.aivax.net/v1`.

```python
from openai import OpenAI

client = OpenAI(
    base_url="https://inference.aivax.net/v1",
    api_key="<AIVAX_API_KEY>"
)
```

## Autenticação de hook

A autenticação de hook permite que seu serviço verifique solicitações de saída da AIVAX. Use-a para workers do AI Gateway e funções de protocolo do lado do servidor.

Esta é a direção inversa da autenticação normal de API: a AIVAX chama seu serviço, e seu serviço verifica se a solicitação vem da configuração da sua conta usando `X-Request-Nonce`.

Se a sua conta tiver uma chave de hook, a AIVAX envia:

```text
X-Request-Nonce: <BCrypt hash>
```

O nonce é um hash BCrypt derivado da chave de hook da conta. Valide o cabeçalho verificando a chave de hook em texto simples armazenada em relação ao hash. Se a conta não tiver uma chave de hook, o cabeçalho não é enviado.

Rotacionar a chave de hook invalida os segredos de validação existentes de workers e integrações.

### Exemplo em C#

```csharp
using BCrypt.Net;

var nonce = request.Headers["X-Request-Nonce"];
var hookKey = Environment.GetEnvironmentVariable("AIVAX_HOOK_SECRET");

if (nonce is null || hookKey is null)
{
    return Results.Unauthorized();
}

if (!BCrypt.Net.BCrypt.Verify(hookKey, nonce, enhancedEntropy: false))
{
    return Results.Forbid();
}
```

### Exemplo em Python

```python
import os
import bcrypt
from flask import abort, request

nonce = request.headers.get("X-Request-Nonce")
hook_key = os.getenv("AIVAX_HOOK_SECRET")

if nonce is None or hook_key is None:
    abort(401)

if not bcrypt.checkpw(hook_key.encode("utf-8"), nonce.encode("utf-8")):
    abort(403)
```

### Exemplo em JavaScript

```javascript
import bcrypt from "bcrypt";

const nonce = req.header("X-Request-Nonce");
const hookKey = process.env.AIVAX_HOOK_SECRET;

if (!nonce || !hookKey) {
  return res.sendStatus(401);
}

if (!(await bcrypt.compare(hookKey, nonce))) {
  return res.sendStatus(403);
}
```

## Entrada no console

O console em `console.aivax.net` faz login com a chave de login enviada por e-mail quando a conta é criada. Use esta seção quando precisar abrir o console, adicionar um autenticador ou recuperar uma chave de login.

Uma chave de login não é uma chave de API. Ela só abre uma sessão no console. As chaves de API continuam chamando a API sem uma chave de login ou código de autenticador.

### Autenticação de dois fatores

Titulares de conta podem adicionar um ou mais aplicativos autenticadores em **Minha conta**, **Segurança**. Use um autenticador quando o login no console deve exigir um código atual, além da chave de login.

1. Adicione um ou mais aplicativos autenticadores em **Minha conta**, **Segurança**.
2. Confirme o código de seis dígitos desse aplicativo. O código QR e o segredo são exibidos apenas enquanto esse código é confirmado.
3. Após a confirmação, o segredo não pode ser visualizado novamente.

Quando pelo menos um autenticador é confirmado:

- O login no console pede um código atual de seis dígitos.
- Alternar para essa conta salva pede um código atual de seis dígitos.
- `POST /api/v1/auth/login` aceita um `totpCode` opcional.
- Se a chave de login for válida e o código estiver ausente, a resposta contém `requiresTwoFactor: true` e não cria uma sessão.
- Envie a mesma chave de login novamente com `totpCode`.

Remover o último autenticador desativa o prompt. Desativar a autenticação de dois fatores sem um código atual é tratado pelo [suporte da AIVAX](https://aivax.net/contact/).

### Recuperar acesso

A página de login vincula ao suporte da conta. Use estes caminhos quando o titular da conta não consegue fazer login.

#### Recuperar chave de login

**Recuperar chave de login** pede o e-mail de registro. Quando o e-mail pertence a uma conta, a mensagem contém:

- um link de login único;
- um link para redefinir a chave de login.

Ambos os links expiram em uma hora.

- O link de login ainda pede um código de autenticador quando a autenticação de dois fatores está ativada.
- O link de redefinição cria uma nova chave de login, envia-a por e-mail e desconecta a conta de todas as sessões do console.
- O link de redefinição não desativa a autenticação de dois fatores nem revoga chaves de API.

#### Desativar autenticação de dois fatores ou e-mail de registro indisponível

Se você precisar desativar a autenticação de dois fatores, ou se o e-mail de registro não estiver mais disponível, entre em contato com o [suporte da AIVAX](https://aivax.net/contact/).

#### Redefinir a chave de login em Segurança

Redefinir a chave de login em **Segurança** pede confirmação e, em seguida, faz a mesma rotação:

- Uma nova chave é enviada por e-mail.
- As sessões do console são desconectadas.
- O login salvo do navegador é limpo.

As chaves de API continuam funcionando.
