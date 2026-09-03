# Backup

Plum can export the whole instance to a single JSON file, on demand or on a schedule, and push it to any S3-compatible bucket. **Settings → Backup** (owner only). Backup is **instance-level** — one database, so its schedule and target live on the organisation, not on a project.

## What's in a backup

- Projects and their settings
- Test suites, cases and steps
- Test runs and recorded manual results
- Users (without password hashes' usefulness for a different install — they're carried but tied to the same accounts) and runner definitions (without the live node token)
- Schedules (cron jobs)

**Not included by default:** reports and their session recordings — they're large. Tick **"Include reports & recordings"** to add them, or `pg_dump` the Postgres volume for a full physical backup.

**Also keep the `data/` folder** beside `docker-compose.yml`. It holds `.plum-jwt-secret` and `.plum-node-secret`, and neither is in the database dump. Lose the first and every session is invalidated on the next start; lose the second and nodes can no longer re-register. Both are regenerated silently, so a restore that skips `data/` looks fine until people are logged out.

## On demand

- **Download** — get the JSON file now.
- **Import** — restore from a file. Existing records are **overwritten** (matched by ID); cron jobs are re-scheduled after import.

## Scheduled to S3

Fill in the S3 target and enable the schedule:

| Field | Notes |
| --- | --- |
| **Enabled** | on/off |
| **Schedule** (cron) + **Schedule Timezone** | default `0 2 * * *` (2 AM). Timezone is set here, independent of any project. |
| **Endpoint** | leave blank for real AWS S3; set it for Cloudflare R2, Backblaze B2, MinIO or on-prem (Plum then uses path-style addressing) |
| **Region** | `auto` if blank |
| **Bucket**, **Access key**, **Secret key** | |
| **Prefix** | optional key prefix, e.g. `plum/backups/` |

Each run uploads `<prefix>plum-backup-YYYY-MM-DD.json`. The last run's time and status show on the page.

## Restore from S3

**Restore from S3** pulls a backup already in the bucket and restores it directly — no manual download. Existing records are overwritten; cron jobs are re-scheduled.

## Moving to a new server

1. On the old server: Settings → Backup → Download (tick *Include reports* if you want history).
2. Stand up a fresh server (`plum server start`) and create the owner account.
3. Settings → Backup → Import the file.
4. Re-register [runner nodes](Setting-Up-Nodes) — node tokens are not carried in a backup.
