# MCP — Local Install

Run the Boldify MCP server as a local binary on macOS or Linux.

---

## 1. Install the binary

Run the one-line installer — it detects your OS and architecture (amd64 / arm64), downloads the latest release from GitHub, and installs the binary to `/usr/local/bin` (or `~/.local/bin` as a fallback):

```bash
curl -fsSL https://raw.githubusercontent.com/nathan-mittelette/boldify-mcp/main/install.sh | bash
```

Verify the installation:

```bash
boldify-mcp --version
```

---

## 2. Configure your MCP client

Pick your client below and add the Boldify server using the `stdio` transport.

### Claude Code

```bash
claude mcp add -t stdio -s user boldify-mcp -- boldify-mcp
```

Scope options: `user` (all projects), `project` (current project only), `local` (local override).

---

### Claude Desktop

Edit `claude_desktop_config.json`:

- **macOS:** `~/Library/Application Support/Claude/claude_desktop_config.json`
- **Windows:** `%APPDATA%\Claude\claude_desktop_config.json`

```json
{
  "mcpServers": {
    "boldify-mcp": {
      "command": "boldify-mcp",
      "args": []
    }
  }
}
```

Restart Claude Desktop after saving.

---

### Cursor

Open the MCP settings (command palette → **MCP: Edit Configuration**) and add:

```json
{
  "mcpServers": {
    "boldify-mcp": {
      "command": "boldify-mcp",
      "args": []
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
      "command": "boldify-mcp",
      "args": []
    }
  }
}
```

---

### Zed

In your Zed settings, under the `context_servers` section:

```json
{
  "boldify-mcp": {
    "command": "boldify-mcp",
    "args": []
  }
}
```

---

### Codex CLI

Edit `~/.codex/config.toml`:

```toml
[mcp_servers.boldify-mcp]
command = "boldify-mcp"
args = []
```

---

### Copilot CLI

Edit `~/.copilot/mcp-config.json`:

```json
{
  "mcpServers": {
    "boldify-mcp": {
      "command": "boldify-mcp",
      "args": []
    }
  }
}
```

---

### Mistral / Vibe

Edit `.vibe/config.toml` at the root of your project (or globally in `~/.vibe/config.toml`):

```toml
[[mcp_servers]]
name = "boldify-mcp-local"
transport = "stdio"
command = "boldify-mcp"
disabled = false
```

---

## Troubleshooting

**`command not found: boldify-mcp`**
The binary is not in your `PATH`. Either run `export PATH="$HOME/.local/bin:$PATH"` (add it to your shell profile), or use the absolute path to the binary in the configuration.

**Server not showing up in client**
Restart the client application after editing the configuration file. Some clients require a full restart to reload MCP settings.
