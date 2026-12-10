# Bridge Rush ⚔️🌉

**A 3D action runner built in Unity:** run across the collapsing bridges of *DragonBack*, a dangerous mountain region, and fight your way out with jumps, rolls and sword strikes.

<p align="center">
  <img src="docs/gameplay.gif" alt="Bridge Rush gameplay" width="720">
</p>

> Classic runners only let you dodge. In Bridge Rush you also **fight**: some obstacles can be smashed with your sword, others must be jumped, rolled under or avoided, and one wrong move against a mutant ends the run.

---

## 🎮 Gameplay

The character (**EG**, a sword-wielding warrior) runs forward automatically; you control *how* she survives.

| Key | Action |
|---|---|
| `A` / `D` | Move left / right |
| `Space` | Jump |
| `Left Shift` | Roll |
| `Left Click` | Sword attack |

**Health:** 3 lives. Hitting a breakable object or falling off the bridge costs 1 life; touching a **mutant** is instant game over.

### Obstacles & enemies

| Obstacle | How to deal with it | On contact |
|---|---|---|
| Breakable objects | Smash with the sword | −1 life |
| **Mutants** | Kill with the sword or avoid | **Game over** |
| Barbed wooden fences | Can't be broken, dodge sideways | −1 life |
| Low bridges | Roll underneath | −1 life (with fall animation) |
| Sandbag piles | Jump over | Blocks the path |

### Structure
**Main menu → tutorial level → 5 levels of increasing obstacle density → victory screen**, with a game-over screen and per-level score tracking.

<p align="center">
  <img src="docs/menu.png" alt="Bridge Rush main menu" width="600">
</p>

---

## 🛠️ Technical Highlights

- **Sword combat:** an attack-timed hitbox breaks objects into procedurally generated cube fragments and spawns blood droplets when a mutant is killed
- **Movement:** raycast-based ground checks for jumping, collider resizing for rolling under obstacles, Unity Input System for controls
- **Game state across scenes:** persistent `GameManager` that tracks lives and restores player settings between levels; `ScoreManager` keeps per-scene scores
- **Audio:** per-action sound effects (jump, roll, attack, death, fall) and per-scene music without restarts between levels
- **Animation:** Mixamo character with jump / roll / attack / death / fall animations driven by an Animator controller

**Built with:** Unity 6 (6000.0.42f1) · C# · Unity Input System · TextMesh Pro · Mixamo

---

## ▶️ Play

Download the latest Windows build from **[Releases](https://github.com/enessehirli1/BridgeRush/releases/latest)**, unzip it and run `Bridge Rush.exe` (Windows 10/11, x64).

## 🧩 Opening the Project in Unity

This repository contains the game's own code, scenes and settings. **Third-party assets are not redistributed here** (see credits). To open the project in Unity 6000.0.42f1, import them from their original sources into the same folders:

| Folder | Source |
|---|---|
| `Assets/Miximo/` | Mixamo character + animations (jump, roll, melee slash, death, fall, run) |
| `Assets/LowPolyBarriersPackFree/` | Unity Asset Store #201810 |
| `Assets/GVOZDY/` | Unity Asset Store #297797 |
| `Assets/Sinister_Heart/` | Unity Asset Store #271887 |
| `Assets/TerrainSampleAssets/` | Unity Terrain Sample Asset Pack |
| `Assets/SFX/`, `Assets/Fonts/` | Sound effects, music and fonts |

## 📁 Project Layout

```
Assets/
├── Scripts/     # Gameplay code (movement, combat, game & score managers, audio)
├── Scenes/      # Menu, Level01–06, Ending, Lost
├── Miximo/      # Character animations
└── ...          # Third-party assets (see credits)
```

## 🙏 Credits

- Character & animations: [Mixamo](https://www.mixamo.com)
- Low Poly Barriers Pack (Free), Unity Asset Store #201810: fences and sandbags
- Wooden Double Door Front Handle Entrance, Unity Asset Store #297797: level transition doors
- Photoscanned Stone Wall Textures 4-Pack, Unity Asset Store #271887: bridge and mountain surfaces
- Unity Terrain Sample Assets

Developed by **Enes Şehirli** as a project for a university computer games course (2025).
