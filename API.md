# REST API

The Boldify HTTP API is available at `https://api.boldify.net`. It can be used directly without MCP.

---

## GET `/api/syntaxes`

Returns the list of supported symbols for a given syntax.

### Query parameters

| Parameter | Required | Values |
|-----------|----------|--------|
| `syntax` | Yes | `markdown` or `html` |

### Request

```
GET https://api.boldify.net/api/syntaxes?syntax=markdown
```

### Response — 200 OK

```json
[
  { "symbol": "**",  "description": "Bold",        "example": "**bold text**" },
  { "symbol": "*",   "description": "Italic",      "example": "*italic text*" },
  { "symbol": "_",   "description": "Italic (alternative)", "example": "_italic text_" },
  { "symbol": "__",  "description": "Underline",   "example": "__underlined text__" },
  { "symbol": "~~",  "description": "Strikethrough","example": "~~strikethrough text~~" },
  { "symbol": "==",  "description": "Highlight",   "example": "==highlighted text==" },
  { "symbol": "- ",  "description": "Unordered list","example": "- list item" },
  { "symbol": "1. ", "description": "Ordered list", "example": "1. first item" }
]
```

### Response — 400 Bad Request

```json
{
  "error": {
    "code": "MISSING_PARAMETER",
    "message": "Missing 'syntax' parameter. Accepted values: markdown, html"
  }
}
```

### Error codes

| Code | Cause |
|------|-------|
| `MISSING_PARAMETER` | `syntax` query parameter not provided |
| `UNSUPPORTED_SYNTAX` | `syntax` value is not `markdown` or `html` |

---

## POST `/api/convert`

Converts Markdown or HTML content to Unicode-formatted text.

### Request body

```json
{
  "syntax": "markdown",
  "content": "**Hello** *world*"
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `syntax` | `string` | Yes | `"markdown"` or `"html"` |
| `content` | `string` | Yes | Text to convert |

### Response — 200 OK

```json
{
  "result": "𝐇𝐞𝐥𝐥𝐨 𝘸𝘰𝘳𝘭𝘥"
}
```

### Response — 400 Bad Request

```json
{
  "error": {
    "code": "UNSUPPORTED_SYMBOL",
    "message": "unsupported symbol '#' at line 1, column 1"
  }
}
```

### Error codes

| Code | Cause |
|------|-------|
| `INVALID_JSON` | Request body is not valid JSON, or a required field is missing |
| `UNSUPPORTED_SYNTAX` | `syntax` is not `"markdown"` or `"html"` |
| `UNSUPPORTED_SYMBOL` | Input contains a symbol that is not supported (e.g. `#`, `` ` ``) |
| `NESTING_TOO_DEEP` | HTML nesting exceeds the allowed depth |
| `UNCLOSED_TAG` | An HTML tag was not properly closed |
| `INVALID_HTML` | Malformed HTML structure |
| `INPUT_TOO_LARGE` | Content exceeds the 10 MB size limit |

---

## Examples

### Markdown — bold and italic

```bash
curl -s -X POST https://api.boldify.net/api/convert \
  -H "Content-Type: application/json" \
  -d '{"syntax":"markdown","content":"**Product launch** — our new *intelligent* assistant is ==available now==!"}'
```

```json
{ "result": "𝐏𝐫𝐨𝐝𝐮𝐜𝐭 𝐥𝐚𝐮𝐧𝐜𝐡 — our new 𝘪𝘯𝘵𝘦𝘭𝘭𝘪𝘨𝘦𝘯𝘵 assistant is 𝐚𝐯𝐚𝐢𝐥𝐚𝐛𝐥𝐞 𝐧𝐨𝐰!" }
```

### HTML — mixed formatting

```bash
curl -s -X POST https://api.boldify.net/api/convert \
  -H "Content-Type: application/json" \
  -d '{"syntax":"html","content":"<p><strong>Bold</strong> and <em>italic</em> and <u>underlined</u></p>"}'
```

```json
{ "result": "𝐁𝐨𝐥𝐝 and 𝘪𝘵𝘢𝘭𝘪𝘤 and u̲n̲d̲e̲r̲l̲i̲n̲e̲d̲" }
```

### List available HTML tags

```bash
curl -s "https://api.boldify.net/api/syntaxes?syntax=html"
```
