# Configuration

SeddleUp reads configuration from environment variables. Docker deployments
should start from `.env.docker.example`.

Configuration has three layers:

1. Required runtime values that let the app boot.
2. Public URL values that make sessions, email links, OAuth redirects, and
   reverse proxies agree on the same origin.
3. Optional feature values for SMTP, uploads, item lookup, Discord, and OAuth
   providers.

## Required Values

```env
NODE_ENV=production
DATABASE_URL=file:/app/data/seddleup.db
NEXTAUTH_URL=https://app.example.com
PUBLIC_APP_URL=https://app.example.com
NEXTAUTH_SECRET=generate-a-long-random-secret
TOKEN_DIGEST_SECRET=generate-a-long-random-secret
AUTH_CONFIG_ENCRYPTION_KEY=generate-a-long-random-secret
```

`DATABASE_URL` should point at `/app/data/seddleup.db` for Docker installs so
the SQLite database lives in the persistent volume instead of the container
filesystem.

`AUTH_URL` should also match the public URL when deployed behind a proxy:

```env
AUTH_URL=https://app.example.com
```

## Secrets

Generate separate values and keep them in your deployment secret store:

```bash
openssl rand -base64 32
openssl rand -base64 32
openssl rand -base64 32
```

- `NEXTAUTH_SECRET` signs NextAuth session tokens.
- `TOKEN_DIGEST_SECRET` keys stored one-time token digests.
- `AUTH_CONFIG_ENCRYPTION_KEY` encrypts saved OAuth provider client secrets.

Changing `TOKEN_DIGEST_SECRET` invalidates outstanding password reset, email verification, MFA session handoff, and OAuth handoff tokens. Back up `AUTH_CONFIG_ENCRYPTION_KEY`. Losing it prevents decrypting stored provider secrets.

Do not reuse one value for all three settings. Rotating them has different
operational effects, and separating them limits the blast radius of a leaked
secret.

## Public URL Values

For public deployments, these should all be the public HTTPS URL:

```env
NEXTAUTH_URL=https://app.example.com
AUTH_URL=https://app.example.com
PUBLIC_APP_URL=https://app.example.com
```

If OAuth redirects to `localhost`, HTTP, or `0.0.0.0`, these values are usually wrong or missing.

Set these values before creating OAuth provider applications. Provider callback
URLs should be registered against the same public origin users will open in the
browser.

## Compose Profiles

Use one public deployment profile at a time:

```env
COMPOSE_PROFILES=cloudflare
```

or:

```env
COMPOSE_PROFILES=nginx
```

Leave `COMPOSE_PROFILES` empty only when running the private app container without a public deployment profile.

## SMTP

SMTP is optional but recommended for production. Without SMTP, SeddleUp can
start, but users cannot receive password reset, verification, invitation, or
email MFA messages.

```env
SMTP_ENABLED=true
SMTP_HOST=smtp.example.com
SMTP_PORT=587
SMTP_SECURE=false
SMTP_USER=your-smtp-username
SMTP_PASSWORD=your-smtp-password
SMTP_FROM=no-reply@app.example.com
EMAIL_APP_NAME="SeddleUp"
PASSWORD_RESET_TOKEN_MINUTES=45
```

Use `SMTP_SECURE=false` for port `587` with STARTTLS. Use `SMTP_SECURE=true` for implicit TLS ports such as `465`.

Set `SMTP_FROM` to an address your mail provider is allowed to send from. Keep
`EMAIL_APP_NAME` set to `SeddleUp` so user-facing mail matches the app branding.

## Receipts

```env
RECEIPT_UPLOAD_ENABLED=false
RECEIPT_UPLOAD_DIR=uploads/receipts
MAX_RECEIPT_UPLOAD_MB=10
```

Receipt uploads are disabled until `RECEIPT_UPLOAD_ENABLED=true` is set. For
Docker, prefer `RECEIPT_UPLOAD_DIR=/app/data/uploads/receipts` so uploaded files
live in the persistent app volume and are not served as static public files.

If uploads are enabled, include the upload directory in backup and restore
procedures along with the SQLite database.

## Item Lookup

```env
ITEM_LOOKUP_ENABLED=false
ITEM_LOOKUP_PROVIDER=mock
ITEM_LOOKUP_CACHE_TTL_SECONDS=3600
AMAZON_API_KEY=
AMAZON_ASSOCIATE_TAG=
WALMART_API_KEY=
TARGET_API_KEY=
```

The mock provider is available for development and tests. Real retailer
providers should remain disabled until official API credentials and provider
implementations are configured.

## Discord

```env
APP_BASE_URL=https://app.example.com
DISCORD_ENABLED=false
DISCORD_BOT_TOKEN=
DISCORD_CLIENT_ID=
DISCORD_CLIENT_SECRET=
DISCORD_PUBLIC_KEY=
DISCORD_GUILD_ID=
```

Set `DISCORD_ENABLED=true` only when the public key and bot credentials are
configured. Configure Discord interactions to call `/api/discord/interactions`
on the public app URL. `DISCORD_GUILD_ID` is optional and useful for development
command registration.

## Preflight Checklist

Before starting or recreating the production container, confirm:

- `NODE_ENV=production`.
- `DATABASE_URL=file:/app/data/seddleup.db`.
- `NEXTAUTH_URL`, `AUTH_URL`, and `PUBLIC_APP_URL` match the final public URL.
- The three required secrets are unique generated values.
- SMTP is configured when users need email-driven flows.
- Exactly one Compose profile is selected for public deployment.
