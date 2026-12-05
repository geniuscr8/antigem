<div align="center">

<img src="docs/readme/icon.svg" alt="AntiGem app icon" width="112">

# AntiGem

*A gem that defies gravity. A full coding environment, light enough to carry in your pocket.*

**An AI coding workspace for Android — Antigravity, Claude Code, OpenCode, and Codex agents, a real Linux terminal, a code editor, and a browser the agent can control, all in one app.**

[![Kotlin](https://img.shields.io/badge/Kotlin-Jetpack%20Compose-7F52FF?style=flat-square&logo=kotlin&logoColor=white)](https://developer.android.com/jetpack/compose)
[![Go](https://img.shields.io/badge/Bridge-Go-00ADD8?style=flat-square&logo=go&logoColor=white)](https://go.dev)
[![License](https://img.shields.io/badge/License-GPLv3-blue?style=flat-square)](LICENSE)
[![Releases](https://img.shields.io/github/v/release/antigem/antigem?style=flat-square&label=Download)](https://github.com/antigem/antigem/releases)

[Download](https://github.com/antigem/antigem/releases) · [Website](https://antigem.github.io/) · [Docs & Guides](https://antigem.github.io/docs/) · [VS Code Extension](https://github.com/antigem/antigem_vscode_extension) · [Plugin SDK](extension_docs/README.md) · [User Guide](user_docs/README.md) · [Discord](https://discord.gg/pJvvTDTc6G) · [WhatsApp](https://chat.whatsapp.com/IGQX8q9zSVV0RarG70sclV?s=cl&p=a&mlu=4&ilr=4)

<br>

[![Join the AntiGem Discord](https://img.shields.io/badge/Join%20the%20AntiGem%20Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/pJvvTDTc6G)

**Get help, share what you build, request features, and hear about new releases first.**

<br>

<img src="docs/readme/hero.webp" alt="AntiGem on a phone: code editor, live browser preview, Claude Code chat, Linux terminal and model picker" width="100%">

</div>

> [!IMPORTANT]
> **AntiGem v2.0+ uses its own package name: `ai.antigem`**
> Earlier versions (`≤ v1.2.1`) used `com.termux` so Termux packages could run at native speed. From **v2.0.0** onward, AntiGem ships as `ai.antigem`—rewriting `com.termux` to `ai.antigem` byte-for-byte inside packages as they install—so you can install it side-by-side with the official Termux app with zero proot overhead.
> - **Upgrading from v1.x?** See [Migrating from `com.termux` to `ai.antigem`](#migrating-from-comtermux-to-aiantigem) below.
> - **Found a package or X11 quirk?** Please [open an issue](https://github.com/antigem/antigem/issues).

---

## Contents

- [See It in Action](#see-it-in-action)
- [Screenshots](#screenshots)
- [What Is AntiGem?](#what-is-antigem)
- [Features](#features)
  - [Agents & Chat](#agents--chat)
  - [Bring Your Own Models](#bring-your-own-models)
  - [Supported Coding Agents](#supported-coding-agents)
  - [Jarvis Voice Assistant](#jarvis-voice-assistant)
  - [Built-in MCP Servers & Custom Plugins](#built-in-mcp-servers--custom-plugins)
  - [Terminal, Code Editor, Git & Browser](#terminal-code-editor-git--browser)
  - [On-Device Models, Network Interceptor & Android Builds](#on-device-models-network-interceptor--android-builds)
  - [Ubuntu Chroot (Rooted Phones)](#ubuntu-chroot-rooted-phones)
  - [Connect to PC (VS Code Companion)](#connect-to-pc-with-antigem-for-vs-code)
  - [Themes, Notes, Languages & Backups](#themes-notes-languages--backups)
- [Download & Termux Compatibility](#download--termux-compatibility)
- [Architecture](#architecture)
- [Server Mode (Run on a VPS)](#server-mode-run-it-on-a-vps)
- [Building from Source](#building-from-source)
- [Project Structure](#project-structure)
- [Related & Similar Projects](#related-projects)
- [Contributing, Analytics & License](#contributing)

---

## See It in Action

<div align="center">

A full tour on a real phone: launch, chats, settings, and themes—then Claude Code builds an animated solar system from one prompt and runs it in the app's own terminal and browser. *(Real recording, sped up.)*

<video src="https://github.com/user-attachments/assets/821731b9-9713-4988-b358-09dc62aef006" width="360" controls autoplay loop muted playsinline></video>

</div>

---

## Screenshots

<table>
  <tr>
    <td colspan="4" align="center"><b>🤖 Agents that actually code</b></td>
  </tr>
  <tr>
    <td align="center" width="25%"><img src="docs/readme/screens/agent_picker.webp" alt="Pick Antigravity, Claude Code, OpenCode or Codex" width="200"><br><sub>Four agents, one app</sub></td>
    <td align="center" width="25%"><img src="docs/readme/screens/chat_agent_working.webp" alt="Claude Code working: thinking, to-do list and file edits" width="200"><br><sub>Thinking, to-dos & live edits</sub></td>
    <td align="center" width="25%"><img src="docs/readme/screens/chat_agent_summary.webp" alt="Claude Code summary with token stats" width="200"><br><sub>Tool cards & token stats</sub></td>
    <td align="center" width="25%"><img src="docs/readme/screens/model_picker_usage.webp" alt="Model picker with 5-hour and weekly plan usage" width="200"><br><sub>Models & plan usage</sub></td>
  </tr>
  <tr>
    <td colspan="4" align="center"><b>🛠️ Build, run, and preview on the phone</b></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/readme/screens/code_editor.webp" alt="Code editor with tabs and syntax highlighting" width="200"><br><sub>Code editor</sub></td>
    <td align="center"><img src="docs/readme/screens/terminal_fastfetch.webp" alt="Linux terminal running fastfetch and a web server" width="200"><br><sub>Real Linux terminal</sub></td>
    <td align="center"><img src="docs/readme/screens/browser_live_preview.webp" alt="Built-in browser previewing the app the agent built" width="200"><br><sub>Live preview in browser</sub></td>
    <td align="center"><img src="docs/readme/screens/solar_system.webp" alt="Animated solar system the agent built from one prompt" width="200"><br><sub>Built from one prompt</sub></td>
  </tr>
  <tr>
    <td colspan="4" align="center"><b>⚙️ Make it yours</b></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/readme/screens/themes_light.webp" alt="Theme gallery with light and dark themes" width="200"><br><sub>Light & dark themes</sub></td>
    <td align="center"><img src="docs/readme/screens/settings.webp" alt="Settings" width="200"><br><sub>Settings</sub></td>
    <td align="center"><img src="docs/readme/screens/mcp_presets.webp" alt="One-tap MCP server presets" width="200"><br><sub>One-tap MCP servers</sub></td>
    <td align="center"><img src="docs/readme/screens/jarvis_settings.webp" alt="Jarvis voice assistant settings" width="200"><br><sub>Jarvis voice assistant</sub></td>
  </tr>
</table>

---

## What Is AntiGem?

AntiGem brings full-featured AI coding agents to Android inside a native Jetpack Compose workspace:

- **Antigravity (`agy`)**: Google's official `agy` CLI running inside the app's Linux environment.
- **Claude Code**: Anthropic's official `claude` CLI over its `stream-json` protocol (one CLI process per chat).
- **OpenCode**: The open-source coding agent supporting 200+ providers, local models, and free models.
- **Codex**: OpenAI's official `codex` CLI over its `app-server` protocol (the same protocol used by the Codex VS Code extension).
- *(Beta)* **DeepSeek Harness (`dsh`)**: DeepSeek's coding agent with 24 built-in providers and custom OpenAI/Anthropic/Gemini-compatible endpoints.

Instead of scraping terminal text, AntiGem reads each agent's structured output directly—giving you live streaming replies, collapsible thinking blocks, colored diffs with line numbers, tool approvals, multiple-choice prompts, subagent progress, and cost/token breakdowns as native chat UI.

You can enable or disable any agent on first launch or anytime in **Settings → Agents**.

---

## Features

### Agents & Chat
- **Rich structured chat**: Live streaming replies, collapsible thinking, tool cards with exit codes and inline images/diffs, subagent links, and an artifacts drawer.
- **Interactive controls**: Answer tool approvals, plan approvals, and agent multiple-choice questions directly in chat.
- **On-the-fly switching**: Change model, effort, thinking level, and permission mode mid-chat.
- **Chat management**: Edit or regenerate messages, fork, rename, share, export, back up, and delete chats; jump between your prompts via the **Prompts** chip.
- **Attachments & media**: Attach images/files, paste images from your keyboard clipboard, dictate with voice, or play back audio.
- **Markdown & previews**: Syntax-highlighted code blocks (with one-tap preview toggle), interactive HTML/JS blocks, and Mermaid diagrams.
- **Slash commands & Global context**: Built-in and custom slash commands, plus standing instructions applied across every agent and chat.
- **Floating chat bubble**: Use AntiGem over other apps.

### Bring Your Own Models
You are not locked into a single provider.

- **OpenCode (200+ providers)**:
  - Quick sign-in for ChatGPT / OpenAI, GitHub Copilot, Claude subscriptions, SuperGrok / xAI, OpenCode Zen & Go, OpenRouter, and the Anthropic API—plus hundreds more via API key or browser/device-code login.
  - Connect **any OpenAI-compatible or Anthropic-compatible endpoint** (Ollama, LM Studio, vLLM, LiteLLM, or a private gateway).
  - Use OpenCode's free models with no account required.
  - Toggle individual providers and models on or off in the picker.
- **Claude Code (Anthropic-compatible providers)**:
  - One-tap presets for **OpenRouter, Kimi (Moonshot), DeepSeek, and Z.ai (GLM)**, plus any custom Anthropic-compatible base URL and key.
  - Test connections and fetch provider model lists (including OpenRouter free tool-calling models) right alongside Claude's own models.
- **Antigravity** uses your Google account; **Codex** uses your ChatGPT account (or custom relays).

### Supported Coding Agents
- **Claude Code**: Install/update `claude` CLI in **Settings → Claude Code**; track prompt-cache timers, context window usage, 5-hour/weekly plan limits, and per-reply costs; manage permission rules, command sandbox, MCP servers, plugins, `CLAUDE.md`, and memory.
- **Antigravity**: Model picker with live quota, Google sign-in, security presets, per-project rules, MCPs, skills, **Cloud agents** (Remote Agents), and WebSocket/gRPC connection support.
- **OpenCode**: Manage server, providers, custom endpoints, MCP servers, and approvals in **Settings → OpenCode**.
- **Codex**: Install/update `codex` CLI in **Settings → Codex → Server & install**; view plan limits and reset times; use Plan mode, `/review`, `/compact`, `/fork`, and queued follow-ups.

### Jarvis Voice Assistant
Control the entire app hands-free by voice across any agent. *(Off by default; enable in **Settings → Jarvis**. Full guide: [docs/jarvis.md](docs/jarvis.md).)*
- Open projects and files, switch screens/models/themes, search code, read chats, check usage, and set timers.
- **Background tasks**: Hand off multi-step work (*"fix the failing tests and tell me when it's done"*); Jarvis notifies you when it finishes, needs approval, or asks a question.
- **Voice approvals & wake options**: Configurable approval policies, custom send/cancel phrases, wake orb, Quick Settings tile, headset button, or hands-free wake phrase (even with the screen off), plus custom avatars.

### Built-in MCP Servers & Custom Plugins
Every built-in MCP server is a one-tap preset in **Settings → MCP Servers**, available to every agent:

| MCP | What the agent can do |
| :--- | :--- |
| **Browser** | Open/switch/close tabs, click & type, run JS, inspect DOM & console logs, take screenshots, upload/download files, control media. |
| **Terminal** | Create sessions, run commands, read output, kill processes, and customize terminal theme/font. |
| **Android** | Read UI trees, tap, swipe, scroll, type, press keys, take screenshots, launch/list apps, open intents, and run `adb shell` (with ADB). *(Beta: supports **Virtual Screen** on Android 11+ so agents can automate apps on a hidden second display.)* |
| **Notes & To-dos** | List, read, create, edit, and delete your notes and to-do items. |
| **Custom Plugin** | Expose tools from any installed AntiGem plugin. |
| **Plugin Developer** | Create, install, test, and debug AntiGem plugins directly from chat. |
| **Jarvis** | Control the app for Jarvis voice mode (tasks, chats, models, settings, IDE, approvals). |
| **Theme** | List, switch, create, edit, import, and export color themes and wallpapers. |
| **Stitch** | Google Stitch UI design (with your own API key). |
| **REA** | Reverse engineering: unpack/decompile APKs and analyze Flutter, React Native, and native libraries via [REA](https://github.com/morluto/rea) (**Settings → REA**). |

**Custom AntiGem Plugins**: Small packages (`manifest.json` + JS worker + optional Markdown skills) running in an extension host that implements a large subset of the Chrome Extension API (`tabs`, `scripting`, `storage`, `debugger`, etc.). Install from ZIP or GitHub repos, and reload without restarting the app. See [extension_docs/](extension_docs/README.md).

### Terminal, Code Editor, Git & Browser
- **Real Linux terminal**: Termux-based environment with `apt`/`pkg`, bash, Python, Node.js, Git, Go, multi-session support, quick keys, background service, and **ADB Connect** (Wireless debugging pairing and auto-reconnect).
- **Code editor & Git**: Syntax highlighting for Python, Go, Kotlin, Java, JS/TS, Rust, C/C++, HTML/CSS, JSON, YAML, Markdown, and more; tabs, pinch-zoom persistence, find/replace, terminal sheet, Git source control (clone, status, diffs, commit, pull, push), and GitHub CLI integration (**Settings → GitHub**).
- **In-app browser**: Preview local dev servers and test web apps with desktop/mobile modes, persistent sign-in identity, and built-in Eruda DevTools.

### On-Device Models, Network Interceptor & Android Builds
- **On-device offline models**: Run local models on your phone's GPU (Termux mode) via **Settings → On-device**, including vision-capable models for attached images.
- **Network Interceptor**: Inspect HTTP/HTTPS traffic from apps on your phone, edit and replay requests, generate privacy reports, and let AI agents inspect traffic via VPN mode or Root mode (**Settings → Network Interceptor**).
- **Build Android apps on-phone**: **Settings → Android Development** sets up toolchains to build **Kotlin / Jetpack Compose, Flutter, and React Native** arm64 apps directly on your phone.

### Ubuntu Chroot (Rooted Phones)
On rooted phones (Magisk, KernelSU, or APatch), run agents and the terminal inside a **real Ubuntu** (`apt`, `glibc`, `sudo`) at native speed with no proot:
- One-page setup for official Ubuntu 22.04/24.04/26.04 (checksum-verified), AntiGem's prebuilt image, URL, or file.
- Switch anytime between **AntiGem**, **Ubuntu chroot**, and **Your server** in **Settings → Where agents run**.
- Private mount namespace by default, live mount/disk management, backup/restore, and safe delete.
- **Root inside the chroot is root of the phone**—read the full guide before enabling: [docs/chroot.md](docs/chroot.md).

### Connect to PC (with AntiGem for VS Code)
Use agents running on your PC from your phone via [AntiGem for VS Code](https://github.com/antigem/antigem_vscode_extension):
- **Shared live chats**: Start a chat in VS Code and continue on your phone (or vice versa) with live streaming across all agents.
- **Zero-config pairing**: Pair over SSH using a 6-digit SPAKE2 code—no stored PC password, and you can revoke a phone anytime in VS Code.
- **Cross-device file & terminal access**: Copy/paste files and folders between phone and PC, and optionally open your PC's terminal from the phone.

### Themes, Notes, Languages & Backups
- **Themes & wallpapers**: 18 drawn wallpaper themes (11 dark, 7 light) plus custom chat wallpapers with fade and soften controls, customizable app text size, and dark/light palettes.
- **Notes & To-dos**: Built-in notes and to-do lists accessible in-app, in the floating bubble, and by agents via the Notes MCP.
- **Community translations**: Download community-made languages in **Settings → Language → Get more languages** from [AntiGem Languages](https://github.com/antigem/antigem_languages) (RTL and plural rules supported).
- **Backups & protection**: Back up and restore Linux rootfs, projects, and chat history; optional uninstall shield and Clear Data guard; in-app updater and diagnostics.

---

## Download & Termux Compatibility

Get the latest APK (`ai.antigem`) from [GitHub Releases](https://github.com/antigem/antigem/releases). It bootstraps its own Linux environment from Termux packages—no separate Termux app required.

### Migrating from `com.termux` to `ai.antigem`
Because Android treats `ai.antigem` as a separate app from `com.termux` (`≤ v1.2.1`):
1. In the old app, open **Settings → Backups & Restore → Back up environment** (tick *Include SSH keys and sign-ins* if needed; never share that ZIP). It saves to `Download/Antigem/backups/`.
2. Install **`AntiGem-v2.x.x.apk`** (`v2.0.0+`).
3. On the new app's setup screen, choose **From a ZIP file** and select your backup—all `com.termux` paths are rewritten automatically for `ai.antigem`.
4. Verify everything works, then uninstall the old app (and delete the backup if it holds credentials).

### How Termux Packages Run Without `com.termux`
Termux packages hardcode `/data/data/com.termux/files/usr`. Rather than using `proot` (which adds overhead) or rebuilding every package, AntiGem rewrites the 10-character string `com.termux` to the 10-character `ai.antigem` in-place across paths, symlinks, scripts, and binaries during bootstrap, restore, `pkg`/`apt` installs, and `dpkg -i`. `am.apk` is compiled from source (`termux-am`) for `ai.antigem`.

> **Note:** AntiGem is **not** a fork of the Termux app—it is written from scratch and uses only Termux's open-source `terminal-emulator` / `terminal-view` libraries and package repositories.

### Termux:API & X11 Desktop
- **Built-in `termux-*` commands**: `termux-toast`, `termux-vibrate`, `termux-clipboard-get/set`, `termux-torch`, `termux-tts-speak`, `termux-notification(-remove)`, `termux-volume`, `termux-battery-status`, `termux-open(-url)`, and `termux-wake-lock/unlock` work out of the box.
- **Hardware APIs** (`termux-location`, `termux-camera-photo`, `termux-sensor`, `termux-sms-*`, `termux-wifi-*`): Install AntiGem's matching companion APK from [AntiGem Termux:API Releases](https://github.com/antigem/termux-api/releases) (signed with `sharedUserId ai.antigem`) and enable it in **Settings → Termux Support → Termux:API**. *(Do not reuse companion APKs built for `com.termux`.)*
- **X11 Desktop (XFCE / LXQt)**: Set up from **Settings → Termux Support → X11 Desktop**, or manually using `antigem-termux-x11-sharedUid.apk` and `.deb` from [AntiGem Termux:X11 Releases](https://github.com/antigem/termux-x11/releases/latest):
  ```bash
  pkg install x11-repo
  apt install ./antigem-termux-x11-*-all.deb
  pkg install dbus xfce4
  termux-x11 :0 -xstartup "dbus-launch --exit-with-session xfce4-session"
  ```
  *(Do not install `termux-x11-nightly` from `x11-repo` or reuse the `com.termux` X11 APK.)*

---

## Architecture

```text
┌──────────────────────────────────────────────────────────────────────────┐
│                           AntiGem Android app                            │
│         Compose UI · terminal · editor · browser · MCPs · Jarvis         │
└───────────────────────┬─────────────────────────────────┬────────────────┘
                        │ HTTP / WebSocket                │ HTTP / WS
                        │ localhost:1234                  │ localhost:1235
┌───────────────────────┴────────────────────────┐   ┌────┴────────────────┐
│              agy_ide_bridge (Go)               │   │   Antigravity hub   │
│      Git · files · plugins · agent relays      ├──►│      agy --hub      │
│       starts and supervises every agent        │   │  (Google's agy CLI) │
└───────┬──────────────────┬──────────────────┬──┘   └─────────────────────┘
        │ stream-json      │ HTTP + SSE       │ JSON-RPC (stdio)
        │                  │                  │
┌───────┴────────┐ ┌───────┴────────┐ ┌───────┴────────┐
│  Claude Code   │ │    OpenCode    │ │     Codex      │
│  one process   │ │   one shared   │ │   one shared   │
│    per chat    │ │ opencode serve │ │codex app-server│
└────────────────┘ └────────────────┘ └────────────────┘
```

---

## Server Mode (Run It on a VPS)

Move the heavy work—the Go bridge, `agy` hub, coding agents, files, Git, and terminal—to your own Linux server (`x86_64` or `arm64`), while your phone acts purely as the UI. Configure it in **Settings → Where agents run** (no separate APK needed).

| | **SSH tunnel** *(recommended)* | **Server** *(domain or open ports)* |
|---|---|---|
| **App addresses** | `http://127.0.0.1:1234` & `:1235` | `https://bridge.example.com` & `https://hub.example.com` |
| **Server setup** | SSH only | DNS, TLS certificates, nginx / Caddy / Apache, firewall, optional access header |
| **Exposure** | Only SSH exposed; bridge/hub bind to `127.0.0.1` | Exposed through reverse proxy or open ports |
| **Encryption** | SSH | TLS (with `https://`) |
| **On SSH drop** | Pauses until auto-reconnect | Chats keep running; terminal & phone tools wait for SSH |
| **Large file speed** | Slower (over single SSH tunnel) | Full speed |

**Quick setup:**
1. Provision a dedicated non-root user on your VPS with `sshd`, `tmux`, and `git`.
2. Build `agy_ide_bridge` from the same version as your app (`CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build` in `agy_ide_bridge/`) and copy it to `~/.antigem/agy_ide_bridge`.
3. Install the agent CLIs on the server (`agy`, `claude`, etc.).
4. Choose **SSH tunnel** (recommended) or **Server** (with HTTPS reverse proxy + proxy access header) in **Settings → Where agents run**, enter your SSH host/user/key, **Save**, and **Reopen**.
5. Forward any server dev-server ports (e.g. `5173`) under **Port forwards** to preview them in AntiGem's browser on `127.0.0.1`.

📖 **Full step-by-step guide** (nginx/Caddy/Apache configs, ADB over tunnel, security hardening): **[docs/remote-server.md](docs/remote-server.md)**

> [!CAUTION]
> **Security notice:** The bridge executes commands and accesses files as the server user, and this software has **not been independently audited**. Always use a dedicated VPS and unprivileged user, prefer **SSH tunnel** mode (or `https://` + proxy access header in Server mode), and run the verification checks in [docs/remote-server.md](docs/remote-server.md#155-test-it-yourself-do-not-skip).

---

## Building from Source

**Requirements:** JDK 17+, Android SDK (API 35, Build Tools 35+), and Go 1.23+ for the bridge.

```bash
git clone https://github.com/antigem/antigem.git
cd antigem

# Build the termux debug variant
./gradlew assembleTermuxDebug

# Or build every variant
./scripts/build_all_apks.sh
```

APKs are output to `app/build/outputs/apk/<variant>/<buildType>/` and `build/outputs/apk_all/`.

---

## Project Structure

```text
antigem/
├── app/src/main/
│   ├── java/ai/antigem/
│   │   ├── data/          # Agent backends (agy, claude, opencode, codex), terminal, ADB, automation, notes, updater
│   │   ├── domain/        # Chat models and parsing
│   │   └── ui/            # Compose screens: chat, IDE, browser, notes, settings
│   ├── java/com/termux/   # Termux terminal-view widget
│   ├── java/ai/antigem/app/  # Entry points for Termux tools (termux-open, termux-wake-lock, …)
│   └── assets/browser-runtime/  # Extension host and Chrome API for plugins
├── agy_ide_bridge/        # Go bridge: agy hub, agent relays, Git, plugins
├── extensions/            # Bundled plugins
├── extension_docs/        # Plugin SDK documentation and examples
├── docs/                  # Feature guides (Jarvis, chroot, remote server, safety, etc.)
├── scripts/               # Build, backup, and restore scripts
└── version.json           # Version and changelog used by the in-app updater
```

---

## Related Projects

| Project | What it is | Repository |
|---|---|---|
| **AntiGem** (Android app) | Coding agents, Linux terminal, editor, and browser on your phone. | [antigem/antigem](https://github.com/antigem/antigem) |
| **AntiGem for VS Code** | The same agents and chat in a VS Code sidebar, with **Connect phone** support. | [antigem/antigem_vscode_extension](https://github.com/antigem/antigem_vscode_extension) · [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=santoshkurmi.antigem-vscode-extension) · [Open VSX](https://open-vsx.org/extension/santoshkurmi/antigem-vscode-extension) |
| **AntiGem Browser Bridge** | Chrome extension letting VS Code agents control your desktop Chrome. | [antigem/antigem-browser-extension](https://github.com/antigem/antigem-browser-extension) |
| **AntiGem Languages** | Community-contributed app translations and translation guide. | [antigem/antigem_languages](https://github.com/antigem/antigem_languages) |
| **AntiGem Mini Apps** | Showcase mini apps and SDK/publishing guide (experimental showcase). | [antigem/antigem_mini_apps](https://github.com/antigem/antigem_mini_apps) |

### Similar Apps
- [**Mobile Harness**](https://github.com/techjarves/Mobile-Harness): Claude Code, DeepSeek, and Antigravity agents in an Ubuntu (PRoot) workspace with terminal, editor, and web preview.
- [**AndroidHarness**](https://github.com/Sanuu7/AndroidHarness): Native app with its own coding agent, free built-in models, offline models, and Shizuku shell access.

---

## Contributing

Issues, ideas, and pull requests are welcome!
- **Translations**: Contribute via [AntiGem Languages](https://github.com/antigem/antigem_languages).
- **Documentation**: The user guide lives at [antigem.github.io/docs/](https://antigem.github.io/docs/) ([antigem/antigem_website](https://github.com/antigem/antigem_website)). Every docs page has an **Edit this page on GitHub** link.
- **Community**: Join our [Discord server](https://discord.gg/pJvvTDTc6G) or [WhatsApp community](https://chat.whatsapp.com/IGQX8q9zSVV0RarG70sclV?s=cl&p=a&mlu=4&ilr=4).

## Analytics

AntiGem uses [TelemetryDeck](https://telemetrydeck.com) solely to count active installs, app opens, session counts, and basic device info (model, Android version, app version). It **never** collects chats, prompts, code, files, terminal output, account emails, or API keys. Debug builds are marked as test data.

## Disclaimer

AntiGem is an independent project and is not affiliated with, endorsed by, or sponsored by Google, Anthropic, OpenAI, OpenCode, DeepSeek, or any other AI provider. All product names and trademarks belong to their respective owners. AntiGem does not bundle third-party agent CLIs; you install and authenticate with each tool under its provider's terms.

## License

Copyright © 2026 Santosh Kurmi. Licensed under the [GNU General Public License v3.0](LICENSE) or any later version.
