<div align="center">

<img src="assets/dual-track-banner.svg" width="100%" alt="Jim Burke (@cptjamestiberiouskirk-pixel) - AI Coding Agent Tooling and Retro Space-Sim Remakes" />

<br />

**Remaking 1986 *Starflight* in Unity and making space games for the browser. Along the way, I wrote the tools I needed to keep coding agents from losing state between sessions or making the same mistake twice.**

[![Play Deep Belt](https://img.shields.io/badge/Play_In_Browser-Deep_Belt-0284c7?style=for-the-badge&logo=googlechrome&logoColor=white)](https://cptjamestiberiouskirk-pixel.github.io/deep-belt/)
[![Starflight Unity 6](https://img.shields.io/badge/Win64_Release-Starflight_v1.4.0-d97706?style=for-the-badge&logo=unity&logoColor=white)](https://github.com/cptjamestiberiouskirk-pixel/starflight-unity-port/releases/latest)
[![Trailmark Plugin](https://img.shields.io/badge/Agent_Memory-Trailmark_v0.6.3-0f766e?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://github.com/cptjamestiberiouskirk-pixel/trailmark/releases/latest)
[![Lessons Learned Plugin](https://img.shields.io/badge/Agent_Guardrails-Lessons_Learned_v0.4.0-4f46e5?style=for-the-badge&logo=git&logoColor=white)](https://github.com/cptjamestiberiouskirk-pixel/lessons-learned/releases/latest)

[Featured Repositories](#featured-repositories) · [Agent-Driven Engineering Loop](#agent-driven-engineering-loop) · [Tech Stack & Tools](#tech-stack--tools)

</div>

---

## Featured Repositories

### Track 1: AI Coding Agent Tooling

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/cptjamestiberiouskirk-pixel/trailmark">trailmark</a></h3>
      <p>
        <a href="https://github.com/cptjamestiberiouskirk-pixel/trailmark/actions/workflows/tests.yml"><img src="https://github.com/cptjamestiberiouskirk-pixel/trailmark/actions/workflows/tests.yml/badge.svg" alt="tests" /></a>
        <img src="https://img.shields.io/badge/Node.js-%3E%3D22-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js >=22" />
        <img src="https://img.shields.io/badge/Agents-Claude_Code_%7C_Codex_%7C_Antigravity-0284c7?style=flat-square" alt="Claude Code, Codex, Antigravity" />
        <img src="https://img.shields.io/badge/License-MIT-22c55e?style=flat-square" alt="MIT License" />
      </p>
      <p>Bounded per-project session handoff memory (<code>&lt;8,500</code> chars) shared across Claude Code, Codex, and Antigravity. Reconciles each note against recent <code>git</code> commits on session start and enforces scoped disk writes under Node's <code>--permission</code> sandbox with zero network traffic.</p>
      <p>
        <a href="https://github.com/cptjamestiberiouskirk-pixel/trailmark"><strong>Repository</strong></a> ·
        <a href="https://github.com/cptjamestiberiouskirk-pixel/trailmark/releases/latest"><strong>Latest Release (v0.6.3)</strong></a> ·
        <a href="https://github.com/cptjamestiberiouskirk-pixel/trailmark/blob/main/MANUAL.md"><strong>Manual</strong></a>
      </p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/cptjamestiberiouskirk-pixel/lessons-learned">lessons-learned</a></h3>
      <p>
        <a href="https://github.com/cptjamestiberiouskirk-pixel/lessons-learned/actions/workflows/tests.yml"><img src="https://github.com/cptjamestiberiouskirk-pixel/lessons-learned/actions/workflows/tests.yml/badge.svg" alt="tests" /></a>
        <img src="https://img.shields.io/badge/Node.js-%3E%3D22-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js >=22" />
        <img src="https://img.shields.io/badge/Agents-Claude_Code_%7C_Codex-4f46e5?style=flat-square" alt="Claude Code and Codex" />
        <img src="https://img.shields.io/badge/License-MIT-22c55e?style=flat-square" alt="MIT License" />
      </p>
      <p>Mistake-prevention plugin for Claude Code, Codex, and <code>AGENTS.md</code>-compatible tools that pairs a structured <code>LESSONS.md</code> log with <code>PLAYBOOK.md</code> pre-task topic checks. Converts recurring review findings into project-local guardrails so coding agents stop repeating past mistakes.</p>
      <p>
        <a href="https://github.com/cptjamestiberiouskirk-pixel/lessons-learned"><strong>Repository</strong></a> ·
        <a href="https://github.com/cptjamestiberiouskirk-pixel/lessons-learned/releases/latest"><strong>Latest Release (v0.4.0)</strong></a> ·
        <a href="https://github.com/cptjamestiberiouskirk-pixel/lessons-learned/blob/main/SECURITY.md"><strong>Security</strong></a>
      </p>
    </td>
  </tr>
</table>

### Track 2: Space Sims & Classic Remakes

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/cptjamestiberiouskirk-pixel/starflight-unity-port">starflight-unity-port</a></h3>
      <p>
        <a href="https://github.com/cptjamestiberiouskirk-pixel/starflight-unity-port/actions/workflows/compile-check.yml"><img src="https://github.com/cptjamestiberiouskirk-pixel/starflight-unity-port/actions/workflows/compile-check.yml/badge.svg" alt="Compile check" /></a>
        <img src="https://img.shields.io/badge/Unity_6-C%23-2563eb?style=flat-square&logo=unity&logoColor=white" alt="Unity 6 C#" />
        <img src="https://img.shields.io/badge/Platform-Windows_x64-0284c7?style=flat-square" alt="Windows x64" />
        <img src="https://img.shields.io/badge/License-Unlicense-64748b?style=flat-square" alt="Unlicense" />
      </p>
      <p>Complete, faithful 3D remake of the 1986 space exploration classic <em>Starflight</em> rebuilt in Unity 6 across all 270 star systems and 811 deterministic planets. Ships with textured vessels and ruins, 15 UI color schemes, custom music and SFX, and 276 automated scene test scenarios.</p>
      <p>
        <a href="https://github.com/cptjamestiberiouskirk-pixel/starflight-unity-port/releases/latest"><strong>Download Win64 (v1.4.0)</strong></a> ·
        <a href="https://github.com/cptjamestiberiouskirk-pixel/starflight-unity-port"><strong>Repository</strong></a> ·
        <a href="https://github.com/cptjamestiberiouskirk-pixel/starflight-unity-port/blob/master/docs/MANUAL.md"><strong>Player's Manual</strong></a>
      </p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/cptjamestiberiouskirk-pixel/deep-belt">deep-belt</a></h3>
      <p>
        <a href="https://github.com/cptjamestiberiouskirk-pixel/deep-belt/actions/workflows/ci.yml"><img src="https://github.com/cptjamestiberiouskirk-pixel/deep-belt/actions/workflows/ci.yml/badge.svg" alt="CI" /></a>
        <img src="https://img.shields.io/badge/TypeScript-React_19-3178c6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript and React 19" />
        <img src="https://img.shields.io/badge/Vite-Playwright-646cff?style=flat-square&logo=vite&logoColor=white" alt="Vite and Playwright" />
        <img src="https://img.shields.io/badge/License-MIT-22c55e?style=flat-square" alt="MIT License" />
      </p>
      <p>Self-contained browser space mining sandbox set in the Harrow system. Pilot the Ferrier mining frigate, tune mining laser frequencies to asteroid seams, dock at Harrow Station to trade ore and fit ship modules, and verify gameplay via headless Playwright runs.</p>
      <p>
        <a href="https://cptjamestiberiouskirk-pixel.github.io/deep-belt/"><strong>Play Live in Browser</strong></a> ·
        <a href="https://github.com/cptjamestiberiouskirk-pixel/deep-belt"><strong>Repository</strong></a>
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/cptjamestiberiouskirk-pixel/starflight-junior-crew-public">starflight-junior-crew-public</a></h3>
      <p>
        <img src="https://img.shields.io/badge/TypeScript-React_19-3178c6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript and React 19" />
        <img src="https://img.shields.io/badge/3D-Three.js-0f172a?style=flat-square&logo=threedotjs&logoColor=white" alt="Three.js" />
        <img src="https://img.shields.io/badge/Status-Source--Available_Preview-d97706?style=flat-square" alt="Source-Available Preview" />
        <img src="https://img.shields.io/badge/License-Personal_Use-b45309?style=flat-square" alt="Source-Available Personal-Use License" />
      </p>
      <p>Single-player space exploration RPG inspired by 1986 <em>Starflight</em> with painted cartoon scenery, voiced crew and alien encounters, orbital science surveys, and surface rover expeditions. Published as a source-available preview for personal play and code study.</p>
      <p>
        <a href="https://github.com/cptjamestiberiouskirk-pixel/starflight-junior-crew-public"><strong>Repository</strong></a> ·
        <a href="https://github.com/cptjamestiberiouskirk-pixel/starflight-junior-crew-public/blob/main/PLAYER_GUIDE.md"><strong>Player Guide</strong></a> ·
        <a href="https://github.com/cptjamestiberiouskirk-pixel/starflight-junior-crew-public/blob/main/LICENSE.md"><strong>License</strong></a>
      </p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/cptjamestiberiouskirk-pixel/starflight-dispatch-voices">starflight-dispatch-voices</a></h3>
      <p>
        <img src="https://img.shields.io/badge/Audio-MP3_44.1kHz_Mono-0284c7?style=flat-square" alt="MP3 44.1kHz Mono" />
        <img src="https://img.shields.io/badge/Clips-1%2C524_Lines-0f766e?style=flat-square" alt="1,524 Voice Clips" />
        <img src="https://img.shields.io/badge/Index-FNV--1a_32--bit-4f46e5?style=flat-square" alt="FNV-1a 32-bit Hash" />
        <img src="https://img.shields.io/badge/License-Personal_Use-b45309?style=flat-square" alt="Source-Available Personal-Use" />
      </p>
      <p>Streaming voice-pack repository serving 552 alien comm lines (<code>aliens/&lt;id&gt;.mp3</code>) and 972 bridge crew banter clips (<code>crew/&lt;hash&gt;.mp3</code>) on demand so remake game downloads stay small. Crew recordings resolve directly from spoken text via 8-hex UTF-8 FNV-1a 32-bit hashes.</p>
      <p>
        <a href="https://github.com/cptjamestiberiouskirk-pixel/starflight-dispatch-voices"><strong>Repository</strong></a>
      </p>
    </td>
  </tr>
</table>

---

## Agent-Driven Engineering Loop

Both agent plugins grew out of working on the game repos above, so new sessions in Claude Code, Codex, and Antigravity pick up where the last one stopped instead of forgetting past decisions or reintroducing old bugs across hundreds of pull requests.

```mermaid
flowchart LR
    A["Session Start (Claude Code / Codex / Antigravity)"] --> B["Trailmark Handoff (<8,500 chars + git diff)"]
    B --> C["Playbook Lookup (PLAYBOOK.md -> LESSONS.md)"]
    C --> D["Game & Tooling Commits + Headless Verification"]
    D --> E["Sandboxed Checkpoint & New Lesson Capture"]
    E --> A
```

- **Bounded Session Continuity ([trailmark](https://github.com/cptjamestiberiouskirk-pixel/trailmark))**: Every session opens with a compact handoff note reconciled against `git` commits made since the note was written, and updates stay locked inside the project memory folder via `node --permission`.
- **Project-Local Mistake Memory ([lessons-learned](https://github.com/cptjamestiberiouskirk-pixel/lessons-learned))**: Recurring review findings and subtle platform edge cases become indexed entries in `LESSONS.md` and `PLAYBOOK.md`, checked before agents edit build scripts, shaders, or save formats.
- **Deterministic Game Verification**: Pairing persistent agent context with headless Unity playthrough harnesses (`starflight-unity-port`, 1,513 checks across 276 scenarios) and browser Playwright test suites (`deep-belt`) keeps gameplay mechanics faithful across refactors.

---

## Tech Stack & Tools

<div align="center">

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![C# / Unity 6](https://img.shields.io/badge/C%23_%2F_Unity_6-1E293B?style=for-the-badge&logo=unity&logoColor=white)
![React](https://img.shields.io/badge/React_19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Three.js](https://img.shields.io/badge/Three.js-0F172A?style=for-the-badge&logo=threedotjs&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js_22%2B-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge&logo=playwright&logoColor=white)
![PowerShell 7](https://img.shields.io/badge/PowerShell_7-5391FE?style=for-the-badge&logo=powershell&logoColor=white)
![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=for-the-badge&logo=anthropic&logoColor=white)
![Codex](https://img.shields.io/badge/Codex-10A37F?style=for-the-badge&logo=openai&logoColor=white)
![Antigravity](https://img.shields.io/badge/Antigravity-4285F4?style=for-the-badge&logo=google&logoColor=white)

</div>
