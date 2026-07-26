# Waveary Downloads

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

## Why It Feels Different

Waveary treats memory as system state, relationship as stateful behavior, emotion as runtime context, and voice as part of the same companion identity. Local actions remain visible and permissioned. SQLite supports live local state, while JSON supports portable companion archives.

## Download

Open [Releases](../../releases/latest) and download `Waveary-Setup-Windows-x64.exe` under Assets.

## Windows Installation

1. Download the Windows x64 installer from the latest release.
2. Run `Waveary-Setup-Windows-x64.exe`.
3. Choose an installation location, then launch Waveary from the desktop or Start menu.
4. Connect a compatible model provider in the app before starting a conversation.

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

## Feedback

Use [Issues](../../issues) for installation problems and release feedback.

Waveary: What is remembered returns as an echo.
