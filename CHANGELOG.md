# 更新日志 (Changelog)

本文件记录 **AIEnvDoctor（AI 环境体检与代理配置管家）** 的版本发布历史。

## [v1.3.0] - 2026-12-08

### 正式发布
- **单文件绿色版**：基于 `.NET 10.0` WPF 构建并自包含运行时，Windows x64 双击即用，无需额外环境依赖。
- **代理与 VPN / TUN 智能识别**：
  - 支持识别 Windows 系统代理、常见 TUN 虚拟网卡（Mihomo / Clash / Wintun / sing-box / WireGuard / NekoBox / V2Ray / Hiddify / Karing 等）及本地混合代理端口（SKY VPN、Clash Verge Rev、FlClash、Mihomo 等）。
  - 支持一键应用 `HTTP_PROXY` / `HTTPS_PROXY` / `NO_PROXY` 用户环境变量，自动排除 `localhost,127.0.0.1,::1` 防止拦截 OAuth 回调与本地桥接。
  - 支持一键清除残留代理环境变量及开机自动同步代理（`--auto-sync`）。
- **AI 接口全链路连通性探测**：
  - 支持直连与代理双路径探测 Google OAuth、Google Gemini API、OpenAI API、OpenAI Codex 桌面版接口、Anthropic API、GitHub / Copilot。
- **AI 软件体检与一键启动**：
  - 支持检测与启动 Antigravity（反重力，含直连启动/重启及修改谷歌账号地区入口）、T3 Code、OpenAI Codex 桌面版（MSIX）、Cursor、Windsurf、VS Code（GitHub Copilot）。
  - 支持检测 Claude Code CLI、OpenAI Codex CLI、Google Gemini CLI 及 Git / Node.js / Python / .NET SDK 基础开发环境。
- **CLI 命令行模式**：支持 `--cli`、`--check`、`--fix`、`--auto-sync`。

### 校验信息
- 文件：`AIEnvDoctor-1.3.0.exe`
- `SHA-256`：`F035FF712583EF7075A0B5177A4A05F55328FA0E2F5F9EE0CB969997B0DE15E1`
