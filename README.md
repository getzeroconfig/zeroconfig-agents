# ZeroConfig for AI agents

Connect any AI assistant to **ZeroConfig** hosting. MCP server: `https://api.zeroconfig.cloud/mcp` (OAuth). Your account is created in the browser window that opens when you connect.

| Client | How to install |
|---|---|
| Claude (web/desktop) | Settings → Connectors → Add custom connector → `https://api.zeroconfig.cloud/mcp` |
| Claude Code | `claude plugin marketplace add getzeroconfig/zeroconfig-agents`, then `claude plugin install zeroconfig@zeroconfig`. Or: `claude mcp add --transport http zeroconfig https://api.zeroconfig.cloud/mcp` |
| ChatGPT | Settings → Apps & Connectors → add custom MCP server (developer mode) |
| Codex CLI | `codex mcp add zeroconfig --url https://api.zeroconfig.cloud/mcp`, then `codex mcp login zeroconfig` |
| Cursor | One-click link at https://app.zeroconfig.cloud (Connect), or `cursor/mcp.json` |
| VS Code | One-click link at https://app.zeroconfig.cloud (Connect) |
| Gemini CLI | `gemini extensions install https://github.com/getzeroconfig/zeroconfig-agents`, or `gemini mcp add --transport http zeroconfig https://api.zeroconfig.cloud/mcp` |

All install methods: https://api.zeroconfig.cloud/v1/connect · Server card: https://api.zeroconfig.cloud/mcp/server-card

## Repository layout
| Path | What |
|---|---|
| `registry/server.json` | Official MCP Registry entry (`cloud.zeroconfig/run`, DNS-verified) |
| `.claude-plugin/marketplace.json` + `plugins/zeroconfig/` | Claude Code plugin marketplace (MCP server + deploy skill) |
| `gemini-extension.json` + `GEMINI.md` | Gemini CLI extension |
| `cursor/` | Cursor plugin (verify format before submitting) |
