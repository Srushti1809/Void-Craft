# ◈ VOID CRAFT — AR Voxel World

> **Build. Destroy. Explore. In a Holographic Universe.**

A browser-based AR/VR-inspired voxel building game built entirely in HTML, CSS, and JavaScript using Three.js. Inspired by Minecraft — reimagined as a neon holographic world. No downloads, no installs, no setup. Just open and play.

---

## 🚀 Getting Started

### Requirements
- [Visual Studio Code](https://code.visualstudio.com/)
- [Live Server Extension](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) (by Ritwick Dey)
- A modern browser (Chrome or Edge recommended)

### How to Run
1. Download `voxel-ar-world.html`
2. Open the file in VS Code
3. Right-click anywhere in the editor → **Open with Live Server**
4. The game opens in your browser automatically
5. Click **◈ ENTER VOID ◈** on the title screen
6. Your mouse locks to the screen — you're now inside the Void!

> **Tip:** If your mouse doesn't lock, click anywhere on the game canvas first. Press `Escape` to release and re-lock at any time.

---

## 🎮 Controls

### Movement (Fly Mode)
| Key | Action |
|-----|--------|
| `W` | Fly forward |
| `S` | Fly backward |
| `A` | Strafe left |
| `D` | Strafe right |
| `Space` | Fly up |
| `Left Shift` | Fly down |
| `Mouse` | Look around (full 360°) |

### Building
| Input | Action |
|-------|--------|
| `Left Mouse Button` | Destroy the targeted block |
| `Right Mouse Button` | Place a block on the targeted surface |
| `1` – `7` | Select block type from hotbar |
| Click hotbar slot | Select block type with mouse |

### System
| Key | Action |
|-----|--------|
| `Escape` | Release / re-lock mouse pointer |
| `F` | Toggle flashlight (teal spotlight) |

---

## 🧱 Block Types

There are **7 unique block types**, each with distinct visual properties:

| Key | Block | Color | Special Property |
|-----|-------|-------|-----------------|
| `1` | 🟢 TERRA | Green | Standard surface block |
| `2` | 🔵 CRYSTAL | Teal | Semi-transparent, animated pulsing glow |
| `3` | 🟠 PLASMA | Orange | Warm emissive light, animated intensity |
| `4` | 🟣 VOID | Deep purple | Semi-transparent, dark matter aesthetic |
| `5` | 🟡 SOLAR | Yellow | Bright energy block |
| `6` | ⚫ IRON | Grey-blue | Metallic sheen, high reflectivity |
| `7` | ⚪ SNOW | White | Matte, found naturally at mountain peaks |

> **Crystal** and **Void** blocks are partially see-through and look stunning when used together.  
> **Crystal** blocks pulse with a living glow — brighter at night.

---

## 🌍 World & Terrain

### Procedural Generation
The world is generated fresh every time you start using **multi-octave value noise**, producing a realistic landscape with:

- Flat grassy lowlands (Terra blocks)
- Rocky mid-elevation hills (Iron/Stone blocks)
- Snow-capped mountain peaks (Snow blocks)
- Underground stone layers (Iron blocks)
- Random **crystal vein** deposits scattered underground
- **Lava pockets** of Plasma blocks near the bedrock layer

### World Size
The starting world is **32×32 blocks** wide with variable terrain height up to ~14 blocks. The world height range is 0–80 (you can build up to 80 blocks high).

### Holographic Aesthetic
- Neon teal **scan-line overlay** across the entire screen
- **AR corner bracket** decorations framing the view
- **Floating star field** made of glowing teal points
- Wireframe-style holographic trees scattered across the landscape

---

## 🌗 Day / Night Cycle

The world has a full **real-time day/night cycle**:

| Time | Effect |
|------|--------|
| **Day** | Blue-tinted sunlight, brighter ambient, clear sky |
| **Sunset / Sunrise** | Warm orange-gold light transitions |
| **Night** | Dark sky, stars visible, Crystal blocks glow brightly |

- The **day bar** at the top center of the HUD shows the current time of day
- A full cycle completes in approximately **100 seconds**
- Use the **flashlight** (`F`) at night to illuminate your builds

---

## 🖥️ HUD Guide

```
┌──────────────────────────────────────────────────────────────┐
│  ┌──                   ◈ VOID CRAFT ◈              ──┐       │
│  │          [════════ DAY/NIGHT BAR ════════]         │       │
│  │                                                    │       │
│  POS  12, 14, -8                                             │
│  BLOCKS  1024                                                │
│  TIME  DAY                              WASD  MOVE          │
│  FPS  60                                SPACE FLY UP        │
│                                         SHIFT FLY DOWN      │
│                          [ + ]          LMB   DESTROY       │
│                      (crosshair)        RMB   PLACE         │
│                                         F     FLASHLIGHT    │
│                                         ESC   PAUSE         │
│                                                              │
│  └──                                                  ──┘   │
│     [ TERRA ][ CRYSTAL ][ PLASMA ][ VOID ][ SOLAR ][ IRON ][ SNOW ] │
└──────────────────────────────────────────────────────────────┘
```

| HUD Element | Description |
|---|---|
| Day/Night Bar (top-center) | Visual indicator of current time in the cycle |
| POS | Your current X, Y, Z coordinates in the world |
| BLOCKS | Total number of blocks currently in the world |
| TIME | Shows DAY or NIGHT based on sun position |
| FPS | Live frame rate counter |
| Crosshair | Teal crosshair — targeted block is highlighted with a glowing outline |
| Block Palette (bottom) | Hotbar showing all 7 block types — active slot glows |
| AR Mode indicator (bottom-right) | Pulsing "◈ AR MODE ACTIVE" status label |

---

## ✨ AR/VR Features

- **Holographic HUD** with animated corner brackets and scan-line overlay
- **Glowing block highlight** — the block you're looking at gets a teal wireframe outline
- **Animated emissive blocks** — Crystal and Void blocks pulse with living light
- **Dynamic sky** — color shifts smoothly from deep space blue to warm day tones
- **Exponential fog** — creates atmospheric depth and limits the visible horizon
- **Flashlight mode** — a teal spotlight follows your view direction at night
- **Floating particle stars** — 3,000 glowing teal stars fill the sky
- **Glitch title effect** — the title screen glitches like a corrupted hologram
- **Expanding ring animation** — pulsing AR scan rings on the title screen

---

## 🏗️ Building Tips

- **Scout first** — fly high before building to get a bird's-eye view of the terrain
- **Crystal towers** look spectacular at night when the glow is most visible
- **Void blocks** make dramatic underground rooms — semi-transparent with a purple aura
- **Combine Crystal + Void** for a futuristic glowing cave effect
- **Plasma blocks** act as light sources — embed them in walls for ambient illumination
- **Iron blocks** are great for industrial-style structures with metallic sheen
- You **cannot place a block** where your camera is currently positioned
- The targeted block is always shown with a **glowing teal wireframe** box — aim carefully before placing or destroying

---

## 🛠️ Technical Details

| Property | Value |
|---|---|
| Engine | Three.js r128 |
| Rendering | WebGL (via Three.js) |
| Terrain | Multi-octave value noise (manual implementation) |
| Lighting | Directional sun + ambient + point flashlight |
| Shadows | PCFSoft shadow maps |
| File size | Single `.html` file (~18KB) |
| Dependencies | Three.js (CDN), Google Fonts (CDN) |
| Resolution | Adaptive — fills browser window |
| Block rendering | Shared geometry, per-type materials |

### Performance Tips
- Use **Chrome or Edge** for best WebGL performance
- The world renders all blocks simultaneously — very large builds may reduce FPS
- Lowering your browser zoom level increases the render resolution

---

## 📁 File Structure

```
voxel-ar-world.html     ← The entire game (HTML + CSS + JS, single file)
README.md               ← This file
```

---

## 🔮 Future Ideas

- Multiplayer building via WebSockets
- Save / load world to `localStorage`
- More block types (Water, Neon, Lava flow)
- Inventory system with limited block counts
- Enemy creatures that spawn at night
- Crafting system
- WebXR support for true VR headset play
- Procedural dungeons underground
- Biome system (desert, ocean, tundra)
- Day-cycle-aware music and ambient sounds

---

*Built with Three.js · No frameworks · No build tools · Just open and build.*
