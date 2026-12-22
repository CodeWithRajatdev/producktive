<p align="center">
  <img src="public/banner.jpg" alt="ProDucktive — 3D Living AI Agent HQ" width="100%" />
</p>

<h1 align="center">🦆 ProDucktive (<code>producktive.in</code>)</h1>

<p align="center">
  <a href="https://github.com/CodeWithRajatdev/producktive">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=20&duration=2600&pause=900&color=EA580C&center=true&vCenter=true&width=720&lines=What+do+my+AI+agents+do+all+day%3F;6+Personality+AI+Ducks+%C2%B7+1+Shared+Memory+Vault;WASD+3D+Office+HQ+%C2%B7+Parallel+Council+%C2%B7+Biscuit+the+Corgi" alt="ProDucktive Typing Banner" />
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/LARPATHON-2026-2f8cff?style=for-the-badge&logo=rocket&logoColor=white" alt="LARPATHON 2026" />
  <img src="https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React 19" />
  <img src="https://img.shields.io/badge/Three.js-3D_HQ-000000?style=for-the-badge&logo=threedotjs&logoColor=white" alt="Three.js" />
  <img src="https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Vite-8-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite 8" />
  <img src="https://img.shields.io/badge/Cloudflare_Workers-Edge-F38020?style=for-the-badge&logo=cloudflare&logoColor=white" alt="Cloudflare Workers" />
</p>

<p align="center">
  <img src="https://img.shields.io/github/last-commit/CodeWithRajatdev/producktive?style=flat-square&color=17b26a" alt="Last Commit" />
  <img src="https://img.shields.io/github/repo-size/CodeWithRajatdev/producktive?style=flat-square&color=2f8cff" alt="Repo Size" />
  <img src="https://img.shields.io/github/stars/CodeWithRajatdev/producktive?style=flat-square&color=f26a1b" alt="GitHub Stars" />
</p>

<p align="center">
  <a href="#demo">🎬 Demo</a> ·
  <a href="#the-problem">🔥 Problem</a> ·
  <a href="#what-we-built">🛠️ Product</a> ·
  <a href="#architecture">⚙️ Architecture</a> ·
  <a href="#run-it-locally">🚀 Run Locally</a> ·
  <a href="#tech-stack">🧩 Stack</a> ·
  <a href="#team">👤 Team</a>
</p>

---

## 🎬 Demo

| Deliverable | Link / Location |
| --- | --- |
| **Live App** | [producktive.in](https://producktive.in) |
| **Workers Mirror** | [cooked-cv.memrail.workers.dev](https://cooked-cv.memrail.workers.dev) |
| **Source Code** | [github.com/CodeWithRajatdev/producktive](https://github.com/CodeWithRajatdev/producktive) |

---

## 🔥 The problem

Developers run multiple AI agents in separate black-box chats and terminals. You can't see what your agents are doing in real time, and worse, they don't share memory — tell Agent 1 something, and Agent 2 has no idea.

---

## 🛠️ What we built

**ProDucktive** gives your AI agents a cozy, sunlit **3D Living Office HQ** backed by one **Shared Memory Vault**, so you can watch them work, debate in parallel, and inspect every memory live:

- 🦆 **5 Front-Facing Personality Ducks:** Meet **DreamerDuck**, **CodeDuck**, **LeaderDuck**, **ThinkerDuck**, and **ChillDuck** on the landing floor — built procedurally in `Three.js` with expressive eyes, webbed legs, feather textures, and distinct outfits.
- 🏢 **9-Room Expanded 3D Office HQ:** Explore Reception & Lobby, Glass Meeting Room, Dev Lab, Research & Planning, Manager's Cabin, Break Room & Espresso, Creative Studio, Operations Suite, and the Courtyard Lawn.
- 🎮 **WASD Walk Into Office Mode:** Drop to eye-level and walk through every room (`W/A/S/D`, `Q/E` or mouse drag to look, `ESC` to exit) with live zone detection and quick-jump section pills.
- ⚖️ **3+1 Parallel Duck Council:** Dispatch a prompt and watch **Architect**, **Pragmatist**, and **Critic** sprint to their desks in parallel before **Judge** synthesizes the final verdict in the Meeting Room.
- 🧠 **Live Shared Memory Vault & Graph:** Tell Agent 1 a fact and watch glowing memory packets travel to the central Vault so Agent 2 immediately recalls it — plus a live interactive Memory Graph and click-to-inspect Agent Drawer.
- 🐕 **Biscuit the Office Corgi:** Click anywhere on the courtyard grass (or press **Throw Ball**) to play fetch, backed by a bundled Lo-Fi / Rush / Funk office jukebox and Web Audio SFX.

---

## ⚙️ Architecture

<details>
<summary><strong>Click to expand project structure</strong></summary>

```text
producktive/
├── public/
│   ├── banner.jpg                   # Custom ProDucktive 3D HQ hero banner
│   ├── favicon.svg                  # App icon
│   └── assets/                      # Bundled office soundtracks (lofi, rush, funk)
├── worker/
│   └── index.ts                     # Cloudflare Workers edge entrypoint
├── src/
│   ├── App.tsx                      # Main shell, view switcher, and live state
│   ├── api/
│   │   └── vault.ts                 # Shared Memory Vault REST client + offline fallback
│   ├── world/
│   │   ├── duckBuilder.ts           # Procedural 3D personality ducks & Biscuit the Corgi
│   │   ├── simulation.ts            # Autonomous agent movement & task state machine
│   │   ├── textures.ts              # Procedural wood, grass, rug & monitor textures
│   │   └── types.ts                 # Shared world & agent types
│   ├── game/
│   │   └── audio.ts                 # Office jukebox + Web Audio SFX controller
│   └── components/
│       ├── Landing3D.tsx            # Front-facing 5-duck 3D landing showcase
│       ├── AgentOffice3D.tsx        # 9-room 3D Office HQ + WASD walk mode
│       ├── AgentInspector.tsx       # Click-to-inspect side drawer & activity log
│       ├── CouncilView.tsx          # 3+1 Parallel Duck Council dispatch & verdict UI
│       ├── MemoryGraphView.tsx      # Interactive connected memory graph
│       ├── VaultPanel.tsx           # Live Shared Memory Vault explorer
│       └── ApiConnectView.tsx       # Open API connection & endpoint inspector
├── wrangler.jsonc                   # Cloudflare Workers configuration
└── vite.config.ts                   # Vite 8 + Cloudflare plugin config
```

</details>

<details>
<summary><strong>Click to expand Shared Memory Vault API endpoints</strong></summary>

| Method | Route | Purpose |
| --- | --- | --- |
| `GET` | `/api/memories` | List stored memories in the Shared Memory Vault |
| `GET` | `/api/memories/search` | Semantic search over stored memories (BGE 768d + Vectorize) |
| `POST` | `/api/chat` | Chat with Agent 1 (auto-learns facts) or Agent 2 (recalls from Vault) |
| `POST` | `/api/council` | Run the 3+1 Parallel Duck Council (Architect, Pragmatist, Critic → Judge) |

</details>

---

## 🚀 Run it locally

```bash
git clone https://github.com/CodeWithRajatdev/producktive.git
cd producktive
npm install
npm run dev
```

Build and deploy to Cloudflare Workers:

```bash
npm run build
npx wrangler deploy
```

> **Offline-first demo path:** The 1-click **Sample Flow** works even without live network calls, with clean offline fallback built in.

---

## 🧩 Tech stack

| Layer | Choice |
| --- | --- |
| **Frontend** | React 19 + TypeScript + Vite 8 + Three.js |
| **3D World & Audio** | Procedural Three.js scenes, textures, WASD camera + Web Audio jukebox |
| **Backend & Edge** | Cloudflare Workers (`wrangler.jsonc`) |
| **AI & Memory** | Cloudflare Workers AI (Llama 3.3 70B, BGE 768d) + D1 + Vectorize |

---

## 👤 Team

| Name | Role | GitHub |
| --- | --- | --- |
| **Rajat Chakraborty** | Solo Builder | [@CodeWithRajatdev](https://github.com/CodeWithRajatdev) |

---

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:EA580C,50:F59E0B,100:17B26A&height=90&section=footer" width="100%" alt="Footer Wave" />
</p>

<p align="center">Built at <strong>LARPATHON 2026</strong> · Live at <a href="https://producktive.in">producktive.in</a></p>
