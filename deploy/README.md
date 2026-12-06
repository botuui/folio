# Folio v0.1.1 自托管部署

**简体中文** · [English](README.en.md)

部署文件包括 [Compose](compose.yaml)、[环境变量模板](.env.example)和 [Nginx 网关](gateway/nginx.conf)。Folio 的运行任务从此版本起由 API 进程处理，文档解析和索引仍由独立的文档 Worker 处理。

## 首次部署

在安装了 Docker 和 Docker Compose 的 Linux 服务器上复制整个 `deploy` 目录，从它的上一级目录执行：

```bash
cd deploy
cp -n .env.example .env
```

模板默认指向 GHCR。发布方确认腾讯云已有同版本镜像后，也可以在 `.env` 中把后端和 Web 镜像地址一起换成模板中注释的腾讯云地址。

```bash
docker compose config --quiet &&
docker compose pull &&
docker compose up -d --no-build &&
docker compose ps
```

打开 `http://服务器地址:8088/` 初始化工作区。若已修改 `FOLIO_HTTP_PORT`，使用实际端口。

## 升级

备份原部署目录的 `.env` 和数据卷。把新版 `compose.yaml` 和 `gateway/nginx.conf` 更新到同一部署目录，继续使用原 Compose 项目名和 `volumes/`，保留数据库、MinIO 凭据及 `SYSTEM_AES_KEY`。在原有 `.env` 中把两张 Folio 镜像都更新到 `v0.1.1-release`，然后在原部署目录执行：

```bash
docker compose config --quiet &&
docker compose pull &&
docker compose up -d --no-build --remove-orphans &&
docker compose exec -T gateway nginx -t &&
docker compose exec -T gateway nginx -s reload &&
docker compose ps
```
