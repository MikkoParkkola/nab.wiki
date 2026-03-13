# Getting Started

## Installation

### Homebrew (macOS / Linux)

```bash
brew tap MikkoParkkola/tap
brew install nab
```

### From crates.io (requires Rust 1.93+)

```bash
cargo install nab
```

### Pre-built binary

```bash
cargo binstall nab
```

Or download from [GitHub Releases](https://github.com/MikkoParkkola/nab/releases):

| Platform | Binary |
|----------|--------|
| macOS Apple Silicon | `nab-aarch64-apple-darwin` |
| macOS Intel | `nab-x86_64-apple-darwin` |
| Linux x86_64 | `nab-x86_64-unknown-linux-gnu` |
| Linux ARM64 | `nab-aarch64-unknown-linux-gnu` |
| Windows x64 | `nab-x86_64-pc-windows-msvc.exe` |

### From source

```bash
git clone https://github.com/MikkoParkkola/nab.git
cd nab && cargo install --path .
```

## Basic Usage

### Fetch a page as markdown

```bash
nab fetch https://example.com
```

### Fetch with browser cookies

```bash
# Auto-detect default browser
nab fetch https://github.com/notifications --cookies auto

# Force a specific browser
nab fetch https://github.com/notifications --cookies brave
```

### Use 1Password credentials

```bash
nab fetch https://internal.company.com --1password
```

### PDF extraction

```bash
nab fetch https://example.com/report.pdf
nab fetch https://arxiv.org/pdf/2301.00001 -o paper.md
```

### Output formats

```bash
# Default human-readable output
nab fetch https://example.com --format full

# Minimal output (STATUS SIZE TIME)
nab fetch https://example.com --format compact

# JSON output
nab fetch https://example.com --format json

# Raw HTML (skip markdown conversion)
nab fetch https://example.com --raw-html
```

### Save to file

```bash
nab fetch https://example.com -o output.md
```

### Custom HTTP method and data

```bash
nab fetch https://api.example.com -X POST -d '{"key": "value"}'
```

### Batch fetching

```bash
# From comma-separated URLs
nab bench "https://example.com,https://httpbin.org/get" -i 5

# From a file (one URL per line, # comments allowed)
nab fetch https://example.com --batch urls.txt --parallel 10
```

### Content diff tracking

```bash
# Show what changed since the last fetch
nab fetch https://example.com/status --diff
```

Snapshots are stored in `~/.nab/snapshots/`.

## Optional Dependencies

- **ffmpeg** -- for `stream` and `analyze` commands: `brew install ffmpeg`
- **1Password CLI** -- for credential integration: [Install guide](https://developer.1password.com/docs/cli/get-started/)
- **pdfium** -- for PDF extraction (bundled with Chromium, or via pypdfium2)

## Next Steps

- [CLI Reference](CLI-Reference) -- All commands and flags
- [Site Providers](Site-Providers) -- Platform-specific extractors
- [Cookie Authentication](Cookie-Authentication) -- How cookie injection works
- [MCP Server](MCP-Server) -- Claude Code integration
