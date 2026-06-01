<!-- ============================ HERO ============================ -->
<div align="center">

<img src="./assets/header.svg" width="100%" alt="Ramon Bedin — Game Developer · Systems Engineer · DevOps" />

<img src="https://readme-typing-svg.demolab.com/?font=JetBrains+Mono&size=20&duration=2800&pause=700&color=BB9AF7&center=true&vCenter=true&width=640&lines=Unity+Game+Developer;Systems+Engineer+%26+Tool+Builder;From+serial+frames+to+systemd+units;Roslyn+analyzers+%26+MCP+servers;Building+a+horde-survival+roguelike" alt="Typing SVG" />

<br/>

[![Profile Views](https://komarev.com/ghpvc/?username=RamonBedin&label=Profile%20Views&color=bb9af7&style=for-the-badge&labelColor=14121d)](https://github.com/RamonBedin)
[![Followers](https://img.shields.io/github/followers/RamonBedin?style=for-the-badge&color=7aa2f7&labelColor=14121d&logo=github&logoColor=white)](https://github.com/RamonBedin?tab=followers)
![Location](https://img.shields.io/badge/Cambé,%20PR%20·%20Brazil-7dcfff?style=for-the-badge&labelColor=14121d&logo=googlemaps&logoColor=white)

</div>

<!-- ============================ FEATURED ============================ -->
<img src="./assets/sections/featured.svg" width="100%" alt="Featured — MCP Game Deck" />

<table>
<tr>
<td width="62%" valign="top">

### [`RamonBedin/mcp-game-deck`](https://github.com/RamonBedin/mcp-game-deck)

**Connect Claude AI to the Unity Editor via MCP.**

An open-source Unity Editor package plus a Tauri desktop app exposing **~268 MCP tools across 41 domains** — GameObject, Prefab, Asset, Animation, UI Toolkit, Scene, and everything in between. A C# MCP server runs inside Unity, a TypeScript proxy bridges to the Agent SDK, and a React/Tauri app provides the chat surface. The point: let an LLM actually *do things* in a Unity project, not just describe them.

**Stack:** `C#` · `TypeScript` · `Rust (Tauri)` · `React` · `MCP`

Solo-built · Active development · MIT

</td>
<td width="38%" align="center" valign="top">

<br/>

[![Repo](https://img.shields.io/badge/View_Repo-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/RamonBedin/mcp-game-deck)

[![Stars](https://img.shields.io/github/stars/RamonBedin/mcp-game-deck?style=flat-square&color=bb9af7&labelColor=14121d)](https://github.com/RamonBedin/mcp-game-deck/stargazers)
[![Issues](https://img.shields.io/github/issues/RamonBedin/mcp-game-deck?style=flat-square&color=ef4444&labelColor=14121d)](https://github.com/RamonBedin/mcp-game-deck/issues)
[![License](https://img.shields.io/github/license/RamonBedin/mcp-game-deck?style=flat-square&color=10b981&labelColor=14121d)](https://github.com/RamonBedin/mcp-game-deck/blob/main/LICENSE)
[![Last Commit](https://img.shields.io/github/last-commit/RamonBedin/mcp-game-deck?style=flat-square&color=7aa2f7&labelColor=14121d)](https://github.com/RamonBedin/mcp-game-deck/commits)

</td>
</tr>
</table>

<!-- ============================ TECH STACK ============================ -->
<img src="./assets/sections/tech.svg" width="100%" alt="Tech Stack" />

<div align="center">

![C#](https://img.shields.io/badge/C%23-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)

![Unity](https://img.shields.io/badge/Unity-000000?style=for-the-badge&logo=unity&logoColor=white)
![.NET](https://img.shields.io/badge/.NET_10-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![Avalonia](https://img.shields.io/badge/Avalonia-8B44AC?style=for-the-badge&logo=avaloniaui&logoColor=white)
![Tauri](https://img.shields.io/badge/Tauri-24C8DB?style=for-the-badge&logo=tauri&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)

![Roslyn](https://img.shields.io/badge/Roslyn-68217A?style=for-the-badge&logo=visualstudio&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)

</div>

<!-- ============================ WHAT I SHIP ============================ -->
<img src="./assets/sections/ship.svg" width="100%" alt="What I Ship" />

| Area | Highlights |
|------|------------|
| 🎮 **Gameplay Systems** | Generic state machines, combat (DOT, debuffs), a 21-skill × 5-level framework, zero-allocation typed event bus (`Subscribe<T>`/`Publish<T>`, no GC), persistence with dirty tracking, object pooling |
| 🦖 **Enemy AI, Encounters & Game Feel** | Data-driven behavior archetypes (pursuit, ranged kiting, telegraphed windups) on one configurable state machine · a shared boss framework with per-fight phase logic · the snappy layer — i-frames, knockback + decay, hitstop, screen shake |
| 🎲 **Deterministic Simulation** | Record / replay for physics-driven outcomes — seeded RNG, no wall-clock or frame-rate coupling, so a recorded run replays bit-for-bit. Built for reproducibility, testing, and audit trails |
| 🔧 **Dev Tooling & Quality** | A suite of Roslyn analyzers with automatic code fixes · Unity Editor tools (rule-based asset validator, cross-repo importer with SHA256 manifests, inline-blame VSIX) · test infra from scratch with CI categorization |
| 🔬 **Automated Code Review** | AI-assisted review workspace over SCM diffs + Jira — applies a living standards library, emits structured PR comments (blocker / question / nit) with exact citations, then re-verifies on the next push |
| 🔌 **Systems & Hardware** | Multi-process architectures over documented JSON contracts · serial-protocol (RS-232) integration daemon ported from an undocumented C++ engine · IPC over Unix Domain Sockets · pluggable persistence (device-backed in prod, local-file in dev) |
| 🚀 **DevOps & Metrics** | Unity batchmode CI on Linux, NUnit XML parsing, merge-blocking status gates · bare-metal Ubuntu + systemd + nginx + Cloudflare Tunnel · DORA & velocity dashboards from SCM + Jira · full Jira ↔ Unity bridge (Flask + React/Forge) |

<!-- ============================ ARCHITECTURE ============================ -->
<img src="./assets/sections/architect.svg" width="100%" alt="How I Architect Systems" />

The pattern I keep reaching for: split a product into **isolated, independently deployable processes** that talk over a documented contract — so one layer crashing can't take the others down, and each ships on its own cadence.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'monospace'}}}%%
flowchart TB
    subgraph procs["isolated processes · independently deployable"]
        direction TB
        R["🎮 Presentation<br/>rendering only"]
        S["🧱 Logic Service<br/>UI + business rules"]
        D["🔌 Device Daemon<br/>I/O only"]
    end

    R <--> S
    S <--> D

    S -.-> PP{{"Persistence Provider"}}
    PP -.->|prod| PROD[("device-backed store")]
    PP -.->|dev / QA| LOCAL[("local file store")]

    classDef proc fill:#1a1726,stroke:#bb9af7,stroke-width:2px,color:#c0caf5;
    classDef store fill:#14121d,stroke:#565f89,color:#a9b1d6;
    classDef prov fill:#1f1b2e,stroke:#7aa2f7,color:#c0caf5;
    class R,S,D proc;
    class PROD,LOCAL store;
    class PP prov;
    style procs fill:#0c0c14,stroke:#bb9af7,color:#c0caf5;
```

- **Contracts over shared binaries** — a documented JSON schema between processes, not a shared DLL you have to lock-step deploy.
- **Runs without hardware** — a provider abstraction swaps the device-backed store for a local file in dev/QA, so the whole stack runs on a laptop.

<!-- ============================ BY THE NUMBERS ============================ -->
<img src="./assets/sections/numbers.svg" width="100%" alt="By the Numbers" />

<div align="center">

<img src="./assets/numbers-panel.svg" width="100%" alt="268 MCP tools · 41 tool domains · 21 abilities · 28 enemy types · 10 milestones" />

</div>

<!-- ============================ CURRENTLY ============================ -->
<img src="./assets/sections/currently.svg" width="100%" alt="Currently" />

- 🦖 Solo-building a Unity **horde-survival roguelike** — milestone-driven (M1–M10), fully data-driven, a 21-ability kit and a 28-enemy roster, headed to Steam
- 🤖 Maintaining **MCP Game Deck** — Unity ↔ Claude AI bridge, ~268 tools and counting
- ⚙️ Shipping production software with **Unity 6 + .NET 10 + Avalonia**
- 🔧 Writing internal tooling that accelerates whole teams — analyzers, validators, CI gates, metrics dashboards
- 🌱 Going deeper on **Unreal Engine** and multiplayer architectures

<!-- ============================ HOW I BUILD ============================ -->
<img src="./assets/sections/build.svg" width="100%" alt="How I Build" />

> *"If a test failed, find the symptom → trace the response → read the source line. Don't speculate, diagnose."*

- **Tooling beats discipline.** A Roslyn analyzer enforcing the rule beats ten review comments asking for the same fix.
- **Design docs before code.** Status, Problem, Proposal, Scope, Risks, Open Questions → spec → tasks.
- **Validate one, then scale.** Get a single enemy fully working before stamping out twenty. A broken pattern copied 28 times is 28 bugs.
- **APIs should be hard to misuse.** `event` over public delegates, `IReadOnlyList` over exposed arrays, guard clauses over silent nulls. The type system is your first reviewer.
- **Isolate what can crash.** UI, business logic, and device I/O each get their own process. One dying shouldn't blind the other two.
- **AI writes, I architect and review.** Agents are great at the diff. The spec, the guardrails, and the "is this actually correct" are still the job.

**On reviews:** three severities — **Request** (must fix), **Question** (intent unclear, author calls it), **Comment** (a nit). Every comment cites the exact line, no praise-padding. Same bar whether the diff came from a teammate or an AI agent.

<!-- ============================ CONNECT ============================ -->
<img src="./assets/sections/connect.svg" width="100%" alt="Let's Connect" />

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ramon-bedin-1579a0225/)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:bedin.ramon@hotmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/RamonBedin)

<br/>

<sub>⚡ Fun fact: my idea of a relaxing weekend is reading `.d.ts` files in `node_modules/@anthropic-ai/claude-agent-sdk/`</sub>

</div>
