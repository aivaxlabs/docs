Source: https://docs.aivax.net/pt-br/docs/inference/routing/special-providers.html

# Provedores especiais

Alguns modelos integrados também são oferecidos por provedores especiais. A seleção depende da preferência de roteamento e das configurações da conta:

| Preferência de roteamento | Provedores especiais |
|---|---|
| `Balanced` | Não selecionado automaticamente. |
| `Cheapest`, `Fastest`, `Quality` | Considerados apenas quando **Allow special providers** está habilitado nas configurações de privacidade da conta no painel. Contas novas permitem provedores especiais por padrão, e a escolha pode ser alterada na caixa de boas-vindas ou nas configurações da conta. |
| `Special` | Sempre considerado, independentemente da configuração da conta. Seleciona o menor preço combinado de tokens de entrada e saída aplicável entre os provedores regulares e especiais elegíveis. |

## Quando um modelo está disponível apenas por meio de provedores especiais

Quando um modelo está atualmente disponível apenas por meio de provedores especiais, as solicitações que não os permitem falham. Para continuar usando o modelo, faça uma das seguintes opções:

- Use a preferência `Special`.
- Habilite **Allow special providers** e use uma preferência diferente de `Balanced`.

As regras [Zero data retention providers only](https://docs.aivax.net/pt-br/docs/inference/routing/zdr.md) e `allowed_providers` ainda se aplicam aos provedores especiais.

## Retenção de dados

Provedores especiais não são provedores de retenção zero de dados e podem manter os prompts e respostas que recebem. Eles estão habilitados por padrão em contas novas. Desativar **Allow special providers** não impede sua seleção por meio da preferência `Special` ou de uma tag de provedor explícita. Para excluí-los da inferência de texto integrada, habilite [Zero data retention providers only](https://docs.aivax.net/pt-br/docs/inference/routing/zdr.md).

## Selecionar um provedor especial diretamente

Listar a tag de um provedor especial em `allowed_providers` ou como sufixo `#tag` no nome do modelo direciona para ele sob qualquer preferência, incluindo `Balanced`.
