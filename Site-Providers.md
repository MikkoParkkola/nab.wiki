# Site Providers

nab detects URLs for 11 platforms and routes them to specialized extractors. These providers use official APIs or structured data instead of scraping HTML, producing cleaner and more token-efficient output.

## How It Works

When you run `nab fetch <url>`, the `SiteRouter` checks the URL against all registered providers. If a match is found, the provider handles the request directly. If no provider matches, nab falls back to standard HTML fetch with markdown conversion.

## Providers

### Twitter / X

**Patterns:** `x.com/*/status/*`, `twitter.com/*/status/*`

**Method:** FxTwitter API -- fetches tweet content including text, media descriptions, and engagement counts without requiring authentication.

```bash
nab fetch https://x.com/user/status/1234567890
```

### Reddit

**Patterns:** `reddit.com/r/*/comments/*`

**Method:** Reddit JSON API (appends `.json` to the URL). Returns post content, comments, and metadata.

```bash
nab fetch https://www.reddit.com/r/rust/comments/abc123/post_title/
```

### Hacker News

**Patterns:** `news.ycombinator.com/item?id=*`

**Method:** Firebase API (`hacker-news.firebaseio.com`). Fetches the story and comment tree.

```bash
nab fetch https://news.ycombinator.com/item?id=12345678
```

### GitHub

**Patterns:** `github.com/*/*/issues/*`, `github.com/*/*/pull/*`

**Method:** GitHub REST API. Extracts issue/PR title, body, labels, and comments.

```bash
nab fetch https://github.com/rust-lang/rust/issues/12345
```

### Google Workspace

**Patterns:** `docs.google.com/document/d/*`, `docs.google.com/spreadsheets/d/*`, `docs.google.com/presentation/d/*`

**Method:** Google Export API + OOXML parsing. Requires browser cookies for authentication. See [Google Workspace](Google-Workspace) for details.

```bash
nab fetch --cookies brave "https://docs.google.com/document/d/DOCID/edit"
```

### YouTube

**Patterns:** `youtube.com/watch?v=*`, `youtu.be/*`

**Method:** oEmbed API. Returns video title, author, and embed information.

```bash
nab fetch https://www.youtube.com/watch?v=dQw4w9WgXcQ
```

### Wikipedia

**Patterns:** `*.wikipedia.org/wiki/*`

**Method:** Wikipedia REST API. Returns article content in a clean format.

```bash
nab fetch https://en.wikipedia.org/wiki/Rust_(programming_language)
```

### StackOverflow

**Patterns:** `stackoverflow.com/questions/*`

**Method:** StackOverflow API. Returns question, accepted answer, and top answers.

```bash
nab fetch https://stackoverflow.com/questions/12345/question-title
```

### Mastodon

**Patterns:** `*/users/*/statuses/*` (ActivityPub endpoints)

**Method:** ActivityPub protocol. Fetches toot content from any Mastodon-compatible instance.

```bash
nab fetch https://mastodon.social/users/user/statuses/12345
```

### LinkedIn

**Patterns:** `linkedin.com/posts/*`

**Method:** oEmbed API + TLS fingerprint impersonation (via rquest/BoringSSL). LinkedIn rejects non-browser TLS handshakes with HTTP 999, so nab uses Chrome TLS fingerprint emulation for this provider.

```bash
nab fetch https://www.linkedin.com/posts/user_topic-activity-12345
```

### Instagram

**Patterns:** `instagram.com/p/*`, `instagram.com/reel/*`

**Method:** oEmbed API. Returns post metadata and embed information.

```bash
nab fetch https://www.instagram.com/p/ABC123/
```

## Plugin System

You can extend nab with custom site providers via the plugin system. Plugins are external binaries that receive a URL as JSON on stdin and return markdown on stdout.

Configure in `~/.config/nab/plugins.toml`:

```toml
[[plugins]]
name = "my-provider"
binary = "/usr/local/bin/nab-plugin-example"
patterns = ["example\\.com/.*"]
```

**Input (JSON on stdin):**
```json
{"url": "https://example.com/page"}
```

**Output (JSON on stdout):**
```json
{"markdown": "# Page\n\nContent...", "metadata": {"title": "Page"}}
```

See [Architecture](Architecture) for more on extension points.
