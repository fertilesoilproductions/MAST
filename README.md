# MAST — Modular Asset Staging Tool

MAST is a free Unity editor extension by **Fertile Soil Productions** for staging
modular assets: snap prefabs to a grid, build against the faces of placed models,
paint materials with a full undo journal, scatter surface detail with the greeble
tool, randomize props, and bake the result into clean merged prefabs.

MAST is a free tool with no restrictions, made to give new creators a hand up.

![Building a grid-based scene with MAST — terrain and fences placed from the prefab palette](docs/images/mast-main.png)

## Features

- **Grid placement** — draw single, draw continuous, and area-fill tools with a
  movable, hideable grid. The grid can follow a holder object anywhere: move,
  rotate, or scale the holder and every placement behavior follows, at any angle.
- **Cell-accurate occupancy** — placed models claim the grid cells their actual
  geometry fills, so pieces can't be placed inside each other by accident.
  Point at a placed model to build against its faces without moving the grid;
  hold SHIFT to deliberately embed a piece into an occupied cell.
- **Greeble tool** — snap surface detail to an even lattice across any flat face
  of a placed model, at any angle.
- **Material painter** — paint, restore, and replace-all-instances, backed by a
  persistent journal that always knows what to put back.
- **Randomizer** — per-placement random rotation, scale, position, and weighted
  prefab replacement, fully previewed before you click.
- **Finalizing tools** — a four-step Prefab Creator wizard for turning model
  folders into MAST-ready prefabs, per-material mesh merging, prefab material
  replacement, and an assembly creator for kit-bashing placed pieces into
  reusable prefabs.
- **Fully rebindable hotkeys** — any key, any combination of SHIFT/CTRL/ALT.

![The greeble tool snapping posts to a lattice across the face of a placed model](docs/images/mast-greeble.png)
*The greeble tool: point at any face, and surface details snap to an even lattice across it.*

| Placement, occupancy, and greeble settings | The finalizing tools |
| :---: | :---: |
| ![The Settings tab](docs/images/mast-settings.png) | ![Merge Meshes and Replace Materials windows](docs/images/mast-tools.png) |

## Requirements

- **Unity 6.0 LTS or newer** (the project in this repository is set up for
  Unity 6000.4).
- Works under **URP and the Built-in Render Pipeline** — MAST detects the active
  pipeline and adapts its editor materials automatically. No third-party
  dependencies.

## Getting started

1. Open the project in Unity (or copy `Assets/FSP/MAST` into your own project).
2. Open the tool: **Tools → MAST → Open MAST Window**.
3. On the Build tab, load a prefab folder into the palette — the included
   Modular Pixel Forest pack provides ready-made content to try — pick a prefab,
   and place it on the grid in the Scene view.

The full **[User Manual](docs/MANUAL.md)** covers every tool and setting.

## What's in this repository

| Path | Contents |
| --- | --- |
| `Assets/FSP/MAST/` | The tool itself — editor scripts, window stylesheet and materials, toolbar icons, demo scene |
| `Assets/FSP/Modular Pixel Forest/` | A free FSP asset pack, included as sample content |
| `Assets/Addons/` | Small standalone editor utilities: Delete Hidden Objects, SceneShot |
| `docs/` | User manual, migration record, design docs |

More FSP model kits (Modular Terrain 2.0, Minigolf, and friends) are available
on [itch.io](https://fertile-soil-productions.itch.io/) — they are not part of
this repository.

### MAST source layout (`Assets/FSP/MAST/Scripts/`)

- **`Building/`** — grid + holder space, placement, occupancy system, the scene
  tools' logic (draw/erase/greeble/randomize), visualizer, palette backend
- **`Painting/`** — material painting, the paint journal, material palette
- **`EditorUI/`** — the MAST window and its tabs (UI Toolkit), per-tool scene
  event handlers, hotkeys, tool state
- **`Tools/`** — the Prefab Creator, Merge Meshes, Replace Materials, and
  Assembly Creator windows and their headless operations
- **`Settings/`** — ScriptableObject-backed settings, persisted per user in
  `UserSettings/MASTSettings.asset`

All tool code lives in the editor-only `FSP.MAST.Scripts` assembly.

## Documentation

- [docs/WHATS-NEW-2.0.md](docs/WHATS-NEW-2.0.md) — what's new in MAST 2.0
- [docs/MANUAL.md](docs/MANUAL.md) — the user manual
- [CHANGELOG.md](CHANGELOG.md) — notable changes per release, back to v1.1
- [docs/UNITY6-MIGRATION.md](docs/UNITY6-MIGRATION.md) — the Unity 6 migration
  record and overhaul roadmap

## Contributing

Bug reports and pull requests are welcome — as long as changes stay within the
original vision, they will be implemented with attribution. MAST is MIT
licensed; the included Modular Pixel Forest models remain © Fertile Soil
Productions and are provided as sample content.

## Links

- Instructions: <https://www.fertilesoilproductions.com/mast>
- itch.io (MAST and models): <https://fertile-soil-productions.itch.io/>
- Community forum: <https://fertile-soil-productions.itch.io/mast/community>
- Discord: <https://discord.gg/eMKJ5U5>
- Patreon: <https://www.patreon.com/fertilesoilproductions>
