# Migrating To Resy v3

Resy v3 standardizes public identifiers on `resy`. Docker does not automatically associate legacy volumes with the new names. The procedure below copies the existing SQLite and upload data to the v3 volume pair and keeps the original volumes available for rollback. If you already run v3 with the `resy` volumes, follow the [normal update procedure](admin-docker-runbook.md#update).

## Identifier Changes

| Legacy identifier | Resy v3 identifier |
| --- | --- |
| `crb-web` | `resy-web` |
| `crb-api` | `resy-api` |
| `CRB_*` application variables | `RESY_*` equivalents |
| Compose project `crb-v2` | `resy` |
| Volumes `crb-v2_crb_data` / `crb-v2_crb_uploads` | `resy_resy_data` / `resy_resy_uploads` |

Match legacy variables to settings actually accepted by [`docker-compose.deploy.yml`](../docker-compose.deploy.yml). For example, translate `CRB_IMAGE_TAG`, `CRB_WEB_PORT`, `CRB_API_BIND`, and `CRB_API_PORT` to the corresponding `RESY_*` names if your legacy configuration uses them. Preserve `APP_BASE_URL`, `PUBLIC_APP_URL`, `CORS_ORIGIN`, Directory settings such as `DIRECTORY_*`, and `JWT_SECRET`. Carry over any required private CA files and preserve the intended API bind address.

## Before Migrating

1. Record the active images and digests, Compose project, configuration, and any service that starts the stack. Inspect the legacy API container mounts to identify the actual data and uploads volumes. Record baseline counts for key tables and upload files.
2. Preserve the existing `JWT_SECRET`. Changing it prevents decryption of stored Directory bind credentials and invalidates existing sessions.
3. Stop the old stack using its existing Compose file, environment, and project name. Suspend any service or automation that could restart it during the copy. Never use `docker compose down -v` during migration.
4. Back up the stopped SQLite data volume and uploads volume, plus the legacy environment and Compose files. If taking the database backup while SQLite is running, use SQLite's online backup facility. Protect the backup, verify its checksums, and confirm the database passes SQLite integrity and foreign-key checks before continuing.

## Copy Legacy Volumes

Run this once on the Docker host after the legacy stack has stopped and the backup is verified. Replace the source names with the names you inspected. The volume check is important because Docker can silently create an empty volume for a misspelled source name. The example refuses to proceed if either destination already exists. If that happens, inspect the existing data before deciding how to resume.

```bash
(
  set -eu
  legacy_data=crb-v2_crb_data
  legacy_uploads=crb-v2_crb_uploads

  docker volume inspect "$legacy_data" "$legacy_uploads" >/dev/null
  for volume in resy_resy_data resy_resy_uploads; do
    if docker volume inspect "$volume" >/dev/null 2>&1; then
      printf 'Destination volume already exists: %s\n' "$volume" >&2
      exit 1
    fi
  done

  docker run --rm -v "$legacy_data:/from:ro" alpine \
    test -s /from/conference_rooms.db
  docker volume create resy_resy_data
  docker volume create resy_resy_uploads

  docker run --rm -v "$legacy_data:/from:ro" -v resy_resy_data:/to \
    alpine sh -ec 'cd /from; cp -a . /to/'
  docker run --rm -v "$legacy_uploads:/from:ro" -v resy_resy_uploads:/to \
    alpine sh -ec 'cd /from; cp -a . /to/'
)
```

The v3 Docker deployment expects `conference_rooms.db` in the data volume. If the check fails because the legacy instance uses a custom database path, identify the active database and prepare a verified copy at the expected path before starting v3. If any copy step fails, stop and inspect the destination volumes before proceeding. Keep the legacy volumes until v3 passes acceptance and you have verified a fresh backup.

## Configure And Start v3

Use the scripts and Compose file from the [v3.0.7 release](https://github.com/martythedev-tech/Resy/releases/tag/v3.0.7), or from the newer supported release you are deploying. Create a protected `.env.deploy` outside version control. The following values illustrate the required project, tag, and existing secret. Include the environment settings identified above.

```dotenv
COMPOSE_PROJECT_NAME=resy
RESY_IMAGE_TAG=v3.0.7
JWT_SECRET=<the-existing-secret>
```

`v3.0.7` is the current supported v3 release. Use a newer immutable release tag if one is documented as supported when performing the migration.

Check that the preflight reports the copied volume pair and the intended image tags. Then run the normal update path because the volumes already exist.

```bash
./scripts/preflight-deploy.sh --env-file .env.deploy
./scripts/deploy-published.sh --env-file .env.deploy
```

The preflight checks volume names and existing API mounts. It does not check what was copied into the volumes. Verify the database and uploads against your backup or baseline before accepting the migration. The v3 API can apply pending SQLite schema migrations on startup.

## Validate

Use the [Docker acceptance checklist](admin-docker-runbook.md#acceptance-checklist). Check the web URL and `/api/health` on the configured API host port, and compare database and upload counts against the recorded baseline. Confirm administrator login, booking and approval flows, uploads, reports, enabled integrations, SQLite integrity and foreign keys, and persistence after a controlled restart. Keep the legacy stack stopped but recoverable until this validation and a new backup are complete.

The server retains a narrow startup migration for the former built-in product display name. It does not overwrite an administrator-customized organization or sender name.

## Roll Back To The Legacy Stack

Stop v3 without deleting its volumes. Restart the old stack with its original Compose project, environment, image tags, and untouched legacy volumes. Any writes made after cutover will exist only in the v3 volumes. Preserve those volumes and reconcile new records or uploads before reopening the legacy application for normal use.
