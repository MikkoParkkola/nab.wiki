# URL Watching

`nab watch` turns any URL into a subscribable resource. MCP clients receive `notifications/resources/updated` when content changes. It works like RSS for the entire web.

## Quick Start

```bash
# Monitor a URL (polls every 5 minutes)
nab watch add https://status.openai.com --interval 5m

# Scope changes to a specific element
nab watch add https://example.com/pricing --interval 1h --selector "table.pricing"

# Only notify on regressions
nab watch add https://api.openai.com/status --interval 5m --notify-on regression

# List active watches
nab watch list

# View change history
nab watch logs <id>

# Remove a watch
nab watch remove <id>
```

## Per-Watch Options

| Flag | Default | Description |
|------|---------|-------------|
| `--interval <duration>` | `1h` | Polling interval (`5m`, `1h`, `24h`) |
| `--selector <css>` | none | CSS selector to scope diff to one element |
| `--notify-on <kind>` | `any` | `any`, `regression`, `semantic` |
| `--diff <kind>` | `semantic` | `text`, `semantic`, `dom` |

## Diff Kinds

| Kind | Description |
|------|-------------|
| `text` | Line-by-line text diff |
| `semantic` | Structural diff that ignores whitespace and formatting changes |
| `dom` | DOM tree diff (for HTML pages) |

## How It Works

1. **Polling** -- nab periodically fetches the URL at the configured interval
2. **Conditional GETs** -- Uses `If-None-Match` and `If-Modified-Since` headers, so 304 responses cost effectively nothing
3. **Diff** -- Compares the new content against the stored snapshot using the configured diff kind
4. **Notification** -- If the content changed, MCP clients subscribed to the resource receive `notifications/resources/updated`
5. **Auto-mute** -- Watches with 5 consecutive failures are automatically muted
6. **Adaptive backoff** -- 429 and 503 responses trigger exponential backoff

## MCP Integration

Every watch is exposed as a `nab://watch/<id>` subscribable resource. MCP clients call `resources/subscribe` to receive change notifications.

Three MCP tools manage watches:

| Tool | Description |
|------|-------------|
| `watch_create` | Create a new watch |
| `watch_list` | List all active watches |
| `watch_remove` | Remove a watch by ID |

See [MCP Server](MCP-Server) for full tool parameters.

## Storage

Watch state is persisted in `~/.local/share/nab/watches/`.

See also: [CLI Reference](CLI-Reference) | [MCP Server](MCP-Server)
