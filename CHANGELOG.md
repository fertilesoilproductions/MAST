# Changelog

All notable changes to MAST and this development project are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Entries prior to 2026 are adapted from the original in-package revision log
(`Assets/FSP/MAST/updates.txt`).

## [Unreleased] — Unity 6 migration & overhaul

Migration from the 2021 Unity 2019/2020-era project to **Unity 6000.4.4f1**, ahead of
a full refactor and redesign of the tool.
Details and roadmap: [docs/UNITY6-MIGRATION.md](docs/UNITY6-MIGRATION.md).

### Fixed
- **Audit sweep (2026-07-10).** A full-codebase review fixed ~40 issues:
  - *Scene safety:* the grid, visualizer, and paint-area plane are `DontSave`
    now — they used to serialize invisibly into saved scenes. (Unity moves
    DontSave objects out of the loaded scene, so all of MAST's find/destroy
    paths were reworked to search in-memory objects — otherwise deselecting
    left a frozen ghost visualizer behind); closing the MAST
    window cleans up everything it put in the scene (the ghost visualizer used
    to stay behind); entering play mode cleans up even with domain reload
    disabled, and the scene tools are fully inert during play (clicking used
    to place prefabs into the running game).
  - *Material painter:* no more crash hovering objects with box/sphere
    colliders (single-submesh meshes are paintable with any collider now);
    hover previews can no longer become permanent (cleared on tab switch,
    mouse leaving the scene view, and before every recompile) and no longer
    leave prefab-override pollution on instances that were merely hovered;
    a freshly painted face is immediately paintable again; a stale material
    selection deselects instead of silently flipping Paint into Restore mode;
    deleted hovered objects no longer wedge the painter; the submesh lookup
    is allocation-free; the grid is excluded by layer instead of by name.
  - *Undo:* interrupted paint drags can no longer collapse the editor's undo
    history (drag state is transient now, and stray stop-calls are ignored).
  - *Merge/Prefab tools:* the combiner pairs each renderer with its own
    MeshFilter (collision-only meshes used to shift the arrays and merge the
    wrong geometry); renderers with more materials than submeshes clamp like
    Unity renders them; null material slots and empty leaf nodes no longer
    crash the Prefab Creator; inactive children merge instead of vanishing;
    exclude-from-merge applies to whole subtrees consistently and preserves
    their hierarchy; merging a prefab *asset* is refused (it used to disable
    the asset itself); same-named outputs get unique paths instead of
    overwriting; re-running the Prefab Creator no longer re-processes its own
    output; normals use the inverse-transpose (correct lighting under
    non-uniform scale); Harden/Soften regenerate tangents (normal maps used
    to break); intermediate meshes are destroyed instead of leaking; Replace
    Materials survives bad prefabs (per-prefab isolation), batches asset
    writes, and shows a cancelable progress bar — as does the Prefab Creator.
  - *Assembly Creator:* non-prefab selections are copied instead of crashing;
    grandchild selections no longer duplicate pieces; world poses are
    preserved (pieces under rotated/scaled empties used to land wrong);
    existing prefabs are never silently overwritten; failures can't strand
    half-built assemblies in the scene.
  - *State:* palette folder choices persist across normal window closes (and
    the material folder persists at all); the paint tool restores with its
    material instead of half-armed; loading a new folder deselects the old
    index (the palette used to highlight one prefab while placing another);
    shift+scroll cycling only acts on the Build tab and now arms placement
    exactly like clicking; hotkeys never fire while typing in text fields,
    and a matched-but-idle key no longer eats Unity's own shortcut.
  - *Hotkey reliability:* three focus-layer bugs fixed — the scene view's key
    filtering no longer routes through IMGUI focus bookkeeping (the historic
    "hotkeys randomly stop working" flakiness; keys are only suppressed while
    actually typing in a text field); the window's typing guard checks for
    text *fields* specifically (UI Toolkit's Button derives from TextElement,
    so any button click used to silence every window hotkey); and the window
    root claims keyboard focus when nothing else holds it (clicking a palette
    item cleared focus, leaving keypresses with no dispatch target — ESC right
    after selecting a prefab did nothing). MAST's tool clicks also release
    their mouse capture on mouse-up instead of holding it forever.
  - *Interplay:* the grid moved off Unity's built-in Water layer (now
    configurable, default 31 — user content on layer 4 used to hijack
    snapping and get selection-locked); the global backface-raycast flag is
    restored after grid raycasts instead of leaking into the project;
    manually moving a placed prefab now refreshes the occupancy map; Remove
    MAST Components respects prefab instances and supports undo; assigning a
    Placement Destination applies the tag reliably on first run; opening the
    MAST window no longer creates (or resurrects) a MAST_Holder — it appears
    on first placement; FBX files with embedded materials no longer crash
    the material palette; Paint Area's row/column count no longer drops a
    row to float truncation; user layer 31 is reachable in the tag/layer
    utility.
  - *Performance:* palette folder discovery is one asset query instead of one
    per folder, and the palette restore is deferred off the window-open path
    (the "Hold on" dialog); folder names are cached instead of rebuilt on a
    timer; settings save debounced-on-change (a crash used to lose the whole
    session's settings) and always flush before recompiles.
- **Grid no longer goes dead after a recompile.** GridManager's static state is
  wiped by domain reloads; if the window's restore was interrupted (e.g. by the
  exception below), the grid couldn't move until toggled off and on. The grid now
  self-heals: it relinks to the scene grid on demand and rediscovers a standing
  grid even when the static flag was lost.
- **Fixed a UnityException opening the MAST window** ("IsValidFolder is not
  allowed to be called from a ScriptableObject constructor"): CoreSettings'
  field initializers resolved the MAST root during construction, which the new
  relocation code made illegal. Defaults are plain now and paths resolve at
  load. Bonus hardening from the same trace: a transient settings-load failure
  during a domain reload can no longer overwrite existing settings assets with
  defaults — MAST retries the load instead.
- **Settings and interface state now actually save to disk.** `Save_Settings` and
  `Save_Changes_To_Disk` only called `SetDirty` (the disk writes were commented
  out), so settings were lost unless something else triggered a project save —
  the long-standing "ScriptableObjects are not saving between loads" bug. Both
  now call `AssetDatabase.SaveAssetIfDirty`.
- **Randomizer can now pick the first prefab.** The replacement roll used an
  exclusive `Random.Range` max and a `<` comparison, so the first weighted entry
  could never win (community fix: `Random.Range(1, sum + 1)` and `<=`).
- **Merge Meshes no longer drops materials that share a name** (e.g. MagicaVoxel
  imports where every material is "Root"). The unique-material scan now compares
  material identity, matching the combine stage which already did.
- **Leftover grids are gone.** `DestroyGrid` now sweeps every loaded scene (it
  only checked the active scene, stranding hidden grids on a locked layer after
  scene changes), the grid's layer lock no longer wipes the user's other locked
  layers, and a **Tools → MAST → Remove Leftover Grid** menu item rescues grids
  left behind by crashes or old MAST versions.
- **Draw Continuous no longer places models inside existing models.** The overlap
  check tested a fixed 1.5-unit box and only blocked exact same-pivot placement —
  large models could overlap neighbors, and offset/randomized placements were
  never blocked. It now tests the actual bounds of the model being placed
  (slightly shrunk so exactly-adjacent grid neighbors don't false-positive),
  walks colliders to their MAST prefab root, and respects both prefabs'
  allow-overlap flags without crashing when a component is missing. (That
  interim bounds check has since been replaced by the cell-accurate occupancy
  system below.)
- **Prefab Creator "merge all" works without an empty parent.** The code that
  copied the merged mesh onto the prefab assigned `GetComponent` results to local
  variables — copying nothing — so the prefab saved empty and errored. It now
  copies the mesh and materials for real.
- **Prefab Creator "merge children" keeps pivot points.** The mesh combiner bakes
  vertices in model-root space, so every merged group ended up pivoted at the top
  parent. Merged groups are now re-baked into their own parent's local space,
  preserving each group's pivot.
- **Prefab Creator no longer crashes when "Add Mesh Collider" is unchecked**
  (found while fixing the above — the mesh-attach step assumed the collider
  always existed).
- **Prefab Creator no longer skips the Link Materials page.** When v1.5 merged
  the first two wizard pages, the forward transitions kept the old five-page
  numbering: finishing Organize Materials jumped past Link Materials, and
  finishing Link Materials jumped past the last page entirely (blank window) —
  the "skips a page and you have to go back" bug. The error guards also pointed
  pages at themselves (stuck blank window when arriving without data). All step
  numbers, page headers, and toolbar tooltips are consistent now.
- **Modifier keys no longer trigger placement.** Clicking with SHIFT, ALT, or
  CTRL held (camera orbit, selection) no longer starts placing, erasing, or
  painting (thanks **OverseerShenk**).
- **Tool state restored wrong after play mode.** The saved draw-tool index was cast
  directly to `BuildMode` (off by one) — e.g. the Eraser came back as the
  Randomizer. Tool/selection/drag state is now owned by a single `ToolState`
  controller using enums; hotkeys, toolbar, palette, and SceneView handlers share
  one code path, and hotkey deselects now cancel in-progress drags.
- **MAST tool compiles again.** `[SerializeField]` on a method in
  `Scripts/Settings/ScriptObj/GUI.cs` (CS0592 under Unity 6's Roslyn compiler) was
  blocking the entire `FSP.MAST.Scripts` assembly from building.
- **MAST URP utility shaders no longer fail to compile** (Grid, Eraser, PaintArea —
  16 failing passes). They referenced URP includes that don't exist in a Built-in RP
  project; they are now pipeline-agnostic unlit shaders.

### Changed
- **All Amplify-generated shaders rewritten by hand** (18 files). Shader names,
  property names, and visual math preserved so existing materials keep working:
  - MAST grid/eraser/paint-area overlays: full PBR lit shaders → minimal unlit
    transparent passes (the paint-area gizmo no longer casts shadows). Overlays are
    no longer affected by scene lighting.
  - Water Ocean/River/Waterfall: scene depth fetched once per pixel instead of twice.
  - Accumulation Triplanar: four duplicated triplanar helpers collapsed into shared
    weight/UV computation.
  - Planar / Two Sided family: height-to-normal cross product reduced to closed form.
  - Hand-rolled ShadowCaster passes replaced with `addshadow` (or a compact dithered
    caster where semi-transparent shadows matter).
  - Removed ASE node-graph blobs, `__dirty`/`_AlphaCutoff` leftovers, and
    `CustomEditor "ASEMaterialInspector"` references.
- Unity packages upgraded by the editor migration (collab-proxy, postprocessing,
  test-framework, timeline, uGUI; TextMeshPro folded into uGUI 2.0).

### Removed
- **Legacy settings assets and their migration path (2026-07-10).** The old
  in-Assets settings ScriptableObjects (`Etc/CoreSettings.asset`,
  `Etc/InterfaceState.asset`, `Settings/GUI|Placement|Hotkey.asset`) are
  deleted along with the one-time migration code and the `CoreSettings` class.
  All saved data lives in `UserSettings/MASTSettings.asset`; a missing file
  simply starts from defaults.

### Changed
- **Core redesign, phase 2 (2026-07-10).** The architectural overhaul the
  Unity 6 migration was building toward:
  - *All UI Toolkit:* the last two IMGUI windows (Prefab Creator wizard,
    Assembly Creator) are rebuilt in UI Toolkit, and every MAST window shares
    one chrome helper (`WindowChrome`) for theme, style sheet, and section
    scaffolding.
  - *One owner for tool state:* `Interface.placementMode` — a second copy of
    the active tool kept in sync by convention — is gone; `ToolState` is the
    single source of truth, and the old `Interface` class is now
    `ToolTransitions`, holding only the side effects of a tool/selection
    change.
  - *No hidden globals:* `Helper.mastScript` (assigned at selection time, read
    everywhere, silently wrong if read at the wrong moment) is replaced by
    `PrefabProfile`, which resolves the selected prefab's settings on demand.
  - *Named services:* the `Helper` grab-bag is split into `GridPointer`
    (pointer-to-grid targeting) and `PrefabProfile` (per-prefab placement
    values with settings fallbacks).
  - *One class per tool:* the scene-view event handling for all nine tools
    (six build, three paint) lives in per-tool handler classes dispatched by
    `SceneToolRouter` — `MASTWindow` is a thin event pump instead of a
    250-line switch. Mouse capture is unified in `SceneInput` (the paint drag
    path used to grab the hot control without ever releasing it).
  - *Names that say what they are:* `Prefab_Creator` → `PrefabCreatorOperation`
    (its file no longer shadows the window's file name), `Mesh_Helper` →
    `MeshHelper`, and the `Tools/GUI` folder/namespace → `Tools/Windows`.

### Added
- **Assembly Creator upgrades (2026-07-10).** Instance overrides now carry into
  the assembly — painted materials and per-piece tweaks used to be silently
  discarded when pieces were re-instantiated from their source prefabs. New
  options: **Align to Anchor rotation** (counter-rotates every piece around the
  anchor so assemblies built on a rotated holder come out square) and **Replace
  originals with Assembly instance** (swaps the selected pieces for one instance
  of the new assembly in place — one undo step restores everything). The
  destination folder persists between sessions, folders outside the project are
  rejected up front instead of failing at save, and the created prefab is
  pinged in the Project window.
- **Greeble tool (2026-07-10).** The face-detail placement tool promised in the
  v1.5 release notes, on the Build toolbar with the other draw tools. Point at
  any placed model and the tool finds the logical *face* under the pointer
  (conjoined coplanar triangles — math only, no colliders needed), outlines it,
  and snaps the ghost to an even lattice across it: the **Divisions** setting
  gives N snap points per axis between the face edges (1 = center, 2 = 33/66,
  3 = 25/50/75). The placed prefab's **Outward Axis** (Settings > Placement >
  Greeble, default Y+) aligns with the face normal, and the rotate hotkey spins
  the piece around that normal. Greebles ignore occupancy in both directions:
  placement skips the map, and each placed piece is tagged `MAST_Greeble` so
  it never blocks cells or catches face targeting afterward.
- **Holder-oriented grid.** The grid is now a plane of the MAST Holder's
  *local* space: move, rotate, or scale the holder and the grid — and every
  placement behavior — follows live, at any angle. Snapping, rotation hotkeys
  (pieces rotate around the grid's axes and stay squared with it), position
  offsets, the per-prefab placement raycast, Paint Area, occupancy blocking,
  face-adjacent placement, and Hide Prefabs Above all compute in the holder's
  frame and convert back to world at the edges. The grid unit sizes in
  Settings stay authoritative — the holder's scale is a *multiplier* on top
  of them, so a holder scaled 2× gives 2×-sized cells and placed prefabs
  (children of the holder) scale to match. With an unmoved holder everything
  behaves exactly as before. A **Rotate With Holder** toggle (Settings →
  Placement → Rotation, off by default) controls piece orientation: on,
  pieces stay squared with the tilted grid; off, they keep their world
  rotation — props stay upright on a tilted holder — while still snapping to
  the rotated grid's cells.
- **Cell-accurate occupancy system**, borrowed from the DoaB scene builder.
  Every placed model gets a footprint — the set of grid cells its actual
  triangles reach into, computed with a triangle-vs-cell intersection test.
  Closed meshes additionally claim every cell buried inside their volume
  (point-in-mesh parity test), so nothing can be placed inside a large solid
  piece whose faces lie exactly on cell boundaries; open meshes like floor
  quads get the surface test only.
  Geometry must penetrate a settable fraction of a cell to claim it
  (Settings → Placement → Occupancy → Cell Claim Margin, default 15%), so
  models that merely touch a neighboring cell's boundary don't occupy it.
  Overlap blocking now uses these footprints instead of the interim
  bounding-box check — an L-shaped piece blocks only the cells it fills —
  and a red wire outline shows when a placement is blocked. Footprints are
  cached per prefab/rotation/scale, and rotation is baked into the
  calculation, so odd angles are as accurate as 90° steps. The whole system
  has a master switch (Settings → Placement → Occupancy → Enable Occupancy),
  and holding **SHIFT** while placing bypasses it for a single placement —
  for pieces that must share a cell, like fence posts and rails. A freshly
  placed piece is shielded from face targeting until the pointer moves off
  it, so holding Draw Continuous doesn't face-place onto its own placement
  and stack models toward the camera.
- **Paint Area respects occupancy.** Without SHIFT, the tiled fill places
  only where cells are free — blocked spots are skipped and the rest still
  fill. Holding SHIFT paints over anything, matching the single-placement
  bypass. Stretched pieces always ignore occupancy: they deliberately span
  whatever the area contains.
- **Hotkey system redesigned.** Every hotkey now accepts any combination of
  SHIFT, CTRL, and ALT (Settings → Hotkeys, multi-select Modifiers dropdown).
  Matching is exact — SHIFT+W no longer also fires while CTRL is held — and a
  matched key is consumed, so Unity's own scene-view bindings (like F to
  frame the selection) stop double-firing on keys MAST owns. Existing saved
  bindings carry over unchanged. Hotkeys respond while the Scene view or the
  MAST window has focus.
- **Multi-cell occupancy works on real kit meshes.** Pieces with hidden
  faces removed (the standard kit optimization) are *open* meshes, and the
  interior-fill test only ran on closed ones — so a multi-cell piece whose
  walls sit exactly on cell boundaries had its whole footprint shaved away
  by the claim margin and collapsed to a single fallback cell, no matter
  the prefab's size. A rotated second half could then embed inside other
  placed prefabs unchallenged. Open meshes now use a six-ray majority
  parity vote for the interior test: solid volumes claim their true cells
  even through missing faces, while real voids (under archways, above
  floor tiles) correctly stay unclaimed. Closed meshes keep the exact
  single-ray test.
- **Tools internals consolidated.** One shared save-prefab-with-embedded-
  meshes implementation serves Merge Meshes and the Prefab Creator
  (replacing a fragile index-paired recursion, and correctly skipping
  meshes that are already assets), and one shared identity-keyed,
  null-safe unique-material scanner serves the merge pipeline and Replace
  Materials. The Prefab Creator's extract step intentionally keeps its
  name-keyed scan — consolidating same-named materials is that wizard's
  feature.
- **Paint journal.** MAST now keeps a persistent record of every material it
  paints — which renderer, which slot, what was there before, what was
  applied — saved with the rest of MAST's data and surviving recompiles,
  editor restarts, and scene reopens. The Restore tool is journal-driven: it
  puts back exactly what MAST changed, works on plain scene objects (no
  source prefab needed), and never reverts material overrides you made
  yourself. Repainting a slot keeps the original from before the first
  paint; restoring closes the entry out. Undo covers the journal alongside
  the renderer.
- **Replace All Instances tool** (Paint tab, third button). Select the new
  material in the palette, click any face, and every instance of that face's
  material across the same MAST Holder is swapped — placed instances only,
  no prefab assets touched (that's the Replace Materials tool's job). Every
  changed slot is journaled and restorable, and the whole sweep is one undo
  step. (A notification appears only when the clicked object isn't under a
  MAST Holder — a successful replacement is its own feedback.)
- **Saved data moved out of Assets.** All of MAST's saved data — settings and
  interface state — now lives in one file at `UserSettings/MASTSettings.asset`:
  per user, per project, ignored by version control, and nothing user-specific
  sits inside the MAST folder anymore. Existing settings migrate automatically
  on first load; the old assets (`Etc/CoreSettings.asset`,
  `Etc/InterfaceState.asset`, and the `Settings/` folder's GUI / Placement /
  Hotkey assets) are left untouched and can be deleted once the migration is
  verified. The "Load … Settings from selected file" buttons are gone — they
  existed to point MAST at settings assets in the project, which no longer
  exist.
- **Palette background is a free color.** Settings → GUI → Palette →
  Background Color is now a full color picker instead of the three preset
  shades (Dark / Gray / Light). The default matches the old Dark.
- **Thumbnail rendering redesigned.** Palette thumbnails now render offscreen
  through the editor's `PreviewRenderUtility` in an isolated, self-lit preview
  scene — nothing is instantiated into the user's scene, no camera prefab or
  component is involved (`Prefab_Preview_Camera.prefab` and the
  `ThumbnailCamera` script are deleted), and rendering goes through whichever
  render pipeline is active. The camera framing math and the pitch / yaw /
  thumbnail-size settings carry over unchanged, and the PNG cache format is
  untouched — existing `_MAST_Thumbnails` folders keep working. Thumbnails
  are lit by their own key light aimed through the model's center — scene
  lighting plays no part — with the key's pitch/yaw and color configurable in
  Settings → GUI → Palette, measured relative to the camera view so the
  default "slightly from the top-left" studio look holds at any camera
  angle. An ambient color setting controls the fill lighting (its brightness
  is the intensity), and a soft opposite fill keeps the dark side readable.
  The camera angle sliders are now labeled Camera Pitch / Camera Yaw.
- **Opening the MAST window no longer throws when the remembered palette
  selection is stale.** The window restored its saved tool before its palette
  items, so a remembered selection indexed into an empty palette
  (IndexOutOfRangeException on every open); restore order is fixed and
  out-of-range selections now clear themselves instead of crashing.
- **Palette folder picker rebuilt.** The folder dropdown is now a popup MAST
  renders itself: an indented folder tree, alphabetical at every level, where
  every folder is a click target — parent folders, leaf folders, Root, and
  All alike — with the current folder bolded and checked. A folder with its
  own items shows exactly those; a parent folder whose items all live in
  subfolders shows everything beneath it, so kit-pack parents act as
  categories. It lives inside the MAST window, so
  it follows the same dark-theme styling as every other control. (Both of
  Unity's stock menu implementations made parent folders unclickable submenu
  headers.)
- **Face-adjacent placement.** Point at an already-placed model and MAST
  targets the empty cell against the face under the pointer — stack pieces on
  top of each other or build outward from a wall without moving the grid.
  Unlike DoaB's collider-based original, the occupancy raycast is pure math
  against the map: MAST adds nothing to the scene. Toggle: Settings →
  Placement → Occupancy → Place Against Faces.
- **Replace Materials window** (Tools → Open Replace Materials window). Pick a
  prefab folder, see every unique material its prefabs use, choose a replacement
  per material (empty = Unchanged), and Finalize rewrites all prefabs in place
  (with a confirmation, since prefab edits can't be undone).
- **MAST works from any folder.** The root is now located through MAST's own
  assembly-definition asset instead of scanning all of Assets for a folder name,
  and stale settings paths self-heal after the folder moves.
- **Redesigned Eraser.** Raycasts under the mouse pointer, outlines exactly what
  will be deleted with a red wire box, and deletes on click or while dragging —
  anything under the MAST Holder, no longer tied to grid cells.
- **Hide Prefabs Above.** Toolbar toggle (Build tab): placed prefabs whose pivot
  sits above the **current grid level** (plus a settable offset, Settings → GUI →
  View) are hidden via the editor's scene-visibility system (nothing is written
  into the scene). Moving the grid up/down walks through the floors.
- **Palette thumbnail size setting** (Settings → GUI → Palette, 32–512 square)
  for prefab and material thumbnails; applies when thumbnails are (re)generated.
- **Prefab Creator mesh modifiers.** The final page can bake a position offset,
  rotation, and scale into every prefab mesh (prefab roots stay at identity), and
  the once-delayed **Weld Vertices** option is now available, built on the new
  UV-safe weld.
- **Merge Meshes window** (Tools → Open Merge Meshes window). Merges a selected
  GameObject's meshes with per-material control: each material can be merged
  into the main mesh, merged into its own separate prefab
  (`<name>_<material>.prefab`), or deleted, with per-material edge handling
  (Keep / Soften All / Harden All). Options: UV-seam-safe vertex welding (the
  old broken `WeldVertices` was rewritten — hash-based, submesh-preserving, and
  it no longer corrupts texture seams or destroys hard edges), MeshCollider,
  and pivot choice (source root by default). Results save as prefabs with
  embedded meshes; instances are placed in the scene and the source is
  disabled. Replaces the old one-click Merge Meshes button. Design:
  `docs/design/MERGE-MESHES-WINDOW.md`.
- **UI Toolkit editor window.** All four tabs of the MAST window are now native
  UI Toolkit and follow the editor light/dark theme: tab-strip shell, Build and
  Paint tabs (icon toolbars + palette grid with folder dropdown and column slider),
  Settings tab (SerializedObject-bound fields — settings edits are now undoable),
  and Tools tab. Shared palette *mechanics* live in one `PaletteGridView`;
  prefab-placement and material-painting selection behaviors remain separate, as
  before. The separate Prefab Creator and Assembly Creator windows keep their
  IMGUI internals but dropped the custom GUISkin, so they follow the editor theme
  in dark and light mode; the old `GUISkin.guiskin` asset is no longer referenced
  by anything.
- **Automatic render pipeline adaptation.** URP is now MAST's default: the
  grid/eraser/paint-area materials ship pointing at the URP shader variants, and
  when the MAST window opens it detects the active pipeline
  (`GraphicsSettings.currentRenderPipeline`) and re-points the materials at the
  matching variant — Built-in RP keeps working with zero manual shader swapping.
- **Compatibility policy:** MAST targets the two most recent LTS releases —
  Unity 6.0 LTS (floor) and Unity 6.3 LTS — plus current 6000.4+; only APIs
  available in 6000.0 are used.
- Git repository with Unity-appropriate `.gitignore` (baseline commit preserves the
  pre-fix state).
- Project documentation: `README.md`, this changelog, and
  `docs/UNITY6-MIGRATION.md` (migration record + overhaul roadmap).

### Changed (internals)
- **Codebase cleanup pass.** All 42 `#if (UNITY_EDITOR)` wrappers removed (the
  assembly is editor-only); colliding/generic class names renamed with asset
  GUIDs preserved: `GUISettings`, `CoreSettings`, `HotkeySettings`,
  `PlacementSettings`, `InterfaceState`, `MASTWindow`, `PrefabPalette`,
  `MaterialPalette`. First edit-mode tests added (`FSP.MAST.Tests`) covering the
  weld/soften/harden mesh operations.
- **`MAST.GUI` namespace renamed to `MAST.EditorUI`** (folder included, GUIDs
  preserved) — it shadowed `UnityEngine.GUI`, forcing fully-qualified calls
  everywhere. Dead assets deleted now that nothing references them: the old
  `GUISkin.guiskin` and the retired eraser prefab/material/shaders. Test suite
  expanded to 11 tests (merge scanning identity/exclusion rules, replacement
  counting, weld-after-harden hardness preservation).
- **Palette backend deduplicated.** The Building and Painting palettes' cloned
  IO/Manager pairs (~550 duplicated lines) are now one shared `PaletteLibrary`
  (folder scan, thumbnail cache, asset loading) behind two thin typed facades —
  call sites and behavior unchanged. Loading an invalid palette path no longer
  logs AssetDatabase errors, and palette loads no longer scan folders twice.

### Removed
- Dead pre-2019 compatibility branches (`onSceneGUIDelegate`,
  `playmodeStateChanged`) and the deprecated `FindObjectsOfType`/`GetInstanceID`
  calls; the MAST assembly is now marked editor-only in its asmdef (the modern
  fix for the v1.2-era build errors). MAST now compiles with **zero warnings**.
- **Amplify Shader Editor** (editor tooling was throwing obsolete-API errors under
  Unity 6, and ASE will not be used going forward). Its generated shaders were
  replaced by the hand-written versions above.
- Stale project files (`Modular 2.0 Sandbox.sln`, orphaned Amplify `.csproj`s).

## [1.6-dev] — 2021 (unreleased)

Development continued January–March 2021 (asset-pack work and tool changes) but no
release was cut before the project went dormant. Surviving notes from that period
live in [TODO.md](TODO.md), including specs for the Merge Meshes and Replace
Materials windows and several community-reported fixes.

## [1.5.1] — 2020-08-26

### Changed
- Selecting a prefab in the palette now automatically enables the grid (initial
  selection only, not when switching between prefabs).

### Fixed
- Prefab Creator now assigns a mesh to the collider.
- Grid scaling now changes with the X/Z unit size.
- Randomizer immediately rolls a new random seed when another prefab is selected;
  random replacement is not calculated until the prefab has been placed.

## [1.5] — 2020-08-19

### Added
- **Placement Raycast**: determine the placement point by raycasting from the mouse
  position on the grid — place trees and other non-modular props directly onto the
  ground, ceiling, or any surface, with configurable raycast start offset and
  direction. (A true greeble tool was planned as a follow-up.)
- **URP support**: custom grid, eraser, and paint-area shaders in `MAST/Etc` —
  drag the URP versions onto the materials for URP projects.
- Grid Snap button on the Build toolbar (replaces the Snap to Grid setting).
- Prefab Creator: third mesh-combine option that merges child meshes sharing the
  same parent while otherwise retaining the original model hierarchy.
- Grid toggle/up/down buttons show the grid level number on hover.
- Randomizer (thanks **Stanley Bishop**): rotation renamed to rotation step, rotation
  minimum/maximum limits, weighted prefab replacement that avoids repeats, and
  per-axis prefab flipping.
- Assembly definition for `MAST/Scripts` — MAST no longer slows project-wide
  compile times.

### Changed
- Prefab Creator: Find Models and Find Materials combined into one step; all meshes
  are now saved inside each prefab instead of as separate files.
- MAST Prefab Component renamed to **MAST Prefab Settings**, with clearer variable
  names and tooltips, plus the new randomizer and raycast options.
- Internal restructure: script hierarchy rearranged, namespaces added to match, and
  scripts/classes renamed accordingly.
- Last-used prefab and material paths are stored as project paths, not absolute paths.

### Fixed
- Thumbnails now generate correctly for models offset from world center (thanks
  **pryankster**).
- Placement parent GameObject is tracked via a custom tag instead of by name, so
  multiple parents with the same name resolve correctly.
- Prefab Creator: mesh naming with multi-branch hierarchies no longer produces
  missing meshes; several speed and mesh-efficiency improvements.
- Merge Meshes: combined meshes over 65,535 vertices were cut off and distorted —
  switched to a 32-bit mesh index format (thanks **Delamore**).
- Project build errors from classes not wrapped in editor-only conditionals
  (required deleting the old MAST folder before installing v1.5).
- Clicking a palette prefab while the eraser is selected now switches to Draw Single.

## [1.4] — 2020-05-31

### Added
- **Tabbed interface**: Build, Paint, Settings, and Tools.
- **Material painter** (Paint tab): Paint Material replaces the clicked material with
  the palette selection; Restore Material reverts to the original prefab material.
- **Assembly creator** ("kit-bashing"): build prefabs from selected scene objects,
  choosing which GameObject acts as the anchor (positioned at 0,0,0 on save).
- Folder-selection dropdown above the palette ("All Prefabs" + every subfolder);
  also used by the material painter palette.
- Prefab Creator option to combine meshes during creation or preserve model
  hierarchy with separated meshes.
- Objects can now be placed while under the grid.

### Changed
- Palette backend redesigned: thumbnails cached in a subfolder per prefab folder and
  only generated for new prefabs — much faster loads, no longer breaks when
  switching scenes.
- Hiding the grid deselects the active draw tool and prefab, so no unplaced prefab
  lingers at the scene center.

### Fixed
- Paint Area tool: offsets now respect Settings / MAST Prefab Component values, and
  prefab rotation is applied correctly when scaling.
- Prefab anchor no longer offset from the nearest grid position when X/Z Unit Size
  ≠ 1 (thanks **Face**).
- Unity layout crashes caused by serialization timing issues.

## [1.3] — 2020-03-22

### Added
- New multi-step **Prefab Creator** window replacing the old creator — materials can
  be managed before prefabs are created. Tested with OBJ and FBX from several
  modeling tools.

### Changed
- New grid rendering that doesn't react badly to post-processing effects, with a
  customizable tint (Settings → GUI).
- Removed transparency from the visualizer (it conflicted with custom shaders).

### Fixed
- Paint Area: height now uses the Y unit size (was X/Z), and the hardcoded 1f X/Z
  size now uses the XZ Unit Size.
- Placement no longer breaks the prefab link — editing the source prefab updates all
  placed instances (thanks **Jushiip**).
- Hotkeys no longer trigger multiple times after toggling fullscreen (this made the
  grid jump multiple units and rotations skip steps — thanks **DustedHam**).
- Transparent materials now visible in generated thumbnails (25%-transparent
  background).
- Merge Meshes properly combines meshes containing submeshes with different
  materials into a single multi-material mesh; excluded objects are still added
  separately.

## [1.2] — 2019-11-08

### Added
- GUI button scaling option (0.5–1.0) in Settings → GUI.
- Tooltips for Draw Single, Draw Continuous, Paint Area, Randomizer, and Eraser.
- Randomizer: "replaceable" option on the MAST component (randomly swaps the
  selected prefab within its category) and per-axis rotation steps (e.g. 45 picks
  from 0/45/90/…/315).

### Changed
- Folder-based loading replaced with folder-select dialogs.
- Grid Unit Size split into **XZ Unit Size** and **Y Unit Size**.
- Removed the custom inspector from the MAST prefab component (it blocked
  multi-object editing); formatted the component with headers and spacing.
- Scripts renamed and rearranged "in an attempt to apply some logic to a chaotic
  situation".

### Fixed
- MAST no longer causes project build errors.
- Palette keeps its column count after fullscreen or play mode.
- Snapshot camera pulls back properly for prefabs without colliders.
- Eraser no longer deletes the top parent GameObject when the prefab parent has a
  collider.

## [1.1] — 2019-10-29

### Added
- Shift + mouse scrollwheel in the Scene view cycles through palette prefabs.
- Category ID on the MAST Prefab Component (for upcoming features).

### Fixed
- Interface persistence when going fullscreen or entering play mode: palette cached
  to PNG, and tool/prefab/grid state saved to a ScriptableObject.
- Greatly reduced lag when going fullscreen or running the game.
