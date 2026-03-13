# Cookie Authentication

nab reads your existing browser cookies and injects them into HTTP requests, letting you access authenticated content without login flows or API keys.

## Supported Browsers

| Browser | Platform | Storage Format |
|---------|----------|---------------|
| Brave | macOS | SQLite + AES-128-CBC (Keychain) |
| Chrome | macOS | SQLite + AES-128-CBC (Keychain) |
| Firefox | macOS | SQLite (profiles directory) |
| Safari | macOS | Binary cookies file |
| Edge | macOS | SQLite + AES-128-CBC (Keychain) |
| Dia | macOS | SQLite |

## Usage

```bash
# Auto-detect your default browser
nab fetch https://github.com/notifications --cookies auto

# Specify a browser explicitly
nab fetch https://github.com/notifications --cookies brave

# Disable cookies entirely
nab fetch https://example.com --cookies none
```

The `--cookies` flag defaults to `auto`, which detects your system's default browser.

## How It Works

### Cookie Extraction Pipeline

1. **Browser detection** -- `detect_default_browser()` identifies the system default browser via macOS Launch Services
2. **Database location** -- nab locates the cookie database for the selected browser
3. **Decryption** (Chromium-based browsers):
   - Retrieves the encryption key from macOS Keychain (e.g., "Brave Safe Storage")
   - Derives the AES-128-CBC key via PBKDF2-SHA1 (salt: `saltysalt`, 1003 iterations, 16-byte key)
   - Decrypts cookie values using AES-128-CBC with IV of 16 space bytes (`0x20`)
   - Strips SHA-256 domain prefix for schema v24+ databases (Chrome 130+, Brave 1.70+)
4. **Cookie injection** -- Matching cookies are formatted as a `Cookie` header and attached to the request
5. **Profile headers** -- Browser fingerprint headers are applied alongside cookies for consistency

### Domain Matching

nab matches cookies by domain, including subdomain handling. For a request to `api.github.com`, cookies for both `.github.com` and `api.github.com` are included.

### Cookie Scope

nab only reads cookies. It never writes to or modifies your browser's cookie database. The cookies are used for a single request (or batch of requests) and are not persisted by nab.

## Security Considerations

- nab accesses cookie databases directly through the filesystem, which requires the same user-level file permissions as the browser itself
- On macOS, the first access to Chromium cookie encryption keys triggers a Keychain access prompt
- Cookie values are held in memory only for the duration of the request
- The `--cookies none` flag disables all cookie extraction

## Exporting Cookies

Export cookies for external use in Netscape format:

```bash
nab cookies export github.com --cookies brave
```

## Troubleshooting

**"No cookies found"** -- Ensure you are logged in to the site in the specified browser and that the browser is not running in private/incognito mode.

**Keychain prompt on macOS** -- When nab first accesses Chromium cookie encryption keys, macOS asks for Keychain permission. Click "Always Allow" to avoid repeated prompts.

**Stale session** -- If a site returns a login page despite cookies, your session may have expired. Re-login in the browser and try again.

See also: [1Password Integration](1Password-Integration) for credential-based authentication.
