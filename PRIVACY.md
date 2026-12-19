# 拾笺 Folio 桌面端隐私说明

## 本机资料

免登录即可建立本地知识库。文件索引、应用设置和本地对话保存在这台电脑上，解析稿的位置由设置决定。检索历史保存在本机 WebView 中。登录凭据和模型密钥在 Windows 上由 DPAPI 保护。macOS 和 Linux 使用 AES-256-GCM 加密，主密钥分别保存在系统钥匙串和 Secret Service 中。请限制他人对本机账号的访问。

## 模型和解析服务

选择远程评分或回答模型时，所选服务会收到问题及相关文本片段，可能包括相邻段落和对话上下文。使用远程文档解析服务时，可能会提交完整原件。使用图片识别时，所选服务会收到相关页面或图片。发送前请确认你有权使用相应服务，并了解其数据保留规则。

## 登录和分享

浏览器授权会将此设备与所选 Folio 工作区关联。云端检索会发送问题、资料范围和检索参数。云端问答及历史受该工作区管理。建立本地知识库不会自动上传原件。确认上传到云端库或分享本地文档时，所选服务器会收到相应文件和处理所需的数据，分享快照可包含原件、解析正文和索引片段。撤销分享会取消相关访问授权，接收人已经保存的副本可能仍然存在。

## 管理记录

在「设置 → 数据与隐私」可清空本机对话和检索记录。云端记录和原件需分别管理。需要处理服务器上的数据时，请联系该工作区管理员。项目联系方式见 https://github.com/botuui/folio。

# Folio Desktop Privacy Notice

## Local data

You can create a local knowledge base without signing in. File indexes, settings, and local conversations are stored on this computer. Your settings determine where parsed documents are saved. The local WebView stores search history. Windows protects login credentials and model keys with DPAPI. On macOS and Linux, Folio encrypts them with AES-256-GCM and stores the master key in Keychain or Secret Service, respectively. Limit access to your system account.

## Models and parsing services

Remote scoring and answer services receive your question and relevant excerpts, which may include adjacent passages and conversation context. Remote document parsing may send the full original file. Image recognition sends the relevant pages or images to the selected service. Check your authorization and the provider's retention policy before sending content.

## Sign-in and sharing

Browser authorization links this device to the selected Folio workspace. Cloud search sends your query, scope, and search settings. The workspace manages cloud Q&A and history. Creating a local knowledge base does not automatically upload originals. When you confirm a cloud upload or share a local document, the selected server receives the relevant file and data needed for processing. Shared snapshots may include the original, parsed text, and indexed passages. Revoking access cannot recall copies that recipients have already saved.

## Managing records

Use Settings → Data and privacy to clear local conversations and search history. Manage cloud records and original files separately. Contact your workspace administrator about server data. Project contact details are available at https://github.com/botuui/folio.
