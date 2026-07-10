\# TODO List



\## MAST Merge Meshes

\*\*✅ SHIPPED (v1, 2026-07-09)\*\* \- built per this spec plus decisions in docs/design/MERGE-MESHES-WINDOW.md. Remaining for v2: per-material smoothing-angle slider, lightmap UV2 option, face-level operations after the DoaB port. Spec kept below for reference.



\### Merge Meshes window



\* The \*\*Use Selected GameObject\*\* button selects the \*\*GameObject\*\* in the \*\*Hierarchy\*\* window. It displays it below, like the \*\*Find Models\*\* section from the \*\*MAST Prefab Creator\*\*  

\* The \*\*Get Materials\*\* button creates a list of unique materials found in the GameObjects  

\* Below, have a \*\*Selection Grid\*\* with the Material names and the actions \\+ sub-actions to perform on each one.  

\* \*\*Merge with All\*\* \*(default)\*  

&#x20; \* \*\*Keep Edge Hardness\*\*  

&#x20; \* \*\*Make All Edges Soft\*\*  

&#x20; \* \*\*Make All Edges Hard\*\*  

\* \*\*Merge with same Material\*\*  

&#x20; \* \*\*Keep Edge Hardness\*\*  

&#x20; \* \*\*Make All Edges Soft\*\*  

&#x20; \* \*\*Make All Edges Hard\*\*  

\* \*\*Delete\*\*  

\* May also add vertex welding and recalculate smoothing angles operations here.  

\* The \*\*Perform Merge\*\* button performs the actual merge operation  

\* The user will be prompted for a save location to save the Prefab. The mesh will be saved within the Prefab.



\---



\## MAST Replace Materials tool \\- Located in the MAST tools window

\*\*✅ SHIPPED (2026\-07\-09)\*\* \- built per this spec \(replacement picking uses per\-row Material object fields instead of double\-click dialogs\). Spec kept below for reference.

\### Separate Replace Materials window



\* The \*\*Select Prefabs\*\* button allows the user to select a folder, then gets a unique list of \*\*Materials\*\* from all \*\*Prefabs\*\* in that folder.  

\* \*\*Material Selection Grid Selection Grid\*\*:  

\* Shows \*\*Current Material name \\> New Material path\*\*. If no new \*\*Material\*\* is selected, the \*\*New Material path\*\* is \*\*“Unchanged”\*\*.  

\* Doubleclick a non-replaced \*\*Material\*\* or click the \*\*Choose Replacement Material\*\* button below to allow the user to select a replacement \*\*Material\*\*.  

\* Doubleclick a replaced \*\*Material\*\* or click the \*\*Remove Replacement Material\*\* button below to remove the replacement \*\*Material\*\*.  

\* Once done, click the \*\*Finalize Material Replacements\*\* button at the bottom to replace all the materials.



\---



\## MAST Greeble Tool \(designed 2026\-07\-10, promised publicly in the v1\.5 release notes\)

\*\*✅ SHIPPED \(2026\-07\-10\)\*\* \- built per this spec \(Building/GreebleTool\.cs; toolbar button between Randomizer and Eraser; Settings \> Placement \> Greeble\)\. Awaiting in\-editor verification\. Possible v2 ideas: per\-prefab divisions override, skinned\-mesh targeting, hold\-to\-repeat placement\. Spec kept below for reference\.

Hit\-face oriented placement \- a new draw tool on the Build tab toolbar, next to the other draw tools \(new BuildMode via ToolState\)\.

\* \*\*Face targeting:\*\* raycast the pointer onto placed models, take the hit triangle, and grow the logical \*\*face\*\* by flood\-filling conjoined triangles across shared edges with matching normals \(coplanar within tolerance\) \- same idea as DoaB's FaceTopologyService, which is borrowable\.
\* \*\*Snapping:\*\* a \*\*Divisions\*\* setting \(int\)\. N divisions \= N snap points per axis at even fractions between the face edges: `i / (N + 1)` for i \= 1\.\.N\. So 1 \= center \(50%\), 2 \= 33/66, 3 \= 25/50/75\. Applies along \*\*both\*\* face axes \(N x N snap lattice in the face's 2D frame\)\.
\* \*\*Non\-rectangular faces:\*\* the lattice comes from the face's oriented bounds in its plane; discard snap points that don't sit over an actual triangle of the face \(L\-shaped conjoined regions\)\.
\* \*\*Orientation:\*\* the placed prefab's \*\*outward axis\*\* aligns with the face normal\. Outward axis is a setting: X\+/X\-, Y\+/Y\-, Z\+/Z\- \- \*\*default Y\+ \(up\)\*\* per Keith\. Rotation hotkeys spin the piece around the face normal using the usual rotation step\.
\* \*\*Occupancy:\*\* greeble placements skip the occupancy map entirely \(attach to faces, not cells\) \- they neither block nor get blocked\. \*\(confirmed by Keith: "we couldn't do this with occupancy detection active"\)\*

\---



\## MAST Ideas for later





\* \*\*BUGS:\*\* \*(all known bugs fixed — see CHANGELOG.md; report new ones here)\*  

\* \*\*Deferred from the 2026\-07\-10 audit\*\* \*(design improvements, not bugs)\*: ~~paint journal~~ \*\*✅ SHIPPED (2026\-07\-10)\*\* along with the Replace All Instances tool \(possible later addition: a "show painted objects" overlay driven by the journal\); ~~consolidate the three unique\-material scanners and the two save\-prefab\-with\-embedded\-meshes implementations~~ \*\*✅ SHIPPED (2026\-07\-10)\*\* \(the Prefab Creator's name\-keyed extract scan stays by design\); ~~rename one of the two PrefabCreator\.cs files~~ \*\*✅ DONE (2026\-07\-10)\*\* \(now PrefabCreatorOperation\.cs\); ~~share window UI scaffolding between Merge Meshes and Replace Materials~~ \*\*✅ DONE (2026\-07\-10)\*\* \(WindowChrome, all five windows\); thumbnail PNGs exceed the size setting on HiDPI displays; occupancy raycast could use DDA instead of scanning all cells; footprint cache never trims; event\-driven UI sync instead of 150ms polling\.  

\* \*\*Occupancy system\*\* \*\*✅ SHIPPED \(2026\-07\-09\)\*\* \- borrowed from the DoaB scene builder: cell\-accurate footprints \(SAT triangle\-vs\-cell test with a claim margin\), overlap blocking replaces the interim bounds check, face\-adjacent placement \(point at a placed model to build against that face\), math\-only occupancy raycast \(no colliders added to the scene\). Settings: Placement \> Occupancy \(Place Against Faces, Cell Claim Margin\).  

\* \*\*Holder\-oriented grid\*\* \*\*✅ SHIPPED \(2026\-07\-09\)\*\* \- the grid is now a plane of the MAST Holder's LOCAL space \(position \+ rotation \+ scale, any angle\), following the holder live. All placement math \(snapping, rotation hotkeys, offsets, placement raycast, paint area, occupancy, hide\-above\) runs in holder\-local "grid space" via Building/GridSpace and converts back to world at the edges. The grid unit sizes in Settings stay authoritative \- holder scale is a MULTIPLIER on top \(per Keith\), so a 2x holder gives 2x cells and placed prefabs scale with it as children. Possible later refinement: choose which holder\-local plane \(XZ/XY/YZ\) \- XZ only for now.  

\* \*\*Tools Menu:\*\*  

&#x20; \* ~~Simple tool that swaps shaders on the grid, eraser, and draw continuous prefabs between SRP and URP.~~ \*(obsolete \- MAST now auto\-detects the pipeline and swaps its material shaders itself)\*  


\* \*\*Prefab Creator \\- Final Page:\*\*  

\* \*\*Finalize tools\*\*  

&#x20; \* \*\*Merge Meshes\*\*  

&#x20;   \* Add an option to \*\*smooth faces\*\* with certain materials \\- possibly have it calculate this by angle.  



\---



\## Later On (Research Needed)

&#x20; \* \*(empty — the MagicaVoxel duplicate-material-name fix and the randomizer first-prefab fix from this section shipped; see CHANGELOG.md)\*

