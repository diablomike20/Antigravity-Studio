<div align="center">

<img src="./docs/assets/pol-community-cover.png" width="100%" alt="Pol Cloudflare Bridge — Cosmic Antigravity, Gemini, Meta and Cloudflare" />

<br/><br/>

# 🌌 Pol Cloudflare Bridge

**An AI Agent Studio, Live Web Browser, 1,404 Offline Skills Vault & Smart Cloudflare Bridge — inside one Android app.**

<br/>

<a href="https://github.com/imgutss/pol-cloudflare-bridge/releases/download/1.0.3/Pol-Cloudflare-Bridge-1.0.3.apk"><img src="https://img.shields.io/badge/⬇_Download_APK-v1.0.3_(196_MB)-8B5CF6?style=for-the-badge&logo=android&logoColor=white" alt="Download Pol 1.0.3 APK" /></a>&nbsp;
<a href="./README_FA.md"><img src="https://img.shields.io/badge/راهنمای_فارسی-Persian-06B6D4?style=for-the-badge" alt="Persian README" /></a>&nbsp;
<a href="https://github.com/imgutss/pol-cloudflare-bridge/stargazers"><img src="https://img.shields.io/badge/★_Star-Support-F97316?style=for-the-badge" alt="Star Repository" /></a>

<br/><br/>

<sub><code>Android 8–15 (ARM64)</code> &nbsp;·&nbsp; <code>v1.0.3 (vc 48)</code> &nbsp;·&nbsp; <code>1,404 Offline Skills</code> &nbsp;·&nbsp; <code>26 MCP Tools</code> &nbsp;·&nbsp; <code>8 API Providers</code> &nbsp;·&nbsp; <code>Dual Split-Tunnel</code></sub>

<br/>

[Capabilities](#capabilities) &nbsp;·&nbsp; [Branching Architecture](#architecture) &nbsp;·&nbsp; [Skills & Telemetry](#vault) &nbsp;·&nbsp; [Quick Start](#start) &nbsp;·&nbsp; [Download](#download)

</div>

<br/>

<img src="./docs/assets/pol-bento.svg" width="100%" alt="Pol 1.0.3 Four Core Pillars: Live Web & Studio, 1,404 Offline Skills, 8 APIs & 26 MCP Tools, Split-Tunnel & Watchers" />

<br/>

<a id="capabilities"></a>

## ✨ Everything Inside — Minimal, Complete

<table>
<tr>
<td width="50%" valign="top">

### 🌐 Live Web Browser Agent
The agent opens a **live interactive browser right inside chat** — viewing pages, clicking, scrolling, capturing snapshots, and running JS in real time with anti-403/404 split-tunnel routing.

</td>
<td width="50%" valign="top">

### 🔌 8-Provider Custom API Hub
Native multi-profile support for **OpenAI**, **Anthropic (+ Prompt Cache)**, **Gemini API**, **OpenRouter**, **DeepSeek**, **Codex / Astara / Fable Relay**, **Ollama / vLLM / LM Studio (LAN)**, and **Custom Endpoints** — each with independent Direct or Cloudflare routing.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🎭 Live Stage, Vibe Studio & WebView QA
Run interactive **HTML, 3D WebGL, games, books, diagrams, charts & audio** inline inside chat or fullscreen via **11 offline libraries** (`Three.js`, `Rough.js`, `Matter.js`, `ECharts`, `Mermaid`, `KaTeX`, `Tone.js`, `Paper-Morph`). Includes **6 one-tap Vibe Studio presets**, **My Creations** gallery, generated-file archive (PDF, PPTX, HTML), and automatic headless **WebView QA (`artifact_verify`)**.

</td>
<td width="50%" valign="top">

### 🧩 MCP Hub (26 Native Tools + Polyfork 3D)
Out-of-the-box local MCP server (`POL-AGENT-V12`) with live web search, 30-day research, YouTube, Hugging Face, and **Polyfork 3D** generation — plus custom MCP server management, live logs, one-tap **MCP Doctor** auto-repair, and direct `mcp_config.json` editing.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🧠 1,404 Offline Skills Vault
Unabridged `SKILL.md` guides and **8,680 real reference files** (shaders, kits, playbooks, templates) from **49 open-source GitHub repos** across **48 packs** — bundled locally and lazy-loaded on demand with zero token waste.

</td>
<td width="50%" valign="top">

### 👁️ Auto Watchers & Zero-Dropout Retry
Create scheduled background **Watchers (`دیدبان‌ها`)** that check any web page on an interval and alert you when a price or condition triggers. Backed by **`PolGoogleRetry`** bounded backoff to keep long agent sessions alive.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🔀 Smart Dual Split-Tunnel
Route traffic cleanly without switching VPNs: **local / Iran sites & LAN go Direct** with zero hop, while **global HTTPS, Google, and AI APIs** pass through a local CONNECT proxy and **Cloudflare Worker WSS tunnel**.

</td>
<td width="50%" valign="top">

### 🖤 Liquid Obsidian UI · Offline AI · Browser
Sleek OLED glassmorphism with Micro-Haptic feedback and instant **Persian / English** switching — alongside **air-gapped ARM64 CPU GGUF chat** and a dedicated in-app browser for **Google Gemini** (fixed keyboard insets) and **Meta Muse**.

</td>
</tr>
</table>

<br/>

<a id="architecture"></a>

## 🌳 Branching Architecture

Four distinct paths start from a single dashboard — separating online agent flows, custom APIs, bridged browsing, and 100% air-gapped local inference:

<br/>

<img src="./docs/assets/pol-architecture.svg" width="100%" alt="Pol 1.0.3 Branching Architecture Diagram" />

<details>
<summary><b>🔀 Compact text tree &amp; routing notes</b></summary>

```text
Pol 1.0.3 · Android Dashboard
├── 🪐 Antigravity + Pol Studio
│   ├── 🌐 Live Web Browser Agent   → in-chat live view, click, snapshot, anti-403/404
│   ├── 🎭 Live Stage & Vibe Studio → 11 offline libs, My Creations, file archive, WebView QA
│   ├── 🧠 1,404 Offline Skills     → 48 packs · 49 GitHub repos · 8,680 refs (lazy-loaded)
│   ├── 🧩 26 MCP Tools + Polyfork  → Search, YT, HF, Polyfork 3D, MCP Doctor, custom MCPs
│   └── 👁️ Auto Watchers & Retry    → scheduled web monitors + PolGoogleRetry backoff
├── 🔌 Custom API Hub (8 Providers) → Direct or Cloudflare Bridge (per-profile routing)
├── 🌐 In-App Browser (Gemini/Muse) → Local CONNECT proxy → WSS → Cloudflare Worker
└── 🧠 Offline AI (GGUF · Zero Net) → Downloaded models → ARM64 CPU → Markdown stream
```

<sub>Routing depends on your configuration and provider behavior; a fixed outbound country or US IP is not guaranteed. Custom API support varies by provider, and offline chat is text-only on ARM64 CPU (no offline camera/GPU acceleration).</sub>

</details>

<br/>

<a id="vault"></a>

## 📊 Built-in Vault & Engine Scale

<img src="./docs/assets/pol-vault-bar.svg" width="100%" alt="1,404 Offline Skills, 8,680 Reference Files, 48 Packs, 26 MCP Tools, 11 Offline Libraries, 8 API Providers" />

<details>
<summary><b>📚 Explore featured packs across all 48 offline bundles</b></summary>

| Domain | Featured Repositories & Packs |
| :--- | :--- |
| **🎨 Design, UI & Motion (`439`)** | `taste-skill`, `impeccable` (24 UI audit/polish commands), `emilkowalski/skills`, `mengto` (228), `podo/design-agent-skills` (171), `MiniMax-AI/skills`, `remotion-dev/skills`, `awesome-motion-design-agent-skills`, `manim-skill` |
| **🧊 3D, Teardowns & Diagrams (`174`)** | `wheresryan22/anatomy` (isometric SVG + WebGL `kit/gl.mjs`), `cathrynlavery/diagram-design` (45+ editorial SVG diagrams), `oso95/scroll-world`, `gamedev` (80 Three.js/game skills) |
| **⚙️ Engineering & Context (`168`)** | `obra/superpowers` (brainstorming, TDD, systematic debugging), `vercel-labs/agent-skills`, `Agent-Skills-for-Context-Engineering`, `pocock`, `addyosmani`, `huggingface` |
| **🧬 Science & Knowledge (`467`)** | `anthropics/knowledge-work-plugins` (252 skills across research, finance, legal, sales), `K-Dense` scientific pack (177 skills · 1,797 refs) |
| **🛡️ Security & Growth (`156`)** | `bughunter` (85 APK & security audit skills), `coreyhaines31/marketingskills` (53 CRO, SEO & copywriting skills) |

Full verified inventory: [`android/patches/v1.0.3/skills-manifest.json`](./android/patches/v1.0.3/skills-manifest.json)

</details>

<br/>

<a id="start"></a>

## 🚀 Quick Start

1. **Install** — Download [`Pol-Cloudflare-Bridge-1.0.3.apk`](https://github.com/imgutss/pol-cloudflare-bridge/releases/download/1.0.3/Pol-Cloudflare-Bridge-1.0.3.apk). Uses the same signing key (`versionCode 48`) for a seamless in-place upgrade over `1.0.2`.
2. **Launch Studio** — Open **Antigravity** from the dashboard, sign in (or add any of the 8 API providers), and tap **Pol Studio** for Live Web, MCP tools, 1,404 skills, and Vibe Studio presets.
3. **Bring Your Own Worker *(optional)*** — Deploy [`worker/`](./worker/) to your Cloudflare account and enter its URL + bridge key in Settings for a fully private tunnel.

<br/>

<a id="download"></a>

## 📦 Download

| Release | Package | Size | Requirements | Link |
| :---: | :---: | :---: | :--- | :---: |
| **`1.0.3`** (`vc 48`) | `app.pol.bridge` | **196.3 MB** (`205,824,807` B) | Android 8–15 (API 26–35) · ARM64 | [**⬇️ Download APK**](https://github.com/imgutss/pol-cloudflare-bridge/releases/download/1.0.3/Pol-Cloudflare-Bridge-1.0.3.apk) |

<details>
<summary><b>🔒 Checksums, Security &amp; Source Transparency</b></summary>

- **SHA-256:** `b46506ea3617c2eed99d5792dfb19c3c30f56220787856846e8283ae742060ec`
- **MD5:** `2d9b9bf5fd0a1f79fd6bb8136529d57b`
- **APK Signing Cert SHA-256 (v2 + v3):** `a3ea64725abcae0896a65018cff38eb6d42a4e4e6de2723939520d503f5faeda`
- **Security notice:** Pol is an independent client, not an official Google or Cloudflare product. Treat any default bridge credential bundled in the public APK as extractable; avoid sending sensitive API keys or confidential data through untrusted bridges, and deploy your own Cloudflare Worker from [`worker/`](./worker/) for private use.
- **Source status:** Selected `1.0.3` UI, Live Stage bridge, Paper-Morph scripts, and `skills-manifest.json` live in [`android/patches/v1.0.3/`](./android/patches/v1.0.3/). A complete reproducible native APK build tree is not currently published.

</details>

---

<div align="center">

**Pol Cloudflare Bridge** · One bridge, a full AI studio in your pocket.

[Releases](https://github.com/imgutss/pol-cloudflare-bridge/releases) &nbsp;·&nbsp; [Changelog](./CHANGELOG.md) &nbsp;·&nbsp; [Patches (`v1.0.3`)](./android/patches/v1.0.3/) &nbsp;·&nbsp; [Security](./SECURITY.md) &nbsp;·&nbsp; [فارسی](./README_FA.md)

<sub>Built by <a href="https://github.com/imgutss">Guts · imgutss</a></sub>

</div>
