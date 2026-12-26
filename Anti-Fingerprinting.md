# Anti-Fingerprinting

Some sites answer differently when a request does not look like it comes from a browser. nab therefore sends the headers of a real browser. Use this only for sites you are allowed to read this way.

## Ordinary requests

For its requests nab picks a Chrome, Firefox or Safari profile: the user agent and the matching accept, language and client hint headers. The browser versions are built into nab and change when you update it. nab does not contact browser makers to look them up.

See some sample profiles:

```bash
nab fingerprint --count 5
```

## Browser-like TLS

A site can also look at how the encrypted connection is set up. nab copies Chrome there in two cases only:

- LinkedIn pages and `nab linkedin`
- `nab fetch --stealth`, for hosts you have listed yourself

```bash
export NAB_STEALTH_ALLOWLIST="partner.example"
nab fetch --stealth https://partner.example/page
```

`--stealth` is for sites that have agreed to be read. It makes no promise to get past any check. The rules and limits are in [docs/stealth-fetch.md](https://github.com/MikkoParkkola/nab/blob/main/docs/stealth-fetch.md).

The Linux ARM64 (glibc) and the static musl release binaries do not include this part.

## Limits

nab is not a browser. It does not draw pages, so it cannot pass a check that needs a real browser or a person, such as a CAPTCHA. When nab meets such a page, it says so. You can then open the page in your own browser and use its [cookies](Cookie-Authentication), or render it with `nab browser`.
