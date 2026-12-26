# Cookie Authentication

nab can read the cookies in your browser and send them with a request. That way it can fetch pages you are already logged in to.

```bash
# Default browser (this is also what happens without the option)
nab fetch https://github.com/notifications

# A specific browser
nab fetch https://github.com/notifications --cookies brave

# No cookies
nab fetch https://example.com --cookies none
```

## Browsers

| Browser | Support |
|---------|---------|
| Brave, Chrome | Built in on macOS. On Linux and Windows nab uses the Python module `browser_cookie3`, which you must install |
| Firefox | Always through `browser_cookie3` |
| Safari | macOS only, always through `browser_cookie3` |
| Edge, Dia | Not supported on their own. nab accepts `edge`, but reads **Chrome's** cookies |

## Where a cookie goes

nab sends a cookie only where the browser would: to the right host and path, and a secure cookie over https only. If a redirect leaves the site, the cookies are dropped. The exceptions are listed in the [getting started guide](https://github.com/MikkoParkkola/nab/blob/main/docs/getting-started.md#fetch-with-browser-cookies).

`nab fetch` does not change your browser's cookies.

## Keychain prompt on macOS

Brave and Chrome keep the key to their cookies in the macOS Keychain, so macOS may ask you for permission. For scripts and background jobs, forbid the prompt:

```bash
NAB_KEYCHAIN_INTERACTION=never nab fetch https://example.com
```

nab then uses only what it can read without asking.

## Export cookies

```bash
nab cookies export github.com --cookies brave -o cookies.txt
```

The file is in Netscape format; `--format playwright` writes a Playwright storage state. Anyone who has the file can use your login, so keep it private.

## If it does not work

- **You get a login page:** log in again in the browser, then retry with that browser's name.
- **No cookies on macOS:** give your terminal Full Disk Access in System Settings, Privacy & Security.
- **The site logs in through a form:** see [1Password Integration](1Password-Integration).
