# MAST 2.0 — User Manual

**MAST (Modular Asset Staging Tool)** by Fertile Soil Productions

- Itch.io: [https://fertile-soil-productions.itch.io/](https://fertile-soil-productions.itch.io/)  
- Patreon: [https://www.patreon.com/fertilesoilproductions](https://www.patreon.com/fertilesoilproductions)

---

## Description

MAST is a custom editor for Unity, primarily intended for staging 3D modular assets, and is very useful for making scenes and levels that are based off of a grid. Instead of having to drag a prefab into the scene, then manually move, rotate, and flip it, MAST provides a simple interface that lets you do all of the above before ever placing the item in your scene.

MAST includes a fully customizable grid that can be raised or lowered at the click of a button (and can follow a moved, rotated, or even scaled holder object), cell-accurate overlap detection so pieces can't be placed inside each other by accident, placement against the faces of already-placed models, a material painter with a full undo journal, a greeble tool for surface detail, and a robust randomizer for varying props.

Since MAST works with prefabs, there is no limit to what can be placed, including game-ready objects with internal logic components. MAST can also merge static meshes at any time for efficiency at runtime. Everything you do is in the editor and can be managed like any other GameObject.

**Compatibility:** Unity 6.0 LTS and newer. URP is the default render pipeline; the Built-in pipeline is detected and supported automatically.

---

## Setup

Make sure MAST is within your project's `Assets` folder. MAST will be located within the **FSP** (Fertile Soil Productions) folder, alongside any FSP modular kits you have installed.

To open the MAST editor window, click **Tools \> MAST \> Open MAST Window**, then dock the window where you wish. The window has four tabs: **Build**, **Paint**, **Settings**, and **Tools**.

MAST saves its settings per user, per project, in `UserSettings/MASTSettings.asset`. You never need to back these up before updating MAST — updates cannot overwrite them, and version control ignores them by default.

---

## Quick Start

1. Open the MAST window (**Tools \> MAST \> Open MAST Window**) and select the **Build** tab.  
2. Click the **Load from Folder** button (bottom of the toolbar) and choose a folder containing your prefabs. MAST loads the folder and all of its subfolders and renders a thumbnail palette.  
3. Click a prefab in the palette. The grid appears and a ghost of the prefab follows your mouse in the Scene view, snapping to the grid.  
4. Click to place. Press **Space** to rotate the ghost, **F** to flip it, **Shift+W / Shift+S** to move the grid up and down a level, and **ESC** to deselect.  
5. Point at a placed model to build against its faces — the ghost snaps to the empty cell against the face under your pointer, so you can stack and extend without ever moving the grid.

---

## Preparing Your Own Assets for Use in MAST

All models must be converted to prefabs before they will be recognized, and MAST loads all prefabs from a project folder, including subfolders, so organize them accordingly.

To create prefabs from plain model files the easy way, use MAST's **Prefab Creator** (Tools tab) — a four-step wizard that extracts and consolidates materials, links them to saved assets, and generates ready-to-place prefabs. See the Tools section below.

Optionally, add the **MAST Prefab Settings** component to your prefabs to control per-prefab placement behavior (see the component reference near the end of this manual). The Tools tab has a one-click button that adds it to every prefab in a folder.

---

## The Build Tab

### The Toolbar

From top to bottom:

- **Grid Up / Grid Toggle / Grid Down** — show or hide the grid and change its level. The current level shows in the button tooltips.  
- **Grid Snap (magnet)** — toggle snapping. With snap off, placement is free-form (this also affects the Greeble tool — see below).  
- **Hide Above** — hides every placed prefab whose pivot sits above the current grid level (plus an offset you can set in Settings \> GUI \> View). Move the grid up and down to walk through the floors of your building. Nothing is written into your scene — it uses the editor's scene-visibility system.  
- **Draw tools** — Draw Single, Draw Continuous, Paint Area, Randomizer, Greeble, and Eraser. Selecting the active tool again (or pressing its hotkey again) turns it off. Turning a tool off also deselects the palette item.  
- **Rotate / Flip** with axis toggles — rotate and flip the ghost before placing, or any selected object in the scene after placing. Rotate defaults to the Y axis, flip to the X axis.  
- **Load from Folder** — choose the folder your prefabs live in.

### Palette and Placing

Click an item in the palette to select it; click it a second time (or press **ESC**) to deselect. The folder dropdown above the palette is a full tree of the loaded folder — every folder is clickable, and choosing a parent folder shows everything beneath it. The palette column count is adjustable with the slider at the bottom, and **Shift \+ scrollwheel** in the Scene view cycles through the palette without leaving the scene.

With a prefab selected, the ghost follows your pointer, snapping to the nearest grid cell. Click to place. The prefab stays selected so you can place it again until you deselect it or choose another.

### The Draw Tools

- **Draw Single** — one placement per click.  
- **Draw Continuous** — hold the mouse button and sweep to place a trail of prefabs, one per grid cell. The tool never places on top of pieces from its own sweep — move the pointer off a piece and back on to build on it.  
- **Paint Area** — drag out a rectangle and MAST fills it. Prefabs with **Paint Area Stretch** enabled (in their MAST Prefab Settings) stretch to cover the whole area as one piece; others tile it cell by cell. Tiled fills skip occupied cells (hold **SHIFT** to paint over anything).  
- **Randomizer** — like Draw Single, but each placement randomizes rotation, scale, position, and optionally swaps in other prefabs from the same replacement group. The ghost previews exactly what you will get. Press **X** to roll a new random seed. Configure it in Settings \> Placement \> Randomizer, or per prefab in MAST Prefab Settings.  
- **Greeble** — surface-detail placement. See its own section below.  
- **Eraser** — outlines the placed model under your pointer in red; click to delete it, or hold and drag to erase everything you sweep over. Dragging only erases models you move onto deliberately — it never chain-deletes the models revealed behind an erased one.

### Building Against Faces

With occupancy enabled (it is by default), pointing at an already-placed model targets the empty cell against the face under your pointer — stack pieces on top of each other or build outward from a wall without moving the grid. Toggle: Settings \> Placement \> Occupancy \> **Place Against Faces**.

### Occupancy — Why You Can't Place Inside Things

Every placed model claims the grid cells its actual geometry fills (not its bounding box — an L-shaped piece only claims the cells of the L). When a placement would overlap claimed cells, the ghost gets a red outline and the click is refused.

- **Allow Overlap** (per prefab, in MAST Prefab Settings) opts a prefab out: it never blocks anything, nothing blocks it, placement passes straight through it to the grid, and face-placement ignores it. Use it for decorations meant to share cells — flowers, rocks, scattered props.  
- **SHIFT** overrides occupancy for a single placement. What SHIFT does is configurable (Settings \> Placement \> Occupancy \> **SHIFT Placement**):  
  - **Place inside pointed cell** (default): the piece embeds into the cell of the model under your pointer — point at a fence post at any height and the rail drops right into its cell. Aim at the thing, not the grid.  
  - **Place on Grid**: occupancy is ignored entirely and the piece targets the grid plane, as if nothing were placed.  
- **Show Occupancy Cells** draws the cells the current placement claims (green \= free, red \= blocked) so you can always see what the system sees.  
- **Cell Claim Margin** sets how deep geometry must reach into a cell to claim it (default 15%) — pieces that merely touch a neighboring cell's boundary don't occupy it.  
- **Enable Occupancy** is the master switch if you'd rather build without any of it.

Prefabs that use the **Placement Raycast** (see below) ignore occupancy entirely — they are free-form surface placements by design.

### The MAST Holder and the Grid

Everything you place becomes a child of a **MAST\_Holder** GameObject (created automatically on first placement, or assign your own in Settings \> Placement \> Placement Destination). The grid is a plane of the holder's local space: move, rotate, or scale the holder and the grid — and every placement behavior — follows live, at any angle. The holder's scale multiplies the grid unit sizes, so a holder scaled 2× gives 2×-sized cells and the placed prefabs scale to match.

**Rotate With Holder** (Settings \> Placement \> Rotation, off by default) controls piece orientation on a rotated holder: on, pieces square up with the tilted grid; off, they keep their world rotation — props stay upright — while still snapping to the rotated grid's cells.

### Position Offsets and the Placement Raycast

- If you need to place models at a height that does not match the grid, set a position offset — per prefab in MAST Prefab Settings, or globally in Settings \> Placement \> Offset (the global values can override the per- prefab ones with the Override toggle).  
- The **Placement Raycast** (per prefab, or global with override) casts a ray from the grid position in a direction you choose and places the model on whatever surface it hits — ideal for trees, rocks, and props that should sit on uneven ground, ceilings, or walls.

---

## The Greeble Tool

The greeble tool places surface detail — vents, pipes, panels, trim — on the *faces* of placed models, at any angle, without touching the grid.

Point at any placed model: MAST finds the flat face under your pointer (connected, coplanar geometry — no colliders needed) and outlines it. The ghost snaps to an even lattice of points across the face:

- **Divisions** (Settings \> Placement \> Greeble) sets how many snap points per axis, spaced evenly between the face edges: 1 \= the center, 2 \= 33% and 66%, 3 \= 25% / 50% / 75%, and so on.  
- **Outward Axis** chooses which axis of the prefab points away from the surface (default **Y+**, for pieces modeled sitting on the ground plane).  
- **Space** (the rotate hotkey) spins the piece around the face's normal.  
- Turn **Grid Snap** off and the greeble places freely anywhere on the face instead of snapping to the lattice.

Greebles ignore occupancy in both directions: they place into cells other models occupy, and they never block other placements afterward.

---

## The Paint Tab

The Paint tab works like the Build tab, but its palette holds **materials** (load a folder of materials with the same Load button).

- **Paint Material** — hover any face of a placed model to preview the selected material on it; click (or drag across faces) to apply.  
- **Restore Material** — puts back exactly what a face had before MAST painted it. MAST keeps a persistent **paint journal** of every material it applies — which renderer, which slot, what was there before — that survives recompiles, editor restarts, and scene reopens. Restore never touches material overrides you made yourself, and repainting a slot keeps the original from before the first paint.  
- **Replace All Instances** (paint bucket) — click any face and every instance of that face's material across the same MAST Holder is swapped for the palette selection, as one undo step. This works on placed instances only — prefab assets are never modified (that's the Replace Materials tool's job, in the Tools tab).

---

## The Settings Tab

Settings apply instantly and save automatically to `UserSettings/MASTSettings.asset` (per user, per project — safe from MAST updates and out of version control).

- **Placement** — placement destination (holder), the occupancy group (master switch, face placement, cell display, SHIFT behavior, claim margin), greeble divisions and outward axis, position offset, rotation step and Rotate With Holder, placement raycast, and the randomizer's rotation/scale/flip/position ranges. The Override toggles let the global values win over each prefab's own MAST Prefab Settings.  
- **GUI** — toolbar position and scale, **Icon Color** (retints all toolbar icons to light and dark versions of any color you pick), palette background color, thumbnail size, thumbnail camera pitch/yaw, thumbnail light pitch/yaw/color and ambient color, grid unit sizes, grid line counts and colors, the grid's layer, and the Hide Above offset.  
- **Hotkeys** — every MAST action can be bound to any key with any combination of SHIFT, CTRL, and ALT. Matching is exact: SHIFT+W fires only while shift alone is held. Unity already uses certain keys (like Q/W/E/R/T/Y for its own tools), so choose with care.

### Default Hotkeys

| Action | Key |
| :---- | :---- |
| Draw Single tool | Shift+D |
| Draw Continuous tool | Shift+C |
| Paint Area tool | Shift+P |
| Randomizer tool | Shift+X |
| Eraser tool | Shift+E |
| Greeble tool | Shift+G |
| Hide Prefabs Above | Shift+H |
| New random seed | X |
| Toggle grid | G |
| Move grid up / down | Shift+W / Shift+S |
| Deselect (prefab or material) | ESC |
| Rotate | Space |
| Flip | F |
| Paint Material tool | Shift+M |
| Restore Material tool | Shift+R |

Hotkeys work while the Scene view or the MAST window has focus.

---

## The Tools Tab

- **Prefab Creator** — the four-step wizard that turns a folder of models into MAST-ready prefabs:  
  1. **Find Models** — choose the folder containing your model files.  
  2. **Organize Materials** — rename materials, merge Blender's `.001` duplicates with one click, and consolidate materials by giving them the same new name.  
  3. **Link Materials** — the consolidated materials are saved as assets in a `Materials` subfolder; substitute any of them for existing project materials here.  
  4. **Create Prefabs** — choose mesh merging (merge all, merge children, or keep the hierarchy), colliders, an empty parent, and optional mesh modifiers baked into every mesh (position/rotation/scale and vertex welding), then generate the prefabs. Load the output folder straight into the palette.  
- **Add MAST Script to Prefabs** — adds the MAST Prefab Settings component to every prefab in a folder.  
- **Merge Meshes** — merges a placed group's meshes with per-material control: merge into the main mesh, split into a separate prefab per material, or delete a material's geometry entirely, with edge handling (keep / soften / harden), UV-safe vertex welding, and a collider option. The result is saved as a prefab with embedded meshes and placed in the scene; the source object is disabled, not destroyed.  
- **Replace Materials** — pick a prefab folder, see every unique material its prefabs use, choose replacements, and rewrite the prefabs in place. (For placed instances, use the Paint tab's Replace All Instances.)  
- **Assembly Creator** — turn a selection of placed pieces into one reusable prefab. Choose which piece is the anchor (it becomes the origin), optionally align everything to the anchor's rotation, and optionally replace the originals with an instance of the new assembly in place — one undo step restores them. Painted materials and per-piece tweaks carry into the assembly.  
- **Remove MAST Components** — strips the MAST Prefab Settings component from a placed hierarchy (select the parent first). Use it on final scenes if you want them free of editor-only components.

---

## The MAST Prefab Settings Component

Add this component to a prefab to control how MAST places it:

- **Allow Overlap** — this prefab neither blocks other placements nor gets blocked; placement passes through it to the grid. For decorations that share cells. (Off by default: prefabs are solid.)  
- **Offset Position** — placement offset relative to the grid position.  
- **Rotation Step** — degrees per press of the rotate key, per axis.  
- **Paint Area Stretch** — stretch this prefab across a painted area instead of tiling it.  
- **Placement Raycast** — place on surfaces hit by a ray instead of at grid height (with direction and start offset).  
- **Randomizer** — per-prefab randomization ranges and the weighted replacement group settings.  
- **Include in Merge** — whether Merge Meshes includes this prefab.

Prefabs without the component behave as solid, non-randomized, grid-snapped pieces.

---

- **Itch.io:** [https://fertile-soil-productions.itch.io/](https://fertile-soil-productions.itch.io/)  
- **Steam:** [https://store.steampowered.com/search/?publisher=Keith%20Fox](https://store.steampowered.com/search/?publisher=Keith%20Fox)  
- **YouTube:** [https://www.youtube.com/@keithatfertilesoilproducti5559](https://www.youtube.com/@keithatfertilesoilproducti5559)  
- **Discord:** [https://discord.gg/eMKJ5U5](https://discord.gg/eMKJ5U5)  
- **X:** [https://x.com/SoilFertile](https://x.com/SoilFertile)