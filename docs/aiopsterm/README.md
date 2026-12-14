# aiopsterm

<div align="center">
<img src="./assets/logo.png" width="112" alt="aiopsterm Logo">
</div>

## English

**aiopsterm** is an Apache-2.0 open-source, local-first desktop operations terminal built for humans and AI across Windows, macOS (Apple notarized), and Linux. It integrates the **DeepSeek API** and **DeepSeek Harness** directly into SSH, corporate bastions, JumpServer, Kubernetes, and read-only SQL operations.

**DeepSeek Integration Highlights:**
- **Native DeepSeek Model Provider**: Configure your DeepSeek API Key in `Settings -> Models -> DeepSeek` to drive agentless remote-SSH troubleshooting (gathering read-only evidence over existing SSH/bastion channels and gating write commands behind tamper-locked human approval cards).
- **Strictly Read-Only Database AI**: Use DeepSeek for schema-aware `NL2SQL` and slow-query optimization across MySQL, PostgreSQL, Oracle, SQL Server, and SQLite with enforced read-only boundaries.
- **DeepSeek Harness Notification Hooks**: One-click installation of the official `@deepseek-ai/dsh-hooks-codex` bridge (`Settings -> AI Notifications -> DeepSeek Harness`) to track session, prompt, tool, and completion states inside aiopsterm's unified multi-agent inbox.
- **Controlled Two-Way MCP & Mobile IM Gateway**: Connect third-party MCP tools into embedded sessions, export scoped SSH and read-only database MCP servers, and supervise active terminals remotely from Feishu (Lark), Telegram, or Infoflow.

### Preview (English UI)

<div align="center">
    <img src="./assets/preview_en.png" width="88%" alt="aiopsterm English Workspace">
</div>

---

## 简体中文

**aiopsterm** 是一款基于 Apache-2.0 协议开源、本地优先的跨平台桌面 AI 运维终端（提供 Windows 代码签名、macOS Apple 公证与 Linux 安装包），原生深度集成 **DeepSeek 官方 API** 与 **DeepSeek Harness**，将主机 SSH / 跳板机 / JumpServer、双栏 SFTP、多编码 Agent 协同与受控 MCP 融为一体。

**DeepSeek 集成特性：**
- **原生内置 DeepSeek 模型服务商**：在 `设置 -> 模型 -> DeepSeek` 中填入 DeepSeek API Key，即可在远端服务器零安装 Agent 的前提下，绑定当前 SSH / 跳板机终端执行跨主机只读诊断，所有写操作均受防篡改命令预览审批卡保护。
- **多数据库强制只读 DB AI**：基于 DeepSeek 自动感知 MySQL、PostgreSQL、Oracle、SQL Server、SQLite 表结构，完成自然语言转 SQL（NL2SQL）与慢查询优化，底层锁死只读边界防止误改线上数据。
- **DeepSeek Harness 状态通知集成**：在 `设置 -> AI 通知 -> DeepSeek Harness` 支持一键挂载官方 `@deepseek-ai/dsh-hooks-codex` 桥接器，在多 Agent 收件箱集中追踪会话运行与完成通知。
- **双向受控 MCP 与移动 IM 远程控端**：支持按独立令牌与审批门禁将主机 SSH 与只读数据库导出为受控 MCP Server，并支持通过飞书、Telegram、如流远程查看与操控桌面终端。

### 界面预览（简体中文）

<div align="center">
    <img src="./assets/preview_zh.png" width="88%" alt="aiopsterm 中文工作区预览">
</div>

## Get it | 获取

- **GitHub (Apache-2.0)**: [https://github.com/TangGee/aiopsterm](https://github.com/TangGee/aiopsterm)
- **Official Website & Signed Releases**: [https://aiopsterm.com](https://aiopsterm.com) / [https://aiopsterm.com/zh-cn/](https://aiopsterm.com/zh-cn/)
