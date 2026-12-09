<p align="center">
  <img src="user-manual/pics/folio-icon.png" width="150" alt="Folio 标识">
</p>

<h1 align="center">拾笺 Folio</h1>

<p align="center">
  <strong>简体中文</strong> · <a href="README.en.md">English</a>
</p>

<p align="center">
  <a href="https://arxiv.org/abs/2610.22588"><img src="https://img.shields.io/badge/paper-arXiv%3A2610.22588-b31b1b" alt="SAG2 论文"></a>
  <img src="https://img.shields.io/badge/version-v0.2.0-087f8c" alt="版本 v0.2.0">
  <img src="https://img.shields.io/badge/deployment-self--hosted-286782" alt="支持自托管">
</p>

<p align="center"><strong>零向量建库 · 跨文档找答案 · 权限细到每一篇</strong></p>

<p align="center">让团队文档能查、能问、能追溯，从在线写作到发布共享，一套 Folio 就够了。</p>

<p align="center"><a href="#-快速开始">快速开始</a> · <a href="user-manual/功能模块.md">功能模块</a> · <a href="deploy/README.md">部署说明</a></p>



### 🔎 建库更轻，复杂问题也能找到证据

Folio 采用 **SAG2** 的检索路线，用全文索引直接组织文本，把模型评分和多轮补查留到查询时。回答附上引用，点开就能核对原文。

![Folio 问答展示原文配图，右侧可查看引用并打开发布版](user-manual/pics/23-问答图片与引用.png)


SAG2的索引提速约 7,000 倍，三项多跳检索评测达到新 SOTA。

> - 在 MuSiQue 文本上，SAG2 的索引用时约 2.36 秒，上一代 SAG 的报告用时为 4.57 小时。
> - 在 MuSiQue、2WikiMultiHopQA 和 HotpotQA 各 1,000 题的评测子集上，SAG2 的 Recall@10 分别为 **86.62%、97.43%、99.00%**，均超越 SAG。
> - 详见 [SAG2 论文](https://arxiv.org/abs/2610.22588) · [索引实验](https://www.zleap.com/en/blog/sag2-launch)

### 🔐 分享一篇，就授权一篇

一份方案可以单独授权给项目成员，也可以经审核共享到另一个知识库。团队不用为了分享一篇文档拆分整库，检索、问答和引用都遵循文档访问权限。

![把单篇文档授权给指定成员](user-manual/pics/08-共享授权-文档分享到用户.png)

### ✍️ 打开浏览器，随手写进团队知识库

内置可私有化部署的 Markdown 编辑器。会议纪要、方案和灵感都能在线写，支持自动保存、插图、表格和源码模式。发布后，获授权的同事就能查到。

![Folio 在线 Markdown 编辑器展示大纲、插图和表格工具，以及发布新版入口](user-manual/pics/13-编辑器.png)

## 📦 v0.2.0 版本变化 

### 1.成员能配自己的模型和工具 
个人可配置模型服务、对话参数、解析引擎和 MCP；管理员仍可为工作区配置共享资源并按成员授权。System One 支持配置多个连接并选择默认项。

### 2.图片识别结果对照着看
原图和识别文字并排显示，支持缩放、调整分栏、渲染 Markdown 和复制文字。

### 3.部署组合更灵活
支持 ParadeDB 同库检索，也可用 PostgreSQL 或 MySQL 搭配 Elasticsearch。文件可存在本地、MinIO 或 S3。


## 🚀 快速开始
### 1. 登录工作区

首次启动空工作区时，填写工作区和管理员信息，点击「创建工作区」。密码可按需显示或隐藏。

![首次初始化工作区和管理员](user-manual/pics/24-首次初始化.png)

初始化完成后，使用账号和密码登录。新成员首次登录需修改初始密码。

![登录](user-manual/pics/01-登录.png)

### 2. 认识工作区

左侧可进入「对话」「知识库」和共享资料；用户菜单提供个人设置与管理入口。

![工作区首页与对话导航](user-manual/pics/02-工作区首.png)

### 3. 创建知识库并添加资料

1. 进入「知识库」，点击「新建知识库」。
2. 打开知识库，点击「添加文档 → 上传文档」，拖入或选择文件或文件夹。若要直接写作，选择「新建文档」。
3. 在「解析进度」查看状态，解析成功后检查内容。

扫描件和图片需要配置解析引擎。单文件大小以「限额管理」中的有效上限为准。

![知识库首页](user-manual/pics/03-知识库首页.png)

![知识库详情](user-manual/pics/04-知识库详情.png)

![添加文档](user-manual/pics/05-添加文档.png)

![解析进度](user-manual/pics/06-解析进度.png)

### 4. 检索资料

在「对话 → 检索」输入关键词或问题，选择资料范围和检索模式，提交后打开结果查看原文。

![知识检索](user-manual/pics/07-知识检索.png)

### 5. 基于资料提问

在「对话 → 问答」选择资料范围和模型，输入问题后可以接着追问。展开检索过程可查看补查查询和新增证据，点击回答中的引用可核对原文。

![回答中显示图片和引用](user-manual/pics/23-问答图片与引用.png)

### 6. 分享与协作

通过「知识库设置」共享知识库，或在「文档授权」中分享单篇文档。分享到他人的知识库需要目标库所有者审核。

![设置知识库共享](user-manual/pics/08-共享授权-知识库共享.png)

![将单篇文档分享给用户](user-manual/pics/08-共享授权-文档分享到用户.png)

![申请将单篇文档分享至其他知识库](user-manual/pics/08-共享授权-文档分享到其他知识库.png)

![知识审核](user-manual/pics/09-知识审核.png)

## 🐳 自托管

### 部署要求

- 操作系统：Linux
- Docker Engine >= 24.0（建议）
- Docker Compose >= 2.20
- 默认组合建议配置：CPU >= 2 vCPU，内存 >= 4 GiB，可用 SSD 空间 >= 20 GiB

其他部署组合见[内置服务的服务器配置](deploy/README.md#内置服务的服务器配置)。

### 1. 首次部署
发行版可用预构建镜像在 Linux 上运行，默认使用 ParadeDB 和本地文件存储。按部署说明准备 `.env`、设置初始凭据，并初始化本地文件目录，再启动服务。[部署说明](deploy/README.md)

```bash
cd deploy
docker compose -f compose.yaml config --quiet &&
docker compose -f compose.yaml pull &&
docker compose -f compose.yaml up -d --no-build
```

### 2. 从V0.1.1升级
新版本更新了索引方式，升级时可以保证数据不丢失，但是所有文件需要重新解析。
[升级说明](deploy/README.md#从-v011-升级)

## 🤝 贡献与反馈

欢迎通过 GitHub Issues 提交问题、使用反馈和功能建议。请尽量说明操作步骤、预期结果和实际结果，并在分享截图或日志前检查其中的信息。

本项目暂不接受 Pull Request，感谢理解与支持。

## 📄 使用许可

Folio 镜像可用于个人或组织的非商业自托管，商业使用须事先取得单独授权。许可范围见 [Folio 软件使用许可](LICENSE.md)。镜像中包含的第三方组件遵循各自的许可证。

## 🙏 致谢

感谢 SAG2 团队提供的论文和算法，为 Folio 的检索设计提供了重要参考。[SAG2 论文](https://arxiv.org/abs/2610.22588)

## 💬 联系作者

> 微信公众号「AISpace研习所」，欢迎扫码关注 👇

![关注作者](user-manual/pics/99-联系作者.png)
