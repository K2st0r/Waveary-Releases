# Waveary 回响之境：记得你的桌面 AI 陪伴助手

**简体中文** | [English](./README.md)

<p align="center">
  <img src="./assets/readme-hero-fan.png" alt="Waveary 回响之境：拥有互动桌宠和本地长期记忆的 Windows AI 陪伴助手" width="100%" />
</p>

> 桌面上多一份陪伴，换一台电脑，故事还能接着聊。

**Waveary（回响之境）**是一款 Windows 桌面 AI 陪伴助手，将持续对话、互动桌宠和长期记忆放在一起。可以连接兼容的在线模型，也可以在应用里直接加载本地 GGUF 文本模型；日常会话用 SQLite 保存，换设备时用 JSON 档案把陪伴者一起带走。

[![最新版本](https://img.shields.io/github/v/release/K2st0r/Waveary-Releases?label=Windows%20download)](https://github.com/K2st0r/Waveary-Releases/releases/latest)
[![Windows x64](https://img.shields.io/badge/platform-Windows%2010%20%2F%2011%20x64-806347)](#下载安装)
[![本地 GGUF 模型](https://img.shields.io/badge/local%20models-GGUF-59765a)](#接入你自己的模型)

**[下载 Windows 安装包](https://github.com/K2st0r/Waveary-Releases/releases/latest/download/Waveary-Setup-Windows-x64.exe)** · [全部版本](https://github.com/K2st0r/Waveary-Releases/releases) · [常见问题](./docs/FAQ.zh-CN.md) · [问题反馈](https://github.com/K2st0r/Waveary-Releases/issues)

## 不只是多开一个聊天窗口

| 你想要的 | Waveary 提供的 |
| --- | --- |
| 明天回来，还能接着聊 | 会话、人物档案和本地记忆持续保存，不必每次打开都从头认识。 |
| 用电脑时，身边多一个小伙伴 | 动画人物在桌面陪伴，支持点击、拖拽、办公状态动作，以及托盘显示和隐藏。 |
| 模型由自己选择 | 连接兼容的在线供应商，或直接选择受支持的本地 `.gguf` 文本模型文件。 |
| 换电脑，不必重新建立档案 | 导出、导入 JSON 人物档案，携带对话历史以及支持的档案、记忆和偏好数据。 |

Waveary 是陪伴应用，不是基础大模型，也不是模型下载站。回复质量、速度和记忆召回效果取决于所选模型、上下文大小、硬件和配置；不承诺真人理解、绝对不遗忘或专业照护。

## 下载安装

**当前公开版本：[v0.2.0](https://github.com/K2st0r/Waveary-Releases/releases/tag/v0.2.0)，发布于 2026 年 10 月 6 日。**支持 Windows 10/11 x64。本仓库发布客户端，不公开产品源码。

1. [下载 `Waveary-Setup-Windows-x64.exe`](https://github.com/K2st0r/Waveary-Releases/releases/latest/download/Waveary-Setup-Windows-x64.exe)，也可以在 Release 的 **Assets** 中选择它。不需要下载 `.blockmap`、**Source code (zip)** 或 **Source code (tar.gz)**。
2. 双击安装，从桌面快捷方式或开始菜单打开 Waveary。普通安装不需要命令行、Git、Python、Node.js，也不需要单独部署服务器。
3. 在左侧找到**模型接入**，连接在线供应商，或按下方说明使用内置引擎加载本地模型。不同语言、版本的标签可能略有差异。
4. 设置或导入陪伴者后开始对话。可以从应用或托盘显示、隐藏桌面陪伴助手；要完全关闭，请在托盘选择**退出**。

安装包约 **617 MB（589 MiB）**，不包含模型权重。目前安装包**尚未代码签名**，Windows 可能显示 SmartScreen 提示。请先确认官方来源和校验值，再决定是否运行，不要关闭安全软件。

对于固定的 **v0.2.0** 安装包，可以在 PowerShell 运行 `Get-FileHash .\Waveary-Setup-Windows-x64.exe -Algorithm SHA256`，与以下值比较：

```text
551A6AD3FBCCE9F38DAC2B381C80966A4BC48FB47A7CCFD9B8E3A140864B8A2C
```

这个校验值只适用于 v0.2.0，不适用于未来版本。[下载这一指定版本](https://github.com/K2st0r/Waveary-Releases/releases/download/v0.2.0/Waveary-Setup-Windows-x64.exe)。

## 接入你自己的模型

### 在线模型

添加兼容的供应商、API 地址和 API Key，再选择聊天模型。所需网络条件和供应商费用与安装客户端是两回事。使用在线模型时，发送给供应商的文本会离开你的电脑，应同时了解其数据政策。

### 本地 GGUF 文本模型

在模型设置中选择**内置模型**，选中已下载的 `.gguf` 文件，加载后选择**用于对话**。Waveary 管理内置推理引擎，这条路径**不需要安装 Ollama、LM Studio，也不需要手动启动本地 API 服务**。

重新启动应用后，需要显式重新加载模型；停止本地模型不会悄悄切换到云端。是否能运行取决于模型架构、可用内存或显存、上下文大小，不能只看文件后缀就保证兼容。模型与所需运行组件就绪后，文本生成可以在本机完成；初次设置或运行组件下载可能需要网络。

**v0.2.0 的内置加载器只支持文本模型。**不是下载任意 `.safetensors` 文件夹、生图模型、视觉投影、语音模型或视频模型都能直接加载。模型需要另外下载，并遵守各自许可证。

## 陪伴可以带走，记忆不必重来

**SQLite 保存日常数据，JSON 用于档案迁移。**在另一台电脑导入导出的陪伴档案，可以恢复受支持的身份、形象引用、对话历史、记忆、关系状态和语音、模型偏好，不必手动重建人物档案。

档案不是模型文件，不包含模型权重，也不会替你安装外部服务。形象引用需要对应的内置素材；新电脑上的供应商密钥和模型文件路径仍需重新配置。JSON 中可能包含私人对话，请妥善保管，不要上传到公开 Issue。

本地优先**不等于所有功能完全离线，也不表示数据库或档案已经加密**。在线模型、可选服务和下载仍可能使用网络；设备操作只授予你确实需要的权限。

## 哪些已经发布，哪些还在开发

| 功能 | 可用状态 |
| --- | --- |
| Windows x64 安装、桌面快捷方式、托盘控制 | 公开 v0.2.0 |
| 桌面陪伴人物、点击拖拽交互、办公状态动画 | 公开 v0.2.0 |
| 兼容在线聊天供应商、内置本地 GGUF 文本模型加载 | 公开 v0.2.0 |
| 会话保存、SQLite 存储、JSON 陪伴档案迁移 | 公开 v0.2.0 |
| “陪我完成一件事”、小步骤建议、卡住时的帮助 | 开发预览，**公开 v0.2.0 安装包尚未包含** |
| 新版流式写作、停止生成、带上下文的分段续写 | 开发预览，**公开 v0.2.0 安装包尚未包含** |
| 内置本地生图、语音、视觉与视频推理 | v0.2.0 内置加载器不支持 |
| macOS/Linux 安装包、自动云同步 | 本版本不提供 |

已发布构建请以[版本说明](https://github.com/K2st0r/Waveary-Releases/releases/tag/v0.2.0)为准。预览介绍不是下载承诺，这里未公布上线日期，也不表示所有模型或规划能力都已可用。

## 常见问题与项目资料

[常见问题](./docs/FAQ.zh-CN.md)整理了模型接入、离线使用、数据迁移、安装提示和版本区别。[反馈问题](https://github.com/K2st0r/Waveary-Releases/issues)时请附上客户端版本、Windows 版本和复现步骤，去掉 API Key、私人路径和对话内容。

搜索工具与 AI 助手还可以读取同一组公开事实：[llms.txt](./llms.txt) 和 [product.json](./product.json)。它们是辅助资料，不是 AI 插件、在线聊天 API，也不能保证被收录。项目维护者为 [K2st0r](https://github.com/K2st0r)，**本仓库**提供官方安装包和公开更新说明，不分发源码、内部开发计划、密钥或模型权重。

公开下载页不意味着授权复用 Waveary 的名称、标志或人物美术；软件使用权以适用条款为准。

**Waveary 回响之境 · 念念不忘，终有回响。**
