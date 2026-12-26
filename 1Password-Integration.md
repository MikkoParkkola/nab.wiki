# 1Password Integration

nab can use logins saved in 1Password. It needs the [1Password CLI](https://developer.1password.com/docs/cli/get-started/) (`op`), signed in:

```bash
brew install 1password-cli
op signin
```

## Which login matches a URL

```bash
nab auth https://github.com
```

This prints the title and user name. The password is shown only as `[present]`. If the login has a one-time code, **the current code is printed**, so take care when you share the output.

## Log in through a form

```bash
nab login https://example.com/login --1password
```

nab finds the login form, fills in the saved login and any hidden fields, adds a one-time code if the site asks for one, and prints the page it ends on. `--1password` is required.

Limits:

- The login must stay on the site where it began. If the site sends you to another one to sign in, log in with your browser and use its [cookies](Cookie-Authentication).
- nab uses a login saved for exactly this host. If it finds only one for a parent domain, it asks you first.
- nab cannot solve a CAPTCHA, so a login page with one will usually fail.
- `nab login` does not save the session for later commands. To stay logged in between calls, use the `login` and `fetch` tools of the [MCP server](MCP-Server) with the same `session` name.

## Sites that use HTTP Basic login

```bash
nab fetch https://internal.example.com --1password
```

This sends the saved login only if the site itself asks for Basic authentication, only over https, and only to the exact site the login is saved for. It does not fill in forms; use `nab login` for that. `nab fetch --help` lists when it refuses.

## Passkeys

nab does not sign in with passkeys. Use your browser for such sites.

See also [OTP and Authentication](OTP-and-Authentication).
