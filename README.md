# VacuumPrompts: AI token reducer for GitHub Copilot, Codex and ChatGPT (Windows)

**VacuumPrompts** is a free Windows app that trims wasted tokens from the requests your AI coding tools send, and redacts API keys and passwords before they leave your PC.

**[Download the latest release](https://github.com/vacuumprompts/vacuumprompts-releases/releases/latest)** · [Website](https://vacuumprompts.com) · [Benchmark](https://vacuumprompts.com/benchmark/) · [Guides](https://vacuumprompts.com/guides/) · [Help](https://vacuumprompts.com/help/)

This repository holds the release builds, release notes and the public issue tracker. The app's source code is private.

## What it does

- **Cuts wasted tokens.** AI coding agents re-send instructions, chat history, files and tool output on every turn. VacuumPrompts removes repeats and bulky noise from each request on your PC, without changing your question or your code.
- **Shows what your AI tool sends.** The Requests screen breaks every request into parts (instructions, history, files, logs, your prompt) with tokens and estimated cost.
- **Protects secrets.** Recognized API keys, passwords, `.env` values and personal IDs are redacted before the request goes out.
- **Fixes prompt spelling** automatically.

Works with **GitHub Copilot** (VS Code), **Codex** (desktop, CLI and VS Code) and **ChatGPT** (desktop and supported browsers), on **Windows 10 and 11 (x64)**.

## Benchmark

In one real Codex desktop session (48 model calls), VacuumPrompts sent 1,390,069 input tokens instead of 3,285,613: **58% fewer**. Most of the saving came from re-sent conversation and tool results. This is one self-measured session, not a promise for every session. [Read the full benchmark](https://vacuumprompts.com/benchmark/).

## Install

1. Open the [latest release](https://github.com/vacuumprompts/vacuumprompts-releases/releases/latest) and download `VacuumPrompts-Setup-win-x64.exe` under **Assets**.
2. Check the file against the SHA-256 checksum listed in the release notes.
3. Run the installer. The preview is unsigned, so Windows SmartScreen may show an unknown-publisher warning: choose **More info → Run anyway** once you have checked the checksum.
4. Open VacuumPrompts from the Start menu and follow Setup to connect your AI apps.

Installation video: https://youtu.be/IYk6TTZo6Nk

Follow [VacuumPrompts on LinkedIn](https://www.linkedin.com/company/vacuumprompts/) for token-saving tips and new measurements.

## Privacy

Prompts are cleaned on your PC. Only the cleaned request goes on to your AI provider. No account is needed. See the [privacy policy](https://vacuumprompts.com/privacy-policy/).

## Support

- Bugs and feature requests: [open an issue](https://github.com/vacuumprompts/vacuumprompts-releases/issues/new)
- Security problems: [report privately](https://github.com/vacuumprompts/vacuumprompts-releases/security/advisories/new)
- Anything sensitive: [contact form](https://vacuumprompts.com/help/#contact) or vacuumprompts@gmail.com

Please don't paste passwords, API keys or private code into public issues.
