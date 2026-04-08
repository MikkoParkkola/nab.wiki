# OTP and Authentication

nab provides three commands for authentication workflows: `nab otp` for TOTP codes, `nab login` for auto-login, and `nab auth` for credential lookup. All use 1Password CLI as the credential backend.

## Prerequisites

Install the 1Password CLI and authenticate:

```bash
brew install 1password-cli
op signin
```

## `nab otp` -- Retrieve TOTP Codes

Get the current TOTP code for any domain stored in 1Password:

```bash
nab otp github.com
nab otp slack.com
nab otp aws.amazon.com
```

This calls `op item get --otp` under the hood. The domain is matched against 1Password entries by URL.

### MCP Usage

From Claude Code or another MCP client, the `auth_lookup` tool can check TOTP availability for a URL. The actual OTP retrieval is handled automatically during `login` flows.

## `nab login` -- Auto-Login

Automatically log in to a website using 1Password credentials with CSRF and MFA handling:

```bash
# Basic auto-login
nab login https://internal.company.com --1password

# Save session cookies for future requests
nab login https://internal.company.com --1password --save-session
```

The login flow:

1. Fetches the login page
2. Detects login form fields
3. Retrieves credentials from 1Password
4. Extracts hidden fields and CSRF tokens
5. Submits the form
6. Handles MFA/2FA challenges (TOTP auto-fill, SMS/email notification, push wait)
7. Returns the authenticated page content

### Persistent Sessions

With `--save-session`, login cookies are stored and reused for subsequent `nab fetch` calls using the `--session` flag:

```bash
nab login https://example.com --1password --save-session
nab fetch https://example.com/dashboard --session default
```

Sessions are stored in `~/.nab/sessions/`.

## `nab auth` -- Credential Lookup

Check what credentials are available for a URL without exposing secrets:

```bash
nab auth https://github.com
```

Shows: title, username, TOTP availability, and passkey credential ID (if present). Passwords are displayed as `[present]` and never printed.

## MFA Handling

nab detects MFA challenges during login and handles them automatically:

| MFA Type | Method |
|----------|--------|
| TOTP | Auto-filled from 1Password |
| SMS | Notification via Pushover/Telegram |
| Email | Notification via Pushover/Telegram |
| Push | Waits for approval |

Configure notification delivery:

```bash
# Pushover
export PUSHOVER_USER=your_user_key
export PUSHOVER_TOKEN=your_app_token

# Telegram
export TELEGRAM_BOT_TOKEN=your_bot_token
export TELEGRAM_CHAT_ID=your_chat_id
```

## Passkey / WebAuthn

nab supports native passkey authentication via 1Password. When a site requires WebAuthn, nab can use passkey credentials stored in 1Password. This requires matching credentials with a `passkey_credential_id`.

## MCP Tools

| Tool | Description |
|------|-------------|
| `auth_lookup` | Search for credentials matching a URL |
| `login` | Full auto-login flow with TOTP support |

### Elicitation

The MCP server supports interactive credential input via elicitation (form mode) and OAuth/SSO redirects (URL mode) for Google, GitHub, Microsoft, Apple, Facebook, and 8 more providers.

See also: [1Password Integration](1Password-Integration) | [Cookie Authentication](Cookie-Authentication) | [MCP Server](MCP-Server)
