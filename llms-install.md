# Installing the Outfia MCP server

Outfia is a hosted remote MCP server (Streamable HTTP, OAuth 2.1). Nothing runs locally and no API key or environment variable is needed.

- Endpoint: `https://api.outfia.io/mcp`
- Guide: https://www.outfia.io/mcp

## Cline

Add this to the MCP settings file (`cline_mcp_settings.json`):

```json
{
  "mcpServers": {
    "outfia": {
      "type": "streamableHttp",
      "url": "https://api.outfia.io/mcp"
    }
  }
}
```

Then press Authenticate next to the server, sign in to Outfia in the browser and press Allow.

## Claude Code

```bash
claude mcp add --transport http --scope user outfia https://api.outfia.io/mcp
```

Then type `/mcp`, pick `outfia` and finish signing in.

## Codex CLI

```bash
codex mcp add outfia --url https://api.outfia.io/mcp
codex mcp login outfia
```

## Check that it works

Call `get_credits`. It is free and returns the balance and today's free credits.
