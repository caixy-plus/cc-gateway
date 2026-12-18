<div align="center">

<h1>cc-gateway</h1>

<p><strong>Remote-Control Local AI Coding Agents via Feishu/Lark, Telegram &amp; Embedded WebUI</strong></p>

<p>Run Claude Code, Codex, Cursor, Pi, OpenCode, Kimi, Gemini, and Qoder locally as isolated per-chat subprocesses and drive them seamlessly from mobile chat apps or the browser dashboard.</p>

<p>
  <a href="https://github.com/caixy-plus/cc-gateway/releases/latest"><img src="https://img.shields.io/github/v/release/caixy-plus/cc-gateway?style=flat-square&label=Release&color=blue" alt="Latest Release" /></a>
  <img src="https://img.shields.io/badge/Platforms-macOS%20%7C%20Linux%20%7C%20Windows-555555?style=flat-square" alt="Platforms" />
  <img src="https://img.shields.io/badge/Stack-Rust_%2B_Embedded_WebUI-DEA584?style=flat-square" alt="Rust + Embedded WebUI" />
  <a href="LICENSE"><img src="https://img.shields.io/github/license/caixy-plus/cc-gateway?style=flat-square&label=License" alt="MIT License" /></a>
</p>

<p>
  <strong>English</strong> ·
  <a href="README.zh-CN.md">简体中文</a>
</p>

<p>
  <a href="#highlights">Highlights</a> ·
  <a href="#download--install">Download</a> ·
  <a href="#quick-start">Quick Start</a> ·
  <a href="#safety--isolation">Safety &amp; Isolation</a> ·
  <a href="#for-developers">For Developers</a>
</p>

</div>

---

## Highlights

- **Multi-Provider Pluggable Agents** — Drive `claude`, `codex`, `cursor`, `pi`, `opencode`, `kimi`, `gemini`, and `qoder` through native protocols (`stream-json`, `ACP`, `JSON-RPC`) and switch per channel via `/agents`.
- **Multi-Platform IM & Embedded WebUI** — Connect **Feishu / Lark** and **Telegram** bots simultaneously alongside a built-in browser dashboard (`cc-gateway webui`) for live streaming chat, settings, and sessions.
- **Per-Chat Subprocess Isolation** — Every chat or channel runs its own dedicated agent subprocess and working directory so conversations never bleed across contexts.
- **Interactive Directory Picker (`/ll`)** — Browse and switch server directories straight from Feishu interactive cards, Telegram inline keyboards, or WebUI prompts.
- **Daemon Lifecycle & Self-Update** — Single-instance daemon bound locally with `init`, `start`, `stop`, `restart`, `status`, `log`, `enable`/`disable` (launchd/systemd), `update`, and `uninstall`.

---

## Download & Install

### One-Line Installers (Recommended)

- **macOS / Linux**:
  ```sh
  curl -fsSL https://raw.githubusercontent.com/caixy-plus/cc-gateway/main/install.sh | sh
  ```
- **Windows (PowerShell)**:
  ```powershell
  irm https://raw.githubusercontent.com/caixy-plus/cc-gateway/main/scripts/install-irm.ps1 | iex
  ```

> [!NOTE]
> The installers automatically run `cc-gateway init`, restart the daemon, and print setup documentation links. On Windows, use `scripts/install-irm.ps1` rather than `install.ps1` to avoid UTF-8 BOM output when piped to `iex`.

### Prebuilt Release Archives

| Platform | Target | Archive | Download |
| :--- | :--- | :--- | :--- |
| **macOS** (Apple Silicon) | `aarch64-apple-darwin` | `.tar.gz` | [Latest Release](https://github.com/caixy-plus/cc-gateway/releases/latest) |
| **macOS** (Intel) | `x86_64-apple-darwin` | `.tar.gz` | [Latest Release](https://github.com/caixy-plus/cc-gateway/releases/latest) |
| **Linux** (x86_64 / ARM64) | `unknown-linux-gnu` | `.tar.gz` | [Latest Release](https://github.com/caixy-plus/cc-gateway/releases/latest) |
| **Windows** (x64) | `x86_64-pc-windows-msvc` | `.zip` | [Latest Release](https://github.com/caixy-plus/cc-gateway/releases/latest) |

---

## Quick Start

1. **Initialize configuration**
   ```sh
   cc-gateway init
   ```
   Configure bot credentials (`platforms.feishu` or `platforms.telegram`) and set `default_dir` (e.g., `~/Workspace`) in `~/.cc-gateway/config.json` or via WebUI **Settings**. Legacy config layouts migrate automatically on load ([config.md](docs/config.md)).
2. **Start the daemon & open WebUI**
   ```sh
   cc-gateway start
   cc-gateway webui
   ```
3. **Start chatting** — Send `/agent` in WebUI or in a paired Feishu / Telegram chat; plain text forwards to the active agent until `/quit`.
4. **Stop when finished**
   ```sh
   cc-gateway stop
   ```

---

## Safety & Isolation

- **WebUI Pairing Approval** — Newly discovered IM chats can be held for explicit approval inside the WebUI before executing local commands (recommended).
- **Scoped Workspace Roots** — `default_dir` bounds initial remote browsing while `/cd` and `/ll` keep directory navigation explicit per chat session.
- **Token-Authenticated Dashboard** — WebUI access tokens can be inspected or rotated anytime via `cc-gateway webui-token [--refresh]`.

---

## For Developers

Read the full documentation suite ([docs/bots/README.md](docs/bots/README.md), [docs/config.md](docs/config.md), [docs/usage.md](docs/usage.md), [docs/release.md](docs/release.md), and [CLAUDE.md](CLAUDE.md)).

<details>
<summary><b>Architecture Overview</b></summary>

```mermaid
%%{init: {'theme': 'neutral'}}%%
flowchart LR
  Feishu["Feishu / Lark Bot"] <--> Daemon["cc-gateway Daemon"]
  Telegram["Telegram Bot"] <--> Daemon
  WebUI["Embedded WebUI"] <--> Daemon
  Daemon <-->|"stream-json / ACP / JSON-RPC"| CLIs["Local Agent CLIs (Claude, Codex, Cursor, Pi, OpenCode, Kimi, Gemini, Qoder)"]
```

- Protocol integration guides: [docs/adding-agent-provider.md](docs/adding-agent-provider.md) and [docs/adding-chat-platform.md](docs/adding-chat-platform.md).

</details>

<details>
<summary><b>CLI &amp; In-Chat Gateway Commands</b></summary>

#### Daemon CLI

| Command | Description |
| :--- | :--- |
| `cc-gateway` | Show CLI help |
| `cc-gateway init` | Interactive setup wizard (config + bot credentials) |
| `cc-gateway start` / `stop` / `restart` | Manage the gateway daemon |
| `cc-gateway status` | Show daemon status |
| `cc-gateway log [-f] [-n 100]` | View or follow daemon logs |
| `cc-gateway webui` | Open WebUI in the browser (auto-starts daemon) |
| `cc-gateway webui-token [--refresh]` | Show or regenerate WebUI access token |
| `cc-gateway enable` / `disable` | Toggle OS auto-start (`launchd` / `systemd` user unit) |
| `cc-gateway update [--check] [-f] [-y]` | Check or install the latest release |
| `cc-gateway uninstall [-y] [--keep-data]` | Remove binary and OS service entries |

#### In-Chat Commands (WebUI / Feishu / Telegram)

| Command | Description |
| :--- | :--- |
| `/help` | List available gateway commands |
| `/agent [provider] [args...]` / `/quit` | Start, restart, or stop an agent session |
| `/agents [provider]` | Set the default agent provider for this chat |
| `/agent-history [n]` | List recent sessions and resume by index |
| `/cd <path>` / `/cd_default` / `/pwd` | Manage or inspect current working directory |
| `/ll` / `/mkdir <name>` | Interactive directory picker & directory creation |
| `/show-thinking` / `/hide-thinking` | Toggle Thinking output visibility |
| `/stop` / `/clear` / `/status` / `/esc` | Control active generation and session state |

</details>

<details>
<summary><b>Build from Source</b></summary>

```sh
git clone https://github.com/caixy-plus/cc-gateway.git
cd cc-gateway
./install_local.sh    # macOS/Linux: builds WebUI + release binary to ~/.local/bin
# Windows: .\install_local.ps1
```

Or compile manually with `cargo build --release` (see [CLAUDE.md](CLAUDE.md) for WebUI embedding details).

</details>

---

## Community & License

- Feedback, bug reports, and ideas: [GitHub Issues](https://github.com/caixy-plus/cc-gateway/issues) · [Releases](https://github.com/caixy-plus/cc-gateway/releases)
- Pull requests are welcome! See [CLAUDE.md](CLAUDE.md) and [docs/doc-sync-checklist.md](docs/doc-sync-checklist.md) before submitting.

Licensed under the [MIT License](LICENSE).
