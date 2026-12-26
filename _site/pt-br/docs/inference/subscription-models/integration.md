Source: https://docs.aivax.net/pt-br/docs/inference/subscription-models/integration.html

# Integração com harness

Agentes de codificação e outros harnesses acessam modelos de assinatura por meio da mesma API Chat Completions compatível com OpenAI usada por todos os modelos AIVAX. Nenhuma configuração extra é necessária do lado da AIVAX: crie uma [chave de API](https://docs.aivax.net/pt-br/docs/authentication.md), aponte o harness para `https://inference.aivax.net/v1` e use um nome de modelo `@aivax-subscription/`.

Use `https://direct.inference.aivax.net/v1` quando o harness executar loops longos de ferramentas ou janelas de contexto grandes e você preferir evitar timeouts de requisição do gateway. O modelo entregue e o consumo de cota são idênticos; apenas o host muda.

```text
Base URL:  https://inference.aivax.net/v1
API key:   <AIVAX_API_KEY>
Model:     @aivax-subscription/kimi-k3.1-pro
```

Todo modelo de assinatura:

- tem um orçamento de entrada e um orçamento de saída por geração que, juntos, formam a janela de contexto total; consulte [limites de contexto e saída](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md#pricing-and-limits);
- aceita os esforços de raciocínio `max`, `high` e `low` (MiniMax M3.1 Flash e MiniMax M4 também aceitam `xhigh` e `medium`);
- é identificado a partir de `flags.isSubscription` ou `_details.provider_model.subscription`.

Para configuração manual, use o limite de entrada informado pelo modelo no catálogo (consulte [Limites de contexto e saída](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md#pricing-and-limits)) para campos que contam apenas a entrada. Para campos que contam entrada e saída juntas, use a janela de contexto total do modelo no catálogo. Os exemplos abaixo usam 500000 e 32000 como valores iniciais; defina cada campo com o limite informado do modelo selecionado. Uma configuração menor de contexto ou saída em um cliente ainda pode ser usada se você quiser que ele compacte mais cedo ou gere menos.

Consulte [Modelos de assinatura](https://docs.aivax.net/pt-br/docs/inference/subscription-models/overview.md) para a lista completa. Para usar o endpoint a partir de um SDK, consulte [Autenticação](https://docs.aivax.net/pt-br/docs/authentication.md). Para declará-lo como um AI Gateway, consulte [AI Gateways](https://docs.aivax.net/pt-br/docs/inference/ai-gateways/concepts.md).

## Avi

O Avi é um cliente desktop da AIVAX com um provedor AIVAX dedicado, portanto o endpoint e a lista de modelos já estão registrados.

1. Abra **Settings**, depois **AIVAX**, e entre com sua conta, via OAuth ou com uma chave de API.
2. No composer, abra o seletor de modelos e escolha uma entrada do provedor **AIVAX**.

Modelos de assinatura aparecem no seletor junto com o restante do catálogo, e seu consumo é relatado por `/usage` como uma fonte de assinatura AIVAX em vez de um débito de saldo. Como o Avi lê nomes de modelos, limites de contexto, capacidades e esforços de raciocínio do catálogo público, uma entrada não precisa de configuração manual.

## Codex

O Codex CLI usa a [OpenAI Responses API](https://docs.aivax.net/pt-br/docs/inference/transports/responses.md), que a AIVAX serve em `/v1/responses`. Declare a AIVAX como provedor em `~/.codex/config.toml`:

```toml
model_provider = "aivax"
model = "@aivax-subscription/kimi-k3.1-pro"
model_context_window = 500000

[model_providers.aivax]
name = "AIVAX"
base_url = "https://inference.aivax.net/v1"
env_key = "AIVAX_API_KEY"
wire_api = "responses"
supports_websockets = false
```

Selecione o modelo com `codex --model "@aivax-subscription/glm-5.3"`, com `-c model=...` ou com `/model` na TUI.

O Codex não conhece os modelos AIVAX, portanto defina `model_context_window` você mesmo e espere um aviso de metadados no seletor; forneça `model_catalog_json` se quiser a lista pré-preenchida. O endpoint não tem estado e suporta apenas ferramentas de função: ferramentas hospedadas, como busca na web, e outros tipos de ferramenta (`custom`, `namespace`) são ignorados.

## Claude Code

O Claude Code CLI tem como alvo a [Anthropic Messages API](https://docs.aivax.net/pt-br/docs/inference/transports/messages.md), que a AIVAX serve em `/v1/messages`. Aponte o Claude Code para a AIVAX por meio do bloco `env` de `~/.claude/settings.json` ou por meio das mesmas variáveis exportadas no seu shell:

```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://inference.aivax.net",
    "ANTHROPIC_AUTH_TOKEN": "<AIVAX_API_KEY>",
    "ANTHROPIC_MODEL": "@aivax-subscription/kimi-k3.1-pro",
    "ANTHROPIC_DEFAULT_OPUS_MODEL": "@aivax-subscription/kimi-k3.1-pro",
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "@aivax-subscription/glm-5.3",
    "ANTHROPIC_DEFAULT_HAIKU_MODEL": "@aivax-subscription/glm-5.3-flash",
    "CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC": "1",
    "CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS": "1"
  }
}
```

`ANTHROPIC_BASE_URL` não leva o sufixo `/v1`, porque o Claude Code anexa os caminhos da Anthropic por conta própria. `ANTHROPIC_AUTH_TOKEN` deve ser definido com um valor não vazio, caso contrário o Claude Code abre a tela de login; use `/status` para confirmar a URL base e a origem da credencial.

A descoberta de modelos do gateway mantém apenas nomes de modelos contendo `claude` ou `anthropic`, portanto os nomes `@aivax-subscription/` devem ser definidos explicitamente por meio das variáveis acima. Mantenha o alias Haiku apontando também para um modelo de assinatura, porque títulos de sessão e outras tarefas em segundo plano o utilizam. Apenas ferramentas do cliente são suportadas: ferramentas de servidor da Anthropic, como a busca na web usada pela ferramenta WebSearch, são ignoradas.

## OpenCode

Declare um provedor personalizado em `~/.config/opencode/opencode.json` (ou no `opencode.json` do projeto):

```json
{
  "$schema": "https://opencode.ai/config.json",
  "model": "aivax/glm-5.3",
  "providers": {
    "aivax": {
      "name": "AIVAX",
      "package": "@opencode/ai/providers/openai-compatible",
      "settings": {
        "baseURL": "https://inference.aivax.net/v1",
        "apiKey": "{env:AIVAX_API_KEY}"
      },
      "models": {
        "glm-5.3": {
          "modelID": "@aivax-subscription/glm-5.3",
          "name": "GLM 5.3",
          "capabilities": { "tools": true, "input": ["text"], "output": ["text"] },
          "limit": { "context": 500000, "output": 32000 }
        }
      }
    }
  }
}
```

Provedores personalizados devem listar seus modelos, porque a descoberta automática cobre apenas os provedores locais integrados. Use uma chave curta como `glm-5.3` e coloque o nome real da AIVAX em `modelID`, para que a referência de runtime permaneça `aivax/glm-5.3` e a requisição carregue o modelo de assinatura. A chave do provedor se torna o prefixo do modelo: `opencode run --model aivax/glm-5.3`, ou escolha em `/models`.

Se uma requisição falhar na contabilidade de uso em streaming, adicione `"compatibility": { "streamUsage": false }` ao provedor.

## VSCode

O VS Code inclui um provedor **Custom Endpoint** de primeira parte para Bring Your Own Key, que aceita qualquer endpoint Chat Completions, Responses ou Anthropic Messages.

1. Abra a visualização Chat, abra o seletor de modelos e escolha **Manage Language Models** (ou execute **Chat: Manage Language Models** na Paleta de Comandos).
2. Escolha **Add Models** e depois **Custom Endpoint**.
3. Defina o tipo de API como **Chat Completions**, insira a URL base e a chave da AIVAX e adicione os nomes dos modelos.
4. Selecione os modelos no seletor do Chat.

Os modelos são armazenados em `chatLanguageModels.json`:

```json
[
  {
    "name": "AIVAX",
    "vendor": "customendpoint",
    "apiKey": "${input:aivaxApiKey}",
    "apiType": "chat-completions",
    "models": [
      {
        "id": "@aivax-subscription/kimi-k3.1-pro",
        "name": "Kimi K3.1 Pro",
        "url": "https://inference.aivax.net/v1/chat/completions",
        "toolCalling": true,
        "vision": false,
        "maxInputTokens": 500000,
        "maxOutputTokens": 32000,
        "streaming": true
      }
    ]
  }
]
```

Informe a URL completa do endpoint para que o VS Code não anexe um caminho por conta própria. As capacidades são declaradas manualmente: o modo agente precisa de `toolCalling: true`, e os limites de tokens que você inserir são os que o gerenciador de contexto usa.

Se preferir uma extensão em vez do provedor integrado, Continue, Cline e Roo Code expõem um provedor OpenAI-Compatible onde a mesma URL base e os mesmos nomes de modelos se aplicam.

## Visual Studio 2026

O Visual Studio 2026 18.12 e versões posteriores aceitam qualquer endpoint compatível com OpenAI por meio de Bring Your Own Model.

1. Abra o Copilot Chat, abra o seletor de modelos e escolha **Manage models**.
2. Escolha **Add model provider** e depois **Custom Endpoint**.
3. Insira o nome da conexão, o endpoint `https://inference.aivax.net/v1` e a chave de API.
4. Adicione os nomes dos modelos `@aivax-subscription/`, defina o formato de API de cada modelo como **Completions**, seu tamanho de contexto como 500000 e ative a chamada de ferramentas.
5. Selecione o modelo no seletor e trabalhe no Agent Mode, que é a experiência suportada pelo BYOM.

A conexão fica nas configurações do IDE. As capacidades são declaradas por modelo, como no VS Code.

## Pi Agent

O Pi lê provedores personalizados de `~/.pi/agent/models.json`:

```json
{
  "$schema": "https://pi.dev/schemas/models.schema.json",
  "providers": {
    "aivax": {
      "name": "AIVAX",
      "baseUrl": "https://inference.aivax.net/v1",
      "api": "openai-completions",
      "apiKey": "$AIVAX_API_KEY",
      "models": [
        {
          "id": "@aivax-subscription/kimi-k3.1-pro",
          "name": "Kimi K3.1 Pro",
          "reasoning": true,
          "input": ["text", "image"],
          "contextWindow": 500000,
          "maxTokens": 32000
        },
        {
          "id": "@aivax-subscription/glm-5.3",
          "name": "GLM 5.3",
          "reasoning": true,
          "input": ["text"],
          "contextWindow": 500000,
          "maxTokens": 32000
        }
      ]
    }
  }
}
```

Os modelos devem ser listados, porque o Pi só descobre modelos em runtime por meio de uma extensão. Para tornar um deles o padrão, adicione `defaultProvider: "aivax"` e `defaultModel: "@aivax-subscription/kimi-k3.1-pro"` a `~/.pi/agent/settings.json`.

A referência de runtime é `aivax/@aivax-subscription/kimi-k3.1-pro`, opcionalmente com um nível de pensamento como `:high`. Prefira `defaultModel` e o seletor `/model` a passar essa string manualmente, porque a parte do modelo já contém uma `/`. O custo é opcional; sem ele, o Pi relata custo zero mesmo que a requisição consuma sua cota, e uma credencial salva em `auth.json` tem precedência sobre `apiKey`.

## DeepSeek harness

O harness DeepSeek armazena provedores em `$DSH_HOME/profiles/<profile>/cordis.patch.yml`, onde o perfil é `web` para a UI web e `headless` para execuções no terminal. A rota interativa é **Settings**, **Models**, **Add model provider**, **Custom model API**.

```yaml
- id: agent-default-model
  name: "@deepseek-ai/dsh-agent-default-model"
  config:
    provider: aivax
    model: "@aivax-subscription/kimi-k3.1-pro"
    reasoningEffort: high
- id: llm-pi-ai
  name: "@deepseek-ai/dsh-llm-pi-ai"
  config:
    providers:
      aivax:
        displayName: AIVAX
        apiKeyEnv: AIVAX_API_KEY
        api: openai-completions
        baseURL: https://inference.aivax.net/v1
        defaultContextWindow: 500000
        defaultMaxTokens: 32000
        compat:
          supportsDeveloperRole: false
        models:
          - id: "@aivax-subscription/kimi-k3.1-pro"
            name: Kimi K3.1 Pro
          - id: "@aivax-subscription/glm-5.3"
            name: GLM 5.3
```

`apiKeyEnv` contém o nome da variável de ambiente, não a própria chave. Modelos listados aparecem no seletor, e escolher um deles o armazena como padrão para novas sessões; a ação **Fetch available models** na UI preenche a lista a partir de `GET /v1/models`.

## OpenClaw

O OpenClaw aceita endpoints de terceiros em `models.providers` em `~/.openclaw/openclaw.json`, um arquivo JSON5:

```json5
{
  models: {
    mode: "merge",
    providers: {
      aivax: {
        baseUrl: "https://inference.aivax.net/v1",
        apiKey: "<AIVAX_API_KEY>",
        api: "openai-completions",
        models: [
          {
            id: "@aivax-subscription/kimi-k3.1-pro",
            name: "Kimi K3.1 Pro",
            reasoning: true,
            input: ["text"],
            contextWindow: 500000,
            maxTokens: 32000,
          },
        ],
      },
    },
  },
  agents: {
    defaults: {
      model: { primary: "aivax/@aivax-subscription/kimi-k3.1-pro" },
    },
  },
}
```

Uma referência de modelo é `provider/model`, dividida na primeira `/`, portanto o nome de assinatura mantém sua própria barra após o id do provedor. `agents.defaults.model.primary` define o padrão, e `openclaw models set` ou `/model` alterna por sessão.

Declare cada modelo que você planeja usar com sua janela de contexto e limites de tokens, porque um endpoint personalizado não tem catálogo para descrevê-los. Se a AIVAX rejeitar o parâmetro de raciocínio, adicione `compat: { supportsReasoningEffort: false }` ao modelo. Adicione `input: ["text", "image"]` para modelos que aceitam imagens.

## Hermes Agent

O Hermes Agent usa `~/.hermes/config.yaml` como sua única fonte de verdade, com segredos em `~/.hermes/.env`:

```yaml
model:
  default: "@aivax-subscription/kimi-k3.1-pro"
  provider: custom
  base_url: https://inference.aivax.net/v1
  key_env: AIVAX_API_KEY
  context_length: 500000
```

Defina `AIVAX_API_KEY` em `~/.hermes/.env`. O comando `hermes model` grava o mesmo bloco interativamente por meio de **Custom endpoint**.

A URL base mantém seu sufixo `/v1`, porque o Hermes chama um endpoint personalizado diretamente. O Hermes não consegue inferir a janela de contexto de um modelo desconhecido, portanto defina `context_length` explicitamente.

Para vários endpoints, use o mapa `providers` e alterne com `/model custom:aivax:@aivax-subscription/glm-5.3` dentro de uma sessão:

```yaml
providers:
  aivax:
    api: https://inference.aivax.net/v1
    key_env: AIVAX_API_KEY
    transport: chat_completions
    default_model: "@aivax-subscription/kimi-k3.1-pro"
    context_length: 500000
```

O Hermes envia `reasoning_effort: medium` por padrão em requisições Chat Completions. Um endpoint que rejeita o nível retorna `400` sem downgrade silencioso, portanto escolha o nível por modelo ou desligue o campo com `supports_reasoning: false`.

## OpenBot

O OpenBot hospeda CLIs de codificação externas e acessa endpoints de terceiros por meio de seu provedor Custom, que ele executa em seu runtime OpenCode integrado. Adicione-o em **Settings**, **Providers** e depois **Custom provider**:

```text
Provider name:  AIVAX
Base URL:       https://inference.aivax.net/v1
API key:        <AIVAX_API_KEY>
Models:         @aivax-subscription/kimi-k3.1-pro
                @aivax-subscription/glm-5.3
Context window: 500000
Max output:     32000
```

Se o provedor não aparecer, verifique se um `opencode.json` do projeto restringe `enabled_providers` ou `disabled_providers`.

## ZCode

O ZCode adiciona provedores na UI: abra o seletor de modelos, escolha **Manage Models** e depois **Add Provider**, e preencha o endpoint OpenAI.

```text
Provider name:      AIVAX
OpenAI endpoint:    https://inference.aivax.net/v1
Anthropic endpoint: leave empty
API key:            <AIVAX_API_KEY>
Models:             @aivax-subscription/kimi-k3.1-pro
                    @aivax-subscription/glm-5.3
```

Depois abra as configurações **Advanced** por modelo e defina a janela de contexto como 500000 e os tokens máximos de saída.

O ZCode não lê variáveis de ambiente do shell para configuração de modelos, portanto a chave deve ser inserida no formulário. Ele também envia um `reasoning_effort` de nível superior para endpoints compatíveis com OpenAI; se um nível for rejeitado com `400`, escolha um nível inferior.
