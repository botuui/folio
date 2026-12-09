# 自托管拾笺 Folio v0.2.0

**简体中文** · [English](README.en.md)

部署包包含 [Compose 配置](compose.yaml)、[环境变量模板](.env.example)和 [Nginx 网关配置](gateway/nginx.conf)。使用预构建的 API 和 Web 镜像即可部署。API 处理问答和深入检索，文档 Worker 使用同一后端镜像处理导入、解析和索引。

## 部署要求

- 操作系统：Linux
- Docker Engine >= 24.0（建议）
- Docker Compose >= 2.20

## 首次部署

将整个 `deploy` 目录复制到 Linux 服务器，执行：

```bash
cd deploy
cp .env.example .env
```

编辑 `.env`，将两个 `FOLIO_*_IMAGE` 改成对应的地址和标签。
```dotenv
FOLIO_BACKEND_IMAGE=ghcr.io/botuui/folio-api:v0.2.0-release
FOLIO_WEB_IMAGE=ghcr.io/botuui/folio-web:v0.2.0-release
```

有些网络环境可以从腾讯云获取镜像
```dotenv
FOLIO_BACKEND_IMAGE=ccr.ccs.tencentyun.com/botuui/folio-api:v0.2.0-release
FOLIO_WEB_IMAGE=ccr.ccs.tencentyun.com/botuui/folio-web:v0.2.0-release
```

默认组合为 ParadeDB 同库检索和本地文件存储。以该组合首次部署时执行：

```bash
sudo install -d -m 0750 -o 1000 -g 1000 ./volumes/local-file-system 
docker compose up -d
```

如果使用 `elasticsearch` 搜索引擎，还需额外首执行：
```bash
sudo install -d -m 0750 -o 1000 -g 0 ./volumes/elasticsearch-data
```


打开 `http://<服务器地址>:8088/`，初始化工作区及管理员。若修改了 `FOLIO_HTTP_PORT`，使用实际端口。

## 数据库、检索和文件存储

三种部署组合共用同一份 Compose。下表使用内置服务。

| 组合 | `DB_TYPE` | `DB_IMAGE` | `SEARCH_BACKEND` | `COMPOSE_PROFILES` |
| --- | --- | --- | --- | --- |
| ParadeDB | `paradedb` | `paradedb/paradedb:v0.25.11-pg17` | `postgres` | `paradedb` |
| PostgreSQL (15 - 17) 与 Elasticsearch | `postgres` | `postgres:16.8-alpine` | `elasticsearch` | `postgres,elasticsearch` |
| MySQL 8.0.16+ 与 Elasticsearch | `mysql` | `mysql:8.4.2` | `elasticsearch` | `mysql,elasticsearch` |

### 内置服务的服务器配置

小规模试用建议配置。

| 数据库与检索 | CPU | 内存 | 可用 SSD 空间 |
| --- | --- | --- | --- |
| ParadeDB（默认） | >= 2 vCPU | >= 4 GiB | >= 20 GiB |
| PostgreSQL + Elasticsearch | >= 4 vCPU | >= 8 GiB | >= 40 GiB |
| MySQL + Elasticsearch | >= 4 vCPU | >= 8 GiB | >= 40 GiB |

使用内置 MinIO 时，内存额外预留 >= 2 GiB。

## 从 v0.1.1 升级
1. 停止服务并进行数据和配置备份。
```
cd deploy
docker compose down

## 备份
tar -czvf volumes-backup.tar.gz volumes/  
cp .env .env.bak
```

2. 复制新版 `deploy`文件，编辑新版 `.env`，保留原业务库和对象存储配置。涉及配置参数如下
```
DB_TYPE=paradedb
SEARCH_BACKEND=postgres
FOLIO_STORAGE_BACKEND=minio
COMPOSE_PROFILES=paradedb,minio
PG_HOST=<对应原参数DB_HOST>
PG_PORT=<对应原参数DB_PORT>
PG_USER=<对应原参数DB_USER>
PG_PASSWORD=<对应原参数DB_PASSWORD>
PG_NAME=<对应原参数DB_NAME>
PG_SSLMODE=<对应原参数DB_SSLMODE>
MINIO_ENDPOINT=<保留原参数>
MINIO_ROOT_USER=<保留原参数>
MINIO_ROOT_PASSWORD=<保留原参数>
MINIO_BUCKET_NAME=<保留原参数>
FOLIO_BACKEND_IMAGE=ghcr.io/botuui/folio-api:v0.2.0-release
FOLIO_WEB_IMAGE=ghcr.io/botuui/folio-web:v0.2.0-release
SYSTEM_AES_KEY=<保留原参数>
FOLIO_INITIAL_PASSWORD=<保留原参数>
```

3. 在维护窗口执行下列命令。升级后的后端会执行数据库迁移；ParadeDB 会基于存量片段更新同库索引。升级完成后，使用原账号登录，检查已有文档的预览、下载和检索，并上传一份测试文档确认解析和索引。

```bash
docker compose -f compose.yaml config --quiet &&
docker compose -f compose.yaml pull &&
docker compose -f compose.yaml up -d --no-build --remove-orphans &&
docker compose -f compose.yaml exec -T gateway nginx -t &&
docker compose -f compose.yaml exec -T gateway nginx -s reload &&
docker compose -f compose.yaml ps
```
