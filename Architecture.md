# Architecture

nab is one Rust package with a library and two programs, `nab` and `nab-mcp`. The full description, with diagrams, is in [docs/ARCHITECTURE.md](https://github.com/MikkoParkkola/nab/blob/main/docs/ARCHITECTURE.md). This page is a map for finding your way in `src/`.

| Path | What it holds |
|------|---------------|
| `main.rs`, `cmd/` | The command line program |
| `bin/mcp_server/` | The MCP server |
| `http_client.rs` | The shared HTTP client |
| `ssrf.rs` | Blocks requests to private and internal addresses |
| `content/` | Turns HTML, PDF, pictures and plain text into markdown |
| `site/` | Readers for specific sites. Rule files are in `site/rules/defaults/` |
| `security/` | Screens fetched text before it is shown |
| `auth/`, `login.rs`, `mfa.rs`, `session.rs` | Cookies, 1Password, logins and sessions |
| `fingerprint/`, `impersonate_client.rs` | Browser-like headers and TLS |
| `analyze/`, `annotate/` | Transcription and video overlays |
| `stream/` | Media streams |
| `watch/` | URL watches |
| `js_engine.rs` | Runs page scripts without a browser |

## What happens in a fetch

1. An explicit browser option, a batch file or a media URL takes its own path.
2. If a [site reader](Site-Providers) matches the URL, it answers.
3. Otherwise nab makes an ordinary HTTP request and converts the answer by its content type.
4. The text is screened, then printed or saved.

The exact order is in [docs/fetch-order.md](https://github.com/MikkoParkkola/nab/blob/main/docs/fetch-order.md).

## Extending nab

- **A site, without code:** a rule file in `~/.config/nab/sites/`, or a CSS extractor in `~/.config/nab/plugins.toml`. See [Site Providers](Site-Providers).
- **In Rust:** implement `SiteProvider`, `StreamProvider`, `AsrBackend` or `ContentHandler`. See [CONTRIBUTING.md](https://github.com/MikkoParkkola/nab/blob/main/CONTRIBUTING.md).

## Optional build features

The standard builds leave out `pdf` (the pdfium converter), `browser` (login through Chrome), `analyze-sherpa` and `analyze-whisper` (transcription on other platforms than Apple Silicon) and `wasm-providers`. Add them when you build from source:

```bash
cargo install nab --features pdf
```

`pdf` also needs the pdfium library on your system.
