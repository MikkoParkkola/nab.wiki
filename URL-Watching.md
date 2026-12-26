# URL Watching

`nab watch` keeps a list of pages and records when they change.

**The checks run inside the MCP server.** `nab watch add` saves the watch and takes the first copy of the page, but nothing is checked while no `nab-mcp` is running. See [MCP Server](MCP-Server).

```bash
# Check every 10 minutes (the default is every hour)
nab watch add https://example.com/status --interval 10m

# Look at one part of the page only
nab watch add https://example.com/pricing --selector "table.pricing"

nab watch list
nab watch logs <id>
nab watch remove <id>
```

`nab watch logs` lists the saved copies with time, size and checksum. It does not show the text that changed. To see that, use `nab fetch <url> --diff`.

## Notifications

Each watch is an MCP resource, `nab://watch/<id>`. A client that subscribes to it gets `notifications/resources/updated` when the page changes. Clients can also manage watches with the tools `watch_create`, `watch_list` and `watch_remove`.

## Good to know

- Any difference in the watched part counts as a change. If a page has changing dates or adverts, use `--selector`.
- `--diff-kind` accepts `text`, `semantic` and `dom`, but all three detect changes in the same way in this version.
- nab asks the server whether the page has changed since the last check, so an unchanged page often costs very little.
- If the site answers 429 or 503, nab doubles the interval, up to 24 hours.
- After five errors in a row the watch is muted. `nab watch list` shows this. Remove the watch and add it again to restart it.

Watches are stored in `~/.local/share/nab/watches/` on Linux and in `~/Library/Application Support/nab/watches/` on macOS.
