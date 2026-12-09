<p align="center"><img src="user-manual/pics/folio-icon.png" width="150" alt="Folio logo"></p>
<h1 align="center">Folio</h1>
<p align="center"><a href="README.md">简体中文</a> · <strong>English</strong></p>
<p align="center">
  <a href="https://arxiv.org/abs/2610.22588"><img src="https://img.shields.io/badge/paper-arXiv%3A2610.22588-b31b1b" alt="SAG2 paper"></a>
  <img src="https://img.shields.io/badge/version-v0.2.0-087f8c" alt="Version v0.2.0">
  <img src="https://img.shields.io/badge/deployment-self--hosted-286782" alt="Self-hosted">
</p>
<p align="center"><strong>Build without vectors · Find answers across documents · Share one document at a time</strong></p>
<p align="center">Make team documents searchable, ask questions with traceable answers, and write and share in one place.</p>
<p align="center"><a href="#-quick-start">Quick start</a> · <a href="user-manual/功能模块.en.md">Features</a> · <a href="deploy/README.en.md">Deployment</a></p>

### 🔎 Lightweight indexing, evidence for complex questions

Folio uses the **SAG2** retrieval approach, organizing text with a full-text index and applying model scoring and additional searches at query time. Answers include citations to the source.

![Folio answer with source preview](user-manual/pics/23-问答图片与引用.png)

SAG2 research reports approximately 7,000× faster indexing and state-of-the-art results on three multi-hop retrieval benchmarks.

> - On the same MuSiQue passages, SAG2 indexed in about 2.36 seconds versus 4.57 hours reported for SAG.
> - On 1,000-question subsets of MuSiQue, 2WikiMultiHopQA, and HotpotQA, SAG2 achieved Recall@10 of **86.62%, 97.43%, and 99.00%**, exceeding SAG.
> - See the [SAG2 paper](https://arxiv.org/abs/2610.22588) and [indexing experiment](https://www.zleap.com/en/blog/sag2-launch).

### 🔐 Share one document at a time

Grant an individual document to project members or request to share it with another knowledge base for approval. Search, answers, and citations respect document access permissions.

![Document authorization](user-manual/pics/08-共享授权-文档分享到用户.png)

### ✍️ Write directly in your team knowledge base

The self-hosted Markdown editor supports automatic saving, images, tables, and source mode. Publish meeting notes, proposals, and ideas for authorized teammates to find.

![Markdown editor](user-manual/pics/13-编辑器.png)

## 📦 What's new in v0.2.0

### 1. Personal models and tools

Members can configure their own model services, conversation settings, parsing engines, and MCP endpoints. Administrators can configure shared workspace resources and grant access to individual members. System One supports multiple connections and lets you choose a default.

### 2. Side-by-side image and OCR preview

Compare the original image with its recognized text. Zoom the image, resize the panes, render the text as Markdown, or copy it.

### 3. More deployment options

Use ParadeDB for both the database and search, or pair PostgreSQL or MySQL with Elasticsearch. Store files locally, in MinIO, or in S3.

## 🚀 Quick start

### 1. Sign in

On first launch of an empty workspace, enter workspace and administrator details, then select **Create workspace**. You can show or hide the passwords as needed.

![Initialize workspace](user-manual/pics/24-首次初始化.png)

After setup, sign in with your account. New members must change their initial password at first login.

![Sign in](user-manual/pics/01-登录.png)

### 2. Explore the workspace

Use the sidebar to open conversations, knowledge bases, and shared resources. The user menu provides personal and administrative settings.

![Workspace](user-manual/pics/02-工作区首.png)

### 3. Create a knowledge base and add documents

1. Open **Knowledge base** and select **New knowledge base**.
2. Open it and select **Add document → Upload documents**, then drag in or select files or folders. Choose **New document** to start writing.
3. Check **Parsing progress** and review the content after parsing succeeds.

Scanned documents and images require a configured parsing engine. The effective per-file limit is set in quota management.

![Knowledge base home](user-manual/pics/03-知识库首页.png)

![Knowledge base](user-manual/pics/04-知识库详情.png)

![Add documents](user-manual/pics/05-添加文档.png)

![Parsing progress](user-manual/pics/06-解析进度.png)

### 4. Search

In **Conversation → Search**, enter keywords or a question, choose the scope and search mode, and open a result to view the source.

![Search](user-manual/pics/07-知识检索.png)

### 5. Ask questions

In **Conversation → Q&A**, choose a scope and model, then ask a question and follow up as needed. Expand the retrieval details to see follow-up searches and new evidence. Select a citation to check the source.

![Answer and citations](user-manual/pics/23-问答图片与引用.png)

### 6. Share and collaborate

Share a knowledge base in **Knowledge base settings** or an individual document through **Document authorization**. Sharing to another owner's knowledge base requires approval.

![Knowledge base sharing](user-manual/pics/08-共享授权-知识库共享.png)

![Document sharing with users](user-manual/pics/08-共享授权-文档分享到用户.png)

![Sharing to another knowledge base](user-manual/pics/08-共享授权-文档分享到其他知识库.png)

![Knowledge review](user-manual/pics/09-知识审核.png)

## 🐳 Self-host

### Deployment requirements

- Operating system: Linux
- Docker Engine >= 24.0 (recommended)
- Docker Compose >= 2.20
- Recommended for the default setup: CPU >= 2 vCPU, memory >= 4 GiB, available SSD space >= 20 GiB

For other setups, see [server sizing for bundled services](deploy/README.en.md#server-sizing-for-bundled-services).

### 1. First-time deployment

The release runs on Linux using prebuilt images. It defaults to ParadeDB and local file storage. Follow the deployment guide to prepare `.env`, set the initial credentials, and create the local storage directory before starting the services. [Deployment guide](deploy/README.en.md)

```bash
cd deploy
docker compose -f compose.yaml config --quiet &&
docker compose -f compose.yaml pull &&
docker compose -f compose.yaml up -d --no-build
```

### 2. Upgrade from v0.1.1

The new version changes how search indexes are built. The upgrade preserves existing data, but all files need to be parsed again. [Upgrade guide](deploy/README.en.md#upgrade-from-v011)

## 🤝 Contributions and feedback

Please submit issues, feedback, and feature suggestions through GitHub Issues. Include the steps to reproduce, expected behavior, and actual results where possible. Check screenshots and logs before sharing.

This project does not currently accept pull requests.

## 📄 License

Folio images are available for personal or organizational non-commercial self-hosting. Commercial use requires prior separate authorization. See the [Folio software license](LICENSE.md); third-party components follow their respective licenses.

## 🙏 Acknowledgements

Thanks to the SAG2 team for the paper and algorithm that informed Folio retrieval. [SAG2 paper](https://arxiv.org/abs/2610.22588)
