---
{title: OAuth,linkTitle: OAuth,weight: 22,group: Introduction}
---

# OAuth

OAuth lets your application use a person's AIVAX account for its AI features. Instead of building your own model access, billing and limits, your application asks the account holder for permission, and AIVAX gives it an access token limited to what the person approved.

It is designed for applications that need AI resources but should not own them: desktop and mobile apps, editor plugins, browser extensions, automation tools and SaaS products where each user brings their own AIVAX account. The account holder keeps control of the account. Requests made with the token use that account's models, AI gateways, collections and balance, and the person can revoke the access at any time.

## When to use it

Use OAuth when the person who owns the AIVAX account is not the developer of the application. They never have to copy an API key into a third-party product, and the application receives only the permissions it needs.

Use a [private or public API key](authentication.md#api-key-types) when the application and the AIVAX account belong to you. For example, a backend that serves your own users with your own AIVAX account should use a private key.

## How it works

Authorization is a browser handoff. Your application creates a request, the person reviews it in the console, and AIVAX returns the result to your callback.

1. Your application creates an authorization request with its name, the reason it needs access, the permissions it wants and the address that receives the result.
2. Your application sends the person to the authorization address returned by AIVAX.
3. The person signs in to the AIVAX console if needed, reviews the request and chooses how long the access lasts: 1 day, 7 days, 90 days or 1 year.
4. AIVAX redirects the person back to your application with an access token — or, for [verified providers](#verified-providers-exchange-a-code-for-the-token), with a short-lived authorization code — or with an error if access was denied.
5. Your application calls the AIVAX API with the token, like any other API key.

Registered verified providers use a stricter authorization code flow instead of receiving the token in the redirect. See [Verified providers: exchange a code for the token](#verified-providers-exchange-a-code-for-the-token). The common flow above is unchanged for applications that do not use it.

No refresh token is issued. When the token expires or is revoked, start a new authorization.

## Create an authorization request

Use this call when your application is ready to send a person to the AIVAX console. This endpoint does not require authentication.

The endpoint documents a ten-minute retention period for pending requests, even though `expiresIn` reports 3600 seconds. Complete authorization within ten minutes; if the request expires before approval, create a new one and send the person to the new address.

<script src="https://inference.aivax.net/apidocs?embed-target=Create%20OAuth%20Authorization%20Request&r=https%3A%2F%2Finference.aivax.net%2Fapidocs"></script>

### Request body

The request body has:

- `clientName`: the name shown to the person, from 3 to 64 characters.
- `reason`: why your application needs access, from 3 to 500 characters and at most 6 lines. Be specific, for example "Summarize your meeting notes with your AI gateways".
- `permissions`: the [permissions](#permissions) your application needs.
- `returnUrl`: the address that receives the result.
- `state` (verified providers only): a required random value from 32 to 128 characters using only base64url characters. Keep it bound to the person's session in your application. AIVAX binds it to the authorization request, returns it in the callback, and verifies the same value when the code is exchanged.

### Return URL

The `returnUrl` must:

- be an absolute `http` or `https` address;
- contain no credentials;
- contain no fragment;
- not point to the AIVAX console;
- not repeat query parameters;
- not already contain `access_token`, `expires_in` or `error` in its query.

Verified providers have stricter registration requirements: the name shown to the person is always the registered provider name, replacing the `clientName` you send, and `returnUrl` must be the exact registered callback address over HTTPS, without `code` or `state` parameters already present. A variation of the registered address is not accepted.

### Response

The response has:

- `authorizationUrl`: the console address where the person approves the request.
- `expiresIn`: reported request lifetime in seconds.

Each request can be approved or denied once.

## Send the person to the console

Open the returned address in the person's browser. Do this before the request expires.

1. Open `authorizationUrl` in the person's browser.
2. The console asks them to sign in when they are not signed in, and returns to the request afterwards.
3. The console shows your application name, the reason, the requested permissions and the full return address.

## Receive the token

Your `returnUrl` receives the decision as query parameters. Handle that callback on your server, then store the token as a secret.

### Query parameters

After approval, AIVAX redirects the person to `returnUrl` with these query parameters:

- `access_token`: the application key, starting with `sk-aiv-apk`.
- `expires_in`: the token lifetime, in seconds.

If the person denies access, the query has `error=access_denied` instead.

Query parameters already present in `returnUrl` are kept.

### Check state (standard flow)

In the standard flow, add your own random `state` value when you create the request. This check confirms that the callback belongs to a request your application started.

1. Store `state` in the person's session.
2. Compare it in the callback.
3. Accept the result only when the values match.

### Store the token on the server

The token arrives in a URL. Treat the callback as sensitive:

1. Read the token on your server.
2. Store it as a secret.
3. Redirect the browser to an address without it.
4. Do not log callback URLs or send the token to the browser.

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

## Verified providers: exchange a code for the token

This flow is for registered verified providers. It keeps the access token out of the browser redirect: the callback receives a short-lived code, and only your server exchanges that code for the token.

### Create the request from your server

Send the provider secret only from your server, never from a browser, client bundle, log or public repository. Send it in the `X-OAuth-Provider-Secret` header when you create the authorization request with `POST /api/v1/auth/oauth`, using the same request body as the common flow plus the required `state` described above. The browser receives only the returned `authorizationUrl`; send the person to that address as in the common flow.

### Receive the code

After approval, AIVAX redirects the person to the exact registered HTTPS callback with:

- `code`: a single-use authorization code that expires after 60 seconds;
- `state`: the same `state` value bound to the authorization request and to the session in your application.

If the person denies access, the callback has `error` and the same `state` instead of a code. Verify that the returned `state` matches the value stored for the session before doing anything else, and do not exchange a callback that carries an error.

### Exchange the code on your server

Exchange the code promptly, from your server, with `POST /api/v1/auth/oauth/token`. Send the same `X-OAuth-Provider-Secret` header and a JSON body with `code` and `state`:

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

The response `data` object has `data.access_token`, `data.token_type` (`Bearer`) and `data.expires_in`. Store the token as a secret on your server and use it as described below. If the code has expired, was already used, or the `state` does not match, start a new authorization instead of retrying the exchange.

## Use the token

Send the token like any other API key, preferably in the `Authorization` header. For OpenAI-compatible SDKs, pass it as the API key and set the base URL to `https://inference.aivax.net/v1`.

```python
from openai import OpenAI

client = OpenAI(
    base_url="https://inference.aivax.net/v1",
    api_key="<ACCESS_TOKEN>"
)
```

Usage made with the token is charged to the account that authorized your application. Every application key can call `GET /api/v1/accounts` to read the account identifier, name and e-mail, so your application can show which account it is connected to.

A request that needs a permission the token does not have returns `403 Forbidden`, and the error message names the missing permissions. A revoked or expired token returns `401 Unauthorized`; ask the person to connect again.

## Permissions

Request only what your application uses. The console shows each permission to the person before they approve it.

- `InferenceText`: chat completions with models and AI gateways.
- `InferenceGenerations`: image, speech, transcription, decision, extraction and other generations.
- `InferenceRealtime`: realtime voice sessions.
- `ResourcesRead`: read AI gateways, chat clients, batch, skills, shell sandbox files and other resources, and list models.
- `ResourcesWrite`: create, edit and delete those resources.
- `RagRead`: semantic search and reading documents of RAG collections.
- `RagWrite`: create, edit and delete RAG collections and documents.
- `ManagementAnalytics`: read balance, consumption and billing information.
- `Account`: payments, subscriptions, plan changes, notifications and other account-level operations.
- `WebUtilities`: web search and URL fetching.
- `AccountRole`: verified providers only, and only when the provider registration allows this grant; a request without that allowance is rejected. It grants access to additional protected account information: `GET /api/v1/accounts` includes the boolean `isAdmin`, which reports whether the account holder has an administrator account. Without the grant the field is omitted entirely, so a missing field means "not granted", not `false`. It is informational only and does not grant administrator access to the API.

`ManagementKeys` cannot be requested, so application keys can never list, create or delete API keys or manage the account credentials.

## Revoke access

The account holder revokes an application from the console. Use this section to tell them where to review or remove access.

In **My account**, **Authorized applications**, the account holder can see:

- every authorized application;
- its permissions;
- its expiration;
- its last use.

Revoking an application invalidates the token immediately.
