<div align="center">

<h1>cc-gateway</h1>

<p><strong>通过飞书/Lark、Telegram 与内置 WebUI 远程操控本地 AI 编程助手网关</strong></p>

<p>在本地以独立子进程按聊天隔离运行 Claude Code、Codex、Cursor、Pi、OpenCode、Kimi、Gemini 与 Qoder，随时从手机 IM 或浏览器面板远程下达任务。</p>

<p>
  <a href="https://github.com/caixy-plus/cc-gateway/releases/latest"><img src="https://img.shields.io/github/v/release/caixy-plus/cc-gateway?style=flat-square&label=Release&color=blue" alt="Latest Release" /></a>
  <img src="https://img.shields.io/badge/Platforms-macOS%20%7C%20Linux%20%7C%20Windows-555555?style=flat-square" alt="Platforms" />
  <img src="https://img.shields.io/badge/Stack-Rust_%2B_Embedded_WebUI-DEA584?style=flat-square" alt="Rust + Embedded WebUI" />
  <a href="LICENSE"><img src="https://img.shields.io/github/license/caixy-plus/cc-gateway?style=flat-square&label=License" alt="MIT License" /></a>
</p>

<p>
  <a href="README.md">English</a> ·
  <strong>简体中文</strong>
</p>

<p>
  <a href="#核心亮点">核心亮点</a> ·
  <a href="#下载与安装">下载与安装</a> ·
  <a href="#快速上手">快速上手</a> ·
  <a href="#安全与隔离">安全与隔离</a> ·
  <a href="#开发者参考">开发者参考</a>
</p>

</div>

---

## 核心亮点

- **多后端可插拔智能体** — 支持 `claude`、`codex`、`cursor`、`pi`、`opencode`、`kimi`、`gemini` 与 `qoder`，通过原生协议（`stream-json`、`ACP`、`JSON-RPC`）桥接，并支持用 `/agents` 按频道切换默认智能体。
- **多平台 IM 与内嵌 WebUI** — 可同时启用 **飞书 / Lark** 与 **Telegram** 官方机器人，并自带浏览器工作台（`cc-gateway webui`）管理会话、配对与流式输出。
- **按聊天严格隔离的子进程** — 每个聊天/频道拥有独立的智能体子进程与工作目录，并发对话互不串线。
- **交互式目录切换（`/ll`）** — 支持在飞书交互卡片、Telegram 内联键盘与 WebUI 中直接浏览并切换本机工作目录。
- **守护进程全生命周期管理** — 内置 `init`、`start`、`stop`、`restart`、`status`、`log`、`enable`/`disable`（launchd / systemd）、`update` 与 `uninstall`。

---

## 下载与安装

### 一键安装脚本（推荐）

- **macOS / Linux**：
  ```sh
  curl -fsSL https://raw.githubusercontent.com/caixy-plus/cc-gateway/main/install.sh | sh
  ```
- **Windows（PowerShell）**：
  ```powershell
  irm https://raw.githubusercontent.com/caixy-plus/cc-gateway/main/scripts/install-irm.ps1 | iex
  ```

> [!NOTE]
> 安装脚本会自动运行 `cc-gateway init`、重启守护进程并打印配置文档链接。Windows 下请使用 `scripts/install-irm.ps1` 而非 `install.ps1`，避免管道执行时因 UTF-8 BOM 出现首行乱码。

### 预编译发布包

| 平台 | 目标架构 | 安装包格式 | 下载入口 |
| :--- | :--- | :--- | :--- |
| **macOS**（Apple Silicon） | `aarch64-apple-darwin` | `.tar.gz` | [Latest Release](https://github.com/caixy-plus/cc-gateway/releases/latest) |
| **macOS**（Intel） | `x86_64-apple-darwin` | `.tar.gz` | [Latest Release](https://github.com/caixy-plus/cc-gateway/releases/latest) |
| **Linux**（x86_64 / ARM64） | `unknown-linux-gnu` | `.tar.gz` | [Latest Release](https://github.com/caixy-plus/cc-gateway/releases/latest) |
| **Windows**（x64） | `x86_64-pc-windows-msvc` | `.zip` | [Latest Release](https://github.com/caixy-plus/cc-gateway/releases/latest) |

---

## 快速上手

1. **初始化配置**
   ```sh
   cc-gateway init
   ```
   按需配置飞书（`platforms.feishu`）或 Telegram（`platforms.telegram`）凭据，并将 `default_dir` 设为工作区根目录（如 `~/Workspace`）；也可在启动后通过 WebUI **设置** 编辑（旧版配置会在首次加载时自动迁移，详见 [config.zh-CN.md](docs/config.zh-CN.md)）。
2. **启动守护进程并打开 WebUI**
   ```sh
   cc-gateway start
   cc-gateway webui
   ```
3. **开始远程对话** — 在 WebUI 或已放行的飞书 / Telegram 聊天中发送 `/agent` 启动会话，之后发送的普通文本将直通智能体，发送 `/quit` 结束会话。
4. **停止服务**
   ```sh
   cc-gateway stop
   ```

---

## 安全与隔离

- **新聊天配对审批** — 建议开启 WebUI 配对放行，未经过浏览器审批的新增 IM 会话无法调用本机命令。
- **工作区根目录约束** — 通过 `default_dir` 限制远程访问初始目录，目录切换需显式调用 `/cd` 或 `/ll`。
- **可轮换访问令牌** — 随时使用 `cc-gateway webui-token [--refresh]` 查看或重新生成 WebUI 访问令牌。

---

## 开发者参考

完整中文文档见 [机器人配置总览](docs/bots/README.zh-CN.md)、[配置说明](docs/config.zh-CN.md)、[使用指南](docs/usage.zh-CN.md)、[发版指南](docs/release.zh-CN.md) 与 [CLAUDE.md](CLAUDE.md)。

<details>
<summary><b>系统架构概览</b></summary>

```mermaid
%%{init: {'theme': 'neutral'}}%%
flowchart LR
  Feishu["飞书 / Lark 机器人"] <--> Daemon["cc-gateway 守护进程"]
  Telegram["Telegram 机器人"] <--> Daemon
  WebUI["内置 WebUI"] <--> Daemon
  Daemon <-->|"stream-json / ACP / JSON-RPC"| CLIs["本地智能体 CLI (Claude, Codex, Cursor, Pi, OpenCode, Kimi, Gemini, Qoder)"]
```

- 扩展接入文档：[docs/adding-agent-provider.md](docs/adding-agent-provider.md) 与 [docs/adding-chat-platform.md](docs/adding-chat-platform.md)。

</details>

<details>
<summary><b>CLI 与聊天内网关命令速查</b></summary>

#### 守护进程 CLI 命令

| 命令 | 说明 |
| :--- | :--- |
| `cc-gateway` | 显示帮助（同 `--help`） |
| `cc-gateway init` | 交互式配置向导（含可选机器人凭据） |
| `cc-gateway start` / `stop` / `restart` | 启动、停止或重启守护进程 |
| `cc-gateway status` | 查看守护进程状态 |
| `cc-gateway log [-f] [-n 100]` | 查看日志（`-f` 实时跟踪） |
| `cc-gateway webui` | 在浏览器中打开 WebUI（未运行时自动启动） |
| `cc-gateway webui-token [--refresh]` | 查看或刷新 WebUI 访问令牌 |
| `cc-gateway enable` / `disable` | 开关开机自启（`launchd` / `systemd` 用户服务） |
| `cc-gateway update [--check] [-f] [-y]` | 检查或升级到最新版本 |
| `cc-gateway uninstall [-y] [--keep-data]` | 卸载二进制与系统服务项 |

#### 聊天内网关命令（WebUI / 飞书 / Telegram）

| 命令 | 说明 |
| :--- | :--- |
| `/help` | 列出所有网关命令 |
| `/agent [provider] [参数...]` / `/quit` | 启动、重启或结束当前智能体会话 |
| `/agents [provider]` | 设置本频道默认智能体 |
| `/agent-history [n]` | 列出最近会话并按序号恢复 |
| `/cd <路径>` / `/cd_default` / `/pwd` | 切换、重置或查看当前工作目录 |
| `/ll` / `/mkdir <名称>` | 交互式选择目录 / 新建目录 |
| `/show-thinking` / `/hide-thinking` | 开关 Thinking 思考过程展示 |
| `/stop` / `/clear` / `/status` / `/esc` | 控制当前生成与会话状态 |

</details>

<details>
<summary><b>从源码本地构建</b></summary>

```sh
git clone https://github.com/caixy-plus/cc-gateway.git
cd cc-gateway
./install_local.sh    # macOS/Linux：构建 WebUI 并安装 Release 二进制到 ~/.local/bin
# Windows: .\install_local.ps1
```

或手动运行 `cargo build --release`（WebUI 静态资源嵌入规范见 [CLAUDE.md](CLAUDE.md)）。

</details>

---

## 社区与开源协议

- 问题反馈与功能建议：[GitHub Issues](https://github.com/caixy-plus/cc-gateway/issues) · [Releases](https://github.com/caixy-plus/cc-gateway/releases)
- 欢迎提交 Issue 与 Pull Request；提交前请参考 [CLAUDE.md](CLAUDE.md) 与 [docs/doc-sync-checklist.md](docs/doc-sync-checklist.md)。

基于 [MIT License](LICENSE) 开源。
