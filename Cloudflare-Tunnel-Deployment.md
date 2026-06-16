# Cloudflare Tunnel Deployment

Cloudflare Tunnel publishes SeddleUp without opening inbound ports on the server. The `cloudflared` container makes an outbound connection to Cloudflare and forwards traffic to `http://seddleup:3000` on the Docker network.

Use this path when Cloudflare should be the public entry point and the server
should not expose ports `80` or `443`.

## Step 1: Configure Environment

```env
COMPOSE_PROFILES=cloudflare
DOMAIN=app.example.com
PUBLIC_APP_URL=https://app.example.com
NEXTAUTH_URL=https://app.example.com
AUTH_URL=https://app.example.com
CLOUDFLARE_TUNNEL_TOKEN=your-cloudflare-tunnel-token
```

Also set real values for:

```env
NEXTAUTH_SECRET=
TOKEN_DIGEST_SECRET=
AUTH_CONFIG_ENCRYPTION_KEY=
```

The three URL values must use the public HTTPS hostname, not `localhost`.

## Step 2: Create the Cloudflare Tunnel

In Cloudflare Zero Trust:

1. Create a tunnel.
2. Add a public hostname.
3. Set the hostname to `app.example.com`.
4. Set the service to `http://seddleup:3000`.
5. Copy the tunnel token into `.env` as `CLOUDFLARE_TUNNEL_TOKEN`.

The service value must stay on the Docker network address
`http://seddleup:3000`. Do not point Cloudflare at `localhost` unless
`cloudflared` is running directly on the host outside Compose.

## Step 3: Start the Profile

```bash
docker compose --profile cloudflare up -d --build
```

Confirm both the app and tunnel containers are running:

```bash
docker compose ps
docker compose logs cloudflared
```

## Step 4: Verify the Public URL

Open `https://app.example.com` and check the health endpoint:

```bash
curl https://app.example.com/api/health
```

If the tunnel is connected but the site is unavailable, recheck the Cloudflare
public hostname service and the Compose network.

## Notes

- No public inbound ports are required.
- Do not also run the `nginx` profile unless intentionally deploying both paths.
- If the site is unavailable, confirm the Cloudflare hostname service is exactly `http://seddleup:3000`.
