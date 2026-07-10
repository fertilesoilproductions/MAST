# What's New in MAST 2.0

MAST 2.0 is the biggest release in the tool's history: a full modernization
for Unity 6, a redesigned core, and a set of new systems that change how you
build. Here's the tour — the [User Manual](MANUAL.md) covers everything in
detail, and [CHANGELOG.md](../CHANGELOG.md) has the complete record.

---

## Unity 6, Rebuilt

- MAST now targets **Unity 6.0 LTS and newer**, and the entire interface —
  the main window, all four tabs, and every tool window — is native
  **UI Toolkit**, following the editor's light and dark themes.
- **URP and the Built-in Render Pipeline both work out of the box** — MAST
  detects the active pipeline and adapts its editor materials automatically.
- Settings moved out of the Assets folder into
  `UserSettings/MASTSettings.asset`: per user, per project, invisible to
  version control, and impossible for a MAST update to overwrite. The old
  "back up your settings files before updating" ritual is gone.

## The Occupancy System

Placed models now claim the grid cells their actual geometry fills — not
their bounding box. An L-shaped piece claims only the cells of the L.

- **No more accidental overlaps:** a placement that would intersect placed
  geometry gets a red outline and is refused.
- **Build against faces:** point at a placed model and the ghost snaps to
  the empty cell against the face under your pointer — stack floors, extend
  walls, and detail ceilings without ever moving the grid.
- **Deliberate overlaps stay easy:** hold SHIFT to embed a piece into the
  pointed cell (fence rails into fence posts, at any height), or mark
  decoration prefabs *Allow Overlap* so they never block anything.
- **See what it sees:** an optional cell display shows exactly which cells a
  placement claims, green for free, red for blocked.

## The Grid Follows the Holder

The grid is now a plane of the MAST Holder's local space. Move the holder,
rotate it to any angle, even scale it — the grid and every placement
behavior follow live. Build a tilted attic room in place, or scale a holder
2× and place double-sized rooms with the same kit.

## New Tool: Greeble

Surface detail without grid gymnastics. Point at any flat face of a placed
model — MAST finds the face, outlines it, and snaps the ghost to an even
lattice across it (you choose how many snap points per axis). The piece
orients to the face automatically, the rotate key spins it around the
surface normal, and with grid snap off you can place freely anywhere on the
face.

## Painting, Now With a Memory

- The material painter keeps a **persistent paint journal** of every
  material it applies — surviving recompiles, editor restarts, and scene
  reopens. **Restore** puts back exactly what was there before MAST painted,
  and never touches overrides you made yourself.
- **Replace All Instances** (new Paint tab tool): click one face and every
  instance of that material across the same MAST Holder is swapped in one
  undo step — placed instances only, prefab assets untouched.

## Finalizing Tools, Grown Up

- **Merge Meshes** is now a full window with per-material control: merge
  into the main mesh, split a material into its own prefab, or delete its
  geometry, with edge handling (keep/soften/harden), UV-safe vertex
  welding, and collider options. Results save as prefabs with embedded
  meshes.
- **Replace Materials** (new window): point it at a prefab folder, choose
  replacements for any of the materials its prefabs use, and rewrite them
  all in place.
- **Assembly Creator** keeps painted materials and per-piece tweaks when
  building assemblies, can align everything to the anchor's rotation, and
  can swap the originals for an instance of the new assembly in one undo
  step.
- **Prefab Creator** fixed and finished: the wizard flows through all four
  steps correctly, and the final page can bake position/rotation/scale
  modifiers and weld vertices into every generated mesh.

## Quality of Life

- **Hotkeys redesigned:** every action rebindable to any key with any
  combination of SHIFT, CTRL, and ALT (exact matching — SHIFT+W never fires
  while CTRL is also down), reliable in both the Scene view and the MAST
  window, with new bindings for the Greeble tool and Hide Above.
- **Hide Prefabs Above:** one toolbar toggle hides everything above the
  current grid level so you can work inside buildings floor by floor.
- **Redesigned eraser:** outlines exactly what will be deleted, erases on
  click or drag, and never chain-deletes the models revealed behind an
  erased one.
- **Palette upgrades:** a real folder tree where every folder is clickable
  (parents show everything beneath them), thumbnails rendered in an
  isolated, self-lit preview scene with configurable camera and lighting,
  free palette background color, and Shift+scrollwheel prefab cycling.
- **Toolbar icon color:** pick one accent color and every toolbar icon
  redraws in light and dark versions of it.
- **Randomizer:** weighted prefab replacement that avoids repeats, per-axis
  rotation limits, scale-axis locking, and the first prefab in a group can
  actually win the roll now.

## Under the Hood

Beyond the features: a full-codebase audit fixed dozens of long-standing
bugs (from "settings don't save" to "hotkeys randomly die"), placed
prefabs keep their prefab links, undo history can't be collapsed by
interrupted drags, scene helpers never leak into saved scenes, and the
whole tool compiles warning-free as an editor-only assembly. The complete
list — every fix, with the why — is in [CHANGELOG.md](../CHANGELOG.md).
