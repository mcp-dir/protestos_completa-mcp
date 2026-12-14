---
name: protestos_completa-mcp
description: Skill da REST API do Protestos Nacional (Completa) na MCP.AI: 1 endpoint em /api/protestos_completa. Protestos de um CPF ou CNPJ em cartórios de todo o Brasil, detalhados por cartório (nome, endereço, telefone, cidade e UF), com data e valor de cada título. Para CNPJ, inclui matriz e filiais. Hospedado pela plataforma, sem credenciais, pague por consulta com crédito pré-pago. Autentique com workspace API key (sk_live) gerada em app.mcp.ai/settings/api-keys. Use quando o usuário pedir algo coberto pelos endpoints.
---

# Protestos Nacional (Completa) — REST API skill

Você tem acesso à **Protestos Nacional (Completa)** REST API na MCP.AI.

> Protestos de um CPF ou CNPJ em cartórios de todo o Brasil, detalhados por cartório (nome, endereço, telefone, cidade e UF), com data e valor de cada título. Para CNPJ, inclui matriz e filiais. Hospedado pela plataforma, sem credenciais, pague por consulta com crédito pré-pago.

## Base URL

```
https://api.mcp.ai/api/protestos_completa
```

Todo endpoint é um **POST** na Base URL + o path abaixo. Os parâmetros vão no corpo JSON.

## Autenticação

Inclua em toda request:

```
Authorization: Bearer sk_live_...
Content-Type: application/json
```

> Gere sua chave em **https://app.mcp.ai/settings/api-keys** (workspace API key `sk_live_…`, não expira, revogável). Uma única chave serve pra todos os seus MCPs.

## Formato de resposta

```json
{ "ok": true, "tool": "<tool_id>", "result": <payload> }
```

## Exemplo cURL

```bash
curl -X POST https://api.mcp.ai/api/protestos_completa/consultar \
  -H "Authorization: Bearer sk_live_..." \
  -H "Content-Type: application/json" \
  -d '{}'
```

## Reportar problemas

Se um endpoint retornar erro, vazio ou dado inesperado, reporte (não desista calado): **POST /api/protestos_completa/report** com `{ "message": "...", "context"?: "...", "conversation"?: [...] }`. Isso notifica o time da MCP.AI.

## Endpoints (1)

#### `protestos_completa_consultar`

Protestos de um CPF ou CNPJ em cartórios de todo o Brasil, detalhados por cartório (nome, endereço, telefone, cidade e UF), com data e valor de cada título. _(POST /api/protestos_completa/consultar)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `Cnpj` | string | Não | CNPJ a consultar (só números). Informe CNPJ ou CPF. |
| `Cpf` | string | Não | CPF a consultar (só números). Informe CPF ou CNPJ. |
| `completo` | boolean | Não | Opcional. Por padrão (false) listas longas vêm resumidas aos primeiros itens, com a contagem total preservada. Use true para a resposta COMPLETA na mesma consulta. |

---

Este MCP também funciona via **conexão MCP** (Claude / Cursor) em `https://api.mcp.ai/p_protestos_completa` — veja o [README](../../README.md). A skill acima é pra consumir a **REST API** direto (agente próprio / código).
