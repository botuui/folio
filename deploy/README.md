# 自托管拾笺 Folio v0.2.2

**简体中文** · [English](README.en.md) · [首页](../README.md) · [从 v0.2.1 升级](#从-v021-升级)

仅在 Windows 上使用本地知识库时，安装桌面端即可。需要团队共享、云端检索或浏览器授权时，按下面的步骤部署 Folio 服务。

## 部署要求

- 操作系统：Linux
- Docker Engine >= 24.0（建议）
- Docker Compose >= 2.20

## 首次部署

### 1. 准备配置

将整个 `deploy` 目录复制到服务器，包括 [Compose 配置](compose.yaml)、[环境变量模板](.env.example)和 [Nginx 网关配置](gateway/nginx.conf)。在其上级目录执行：

```bash
cd deploy
test -e .env || install -m 600 .env.example .env
```

编辑 `.env`，将 `PG_PASSWORD` 和 `FOLIO_INITIAL_PASSWORD` 分别改为独立密码。成员初始密码至少 12 个字符，最多 72 个 UTF-8 字节。首次部署用 `openssl rand -hex 16` 生成 `SYSTEM_AES_KEY`，妥善保存，升级时沿用。

### 2. 选择镜像

API 和文档 Worker 共用后端镜像。默认使用 GHCR。

```dotenv
FOLIO_BACKEND_IMAGE=ghcr.io/botuui/folio-api:v0.2.2-release
FOLIO_WEB_IMAGE=ghcr.io/botuui/folio-web:v0.2.2-release
```

使用腾讯云时，将两行一起替换为：

```dotenv
FOLIO_BACKEND_IMAGE=ccr.ccs.tencentyun.com/botuui/folio-api:v0.2.2-release
FOLIO_WEB_IMAGE=ccr.ccs.tencentyun.com/botuui/folio-web:v0.2.2-release
```

### 3. 启动服务

默认组合为 ParadeDB 同库检索和本地存储。如需其他组合，先完成[数据库、检索和文件存储](#数据库检索和文件存储)中的配置。

使用本地存储时，先创建 API 和文档 Worker 共用的文件目录。

```bash
sudo install -d -m 0750 -o 1000 -g 1000 ./volumes/local-file-system
```

在 `deploy` 目录拉取预构建镜像并启动：

```bash
docker compose -f compose.yaml config --quiet &&
docker compose -f compose.yaml pull &&
docker compose -f compose.yaml up -d --no-build &&
docker compose -f compose.yaml ps
```

打开 `http://<服务器地址>:8088/`，创建工作区和首个系统管理员。若修改了 `FOLIO_HTTP_PORT`，使用实际端口。

## 连接 Windows 桌面端

1. 在桌面端欢迎页填写 Folio Web 根地址（如 `https://folio.example.com`）和设备名称。已免登录进入的用户可从左下角头像选择「登录 Folio」。
2. 点击「在浏览器中登录」，在同一台电脑上核对工作区和账号，点击「授权并返回桌面端」。
3. 回到桌面端，打开「资料」确认能看到有权访问的云端知识库。可同时选中本地库和云端库进行检索。

地址只填 Web 根地址，省略 `/api/v1` 和 `/desktop/connect`。授权回调使用电脑上的 `127.0.0.1` 临时端口，服务器无需额外开放端口。若另有反向代理，请保留授权请求头，并及时转发 `/api/v1/desktop/answer` 和 `/api/v1/runs/{id}/events` 的流式响应。

## 数据库、检索和文件存储

三种组合共用一份 Compose。使用内置服务时，在 `.env` 中选择一行配置。

| 组合 | `DB_TYPE` | `DB_IMAGE` | `SEARCH_BACKEND` | `COMPOSE_PROFILES` |
| --- | --- | --- | --- | --- |
| ParadeDB | `paradedb` | `paradedb/paradedb:v0.25.11-pg17` | `postgres` | `paradedb` |
| PostgreSQL (15 - 17) 与 Elasticsearch | `postgres` | `postgres:16.8-alpine` | `elasticsearch` | `postgres,elasticsearch` |
| MySQL 8.0.16+ 与 Elasticsearch | `mysql` | `mysql:8.4.2` | `elasticsearch` | `mysql,elasticsearch` |

- **内置 MySQL**　启用模板中的 `MYSQL_*` 参数，为 `MYSQL_PASSWORD` 和 `MYSQL_ROOT_PASSWORD` 分别设置密码。
- **文件存储**　默认 `FOLIO_STORAGE_BACKEND=local`。使用内置 MinIO 时改为 `minio`，在所选 `COMPOSE_PROFILES` 后追加 `,minio` 并填写 MinIO 端点、凭据和桶名。使用外部 S3 时改为 `s3`，填写 `S3_*` 参数。
- **内置 Elasticsearch**　填写 `SEARCH_ES_PASSWORD`。使用默认镜像时，在启动整套服务前执行下面两条命令，等健康检查通过。

```bash
sudo install -d -m 0750 -o 1000 -g 0 ./volumes/elasticsearch-data &&
docker compose -f compose.yaml up -d --wait elasticsearch
```

### 内置服务的服务器配置

小规模试用建议配置。

| 数据库与检索 | CPU | 内存 | 可用 SSD 空间 |
| --- | --- | --- | --- |
| ParadeDB（默认） | >= 2 vCPU | >= 4 GiB | >= 20 GiB |
| PostgreSQL + Elasticsearch | >= 4 vCPU | >= 8 GiB | >= 40 GiB |
| MySQL + Elasticsearch | >= 4 vCPU | >= 8 GiB | >= 40 GiB |

使用内置 MinIO 时，内存额外预留 >= 2 GiB。

## 从 v0.2.1 升级

### 1. 停机备份

在原 `deploy` 目录执行。以下命令适用于数据保存在 `volumes/` 的内置服务。外部数据库、检索服务和对象存储请另行备份。

```bash
umask 077
backup="../folio-backup-$(date +%Y%m%d-%H%M%S)"
mkdir "$backup" &&
cp .env compose.yaml "$backup/" &&
cp -r gateway "$backup/" &&
docker compose -f compose.yaml down &&
sudo tar -czf "$backup/volumes.tar.gz" volumes/
```

确认备份成功后再继续。保留原部署目录、Compose 项目名、`volumes/` 和 `.env`。

### 2. 更新部署文件和镜像

用 v0.2.2 的 `compose.yaml` 和 `.env.example` 替换同名文件。保留原有的 `.env` 和网关配置。发布版 Compose 直接拉取镜像，无需源码。

在原 `.env` 中，将 `FOLIO_BACKEND_IMAGE` 和 `FOLIO_WEB_IMAGE` 的标签都改为 `v0.2.2-release`。[查看完整镜像地址](#2-选择镜像)。沿用原数据库、检索、存储配置和 `SYSTEM_AES_KEY`。

### 3. 启动并验证

```bash
docker compose -f compose.yaml config --quiet &&
docker compose -f compose.yaml pull &&
docker compose -f compose.yaml up -d --no-build &&
docker compose -f compose.yaml exec -T gateway nginx -t &&
docker compose -f compose.yaml ps
```

后端启动时自动迁移数据库。沿用 v0.2.1 的检索后端时，无需手动重建索引或批量重新解析文档。

**已有 MinerU 配置**若标有「旧版逐页识别」，升级后仍按页处理。编辑时勾选确认并保存后，纯扫描 PDF 和图片型 PPT 会整份发送给该服务。若只打算发送单页或图片，请使用 OCR 引擎。

用原账号登录，检查已有文档的预览和检索，再上传一份新文档确认解析正常。在「系统设置 → 常规 → 界面语言」切换语言，刷新页面，确认当前浏览器记住了你的选择。

桌面端需单独[下载安装新版](https://github.com/botuui/folio/releases)。在「设置 → 常规 → 界面语言」选择语言，点击「保存并关闭」。桌面端和 Web 的语言设置相互独立。
