# Self-host Folio v0.1.1

[简体中文](README.md) · **English**

The deployment files include [Compose](compose.yaml), the [environment template](.env.example), and the [Nginx gateway](gateway/nginx.conf). Starting with this version, the API process handles run jobs. The document worker continues to handle document parsing and indexing.

## First-time deployment

Copy the entire `deploy` directory to a Linux server with Docker and Docker Compose installed. From its parent directory, run:

```bash
cd deploy
cp -n .env.example .env
```

The template uses GHCR by default. Once the publisher confirms the same release is available on Tencent Cloud, you can switch both backend and web image references in `.env` to the commented Tencent Cloud addresses.

```bash
docker compose config --quiet &&
docker compose pull &&
docker compose up -d --no-build &&
docker compose ps
```

Open `http://<server-address>:8088/` to set up the workspace. If you changed `FOLIO_HTTP_PORT`, use the configured port.

## Upgrade

Back up `.env` and your data volumes. Update `compose.yaml` and `gateway/nginx.conf` in the existing deployment directory. Keep the same Compose project name and `volumes/` directory, database and MinIO credentials, and `SYSTEM_AES_KEY`. In the existing `.env`, update both Folio image tags to `v0.1.1-release`. From the existing deployment directory, run:

```bash
docker compose config --quiet &&
docker compose pull &&
docker compose up -d --no-build --remove-orphans &&
docker compose exec -T gateway nginx -t &&
docker compose exec -T gateway nginx -s reload &&
docker compose ps
```
