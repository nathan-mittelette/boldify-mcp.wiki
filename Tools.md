# MCP — Tools

The Boldify MCP server exposes one tool.

---

## `convert`

Converts Markdown or HTML content to Unicode-formatted text.

> **Before calling this tool:**
> 1. Read the syntax resource for your chosen format — `boldify://syntaxes/markdown` or `boldify://syntaxes/html` — to know exactly which symbols are supported.
> 2. Only use symbols listed in that resource. Unsupported constructs (headings, code blocks, tables, etc.) will return an error.
> 3. Consult the `convert-markdown` or `convert-html` **prompt** to see correctly composed examples.

### Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `syntax` | `string` | Yes | Input syntax: `"markdown"` or `"html"` |
| `content` | `string` | Yes | Content to convert to Unicode-formatted text |

### Example — Markdown

```json
{
  "syntax": "markdown",
  "content": "**Product launch** — our new *intelligent* assistant is ==available now==!\n\n- **Seamless** integration\n- *Easy* to use"
}
```

Result:
```
𝐏𝐫𝐨𝐝𝐮𝐜𝐭 𝐥𝐚𝐮𝐧𝐜𝐡 — our new 𝘪𝘯𝘵𝘦𝘭𝘭𝘪𝘨𝘦𝘯𝘵 assistant is 𝐚𝐯𝐚𝐢𝐥𝐚𝐛𝐥𝐞 𝐧𝐨𝐰!

• 𝐒𝐞𝐚𝐦𝐥𝐞𝐬𝐬 integration
• 𝘌𝘢𝘴𝘺 to use
```

### Example — HTML

```json
{
  "syntax": "html",
  "content": "<p><strong>Product launch</strong> — our new <em>intelligent</em> assistant is <mark>available now</mark>!</p>"
}
```

### Error cases

| Condition | Error message contains |
|-----------|----------------------|
| Unknown syntax (`"xml"`, `"toml"`, …) | `"UNSUPPORTED_SYNTAX"` |
| Unsupported symbol (`#`, `` ` ``, `>`, …) | `"UNSUPPORTED_SYMBOL"` |
| Content too large (> 10 MB) | `"INPUT_TOO_LARGE"` |
| Unclosed HTML tag | `"UNCLOSED_TAG"` |
| Nesting too deep | `"NESTING_TOO_DEEP"` |
