# Publishing the cronbot image

Release runbook for `ramz001/cronbot-cron`. Run the commands from the repo
root. Use PowerShell on Windows.

## One-liner

Build and push `latest` in one command (run `docker login` first):

```powershell
docker build --platform linux/amd64 -f docker/cron.Dockerfile -t ramz001/cronbot-cron:latest . ; docker push ramz001/cronbot-cron:latest
```

## Prerequisites

- Docker Desktop is running.
- You are logged in with write access to Docker Hub:
  `docker login`
- The required env vars are set on the host (Railway, or `.env` for compose):
  `DISCORD_TOKEN`, `DISCORD_CHANNEL_ID`, `DISCORD_MESSAGE`, `CRON_SCHEDULE`,
  `SEND_DAY` (`odd`, `even`, `daily` or `off`).

## 1. Build

Tag every release with `latest` and a version tag.

```powershell
$version = Get-Date -Format "yyyyMMdd-HHmm"
docker build --platform linux/amd64 `
  -f docker/cron.Dockerfile `
  -t ramz001/cronbot-cron:latest `
  -t ramz001/cronbot-cron:$version `
  .
```

## 2. Smoke test the image

This run must fail with a Discord 401. A failure proves that the config path
and the Discord call both work.

```powershell
docker run --rm `
  -e RUN_ON_START=true -e MANUAL_SEND=true `
  -e DISCORD_TOKEN=invalid -e DISCORD_CHANNEL_ID=1071376204705312801 `
  -e DISCORD_MESSAGE=x -e CRON_SCHEDULE="0 0 * * *" `
  ramz001/cronbot-cron:$version
$LASTEXITCODE   # expect 1
```

## 3. Push

```powershell
docker push ramz001/cronbot-cron:$version
docker push ramz001/cronbot-cron:latest
```

## 4. Deploy

Railway: open the cron service, set the image tag to `$version` (or keep
`latest`), then redeploy.

Docker Compose (`cron-prod` service on the same host):

```powershell
docker compose pull cron-prod
docker compose up -d cron-prod
```

## 5. Verify

```powershell
docker logs -f cronbot-cron-prod
```

Expect `Cron scheduler running: "<CRON_SCHEDULE>" (UTC)` and no crash loop.
`RUN_ON_START=true` adds one immediate run.

## Rollback

Pull and redeploy the previous version tag:

```powershell
docker pull ramz001/cronbot-cron:<previous-version>
docker compose up -d cron-prod
```

Do not delete old version tags. They are the rollback path.
