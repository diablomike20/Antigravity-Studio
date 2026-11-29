<div align="center">

<img src="./docs/assets/pol-community-cover.png" width="100%" alt="Cosmic illustration of Antigravity, Meta, Gemini and Cloudflare" />

# 🌌 Pol Cloudflare Bridge

### Antigravity Studio, 1,404 Offline Skills, Live Interactive Artifacts & Cloudflare Bridge — on Android

**One dashboard · Full Agent Studio · Offline Skills Vault · Your choice of route**

<br/>

<a href="https://github.com/imgutss/pol-cloudflare-bridge/releases/download/1.0.3/Pol-Cloudflare-Bridge-1.0.3.apk"><img src="https://img.shields.io/badge/⬇_DOWNLOAD_APK-1.0.3-8B5CF6?style=for-the-badge&logo=android&logoColor=white" alt="Download 1.0.3 APK" /></a>
<a href="./README_FA.md"><img src="https://img.shields.io/badge/راهنمای_فارسی-Persian_Docs-06B6D4?style=for-the-badge" alt="Persian documentation" /></a>
<a href="https://github.com/imgutss/pol-cloudflare-bridge/stargazers"><img src="https://img.shields.io/badge/⭐_STAR-SUPPORT_PROJECT-F59E0B?style=for-the-badge" alt="Star this repository" /></a>

<br/><br/>

<img src="https://img.shields.io/badge/Android-8%2B_(API_26–35)-3DDC84?style=flat-square&logo=android&logoColor=white" alt="Android 8+" />
<img src="https://img.shields.io/badge/Offline_Skills-1,404_Skills_%7C_48_Packs-A78BFA?style=flat-square" alt="1,404 Offline Skills" />
<img src="https://img.shields.io/badge/Live_Stage-11_Offline_Libs-22D3EE?style=flat-square" alt="11 Offline Libraries" />
<img src="https://img.shields.io/badge/Bridge-Cloudflare_Workers-F38020?style=flat-square&logo=cloudflare&logoColor=white" alt="Cloudflare Workers" />

<br/>

[🚀 Quick start](#quick-start) · [✨ What's new in 1.0.3](#pol-studio) · [📚 1,404 Offline Skills](#skills-vault) · [🌳 Architecture](#architecture) · [🧠 Offline AI](#offline) · [📦 Download](#download)

</div>

---

## ✨ Five experiences, one dashboard

| 🪐 Antigravity Studio | 🎨 Live Stage & Vibe Studio | 📚 1,404 Offline Skills | 🧠 Offline AI | ☁️ Cloudflare Bridge |
| :---: | :---: | :---: | :---: | :---: |
| On-device agent engine + MCP tools | Interactive HTML/3D/SVG cards + QA | 48 packs · 49 GitHub repos · 8,680 refs | ARM64 CPU GGUF chat | Dual Split-Tunnel + custom Worker |

> **Pol is an independent client, not an official Google or Cloudflare product.** Service access and capabilities depend on your account, model, permissions and network conditions.

---

<a id="pol-studio"></a>

## ✨ Pol Studio — What's new in 1.0.3

Release **`1.0.3`** (`versionCode 48`) is a major leap from `1.0.2`, transforming Antigravity into a self-contained mobile creative & engineering studio:

| Feature | What it delivers |
| :--- | :--- |
| 🌐 **Live Web Browser Agent** | Open a live interactive browser directly inside chat so the agent can view, click, scroll, snapshot, and run JS on web pages in real time (with anti-403/404 split-tunnel routing). |
| 🔌 **Multi-Provider Custom API Hub (8 Providers)** | Native support for **OpenAI**, **Anthropic Native (+ Prompt Cache)**, **Google Gemini API**, **OpenRouter**, **DeepSeek**, **Codex / Astara / Fable Relay**, **Ollama / vLLM / LM Studio** (local/LAN), and **Custom Endpoints** — with multiple profiles and per-provider Direct or Cloudflare routing. |
| 🧩 **MCP Server Manager (26 Native Tools + Polyfork 3D)** | Live web search, 30-day research, YouTube, Hugging Face, **Polyfork 3D** generation, custom MCP servers, live logs, MCP Doctor auto-repair, and `mcp_config.json` editor. |
| 🎭 **Live Stage, My Creations & Vibe Studio** | Run interactive HTML, 3D WebGL, games, diagrams, charts & audio **inline inside chat** or fullscreen using **11 bundled offline libraries** (`Three.js`, `Rough.js`, `Matter.js`, `ECharts`, `Mermaid`, `KaTeX`, `Tone.js`, `Paper-Morph`) + 6 one-tap **Vibe Studio** presets + generated-file archive (PDF, PPTX, web) + headless WebView QA (`artifact_verify`). |
| 👁️ **Auto Watchers (`دیدبان‌ها`)** | Periodic background web-page watchers (e.g., check a product price every 30 minutes and notify when a condition is met). |
| 🔀 **Smart Dual Split-Tunnel + Zero-Dropout Retry** | Automatic local-direct / global-Cloudflare routing plus `PolGoogleRetry` bounded exponential backoff to survive transient disconnects. |
| 🖤 **Liquid Obsidian OLED UI** | Sleek glassmorphism overlay with Micro-Haptic feedback, pulsing Live Stage badge, and instant Persian/English toggle. |

---

<a id="skills-vault"></a>

## 📚 1,404 Offline Skills Vault (`48` Packs · `8,680` Reference Files)

Bundled completely offline inside the APK (`skills-bundle.zip`, `10,084` CRC-verified entries) — unabridged `SKILL.md` guides and real reference kits from **49 open-source GitHub repositories**:

| Domain | Highlights & Featured Packs |
| :--- | :--- |
| 🎨 **Design, Motion & Frontend** | `taste-skill`, `impeccable` (24 UI audit/polish commands), `emilkowalski/skills` (spring physics & design engineering), `podo/design-agent-skills` (171), `mengto` (228), `MiniMax-AI/skills` (23), `remotion-dev/skills`, `awesome-motion-design-agent-skills`, `manim-skill` |
| 🧊 **3D, Teardowns & Diagrams** | `wheresryan22/anatomy` (isometric SVG + WebGL shader teardown with `kit/gl.mjs`), `cathrynlavery/diagram-design` (45+ editorial HTML+SVG diagrams), `oso95/scroll-world`, `gamedev` (80 skills) |
| ⚙️ **Agentic Engineering & Security** | `obra/superpowers` (brainstorming, TDD, debugging, execution), `vercel-labs/agent-skills`, `Agent-Skills-for-Context-Engineering`, `pocock`, `addyosmani`, `bughunter` (85 APK/security skills), `huggingface` |
| 🧬 **Science, Marketing & Knowledge Work** | `anthropics/knowledge-work-plugins` (252 skills), `K-Dense` scientific skills (177 skills · 1,797 refs), `coreyhaines31/marketingskills` (53 CRO/SEO/copywriting skills) |

See the complete verified pack inventory in [`android/patches/v1.0.3/skills-manifest.json`](./android/patches/v1.0.3/skills-manifest.json).

---

<a id="architecture"></a>

## 🌳 Branching architecture

```mermaid
flowchart TD
    App["📱 POL 1.0.3 · Android Dashboard"]
    App --> AG["🪐 ANTIGRAVITY + POL STUDIO"]
    App --> Web["🌐 IN-APP BROWSER"]
    App --> Off["🧠 OFFLINE CHAT"]
    App --> Settings["⚙️ DUAL SPLIT-TUNNEL & API"]

    AG --> Runtime["Local engine + Liquid Obsidian UI"]
    Runtime --> MCP["MCP RPC · 1,404 Skills · LiveStage · WebView QA"]
    Runtime --> Retry["PolGoogleRetry + Google account"]
    Runtime --> Adapter["Custom OpenAI-compatible API"]
    Settings --> Adapter
    Web --> Proxy["Local CONNECT proxy"]
    Adapter --> Proxy
    Proxy --> WSS["WSS tunnel"]
    WSS --> Worker["☁️ Cloudflare Worker"]
    Worker --> Services["Supported HTTPS destinations"]

    Off --> Models["Downloaded GGUF model"]
    Models --> CPU["ARM64 CPU inference"]
    CPU --> Stream["Incremental text + Markdown"]

    classDef root fill:#18132f,stroke:#a78bfa,color:#fff,stroke-width:2px;
    classDef ag fill:#251943,stroke:#c084fc,color:#fff;
    classDef net fill:#102c38,stroke:#22d3ee,color:#fff;
    classDef off fill:#142d29,stroke:#34d399,color:#fff;
    classDef cloud fill:#402515,stroke:#fb923c,color:#fff;
    class App root;
    class AG,Runtime,MCP,Retry,Adapter ag;
    class Web,Settings,Proxy,WSS,Services net;
    class Off,Models,CPU,Stream off;
    class Worker cloud;
```

> **Security & transparency notice:** As in `1.0.2`, the public APK contains an extractable bridge access credential; treat it as exposed and avoid sending confidential keys or private data through untrusted bridges. Custom API integration is experimental and varies by provider. Approve file and terminal permissions only when you trust the request.

---

<a id="offline"></a>

## 🧠 Offline AI & In-App Browser

- **Offline text chat:** Separately downloaded GGUF models running on ARM64 CPU with incremental streaming, in-memory model retention, and Markdown rendering. *(Offline image/camera input and GPU acceleration are not included.)*
- **Gemini & Muse browser:** Open Gemini and Muse inside the in-app browser with updated keyboard inset handling and configurable Cloudflare Worker routing. *(A specific outbound country or US IP is not guaranteed.)*

---

<a id="quick-start"></a>

## 🚀 Quick start

**1. Install** — Download and install the [1.0.3 APK](https://github.com/imgutss/pol-cloudflare-bridge/releases/download/1.0.3/Pol-Cloudflare-Bridge-1.0.3.apk). Upgrades cleanly over `1.0.2` (`versionCode 48`, same signing key).

**2. Open Antigravity Studio** — Tap the **Antigravity** card, sign in (or configure a custom API), then open the **Pol Studio** overlay to browse all **1,404 offline skills** or tap a **Vibe Studio** preset in `آثار من`.

**3. Configure your own bridge (optional)** — Deploy [`worker/`](./worker/) to your Cloudflare account and paste its URL + bridge key into Settings.

<a id="download"></a>

## 📦 Download & installation

| Version | Size | Requirements | Get it |
| :---: | :---: | :---: | :---: |
| **1.0.3** (`vc 48`) | **~196.3 MB** (`205,824,807` B) | Android 8+ (API 26–35); offline chat: ARM64 + sufficient RAM | [⬇️ Download APK](https://github.com/imgutss/pol-cloudflare-bridge/releases/download/1.0.3/Pol-Cloudflare-Bridge-1.0.3.apk) |

<details>
<summary><b>🔍 File verification & source status</b></summary>

- **SHA-256:** `b46506ea3617c2eed99d5792dfb19c3c30f56220787856846e8283ae742060ec`
- **MD5:** `2d9b9bf5fd0a1f79fd6bb8136529d57b`
- **APK Signing Certificate SHA-256 (v2 + v3):** `a3ea64725abcae0896a65018cff38eb6d42a4e4e6de2723939520d503f5faeda`
- **Repository patches:** Selected v1.0.3 UI, Live Stage bridge, Paper-Morph, and the full 48-pack skills manifest are in [`android/patches/v1.0.3/`](./android/patches/v1.0.3/). A complete reproducible native APK build tree is not currently available in the repository.
- Bundled open-source libraries, skills, and separately downloaded models remain subject to their respective upstream licenses.

</details>

---

<div align="center">

### 🌌 One bridge. A full studio in your pocket.

[📦 Releases](https://github.com/imgutss/pol-cloudflare-bridge/releases) · [📋 Changelog](./CHANGELOG.md) · [🔒 Security](./SECURITY.md) · [🤝 Contributing](./CONTRIBUTING.md)

**Built by [Guts · imgutss](https://github.com/imgutss)**

</div>
