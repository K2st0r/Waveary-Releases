# Waveary: A Desktop AI Companion That Remembers You

**English** | [简体中文](./README.zh-CN.md)

<p align="center">
  <img src="./assets/readme-hero-fan.png" alt="Waveary, a Windows AI companion with an interactive desktop character and long-term local memory" width="100%" />
</p>

> A little company on your desktop. A conversation you can carry with you.

**Waveary (回响之境)** is a Windows AI companion for ongoing conversation, an interactive desktop pet, and long-term memory. Use a compatible online model or load a local GGUF text model directly in the app. Keep live conversations in SQLite and move a companion to another device with a JSON archive.

[![Latest release](https://img.shields.io/github/v/release/K2st0r/Waveary-Releases?label=Windows%20download)](https://github.com/K2st0r/Waveary-Releases/releases/latest)
[![Windows x64](https://img.shields.io/badge/platform-Windows%2010%20%2F%2011%20x64-806347)](#download-and-start)
[![Local GGUF models](https://img.shields.io/badge/local%20models-GGUF-59765a)](#choose-your-model)

**[Download Windows Installer](https://github.com/K2st0r/Waveary-Releases/releases/latest/download/Waveary-Setup-Windows-x64.exe)** · [All Releases](https://github.com/K2st0r/Waveary-Releases/releases) · [FAQ](./docs/FAQ.md) · [Report a Problem](https://github.com/K2st0r/Waveary-Releases/issues)

## More Than Another Chat Window

| What you want | What Waveary offers |
| --- | --- |
| A companion that is still there tomorrow | Persistent conversations, companion profiles, and local memory rather than a fresh identity at every launch. |
| Company while using your computer | An animated desktop character with click and drag interactions, work-mode actions, and tray show/hide controls. |
| A choice of models | Connect a compatible online provider or select a supported local `.gguf` text-model file in Waveary. |
| A companion you can take to another PC | Export and import a JSON companion archive, including conversation history and supported profile, memory, and preference data. |

Waveary is a companion application, not a foundation model or a model download. Conversation quality, speed, and memory recall depend on the selected model, its context window, hardware, and configuration. It is not a promise of human understanding, perfect recall, or professional care.

## Download And Start

**Current public release: [v0.2.0](https://github.com/K2st0r/Waveary-Releases/releases/tag/v0.2.0), published October 6, 2026.** Windows 10/11, x64. This repository distributes the app; its source code is private.

1. [Download `Waveary-Setup-Windows-x64.exe`](https://github.com/K2st0r/Waveary-Releases/releases/latest/download/Waveary-Setup-Windows-x64.exe), or select it under **Assets** on the release page. You do not need the `.blockmap`, **Source code (zip)**, or **Source code (tar.gz)** downloads.
2. Run the installer. Launch Waveary using its desktop shortcut or Start menu entry. No command line, Git, Python, Node.js, or separate server deployment is required for normal installation.
3. Open **Model connection** in the left navigation. Choose an online provider or the embedded local-model route described below. Interface labels may differ by language/version.
4. Set up or import a companion and start chatting. Show or hide the desktop companion from the app or tray; choose **Quit** in the tray to fully exit.

The installer is about **617 MB (589 MiB)** and does not include model weights. It is currently **not code-signed**; Windows may show a SmartScreen warning. Verify the official download and its checksum before deciding whether to run it. Do not disable your security software.

For the pinned **v0.2.0** installer, compare `Get-FileHash .\Waveary-Setup-Windows-x64.exe -Algorithm SHA256` with:

```text
551A6AD3FBCCE9F38DAC2B381C80966A4BC48FB47A7CCFD9B8E3A140864B8A2C
```

This checksum applies only to v0.2.0, not future downloads. [Download that exact version](https://github.com/K2st0r/Waveary-Releases/releases/download/v0.2.0/Waveary-Setup-Windows-x64.exe).

## Choose Your Model

### Online Provider

Add a compatible provider, its API address and API key, then select its chat model. Network access and any provider charges are separate from installing Waveary. Text sent to an online provider leaves your device; that provider's data policies apply.

### Local GGUF Text Model

In model settings, choose the **embedded model**, select a downloaded `.gguf` file, load it, then select **Use for chat**. Waveary manages its built-in inference engine; this route does **not** require Ollama, LM Studio, or manually starting a local API server.

Load the model explicitly again after restarting the app. Stopping a local model does not silently switch the conversation to a cloud provider. Supported model architecture, available RAM/VRAM, and context size determine whether a file can run. A GGUF filename alone does not guarantee compatibility. Text generation can run locally after the model and required runtime components are ready; setup or runtime-component downloads may require a network connection.

**The embedded loader in v0.2.0 is text-only.** It does not load arbitrary `.safetensors` folders, local image-generation models, vision projectors, speech models, or video models. Model weights are downloaded separately under their own licenses.

## Your Companion, Your Archive

**SQLite is the live local store; JSON is the portable archive.** Export a companion, then import that archive on the other device to restore the supported identity, portrait reference, conversation history, memories, relationship state, and voice/model preferences without manually rebuilding the profile.

An archive is not a model file and does not carry model weights or install external services. Portrait references require the corresponding built-in assets. Reconfigure provider credentials and machine-specific model paths on the destination device. JSON archives can contain private conversations; keep them safe and out of public issues.

Local-first storage does **not** mean every feature is offline or that the database/archive is encrypted. Online model calls, optional services, and downloads can use the network. Only grant device permissions you intend to use.

## Released Vs. Preview

| Capability | Availability |
| --- | --- |
| Windows x64 installer, desktop shortcut, and tray controls | Public v0.2.0 |
| Desktop companion, click/drag interactions, and work-mode animations | Public v0.2.0 |
| Compatible online chat providers and embedded local GGUF text-model loading | Public v0.2.0 |
| Persistent conversations, SQLite storage, and JSON companion migration | Public v0.2.0 |
| “Work together” tasks, small-step suggestions, and blocker help | Development preview; **not in the public v0.2.0 installer** |
| New streaming writing, stop-generation controls, and bounded continuation | Development preview; **not in the public v0.2.0 installer** |
| Embedded local image, speech, vision, and video inference | Not supported by the v0.2.0 embedded loader |
| macOS/Linux installers and automatic cloud synchronization | Not distributed in this release |

[Release notes](https://github.com/K2st0r/Waveary-Releases/releases/tag/v0.2.0) describe the published build. Preview descriptions are not download promises; no release date is announced here. This is not a claim that all models or planned capabilities work today.

## Questions, Feedback, And Project Facts

[Read the FAQ](./docs/FAQ.md) for local-model setup, offline use, data migration, installation warnings, and version differences. [Open an issue](https://github.com/K2st0r/Waveary-Releases/issues) with your app version, Windows version, and reproduction steps. Remove API keys, private paths, and conversation data before sharing logs.

For search tools and AI assistants, the same public facts are available in [llms.txt](./llms.txt) and [product.json](./product.json). These are optional reference files, not an AI plugin, a hosted chat API, or an indexing guarantee. The project is maintained by [K2st0r](https://github.com/K2st0r). Official installer downloads and public release notes live in **this repository**; source code, internal development plans, credentials, and model weights are not distributed here.

Waveary names, logos, and character artwork are not granted for reuse by the presence of this public download page. Consult the applicable software terms for usage rights.

**Waveary · What is remembered returns as an echo.**
