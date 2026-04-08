# nab Wiki

**Fetch any URL as clean markdown, transcribe audio/video with on-device ASR, and watch URLs for changes -- all locally, no API keys required.**

nab is a single Rust binary that does three things: it **fetches** any URL as clean markdown (with your real browser cookies and anti-bot evasion), it **analyzes** audio/video with on-device multilingual ASR and speaker diarization (131x realtime on Apple Neural Engine), and it **watches** any URL for changes with push notifications. The output is shaped for LLM context windows.

## Quick Links

- **[Getting Started](Getting-Started)** -- Installation and basic usage
- **[CLI Reference](CLI-Reference)** -- Complete command and flag reference
- **[Media Transcription](Media-Transcription)** -- FluidAudio ASR, diarization, `nab analyze`
- **[URL Watching](URL-Watching)** -- `nab watch`, semantic diff, MCP subscriptions
- **[OTP and Authentication](OTP-and-Authentication)** -- `nab otp`, `nab login`, 1Password flows
- **[Site Providers](Site-Providers)** -- Specialized extractors for 11 platforms
- **[Cookie Authentication](Cookie-Authentication)** -- How browser cookie injection works
- **[1Password Integration](1Password-Integration)** -- Credential lookup, TOTP, and passkeys
- **[MCP Server](MCP-Server)** -- nab-mcp setup and tool reference (11 tools, MCP 2025-11-25)
- **[Anti-Fingerprinting](Anti-Fingerprinting)** -- How browser fingerprint spoofing works
- **[Google Workspace](Google-Workspace)** -- Docs, Sheets, and Slides extraction
- **[Architecture](Architecture)** -- Internal design and module organization

## Key Features

- **Multilingual ASR** -- FluidAudio (Parakeet TDT v3) on Apple Neural Engine, 131x realtime, 25 EU languages, speaker diarization
- **URL watching** -- Monitor any URL for changes, semantic diff, MCP subscribable resources
- **Model management** -- `nab models fetch/list/update/verify` for inference binaries
- **Apple Vision OCR** -- 15 languages, Neural Engine accelerated, ~10-50 ms per image
- 11 site-specific API providers (Twitter, Reddit, GitHub, Google Workspace, etc.)
- Browser cookie auth from 6 browsers (Brave, Chrome, Firefox, Safari, Edge, Dia)
- 1Password credential lookup with TOTP/MFA and passkey support
- Query-focused extraction (`--focus`) and token budget (`--max-tokens`)
- HTTP/2 multiplexing, HTTP/3 (QUIC) with 0-RTT, TLS 1.3
- Anti-fingerprinting with Chrome/Firefox/Safari profile generation
- PDF-to-markdown with table detection
- MCP 2025-11-25 server with 11 tools, 3 prompts, subscribable resources, sampling, Streamable HTTP

## Resources

- [GitHub Repository](https://github.com/MikkoParkkola/nab)
- [Crates.io](https://crates.io/crates/nab)
- [API Documentation (docs.rs)](https://docs.rs/nab)
- [Changelog](https://github.com/MikkoParkkola/nab/blob/main/CHANGELOG.md)
- [Contributing Guide](https://github.com/MikkoParkkola/nab/blob/main/CONTRIBUTING.md)
