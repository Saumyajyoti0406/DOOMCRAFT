# 🎮 DOOMCRAFT

> A browser-based first-person shooter built entirely with **Three.js** — no game engine, no install, just open and play.

---

## 📸 Overview

DOOMCRAFT is a wave-based arena FPS running in a single HTML file. Fight through endless waves of armed bots inside a dark tactical arena. Earn coins, unlock guns, level up, and survive as long as you can.

---

## 🚀 How to Run

### Option 1 — Double Click (Recommended)
1. Extract the zip
2. Double-click **`PLAY.bat`**
3. Game opens fullscreen in Microsoft Edge — no install needed

> Works on any **Windows 10 / 11** PC. Edge is already installed by default.

### Option 2 — Open Directly in Browser
1. Open `doomcraft.html` in Chrome, Edge, or Firefox
2. Press **F11** for fullscreen

---

## 🎮 Controls

| Key / Input | Action |
|---|---|
| `W A S D` | Move |
| `Shift + W` | Sprint (drains stamina) |
| `Space` | Jump |
| `Mouse Drag` | Look / Aim |
| `Left Click` | Shoot |
| `R` | Reload |
| `G` | Open Armory (shop) |
| `1` `2` `3` `4` | Switch gun |
| `ESC` | Pause / Resume |
| `F11` | Toggle fullscreen |

> **Tip:** Click the game window once to enable pointer lock — this gives smooth mouse aiming without needing to hold the button.

---

## 💀 Damage System

Bullets deal different damage depending on where they hit:

| Hit Zone | Damage |
|---|---|
| 🔴 Head | **-50 HP** |
| 🟠 Body | **-30 HP** |
| 🟡 Legs | **-10 HP** |

---

## 🔫 Guns

| Gun | Cost | Damage | Fire Rate | Ammo | Mode | Notes |
|---|---|---|---|---|---|---|
| **Pistol** | Free | 25 | Medium | 12 | Semi | Starter weapon |
| **Shotgun** | 200 coins | 18×6 | Slow | 6 | Semi | 6 pellets, devastating close range |
| **SMG** | 400 coins | 14 | Very Fast | 30 | **Full Auto** | Hold to spray |
| **Sniper** | 700 coins | 90 | Very Slow | 5 | Semi | Near one-shot on headshot |

Unlock guns in the **Armory** using coins earned from kills. Coins carry over between deaths.

---

## 👾 Enemy Types

| Enemy | HP | Speed | Behavior |
|---|---|---|---|
| **Grunt** | 100 | Fast | Rushes you, shoots at medium range |
| **Soldier** | 100 | Medium | Accurate shooter, strafes at range |
| **Heavy** | 100 | Slow | High damage, slow fire rate, tanky |

Enemies have **3 AI states:**
- **Shoot** — at medium range, they strafe sideways and fire at you
- **Charge** — when close, they switch to melee
- **Chase** — if you're far, they close the gap

---

## 💰 Economy

- Kill enemies → earn **coins** + **XP**
- Coins are dropped on the ground as glowing pickups — walk over them to collect
- **Health packs** (red cross) drop randomly on kills — walk over to heal **+30 HP**
- Coins persist between deaths — grind coins then buy better guns

| Enemy | Coins Dropped | XP Gained |
|---|---|---|
| Grunt | 15 + 10 (pickup) | 40 |
| Soldier | 30 + 10 (pickup) | 80 |
| Heavy | 60 + 10 (pickup) | 150 |

---

## 📈 Progression

- Kill enemies to earn **XP**
- Reach **300 XP × current level** to level up
- Level Up banner flashes on screen
- Waves get harder every round — more enemies, more heavies

---

## ⏸️ Pause Menu

Press **ESC** during gameplay to pause. The pause screen shows:
- Current wave, level, score and coins
- Your HP and equipped gun
- Options to **Resume**, open **Armory**, or **Quit to Menu**

Your coins are saved when you quit to menu.

---

## 🏗️ Technical Details

| Property | Value |
|---|---|
| Engine | [Three.js r128](https://threejs.org) |
| Renderer | WebGL (hardware accelerated) |
| Tone Mapping | Reinhard (exposure 0.6) |
| Shadows | PCF Soft Shadow Maps |
| Lighting | Dynamic point lights with pulse animation |
| Hit Detection | Raycasting against invisible hitbox meshes |
| File Size | ~50 KB (single HTML file) |
| Dependencies | Three.js via CDN (internet required on first load) |

### File Structure

```
DOOMCRAFT/
├── doomcraft.html   # Entire game — HTML + CSS + JS in one file
├── PLAY.bat         # Windows launcher (opens Edge in app mode)
└── README.md        # This file
```

---

## 🌐 Offline Play

The game loads **Three.js from a CDN** on first run. To play fully offline:

1. Download Three.js: https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js
2. Save it as `three.min.js` in the same folder as `doomcraft.html`
3. Open `doomcraft.html` and change this line:
```html
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js">
```
to:
```html
<script src="three.min.js">
```

---

## 🛠️ Development

The entire game is contained in `doomcraft.html`. Key sections inside the `<script>` tag:

| Section | What it does |
|---|---|
| `GLOBALS` | All game state variables declared at top |
| `buildRoom()` | Constructs the arena geometry and collision boxes |
| `buildLighting()` | Places all point lights with dynamic pulse data |
| `buildBot(type)` | Builds a humanoid enemy mesh from primitives |
| `rebuildGunModel()` | Constructs the first-person gun viewmodel |
| `attachHitboxes(rec)` | Adds invisible head/body/leg hitbox meshes |
| `shoot()` | Raycasts from camera center, applies zone damage |
| `spawnDrop(x,z,type)` | Creates coin or health pack pickup |
| `openShop()` | Renders the gun shop UI dynamically |
| `pauseGame() / resumeGame()` | Freezes/unfreezes game loop |
| `animate()` | Main game loop — movement, AI, bullets, drops |

---

## 📝 License

Built for fun. Free to use, modify, and share.

---

*Made with [Three.js](https://threejs.org)*
