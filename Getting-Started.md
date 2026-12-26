# Getting Started

## Install

Homebrew:

```bash
brew tap MikkoParkkola/tap
brew install nab
```

Ready-made binary, if you have `cargo-binstall`:

```bash
cargo binstall nab
```

From source, with Rust 1.95 or newer:

```bash
cargo install nab
```

Binaries for macOS, Linux and Windows are on the [releases page](https://github.com/MikkoParkkola/nab/releases/latest). The README lists [the file for each platform and how to verify a download](https://github.com/MikkoParkkola/nab/blob/main/README.md#installation).

Check the result:

```bash
nab --version
nab doctor
```

`nab doctor` shows whether you have more than one copy of nab and which one runs.

## First fetches

```bash
# A page as markdown
nab fetch https://example.com

# Save it to a file
nab fetch https://example.com -o page.md

# Only the sections about one topic, within a token limit
nab fetch https://example.com/docs --focus "authentication" --max-output-tokens 2000

# What changed since the last time you used --diff on this page
nab fetch https://example.com/status --diff

# Several pages as one document
nab context https://example.com https://example.org

# A list of URLs from a file, one per line
nab fetch --batch urls.txt --parallel 8
```

By default `nab fetch` uses the cookies of your default browser for the site it fetches. Add `--cookies none` to send none. See [Cookie Authentication](Cookie-Authentication).

nab refuses private and internal network addresses unless you allow them. Use `--allow-private-ip <CIDR>` for one range.

## Pages that need JavaScript

`nab fetch` does not start a browser. If a page comes back nearly empty, try `nab spa <url>`, which looks for the data inside the page. To render the page for real, start Chrome on the same machine with remote debugging and give nab its address:

```bash
nab browser https://example.com --cdp-url 'ws://127.0.0.1:9222/devtools/browser/<id>'
```

## Optional programs

| Program | Needed for |
|---------|------------|
| ffmpeg | Transcribing video and audio (all but WAV files), and some streams |
| yt-dlp | Transcribing a media URL with `nab fetch` |
| [1Password CLI](https://developer.1password.com/docs/cli/get-started/) | `nab login`, `nab auth` and 1Password codes in `nab otp` |

## Next

- [CLI Reference](CLI-Reference)
- [MCP Server](MCP-Server), to use nab from an AI client
- [Getting started guide in the repository](https://github.com/MikkoParkkola/nab/blob/main/docs/getting-started.md)
