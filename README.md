<div align="center">

<img src="assets/dual-track-banner.svg" width="100%" alt="Jim Burke (@cptjamestiberiouskirk-pixel) - AI Coding Agent Tooling and Retro Space-Sim Remakes" />

<br />

**Remaking 1986 *Starflight* in Unity and making space games for the browser. Along the way, I wrote the tools I needed to keep coding agents from losing state between sessions or making the same mistake twice.**

[![Play Deep Belt](https://img.shields.io/badge/Play_In_Browser-Deep_Belt-0284c7?style=for-the-badge&logo=googlechrome&logoColor=white)](https://cptjamestiberiouskirk-pixel.github.io/deep-belt/)
[![Starflight Unity 6](https://img.shields.io/badge/Win64_Release-Starflight_v1.4.0-d97706?style=for-the-badge&logo=unity&logoColor=white)](https://github.com/cptjamestiberiouskirk-pixel/starflight-unity-port/releases/latest)
[![Trailmark Plugin](https://img.shields.io/badge/Agent_Memory-Trailmark_v0.6.3-0f766e?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://github.com/cptjamestiberiouskirk-pixel/trailmark/releases/latest)
[![Lessons Learned Plugin](https://img.shields.io/badge/Agent_Guardrails-Lessons_Learned_v0.5.0-4f46e5?style=for-the-badge&logo=git&logoColor=white)](https://github.com/cptjamestiberiouskirk-pixel/lessons-learned/releases/latest)

[Featured Repositories](#featured-repositories) · [How the Tools and Games Fit Together](#how-the-tools-and-games-fit-together) · [Tech Stack & Tools](#tech-stack--tools)

</div>

---

## Featured Repositories

### Coding Agent Tools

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
      <p>Shared per-repo handoff notes across Claude Code, Codex, and Antigravity. Parallel sessions and worktrees share state without overwriting each other's lines, hooks ask for checkpoints before reboots (and before auto-compaction in Claude Code and Antigravity, with state handed back afterwards), and writes run under Node's permission model with no network access.</p>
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
      <p>A lessons log (<code>LESSONS.md</code>), playbook (<code>PLAYBOOK.md</code>), and lookup gate for Claude Code, Codex, and repo-file agents. Blocks edits and commits until applicable rules are recorded by number, lints rules and budgets after edits or in CI, and hardens reads against untrusted repo paths.</p>
      <p>
        <a href="https://github.com/cptjamestiberiouskirk-pixel/lessons-learned"><strong>Repository</strong></a> ·
        <a href="https://github.com/cptjamestiberiouskirk-pixel/lessons-learned/releases/latest"><strong>Latest Release (v0.5.0)</strong></a> ·
        <a href="https://github.com/cptjamestiberiouskirk-pixel/lessons-learned/blob/main/SECURITY.md"><strong>Security</strong></a>
      </p>
    </td>
  </tr>
</table>

### Space Games & Remakes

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
      <p>A 3D remake of 1986 <em>Starflight</em> in Unity 6 across all 270 star systems and 811 deterministic planets. Covers all 96/96 roadmap items from the original game and its code, with GPU planet shaders, 3D ships and lifeforms, 15 dark/light UI color schemes, custom audio, and a headless play-mode test harness (276 scenarios and 1,513 checks on v1.4.0; 307 scenarios on master).</p>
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
      <p>A self-contained 2D browser space mining and industrial sandbox built with TypeScript and React 19. Tune lasers to rock frequencies, walk 9 station terminals, move up through 7 hulls, build outposts, jump to Vael, and run the 3-stage Cinder Rift. Tested in Chromium with 408 Playwright tests in CI (571 defined with opt-in probes).</p>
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
      <p>A space exploration RPG inspired by 1986 <em>Starflight</em>, with 75 animated portraits across 5 species, 6 unique bridge posts, 3,672 ship hull masters, Kepler orbits, streamed voice comms, and surface rover expeditions. Source-available preview for personal play; see LICENSE.md.</p>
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
      <p>Zero-manifest voice repository for <em>Starflight: Junior Crew</em>: 552 alien and captain comm lines by ID plus 972 bridge banter clips addressed by the 32-bit FNV-1a UTF-8 hash of their text, streamed via Web Audio with two 40-entry LRU caches.</p>
      <p>
        <a href="https://github.com/cptjamestiberiouskirk-pixel/starflight-dispatch-voices"><strong>Repository</strong></a>
      </p>
    </td>
  </tr>
</table>

---

## How the Tools and Games Fit Together

Both agent plugins grew out of working on the game repos above, so new sessions in Claude Code, Codex, and Antigravity pick up where the last one stopped instead of forgetting past decisions or reintroducing old bugs across hundreds of pull requests.

```mermaid
flowchart LR
    A["Session Start"] --> B["Trailmark Handoff (<8,500 chars + commits)"]
    B --> C["Lessons Gate (--checked record)"]
    C --> D["Code Changes & Automated Tests"]
    D --> E["Checkpoint & Log Lessons"]
    E --> A
```

- **Session handoffs ([trailmark](https://github.com/cptjamestiberiouskirk-pixel/trailmark)):** Claude Code, Codex, and Antigravity share one version-checked handoff per repo without clobbering each other's lines. Sessions start with the note plus commits made since the handoff's `HEAD`, get checkpoint reminders at milestones and before reboots (plus pre-compaction prompts and post-compaction hand-back in Claude Code and Antigravity), and run writes inside the memory folder under Node's permission model.
- **Lessons and rules ([lessons-learned](https://github.com/cptjamestiberiouskirk-pixel/lessons-learned)):** When an agent makes a mistake, the fix and its root cause go into `LESSONS.md`. Lessons seen twice move into `PLAYBOOK.md`, hooks gate edits and commits on a numeric `--checked` record, and `--doctor` checks rule health in CI.
- **Automated game tests:** Test suites keep mechanics working during agent refactors: 276 test scenarios (1,513 checks on v1.4.0) in Unity for `starflight-unity-port`, 408 Playwright browser tests in CI (571 defined with opt-in probes) for `deep-belt`, and 65,572 assertions across 49 suites for `starflight-junior-crew-public`.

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
