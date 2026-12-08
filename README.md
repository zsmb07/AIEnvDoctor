<div align="center">

# AIEnvDoctor · AI 环境体检与代理配置管家

**专为 Windows AI 开发者打造的本地环境体检、代理智能同步与 AI 工具一键启动工具**

[![Release](https://img.shields.io/github/v/release/zsmb07/AIEnvDoctor?style=flat-square&color=2563eb)](https://github.com/zsmb07/AIEnvDoctor/releases)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-0078d4?style=flat-square)](https://github.com/zsmb07/AIEnvDoctor/releases)
[![Runtime](https://img.shields.io/badge/Built%20with-.NET%2010%20WPF%20(Self--Contained)-512bd4?style=flat-square)](#系统要求)
[![License: MIT](https://img.shields.io/badge/License-MIT-10b981?style=flat-square)](LICENSE)

[简体中文](README.md) · [English](README_EN.md) · [下载最新版](https://github.com/zsmb07/AIEnvDoctor/releases/latest) · [更新日志](CHANGELOG.md)

</div>

---

## 为什么需要 AIEnvDoctor？

在 Windows 上使用 **Antigravity（反重力）**、**OpenAI Codex**、**Claude Code**、**Gemini CLI**、**Cursor**、**Windsurf**、**T3 Code** 等主流 AI 编程工具时，最常见的痛点往往不是工具本身，而是繁琐的本地网络与开发环境问题：

- 代理软件开了，但终端里的 CLI 工具读不到 `HTTP_PROXY` / `HTTPS_PROXY` 环境变量；
- 开启代理后忘记设置 `NO_PROXY`，导致 **OAuth 登录回调**、**T3 Code 本地服务 (`127.0.0.1:3773`)** 或 **Antigravity 本地桥接** 被代理拦截；
- 切换 VPN 客户端或 TUN 模式后，旧的本地代理端口残留在环境变量里，造成所有工具突然断连；
- 不清楚究竟是 **Google OAuth**、**Gemini API**、**OpenAI API**、**Anthropic API** 还是 **GitHub** 哪一条网络链路不通；
- 缺少 **Git**、**Node.js / npm**、**Python / pip** 或 **Git 全局代理与当前代理不一致** 导致 MCP Server、CLI 插件无法正常工作。

**AIEnvDoctor** 将上述检测、配置、修复与启动流程整合进一个轻量的单文件桌面应用中——**无需安装 .NET 运行时，下载双击即可使用**。

---

## 核心功能

### 1. 智能代理与 VPN / TUN 识别与一键配置
- **自动扫描本地代理**：同时检测 Windows 系统代理（`ProxyEnable` / `ProxyServer`）、TUN 虚拟网卡（Mihomo、Clash、Wintun、sing-box、WireGuard、NekoBox、V2Ray、Hiddify、Karing 等）及主流客户端配置与混合端口（SKY VPN、Clash / Mihomo、Clash Verge Rev、FlClash、Xray、NekoRay 等）。
- **一键应用到用户环境变量**：自动写入 `HTTP_PROXY`、`HTTPS_PROXY` 及 `NO_PROXY`，并默认排除本地回环地址（`localhost,127.0.0.1,::1`），防止拦截本地 OAuth 回调与桥接端口。
- **一键清除残留代理**：切换至纯 TUN 模式时可一键清理旧的用户环境变量代理，避免失效端口残留。
- **开机自动同步代理**：可选启用 Windows 开机自启同步（`--auto-sync`），登录系统后自动探测并同步最新可用代理端口。

### 2. 国外 AI 服务与开发接口网络连通性探测
自动对比 **直连 / 代理** 两条路径，实时显示连通状态、响应延迟（ms）与 HTTP 状态码，精准定位网络问题：

| 探测目标 | 对应接口 / 域名 | 用途说明 |
| :--- | :--- | :--- |
| **Google OAuth** | `oauth2.googleapis.com` | Antigravity / Gemini CLI 登录与模型列表必需 |
| **Google Gemini API** | `generativelanguage.googleapis.com` | Gemini CLI / Google AI 模型接口 |
| **OpenAI API** | `api.openai.com` | Codex / T3 Code / Cursor 等 OpenAI 模型接口 |
| **Codex 桌面版接口** | `chatgpt.com/backend-api/codex/responses` | ChatGPT 登录的 OpenAI Codex 桌面端通路 |
| **Anthropic API** | `api.anthropic.com` | Claude Code / T3 Code / Cursor 等 Claude 模型接口 |
| **GitHub / Copilot** | `github.com` | GitHub Copilot / MCP / 插件下载 / Git 远程仓库 |

### 3. 主流 AI 桌面端 & CLI 工具体检与一键启动
自动扫描本机已安装的 AI IDE、桌面客户端和命令行工具，给出状态诊断（正常 / 警告 / 异常 / 未安装）与修复建议：

- **AI 桌面应用 / IDE**：
  - **Antigravity（反重力）**：支持带代理启动、直连启动/重启（绕过应用层代理，保留系统 TUN 路由）、安全重启，并内置快捷入口一键跳转「修改谷歌账号地区」。
  - **T3 Code / 联动 Antigravity**：支持通过桥接子进程继承启动时的网络设置。
  - **OpenAI Codex（桌面版）**：兼容 Microsoft Store / MSIX 封装版检测、激活启动与安全重启。
  - **Cursor** / **Windsurf** / **VS Code（GitHub Copilot）**：自动识别安装路径与桌面快捷方式，一键启动或切回已有窗口。
- **AI CLI 工具**：
  - **Claude Code CLI**（`@anthropic-ai/claude-code`）
  - **OpenAI Codex CLI**（`@openai/codex` 及 Codex 桌面版内置 `codex.exe`）
  - **Google Gemini CLI**（`@google/gemini-cli`）

### 4. 基础开发环境体检
一站式检查 AI 工具与 MCP Server 依赖的基础运行时：
- **Git**：检查安装状态、版本，并提示 `git config --global https.proxy` 与当前代理是否一致。
- **Node.js / npm**：检查版本（支持 MCP Server `npx` 及主流 Node CLI AI 工具）。
- **Python / pip**：检查 PATH 可用性（支持本地 AI 工具、`uv`/`pip` MCP 服务及脚本）。
- **.NET SDK**：检查版本，用于运行与编译 .NET 桌面工具及开发项目。

### 5. 命令行模式（CLI）支持
除了图形界面（GUI），`AIEnvDoctor` 还内置命令行参数，方便脚本化调用或自动维护：

```powershell
# 命令行模式执行一次环境与代理检测
.\AIEnvDoctor-1.3.0.exe --cli --check

# 命令行模式检测并尝试自动修复代理环境变量
.\AIEnvDoctor-1.3.0.exe --cli --fix

# 静默执行一次开机代理同步（与软件内「开机自动同步」开关对应）
.\AIEnvDoctor-1.3.0.exe --auto-sync
```

---

## 快速开始

### 1. 下载软件
前往本仓库的 [Releases 页面](https://github.com/zsmb07/AIEnvDoctor/releases/latest) 下载最新版单文件程序：

- 文件名：`AIEnvDoctor-1.3.0.exe`
- 体积：约 `61.9 MB`（已内置 .NET 10 Windows 桌面运行时，绿色免安装）
- `SHA-256` 校验值：
  ```text
  F035FF712583EF7075A0B5177A4A05F55328FA0E2F5F9EE0CB969997B0DE15E1
  ```

验证文件完整性（PowerShell）：
```powershell
Get-FileHash .\AIEnvDoctor-1.3.0.exe -Algorithm SHA256
```

### 2. 运行使用
1. 双击 `AIEnvDoctor-1.3.0.exe` 即可启动，软件会自动执行全量环境体检。
2. 如已开启 VPN / 代理客户端，可点击 **「自动识别 VPN/TUN」** 探测本地混合端口，再点击 **「一键应用到环境变量」** 自动写入 `HTTP_PROXY` / `HTTPS_PROXY` / `NO_PROXY`。
3. 查看各 AI 接口连通性结果，并可直接点击对应 AI 软件卡片上的 **「启动应用」** / **「直连启动」** / **「重启」** 快速打开工具。

---

## 系统要求

- **操作系统**：Windows 10 / Windows 11（64 位 `x64`）
- **运行依赖**：无（单文件自包含 `.NET 10.0` 运行时，双击即用）
- **运行权限**：普通用户权限（无需管理员权限）

---

## 常见问题（FAQ）

<details>
<summary><b>Q1：Windows SmartScreen 弹出「Windows 已保护你的电脑」提示怎么办？</b></summary>

由于本工具为个人开源发布的独立可执行文件，暂未购买商业 EV 代码签名证书，首次运行时 Windows Defender SmartScreen 可能会提示未知发布者。请确认文件是从本仓库 [GitHub Releases](https://github.com/zsmb07/AIEnvDoctor/releases) 下载且 `SHA-256` 校验一致后，点击 **「更多信息」→「仍要运行」** 即可。
</details>

<details>
<summary><b>Q2：我开了代理客户端的 TUN 模式，为什么系统代理显示未开启？</b></summary>

这是正常现象。TUN 模式通过虚拟网卡在系统路由层接管流量，不需要开启 Windows 系统代理（`ProxyEnable=0`）。AIEnvDoctor 会自动识别活动的 TUN 虚拟网卡，并在下方展示各 AI 接口的直连探测结果；如果部分应用仍需要本地代理端口，可在 VPN 客户端中开启「混合端口 / 本地 HTTP 端口」后点击「自动识别 VPN/TUN」。
</details>

<details>
<summary><b>Q3：应用写入环境变量后，已经打开的终端或 IDE 没生效？</b></summary>

Windows 环境变量更新仅对**之后新启动的进程**生效。请在保存当前工作后，重启对应的终端、IDE 或直接点击 AIEnvDoctor 界面中的「重启」按钮即可读取最新代理配置。
</details>

<details>
<summary><b>Q4：运行异常时日志保存在哪里？</b></summary>

日志保存在本地 `aienvdoctor.log`，遇到问题可在提交 [Issue](https://github.com/zsmb07/AIEnvDoctor/issues) 时附上脱敏后的日志内容。
</details>

---

## 开源许可与最高权限授权

本项目基于 **[MIT License](LICENSE)** 开源发布。

你可以**免费且无限制地**：
- 商业使用（Commercial use）
- 修改与二次开发（Modification）
- 分发与再发布（Distribution）
- 私人使用与闭源集成（Private use）

唯一的要求是在分发或衍生作品中保留原版权声明及 MIT 许可声明。详情请查阅 [LICENSE](LICENSE)。
