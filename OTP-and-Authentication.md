# OTP and Authentication

## Which way to log in

| Situation | Use |
|-----------|-----|
| You are logged in to the site in your browser | [`--cookies`](Cookie-Authentication) |
| The site has a login form and the login is in 1Password | [`nab login`](1Password-Integration) |
| The site uses HTTP Basic login | [`nab fetch --1password`](1Password-Integration) |
| The login goes through another site, a passkey or a CAPTCHA | Log in with your browser, then use `--cookies` |
| An AI client needs to stay logged in | The `login` tool of the [MCP server](MCP-Server) with a `session` name |

## Get a one-time code

```bash
nab otp github.com
```

nab looks in this order and prints the first code it finds:

1. The one-time code saved with the login in 1Password. This needs the [1Password CLI](https://developer.1password.com/docs/cli/get-started/), signed in.
2. Text messages, through Beeper.
3. Email, through Gmail.

Steps 2 and 3 work only if you have a command line MCP client set up with Beeper and Gmail servers. Without it they find nothing.

## During a login

When a site asks for a code after the password, `nab login` uses the one-time code of the same 1Password login. If that login has none, it tries text messages and email as above. It cannot approve a prompt in a phone app.

## In an AI client

If no login is saved, the `login` tool can ask you for the user name and then open a page on your own machine for the password. This works when the client runs `nab-mcp` locally and supports opening a URL for the user. For a sign-in with another provider the tool sends you to your browser, and nab does not see the result.
