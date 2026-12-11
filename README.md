# James / JaySpiffy

**I build ambitious local-first creative production studios and game-development automation — mostly solo, with AI as a force multiplier.**

[![Sponsor JaySpiffy](https://img.shields.io/badge/GitHub%20Sponsors-Support%20the%20work-ea4aaa?style=for-the-badge&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/JaySpiffy) [![Game Asset Store on itch.io](https://img.shields.io/badge/itch.io-Game%20Asset%20Store-FA5C5C?style=for-the-badge&logo=itchdotio&logoColor=white)](https://jayspiffy.itch.io/)

I like taking ideas that normally need a full team — multi-track voice & storyboard studios, end-to-end 2D game-asset suites, automated game testing, local GPU pipelines — and seeing how far one builder can push them with disciplined, evidence-gated AI-assisted engineering.

I care less about generating lots of code and more about making the result **testable, reproducible, recoverable, and genuinely useful**.

---

## Flagship Open-Source Studios

### 1. [Draft to Take](https://github.com/JaySpiffy/draft-to-take) — Local AI Script-to-Audio & Storyboard Studio
[![Release](https://img.shields.io/github/v/release/JaySpiffy/draft-to-take?label=Latest&color=2563eb)](https://github.com/JaySpiffy/draft-to-take/releases/latest)
[![License: Apache-2.0](https://img.shields.io/badge/App%20Source-Apache%202.0-blue.svg)](https://github.com/JaySpiffy/draft-to-take/blob/main/LICENSE)
[![Runtime: Windows Installer | Docker](https://img.shields.io/badge/Runtime-Windows%20Installer%20%7C%20Docker-0f766e.svg)](https://github.com/JaySpiffy/draft-to-take#quick-start)
[![Stars](https://img.shields.io/github/stars/JaySpiffy/draft-to-take?style=social)](https://github.com/JaySpiffy/draft-to-take)

<table>
  <tr>
    <td width="50%"><a href="https://github.com/JaySpiffy/draft-to-take"><img src="https://raw.githubusercontent.com/JaySpiffy/draft-to-take/main/screenshots/01-script-canvas.png" alt="Draft to Take Script Canvas"/></a><br/><sub><b>Script Canvas — Cast, Direct &amp; Review Takes</b></sub></td>
    <td width="50%"><a href="https://github.com/JaySpiffy/draft-to-take"><img src="https://raw.githubusercontent.com/JaySpiffy/draft-to-take/main/screenshots/02-script-canvas-timeline.png" alt="Draft to Take Multi-Track Timeline"/></a><br/><sub><b>Embedded Multi-Track Timeline &amp; Storyboard</b></sub></td>
  </tr>
</table>

Subscription-free local production studio that turns scripts, chapters, speeches, or raw recordings into finished multi-speaker scenes on a single consumer GPU:
- **Script Canvas & Local Transcription:** Author multi-speaker scripts, audiobooks, and speeches with inline `[[SFX]]` / `[[AMBIENCE]]` / `[[MUSIC]]` cues — or turn multi-speaker recordings into editable drafts locally via **Whisper Large v3 Turbo** + **SpeechBrain**.
- **Voice Design, Cloning & Emotion Direction:** Prepare clean source clips, synthesize original voices (**OmniVoice** / **Qwen3-TTS**), render expressive **IndexTTS2** takes, and auto-detect per-line delivery vectors with **Qwen3-8B**.
- **Cast & World + Visual Storyboard:** Keep visual continuity across actors, locations, props, and styles, attach still artwork or local motion shots, and mix alongside **MOSS-SFX** and **ACE-Step 1.5** music lanes.
- **Standalone Windows Installer & Docker:** Ships with a dockerless Windows Setup wizard (secondary-drive model storage, in-app **Model Manager**, and SHA-256 verified updates) plus a full Docker Compose stack.

---

### 2. [Game Asset Studio](https://github.com/JaySpiffy/GameAssetStudio) — Local 2D & 2.5D Game Asset Production Suite
[![Release](https://img.shields.io/github/v/release/JaySpiffy/GameAssetStudio?label=Latest&color=2563eb)](https://github.com/JaySpiffy/GameAssetStudio/releases/latest)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://github.com/JaySpiffy/GameAssetStudio/blob/main/LICENSE)
[![Exports: Godot 4 | Unity | LDtk | Tiled](https://img.shields.io/badge/Exports-Godot%204%20%7C%20Unity%20%7C%20LDtk%20%7C%20Tiled-478cbf.svg)](https://github.com/JaySpiffy/GameAssetStudio)
[![MCP Tools: 126](https://img.shields.io/badge/MCP%20Tools-126%20Stdio-blueviolet.svg)](https://github.com/JaySpiffy/GameAssetStudio)
[![Stars](https://img.shields.io/github/stars/JaySpiffy/GameAssetStudio?style=social)](https://github.com/JaySpiffy/GameAssetStudio)

<a href="https://github.com/JaySpiffy/GameAssetStudio"><img src="https://raw.githubusercontent.com/JaySpiffy/GameAssetStudio/main/docs/evidence/slice18_ui_redesign/01_create_hub_hero_and_cards.png" alt="Game Asset Studio Create Hub"/></a>

<table>
  <tr>
    <td align="center"><a href="https://github.com/JaySpiffy/GameAssetStudio"><img src="https://raw.githubusercontent.com/JaySpiffy/GameAssetStudio/main/docs/evidence/slice9b/moss_knight_walk_e.gif" width="150" alt="Wan 2.2 Walk Cycle"/></a><br/><sub><b>Wan 2.2 Walk Cycle</b></sub></td>
    <td align="center"><a href="https://github.com/JaySpiffy/GameAssetStudio"><img src="https://raw.githubusercontent.com/JaySpiffy/GameAssetStudio/main/docs/evidence/slice9b/moss_knight_attack_e.gif" width="150" alt="Lunge Strike Sheet"/></a><br/><sub><b>Lunge Strike Sheet</b></sub></td>
    <td align="center"><a href="https://github.com/JaySpiffy/GameAssetStudio"><img src="https://raw.githubusercontent.com/JaySpiffy/GameAssetStudio/main/docs/evidence/slice9b/iron_boar_walk_e.gif" width="150" alt="Quadruped Stride"/></a><br/><sub><b>Quadruped Stride</b></sub></td>
    <td align="center"><a href="https://github.com/JaySpiffy/GameAssetStudio"><img src="https://raw.githubusercontent.com/JaySpiffy/GameAssetStudio/main/docs/evidence/slice9b/storm_owl_idle_e.gif" width="150" alt="Flying Creature Loop"/></a><br/><sub><b>Flying Creature Loop</b></sub></td>
  </tr>
</table>

End-to-end local 2D & 2.5D game asset production suite — going far beyond raw square PNGs to deliver engine-ready sprites, animations, tilesets, lighting maps, UI kits, and game audio with zero API quotas:
- **Characters, 4/8-Dir Turnarounds & Modular 2D Bone Rigs:** Text-to-sprite (**Qwen-Image-2512**), GPU **BiRefNet** RGBA cutouts, OKLab palette-locked pixel grids, 11-pose fighting/RPG kits (**Qwen-Image-Edit-2511**), `2dir`/`4dir`/`8dir` turnarounds, and hierarchical 2D skeletal rigs with swappable equipment slots.
- **Wan 2.2 14B Animations, Worlds & 47-Tile Autotiles:** Multi-keyframe `4–48` frame sprite & VFX animations with constant-scale registration and foot-slide/seam QA, plus orthographic seamless terrain, **47-tile blob / isometric / side-scroller autotiles**, parallax backdrops, and interactive scene assembly.
- **Refine Workbench, HUD Builder & 2D PBR Lighting:** Non-destructive 20-step undo/redo pixel workbench, 9-slice UI kit & responsive HUD layout editor, and OpenGL `+Y` normal / roughness / emissive map synthesis with live multi-light preview.
- **Audio Studio, Engine Live-Sync & 126 MCP Tools:** VRAM-managed SFX, emotional VO, and **ACE-Step 1.5** music loops synced to animation frames; direct exports & live-sync for **Godot 4**, **Unity**, **LDtk**, **Tiled**, and **Aseprite**; plus a zero-dependency **126-tool MCP server** (`studio_mcp`) for Claude Code, Cursor, Codex, and Antigravity, with automatic RTX 30/40 (`GGUF`/`FP8`) and RTX 50 Blackwell (`NVFP4`) GPU scaling.

---

## Private R&D: Game-Development Systems & Automation

Alongside my public open-source releases, my private Unreal research focuses on reusable strategy-game architecture and development tooling: persistent campaign/tactical state hand-offs, deterministic simulation, automated-player missions, real input testing, visual QA/oracles, save/reload proof, and evidence-gated AI-assisted development.

The long-term goal is to make future games cheaper and faster to build by reusing the hard infrastructure instead of starting from zero each time.

**Important:** sponsorship supports my original development work, tooling, research, documentation, and rights-cleared projects. I do not sell access to third-party IP, copyrighted game assets, or private proprietary content.

---

## How I Work

- **AI-assisted, not AI-unchecked** — generated work still has to survive contract tests, review, and real dogfooding.
- **Evidence over claims** — if I say something works, I back it with a reproducible run or automated check.
- **Reusable systems** — solve the hard problem once, then carry that infrastructure into the next project.
- **Local-first where practical** — your voices, art assets, and creative projects stay on your own machine unless you choose otherwise.
- **Build in public when I can** — failed approaches and rough edges are part of the process, not something to hide.

## Support the Work

If you enjoy using these studios or following the experiments, [GitHub Sponsors](https://github.com/sponsors/JaySpiffy) is the easiest way to support ongoing development.

Sponsorship helps cover development time, GPU testing hardware, storage/build infrastructure, release engineering, documentation, and turning internal R&D into polished open-source tools where licensing allows it.

If you need ready-to-use art for a game, [browse my asset packs on itch.io](https://jayspiffy.itch.io/). I make them with Game Asset Studio, and buying a pack is another way to support my work.

There is **no requirement to sponsor** to use any of my open-source projects — a star, useful bug report, demo share, or telling somebody who might find a tool helpful genuinely means a lot too.

More detail: [SUPPORT.md](SUPPORT.md)
