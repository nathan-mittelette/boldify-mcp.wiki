# MCP — Remote via HTTP

Connect to the hosted Boldify MCP server — no installation required.

**Endpoint:** `https://api.boldify.net/mcp`

---

## Configure your MCP client

### Claude Code

```bash
claude mcp add -t http -s user boldify-mcp https://api.boldify.net/mcp
```

Scope options: `user`, `project`, `local`.

---

### Claude Desktop

Open **Settings → Connectors → Add Custom Connector** and fill in:

- **Name:** `boldify-mcp`
- **Remote MCP server URL:** `https://api.boldify.net/mcp`

---

### Cursor

Open the MCP settings (command palette → **MCP: Edit Configuration**) and add:

```json
{
  "mcpServers": {
    "boldify-mcp": {
      "url": "https://api.boldify.net/mcp"
    }
  }
}
```

---

### VS Code (GitHub Copilot)

Create or edit `.vscode/mcp.json` in your workspace (or the global `mcp.json` via **MCP: Open User Configuration**):

```json
{
  "servers": {
    "boldify-mcp": {
      "type": "http",
      "url": "https://api.boldify.net/mcp"
    }
  }
}
```

---

### GitHub Coding Agent

In your repository's MCP configuration:

```json
{
  "mcpServers": {
    "boldify-mcp": {
      "type": "http",
      "url": "https://api.boldify.net/mcp",
      "tools": ["*"]
    }
  }
}
```

---

### Codex CLI

Edit `~/.codex/config.toml`:

```toml
experimental_use_rmcp_client = true

[mcp_servers.boldify-mcp]
url = "https://api.boldify.net/mcp"
```

---

### Copilot CLI

Edit `~/.copilot/mcp-config.json`:

```json
{
  "mcpServers": {
    "boldify-mcp": {
      "url": "https://api.boldify.net/mcp"
    }
  }
}
```

---

### Mistral / Vibe

Edit `.vibe/config.toml` at the root of your project (or globally in `~/.vibe/config.toml`):

```toml
[[mcp_servers]]
name = "boldify-mcp"
transport = "http"
url = "https://api.boldify.net/mcp"
disabled = false
```

---

## Gemini CLI

```bash
gemini mcp add -t http -s user boldify-mcp https://api.boldify.net/mcp
```
