# Waveary FAQ

**English** | [简体中文](./FAQ.zh-CN.md) · [Back to Waveary](../README.md)

Reviewed October 28, 2026. Published-build answers refer to **v0.2.0**, released October 6, 2026. See [official release notes](https://github.com/K2st0r/Waveary-Releases/releases/tag/v0.2.0) for that build.

## What Is Waveary?

Waveary (回响之境) is a Windows AI companion combining ongoing conversation, an interactive desktop pet, and local memory. It is a desktop application around compatible models, not a foundation model, a model-weight download, or a hosted chatbot service.

## Where Can I Download Waveary?

Use the [official Windows installer](https://github.com/K2st0r/Waveary-Releases/releases/latest/download/Waveary-Setup-Windows-x64.exe) or [all releases](https://github.com/K2st0r/Waveary-Releases/releases). Install `Waveary-Setup-Windows-x64.exe` and launch its desktop shortcut. GitHub's automatically generated source archives are not installers and do not contain the private application source. The `.blockmap` is not a second installer.

## Do I Need To Deploy A Server Or Install A Developer Toolchain?

No, not for the standard Windows installer. Normal installation does not require Git, Node.js, Python, Docker, or command-line deployment. Connect a model inside the app. Cloud providers require network access and credentials; local models need a separate compatible model file and enough resources.

## Can I Use A Local Model Without Ollama Or A Local API Address?

Yes. v0.2.0 has an embedded GGUF text-model loader. In model settings, choose the embedded route, select the `.gguf` file, load it, and use it for chat. Waveary owns the engine lifecycle, so you do not need Ollama, LM Studio, or a manually launched model server. Reload the model explicitly after restarting the app. Stopping it does not silently switch to cloud inference.

## Can I Load Qwen Or Any Model I Download?

Only a supported GGUF **text** model can use this embedded route. Check model architecture, context limits, RAM/VRAM, and the model's license. Not every GGUF is compatible. A Qwen text model in a supported GGUF architecture is a different capability from Qwen image-generation weights. The v0.2.0 loader does not support arbitrary safetensors, local image, vision, speech, or video models. The installer contains no model weights.

## Is Waveary Fully Offline And Private?

Local text inference can run on your computer after the model and required runtime components are ready. Initial setup, downloads, online model calls, and optional services may need the network. Selecting a cloud provider sends the relevant input to that provider. SQLite conversation storage is local, but local storage and JSON export are not promises of encryption, anonymity, or zero network activity.

## Will A Smaller Model Answer Like A Larger One?

Not necessarily. Reply quality, instruction following, speed, context capacity, and repetition depend on the model and hardware. Waveary's memory and companion interface do not turn every small model into a high-capability one. Neither unlimited recall nor coherent novel-length output is guaranteed.

## How Do Memory And Switching Computers Work?

SQLite stores live local state; JSON carries an exported companion archive. Import the archive on the other device to restore its supported profile, portrait reference, conversation history, memory, relationship state, and voice/model preferences. You do not need to recreate that profile manually. Keep corresponding built-in character assets available, and configure provider credentials and local model paths for the new machine. The archive is not a model file or a guarantee of cross-version compatibility. Back up important data before upgrading or migrating.

## Does It Include The New Task And Writing Features?

Not in the public v0.2.0 installer. “Work together” tasks, small-step suggestions, blocker help, and the newer streaming/stop/continuation writing workflow are development previews. A video or preview description may show a newer build than the download. The [release availability table](../README.md#released-vs-preview) distinguishes them; no release date is promised here.

## How Can I Hide Or Exit The Desktop Companion?

Use the companion controls in the app or tray to show/hide it. Hiding the figure is not the same as quitting the application; choose **Quit** from the tray to fully exit. The v0.2.0 companion includes click/drag interaction and work-mode animation.

## What Does A SmartScreen Warning Mean?

The installer is currently not code-signed. A warning alone neither proves the app is malicious nor establishes that it is safe. Confirm the official repository, version, and SHA-256 before deciding to install; do not disable security software. The [installation section](../README.md#download-and-start) lists the pinned v0.2.0 checksum.

## Is Waveary Open Source? Does A Public Page License Its Brand?

The application source is private. This public repository contains product documentation, release notes, and installer downloads. Its existence does not grant software redistribution, commercial use, or reuse of Waveary's name, logo, and character artwork; consult applicable terms. Model licenses and provider charges are separate. This page does not promise that all features or provider usage are free.

## Where Should I Report A Problem?

Open an [official issue](https://github.com/K2st0r/Waveary-Releases/issues) with your Waveary version, Windows version, model type, and reproduction steps. Redact credentials and private data. Never attach a private companion archive or model weights to a public issue.

## Are There Official macOS Or Linux Installers?

The current packaged release is Windows 10/11 x64 only. This repository does not distribute macOS/Linux installers or promise automatic cloud synchronization in v0.2.0.

## Where Are The Machine-Readable Project Facts?

[llms.txt](../llms.txt) is a compact public-document index; [product.json](../product.json) records versioned facts, official URLs, and capability availability. They do not expose an app API or private source. Tools may choose to read them, but they do not guarantee search indexing, model training inclusion, or recommendations.
