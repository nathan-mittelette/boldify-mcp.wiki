# Boldify — Wiki

**Boldify** converts Markdown or HTML text into Unicode-formatted text (bold, italic, strikethrough, underline, highlight) — the kind of rich formatting you can paste directly into LinkedIn posts, Slack messages, Twitter, and other platforms that do not support native markup rendering.

---

## Sections

### MCP Server

The Boldify MCP (Model Context Protocol) server lets AI assistants call Boldify directly from their tool loop. Two deployment modes are supported:

| Mode | Transport | When to use |
|------|-----------|-------------|
| **Local** | `stdio` | You want to run the binary on your machine |
| **Remote** | HTTP | You want a zero-install, always-on endpoint |

- [Overview](MCP-Overview) — architecture, transports, capabilities
- [Local install](MCP-Local-Install) — install via `install.sh` and configure stdio
- [Remote via HTTP](MCP-Remote) — connect to `https://api.boldify.net/mcp`
- [Tools](MCP-Tools) — available MCP tools
- [Resources](MCP-Resources) — available MCP resources

### REST API

A public HTTP API is also available for direct integration without MCP:

- [REST API](API) — `/api/syntaxes` and `/api/convert` endpoints
