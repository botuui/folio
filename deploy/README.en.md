# Self-host Folio

[简体中文](README.md) · **English** · [Home](../README.en.md) · [Feature modules](../user-manual/功能模块.en.md)

Run commands from the deployment directory. Configuration files include [Compose](compose.yaml), the [environment template](.env.example), and the [Nginx gateway](gateway/nginx.conf).

## 1. Configure the deployment

On a server with Docker and Docker Compose, copy the complete `deploy` directory. From its parent directory, create the local configuration:

```bash
cd deploy/
cp .env.example .env
```

Edit `.env` and set the published image addresses:

```dotenv
FOLIO_BACKEND_IMAGE=ghcr.io/botuui/folio-api:v0.1.0-release
FOLIO_WEB_IMAGE=ghcr.io/botuui/folio-web:v0.1.0-release
```

## 2. Pull images and start

```bash
docker compose config --quiet &&
docker compose pull &&
docker compose up -d &&
docker compose ps
```

Open `http://<server-address>:8088/` in your browser. If you changed `FOLIO_HTTP_PORT`, use the configured port.
