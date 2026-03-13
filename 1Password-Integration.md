# 1Password Integration

nab integrates with 1Password CLI (`op`) for credential lookup, auto-login with CSRF handling, TOTP/MFA support, and passkey authentication.

## Prerequisites

Install the 1Password CLI and authenticate:

```bash
# Install
brew install 1password-cli

# Authenticate
op signin
```

Verify it works:

```bash
op whoami
```

## Credential Lookup

Look up credentials for a URL without exposing secrets:

```bash
nab auth https://github.com
```

This searches 1Password for matching credentials and shows: title, username, TOTP availability, and passkey credential ID (if present). Passwords are shown as `[present]` and never printed.

## Auto-Login

nab can automatically log in to websites using 1Password credentials:

```bash
# Auto-detect login form, fill credentials, submit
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
6. Handles MFA/2FA challenges (TOTP auto-fill via `op`)
7. Returns the authenticated page content

## Fetching with 1Password

Use `--1password` with `fetch` for sites that need credentials:

```bash
nab fetch https://internal.company.com/dashboard --1password
```

## TOTP / OTP Codes

Retrieve one-time passwords from 1Password:

```bash
nab otp github.com
nab otp slack.com
```

This calls `op item get --otp` to retrieve the current TOTP code for the specified domain.

## MFA Handling

nab detects MFA challenges during login and handles them automatically:

| MFA Type | Method |
|----------|--------|
| TOTP | Auto-filled from 1Password |
| SMS | Notification via Pushover/Telegram (env vars) |
| Email | Notification via Pushover/Telegram (env vars) |
| Push | Waits for approval |

MFA notification environment variables:

```bash
export PUSHOVER_USER=your_user_key
export PUSHOVER_TOKEN=your_app_token
# or
export TELEGRAM_BOT_TOKEN=your_bot_token
export TELEGRAM_CHAT_ID=your_chat_id
```

## Passkey / WebAuthn

nab supports native passkey authentication via 1Password's open-source library. When a site requires WebAuthn, nab can use passkey credentials stored in 1Password.

This feature requires the `passkey` crate and is available when matching credentials include a `passkey_credential_id`.

## Form Submission with CSRF

The `submit` command combines 1Password with smart form handling:

```bash
nab submit https://example.com/login \
  --1password \
  --field "remember=true" \
  --csrf-from "input[name=_token]"
```

This fetches the form page, extracts all hidden fields and the CSRF token, merges 1Password credentials, and submits.

## MCP Server Usage

The MCP server exposes 1Password features through two tools:

- **`auth_lookup`** -- Search for credentials matching a URL
- **`login`** -- Full auto-login flow

See [MCP Server](MCP-Server) for configuration details.
