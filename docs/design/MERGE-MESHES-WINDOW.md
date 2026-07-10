# Merge Meshes Window — Design

**Status:** design for review (nothing implemented yet)
**Source spec:** Keith's "MAST Merge Meshes" section in [TODO.md](../../TODO.md)
**Roadmap slot:** Phase 3 headline feature

## 1. Goal

A dedicated window that merges a staged GameObject's meshes with **per-material
control**: each material can be merged into the main mesh, merged into its own
separate mesh, or deleted outright — with edge-hardness control per material —
and the result saved as a prefab with the meshes embedded. Replaces the current
one-click "Merge Meshes" button, which merges everything with no options.

## 2. What already exists (reuse, don't rewrite)

| Piece | Where | State |
| --- | --- | --- |
| Per-material combine (one submesh per material, 32-bit index) | `Mesh_Helper.CombineAllMeshesInGameObject` | Working; bakes world-space (see §6 pivot) |
| Unique material scan | `Mesh_Helper.GetUniqueMaterialListFromMeshRendererArray` | Working (identity-based since the MagicaVoxel fix) |
| Vertex welding | `Mesh_Helper.WeldVertices(mesh, delta)` | Exists, currently unused (call commented out) |
| Non-destructive source handling + exclude-from-merge flag | `CombineMeshes.MergeMeshes` (instantiates a copy; `IncludeInMerge` honors the MAST prefab component) | Working |
| Mesh embedding in prefab assets | `Prefab_Creator.AttachAllMeshesInGameObjectToPrefab` pattern (`AddObjectToAsset`) | Working |
| UI Toolkit window infrastructure | `MAST.uss`, section styles, dark/light theming, SettingsTabView patterns | Working |

## 3. Window layout (native UI Toolkit, shares MAST.uss)

```
┌─ MAST Merge Meshes ────────────────────────────────────────────┐
│ Source                                                         │
│  [Use Selected GameObject]   ▸ "Castle_Section_A"              │
│  (readout: 34 children · 18,240 verts · 9,876 tris · 7 mats)   │
│                                                                │
│ Materials                    [Get Materials] (auto after Use)  │
│  ┌──────────────────────────────────────────────────────────┐ │
│  │ ▣ StoneWall   4,300 tris   [Merge with All ▾] [Keep ▾]   │ │
│  │ ▣ WoodTrim    1,800 tris   [Merge with All ▾] [Soft ▾]   │ │
│  │ ▣ Foliage     2,100 tris   [Merge Separately ▾] [Keep ▾] │ │
│  │ ▣ HiddenFace     96 tris   [Delete ▾]        [ --- ]     │ │
│  └──────────────────────────────────────────────────────────┘ │
│  [Set All: Merge with All] [Set All Edges: Keep]               │
│                                                                │
│ Options                                                        │
│  [x] Weld duplicate vertices        tolerance [0.001]          │
│  [x] Add MeshCollider                                          │
│  [ ] Generate lightmap UVs (UV2)                               │
│  Pivot: (• Source root pivot  ○ World origin)                  │
│                                                                │
│ Result estimate: 1 merged mesh + 1 separate · 6 materials      │
│                  → ~7 draw calls (was 34)                      │
│                                    [ Perform Merge… ]          │
└────────────────────────────────────────────────────────────────┘
```

- **Use Selected GameObject** captures `Selection.activeGameObject` and shows it
  (mirrors the Prefab Creator's Find Models readout, per the spec). Row of stats
  under it so the user sees scope before merging.
- **Materials list**: one row per unique material — preview icon
  (`AssetPreview.GetAssetPreview`), name, triangle count, **Action** dropdown,
  **Edges** dropdown (disabled when Action = Delete). "Set All" buttons for bulk
  changes. Rebuilt by **Get Materials** (also runs automatically after Use
  Selected; the explicit button stays for re-scanning after scene edits).
- **Perform Merge…** opens `EditorUtility.SaveFilePanelInProject` (default
  `<Source>_Merged.prefab`), then builds and saves. Disabled with a reason label
  when there's no source or every material is Delete.

## 4. Per-material actions

| Action | Result |
| --- | --- |
| **Merge with All** (default) | Geometry joins the main combined mesh; the material becomes one submesh of it |
| **Merge Separately** ("Merge with same Material" in the spec) | All geometry using this material combines into its **own child GameObject** with a single-material mesh — for parts that need independent handling (foliage, glass, decals) |
| **Delete** | Faces using this material are dropped entirely — this **is** the "delete faces with certain materials" idea from TODO |

Output (per Keith's decisions, 2026-07-09):

```
Prefabs/
├─ Castle_Section_A_Merged.prefab           (main mesh, submesh per merge-with-all
│                                            material; "Not Merged" children ride here)
└─ Castle_Section_A_Foliage.prefab          (one SEPARATE prefab per merge-separately
                                             material, named <Source>_<MaterialName>)
```

Meshes embedded in their prefab assets via `AddObjectToAsset` (spec requirement:
"the mesh will be saved within the Prefab"). Source object untouched except being
disabled; an **instance of each new prefab is placed in the scene** at the
source's location so the result is immediately visible.

## 5. Edge hardness (per material)

Hardness is a property of vertex sharing: hard edges = split vertices with
per-face normals; soft edges = shared vertices with averaged normals. Since the
combine stage already produces **one intermediate mesh per material**, the edge
operation slots in right there, before final assembly:

| Option | Implementation |
| --- | --- |
| **Keep Edge Hardness** (default) | Pass-through — vertices/normals as authored |
| **Make All Edges Soft** | `WeldVertices` (position **and UV** aware — see caveat) → `RecalculateNormals()`, which averages across the now-shared vertices |
| **Make All Edges Hard** | Rebuild with unique vertices per triangle → `RecalculateNormals()` produces flat facets. ~20 lines, cheap |

**Caveat that must be handled:** the existing `WeldVertices` welds by position
only. Welding across a UV seam corrupts texturing. Extend it to weld only
vertices that match on position *and* UV (option flag), and use that for the
Soften path. This also makes the standalone "weld duplicate vertices" option
safe to turn on by default.

**Smoothing by angle** (TODO "recalculate smoothing angles"): Unity's
`RecalculateNormals()` has no angle parameter, so this needs the standard
custom implementation (group verts by position, accumulate face normals within
an angle threshold, split above it). Well-understood, ~60 lines — but I suggest
it as **v2**, replacing the Soft/Hard pair's blunt instrument with a 0–180°
slider per material (180 = fully soft, 0 = fully hard, making Soft/Hard just
presets of the same code path).

## 6. Pivot (the lesson we just learned twice)

`CombineAllMeshesInGameObject` bakes vertices in world space with the result at
the origin — the same root cause as the Prefab Creator pivot bug. For a merged
*prefab*, the pivot should almost always be the **source root's pivot**. Design:

- Add a `Transform pivotSpace` parameter to the combine (bake through
  `pivotSpace.worldToLocalMatrix`, same math as the Prefab Creator fix); null =
  current world-space behavior, so existing callers are unaffected.
- **Decided:** Source root pivot is the default; world origin stays as an option.
  Separate-material prefabs share the same pivot as the main merged prefab so
  they reassemble by dropping both at the same position.

## 7. Architecture

| File | Contents |
| --- | --- |
| `Scripts/Tools/GUI/MergeMeshesWindow.cs` (new) | The window: UI Toolkit `CreateGUI`, uses MAST.uss + section styles; state is plain fields (source, per-material `MergeAction`/`EdgeMode` list, options) |
| `Scripts/Tools/MeshHelper.cs` (extend) | Pure mesh ops, each `Mesh in → Mesh out` for future edit-mode tests: `WeldVertices` (+UV-aware flag), `HardenEdges`, `SoftenEdges`, pivot-space combine param; v2: `RecalculateNormals(mesh, angle)` |
| `Scripts/Tools/MergeMeshesOperation.cs` (new) | Headless build pipeline (no GUI): copy source → strip excluded → per-material intermediate meshes → per-material edge op → route by action (main merge / separate / delete) → optional weld/UV2/collider → save prefab + embed meshes. The window is a thin front-end over this, and the operation stays scriptable/testable |
| `ToolsTabView` (edit) | "Merge Meshes" button → opens the window (defaults preloaded from the current selection, so the old two-click quick merge stays fast) |

Enums: `MergeAction { MergeWithAll, MergeSeparately, Delete }`,
`EdgeMode { Keep, Soften, Harden }` — in Enum.cs alongside the others.

## 8. Delivery plan

- **v1:** window + actions + Keep/Soften/Harden + UV-aware weld + pivot choice +
  MeshCollider toggle + prefab save with embedded meshes + stats readouts.
- **v2:** per-material smoothing-angle slider (replaces Soft/Hard internals),
  lightmap UV2 generation, and — once the DoaB port lands — face-level operations
  (delete/harden *selected* faces via `FaceTopologyService` instead of whole
  materials).

## 9. Decisions (Keith, 2026-07-09)

1. **Merged prefab pivot:** source root pivot by default; world origin as option.
2. **Merge Separately output:** separate prefab files, named
   `<SourceName>_<MaterialName>.prefab`, sharing the main prefab's pivot.
3. **One-click button:** the Tools tab button opens this window (preloaded with
   the current selection); the old direct merge goes away.
4. **Scene result:** instances of the new prefab(s) are placed at the source's
   location and the source is disabled.
5. **Smoothing-angle slider:** v2, after the window ships with Keep/Soften/Harden.
