# Running with Docker

SeddleUp is intended to run as a Docker container in production. The container
starts as a non-root user, validates configuration, generates Prisma Client,
applies Prisma migrations, and starts the Next.js production server.

Use this page when you already understand the overall install flow and need the
Docker commands. For a first install, start with [Installation](Installation).

## Step 1: Pull the Image

Use the published GitHub Container Registry image for normal deployments:

```bash
docker pull ghcr.io/cryptnetworks/seddleup:latest
```

Digest-pinned image references are useful for reproducible rollbacks or change
controlled environments, but the default operator examples use `:latest`.

## Step 2: Prepare Environment

Create `.env` from the Docker example in the application repository:

```bash
cp .env.docker.example .env
openssl rand -base64 32
openssl rand -base64 32
openssl rand -base64 32
```

Use separate generated values for `NEXTAUTH_SECRET`, `TOKEN_DIGEST_SECRET`, and `AUTH_CONFIG_ENCRYPTION_KEY`.

Minimum local Docker values:

```env
NODE_ENV=production
DATABASE_URL=file:/app/data/seddleup.db
NEXTAUTH_URL=http://localhost:3000
PUBLIC_APP_URL=http://localhost:3000
NEXTAUTH_SECRET=paste-generated-secret-here
TOKEN_DIGEST_SECRET=paste-generated-secret-here
AUTH_CONFIG_ENCRYPTION_KEY=paste-generated-secret-here
SMTP_ENABLED=false
```

For public deployments, replace the URL values with the final HTTPS origin
before configuring OAuth or email links.

## Step 3: Run a Single Container

Create the persistent SQLite volume:

```bash
docker volume create seddleup_data
```

Start SeddleUp:

```bash

docker run --name seddleup \
  -p 3000:3000 \
  -v seddleup_data:/app/data \
  --env-file .env \
  ghcr.io/cryptnetworks/seddleup:latest
```

Open `http://localhost:3000`.

## Step 4: Check Health

```bash
curl http://localhost:3000/api/health
```

The Docker image also defines a healthcheck that calls `/api/health` every 30 seconds.

If the container does not stay running, inspect logs with:

```bash
docker logs seddleup
```

## Step 5: Run with Docker Compose

The included Compose file builds the local Dockerfile by default and runs
SeddleUp privately on the Docker network:

```bash
docker compose up -d --build seddleup
```

Compose mounts the `seddleup_data` volume at `/app/data`.

Existing deployments that used the old `triptally_data` volume should back up
the old volume before switching names. On startup, SeddleUp migrates
`/app/data/triptally.db` to `/app/data/seddleup.db` when the old file exists in
the mounted volume and the new file is absent.

To use the published GHCR image instead of building locally, override the service
image:

```yaml
services:
  seddleup:
    image: ghcr.io/cryptnetworks/seddleup:latest
    build: null
```

## Data Persistence

SQLite lives at:

```text
/app/data/seddleup.db
```

Always mount `/app/data` to a persistent Docker volume.

The application database, receipt uploads when configured under `/app/data`, and
legacy migration files all depend on that volume surviving container replacement.
