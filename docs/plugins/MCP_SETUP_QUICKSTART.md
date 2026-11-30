# MCP setup — install & configure (all clients)

**Genetic tag:** `docs.plugins.setup.gen1`  
**Endpoint:** `https://agentstack.tech/mcp`  
**Execute tool:** `agentstack.execute`  
**Live catalog:** `GET https://agentstack.tech/mcp/actions` — current `catalog_actions_public` and domain totals: `GET https://agentstack.tech/mcp/actions/summary`

Copy-paste blocks below. For client-specific quirks see [MCP_CLIENT_COMPATIBILITY_MATRIX.md](MCP_CLIENT_COMPATIBILITY_MATRIX.md).

---

## 1. Verify the server (no auth)

```bash
curl -s https://agentstack.tech/mcp/health
curl -s https://agentstack.tech/mcp/actions/summary
```

---

## 2. Cursor (recommended for developers)

**Install:** [Cursor marketplace — AgentStack](https://marketplace.cursorapi.com/) or local dev: `node provided_plugins/cursor-plugin/scripts/install-local.mjs` → **Developer: Reload Window**.

**Auth (pick one):**

| Method | Steps |
|--------|--------|
| **Connect (OAuth)** | Plugin panel → AgentStack MCP → **Connect** (G-A174) |
| **Device Code** | Chat command `/agentstack-authorize` — writes `~/.cursor/mcp.json` |
| **API key** | [agentstack.tech/user/profile?tab=api](https://agentstack.tech/user/profile?tab=api) → add header below |

**Lean `~/.cursor/mcp.json`** (after OAuth or for API key):

```json
{
  "mcpServers": {
    "agentstack": {
      "type": "streamable-http",
      "url": "https://agentstack.tech/mcp",
      "headers": {
        "Content-Type": "application/json",
        "Authorization": "Bearer YOUR_ACCESS_TOKEN"
      }
    }
  }
}
```

API key variant — replace `Authorization` with `"X-API-Key": "ask_..."`.

**Cursor agents (Composer / MCP tool calls):**

| Symptom | Cause | Fix |
|---------|--------|-----|
| Dynamic tools list only `mcp_auth` | Unsigned server (no Bearer / Connect) | Plugin → AgentStack MCP → **Connect**, or `/agentstack-authorize`, then **Reload Window** |
| `user-agentstack` namespace missing | No `mcpServers.agentstack` in `~/.cursor/mcp.json` | Device Code or API key block above |
| `CallDynamicTool` fails on namespace `agentstack` | Wrong namespace | Use **`user-agentstack`** (Cursor prefixes `user-` + json key `agentstack`). Tool name: **`agentstack.execute`** |

Do **not** call Cursor `mcp_auth` from the agent for plugin Connect — the user clicks **Connect** (G-A174).

**More:** [cursor-plugin MCP_QUICKSTART](https://github.com/agentstacktech/cursor-plugin/blob/main/MCP_QUICKSTART.md) · [LOCAL_INSTALL](https://github.com/agentstacktech/cursor-plugin/blob/main/LOCAL_INSTALL.md)

---

## 3. Claude Code

The plugin ships `.mcp.json` with `type: http` and `https://agentstack.tech/mcp`. Install the plugin, then `/mcp` and finish OAuth. A URL without `type` is skipped as local stdio.

Bearer fallback (this header disables Claude's OAuth prompt):

```bash
claude mcp add agentstack --transport http https://agentstack.tech/mcp \
  --header "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  --header "Content-Type: application/json"
```

API key fallback:

```bash
claude mcp add agentstack --transport http https://agentstack.tech/mcp \
  --header "X-API-Key: ask_YOUR_KEY" \
  --header "Content-Type: application/json"
```

Verify: `claude mcp list` then `/mcp` in chat.

**More:** [claude-plugin MCP_QUICKSTART](https://github.com/agentstacktech/claude-plugin/blob/main/MCP_QUICKSTART.md)

---

## 4. VS Code

Install the AgentStack extension, then **AgentStack: Sign in with Device Code**. The extension calls `https://agentstack.tech/mcp`.

Native Copilot MCP (`type` is required):

```json
{
  "servers": {
    "agentstack": {
      "type": "http",
      "url": "https://agentstack.tech/mcp"
    }
  }
}
```

**More:** [vscode-plugin MCP_QUICKSTART](https://github.com/agentstacktech/vscode-plugin/blob/main/MCP_QUICKSTART.md)

---

## 5. ChatGPT & Gemini (browser)

No local `mcp.json` — configure inside the chat product:

| Product | Guide |
|---------|--------|
| ChatGPT Custom GPT / MCP Connector | [MCP_BROWSER_QUICKSTART.md](MCP_BROWSER_QUICKSTART.md) |
| Gemini Spark (Connected Apps) | same + [GEMINI_SPARK_QUICKSTART](https://github.com/agentstacktech/gemini-plugin/blob/main/GEMINI_SPARK_QUICKSTART.md) |
| RU walkthrough | [MCP_BROWSER_QUICKSTART_RU.md](MCP_BROWSER_QUICKSTART_RU.md) |

---

## 6. Anonymous project (try without signup)

For GPT Actions, scripts, or any key-based client **before** you have an account:

```bash
curl -s -X POST https://agentstack.tech/mcp \
  -H "Content-Type: application/json" \
  -d '{"tool": "projects.create_project_anonymous", "params": {"name": "My AI Project"}}'
```

Response includes top-level `user_api_key` / `project_api_key` and neutral `bootstrap` metadata (header names only — no secrets duplicated in prose).

**Configure your client once** with `X-API-Key` (or Bearer where supported). Do not ask the model to “remember” the key — use env, `mcp.json`, or the host’s secret store.

Full narrative: [CONTEXT_FOR_AI_MCP.md](CONTEXT_FOR_AI_MCP.md) § Anonymous bootstrap · `GET /mcp/ai_prompt#anonymous-bootstrap`

**Cursor users:** prefer OAuth (§2) instead of anonymous create.

---

## 7. First authenticated call

```bash
curl -s -X POST https://agentstack.tech/mcp \
  -H "Content-Type: application/json" \
  -H "X-API-Key: ask_YOUR_KEY" \
  -d '{
    "jsonrpc": "2.0",
    "method": "tools/call",
    "params": {
      "name": "agentstack.execute",
      "arguments": {
        "steps": [{ "id": "1", "action": "discovery.list", "params": {} }]
      }
    },
    "id": 1
  }'
```

---

## 8. Troubleshooting

| Symptom | Fix |
|---------|-----|
| 401 / unauthorized | Re-run Connect or `/agentstack-authorize`; check key at [Profile → API keys](https://agentstack.tech/user/profile?tab=api) |
| Empty tools list | URL must be `https://agentstack.tech/mcp` (not `/api/...`) |
| Host says the connector is local, or skips a server that has a URL | The entry has no `type`. Claude Code and similar hosts read that as stdio | Set `type` to `http` or `streamable-http` on `https://agentstack.tech/mcp`. Do not ship a local command |
| `service_cap_denied` | Widen API key caps or use a key with the needed domain |
| Stale action names | `GET /mcp/actions` with `If-None-Match` / `catalog_etag`; run `discovery.list` |
| Cursor plugin missing MCP | Reload Window; click **Connect** on plugin MCP — do not hand-edit plugin `mcp.json` with empty Bearer |

**Deep diagnose:** `/agentstack-diagnose` (Cursor) · `node provided_plugins/cursor-plugin/scripts/verify-mcp-surface-e2e.mjs`

---

## Next

- Overview: [MCP_OVERVIEW.md](../MCP_OVERVIEW.md)
- Lean quickstart: [MCP_QUICKSTART.md](../MCP_QUICKSTART.md)
- AI integrators: [CONTEXT_FOR_AI_MCP.md](CONTEXT_FOR_AI_MCP.md)
- Capability matrix: [MCP_CAPABILITY_MATRIX.md](../MCP_CAPABILITY_MATRIX.md)
