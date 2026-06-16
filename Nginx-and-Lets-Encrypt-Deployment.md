# Nginx and Let's Encrypt Deployment

The `nginx` Compose profile runs a public Nginx reverse proxy and Certbot DNS-01 certificate automation.

Use this path when the server will receive public traffic on ports `80` and
`443` and should manage certificates through Let's Encrypt.

## Services

- `seddleup`: private Next.js app on internal port `3000`
- `nginx`: public reverse proxy on ports `80` and `443`
- `certbot`: Let's Encrypt DNS-01 certificate issuance and renewal

## Step 1: Configure Environment

```env
COMPOSE_PROFILES=nginx
DOMAIN=app.example.com
PUBLIC_APP_URL=https://app.example.com
NEXTAUTH_URL=https://app.example.com
AUTH_URL=https://app.example.com
LETSENCRYPT_EMAIL=admin@example.com
CERTBOT_STAGING=1
DNS_PROVIDER=cloudflare
CLOUDFLARE_API_TOKEN=your-cloudflare-token
```

The Cloudflare API token must have:

- `Zone:DNS:Edit`
- `Zone:Zone:Read`

Keep `CERTBOT_STAGING=1` until the full flow works. Staging certificates avoid
Let's Encrypt production rate limits while DNS and firewall settings are being
tested.

## Step 2: Configure DNS

Create an `A` record for your domain, for example `app.example.com`, pointing to the server public IPv4 address. Add an `AAAA` record only if the server has public IPv6.

Confirm ports `80` and `443` are open to the server before starting the public
profile.

## Step 3: Issue Staging Certificates

```bash
docker compose up -d seddleup
./scripts/init-letsencrypt.sh
docker compose --profile nginx up -d
```

Open the site and confirm the staging certificate is served for the expected
hostname.

## Step 4: Switch to Production Certificates

Set:

```env
CERTBOT_STAGING=0
```

Then rerun:

```bash
./scripts/init-letsencrypt.sh
docker compose --profile nginx up -d
```

Confirm the browser shows a trusted production certificate after the profile
restarts.

## Step 5: Renew Certificates

```bash
./scripts/renew-certs.sh
```

Example cron:

```cron
17 3,15 * * * cd /path/to/SeddleUp && ./scripts/renew-certs.sh >> /var/log/seddleup-certbot.log 2>&1
```

Run renewals on a schedule and monitor the log file. A failed renewal should be
fixed before the current certificate approaches expiration.
