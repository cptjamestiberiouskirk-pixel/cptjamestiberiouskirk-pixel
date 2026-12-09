<div align="center">

<img src="assets/dual-track-banner.svg" width="100%" alt="Jim Burke (@cptjamestiberiouskirk-pixel) - AI Coding Agent Tooling and Retro Space-Sim Remakes" />

<br />

**Remaking 1986 *Starflight* in Unity and making space games for the browser. Along the way, I wrote the tools I needed to keep coding agents from losing state between sessions or making the same mistake twice.**

[![Play Deep Belt](assets/badges/cta-deep-belt.svg)](https://cptjamestiberiouskirk-pixel.github.io/deep-belt/)
[![Starflight Unity 6](assets/badges/cta-starflight-unity.svg)](https://github.com/cptjamestiberiouskirk-pixel/starflight-unity-port/releases/latest)
[![Trailmark Plugin](assets/badges/cta-trailmark.svg)](https://github.com/cptjamestiberiouskirk-pixel/trailmark/releases/latest)
[![Lessons Learned Plugin](assets/badges/cta-lessons-learned.svg)](https://github.com/cptjamestiberiouskirk-pixel/lessons-learned/releases/latest)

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
        <img src="assets/badges/node-22.svg" alt="Node.js >=22" />
        <img src="assets/badges/agents-all.svg" alt="Claude Code, Codex, Antigravity" />
        <img src="assets/badges/license-mit.svg" alt="MIT License" />
      </p>
      <p>Shared per-repo handoff notes for Claude Code, Codex, and Antigravity, with no daemon, npm dependencies, or extra model calls. Parallel sessions and worktrees run full checkpoints or quick patches (<code>mark-done</code>, <code>add-decision</code>, <code>set-next</code>) without clobbering each other's lines, search via BM25 + recency <code>recall</code>, run <code>trailmark</code> (<code>install</code>, <code>init</code>, <code>doctor</code>), and write under Node's permission model.</p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/cptjamestiberiouskirk-pixel/lessons-learned">lessons-learned</a></h3>
      <p>
        <a href="https://github.com/cptjamestiberiouskirk-pixel/lessons-learned/actions/workflows/tests.yml"><img src="https://github.com/cptjamestiberiouskirk-pixel/lessons-learned/actions/workflows/tests.yml/badge.svg" alt="tests" /></a>
        <img src="assets/badges/node-22.svg" alt="Node.js >=22" />
        <img src="assets/badges/agents-all.svg" alt="Claude Code, Codex, Antigravity" />
        <img src="assets/badges/license-mit.svg" alt="MIT License" />
      </p>
      <p>A lessons log (<code>LESSONS.md</code>), playbook (<code>PLAYBOOK.md</code>), and lookup gate for Claude Code, Codex, Antigravity, and repo-file agents. Holds edits and commits until applicable rules are recorded by number, tracks <code>Enforced by</code> tests and hooks, surfaces promotion leads and unlogged corrections on request (<code>--review</code>, <code>--recent</code>), checks rules in CI (<code>--doctor</code>), and never executes untrusted repo scripts.</p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <a href="https://github.com/cptjamestiberiouskirk-pixel/trailmark"><strong>Repository</strong></a> ·
      <a href="https://github.com/cptjamestiberiouskirk-pixel/trailmark/releases/latest"><strong>Latest Release (v0.6.3)</strong></a> ·
      <a href="https://github.com/cptjamestiberiouskirk-pixel/trailmark/blob/main/MANUAL.md"><strong>Manual</strong></a>
    </td>
    <td width="50%">
      <a href="https://github.com/cptjamestiberiouskirk-pixel/lessons-learned"><strong>Repository</strong></a> ·
      <a href="https://github.com/cptjamestiberiouskirk-pixel/lessons-learned/releases/latest"><strong>Latest Release (v0.7.0)</strong></a> ·
      <a href="https://github.com/cptjamestiberiouskirk-pixel/lessons-learned/blob/main/SECURITY.md"><strong>Security</strong></a>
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
        <img src="assets/badges/unity6-csharp.svg" alt="Unity 6 C#" />
        <img src="assets/badges/platform-win64.svg" alt="Windows x64" />
        <img src="assets/badges/license-unlicense.svg" alt="Unlicense" />
      </p>
      <p>A 3D remake of 1986 <em>Starflight</em> in Unity 6 across all 270 star systems and 811 deterministic planets. Covers all 96/96 roadmap items from the original game and its code, with GPU planet shaders, 3D ships and lifeforms, 15 UI color schemes, custom audio, and a headless play-mode test harness (276 scenarios on v1.4.0; 307 on master).</p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/cptjamestiberiouskirk-pixel/deep-belt">deep-belt</a></h3>
      <p>
        <a href="https://github.com/cptjamestiberiouskirk-pixel/deep-belt/actions/workflows/ci.yml"><img src="https://github.com/cptjamestiberiouskirk-pixel/deep-belt/actions/workflows/ci.yml/badge.svg" alt="CI" /></a>
        <img src="assets/badges/ts-react19.svg" alt="TypeScript and React 19" />
        <img src="assets/badges/vite-playwright.svg" alt="Vite and Playwright" />
        <img src="assets/badges/license-mit.svg" alt="MIT License" />
      </p>
      <p>A self-contained 2D browser space mining and industrial sandbox built with TypeScript and React 19. Tune mining lasers to rock frequencies, walk 9 station terminals, move up through 7 ship hulls, build automated outposts, jump to Vael, and run the 3-stage Cinder Rift. Tested in Chromium with 408 Playwright tests in CI (667 defined with opt-in probes).</p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <a href="https://github.com/cptjamestiberiouskirk-pixel/starflight-unity-port/releases/latest"><strong>Download Win64 (v1.4.0)</strong></a> ·
      <a href="https://github.com/cptjamestiberiouskirk-pixel/starflight-unity-port"><strong>Repository</strong></a> ·
      <a href="https://github.com/cptjamestiberiouskirk-pixel/starflight-unity-port/blob/master/docs/MANUAL.md"><strong>Player's Manual</strong></a>
    </td>
    <td width="50%">
      <a href="https://cptjamestiberiouskirk-pixel.github.io/deep-belt/"><strong>Play Live in Browser</strong></a> ·
      <a href="https://github.com/cptjamestiberiouskirk-pixel/deep-belt"><strong>Repository</strong></a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/cptjamestiberiouskirk-pixel/starflight-junior-crew-public">starflight-junior-crew-public</a></h3>
      <p>
        <img src="assets/badges/ts-react19.svg" alt="TypeScript and React 19" />
        <img src="assets/badges/threejs-3d.svg" alt="Three.js" />
        <img src="assets/badges/status-preview.svg" alt="Source-Available Preview" />
        <img src="assets/badges/license-personal.svg" alt="Source-Available Personal-Use License" />
      </p>
      <p>A space exploration RPG inspired by 1986 <em>Starflight</em>, with 75 animated portraits across 5 species, 6 bridge posts, 3,672 ship hull masters, Kepler orbits, streamed voice comms, and surface rover expeditions. Source-available preview for personal play; see LICENSE.md.</p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/cptjamestiberiouskirk-pixel/starflight-dispatch-voices">starflight-dispatch-voices</a></h3>
      <p>
        <img src="assets/badges/audio-mp3.svg" alt="MP3 44.1kHz Mono" />
        <img src="assets/badges/clips-1524.svg" alt="1,524 Voice Clips" />
        <img src="assets/badges/index-fnv1a.svg" alt="FNV-1a 32-bit Hash" />
        <img src="assets/badges/license-personal.svg" alt="Source-Available Personal-Use" />
      </p>
      <p>Zero-manifest voice pack for <em>Starflight: Junior Crew</em>, holding 1,524 MP3 clips (552 alien and captain comm lines by ID plus 972 bridge banter lines addressed by the 32-bit FNV-1a UTF-8 hash of their text) streamed via Web Audio with two 40-entry LRU caches.</p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <a href="https://github.com/cptjamestiberiouskirk-pixel/starflight-junior-crew-public"><strong>Repository</strong></a> ·
      <a href="https://github.com/cptjamestiberiouskirk-pixel/starflight-junior-crew-public/blob/main/PLAYER_GUIDE.md"><strong>Player Guide</strong></a> ·
      <a href="https://github.com/cptjamestiberiouskirk-pixel/starflight-junior-crew-public/blob/main/LICENSE.md"><strong>License</strong></a>
    </td>
    <td width="50%">
      <a href="https://github.com/cptjamestiberiouskirk-pixel/starflight-dispatch-voices"><strong>Repository</strong></a> ·
      <a href="https://github.com/cptjamestiberiouskirk-pixel/starflight-dispatch-voices/blob/main/ATTRIBUTION.md"><strong>Attribution</strong></a> ·
      <a href="https://github.com/cptjamestiberiouskirk-pixel/starflight-dispatch-voices/blob/main/LICENSE.md"><strong>License</strong></a>
    </td>
  </tr>
</table>

---

## How the Tools and Games Fit Together

Both agent plugins grew out of working on the game repos above, so new sessions in Claude Code, Codex, and Antigravity pick up where the last one stopped instead of forgetting past decisions or reintroducing old bugs across hundreds of pull requests.

<p align="center">
  <img src="assets/workflow-architecture.svg" width="100%" alt="Animated five-stage closed-loop agent workflow: Session Start injects Trailmark handoff and commits, PreToolUse Lessons Gate enforces numeric rule checks, Automated Game and CLI Tests validate changes, PostToolUse Lint and Context Watches monitor progress, and Sandboxed Checkpoints feed back into the next session" />
</p>

- **Session handoffs ([trailmark](https://github.com/cptjamestiberiouskirk-pixel/trailmark)):** Claude Code, Codex, and Antigravity share one version-checked handoff per repo without clobbering each other's lines across full rewrites and quick patches (`mark-done`, `add-decision`, `set-next`). Sessions start with the note plus commits made since the handoff's `HEAD`, search past work with BM25 + recency `recall`, get checkpoint reminders at milestones, before reboots, and before auto-compaction (with post-compaction hand-back in Claude Code and Antigravity), and run writes inside the memory folder under Node's permission model.
- **Lessons and rules ([lessons-learned](https://github.com/cptjamestiberiouskirk-pixel/lessons-learned)):** When an agent makes a mistake, the fix and its root cause go into `LESSONS.md` (with optional `Enforced by` links to tests or hooks). Lessons seen twice move into `PLAYBOOK.md`, hooks gate edits and commits on a numeric `--checked` record, the review skill surfaces promotion leads and unlogged user corrections without executing repo scripts, and `--doctor` checks rule health in CI.
- **Automated game tests:** Test suites keep mechanics working during agent refactors: 276 test scenarios (1,513 checks on v1.4.0; 307 on master) in Unity for `starflight-unity-port`, 408 Playwright browser tests in CI (667 defined with opt-in probes) for `deep-belt`, and 65,572 assertions across 49 suites for `starflight-junior-crew-public`.

---

## Tech Stack & Tools

<div align="center">

![TypeScript](assets/badges/stack-typescript.svg)
![C# / Unity 6](assets/badges/stack-unity.svg)
![React 19](assets/badges/stack-react.svg)
![Three.js](assets/badges/stack-threejs.svg)
![Node.js 22+](assets/badges/stack-nodejs.svg)
![Vite](assets/badges/stack-vite.svg)
![Playwright](assets/badges/stack-playwright.svg)
![PowerShell 7](assets/badges/stack-pwsh.svg)
![Claude Code](assets/badges/stack-claude.svg)
![Codex](assets/badges/stack-codex.svg)
![Antigravity](assets/badges/stack-antigravity.svg)

</div>
