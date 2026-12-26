# Site Providers

For some sites nab has its own reader. It uses the site's API or the data inside the page instead of converting the whole page. You do not need an option: `nab fetch <url>` picks the reader from the URL. If a reader fails, nab fetches the page in the ordinary way. If the site refuses the reader, nab tells you so.

| Site | Pages |
|------|-------|
| X / Twitter | Single posts |
| Reddit | Posts with comments |
| Hacker News | Items and front page |
| GitHub | Issues, pull requests and a repository's README |
| Stack Overflow | Questions with top answers |
| Bluesky | Profiles and posts |
| Mastodon | Posts (`/@user/<number>`) on a list of known servers |
| Instagram | Posts and reels (basic details) |
| LinkedIn | Posts and articles. Profiles, companies and activity need your browser's cookies |
| YouTube | Video details, when the video is not transcribed |
| Wikipedia | Articles |
| Substack | Articles |
| LessWrong and GreaterWrong | Posts |
| Yle Areena, SVT Play, NRK TV, DR TV | Programme details and episode lists |
| Google Docs, Sheets, Slides | See [Google Workspace](Google-Workspace) |

A YouTube URL is first treated as media and transcribed, if the tools for that are installed. Add `--no-transcribe` to get the video details. See [Media Transcription](Media-Transcription).

A request you shape yourself, with `-X`, `--data` or `--add-header`, goes straight to the URL and skips the readers.

Reading X Articles (`x.com/i/article/...`) is experimental and needs a build with the `browser` feature. See the [README](https://github.com/MikkoParkkola/nab/blob/main/README.md#site-providers).

## Change or add a reader

Most readers are small rule files. List them, or copy them to `~/.config/nab/sites/` to edit:

```bash
nab rules list
nab rules export
```

Your own file wins over the built-in one.

To pick out part of a page with CSS selectors, add an entry to `~/.config/nab/plugins.toml`:

```toml
[[plugins]]
name = "internal-wiki"
type = "css"
patterns = ["wiki\\.example\\.com/.*"]

[plugins.content]
selector = "div.wiki-content"
remove = ["nav.breadcrumbs"]

[plugins.metadata]
title = "h1.page-title"
```
