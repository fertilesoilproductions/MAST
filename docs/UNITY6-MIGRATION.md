# Unity 6 Migration & Overhaul Plan

**Project:** MAST — Modular Asset Staging Tool
**Migration target:** Unity 6000.4.4f1, Built-in Render Pipeline
**Started:** 2026-07-09 (project dormant since March 2021, Unity 2019/2020 era)

This document is the single source of truth for the migration: what was done, what
still needs verification, and the phased plan for the larger overhaul — including a
full **refactor and redesign of the MAST codebase**, which is a stated goal of this
effort, not an afterthought. The raw backlog it draws from is [TODO.md](../TODO.md);
release history is in [CHANGELOG.md](../CHANGELOG.md) (adapted from the original
`Assets/FSP/MAST/updates.txt`).

---

## 1. Completed migration work

| Work | Commit | Notes |
| --- | --- | --- |
| Git repository initialized, baseline captured | `cb92c61` | Pre-fix state preserved; `screenshots/` (~460 MB) untracked |
| CS0592 compile fix — `[SerializeField]` on a method in `Settings/ScriptObj/GUI.cs` | `487418b` | This one attribute blocked the whole `FSP.MAST.Scripts` assembly; verified building with 0 warnings / 0 errors |
| Amplify Shader Editor removed from `Assets/` | (pre-baseline) | ASE editor scripts threw obsolete-API errors under Unity 6; **decision: never reintroduce ASE** |
| All 18 ASE-generated shaders rewritten by hand | `1006424` | −4,293 / +649 lines; shader + property names preserved so materials keep working |
| Stale project files removed (`Modular 2.0 Sandbox.sln`, Amplify csprojs) | — | Unity regenerates project files |
| README, changelog (incl. 1.1–1.5.1 history), this document | `f9a1245`+ | |

Package upgrades applied automatically by the Unity 6 editor: collab-proxy 1.2→2.12,
postprocessing 2.3→3.5, test-framework 1.1→1.6, timeline 1.2→1.8, uGUI 1.0→2.0
(absorbs TextMeshPro), plus AI Navigation and Multiplayer Center added.

### Shader rewrite specifics

- **MAST overlays (Grid/Eraser/PaintArea, SRP + URP files):** now minimal *unlit*
  transparent shaders in plain CG. This fixed the 16 failing URP passes and made the
  pair pipeline-agnostic — the "URP" files compile under Built-in RP and render under
  URP via `SRPDefaultUnlit`. Intentional visual change: overlays ignore scene lighting.
- **FSP pack shaders (Modular Terrain 2.0, mirrored in Minigolf):** faithful rewrites.
  Water shaders now fetch scene depth once per pixel (was twice); Accumulation
  Triplanar computes projection weights/UVs once (was 4×); height-to-normal uses the
  closed-form cross product; `addshadow` replaces hand-rolled caster passes except the
  dithered caster kept for Two Sided Transparent.
- `Minigolf/.../SRP Planar.shader` and `SRP Triplanar.shader` are byte-identical
  copies of the Modular Terrain versions (each pack ships standalone). **Keep them in
  sync** — and note both files declare the same shader name, so only one wins inside
  this combined project (harmless, but a known quirk).

## 1a. Compatibility targets (decided 2026-07-09)

MAST targets the **two most recent LTS releases**, confirmed possible:

| Version | Status | Notes |
| --- | --- | --- |
| **Unity 6.0 LTS** (6000.0) | Compatibility floor | Supported by Unity through Oct 2026 |
| **Unity 6.3 LTS** (6000.3) | Primary target | Supported through Dec 2027 |
| Unity 6.4+ (6000.4, current dev editor) | Forward compatibility | Non-LTS update stream |

Rules that follow:
- **Only use APIs that exist in 6000.0.** Example: `GetInstanceID()` is flagged
  deprecated in 6000.4 in favor of `GetEntityId()`, but `GetEntityId()` does not
  exist in 6000.0 — so MAST keeps `GetInstanceID()` (and its two CS0618 warnings)
  until the 6000.0 floor is dropped.
- **Editor UI is UI Toolkit** (mature across the whole 6000.x range). Hand-rolled
  tab strip and controls from long-stable `UnityEngine.UIElements` types only — no
  controls added after 6000.0.
- SceneView interaction stays on `SceneView.duringSceneGui` (stable since 2019.1).

## 1b. UI modernization status (2026-07-09, uncommitted work)

The MAST window was converted from IMGUI (`OnGUI` + `GUISkin`) to **UI Toolkit**:

- **Shell** (`GUI/Main.cs`): `CreateGUI()` with a styled tab strip
  (Build/Paint/Settings/Tools), per-tab content elements, USS stylesheet
  (`Etc/MAST.uss`), light/dark theme class, and window-level hotkey handling
  (`Hotkeys.ProcessHotkeys` gained an explicit-`Event` overload for UI Toolkit
  callers; SceneView hotkeys unchanged).
- **Build tab — native UI Toolkit** (`GUI/BuildTabView.cs`): grid up/toggle/down,
  snap, the five draw tools, rotate/flip + axis cycling, load-prefabs — same
  behaviors, including deselect-on-reclick and dynamic grid-level tooltips.
- **Paint tab — native UI Toolkit** (`GUI/PaintTabView.cs`): paint/restore tools +
  load-materials.
- **Shared palette mechanics** (`GUI/PaletteGridView.cs`): folder dropdown,
  thumbnail grid, column slider — one implementation, with Build/Paint supplying
  their distinct selection behaviors via callbacks (per the Phase 2 palette
  decision). State changed externally (hotkeys, play mode) is reconciled by a
  150 ms sync tick.
- **Settings tab — native UI Toolkit** (`GUI/SettingsTabView.cs`): Placement/GUI/
  Hotkeys sub-tabs with all fields bound to the settings ScriptableObjects via
  `SerializedObject` binding — follows the editor theme and adds undo support for
  settings edits. Same foldouts, labels, tooltips, clamped sliders, target-parent
  tag handling, and load-from-selected-asset buttons as the IMGUI version.
- **Tools tab — native UI Toolkit** (`GUI/ToolsTabView.cs`): the five tool sections,
  behavior unchanged, plus null-selection guards so Remove Components / Merge Meshes
  can't throw with nothing selected.
- **Prefab Creator + Assembly Creator windows — theme-native.** Both windows had
  the old custom GUISkin removed: standard controls now render with editor-native
  styles (correct in dark and light themes) and the custom "Inset" boxes became
  `EditorStyles.helpBox`. They remain IMGUI internally — a full UI Toolkit port of
  the wizard is optional future work, but the theming problem is solved. With
  this, the custom `GUISkin.guiskin` asset has **zero remaining references**
  (loader helper removed); the asset itself can be deleted from `Etc/` when
  convenient.
- **Tool-state backend redesigned** (`GUI/ToolState.cs`): one controller now owns
  tool selection, palette selection, and mouse-drag state. The scattered magic ints
  (`selectedDrawToolIndex`, `selectedPaintToolIndex`, `previous*ToolIndex`) are only
  touched inside ToolState; everyone else — Main's SceneView handlers, Hotkeys,
  both tab views, Placement, Visualizer, GridManager, Interface, Randomizer,
  DataManager — speaks `BuildMode`/`PaintTool`/`BuildDrag`/`PaintDrag` enums.
  Storage stays in the existing serialized fields, so saved state is untouched.
  This fixed a real bug: restore-after-play cast the tool index directly to
  `BuildMode` (off by one — Eraser came back as Randomizer). Hotkey tool toggles,
  toolbar clicks, and palette selection now share one code path, and hotkey
  deselects now cancel in-progress drags like the toolbar always did.
- The superseded IMGUI classes were **deleted** (7 files: `Building/GUI/{Palette,Toolbar}`,
  `Painting/GUI/{Palette,Toolbar}`, `Settings/GUI`, `Tools/GUI/Main`, and the empty
  `Tools/GUI/MeshTools` stub). Their selection logic lives in ToolState now; the
  originals are recoverable from git history.
- Compile-verified (0 errors). **Not yet visually verified** — see checklist below.

## 2. Verification checklist (do in the editor)

Nothing below has been visually verified yet — the editor holds the project lock, so
shader compilation and rendering could not be checked from the CLI.

- [ ] Console clean after reimport (no shader or script errors)
- [ ] MAST window opens (**Tools → MAST → Open MAST Window**); grid renders, opacity/tint respond
- [ ] **UI Toolkit window**: tab strip switches Build/Paint/Settings/Tools; Build tab
      toolbar buttons all work (grid up/toggle/down, snap, 5 tools, rotate/flip + axis,
      load prefabs); palette folder dropdown, thumbnail selection, deselect-on-reclick,
      and column slider work; Paint tab equivalents work; Settings tab (all three sub-tabs)
      edits values correctly with undo, and the Load-settings buttons rebuild the form;
      Tools tab buttons all work; all four tabs follow the editor light/dark theme;
      hotkeys work with the window focused and in the SceneView; window state survives
      play mode and fullscreen
- [ ] Eraser highlight and paint-area overlay render correctly
- [ ] Palette loads prefabs and generates thumbnails
- [ ] **Per-tool placement semantics** (regression area — the drag-state redesign
      briefly made Draw Single flood prefabs): Draw Single places exactly ONE prefab
      per click, even when holding and dragging; Draw Continuous places along the
      drag path, one per grid cell; Randomizer places one per click; Eraser erases
      while held; Paint Area drags out an area
- [ ] Place / rotate / flip / erase / undo all work in the Scene view
- [ ] Material painting works
- [ ] Prefab Creator completes a run against a test model folder
- [ ] Modular Terrain demo scenes (`Autumn_Path`, `Large_Island`, `Winter`): terrain,
      foliage (cutout + transparent), snow accumulation, ocean/river/waterfall all look right
- [ ] Minigolf demo scene renders correctly
- [ ] Play mode enter/exit does not break the MAST window
- [ ] Post-processing (PPv2 3.5) profiles still render

If a shader looks wrong, `git diff cb92c61 -- "<path>"` shows exactly what changed
against the original ASE version.

## 3. Overhaul plan of attack

Phased so each phase leaves the project releasable. The order is deliberate:
stabilize, then fix known bugs *on the old architecture* (so refactored code has a
known-good behavioral reference), then refactor, then build new features on the
clean foundation.

### Phase 0 — Stabilize (current)
1. Run the verification checklist above; fix anything it surfaces. **(open — needs the editor)**
2. ~~Modernize deprecated-but-working APIs~~ **Done 2026-07-09:** dead pre-2019
   `#if` branches deleted (`onSceneGUIDelegate`, `playmodeStateChanged`),
   `FindObjectsOfType` → `FindObjectsByType`, and the deprecated `GetInstanceID`
   uses in `Painter.cs` replaced with reference comparisons (no more CS0618).
3. ~~Investigate "ScriptableObjects are not saving between loads"~~ **Done — root
   cause found and fixed:** `Data.Save_Settings()` and
   `DataManager.Save_Changes_To_Disk()` only called `SetDirty` (the actual disk
   writes were commented out). Both now call `AssetDatabase.SaveAssetIfDirty`.

### Phase 1 — Known bug fixes (from TODO.md)
| Bug | Area | Status |
| --- | --- | --- |
| Randomizer never picks the first prefab | `Building/Randomizer.cs` | **Fixed** — `Random.Range(1, sum + 1)` + `<=` (community fix) |
| Mesh combining loses materials with duplicate names | `Tools/MeshHelper.cs` | **Fixed** — material *reference* comparison (equivalent to the suggested `GetInstanceID`, without the deprecated API); the downstream combine already compared by reference, so the stages now agree. Prefab Creator's name-matching is intentional (consolidation feature) and unchanged |
| Grid sometimes left behind and can't be removed | `Building/GridManager.cs` | **Fixed** — `DestroyGrid` sweeps every loaded scene (was active-scene-only, the leak source); added **Tools → MAST → Remove Leftover Grid** rescue item; grid layer lock now preserves other locked layers |
| Placement should cancel when SHIFT/ALT/CTRL held | `GUI/Main.cs` | **Fixed** — placement *and* painting won't start on modifier+click (credit: OverseerShenk) |
| Draw Continuous places into occupied space | `Building/Placement.cs` | **Fixed** — overlap check now uses the placed model's actual bounds instead of a fixed box + exact-pivot equality (interim until the DoaB occupancy port) |
| Prefab Creator: skips a page in the wizard | `Tools/GUI/PrefabCreator.cs` | **Fixed** — the v1.5 page merge left all forward transitions and error guards on the old five-page numbering (Organize skipped Link; Link jumped past the last page to a blank window; guards self-looped). Steps, headers, and tooltips renumbered consistently |
| Prefab Creator: can't create prefabs with "merge all" + no parent | `Tools/PrefabCreator.cs` | **Fixed** — the "copy components to prefab" code assigned GetComponent results to local variables (copying nothing), leaving an empty prefab and a null mesh at save. It now actually copies the sharedMesh/sharedMaterials |
| Prefab Creator: merge children collapses pivot points to top parent | `Tools/PrefabCreator.cs` | **Fixed** — the mesh combiner bakes vertices in model-root space with the merged object at the origin; merged groups are now re-pivoted into their own parent's local space |
| Prefab Creator: crash when "Add Mesh Collider" unchecked | `Tools/PrefabCreator.cs` | **Fixed** (found during the above) — mesh attach null-refed on the missing MeshCollider; now guarded |

**Phase 1 is complete.** All known bugs from TODO.md are fixed pending in-editor verification.

### Phase 2 — Refactor & redesign (the core of the overhaul)

The tool was hand-built across 2019–2021 and the author wants the accumulated
mistakes designed out, not patched around. Start with a short **architecture audit**
that turns the list below into concrete work items; refactor one subsystem at a
time, behavior-frozen, committing per subsystem so regressions bisect cleanly.

Known candidates (observed in the current code):

1. **Editor-only hygiene.** ~~Mark the asmdef editor-only~~ **Done 2026-07-09:**
   `FSP.MAST.Scripts.asmdef` now has `includePlatforms: ["Editor"]` — the modern
   fix for the v1.2/v1.5-era "project build errors". The `#if (UNITY_EDITOR)`
   wrappers in every file are now redundant (harmless); delete them during the
   naming/namespace pass.
2. **Naming and namespace redesign.** **Largely done 2026-07-09:** every
   colliding/generic class is renamed — `ScriptObj.GUI`→`GUISettings`,
   `Core`→`CoreSettings`, `Hotkey`→`HotkeySettings`, `Placement`→`PlacementSettings`,
   `State`→`InterfaceState`, `GUI.Main`→`MASTWindow`,
   `Building.Palette.Manager`→`PrefabPalette`,
   `Painting.Palette.Manager`→`MaterialPalette` (files renamed with their .meta
   GUIDs preserved so all .asset bindings survive), and all 42
   `#if (UNITY_EDITOR)` wrappers removed (the asmdef is editor-only).
   **Update, later that day:** the `MAST.GUI` namespace is now `MAST.EditorUI`
   (folder renamed too, GUIDs preserved), so nothing shadows `UnityEngine.GUI`
   anymore. The only cosmetic leftover is flattening the old nested
   `namespace A { namespace B {` declarations to dotted form — purely
   stylistic, do opportunistically.
3. **Deduplicate the palette *mechanics* — not the palette *functions*.**
   **Done 2026-07-09**, in two layers: the *view* mechanics (folder dropdown,
   thumbnail grid, column slider) became `GUI/PaletteGridView.cs` during the UI
   Toolkit port, and the *backend* clones (`Building/Palette/IO.cs` +
   `Painting/Palette/IO.cs` and the two `Manager.cs` files, ~550 duplicated
   lines) collapsed into one `PaletteLibrary` (folder scan, `_MAST_Thumbnails`
   caching, PNG save, asset load — parameterized by asset filter, "All …" label,
   and thumbnail renderer). The two `Manager` classes remain as thin typed
   facades so every call site kept its API, and the Building facade's
   copy-paste-tell method finally got its right name
   (`GenerateThumbnailsAndLoadPrefabs`). What selection *means* per tab still
   lives in ToolState, untouched. Bonus fixes that fell out: loading an invalid
   or empty palette path no longer spams AssetDatabase errors, and folder loads
   no longer run twice per palette load.
4. **State & settings model.** One clear owner for persistent state: fix the
   ScriptableObject persistence bug at the design level (explicit
   `EditorUtility.SetDirty`/`AssetDatabase.SaveAssets` lifecycle, or move interface
   state to `ScriptableSingleton`/`EditorPrefs` where appropriate). Kill scattered
   statics; today the "MAST Holder" is found by tag and the grid can leak into the
   scene — scene-side state deserves a single manager.
5. **UI technology decision.** The window is IMGUI (`OnGUI` + `GUILayout` + a
   custom `GUISkin`). Decide: incremental IMGUI cleanup vs. porting the window to
   **UI Toolkit** (Unity 6-native, retained-mode, styleable). Recommendation:
   audit first, port tab-by-tab second — the tabbed layout (Build/Paint/Settings/
   Tools) is a natural seam.
6. **Scene interaction layer.** Consolidate the `duringSceneGui` event handling,
   hotkeys, and Undo registration into one input/interaction module — several
   historical bugs (double hotkey firing, eraser deleting parents, grid leftovers)
   trace back to this area.
7. **Testability.** **Started 2026-07-09:** `Assets/FSP/MAST/Tests/Editor/` holds
   the `FSP.MAST.Tests` assembly with edit-mode tests for the mesh operations
   (weld merges duplicates / preserves hard edges / never crosses UV seams /
   preserves submeshes; harden splits per-triangle; soften welds + renormalizes).
   Run via **Window → General → Test Runner (EditMode)**. Remaining candidates:
   grid math, randomizer weighting.
8. **Dead code and legacy scaffolding.** Remove `PlayModeStateListener`'s pre-2017
   path, the palette PNG cache workaround if no longer needed, and anything else
   the audit flags as vestigial.

Exit criteria: tool behaves identically to Phase 1 (verified against the checklist),
codebase passes the audit's naming/structure goals, and pure-logic tests run green.

### Phase 3 — Finalize the mesh tools (headline features)
1. **Merge Meshes window** — **v1 shipped 2026-07-09** per
   [docs/design/MERGE-MESHES-WINDOW.md](design/MERGE-MESHES-WINDOW.md):
   `MergeMeshesWindow` (UI Toolkit) + headless `MergeMeshesOperation` +
   `Mesh_Helper` extensions (pivot-space combine, rewritten UV-safe
   `WeldVertices`, `SoftenEdges`/`HardenEdges`). Delete-faces-by-material and
   vertex welding included; **v2 remains**: per-material smoothing-angle slider,
   lightmap UV2 generation, face-level ops after the DoaB port. The old
   one-click merge (`CombineMeshes.cs`) was retired.
2. **Replace Materials window** — **shipped 2026-07-09** per the TODO spec:
   `ReplaceMaterialsWindow` (UI Toolkit) + headless `ReplaceMaterialsOperation`.
   Folder scan → unique material list with per-row replacement ObjectFields
   (empty = Unchanged) → confirmed Finalize rewrites every prefab via
   LoadPrefabContents/SaveAsPrefabAsset. **Phase 3 is complete.**

### Phase 4 — Workflow improvements

**Shipped 2026-07-09:** folder relocation (asmdef-anchored root discovery +
self-healing settings paths), redesigned raycast Eraser with red-outline
targeting (anything under the MAST Holder), Hide Prefabs Above (pivot-Y rule,
toolbar toggle + Settings height, SceneVisibilityManager-based), palette
thumbnail size setting, and Prefab Creator final-page mesh modifiers + Weld
Vertices. **On hold per Keith:** the holder-oriented grid (position + rotation,
any angle — design recorded in TODO.md; supersedes the old grid-axis and
grid-follows-holder items).

**Placement engine upgrade — port from DoaB** (decided 2026-07-09, after bug fixes):
Keith's DoaB project (`C:\GameDev\Unity\DoaB`) has a runtime scene builder whose
placement machinery comes to MAST:
- **Occupancy system** (`SceneBuilder/SceneBuilderController.cs`): cell-based
  occupancy map (`AreAnyCellsOccupied`, per-cell occupancy colliders, occupancy
  preview material) → "keep 2 items from occupying the same area", replacing the
  point-check in `Placement.GameObjectAlreadyHere()`.
- **Face-based placement** (`TryGetOccupancyHit` → hit cell + normal + adjacent
  cell; `Services/FaceTopologyService.cs` for cached flat-face detection on
  meshes) → "place an item on another item from its face".
- Also of interest: `SceneBuilderHistory.cs`, `SceneGridVisual.cs`, snapping
  settings (height step, incremental rotation). More features TBD.
- **Grid:** axis selection (Y/X/Z) in settings; grid follows the MAST Holder GameObject.
- **Eraser redesign:** hit-collision at the pointer with a red outline preview of
  what will be deleted.
- **Draw Continuous:** use a model-sized bounding box for overlap tests instead of a
  single grid cell.
- **Palette:** configurable thumbnail size (one value, square, prefabs + materials).
- **Settings:** "Hide Prefabs Above" flag + height value (work on interiors under a roof).
- **Prefab Creator final page:** per-mesh position/scale/rotation modifiers baked into
  meshes (parents stay at identity); optional vertex welding (deferred earlier — revisit).

### Phase 5 — Rendering pipeline strategy
- **Done for the tool (2026-07-09):** URP is MAST's default — the grid/eraser/
  paint-area materials ship on the `MAST/URP/*` shaders — and
  `RenderPipelineUtil.ApplyPipelineShaders()` (called when the window opens)
  detects the active pipeline via `GraphicsSettings.currentRenderPipeline` and
  re-points the materials at the matching variant automatically. Built-in RP
  therefore keeps working with no manual steps; the old TODO item "tool that
  swaps grid/eraser/draw shaders between SRP and URP" is superseded. Note both
  variants are currently identical unlit CG (either renders in either pipeline);
  the detection seam exists so the URP set can diverge later without breaking
  Built-in users. HDRP is not supported.
- ~~The URP story for the asset packs~~ **Out of scope (Keith, 2026-07-09):
  nothing outside `Assets/FSP/MAST/` is part of this effort** — the model kits
  (Minigolf, Modular Pixel Forest, Modular Terrain 2.0) are separate products
  and their shaders/pipeline story is not MAST's concern.

### Phase 6 — Release preparation
- Replace the 2021 `Assets/AssetStoreTools/` with current publishing tooling for
  whichever channels apply (itch.io has been MAST's home; Asset Store optional) —
  delete the old copy either way.
- Split/prune test content so the published package contains only MAST.
- Version the release (proposal: **MAST 2.0** given the refactor scope), finalize
  [CHANGELOG.md](../CHANGELOG.md), refresh store page, docs, and screenshots.
- Update the in-package `readme.txt`/`updates.txt` or retire them in favor of the
  repo docs.

## 4. Standing decisions & constraints

- **Scope is `Assets/FSP/MAST/` only (Keith, 2026-07-09).** The model kits and
  everything else in this dev project are out of scope, period — including their
  shaders, packaging, and release preparation. Phase 6 (release prep) is dropped
  from this plan accordingly.
- **No Amplify Shader Editor, ever again.** All shaders are hand-written; keep them that way.
- **Full refactor/redesign is in scope.** Behavior-frozen refactors happen in
  Phase 2; do not bolt new features onto the old architecture after Phase 1.
- **Built-in RP** remains the project pipeline; URP compatibility is achieved by
  writing pipeline-agnostic unlit CG where possible (see Phase 5 for lit content).
- Shader/property names are frozen API — renaming breaks every existing material.
- Keep the Minigolf/Modular Terrain duplicated shaders byte-identical when editing.
- `TODO.md` stays the raw idea inbox; this document is the organized plan. When an
  item ships, record it in the changelog and remove it from both.
