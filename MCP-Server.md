# MCP Server

`nab-mcp` lets an AI client use nab through the Model Context Protocol (MCP). It is a separate program that comes with nab.

## Setup

```bash
nab mcp install --client claude-code
nab mcp install --client cursor
nab mcp install --dry-run
```

Without `--client` it configures Claude Desktop. `--dry-run` shows the change without writing it. An unknown client name prints the list of supported clients. Restart the client afterwards.

To configure a client by hand, add this to its MCP configuration file:

```json
{
  "mcpServers": {
    "nab": {
      "command": "nab-mcp"
    }
  }
}
```

Some clients use another layout, which `nab mcp install` handles for the clients it supports.

## Tools

| Tool | Purpose |
|------|---------|
| `fetch` | Fetch a URL as markdown |
| `fetch_batch` | Fetch several URLs at once. Skips pages that the site's robots.txt disallows |
| `submit` | Submit a web form |
| `login` | Log in to a site and keep the login in a named session |
| `auth_lookup` | Check for a saved login without returning the password |
| `analyze` | Transcribe a local audio or video file (macOS on Apple Silicon) |
| `watch_create`, `watch_list`, `watch_remove` | Manage [URL watches](URL-Watching) |
| `fingerprint`, `validate`, `benchmark` | Diagnostics |

Your client shows each tool's parameters. Three `fetch` parameters are worth knowing: `focus` keeps the sections that match a query, `max_tokens` limits the size, and `session` keeps cookies between calls.

`login` does not return the page. After a login, call `fetch` with the same `session` name. Sessions are stored encrypted in `~/.nab/sessions/`; on Windows they stay in memory only.

The server also offers four prompts (`fetch-and-extract`, `multi-page-research`, `authenticated-fetch`, `match-speakers-with-hebb`) and the resources `nab://guide/quickstart`, `nab://status` and one `nab://watch/<id>` for each watch.

## HTTP instead of stdio

```bash
nab-mcp --http 127.0.0.1:8765
```

Only local web origins are accepted. Add another with `--http-allow-origin <origin>`.

## Protocol versions

The server speaks MCP 2025-11-25. It also answers part of 2026-07-28: calls that do not need to ask the user or the model anything. A copy built from crates.io with `cargo install nab` does not include the 2026-07-28 part. Details: [README, MCP integration](https://github.com/MikkoParkkola/nab/blob/main/README.md#mcp-integration).

## If the client does not see the tools

Run `which nab-mcp` to check that the program is on your `PATH`, then restart the client. Running `nab-mcp` in a terminal shows startup errors.
