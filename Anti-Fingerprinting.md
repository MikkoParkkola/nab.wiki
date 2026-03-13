# Anti-Fingerprinting

nab generates realistic browser fingerprints to avoid bot detection. Every request uses a complete browser profile that includes User-Agent, client hints, accept headers, and TLS characteristics matching a real browser.

## How It Works

### Profile Generation

nab generates fingerprint profiles for three browser families:

| Browser | Market Share Weight | Key Characteristics |
|---------|-------------------|---------------------|
| Chrome | 65% | Sec-CH-UA headers, Brotli+Zstd, full client hints |
| Safari | 20% | macOS only, no Sec-CH-UA, no Zstd |
| Firefox | 10% | No Sec-CH-UA, Brotli+Zstd |

When `random_profile()` is called (the default), it selects a browser type weighted by market share, then randomizes the platform (Windows 65%, macOS 20%, Linux 15%) and language preferences.

### Headers Included

Each profile generates a complete set of browser-accurate headers:

| Header | Example (Chrome) |
|--------|-----------------|
| `User-Agent` | `Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/136.0.7103.92 Safari/537.36` |
| `Accept` | `text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,image/apng,*/*;q=0.8` |
| `Accept-Language` | `en-US,en;q=0.9,de;q=0.8` |
| `Accept-Encoding` | `gzip, deflate, br, zstd` |
| `Sec-CH-UA` | `"Google Chrome";v="136", "Chromium";v="136", "Not_A Brand";v="24"` |
| `Sec-CH-UA-Mobile` | `?0` |
| `Sec-CH-UA-Platform` | `"Windows"` |
| `Sec-Fetch-Dest` | `document` |
| `Sec-Fetch-Mode` | `navigate` |
| `Sec-Fetch-Site` | `none` |
| `Sec-Fetch-User` | `?1` |
| `Upgrade-Insecure-Requests` | `1` |
| `Cache-Control` | `max-age=0` |

Firefox and Safari omit Sec-CH-UA headers, matching real browser behavior.

### Version Auto-Update

Browser version strings are automatically updated from official APIs:

- **Chrome** -- Checked every 14 days (Chrome releases every 4 weeks)
- **Firefox** -- Checked every 14 days
- **Safari** -- Checked every 180 days (quarterly releases)

Versions are cached in `~/.nab/fingerprint_versions.json`. If the update API is unreachable, nab falls back to the cached or built-in defaults.

### TLS Fingerprint Impersonation

For sites that check TLS handshake fingerprints (JA3/JA4), nab uses `rquest` (a reqwest fork with BoringSSL) to produce browser-identical TLS fingerprints. This is currently used for:

- **LinkedIn** -- Rejects non-browser TLS stacks with HTTP 999

The `impersonate_client` module selects the appropriate browser emulation (e.g., Chrome 136) and lets rquest handle the complete TLS fingerprint, including cipher suites, extensions, and ALPN.

## CLI Usage

Generate and inspect fingerprint profiles:

```bash
# Generate 5 random profiles
nab fingerprint -c 5

# The MCP server also exposes this as a tool
```

## What Gets Spoofed

| Signal | Spoofed | Notes |
|--------|---------|-------|
| User-Agent string | Yes | Matches real browser versions |
| Client hint headers | Yes | Chrome only (Firefox/Safari don't send them) |
| Accept/encoding headers | Yes | Per-browser accurate |
| TLS cipher suites | Yes | Via rquest/BoringSSL (select domains) |
| TLS extensions | Yes | Via rquest/BoringSSL (select domains) |
| HTTP/2 settings | Partial | Uses standard settings |
| JavaScript navigator | No | QuickJS, not a full browser |
| Canvas/WebGL fingerprint | No | Not applicable (no rendering) |

## What Is NOT Spoofed

nab is not a headless browser. It does not execute page JavaScript for fingerprinting purposes, render visual elements, or maintain a persistent browser state. Sites that require solving JavaScript challenges (Cloudflare Turnstile, etc.) will not be bypassed by fingerprint spoofing alone.

See also: [Architecture](Architecture) | [Cookie Authentication](Cookie-Authentication)
