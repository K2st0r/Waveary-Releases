# Waveary

<div align="center">

<img src="./assets/readme-hero-fan.png" alt="Waveary hero banner" width="100%" />

## What is remembered returns as an echo.

**Digital Life Companion Framework**

[简体中文](./README.zh-CN.md) | **English**

[Download](#download) | [Architecture](#companion-agent-architecture) | [Memory](#memory-model) | [Desktop](#desktop-app) | [Data](#local-data-and-migration)

</div>

Official download channel for Waveary desktop releases.

This repository contains release notes, installation guidance, and official installer assets only. Waveary source code and internal development materials are not published here.

## About Waveary

Waveary is a digital life companion framework built for continuity over time. It is not just a chatbot skin or a tool-calling agent. It gives compatible models a stable companion layer for:

- long-term memory
- relationship continuity
- life timeline awareness
- emotional state and reply shaping
- voice interaction
- permissioned local and browser actions
- portable companion archives

The core idea is simple: models and providers will change, but a companion should still remember, understand, speak, and grow with the person over time.

## Why Waveary Is Different

Most agent frameworks are built around tasks: call tools, follow workflows, hand off to other agents, and finish jobs.

Waveary is built around continuity:

- It treats memory as system state, not prompt decoration.
- It treats relationship as stateful behavior, not a visible roleplay level.
- It treats emotion as runtime context, not just warmer copywriting.
- It treats voice as part of the same companion identity, not a text-to-speech afterthought.
- It treats local action as permissioned power, not hidden automation.
- It treats migration as a first-class feature: SQLite for live state and JSON for portable companion archives.

## Companion Agent Architecture

Waveary is organized as a companion runtime above model providers.

```text
Waveary Desktop / Web Client
        |
Companion Runtime Shell
        |
Waveary Agent Core
        |
Memory / Relationship / Emotion / Timeline / Voice / Tools
        |
Provider Router
        |
LLM / STT / TTS / Vision / Image / Browser / Local Actions
        |
SQLite Local Store + JSON Archive + Optional Cloud Sync
```

### Runtime Layers

| Layer | Name | Responsibility |
| --- | --- | --- |
| L0 | Client Shell | Desktop, web, and future mobile surfaces |
| L1 | Conversation Runtime | One turn of chat, voice, action, and reply shaping |
| L2 | Identity Layer | Companion profile, user identity, and relationship identity |
| L3 | Memory Layer | Working memory, semantic memory, summaries, and archives |
| L4 | Emotion Layer | User emotion, companion emotion, and tone strategy |
| L5 | Relationship Layer | Trust, familiarity, boundaries, and long-term bond state |
| L6 | Timeline Layer | Life events, milestones, dates, and temporal recall |
| L7 | Action Layer | Browser actions, desktop actions, reminders, and channels |
| L8 | Voice Layer | STT, TTS, live voice sessions, interruption handling |
| L9 | Provider Layer | Multi-provider LLM, voice, vision, image, and video routing |
| L10 | Safety / Permission | Access modes, confirmation, revocation, and audit logs |
| L11 | Observability | Debug traces, runtime signals, tests, and behavior evaluation |

### Turn Flow

Every meaningful turn moves through a structured pipeline:

```text
user input
  -> input parsing
  -> emotion reading
  -> intent reading
  -> relationship lookup
  -> memory recall
  -> time / environment context
  -> permission check
  -> tool decision
  -> reply strategy
  -> natural response generation
  -> voice expression planning
  -> memory / emotion / relationship / timeline update
  -> persistence
```

The goal is to avoid raw model replies. Waveary decides what kind of moment this is before asking a model to speak.

## Memory Model

Waveary's long-term direction uses five memory layers:

| Layer | Name | Purpose |
| --- | --- | --- |
| M1 | Working Memory | Recent messages and active context |
| M2 | Episodic Memory | What happened in a specific conversation |
| M3 | Semantic Memory | Facts, preferences, habits, and recurring patterns |
| M4 | Concept Memory | "Who is this user?" and "What is this relationship?" |
| M5 | Companion Archive | Name, profile, portrait, voice, relationship style, and migration data |

The live local store uses SQLite. Portable migration uses JSON. A companion archive can carry profile, portrait, voice and model preferences, conversation history, memories, identity summaries, relationship and emotion state, timeline events, and archive schema version.

## What You Can Use Today

- browser-based chat UI and Electron desktop shell
- provider setup and model discovery
- persistent local chat sessions and companion profiles
- memory, relationship, timeline, and emotion runtime signals
- dedicated voice routing foundation
- browser and local action permission foundations
- SQLite live state with JSON archive migration

## Download

Open [Releases](../../releases/latest) and download `Waveary-Setup-Windows-x64.exe` under Assets.

## Windows Installation

1. Download the Windows x64 installer from the latest release.
2. Run `Waveary-Setup-Windows-x64.exe`.
3. Choose an installation location, then launch Waveary from the desktop or Start menu.
4. Connect a compatible model provider in the app before starting a conversation.

## Desktop App

Waveary is packaged as a native Windows desktop application. The installer creates a desktop shortcut and Start menu entry. After installation, connect a compatible model provider once inside the app, then begin a conversation.

## Local Data And Migration

Waveary's local-first direction uses SQLite for live runtime state and JSON for import, export, backup, and companion migration. A portable archive is designed to carry the companion identity and relationship context with it, rather than only a flat chat transcript.

## Requirements

- Windows 10 or Windows 11, 64-bit
- Network access for the model provider you choose
- A provider API key when using a hosted model

## Verification

Each release lists a SHA-256 checksum for its installer. Compare it with the file you downloaded before installing when you need an integrity check.

## Important Notes

- Download installers only from this official repository's Releases page.
- The Windows installer is currently not code-signed, so Windows may show a SmartScreen warning.
- Releases are desktop packages, not source distributions.
- This repository is the official public distribution surface. It includes the product presentation, release notes, and installers, but not source code or internal implementation documents.

## Feedback

Use [Issues](../../issues) for installation problems and release feedback.

Waveary: What is remembered returns as an echo.
