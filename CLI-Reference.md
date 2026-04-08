# CLI Reference

## Global Flags

| Flag | Description |
|------|-------------|
| `-v`, `--verbose` | Enable verbose debug logging |
| `--version` | Print version |
| `--help` | Print help |

## Commands

### `nab fetch <url>`

Fetch a URL and convert to clean markdown. This is the primary command.

| Flag | Short | Default | Description |
|------|-------|---------|-------------|
| `--cookies <browser>` | `-c` | `auto` | Browser for cookies: `auto`, `brave`, `chrome`, `firefox`, `safari`, `edge`, `none` |
| `--1password` | `--op` | | Use 1Password credentials |
| `--format <fmt>` | `-f` | `full` | Output format: `full`, `compact`, `json` |
| `--output <path>` | `-o` | | Save body to file (bypasses truncation) |
| `--raw-html` | | | Output raw HTML instead of markdown |
| `--links` | `-l` | | Extract links only |
| `--headers` | `-H` | | Show response headers |
| `--body` | `-b` | | Show body content |
| `--method <method>` | `-X` | `GET` | HTTP method: GET, POST, PUT, DELETE, PATCH |
| `--data <data>` | `-d` | | Request body data |
| `--add-header <h>` | | | Custom header (repeatable, format: `"Name: Value"`) |
| `--auto-referer` | | | Auto-add Referer header based on URL origin |
| `--warmup-url <url>` | | | URL to fetch first (establish session state) |
| `--proxy <url>` | | | HTTP or SOCKS5 proxy URL |
| `--max-body <n>` | | `0` | Max body chars to display (0 = unlimited) |
| `--capture-cookies` | | | Output Set-Cookie headers from response |
| `--no-redirect` | | | Don't follow redirects |
| `--no-spa` | | | Disable SPA data extraction |
| `--batch <file>` | | | Batch fetch URLs from file |
| `--parallel <n>` | | `5` | Max concurrent requests for batch mode |
| `--diff` | | | Show changes since last fetch |
| `--focus <query>` | | | BM25-lite query-focused extraction |
| `--max-tokens <n>` | | | Structure-aware token budget (never splits mid-block) |
| `--session <name>` | | | Persistent named session with cookie store |

### `nab spa <url>`

Extract structured data from JavaScript-heavy single-page applications.

| Flag | Short | Default | Description |
|------|-------|---------|-------------|
| `--cookies <browser>` | `-c` | `auto` | Browser for cookies |
| `--html` | | | Show raw HTML |
| `--console` | | | Show JS console output |
| `--wait <ms>` | | `5000` | Wait time after page load for AJAX |
| `--patterns <p>` | `-p` | | API endpoint patterns (comma-separated) |
| `--output <fmt>` | `-o` | `text` | Output format: `json` or `text` |
| `--extract <path>` | | | JSON path (e.g., `props.pageProps.session`) |
| `--summary` | | | Structure summary only (95%+ token savings) |
| `--minify` | | | Minify JSON output |
| `--max-array <n>` | | | Limit arrays to first N items |
| `--max-depth <n>` | | | Limit nesting depth |
| `--http1` | | | Force HTTP/1.1 |

### `nab submit <url>`

Submit a web form with automatic hidden field and CSRF token extraction.

| Flag | Short | Default | Description |
|------|-------|---------|-------------|
| `--field <name=value>` | `-f` | | Form field (repeatable) |
| `--csrf-from <selector>` | | | CSS selector for CSRF token |
| `--cookies <browser>` | `-c` | `auto` | Browser for cookies |
| `--1password` | `--op` | | Use 1Password credentials |
| `--headers` | `-H` | | Show response headers |
| `--format <fmt>` | `-f` | `full` | Output format |

### `nab login <url>`

Auto-login using 1Password credentials with CSRF and MFA handling.

| Flag | Short | Default | Description |
|------|-------|---------|-------------|
| `--1password` | `--op` | `true` | Use 1Password credentials |
| `--save-session` | | | Save session cookies for reuse |
| `--cookies <browser>` | `-c` | `auto` | Browser for cookies |
| `--headers` | `-H` | | Show response headers |
| `--format <fmt>` | `-f` | `full` | Output format |

### `nab stream <source> <id>`

Stream media from Nordic and generic providers.

| Flag | Short | Default | Description |
|------|-------|---------|-------------|
| `--output <path>` | `-o` | `-` (stdout) | Output destination |
| `--quality <q>` | `-q` | `best` | Quality: `best`, `worst`, or height (720, 1080) |
| `--native` | | | Force native HLS backend |
| `--ffmpeg` | | | Force ffmpeg backend |
| `--info` | | | Show stream info only |
| `--list` | | | List episodes (for series URLs) |
| `--cookies <browser>` | `-c` | `auto` | Browser for cookies |
| `--duration <d>` | | | Duration limit (e.g., `1h`, `30m`) |
| `--ffmpeg-opts <opts>` | | | ffmpeg output options |
| `--player <name>` | | | Pipe to media player (vlc, mpv) |

Supported providers: Yle Areena, NRK, SVT Play, DR TV, and generic HLS/DASH.

### `nab analyze <file>`

Transcribe and diarize audio/video files. Default backend on macOS arm64 is FluidAudio (Parakeet TDT v3 on Apple Neural Engine).

| Flag | Short | Default | Description |
|------|-------|---------|-------------|
| `--diarize` | | | Enable speaker diarization (PyAnnote community-1) |
| `--language <bcp47>` | | | Force language hint (e.g., `fi`, `de`, `ja`) |
| `--word-timestamps` | | | Word-level timestamps with per-word confidence |
| `--active-reading` | | | Use MCP sampling to look up references in the transcript |
| `--include-embeddings` | | | Export 256-dim WeSpeaker speaker embeddings |
| `--audio-only` | | | Skip visual analysis |
| `--format <fmt>` | `-f` | `json` | Output: `json`, `markdown`, `srt` |
| `--output <path>` | `-o` | | Output file |
| `--dgx` | | | Offload to DGX Spark |
| `--api-key <key>` | | | Claude API key (or `ANTHROPIC_API_KEY` env) |

See [Media Transcription](Media-Transcription) for backend details and performance numbers.

### `nab annotate <video> <output>`

Generate subtitles and visual overlays for video files.

| Flag | Default | Description |
|------|---------|-------------|
| `--subtitles` | | Generate and burn subtitles |
| `--speaker-labels` | | Add speaker identification |
| `--analysis` | | Add analysis overlay |
| `--style <s>` | `minimal` | Style: `minimal`, `detailed`, `debug` |
| `--hwaccel` | | Hardware acceleration (VideoToolbox on macOS) |

### `nab bench <urls>`

Benchmark URL fetching with timing statistics.

| Flag | Short | Default | Description |
|------|-------|---------|-------------|
| `--iterations <n>` | `-i` | `5` | Iterations per URL |

URLs are comma-separated.

### `nab fingerprint`

Generate and display browser fingerprint profiles.

| Flag | Short | Default | Description |
|------|-------|---------|-------------|
| `--count <n>` | `-c` | `3` | Number of profiles to generate |

### `nab auth <url>`

Test 1Password credential lookup for a URL. Shows username and TOTP availability without exposing secrets.

### `nab validate`

Run validation tests against real websites (example.com, httpbin.org, cloudflare.com) to verify HTTP/2, compression, TLS 1.3, and 1Password availability.

### `nab otp <domain>`

Retrieve OTP/TOTP code from 1Password for the given domain. See [OTP and Authentication](OTP-and-Authentication).

### `nab watch <subcommand>`

Monitor URLs for changes and push notifications via MCP subscribable resources. See [URL Watching](URL-Watching).

| Subcommand | Description |
|------------|-------------|
| `add <url>` | Create a new watch |
| `list` | List active watches |
| `remove <id>` | Remove a watch |
| `logs <id>` | Show change history for a watch |

Flags for `nab watch add`:

| Flag | Default | Description |
|------|---------|-------------|
| `--interval <duration>` | `1h` | Polling interval (`5m`, `1h`, `24h`) |
| `--selector <css>` | none | CSS selector to scope diff to one element |
| `--notify-on <kind>` | `any` | `any`, `regression`, `semantic` |
| `--diff <kind>` | `semantic` | `text`, `semantic`, `dom` |

### `nab models <subcommand>`

Manage inference model binaries.

| Subcommand | Description |
|------------|-------------|
| `fetch <name>` | Download model binaries (e.g., `fluidaudio`) |
| `list` | Show installed model versions |
| `update <name>` | Check for upstream updates |
| `verify <name>` | Checksum and smoke test |

### `nab cookies export <domain>`

Export cookies for a domain in Netscape format.

| Flag | Short | Default | Description |
|------|-------|---------|-------------|
| `--cookies <browser>` | `-c` | `auto` | Browser to export from |
