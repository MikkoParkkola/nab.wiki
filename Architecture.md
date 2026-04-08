# Architecture

This page describes the internal architecture of nab. For the full version with ASCII diagrams and data flow details, see [docs/ARCHITECTURE.md](https://github.com/MikkoParkkola/nab/blob/main/docs/ARCHITECTURE.md) in the repository.

## Design Philosophy

- **Token-optimized for LLM consumption** -- Markdown output by default (25x savings vs HTML)
- **Zero-friction authentication** -- Auto-detect browser cookies and 1Password credentials
- **On-device inference** -- ASR, OCR, and diarization run locally on Apple Neural Engine
- **HTTP performance** -- HTTP/2 multiplexing, HTTP/3 (QUIC) 0-RTT, TLS 1.3, modern compression
- **Anti-fingerprinting** -- Realistic browser profiles to avoid bot detection

## Module Overview

### Core HTTP

| Module | Purpose |
|--------|---------|
| `http_client.rs` | `AcceleratedClient` with HTTP/2, connection pooling, SSRF protection |
| `http3_client.rs` | HTTP/3 (QUIC) with 0-RTT via quinn/h3 |
| `impersonate_client.rs` | TLS fingerprint impersonation via rquest/BoringSSL |
| `ssrf.rs` | URL and IP validation against RFC special-use ranges |

### Content Processing

| Module | Purpose |
|--------|---------|
| `content/html.rs` | HTML to markdown conversion with boilerplate removal |
| `content/pdf.rs` | PDF to markdown via pdfium (heading + table detection) |
| `content/readability.rs` | Article extraction (reader mode) |
| `content/spa_extract.rs` | SPA data extraction (`__NEXT_DATA__`, `__NUXT__`, etc.) |
| `content/diff.rs` | Content snapshot diffing |
| `content/snapshot_store.rs` | File-based snapshot storage (`~/.nab/snapshots/`) |

### Authentication

| Module | Purpose |
|--------|---------|
| `auth/cookies.rs` | Browser cookie extraction (6 browsers, AES decryption) |
| `auth/mod.rs` | 1Password integration, credential retrieval |
| `login.rs` | Auto-login flow with CSRF and redirect handling |
| `mfa.rs` | MFA detection and handling (TOTP, SMS, push) |
| `browser_detect.rs` | Default browser detection via macOS Launch Services |

### Site Providers

| Module | Purpose |
|--------|---------|
| `site/mod.rs` | `SiteRouter` -- URL matching and provider dispatch |
| `site/twitter.rs` | Twitter/X via FxTwitter API |
| `site/reddit.rs` | Reddit via JSON API |
| `site/hackernews.rs` | Hacker News via Firebase API |
| `site/github.rs` | GitHub issues/PRs via REST API |
| `site/google/` | Google Workspace export + OOXML parsing |
| `site/youtube.rs` | YouTube via oEmbed |
| `site/wikipedia.rs` | Wikipedia via REST API |
| `site/stackoverflow.rs` | StackOverflow via API |
| `site/mastodon.rs` | Mastodon via ActivityPub |
| `site/linkedin.rs` | LinkedIn via oEmbed + TLS impersonation |
| `site/instagram.rs` | Instagram via oEmbed |

### Streaming and Media

| Module | Purpose |
|--------|---------|
| `stream/` | HLS/DASH streaming with provider-specific extractors |
| `stream/providers/` | Yle, NRK, SVT, DR, and generic providers |
| `stream/backends/` | Native HLS parser, ffmpeg subprocess, streamlink |
| `analyze/` | ASR pipeline via `AsrBackend` trait (FluidAudio, sherpa-onnx, whisper-rs) |
| `analyze/fluidaudio.rs` | FluidAudio subprocess backend (Parakeet TDT v3, Apple Neural Engine) |
| `analyze/diarize.rs` | Speaker diarization via PyAnnote community-1 + WeSpeaker embeddings |
| `annotate/` | Subtitle generation and video overlay composition |

### URL Watching

| Module | Purpose |
|--------|---------|
| `watch/` | URL monitoring subsystem |
| `watch/poller.rs` | Conditional GET polling with adaptive backoff |
| `watch/diff.rs` | Text, semantic, and DOM diff engines |
| `watch/store.rs` | Watch state persistence (`~/.local/share/nab/watches/`) |

### OCR

| Module | Purpose |
|--------|---------|
| `content/ocr.rs` | Apple Vision OCR engine (15 languages, Neural Engine accelerated) |

### Other

| Module | Purpose |
|--------|---------|
| `fingerprint/` | Browser profile generation with auto-updating versions |
| `js_engine.rs` | QuickJS runtime (ES2020, 32MB memory limit) |
| `fetch_bridge.rs` | Fetch API polyfill for QuickJS |
| `form.rs` | HTML form parsing and submission |
| `plugin/` | External plugin system (`~/.config/nab/plugins.toml`) |
| `arena.rs` | Bumpalo arena allocator for response buffering |
| `prefetch.rs` | Early Hints (HTTP 103) parsing |
| `websocket.rs` | WebSocket client with JSON-RPC wrapper |

## Data Flow: Typical Fetch

```
nab fetch https://example.com
  -> CLI parsing (main.rs)
  -> Detect browser cookies (browser_detect.rs)
  -> Generate fingerprint (fingerprint/mod.rs)
  -> Check site providers (site/mod.rs)
     -> If match: provider handles request
     -> If no match: continue
  -> Create HTTP client with cookies + headers (http_client.rs)
  -> SSRF validation (ssrf.rs)
  -> Fetch HTML (HTTP/2 or HTTP/3)
  -> Content conversion (content/ router)
     -> HTML -> markdown
     -> PDF -> markdown
     -> JSON -> passthrough
  -> Output to stdout
```

## Extension Points

1. **New site provider** -- Implement the `SiteProvider` trait in `site/`
2. **New streaming provider** -- Implement `StreamProvider` in `stream/providers/`
3. **New ASR backend** -- Implement the `AsrBackend` trait in `analyze/`
4. **New auth method** -- Extend `CredentialRetriever` in `auth/`
5. **New fingerprint** -- Add a profile function in `fingerprint/mod.rs`
6. **External plugin** -- Add to `~/.config/nab/plugins.toml`

## Performance Characteristics

- **Typical latency:** ~50ms with HTTP/3 and 0-RTT
- **Connection pool:** 10 idle connections per host, 90s timeout
- **Memory:** ~5MB base client, 32MB JS engine limit
- **Token efficiency:** 25x savings (markdown vs raw HTML)
- **Conversion throughput:** 14-28 MB/s (HTML to markdown)

See also: [CLI Reference](CLI-Reference) | [Site Providers](Site-Providers)
