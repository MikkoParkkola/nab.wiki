# nab Wiki

**Fetch any URL as clean markdown -- with your browser cookies, anti-bot evasion, and 25x fewer tokens than raw HTML.**

nab is a local, token-optimized HTTP client built for LLM pipelines. It converts web pages to clean markdown, injects your real browser session cookies for authenticated content, and spoofs browser fingerprints to bypass bot detection.

## Quick Links

- **[Getting Started](Getting-Started)** -- Installation and basic usage
- **[CLI Reference](CLI-Reference)** -- Complete command and flag reference
- **[Site Providers](Site-Providers)** -- Specialized extractors for 11 platforms
- **[Cookie Authentication](Cookie-Authentication)** -- How browser cookie injection works
- **[1Password Integration](1Password-Integration)** -- Credential lookup, TOTP, and passkeys
- **[MCP Server](MCP-Server)** -- nab-mcp setup and tool reference
- **[Anti-Fingerprinting](Anti-Fingerprinting)** -- How browser fingerprint spoofing works
- **[Google Workspace](Google-Workspace)** -- Docs, Sheets, and Slides extraction
- **[Architecture](Architecture)** -- Internal design and module organization

## Key Features

- 11 site-specific API providers (Twitter, Reddit, GitHub, Google Workspace, etc.)
- Browser cookie auth from 6 browsers (Brave, Chrome, Firefox, Safari, Edge, Dia)
- 1Password credential lookup with TOTP/MFA and passkey support
- HTTP/2 multiplexing, HTTP/3 (QUIC) with 0-RTT, TLS 1.3
- Anti-fingerprinting with Chrome/Firefox/Safari profile generation
- Query-focused extraction (BM25-lite scoring, top-20% relevant sections)
- Token budget enforcement (structure-aware truncation, P0-P4 priority)
- Prefetch link graph (same-site links with eTLD+1 filtering)
- Persistent named sessions with LRU eviction
- CSS extractor plugins (define custom extractors in `plugins.toml`)
- `NabError` typed error hierarchy (9 semantic variants)
- PDF-to-markdown with table detection
- QuickJS engine for SPA data extraction
- Native MCP server (protocol 2025-11-25) with structured content and output schemas
- HTTP and SOCKS5 proxy support

## Resources

- [GitHub Repository](https://github.com/MikkoParkkola/nab)
- [Crates.io](https://crates.io/crates/nab)
- [API Documentation (docs.rs)](https://docs.rs/nab)
- [Changelog](https://github.com/MikkoParkkola/nab/blob/main/CHANGELOG.md)
- [Contributing Guide](https://github.com/MikkoParkkola/nab/blob/main/CONTRIBUTING.md)
