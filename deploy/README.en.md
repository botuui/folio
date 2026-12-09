# Self-host Folio v0.2.0

[简体中文](README.md) · **English**

This bundle contains the [Compose file](compose.yaml), the [environment template](.env.example), and the [Nginx gateway configuration](gateway/nginx.conf). It uses prebuilt API and web images. The API handles Q&A and deep retrieval. The document worker uses the same backend image for imports, parsing, and indexing.

## Deployment requirements

- Operating system: Linux
- Docker Engine >= 24.0 (recommended)
- Docker Compose >= 2.20

## First-time deployment

Copy the entire `deploy` directory to your Linux server. Run the following commands from its parent directory.

```bash
cd deploy
cp .env.example .env
```

Edit `.env` and set both Folio image references to the registry and tags you want to use.

```dotenv
FOLIO_BACKEND_IMAGE=ghcr.io/botuui/folio-api:v0.2.0-release
FOLIO_WEB_IMAGE=ghcr.io/botuui/folio-web:v0.2.0-release
```

If Tencent Cloud is more accessible from your network, use these image references.

```dotenv
FOLIO_BACKEND_IMAGE=ccr.ccs.tencentyun.com/botuui/folio-api:v0.2.0-release
FOLIO_WEB_IMAGE=ccr.ccs.tencentyun.com/botuui/folio-web:v0.2.0-release
```

The default setup uses ParadeDB for the database and search, with files stored locally. Start it with these commands.

```bash
sudo install -d -m 0750 -o 1000 -g 1000 ./volumes/local-file-system
docker compose up -d
```

If you use bundled Elasticsearch, also create its data directory before starting the stack.

```bash
sudo install -d -m 0750 -o 1000 -g 0 ./volumes/elasticsearch-data
```

Open `http://<server-address>:8088/` to set up the workspace and administrator. If you changed `FOLIO_HTTP_PORT`, use the configured port.

## Database, search, and file storage

All three setups use the same Compose file. The table shows settings for bundled services.

| Setup | `DB_TYPE` | `DB_IMAGE` | `SEARCH_BACKEND` | `COMPOSE_PROFILES` |
| --- | --- | --- | --- | --- |
| ParadeDB | `paradedb` | `paradedb/paradedb:v0.25.11-pg17` | `postgres` | `paradedb` |
| PostgreSQL (15–17) + Elasticsearch | `postgres` | `postgres:16.8-alpine` | `elasticsearch` | `postgres,elasticsearch` |
| MySQL 8.0.16+ + Elasticsearch | `mysql` | `mysql:8.4.2` | `elasticsearch` | `mysql,elasticsearch` |

### Server sizing for bundled services

Recommended configurations for small-scale trials.

| Database and search | CPU | Memory | Available SSD space |
| --- | --- | --- | --- |
| ParadeDB (default) | >= 2 vCPU | >= 4 GiB | >= 20 GiB |
| PostgreSQL + Elasticsearch | >= 4 vCPU | >= 8 GiB | >= 40 GiB |
| MySQL + Elasticsearch | >= 4 vCPU | >= 8 GiB | >= 40 GiB |

Reserve at least 2 GiB of additional memory if you use bundled MinIO.

## Upgrade from v0.1.1

1. Stop the services and back up the data and settings.

   ```bash
   cd deploy
   docker compose down

   ## backup
   tar -czvf volumes-backup.tar.gz volumes/
   cp .env .env.bak
   ```

2. Copy the entire `deploy` directory to your project and edit the `.env` file. Keep your existing database and object storage settings. Copy the previous values as shown below.

   ```dotenv
   DB_TYPE=paradedb
   SEARCH_BACKEND=postgres
   FOLIO_STORAGE_BACKEND=minio
   COMPOSE_PROFILES=paradedb,minio
   PG_HOST=<previous DB_HOST>
   PG_PORT=<previous DB_PORT>
   PG_USER=<previous DB_USER>
   PG_PASSWORD=<previous DB_PASSWORD>
   PG_NAME=<previous DB_NAME>
   PG_SSLMODE=<previous DB_SSLMODE>
   MINIO_ENDPOINT=<previous value>
   MINIO_ROOT_USER=<previous value>
   MINIO_ROOT_PASSWORD=<previous value>
   MINIO_BUCKET_NAME=<previous value>
   FOLIO_BACKEND_IMAGE=ghcr.io/botuui/folio-api:v0.2.0-release
   FOLIO_WEB_IMAGE=ghcr.io/botuui/folio-web:v0.2.0-release
   SYSTEM_AES_KEY=<previous value>
   FOLIO_INITIAL_PASSWORD=<previous value>
   ```

3. Run the following commands during a maintenance window. The backend applies database migrations at startup. ParadeDB updates its search index from existing text chunks. After the upgrade, sign in with an existing account, check that you can preview, download, and search existing documents, then upload a test document to verify parsing and indexing.

   ```bash
   docker compose -f compose.yaml config --quiet &&
   docker compose -f compose.yaml pull &&
   docker compose -f compose.yaml up -d --no-build --remove-orphans &&
   docker compose -f compose.yaml exec -T gateway nginx -t &&
   docker compose -f compose.yaml exec -T gateway nginx -s reload &&
   docker compose -f compose.yaml ps
   ```
