<div align="center">

# AIEnvDoctor

**All-in-One AI Environment Diagnostics, Proxy Sync & AI App Launcher for Windows**

[![Release](https://img.shields.io/github/v/release/zsmb07/AIEnvDoctor?style=flat-square&color=2563eb)](https://github.com/zsmb07/AIEnvDoctor/releases)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-0078d4?style=flat-square)](https://github.com/zsmb07/AIEnvDoctor/releases)
[![Runtime](https://img.shields.io/badge/Built%20with-.NET%2010%20WPF%20(Self--Contained)-512bd4?style=flat-square)](#system-requirements)
[![License: MIT](https://img.shields.io/badge/License-MIT-10b981?style=flat-square)](LICENSE)

[简体中文](README.md) · [English](README_EN.md) · [Download Latest](https://github.com/zsmb07/AIEnvDoctor/releases/latest) · [Changelog](CHANGELOG.md)

</div>

---

## Overview

**AIEnvDoctor** is a lightweight, self-contained Windows desktop utility designed for developers working with modern AI IDEs, desktop clients, and CLI coding agents (**Antigravity**, **OpenAI Codex**, **Claude Code**, **Gemini CLI**, **Cursor**, **Windsurf**, **T3 Code**, **VS Code / GitHub Copilot**).

It automatically detects your system proxy or VPN TUN interface, syncs `HTTP_PROXY` / `HTTPS_PROXY` / `NO_PROXY` user environment variables (protecting local OAuth callbacks and loopback bridges), tests direct & proxied connectivity to major AI APIs, checks core developer runtimes, and launches your AI tools with the right network settings.

---

## Key Features

- **Smart Proxy & VPN / TUN Detection**:
  - Detects Windows System Proxy, active TUN adapters (Mihomo, Clash, Wintun, sing-box, WireGuard, NekoBox, V2Ray, Hiddify, Karing), and common local proxy configs/ports (Clash, Clash Verge Rev, FlClash, SKY VPN, Xray, NekoRay, etc.).
  - One-click write to user environment variables (`HTTP_PROXY`, `HTTPS_PROXY`, `NO_PROXY` with `localhost,127.0.0.1,::1` loopback bypass).
  - One-click cleanup of stale proxy environment variables and optional startup auto-sync (`--auto-sync`).
- **AI Endpoint Connectivity Diagnostics**:
  - Tests both direct and proxy paths (latency in ms & HTTP status) for:
    - Google OAuth (`oauth2.googleapis.com`)
    - Google Gemini API (`generativelanguage.googleapis.com`)
    - OpenAI API (`api.openai.com`)
    - OpenAI Codex Desktop endpoint (`chatgpt.com/backend-api/codex/responses`)
    - Anthropic API (`api.anthropic.com`)
    - GitHub / Copilot (`github.com`)
- **AI App & CLI Health Check + Launcher**:
  - **Desktop Apps / IDEs**: Antigravity (including direct launch/restart & quick link to Google account country association form), T3 Code, OpenAI Codex Desktop (MSIX/Store), Cursor, Windsurf, VS Code.
  - **CLI Tools**: Claude Code CLI, OpenAI Codex CLI, Google Gemini CLI.
  - **Dev Runtimes**: Git (including global `https.proxy` mismatch warnings), Node.js / npm, Python / pip, .NET SDK.
- **CLI Support**:
  ```powershell
  .\AIEnvDoctor-1.3.0.exe --cli --check
  .\AIEnvDoctor-1.3.0.exe --cli --fix
  .\AIEnvDoctor-1.3.0.exe --auto-sync
  ```

---

## Download & Verification

Download `AIEnvDoctor-1.3.0.exe` from the [GitHub Releases](https://github.com/zsmb07/AIEnvDoctor/releases/latest) page.

- **SHA-256**:
  ```text
  F035FF712583EF7075A0B5177A4A05F55328FA0E2F5F9EE0CB969997B0DE15E1
  ```

---

## System Requirements

- Windows 10 / Windows 11 (64-bit `x64`)
- No prerequisites (self-contained `.NET 10.0` single-file executable, runs as standard user)

---

## License

Released under the **[MIT License](LICENSE)** — free for commercial use, modification, distribution, and private use.
