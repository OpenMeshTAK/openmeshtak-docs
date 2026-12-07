---
description: "Install OpenMeshTak with Docker Compose: one container for the Web app, the REST API and the built-in TAK server."
---

# Install

OpenMeshTak runs as one container. It serves the Web app, the API and the built-in TAK server. This page takes you from an empty server to the first administrator account.

## What you need

- a Linux server with Docker Engine and Docker Compose; 2 CPU cores and 2 GB RAM are enough for a few hundred participants, see [Server size and bandwidth](/installation/server-size);
- a public DNS name for it, for example `tak.example.org`;
- a reverse proxy that serves HTTPS for that name, see [Reverse proxy](/installation/reverse-proxy); and
- the public TAK ports `8446`, `8443` and `8089`, see [TAK ports](/installation/tak-ports).

## 1. Get the files

Create a directory on the server and save this file as `docker-compose.yml` ([download](/examples/docker-compose.yml)):

<<< @/public/examples/docker-compose.yml

Next to it, save the [.env example](/examples/openmeshtak.env.example.txt) as `.env`.

## 2. Fill in `.env` and create the root key

| Setting | Value |
| --- | --- |
| `OPENMESHTAK_VERSION` | Optional. Without it, the newest release (`latest`) runs. Set an exact release such as {{ $coreVersion }} to upgrade only when you choose. |
| `PUBLIC_HOST` | The public DNS name without `https://`, for example `tak.example.org`. |

::: tip latest or a fixed version?
With `latest`, every `docker compose pull` can bring a new version, and OpenMeshTak updates its database on the next start. That is convenient, but make a [backup](/installation/backup-upgrade) before pulling. A fixed version only changes when you edit `.env`, so nothing updates by surprise, for example shortly before an event.
:::

### The root key

The root key is the installation's only secret. It encrypts stored secrets such as channel keys and the TAK certificate authority, and signs sign-in sessions. Create it once as the file `root_encryption_key` next to `docker-compose.yml`. OpenMeshTak runs as user 1000 in the container, so that user must be able to read it:

```sh
openssl rand -base64 32 > root_encryption_key
sudo chown 1000:1000 root_encryption_key
chmod 400 root_encryption_key
```

Copy the key to a safe place right away and never change it. Without it, stored secrets cannot be read and a backup cannot be restored.

Keep `.env` private and out of version control.

::: details Hosting panel without files
If your host cannot provide the file, set the key in `.env` as `ROOT_ENCRYPTION_KEY=<output of openssl rand -base64 32>`. In `docker-compose.yml`, remove both `secrets` blocks and uncomment the `ROOT_ENCRYPTION_KEY` line. Anyone who can inspect the container then sees the key. Setting the key in both places stops OpenMeshTak from starting.
:::

## 3. Start

```sh
docker compose up -d
```

If Docker reports that a port is already allocated, another program uses it; follow [TAK ports](/installation/tak-ports).

Check that Core is running:

```sh
curl --fail https://tak.example.org/api/v1/health
```

## 4. Create the first administrator

<Screenshot name="first-setup" alt="First-run page that creates the first administrator with the setup token" side />

1. Read the one-time setup token: `docker compose logs core`.
2. Open `https://tak.example.org` and enter the token.
3. Create the administrator account. Its username is also the TAK login, so choose it well.
4. Add a passkey if you like.

Then go through [Configure the installation](/installation/settings).

