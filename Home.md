# nab Wiki

Give nab a link and get readable text back, ready for an AI assistant: web pages, PDFs, Google documents, audio and video. It runs on your own machine.

nab is a command line program (`nab`) and an MCP server (`nab-mcp`). This wiki describes version **0.15.0**. For the options of any command, run `nab <command> --help`: that text always matches the version you have installed.

```bash
nab fetch https://example.com
```

## Limits

- **PDF:** the standard builds use a simple extractor, so complex layouts, tables and non-English characters can suffer, and a scanned PDF gives no text.
- **Google Docs, Sheets and Slides:** you must be logged in to Google in your browser. See [Google Workspace](Google-Workspace).
- **Audio and video:** the standard builds transcribe only on Macs with Apple Silicon. See [Media Transcription](Media-Transcription).
- **Pictures:** text in pictures is read only when they are part of a web page, and only on macOS. A direct link to a picture gives its type and size.
- **RSS and Atom feeds:** returned as raw XML, not as a list of entries.
- **Word, Excel and PowerPoint files:** not read.

## Protection against hidden instructions

Web pages can carry text written for an AI model rather than for you. Before `nab fetch` prints a page, it removes such hidden markup and reports it, then scans the text for known prompt-injection, secret-leak and similar patterns and blanks out what matches. This is on by default. Set `NAB_YARA_ACTION=refuse` to reject such a page instead. Pattern matching cannot catch everything, so still treat fetched text as untrusted. Details: [README, Security](https://github.com/MikkoParkkola/nab/blob/main/README.md#security-prompt-injection-defense).

## Pages

- [Getting Started](Getting-Started): install nab and make the first fetch
- [CLI Reference](CLI-Reference): what each command is for
- [MCP Server](MCP-Server): use nab from an AI client
- [Media Transcription](Media-Transcription): audio and video to text
- [URL Watching](URL-Watching): get told when a page changes
- [Site Providers](Site-Providers): sites with their own reader
- [Google Workspace](Google-Workspace): Docs, Sheets and Slides
- [Cookie Authentication](Cookie-Authentication): read pages you are logged in to
- [1Password Integration](1Password-Integration): log in with a saved login
- [OTP and Authentication](OTP-and-Authentication): one-time codes and login limits
- [Anti-Fingerprinting](Anti-Fingerprinting): how requests look to a site
- [Architecture](Architecture): how the code is organised

## Licence

The core is MIT. Some modules, among them login and cookies, browser fingerprints, site readers and the content screening, are under PolyForm Noncommercial 1.0.0, and commercial use of those needs a separate licence. See [LICENSE.md](https://github.com/MikkoParkkola/nab/blob/main/LICENSE.md) and [COMMERCIAL.md](https://github.com/MikkoParkkola/nab/blob/main/COMMERCIAL.md).

## Links

- [Repository](https://github.com/MikkoParkkola/nab)
- [Changelog](https://github.com/MikkoParkkola/nab/blob/main/CHANGELOG.md)
- [Crate](https://crates.io/crates/nab) and [library documentation](https://docs.rs/nab)
- [Contributing](https://github.com/MikkoParkkola/nab/blob/main/CONTRIBUTING.md)
