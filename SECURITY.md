# 安全策略 (Security Policy)

## 支持的版本

| 版本 | 支持状态 |
| :--- | :--- |
| `1.3.x` | :white_check_mark: 当前维护 |
| `< 1.3.0` | :x: 不再维护 |

## 安全与隐私说明

- **纯本地运行**：AIEnvDoctor 仅在本地检测系统代理、环境变量、已安装 AI 工具及目标 API 端点的网络连通性，不收集、不上传任何用户隐私数据、API Key 或账号凭证。
- **权限说明**：应用以普通用户权限（`asInvoker`）运行，仅修改当前用户的 Windows 环境变量（`HTTP_PROXY` / `HTTPS_PROXY` / `NO_PROXY`）和可选的当前用户开机自启注册表项（`HKCU\Software\Microsoft\Windows\CurrentVersion\Run`）。
- **校验文件完整性**：建议从本仓库 [GitHub Releases](https://github.com/zsmb07/AIEnvDoctor/releases) 官方页面下载安装包，并核对发布页提供的 `SHA-256` 校验值。

## 报告安全漏洞

如发现潜在安全问题，请通过 GitHub Issues 或联系维护者邮箱 `1350604561@qq.com` 进行反馈。
