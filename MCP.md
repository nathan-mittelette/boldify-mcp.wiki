# MCP — Overview

The Boldify MCP server implements the [Model Context Protocol](https://modelcontextprotocol.io/) and exposes Unicode text formatting to any MCP-compatible AI assistant.

---

## Two deployment modes

### Local (stdio)

The server binary runs on your machine. The MCP client starts it as a subprocess and communicates over stdin/stdout.

**Best for:** developers who want full control, air-gapped setups, or offline use.

```
AI client  ──stdio──▶  boldify-mcp (local binary)
```

→ See [Local Install](MCP-Local-Install)

### Remote (HTTP)

A hosted instance runs at `https://api.boldify.net/mcp`. The MCP client connects over HTTP using the Streamable HTTP transport.

**Best for:** zero-install setups, shared team configurations, CI environments.

```
AI client  ──HTTPS──▶  https://api.boldify.net/mcp
```

→ See [Remote via HTTP](MCP-Remote)

---

## Capabilities

| Capability | Details |
|------------|---------|
| **Tools** | `convert` — converts Markdown or HTML to Unicode |
| **Resources** | `boldify://syntaxes/markdown`, `boldify://syntaxes/html` |
| **Prompts** | `convert-markdown`, `convert-html` |

The server advertises all three capability types on initialization so clients can discover them automatically.

---

## Supported input formats

| Format | Accepted values |
|--------|----------------|
| Markdown | `markdown`, `md` |
| HTML | `html` |

---

## How the tool loop works

1. The AI client reads the `boldify://syntaxes/markdown` (or `html`) **resource** to discover supported symbols.
2. It uses the `convert-markdown` (or `convert-html`) **prompt** as a reference for correct usage.
3. It calls the `convert` **tool** with the formatted content.

> **Important:** only symbols listed in the syntax resources are supported. Unsupported constructs (headings `#`, code blocks `` ` ``, tables, etc.) will return an error.
