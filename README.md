# FRONTLINE
### WWII Squad Combat — Eastern Front 1943

A Three.js + Electron squad shooter inspired by Enlisted. Fight through 3 waves of enemy infantry and armor, then capture the objective.

---

## Download
**[→ Download on itch.io](https://mr-pythoneer.itch.io/frontline-wwii)**  
Mac (Apple Silicon) · No install required — just open the DMG

---

## Controls

| Key | Action |
|-----|--------|
| `WASD` | Move |
| `Mouse` | Aim |
| `LMB` | Fire |
| `R` | Reload |
| `Shift` | Sprint |
| `Ctrl` | Crouch |
| `F` | Prone |
| `Z` | Scope / Zoom |
| `1` | Mosin-Nagant (bolt-action rifle) |
| `2` | PPSh-41 (full-auto SMG) |
| `G` | Hold to cook grenade, release to throw |
| `Q` | Call artillery strike |
| `Esc` | Pause |

---

## Features
- **3 enemy waves** — 12 → 15 → 18 soldiers, each harder than the last
- **Enemy Panzer tank** — spawns on Wave 2, survives small arms — use grenades or artillery
- **Squad AI** — 3 allied soldiers follow you, suppress enemies, and help capture the objective
- **Capture point** — survive all 3 waves then hold Point A to win
- **Grenades** — cookable fuse, physics arc, explosion radius damage
- **Artillery** — 3 charges, 6 shells rain down on your crosshair position
- **Scope** — bolt-action becomes a sniper rifle at 18° FOV
- **Procedural audio** — gunshots, explosions, ambient distant battle sounds via Web Audio API
- **ACES filmic tonemapping** — cinematic color grading
- **Procedural terrain** — fBm heightmap with vertex color blending
- **Dynamic environment** — burning barrels with flickering lights, barbed wire, trenches, ruined buildings

---

## Build from Source

```bash
git clone https://github.com/Mr-Pythoneer/frontline-wwii.git
cd frontline-wwii
npm install
npm start          # run in dev
npm run build      # build Mac arm64 DMG → dist/
```

Requires Node.js 18+ and macOS (Apple Silicon).

---

## Stack
- **Three.js r134** — rendering, terrain, shadows, particles
- **Electron 28** — native Mac wrapper, pointer lock
- **Web Audio API** — procedural gun sounds
- **electron-builder** — DMG packaging
