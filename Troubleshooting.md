# Troubleshooting

Start with the failing step from [Installation](Installation), then use the
matching section below. Most production issues come from missing secrets,
incorrect public URL values, lost Docker volumes, or reverse proxy routing.

## Container Exits Immediately

Check:

- `NEXTAUTH_SECRET` is set and is not a placeholder.
- `TOKEN_DIGEST_SECRET` is set and is not a placeholder.
- `AUTH_CONFIG_ENCRYPTION_KEY` is set in production and is not a placeholder.
- `DATABASE_URL` is valid.
- `/app/data` is writable.

View logs:

```bash
docker logs seddleup
```

The startup entrypoint validates required configuration before the app starts.
If a required value is missing, the container will exit instead of booting with
an unsafe default.

## OAuth Redirects to localhost or 0.0.0.0

Set all public URL values to the public HTTPS URL:

```env
PUBLIC_APP_URL=https://app.example.com
NEXTAUTH_URL=https://app.example.com
AUTH_URL=https://app.example.com
```

After changing these values, recreate the container so the runtime environment
matches the OAuth provider settings.

## Cloudflare Tunnel Is Running but the Site Is Unavailable

Confirm the Cloudflare public hostname service is:

```text
http://seddleup:3000
```

Also confirm the `cloudflared` service shares the same Compose network as `seddleup`.

Use `docker compose ps` to confirm both services are running, and inspect
`docker compose logs cloudflared` for tunnel connection errors.

## Nginx Certificate Issuance Fails

Check:

- Cloudflare token has `Zone:DNS:Edit` and `Zone:Zone:Read`.
- Token is scoped to the correct zone.
- DNS has propagated.
- `DOMAIN` matches the intended hostname.

Use staging certificates first with:

```env
CERTBOT_STAGING=1
```

Once staging succeeds, set `CERTBOT_STAGING=0` and rerun the initialization
script for production certificates.

## SQLite Data Missing After Recreate

Confirm the same persistent volume is mounted:

```bash
docker volume ls
docker inspect seddleup
```

The app database should live at:

```text
/app/data/seddleup.db
```

If the app starts with an empty database after a recreate, stop the container and
verify the original volume name before writing new production data.

## Healthcheck Fails

Check logs and database connectivity:

```bash
docker logs seddleup
curl http://localhost:3000/api/health
```

The `/api/health` endpoint checks database connectivity.

If health fails only through a public URL, test the container directly on the
Docker host. A successful local healthcheck with a failing public healthcheck
usually points to the tunnel, Nginx, DNS, or TLS layer.
