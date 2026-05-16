# MCP — Resources

The Boldify MCP server exposes two static resources. Read them before calling the `convert` tool to know exactly which symbols are accepted.

---

## `boldify://syntaxes/markdown`

**Name:** Markdown syntax reference  
**MIME type:** `application/json`  
**Description:** All supported Markdown symbols with descriptions and examples. Read this before calling `convert` with `syntax="markdown"`.

### Response format

A JSON array of objects:

```json
[
  { "symbol": "**",  "description": "Bold",                   "example": "**bold text**" },
  { "symbol": "*",   "description": "Italic",                 "example": "*italic text*" },
  { "symbol": "_",   "description": "Italic (alternative)",   "example": "_italic text_" },
  { "symbol": "__",  "description": "Underline",              "example": "__underlined text__" },
  { "symbol": "~~",  "description": "Strikethrough",          "example": "~~strikethrough text~~" },
  { "symbol": "==",  "description": "Highlight",              "example": "==highlighted text==" },
  { "symbol": "- ",  "description": "Unordered list",         "example": "- list item" },
  { "symbol": "1. ", "description": "Ordered list",           "example": "1. first item" }
]
```

### Unsupported constructs

The following are **not** supported and will return an error if used:

- Headings (`#`, `##`, …)
- Code blocks (`` ` `` or ` ``` `)
- Blockquotes (`>`)
- Tables
- Links and images
- Horizontal rules

---

## `boldify://syntaxes/html`

**Name:** HTML syntax reference  
**MIME type:** `application/json`  
**Description:** All supported HTML tags with descriptions and examples. Read this before calling `convert` with `syntax="html"`.

### Response format

```json
[
  { "symbol": "<strong>", "description": "Bold",                    "example": "<strong>text</strong>" },
  { "symbol": "<b>",      "description": "Bold (alias)",            "example": "<b>text</b>" },
  { "symbol": "<em>",     "description": "Italic",                  "example": "<em>text</em>" },
  { "symbol": "<i>",      "description": "Italic (alias)",          "example": "<i>text</i>" },
  { "symbol": "<u>",      "description": "Underline",               "example": "<u>text</u>" },
  { "symbol": "<mark>",   "description": "Highlight",               "example": "<mark>text</mark>" },
  { "symbol": "<s>",      "description": "Strikethrough",           "example": "<s>text</s>" },
  { "symbol": "<del>",    "description": "Strikethrough (alias)",   "example": "<del>text</del>" },
  { "symbol": "<ul>",     "description": "Unordered list",          "example": "<ul><li>item</li></ul>" },
  { "symbol": "<ol>",     "description": "Ordered list",            "example": "<ol><li>item</li></ol>" },
  { "symbol": "<li>",     "description": "List item",               "example": "<li>content</li>" },
  { "symbol": "<br>",     "description": "Line break",              "example": "<br>" }
]
```

Tags `<p>` are accepted as transparent wrappers (their content is processed, the tag itself produces no formatting).

### Unsupported tags

The following tags are **not** supported and will return an error:

- Block elements: `<div>`, `<section>`, `<article>`, `<header>`, `<footer>`
- Headings: `<h1>` through `<h6>`
- `<blockquote>`, `<pre>`, `<code>`, `<table>`, `<a>`, `<img>`

---

## Usage tip

MCP clients that support resources can read these before calling `convert`:

```
Read resource: boldify://syntaxes/markdown
→ Now call convert with only supported symbols
```

The `convert-markdown` and `convert-html` **prompts** include a full worked example showing correct usage.
