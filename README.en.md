<p align="center"><img src="user-manual/pics/folio-icon.png" width="150" alt="Folio logo"></p>
<h1 align="center">Folio</h1>
<p align="center"><a href="README.md">简体中文</a> · <strong>English</strong></p>
<p align="center">
  <a href="https://arxiv.org/abs/2610.22588"><img src="https://img.shields.io/badge/paper-arXiv%3A2610.22588-b31b1b" alt="SAG2 paper"></a>
  <img src="https://img.shields.io/badge/version-v0.1.1-087f8c" alt="Version v0.1.1">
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

## 📦 Releases
### v0.1.1
1. **Editor improvements.** Add drawing boards, LaTeX formulas, mind maps, flowcharts, and more. Right-click to edit blocks, drag to resize them, and export to Markdown.
2. Preview PPT and PPTX files with continuous scrolling and page jumps.
3. **Upload improvements.** Drag in files or folders and keep the original folder structure. Administrators can set each user's maximum file size in **Quota management**.
4. Add models from providers including Anthropic Messages, the native Google Gemini API, xAI Grok, and Xiaomi MiMo. [Upgrade from v0.1.0](deploy/README.en.md#upgrade)

## 🚀 Quick start

### 1. Sign in

On first launch of an empty workspace, enter workspace and administrator details, then select **Create workspace**.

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

In **Conversation → Q&A**, choose a scope and model, then submit a question. Select a citation to view its source.

![Answer and citations](user-manual/pics/23-问答图片与引用.png)

### 6. Share and collaborate

Share a knowledge base in **Knowledge base settings** or an individual document through **Document authorization**. Sharing to another owner's knowledge base requires approval.

![Knowledge base sharing](user-manual/pics/08-共享授权-知识库共享.png)

![Document sharing with users](user-manual/pics/08-共享授权-文档分享到用户.png)

![Sharing to another knowledge base](user-manual/pics/08-共享授权-文档分享到其他知识库.png)

![Knowledge review](user-manual/pics/09-知识审核.png)

## 🐳 Self-host

On a Linux server, enter the `deploy` directory, copy the configuration, set the published backend and web image addresses, and start the services. See the [deployment guide](deploy/README.en.md).

```bash
cd deploy
cp .env.example .env
# Edit .env and set FOLIO_BACKEND_IMAGE and FOLIO_WEB_IMAGE
docker compose up -d
```

## 🤝 Contributions and feedback

Please submit issues, feedback, and feature suggestions through GitHub Issues. Include the steps to reproduce, expected behavior, and actual results where possible. Check screenshots and logs before sharing.

This project does not currently accept pull requests.

## 📄 License

Folio images are available for personal or organizational non-commercial self-hosting. Commercial use requires prior separate authorization. See the [Folio software license](LICENSE.md); third-party components follow their respective licenses.

## 🙏 Acknowledgements

Thanks to the SAG2 team for the paper and algorithm that informed Folio retrieval. [SAG2 paper](https://arxiv.org/abs/2610.22588)
