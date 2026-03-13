# MCP Server

nab ships `nab-mcp`, a native Rust MCP server for integration with Claude Code and other MCP-compatible clients. It uses the latest MCP protocol version (2025-06-18) and communicates over stdio.

## Setup

Add to your Claude Code MCP configuration (`.claude/mcp.json` or `~/.claude/mcp.json`):

```json
{
  "mcpServers": {
    "nab": {
      "command": "nab-mcp"
    }
  }
}
```

The server binary is installed alongside `nab` when you install via `cargo install nab`, Homebrew, or binstall.

## Architecture

- **Single shared client** -- All tool calls share one `AcceleratedClient` instance for connection pooling and HTTP/2 multiplexing
- **Async Rust** -- Built on tokio with async tool handlers
- **MCP Protocol** -- Uses `rust-mcp-sdk` with the `mcp_tool` macro for type-safe tool definitions
- **SSRF Protection** -- The `fetch` tool validates URLs against RFC special-use address ranges

## Available Tools

### `fetch`

Fetch a URL and convert to clean markdown for LLM consumption.

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `url` | string | yes | URL to fetch |
| `headers` | boolean | no | Include response headers |
| `body` | boolean | no | Include body content (truncated to 4000 chars) |
| `cookies` | string | no | Browser for cookies: `brave`, `chrome`, `firefox`, `safari` |

**Features:**
- Automatic content conversion by Content-Type (HTML to markdown, PDF to markdown, JSON passthrough)
- SPA data extraction (`__NEXT_DATA__`, `__NUXT__`, `__APOLLO_STATE__`)
- Site provider routing (Twitter, Reddit, GitHub, etc.)
- Browser fingerprint spoofing
- HTTP/2 multiplexing, Brotli/Zstd decompression

### `fetch_batch`

Fetch multiple URLs in parallel with connection pooling.

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `urls` | string[] | yes | Array of URLs to fetch |

All URLs are fetched concurrently. Returns status, timing, and a preview of each response.

### `submit`

Submit a web form with smart field extraction.

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `url` | string | yes | URL of the form page |
| `fields` | string[] | yes | Form fields as `"name=value"` pairs |
| `csrf_selector` | string | no | CSS selector for CSRF token element |
| `cookies` | string | no | Browser for cookies |

Fetches the page, parses all forms, extracts hidden fields and CSRF tokens, merges user fields, and submits via POST. Returns the response body converted to markdown.

### `login`

Auto-login to a website using 1Password credentials.

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `url` | string | yes | Login page URL |
| `cookies` | string | no | Browser for cookies |

Requires 1Password CLI (`op`) installed and authenticated. Detects login form, retrieves credentials, fills and submits, handles MFA/TOTP. Returns authenticated page content.

### `auth_lookup`

Look up credentials in 1Password for a URL.

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `url` | string | yes | URL to search credentials for |

Returns credential info (username, TOTP availability, passkey ID) without exposing passwords.

### `fingerprint`

Generate realistic browser fingerprints.

**Parameters:**

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `count` | integer | no | 1 | Number of profiles (max 10) |
| `browser` | string | no | `random` | Browser type: `chrome`, `firefox`, `safari`, `random` |

### `validate`

Run the built-in validation test suite against real websites. Tests HTTP/2, compression, TLS 1.3, and 1Password availability.

No parameters.

### `benchmark`

Benchmark URL fetching with timing statistics.

**Parameters:**

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `urls` | string | yes | | Comma-separated URLs |
| `iterations` | integer | no | 3 | Iterations per URL (max 20) |

## Typical Usage from Claude Code

Once configured, Claude Code can use nab tools directly:

```
# Fetch a webpage
Use the nab fetch tool to get https://docs.rs/nab

# Batch fetch documentation
Use nab fetch_batch to get these URLs: [url1, url2, url3]

# Check credentials
Use nab auth_lookup for https://internal.company.com
```

See also: [Getting Started](Getting-Started) | [CLI Reference](CLI-Reference)
