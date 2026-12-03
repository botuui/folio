# Folio 自托管部署

**简体中文** · [English](README.en.md) · [首页](../README.md) · [功能模块](../user-manual/功能模块.md)

从本目录运行部署命令。配置文件见 [Compose](compose.yaml)、[环境变量模板](.env.example)和 [Nginx 网关](gateway/nginx.conf)。

## 1. 配置部署环境

在安装了 Docker 和 Docker Compose 的服务器上，复制整个 `deploy` 目录

在部署目录执行以下命令创建本地配置。已有部署继续使用原来的 `.env`。

```bash
cd deploy/
cp .env.example .env
```

编辑 `.env`，替换后端镜像地址并添加 Web 镜像地址。填写已发布的镜像地址。

```dotenv
FOLIO_BACKEND_IMAGE=ghcr.io/botuui/folio-api:v0.1.0-release
FOLIO_WEB_IMAGE=ghcr.io/botuui/folio-web:v0.1.0-release
```

有些时候你可以从腾讯云获取镜像
```dotenv
FOLIO_BACKEND_IMAGE=ccr.ccs.tencentyun.com/botuui/folio-api:v0.1.0-release
FOLIO_WEB_IMAGE=ccr.ccs.tencentyun.com/botuui/folio-web:v0.1.0-releas
```

## 2. 拉取镜像并启动

```bash
docker compose config --quiet &&
docker compose pull &&
docker compose up -d &&
docker compose ps
```

在浏览器打开 `http://服务器地址:8088/`。如果修改了 `FOLIO_HTTP_PORT`，请使用实际端口。

