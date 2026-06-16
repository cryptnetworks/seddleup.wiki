# Backups and Updates

Back up SeddleUp before changing images, Compose profiles, environment secrets,
or certificate automation. The default Docker install stores SQLite data in the
`seddleup_data` volume at `/app/data/seddleup.db`.

## Step 1: Back Up SQLite

```bash
mkdir -p backups
docker run --rm \
  -v seddleup_data:/data \
  -v "$PWD/backups:/backup" \
  alpine sh -c 'cp /data/seddleup.db /backup/seddleup-$(date +%Y%m%d-%H%M%S).db'
```

If receipt uploads are enabled under `/app/data/uploads/receipts`, back up that
directory with the database.

## Step 2: Restore SQLite

Stop SeddleUp before restoring:

```bash
docker stop seddleup
docker run --rm \
  -v seddleup_data:/data \
  -v "$PWD/backups:/backup" \
  alpine sh -c 'cp /backup/seddleup-YYYYMMDD-HHMMSS.db /data/seddleup.db'
docker start seddleup
```

Replace `seddleup-YYYYMMDD-HHMMSS.db` with the actual backup filename.

## Step 3: Update a Single Docker Container

Back up first, then recreate the container with the latest published image:

```bash
docker pull ghcr.io/cryptnetworks/seddleup:latest
docker rm -f seddleup
docker run --name seddleup \
  -p 3000:3000 \
  -v seddleup_data:/app/data \
  --env-file .env \
  ghcr.io/cryptnetworks/seddleup:latest
```

The startup entrypoint applies database migrations automatically.

## Step 4: Update Compose Deployment

Back up existing data before switching from the old `triptally_data` volume name
to `seddleup_data`. The startup entrypoint migrates `/app/data/triptally.db` to
`/app/data/seddleup.db` only when that old file is present in the mounted volume.

```bash
docker compose pull
docker compose up -d --build
```

If your Compose deployment builds locally, `--build` rebuilds the app image from the checked-out source.

## Step 5: Verify After Updating

After the container restarts:

```bash
docker logs seddleup
curl http://localhost:3000/api/health
```

For public deployments, check the public health endpoint and complete a basic
login flow. If the update changed authentication, email, OAuth, or invitations,
also test the affected user workflow before inviting more users.
