<p align="center">
  <img src="user-manual/pics/folio-icon.png" width="150" alt="Folio logo">
</p>

<h1 align="center">Folio</h1>

<p align="center">
  <a href="README.md">简体中文</a> · <strong>English</strong>
</p>

<p align="center">
  <a href="https://arxiv.org/abs/2610.22588"><img src="https://img.shields.io/badge/paper-arXiv%3A2610.22588-b31b1b" alt="SAG2 paper"></a>
  <img src="https://img.shields.io/badge/version-v0.2.1-087f8c" alt="Version v0.2.1">
  <img src="https://img.shields.io/badge/deployment-self--hosted-286782" alt="Self-hosted">
</p>

<p align="center"><strong>Index without embeddings · Find answers across documents · Control access to each document</strong></p>

<p align="center"><a href="https://github.com/botuui/folio/releases">Download the desktop app</a> · <a href="#desktop">Desktop quick start</a> · <a href="#cloud">Cloud collaboration</a> · <a href="deploy/README.en.md">Deployment guide</a></p>

![Folio desktop workspace with Chat, Search, and Library tabs and an @ picker for choosing sources](user-manual/pics/01-工作区首页.png)

## ✨ Key features

### 🔎 Build a lightweight index and find evidence for complex questions

Folio uses **SAG2** to retrieve evidence across documents. Once a document is parsed, Folio builds a full-text index directly from the text. **Indexing needs no embedding model, no prebuilt knowledge graph, and zero model tokens.** Select a citation in any answer to check the original passage.

![An answer with an image from the source document and a side panel showing the citation and a link to the published version](user-manual/pics/02-问答与原文引用.png)

The SAG2 team reported **roughly 7,000× faster indexing** than SAG and the highest Recall@10 on all three multi-hop retrieval benchmarks in the study.

> - On the same MuSiQue passages, SAG2 took about 2.36 seconds to build the index, compared with 4.57 hours reported for SAG.
> - On 1,000-question subsets of MuSiQue, 2WikiMultiHopQA, and HotpotQA, SAG2 achieved Recall@10 scores of **86.62%, 97.43%, and 99.00%**, respectively, outperforming SAG on all three.
> - [SAG2 paper](https://arxiv.org/abs/2610.22588) · [Indexing experiment](https://www.zleap.com/en/blog/sag2-launch)

### 🔐 Share a single document and keep the rest private

Share a proposal with specific teammates or request approval to share it in another knowledge base. You don’t need to split up a knowledge base to share one file. Search results, answers, and citations all respect document permissions.

![Granting selected teammates access to a single document](user-manual/pics/03-单篇文档授权.png)

### ✍️ Write directly in your team’s knowledge base

Capture meeting notes, draft proposals, and jot down ideas in Folio’s self-hosted Markdown editor. It runs in your browser and supports autosave, images, tables, and source mode. Once you publish, teammates with access can find the document in search.

![The Markdown editor with a document outline, image and table tools, and an option to publish a new version](user-manual/pics/04-在线编辑器.png)

### 📂 Turn a folder into a personal knowledge base

**Build a knowledge base and ask questions without signing in.** Choose a folder and Folio indexes it on your computer without uploading it to your team workspace. Set up an answer model to start asking questions about them.

![Creating a local knowledge base by selecting an existing folder, choosing parsing options, and clicking Add folder](user-manual/pics/05-本地知识库问答.png)

### ☁️ Ask once, search local and cloud documents together

Sign in to your team workspace to **search local and cloud sources with one question**. Type `@` to select local knowledge bases, cloud knowledge bases, and documents shared with you. Narrow the search by tag or document.

![The search scope includes 187 documents across a local knowledge base, a cloud knowledge base, and documents shared with the user](user-manual/pics/06-本地与云端混合问答.png)

## 📦 What’s new in v0.2.1

- **Folio for desktop** lets you index, search, and ask questions about local folders without signing in. Sign in to collaborate with your team and search local and cloud sources together.
- **Document graphs and multi-hop retrieval** let you explore connections between documents and follow them to find additional evidence.

## 🚀 Quick start

### Desktop

The desktop app currently supports Windows only. Download the installer from [GitHub Releases](https://github.com/botuui/folio/releases), install Folio, and select **Continue without signing in**.

1. **Index a local folder.** Open **Library → New knowledge base → Choose existing folder**. Select a folder and your parsing options, then click **Add folder**. You can search the files once parsing finishes.
2. **Ask about your documents.** Add a model under **Settings → Answer model settings**. Return to **Chat**, type `@`, and select your local knowledge base. Try asking “What delivery dates did we agree on in last week’s meeting?” Select a citation to check the original notes.
3. **Compare the notes with a cloud document.** Click your avatar in the lower left, choose **Sign in to Folio**, enter your workspace URL, and [authorize the app in your browser](deploy/README.en.md#connect-the-desktop-app). Type `@`, select both knowledge bases, and click **Apply scope**. Ask “Do the delivery dates in the meeting notes match the project plan?”
4. **Share the notes with a teammate.** Open the local document, click the share icon, select a teammate, and click **Confirm sharing**. Keep Folio running until the upload finishes. Your teammate can open the notes in **Received documents**. You can manage the shared snapshot under **Desktop shares** in the web app.

> Creating a local knowledge base does not automatically upload original files to your workspace. Remote parsing or image recognition services may receive files, pages, or images. Remote answer models receive your question and relevant excerpts. When you confirm sharing, the workspace receives the selected file, its parsed text, and its indexed passages. [Desktop privacy notice](PRIVACY.md#folio-desktop-privacy-notice)

### Cloud

If you’re self-hosting Folio for the first time, [deploy the services](deploy/README.en.md#first-time-deployment) and create a workspace and an administrator account. Administrators can add members and grant access to models and parsing engines under **User menu → Permissions**.

Sign in and open **Knowledge bases → New knowledge base**. Select **Add document** to [upload files or folders](user-manual/pics/09-上传文档.png) or create a document in your browser. Once you publish, choose what to share.

| What to share | How to grant access |
| --- | --- |
| One document | Open **Sharing → Grant access to users** on the document, select teammates, and save. They can open it under **Received documents**. |
| An entire knowledge base | Open **Knowledge base settings → Edit sharing permissions**. Filter members by organization, review the list, and click **Save permissions**. Members can [search](user-manual/pics/10-知识检索.png) published documents and ask questions about them. |

![A knowledge base owner filtering members by organization before saving permissions](user-manual/pics/07-知识库授权.png)

**Sharing across knowledge bases requires approval from the receiving owner.**

1. **As the requester**, open **Sharing → Grant access to knowledge bases** on the document. Check a knowledge base to request sharing or uncheck it to request removal. Click **Save permissions**.
2. **As the receiving owner**, open **User menu → Knowledge review**. Preview the document and approve or reject the request. You can find past decisions under **Review history**.

![A knowledge base owner reviewing an incoming document sharing request](user-manual/pics/08-知识审核.png)

## 🐳 Self-hosting

### Deployment requirements

- Linux
- Docker Engine >= 24.0 (recommended)
- Docker Compose >= 2.20
- For the default setup, we recommend at least 2 vCPUs, 4 GiB of RAM, and 20 GiB of free SSD space.

For other setups, see [server sizing for bundled services](deploy/README.en.md#server-sizing-for-bundled-services).

### 1. First-time deployment

Folio uses ParadeDB and local file storage by default. Follow the [first-time deployment guide](deploy/README.en.md#first-time-deployment) to prepare `.env`, set credentials, and create the storage directory. Then run these commands from the parent directory of `deploy`.

```bash
cd deploy
docker compose -f compose.yaml config --quiet &&
docker compose -f compose.yaml pull &&
docker compose -f compose.yaml up -d --no-build
```

### 2. Upgrade from v0.2.0

Back up your database, files, and `.env` before updating the API, document worker, web app, and gateway configuration together. The backend migrates the database on startup. If you keep the same search backend, you can skip reprocessing existing documents. See the [upgrade guide](deploy/README.en.md#upgrade-from-v020).

## 🤝 Contributions and feedback

Use [GitHub Issues](https://github.com/botuui/folio/issues) to report bugs, share feedback, or suggest features. For bug reports, include the steps to reproduce, what you expected, and what happened. Check screenshots and logs for sensitive information before posting.

We don’t currently accept pull requests. Thank you for understanding.

## 📄 License

Individuals and organizations may use the Folio desktop app and self-hosted container images for non-commercial purposes. Commercial use requires prior written authorization from the Folio project.

[Software license](LICENSE.md#folio-software-license) · [Desktop privacy notice](PRIVACY.md#folio-desktop-privacy-notice) · [Desktop third-party notices](THIRD-PARTY-NOTICES.txt)

## 🙏 Acknowledgments

We thank the SAG2 team for the [paper](https://arxiv.org/abs/2610.22588) and algorithm that helped shape Folio’s retrieval design.
