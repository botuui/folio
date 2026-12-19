# Self-host Folio v0.2.2

[简体中文](README.md) · **English** · [Home](../README.en.md) · [Upgrade from v0.2.1](#upgrade-from-v021)

If you only use local knowledge bases on Windows, installing the [desktop app](../README.en.md#desktop) is enough. Deploy the Folio services below to enable team sharing, cloud search, and browser sign-in for the desktop app.

## Deployment requirements

- Linux
- Docker Engine >= 24.0 (recommended)
- Docker Compose >= 2.20

## First-time deployment

### 1. Prepare the configuration

Copy the entire `deploy` directory to your server, including the [Compose file](compose.yaml), [environment template](.env.example), and [Nginx gateway configuration](gateway/nginx.conf). Run these commands from the parent directory of `deploy`.

```bash
cd deploy
test -e .env || install -m 600 .env.example .env
```

Edit `.env` and set different passwords for `PG_PASSWORD` and `FOLIO_INITIAL_PASSWORD`. The initial password for members must be at least 12 characters long and no more than 72 bytes in UTF-8.

For a new deployment, run `openssl rand -hex 16` and use the output as `SYSTEM_AES_KEY`. Store the key securely and **keep the same key when upgrading**.

### 2. Choose the images

The API and document worker share the same backend image. By default, Folio pulls both images from GitHub Container Registry (GHCR).

```dotenv
FOLIO_BACKEND_IMAGE=ghcr.io/botuui/folio-api:v0.2.2-release
FOLIO_WEB_IMAGE=ghcr.io/botuui/folio-web:v0.2.2-release
```

To use Tencent Cloud Container Registry, replace both lines in `.env` with the following values.

```dotenv
FOLIO_BACKEND_IMAGE=ccr.ccs.tencentyun.com/botuui/folio-api:v0.2.2-release
FOLIO_WEB_IMAGE=ccr.ccs.tencentyun.com/botuui/folio-web:v0.2.2-release
```

### 3. Start the services

The default setup uses ParadeDB for both the database and search, and stores files locally. For other setups, configure [database, search, and file storage](#database-search-and-file-storage) before you start the services.

If you use local storage, create the directory that the API and document worker share.

```bash
sudo install -d -m 0750 -o 1000 -g 1000 ./volumes/local-file-system
```

From the `deploy` directory, pull the prebuilt images and start the services.

```bash
docker compose -f compose.yaml config --quiet &&
docker compose -f compose.yaml pull &&
docker compose -f compose.yaml up -d --no-build &&
docker compose -f compose.yaml ps
```

Open `http://<server-address>:8088/` to create the workspace and the first system administrator account. If you changed `FOLIO_HTTP_PORT`, use that port instead.

## Connect the desktop app

1. On the welcome screen, enter the base URL of the Folio web app (for example, `https://folio.example.com`) and a device name. If you’re already using Folio without signing in, click your avatar in the lower left and select **Sign in to Folio**.
2. Click **Sign in with browser**. In the browser on the same computer, verify the workspace and account, then click **Authorize and return to desktop**.
3. Back in the desktop app, open **Sources** and check that you can see the cloud knowledge bases you have access to. Select both local and cloud knowledge bases to search them together.

Enter only the base URL. Omit `/api/v1` and `/desktop/connect`. The authorization callback uses a temporary port on `127.0.0.1` on the desktop computer. You don’t need to open an additional port on the server.

If you run another reverse proxy in front of Folio, preserve the `Authorization` request header and forward streaming responses from `/api/v1/desktop/answer` and `/api/v1/runs/{id}/events` without buffering.

## Database, search, and file storage

All three setups use the same Compose file. For bundled services, choose one row and set the corresponding variables in `.env`.

| Setup | `DB_TYPE` | `DB_IMAGE` | `SEARCH_BACKEND` | `COMPOSE_PROFILES` |
| --- | --- | --- | --- | --- |
| ParadeDB | `paradedb` | `paradedb/paradedb:v0.25.11-pg17` | `postgres` | `paradedb` |
| PostgreSQL 15–17 with Elasticsearch | `postgres` | `postgres:16.8-alpine` | `elasticsearch` | `postgres,elasticsearch` |
| MySQL 8.0.16+ with Elasticsearch | `mysql` | `mysql:8.4.2` | `elasticsearch` | `mysql,elasticsearch` |

- **Bundled MySQL.** Uncomment the `MYSQL_*` settings from the template and set different passwords for `MYSQL_PASSWORD` and `MYSQL_ROOT_PASSWORD`.
- **File storage.** The default is `FOLIO_STORAGE_BACKEND=local`. For bundled MinIO, set it to `minio`, append `,minio` to the selected `COMPOSE_PROFILES` value, and fill in the MinIO endpoint, credentials, and bucket name. For external S3 storage, set it to `s3` and fill in the `S3_*` settings.
- **Bundled Elasticsearch.** Set `SEARCH_ES_PASSWORD`. If you use the default image, run the following commands and wait for the health check to pass before starting the full stack.

```bash
sudo install -d -m 0750 -o 1000 -g 0 ./volumes/elasticsearch-data &&
docker compose -f compose.yaml up -d --wait elasticsearch
```

### Server sizing for bundled services

We recommend the following resources for a small trial.

| Database and search | CPU | RAM | Free SSD space |
| --- | --- | --- | --- |
| ParadeDB (default) | >= 2 vCPUs | >= 4 GiB | >= 20 GiB |
| PostgreSQL + Elasticsearch | >= 4 vCPUs | >= 8 GiB | >= 40 GiB |
| MySQL + Elasticsearch | >= 4 vCPUs | >= 8 GiB | >= 40 GiB |

Reserve at least 2 GiB of additional RAM if you use bundled MinIO.

## Upgrade from v0.2.1

### 1. Stop the services and back up your data

Run these commands from your existing `deploy` directory. They cover bundled services that store data under `volumes/`. Back up any external databases, search services, and object storage separately.

```bash
umask 077
backup="../folio-backup-$(date +%Y%m%d-%H%M%S)"
mkdir "$backup" &&
cp .env compose.yaml "$backup/" &&
cp -r gateway "$backup/" &&
docker compose -f compose.yaml down &&
sudo tar -czf "$backup/volumes.tar.gz" volumes/
```

Verify the backup before continuing. Keep the existing deployment directory, Compose project name, `volumes/` directory, and `.env` file.

### 2. Update the deployment files and images

Replace `compose.yaml` and `.env.example` with the files from v0.2.2. Keep your existing `.env` and gateway configuration. The release Compose file uses prebuilt images and requires no source code.

In your existing `.env`, set the tags for both `FOLIO_BACKEND_IMAGE` and `FOLIO_WEB_IMAGE` to `v0.2.2-release`. See [the full image references](#2-choose-the-images). Keep your database, search, and storage settings and the original `SYSTEM_AES_KEY`.

### 3. Start and verify the services

```bash
docker compose -f compose.yaml config --quiet &&
docker compose -f compose.yaml pull &&
docker compose -f compose.yaml up -d --no-build &&
docker compose -f compose.yaml exec -T gateway nginx -t &&
docker compose -f compose.yaml ps
```

The backend migrates the database at startup. If you keep the same search backend you used in v0.2.1, you don’t need to rebuild the index manually or reparse existing documents.

**Existing MinerU configurations** marked **Legacy page-by-page recognition** keep processing individual pages after the upgrade. If you confirm the change and save the configuration, Folio will send entire image-only PDFs and presentations to that service. Choose an OCR engine to send only individual pages or images.

Sign in with an existing account and check that you can preview and search existing documents. Upload a new document to verify that parsing works. Choose a language under **System settings → General → Display language** (系统设置 → 常规 → 界面语言). Refresh the page to confirm that your browser remembers your choice.

[Download and install the desktop update](https://github.com/botuui/folio/releases) separately. Open **Settings → General → Display language** (设置 → 常规 → 界面语言), select a language, and click **Save and close** (保存并关闭). The web and desktop apps keep separate language preferences.
