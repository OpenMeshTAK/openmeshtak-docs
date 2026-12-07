---
description: "Back up an OpenMeshTak installation and upgrade it to a new release with Docker Compose."
---

# Backup and upgrade

All data of an installation lives in two places: the `core-data` Docker volume (database, uploads, certificates) and the `root_encryption_key` file (or the root key in `.env`, if you keep it there). A backup needs both.

## Back up

Run this in the directory with `docker-compose.yml`. Core stops for the copy, so nothing changes while it runs:

```sh
docker compose stop core
docker run --rm \
  -v openmeshtak_core-data:/data:ro \
  -v "$PWD":/backup \
  alpine tar czf /backup/openmeshtak-$(date +%F).tar.gz -C /data .
docker compose start core
```

This creates `openmeshtak-<date>.tar.gz` next to the Compose file. Copy it, together with the key file or `.env`, to another machine. Store the key apart from the archive: anyone with both can read every stored secret.

## Restore

Restore onto the same OpenMeshTak version that made the backup:

```sh
docker compose down
docker volume rm openmeshtak_core-data
docker volume create openmeshtak_core-data
docker run --rm \
  -v openmeshtak_core-data:/data \
  -v "$PWD":/backup \
  alpine tar xzf /backup/openmeshtak-2026-10-08.tar.gz -C /data
docker compose up -d
```

Put the matching `.env` or key file next to `docker-compose.yml` before starting. Test a restore on a spare machine once, before you need it.

## Upgrade

1. Read the release notes.
2. Make a backup as above.
3. If you use a fixed version, set `OPENMESHTAK_VERSION` in `.env` to the new one. With `latest`, skip this step.
4. Start the new version:

   ```sh
   docker compose pull
   docker compose up -d
   docker compose logs core
   ```

Core updates the database on its first start. To go back, restore the backup and set the old version again. Do not start an older version on a database that a newer one has already updated.

### Root key from `.env` to a file

Your existing `docker-compose.yml` keeps working; an upgrade does not change it. The current sample reads the root key from the `root_encryption_key` file instead of `.env`. If you replace your Compose file with the new sample and your key is in `.env`, do one of these before `docker compose up -d`:

- **Move the key to the file.** Use the same key, never a new one:

  ```sh
  grep '^ROOT_ENCRYPTION_KEY=' .env | cut -d= -f2- > root_encryption_key
  sudo chown 1000:1000 root_encryption_key && chmod 400 root_encryption_key
  ```

  Then remove the `ROOT_ENCRYPTION_KEY` line from `.env`. Core refuses to start when both are set.

- **Keep the key in `.env`.** In the new `docker-compose.yml`, remove both `secrets:` blocks and uncomment the `ROOT_ENCRYPTION_KEY` line.

