# CLI Reference

This page says what each command is for. The program prints its own options and defaults:

```bash
nab --help
nab <command> --help
```

## Read pages

| Command | Purpose |
|---------|---------|
| `nab fetch <url>` | Fetch a URL as markdown |
| `nab context <url>...` | Fetch several URLs and combine them within a token limit |
| `nab spa <url>` | Get the data embedded in a JavaScript application page |
| `nab browser <url>` | Render a page in a Chrome you run on this machine |
| `nab watch` | Check pages for changes. See [URL Watching](URL-Watching) |

Options of `nab fetch` that most people need:

| Option | Effect |
|--------|--------|
| `--cookies <browser>` | Browser to take cookies from, or `none`. See [Cookie Authentication](Cookie-Authentication) |
| `--focus <query>` | Keep only the sections that match the query |
| `--max-output-tokens <n>` | Limit the size of the output |
| `--format json` | JSON with metadata. `compact` puts status, size and time on one line |
| `-o <file>` | Save the page to a file |
| `--links` | List the page's links instead of the page |
| `--diff` | Show what changed since the last fetch |
| `--raw-html` | Skip the markdown conversion |
| `--no-ocr` | Do not read text in pictures (macOS) |
| `--no-transcribe` | Treat a media URL as an ordinary page |
| `--proxy <url>`, `--tor` | Send the request through a proxy or Tor |

nab tries its sources in a fixed order, described in [docs/fetch-order.md](https://github.com/MikkoParkkola/nab/blob/main/docs/fetch-order.md).

## Audio and video

| Command | Purpose |
|---------|---------|
| `nab analyze <file>` | Transcribe audio or video. See [Media Transcription](Media-Transcription) |
| `nab annotate <video> <output>` | Add subtitles or speaker labels to a video |
| `nab stream <source> [id]` | Save or play a stream from Yle, SVT, NRK, DR (experimental) or a direct stream URL |
| `nab models` | Install and check speech models |

```bash
nab stream yle <program-id> --info
nab stream https://example.com/live.m3u8 -o recording.ts --duration 30m
```

How the ffmpeg part of streaming works: [docs/ffmpeg_backend.md](https://github.com/MikkoParkkola/nab/blob/main/docs/ffmpeg_backend.md).

## Logins and forms

| Command | Purpose |
|---------|---------|
| `nab login <url> --1password` | Log in with a saved login and print the page. See [1Password Integration](1Password-Integration) |
| `nab auth <url>` | Show which saved login matches a URL |
| `nab otp <domain>` | Get a one-time code. See [OTP and Authentication](OTP-and-Authentication) |
| `nab submit <url> --field name=value` | Submit a form. Hidden fields and CSRF tokens are filled in |
| `nab cookies export <domain>` | Export browser cookies for a domain |
| `nab linkedin export` | Request and download your own LinkedIn data archive |

## Setup and checks

| Command | Purpose |
|---------|---------|
| `nab mcp` | Run or install the MCP server. See [MCP Server](MCP-Server) |
| `nab doctor` | Find duplicate nab installs |
| `nab upgrade` | Run the steps needed after an update and show what is new |
| `nab rules` | List or export the built-in site rules |
| `nab provider` | Manage WASM site readers. Needs a build with the `wasm-providers` feature |
| `nab validate` | Run a short test against real websites |
| `nab bench <urls>` | Time repeated fetches |
| `nab fingerprint` | Show sample browser profiles |

Environment variables are listed in the [README](https://github.com/MikkoParkkola/nab/blob/main/README.md#environment-variables).
