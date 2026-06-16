# Installation

Use this guide for a new SeddleUp installation. It starts with a private local
container, then points to the two supported public deployment paths.

## Step 1: Choose a Deployment Path

Pick one path before editing configuration:

| Path | Best for | Public entry point |
| --- | --- | --- |
| Single Docker container | Local testing, private LAN use, first validation | `http://localhost:3000` or a manually configured reverse proxy |
| Docker Compose with Cloudflare Tunnel | Public hosting without opening inbound firewall ports | Cloudflare Tunnel forwards to `http://seddleup:3000` |
| Docker Compose with Nginx and Let's Encrypt | Public hosting on a server with ports `80` and `443` open | Nginx terminates HTTPS and proxies to `seddleup:3000` |

Start with the single-container flow if you are validating SeddleUp for the
first time. Move to Cloudflare Tunnel or Nginx after the app starts cleanly and
the database volume is confirmed.

## Step 2: Confirm Prerequisites

Install or prepare:

- Docker Engine with the Docker Compose plugin.
- A persistent Docker volume for `/app/data`.
- A public HTTPS hostname for production, such as `app.example.com`.
- SMTP credentials if password resets, email verification, invitations, or
  email MFA should work.
- OAuth provider credentials if Google, GitHub, Discord, or Facebook login will
  be enabled.

For public deployments, decide which process owns TLS before starting. Use
Cloudflare Tunnel when Cloudflare should publish the hostname. Use the Nginx
profile when the server should receive public web traffic directly.

## Step 3: Create the Environment File

Create `.env` from the example in the application repository:

```bash
cp .env.docker.example .env
```

Generate three separate secrets:

```bash
openssl rand -base64 32
openssl rand -base64 32
openssl rand -base64 32
```

Set the required values:

```env
NODE_ENV=production
DATABASE_URL=file:/app/data/seddleup.db
NEXTAUTH_URL=http://localhost:3000
PUBLIC_APP_URL=http://localhost:3000
AUTH_URL=http://localhost:3000
NEXTAUTH_SECRET=paste-one-generated-secret-here
TOKEN_DIGEST_SECRET=paste-a-different-generated-secret-here
AUTH_CONFIG_ENCRYPTION_KEY=paste-a-third-generated-secret-here
SMTP_ENABLED=false
```

For a public hostname, replace the three URL values with the same HTTPS origin:

```env
NEXTAUTH_URL=https://app.example.com
PUBLIC_APP_URL=https://app.example.com
AUTH_URL=https://app.example.com
```

See [Configuration](Configuration) for the full environment reference.

## Step 4: Start a Private Container

Create the data volume:

```bash
docker volume create seddleup_data
```

Pull and start the published image:

```bash
docker pull ghcr.io/cryptnetworks/seddleup:latest

docker run --name seddleup \
  -p 3000:3000 \
  -v seddleup_data:/app/data \
  --env-file .env \
  ghcr.io/cryptnetworks/seddleup:latest
```

Open `http://localhost:3000`.

On startup, the container validates configuration, generates Prisma Client,
applies database migrations, and starts the Next.js production server. SQLite
data is written to `/app/data/seddleup.db` inside the mounted volume.

## Step 5: Verify the Install

Confirm the app is running:

```bash
curl http://localhost:3000/api/health
docker logs seddleup
```

The health endpoint checks database connectivity. If the container exits before
the app starts, check [Troubleshooting](Troubleshooting) for the required secret
and database checks.

## Step 6: Configure Email

SeddleUp can run with `SMTP_ENABLED=false`, but production installs should
configure SMTP before inviting users. Email is used for account verification,
password resets, invitations, and email-code MFA.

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

Use `SMTP_SECURE=false` with STARTTLS on port `587`. Use
`SMTP_SECURE=true` only for implicit TLS ports such as `465`.

See [Email and MFA](Email-and-MFA) for the email and MFA behavior.

## Step 7: Publish the App

Choose one public deployment page:

- [Cloudflare Tunnel Deployment](Cloudflare-Tunnel-Deployment) for outbound-only
  publishing through Cloudflare.
- [Nginx and Let's Encrypt Deployment](Nginx-and-Lets-Encrypt-Deployment) for a
  server-hosted public reverse proxy and automated certificates.

Before switching to either public path, update `.env` so `NEXTAUTH_URL`,
`AUTH_URL`, and `PUBLIC_APP_URL` all use the final HTTPS URL.

## Step 8: Configure Admin and Login Options

After the app is reachable at its final URL:

1. Sign in with the initial account flow supported by the application.
2. Configure admin-owned settings from the admin portal.
3. Add OAuth providers only after the public URL values are correct.
4. Test credential login, password reset, email verification, and any enabled
   OAuth provider.

See [Admin and OAuth Providers](Admin-and-OAuth-Providers) for provider setup,
account linking, and token handling details.

## Step 9: Back Up the Database

Create a backup before inviting production users:

```bash
mkdir -p backups
docker run --rm \
  -v seddleup_data:/data \
  -v "$PWD/backups:/backup" \
  alpine sh -c 'cp /data/seddleup.db /backup/seddleup-$(date +%Y%m%d-%H%M%S).db'
```

Review [Backups and Updates](Backups-and-Updates) before updating the image or
restoring data.

## Step 10: Keep the Install Current

For single-container installs, pull the latest image and recreate the container.
For Compose installs, back up data first, then run the matching Compose update
commands for the selected profile.

The container entrypoint applies database migrations automatically during
startup. Keep the persistent `/app/data` volume attached whenever the container
is recreated.
