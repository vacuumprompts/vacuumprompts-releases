# VacuumPrompts: keep secrets out of your AI prompts (Windows)

**VacuumPrompts** is a free Windows app that hides recognized API keys, passwords and personal data before your AI prompts leave your PC, and shows you what your AI tools really send.

**[Download the latest release](https://github.com/vacuumprompts/vacuumprompts-releases/releases/latest)** · [Website](https://vacuumprompts.com) · [Benchmark](https://vacuumprompts.com/benchmark/) · [Guides](https://vacuumprompts.com/guides/) · [Help](https://vacuumprompts.com/help/)

This repository holds the release builds, release notes and the public issue tracker. The app's source code is private.

## What it does

- **Protects secrets.** Recognized API keys, passwords, `.env` values and personal IDs are replaced with placeholders before the request goes out. Detection is not perfect, so check sensitive prompts yourself.
- **Shows what your AI tool sends.** The Requests screen breaks captured requests into parts (instructions, history, files, logs, your prompt), with tokens and estimated cost where available.
- **Keeps your history on your PC.** Search it, export it or delete it.
- **Fixes prompt spelling** automatically.
- **Can trim repeated text and filler.** This is not a proven way to lower your bill.

Works with **GitHub Copilot** and **Claude Code** (VS Code), **Codex** (desktop, CLI and VS Code) and **ChatGPT** (desktop and supported browsers), on **Windows 10 and 11 (x64)**.

## Benchmark

We have not shown a reliable cost saving in side-by-side tests, and trimming sometimes cost more. An earlier version of this page said "58% fewer" tokens for one Codex session. We withdrew that figure because our side-by-side tests did not support it. [See the results and their limits](https://vacuumprompts.com/benchmark/).

## Install

1. Open the [latest release](https://github.com/vacuumprompts/vacuumprompts-releases/releases/latest) and download `VacuumPrompts-Setup-win-x64.exe` under **Assets**.
2. Check the file against the SHA-256 checksum listed in the release notes.
3. Run the installer. The preview is unsigned, so Windows SmartScreen may show an unknown-publisher warning: choose **More info → Run anyway** once you have checked the checksum.
4. Open VacuumPrompts from the Start menu and follow Setup to connect your AI apps.

Installation video: https://youtu.be/IYk6TTZo6Nk

Follow [VacuumPrompts on LinkedIn](https://www.linkedin.com/company/vacuumprompts/) for privacy tips and new test results.

## Privacy

Prompts are cleaned on your PC. Only the cleaned request goes on to your AI provider. No account is needed. See the [privacy policy](https://vacuumprompts.com/privacy-policy/).

## Support

- Bugs and feature requests: [open an issue](https://github.com/vacuumprompts/vacuumprompts-releases/issues/new)
- Security problems: [report privately](https://github.com/vacuumprompts/vacuumprompts-releases/security/advisories/new)
- Anything sensitive: [contact form](https://vacuumprompts.com/help/#contact) or vacuumprompts@gmail.com

Please don't paste passwords, API keys or private code into public issues.
