# Terregio: Unreal Engine workflow (optional, UE 5.6+)

This workflow is **optional**. Use it when you want to import a **Site + surroundings** terrain from Blender into Unreal Engine 5.6 or later as Static Mesh chunks with LODs, shared materials, and collision (plus an optional PC Landscape for the walkable site). If you only need terrain in Blender or glTF (`.glb`) files, see [Tutorial 2: Generate your first terrain and import it into a project](./tutorials/02-first-terrain-and-project-import.md).

> The default Landscape material and Quest-target mesh import were checked in Unreal Engine 5.8. Check import, collision, and performance on your own Unreal version and target hardware.

## Summary

1. In Blender, generate the terrain using **Site + surroundings**. See [First terrain in Blender](../README.md#first-terrain-in-blender).
2. Click **Export for Unreal** and choose an output folder.
   Terregio makes a new folder inside it, named after the site. In that folder, Terregio writes one FBX file per chunk and LOD, the chunk textures, `terregio_unreal.json`, `georef.json`, `ATTRIBUTION.txt`, and `terregio_import.py`.
3. In the Unreal editor, enable the **Python Editor Script Plugin** (and optionally **GeoReferencing**), then run `terregio_import.py` on that folder from the Output Log.
   The script imports each chunk as one Static Mesh with its LODs, builds the shared materials, configures collision, and spawns one actor per chunk.
4. On **PC VR** or **PC and console (Nanite)** targets, you can also tick **Site as Landscape (PC)** during export to build an Unreal Landscape for the walkable site with a default material (`M_<Slug>_Landscape`). See [Site as Landscape (PC)](#site-as-landscape-pc).

## What Terregio builds

- The site area is a square of whole chunks around the center (UI: `100` to `1000 m`, default `300 m`) at the finest native resolution reported by the DEM service. The built square rounds up to whole chunks, so `300 m` becomes about `384 m` with the default chunk size. Site vertices sit on DEM pixel centers so elevation samples are used directly.
- Context rings outside the site halve in resolution and stop at **Context radius** (UI: `5` to `80 km`, default `40 km`).
- In the **Orthographic** projection, **Earth curvature** lowers every vertex by its drop below the tangent plane at the center, scaled by `(1 - k)` for atmospheric refraction (`k = 0.13` by default). The drop is `1.5 mm` at `150 m`, `6.8 cm` at `1 km`, and `109 m` at `40 km`.
- Each chunk is simplified with an error bound (`3 cm` inside the site by default, growing by `0.5 m/km` outside the site), checked against every elevation sample.
- Non-Nanite targets build LOD0 and up to three coarser LODs per chunk, each with a 4 x larger error bound. All LODs keep the LOD0 vertices along chunk edges so neighbors stay crack-free. Optional edge skirts can be enabled under **Chunks and output**. Duplicate coarse LODs are dropped.
- Viewshed culling places observers `25 m` apart across the requested site (`1.7 m` eye height plus optional **Extra height**) and drops context chunks no observer can see, keeping a one-chunk margin and all skyline chunks.
- **Budget (last terrain)** reports total chunks and triangles plus the worst-case in-view estimate from the site center. For **Quest 3 (standalone VR)**, the default terrain budget is `400,000` triangles and `60` chunks in view, inside a `1.5M` triangle and `200` draw-call Quest 3 frame budget.

## Export folder

Manifest version 2 uses Unreal naming prefixes based on the site slug (`<Slug>`) and compass chunk names (`<chunk> = <Slug>_L<ring>_<E|W|C><n>_<N|S|C><n>`). Older version 1 exports continue to import as before.

| Path | Content |
|---|---|
| `meshes/SM_<chunk>_LOD<k>.fbx` | One mesh per file, pivot at the chunk origin (chunk center by default) |
| `textures/T_<chunk>_D.png` (or `.jpg`) | Chunk aerial photo (UV channel 0, PNG by default for new scenes) |
| `textures/T_<chunk>_M0.png`, `_M1.png` | Optional [data maps](./data-maps.md) (UV channel 1), imported with sRGB off and `TC_MASKS`, wired to `Mask0` and `Mask1` on `MI_<chunk>` |
| `textures/T_<chunk>_N.png` | Optional [normal map](./normal-maps.md) (object space, UV channel 0), imported with `TC_NORMALMAP`, World Normal Map group, sRGB off, and Flip Green Channel, wired to `NormalMap` on `MI_<chunk>` |
| `terregio_unreal.json` | Manifest (version 2): site slug, texture profile, material names, optional `root.georef`, chunk assets, rings, Unreal locations, LOD files, LOD screen sizes, error bounds, triangle counts, collision LOD, viewshed flags |
| `landscape/T_<Slug>_*` | Optional heightmap, layer weights, and site imagery (see [Site as Landscape (PC)](#site-as-landscape-pc)) |
| `georef.json` | Standalone copy of the georeference record |
| `terregio_import.py` | Copy of `tools/unreal/terregio_import.py` |
| `ATTRIBUTION.txt` | Data sources, licenses, and attribution. Keep this file with derived work. |

FBX settings: Apply Scalings **FBX Units Scale**, forward `-Z`, up `Y`, smoothing **Normals Only** (preserves custom split normals), triangulated, custom properties on. The manifest converts each actor location from Blender meters `(x, y, z)` to Unreal centimeters `(100 x, -100 y, 100 z)` and stores it as `location_ue_cm`.

## Import in Unreal Engine

Prerequisites:

1. In the Unreal editor, open **Edit**, select **Plugins**, enable **Python Editor Script Plugin**, and restart the editor.
2. Optional for geolocation: enable the built-in **GeoReferencing** plugin so the importer can place a `GeoReferencingSystem` actor in the level.
3. Open the level that will receive the terrain.

Import steps:

1. Open **Window**, then **Output Log**.
2. Set the command box at the bottom of the Output Log to **Cmd**.
3. Run the import script with your export folder path:

```text
py "C:/Projects/MyTerrain/export/Stonehenge/terregio_import.py" --folder "C:/Projects/MyTerrain/export/Stonehenge"
```

By default, version 2 exports import into `/Game/Terregio/<Slug>` (version 1 defaults to `/Game/Terregio`). Pass `--dest` to override the destination folder.

If you upgrade an existing level from a version 1 import to version 2, delete the old terrain actors and old `/Game/Terregio` content folder first so you do not end up with two overlapping terrains.

### Script options

- `--dest /Game/...`: destination content folder (default `/Game/Terregio/<Slug>` for v2, `/Game/Terregio` for v1).
- `--replace`: re-import every chunk, including chunks with a valid tag. Master materials and `MI_<Slug>_Terrain` stay untouched, `MI_<chunk>` updates only its chunk textures and `UseNormalMap`, and moved assets are not overwritten.
- `--no-spawn`: import assets only without placing or modifying level actors.
- `--spawn-missing`: (version 2) spawn an actor for every chunk that has no listed actor with its `TerregioChunk:<chunk>` tag. In a World Partition level, load the entire terrain region first.
- `--no-materials`: skip building and assigning materials (and disable FBX materials on v1).
- `--always-loaded`: in a World Partition level, mark spawned terrain actors as not spatially loaded (version 2 applies this only to actors spawned in the current run).
- `--rebuild-masters`: rebuild `/Game/Terregio/Materials/MF_Terregio_Layer` and `M_Terregio_Terrain` in place, in that order. This discards hand edits to both assets. The script removes their tags, checks that each graph is empty before adding nodes, and stops before touching any chunk if nodes remain.
- `--no-dynamic-shadow`: (version 2) turn **Dynamic Shadow** off on the terrain actors. This applies to new actors and to actors already in the level. Use this option with baked lighting, where a dynamic terrain shadow does not agree with the baked shadow. Do not use it with fully dynamic lighting, because the terrain then casts no shadow. In a World Partition level, load the whole terrain region first, because the script cannot change unloaded actors.

### Upgrade from Terregio 0.6.3 or earlier

A master material from Terregio 0.6.3 or earlier has graph version 1. Terregio 0.6.4 uses graph version 2.

1. Export the terrain again from Blender with Terregio 0.6.4. Use a new output folder, or tick **Overwrite**. An export from 0.6.3 or earlier contains the old import script.
2. In Unreal, run the `terregio_import.py` of the new export folder, with `--folder` set to that folder. If your first import used `--dest`, use the same `--dest`.
   Without the same `--dest`, the script makes a second set of assets in the default folder.
   The script stops at the old master and changes nothing.
3. Run the same command again with `--rebuild-masters`.

CAUTION: Do not use `--rebuild-masters` if you must keep hand edits to `MF_Terregio_Layer` or `M_Terregio_Terrain`. The rebuild discards them.

The rebuild keeps the settings on `MI_<Slug>_Terrain`. The new switches stay off on that instance until you turn them on. See [Unreal materials](./materials.md).

### What to expect during an import

- The script logs `Terregio: chunk 12 of 66, <chunk>` for each chunk.
- A first import is slow, because Unreal compresses every texture. In one test with 66 chunks and 260 textures, a first import took about 37 minutes. Later imports use the Derived Data Cache again.
- Interchange logs `No smoothing group information was found` for each FBX file. This warning is expected. The files contain custom split normals, and the script imports them.
- The engine logs `GeoReferencingSystem actor not found` when the script looks for an actor before it adds one. This line is expected.

### Interrupted imports (version 2)

To finish an interrupted import, run the same command again. If the run stopped while building the masters, pass `--rebuild-masters` as instructed in the log.

- If an interrupted run created a chunk mesh without spawning its actor, run again with `--spawn-missing`.
- A run stopped mid-import can leave a temporary asset `_TerregioImportPipeline_<id>` in `<dest>/Meshes`. Delete it manually if left behind.

The script trusts an existing asset only if its `TerregioImport` metadata tag holds the expected value:

| Asset | Tag value | Behavior without a valid tag on an ordinary import |
|---|---|---|
| `MF_Terregio_Layer`, `M_Terregio_Terrain` | Graph version | Changes nothing and stops. Run with `--rebuild-masters` |
| `MI_<Slug>_Terrain` | Site slug | Repairs the parent only, then saves and tags it |
| `SM_<chunk>`, its textures, and `MI_<chunk>` | Hash of the chunk's manifest entry | Imports the chunk again, as with `--replace` |

- The script sets the tag just before an asset's final save and removes the tag before changing an asset.
- A tagged chunk mesh is re-imported with a note if its X or Y size is less than half or more than twice the export's `bounds_m` (protecting against earlier 1/100 scale bugs in UE 5.8). Meshes of the right size keep your edits such as collision.
- A change to `root.texture_profile` or `root.nanite` alone does not change the chunk hash. Pass `--replace` after changing those settings.
- If an input file for an untagged chunk is missing, the chunk's existing assets stay untouched and the chunk counts as failed.
- If a new `MI_<Slug>_Terrain` cannot be completed, the script deletes it so the next run recreates it with default switches.

### Re-import keeps your work (version 2)

- **Actors**: the script matches chunk actors by their `TerregioChunk:<chunk>` tag. It keeps your actor's label, folder, transform, and edits without moving it to a new manifest location. It updates the actor's mesh only if the actor has no mesh or still references the chunk mesh replaced in this run. It spawns an actor only for newly created meshes without a listed actor (unless you pass `--spawn-missing`). To get a fresh actor, delete the old actor and run with `--spawn-missing`.
- **World Partition**: Unreal lists only loaded actors. Load the entire terrain region before running `--spawn-missing`, or before an import that creates meshes for chunks that already have actors.
- **Moved assets**: if you move a chunk asset in the Content Browser, Unreal leaves a redirector at its old path. If the moved asset carries a valid `TerregioImport` tag, the script uses it at its new path and does not overwrite it even with `--replace`. If it lacks a valid tag, the script skips that chunk with a note and counts it as failed. To import a fresh copy at the old path, run **Fix Up Redirectors** in the Content Browser and import again.
- **Materials**: the script sets `MI_<chunk>` on slot 0 of `SM_<chunk>` only if the slot is empty, holds an `/Engine/` default material, or already holds `MI_<chunk>`. Any other material stays untouched.
- **Your assets in Terregio folders**: the script never deletes your assets to make room. If another asset already uses a source file name (for example `SM_<chunk>_LOD0`), move or rename it and run the import again.
- **Unfinished moves**: if an imported asset failed to move to its chunk path, the script tags it `TerregioMove` and finishes the move on the next run.

### Import steps performed by `terregio_import.py` (version 2)

1. Builds `/Game/Terregio/Materials/MF_Terregio_Layer` and `M_Terregio_Terrain` once, and creates `<dest>/Materials/MI_<Slug>_Terrain` once with platform switch defaults from `root.texture_profile` (see [Unreal materials](./materials.md)). Any failure while building or validating masters aborts before touching chunks (`aborted: true`). Pass `--no-materials` to import geometry only.
2. Imports `SM_<chunk>_LOD0.fbx` with FBX materials off as Static Mesh `SM_<chunk>`:
   - Under **Interchange** (UE 5.6 default), calls `InterchangeManager.get_interchange_manager_scripted().import_asset(...)` with an `InterchangeGenericAssetsPipeline` override (`recompute_normals = False`, `import_lods = False`, `bake_meshes = True`, no auto collision, combine static meshes, no lightmap UVs, `build_nanite = False`, no FBX materials or textures). Falls back to `AssetImportTask` only if `import_asset` raises before importing.
   - Under the **legacy FBX importer** (when Interchange is disabled), uses `AssetImportTask` with `FbxImportUI` and `FbxStaticMeshImportData` (`FBXNIM_IMPORT_NORMALS`, no auto collision, no lightmap UVs).
   - Uses in-place `reimport_asset` when re-importing existing chunks under Interchange and never calls `delete_asset` on an existing canonical asset.
3. Imports LOD1+ files with `StaticMeshEditorSubsystem.import_lod`.
4. Sets LOD screen sizes from the manifest with `set_lod_screen_sizes`.
5. Disables Nanite on the mesh, or enables it when `root.nanite` is `true` (keeping `100 %` fallback triangles on ring 0).
6. Removes simple collision, sets **Collision Complexity** to **Use Complex Collision As Simple**, and sets **LOD For Collision** (default: LOD0 for the walkable rings 0 and 1, coarsest LOD for the rings farther out).
7. Imports chunk textures (`T_<chunk>_D`, `_N`, `_M0`, `_M1`) with per-role and per-platform settings, updates `Photo`, `NormalMap`, `Mask0`, `Mask1`, and `UseNormalMap` on `MI_<chunk>`, and assigns `MI_<chunk>` to slot 0 of `SM_<chunk>`.
8. Spawns Static Mesh Actors at manifest locations with static mobility in outliner folder `Terregio/<Slug>/L<ring>` and actor tags `Terregio` and `TerregioChunk:<chunk>`.
9. Configures level georeferencing when `root.georef` is present and `--no-spawn` is not set.

### Georeference

When a version 2 manifest includes `root.georef` (in the `local-enu` frame, or legacy `orthographic` / omitted frame) and `--no-spawn` is not set, `terregio_import.py` configures georeferencing:

- **Plugin enabled, no `GeoReferencingSystem` in level**: spawns one `GeoReferencingSystem` actor at `(0, 0, 0)`, sets **Planet Shape** to **Round Planet**, turns **Origin at Planet Center** and **Origin Location in Projected CRS** off, sets **Origin Latitude**, **Origin Longitude**, and **Origin Altitude** (`origin.ellipsoidal_height_m`, falling back to orthometric `origin.height_m` with a note if missing), calls `apply_settings()`, and verifies `engine_to_geographic(0, 0, 0)` within `1e-6` degrees and `1 m` altitude before tagging the actor `TerregioGeoref`. If the check fails, it removes the spawned actor and logs a note.
- **Projected CRS**: a new actor gets the WGS 84 UTM zone of the origin as **Projected CRS** (for example `EPSG:32611`). This replaces the engine default `EPSG:32631`. If the script cannot set the value, a note gives the CRS to enter by hand. The script uses the regular six-degree zones. It does not apply the special zones of Norway and Svalbard.
- **World Composition**: if the level uses World Composition (or the setting cannot be read) and no loaded level has a `GeoReferencingSystem`, the script adds none and logs a note so you do not create a duplicate across sublevels.
- **Existing `GeoReferencingSystem`**: leaves it untouched and logs a note if its origin differs by more than `1e-6` degrees or `1 m`, or uses **Origin at Planet Center**.
- **Plugin disabled**: logs a note and continues without aborting the import.
- **Coordinate alignment**: terrain actors and vertices are in a local ENU frame in centimetres (`+X` east, `+Y` south / `-Y` north, `+Z` up), matching Unreal's Round Planet surface tangent frame. For terrain that lines up with Cesium or other georeferenced content in Unreal, generate with **Earth curvature** on and **Refraction** set to `0`.

### LOD screen sizes

Unreal switches LODs by screen size, not distance. Terregio computes the screen size at which each LOD's error bound covers roughly `p` pixels (**LOD pixel error**) on the target screen height `H`: `S_k = 2 r p / (e_k H)`, where `r` is the chunk bounding radius and `e_k` is the LOD error bound. LOD0 is `1.0`. Change **LOD pixel error** in Blender to trade detail for triangle count.

### Collision

**Use Complex Collision As Simple** tests queries against the triangle mesh of the chosen collision LOD, which suits walking on terrain. Rings 0 and 1 use LOD0 by default. People walk there, and the collision surface must match the visible surface. On steep terrain, a coarser LOD can put the collision surface metres away from the visible ground. To save collision memory, set **Walkable collision LOD** to `1` in the export options (`12 cm` error bound on the site with default settings). On the **PC and console (Nanite)** target, collision uses the Nanite fallback mesh. The script keeps all the triangles in the fallback mesh on ring 0 only. Rebuild the navigation mesh after you place or re-import the terrain. Complex-as-simple meshes cannot simulate physics, which is expected for static terrain.

## Advice for Quest 3

- Epic lists Nanite support for PlayStation 5, Xbox Series S|X, and DirectX 12 SM6 PCs, not mobile or Quest. On **Quest 3 (standalone VR)** and **PC VR**, the import script disables Nanite on every chunk so authored LODs are used.
- Each chunk uses one material, so one chunk is one draw call (shared across eyes with instanced stereo or mobile multiview). Watch **Budget (last terrain)** in Blender.
- Version 2 builds one shared master (`M_Terregio_Terrain`), one site instance (`MI_<Slug>_Terrain`), and one child instance per chunk (`MI_<chunk>`), using shared clamp and wrap samplers within the 16-sampler mobile limit. On Quest 3, `UseLayerORM` defaults to off and chunk photos cap at `1024 px` (rings 0 and 1), `512 px` (ring 2), and `256 px` (ring 3+). See [Unreal materials](./materials.md#meta-quest-3-quest3).
- For one walkable site, a level without World Partition is simplest. In a World Partition level, pass `--always-loaded` so horizon chunks stay loaded, and load the whole terrain region before running `--spawn-missing`.
- If you keep terrain spatially loaded in World Partition, place context rings (`L01` and outward) in a Merged Mesh or Simplified Mesh HLOD layer and keep the site (`L00`) out of it.
- Custom split normals come from the full-resolution surface, so coarse LODs keep fine shading. Use static or stationary lighting, or a baked sky, as usual for Quest.
- **Baked lighting**: put a **Lightmass Importance Volume** around the walkable site. Set **Indirect Lighting Quality** to 4 or more and **Static Lighting Level Scale** to 1. Lower quality shows the chunk borders as seams. GPU Lightmass is faster than CPU Lightmass for a terrain of this size. Import with `--no-dynamic-shadow`.
- **Sky**: with **Mobile HDR** off, **Sky Atmosphere** renders black on Quest. Use a sky sphere mesh (for example `BP_Sky_Sphere`).
- `UseLandformRock` and `UseAntiTiling` add texture lookups, so the script leaves them off on Quest 3. See [Unreal materials](./materials.md#meta-quest-3-quest3).

## Target "PC and console (Nanite)"

Terregio exports one full-detail LOD per chunk and writes `"nanite": true` in `terregio_unreal.json`. `terregio_import.py` enables Nanite on every chunk (`set_nanite_settings(..., apply_changes=True)`), and Unreal builds continuous LOD automatically. Because a Nanite mesh's complex collision uses its fallback mesh, the script keeps `100 %` of triangles in the fallback mesh of site chunks (ring 0) so walking collision stays accurate, while context chunks keep Unreal's default fallback. Check walking collision on the site in Unreal. According to Epic, Nanite frame cost does not depend directly on triangle or draw-call counts, so the `8,000,000` triangle and `2,000` chunk defaults guard memory and file size. See [Tutorial 6: PC/Nanite builds and how Terregio budgets work](./tutorials/06-pc-nanite-and-budgets.md).

## Site as Landscape (PC)

On **PC VR** and **PC and console (Nanite)** targets, you can export the walkable site as an Unreal **Landscape** so you can sculpt it, paint layers, and place foliage with Landscape tools. Context rings remain Static Meshes around the Landscape. Quest 3 uses Static Meshes instead.

Start the import in a test level. Check that the Landscape lines up with the context rings and that collision works before you use the export in your main project.

### Export as Landscape

In **Export for Unreal**, tick **Site as Landscape (PC)** (off by default). The export refuses before writing any file if:

- the terrain targets Quest 3 (`"Landscape export is for PC targets. Quest 3 uses the static meshes."`),
- the terrain uses **Classic rings** or lacks site metadata, or
- the terrain root empty is rotated or scaled (moving the root is fine).

The export also refuses after writing chunks if more than `1 %` of Landscape samples have no mesh underneath.

Chunk files are written as usual, plus these files:

| Path | Content |
|---|---|
| `landscape/T_<Slug>_Height.png` | 16-bit grayscale heightmap, `n x n`, row 0 north |
| `landscape/T_<Slug>_Ground.png`, `_Rock.png` | 8-bit layer weights summing to `255` (Rock ramps from `0` to `255` between `30` and `45` degrees of slope) |
| `landscape/T_<Slug>_Landscape_D.jpg` | Combined site imagery texture, at most `8192 px` |

The manifest adds a `landscape` block containing `size`, `spacing_m`, `z_range_m`, `location_ue_cm`, `scale_ue`, `layers`, `files`, `sha256`, `site_chunks`, and `warnings`:

- **Area**: rectangle bounding the site chunks. Because the heightmap is square, X and Y scale differ slightly (`0.27 %` wider east-to-west at 51 degrees latitude on WGS84).
- **Size**: smallest standard Unreal Landscape size (`127`, `253`, `505`, `1009`, `2017`, `4033`, or `8129`) whose spacing on both axes is at most the site resolution (caps at `8129` with a warning).
- **Heights**: sampled from the exported site and ring-1 chunk meshes (modifiers are not exported unless applied first). Unreal computes `height_cm = (v - 32768) / 128 * ZScale + Zlocation`.
- **Atomic writes**: new Landscape files write as `*.partial` and rename only after everything succeeds. The import script refuses any file whose SHA-256 hash does not match the manifest.

### Import the Landscape

Unreal's Python API cannot create a Landscape actor from a heightmap directly, so importing takes two runs of `terregio_import.py`:

1. Run `terregio_import.py` as usual. With a `landscape` block, the script skips spawning site chunk actors (while still importing their meshes), imports the imagery and weight textures into `<dest>/Textures`, and creates `<dest>/Materials/M_<Slug>_Landscape`. Read the lines starting with `Terregio: Landscape:` in the Output Log for the material path and Landscape creation values.
2. In Unreal, open **Landscape** mode, select **Manage**, click **New**, and select **Import from File**.
   - Choose `landscape/T_<Slug>_Height.png`.
   - Enter the logged **Location** (select existing digits before typing in UE 5.8 number boxes), all three **Scale** values, **Section Size**, **Sections Per Component**, and **Number of Components**.
   - Set **Material** to `M_<Slug>_Landscape`.
   - In the **Layers** table, create or select weight-blended **Layer Info** assets for `Ground` and `Rock`. In UE 5.8, use **Auto-Fill Target Layer Assets** and tick **Create new assets in the default folder if none are found**. Open both Layer Info assets, set **Blend Method** to **Weight Blending (Legacy)**, and save them.
   - Assign `T_<Slug>_Ground.png` and `T_<Slug>_Rock.png` to their layers and click **Import**.
3. Rename the new Landscape actor in the Outliner to the logged label `Terregio_<Slug>`.
4. Run `terregio_import.py` a second time. The script sets the actor's exact location and scale from the manifest, tags it `TerregioLandscape:<hash>`, and logs the old and new transforms. Save the level.

The script only modifies a Landscape actor labeled exactly `Terregio_<Slug>` whose resolution matches `size` and whose tag is either absent or matches this heightmap (and never modifies anything when `--no-spawn` is set or when two actors share that label).

### Landscape material

`M_<Slug>_Landscape` drapes the exported aerial photo across the site (or uses a neutral base color if no imagery was exported). Re-imports reuse the saved material and keep its assignment on the actor. `--no-materials` skips creating it.

New Landscape materials set **Roughness** to `0.9` to match the surrounding Static Mesh chunks. For an older generated material with an empty **Roughness** pin, connect a **Constant** of `0.9` to **Roughness** and save.

For close-up detail, create a Material Instance from `M_<Slug>_Landscape` and assign it to the Landscape. Assign tiling sRGB base-color textures from your project (such as Fab or Quixel Megascans surfaces, acquired under their own license, for example the [Fab Standard License](https://www.fab.com/eula?lang=en)) to **Ground Detail** and **Rock Detail** with Virtual Texture Streaming turned off. Raise **Detail Strength** from `0` toward `1` to mix them over the photo using the painted Ground and Rock weights (repeating roughly every `2 m`).

### Landscape limits

- Each Landscape vertex matches the site mesh height within one 16-bit height step. Features narrower than the vertex spacing interpolate linearly.
- Because the site is a slight trapezoid on the ground, the Landscape can overlap the first context ring by a few centimeters at the edge (about `1 cm` on a `300 m` site, about `10 cm` on a `1 km` site at 51 degrees latitude).
- Landscape imagery is bounded by the chunk texture resolution (at most `8192 px` combined). A chunk without a texture leaves its cell black with a warning.
- In World Partition levels, load the entire Landscape before the second script run. If you encounter duplicated Landscape tiles on import in UE 5.7, import into a non-World-Partition level first.

## Why one FBX per LOD and a script

Blender's FBX exporter can write `LodGroup` empties (`fbx_type = "LodGroup"`), which Unreal's legacy FBX importer reads when **Import Mesh LODs** is enabled. However, Unreal 5.6 imports FBX through the Interchange framework by default, which ignores `FbxImportUI` and requires `bake_meshes = True` with `common_meshes_properties.import_lods`. `StaticMeshEditorSubsystem.import_lod` is documented for UE 5.6 and works identically with both Interchange and the legacy FBX importer, so Terregio exports each LOD as its own FBX file and `terregio_import.py` assembles them.

For LOD0 under Interchange, `ImportAssetParameters.override_pipelines` expects `Array[SoftObjectPath]`. The script duplicates `/Interchange/Pipelines/DefaultAssetsPipeline` to a temporary asset (`<dest>/Meshes/_TerregioImportPipeline_<id>`), configures it, passes its `SoftObjectPath`, and deletes that temporary copy after import.

## Sources

Epic Games, Unreal Engine 5.6 Python API:

- InterchangeManager (`get_interchange_manager_scripted`, `create_source_data`, `can_translate_source_data`, `import_asset`): https://dev.epicgames.com/documentation/en-us/unreal-engine/python-api/class/InterchangeManager?application_version=5.6
- ImportAssetParameters (`is_automated`, `replace_existing`, `destination_name`, `override_pipelines`, `reimport_asset`): https://dev.epicgames.com/documentation/en-us/unreal-engine/python-api/class/ImportAssetParameters?application_version=5.6
- InterchangeGenericAssetsPipeline (`common_meshes_properties`, `mesh_pipeline`, `material_pipeline`): https://dev.epicgames.com/documentation/en-us/unreal-engine/python-api/class/InterchangeGenericAssetsPipeline?application_version=5.6
- InterchangeGenericCommonMeshesProperties (`recompute_normals`, `import_lods`, `bake_meshes`): https://dev.epicgames.com/documentation/en-us/unreal-engine/python-api/class/InterchangeGenericCommonMeshesProperties?application_version=5.6
- InterchangeGenericMeshPipeline (`combine_static_meshes`, `import_collision`, `generate_lightmap_u_vs`, `build_nanite`): https://dev.epicgames.com/documentation/en-us/unreal-engine/python-api/class/InterchangeGenericMeshPipeline?application_version=5.6
- InterchangeGenericMaterialPipeline (`import_materials`, `texture_pipeline`): https://dev.epicgames.com/documentation/en-us/unreal-engine/python-api/class/InterchangeGenericMaterialPipeline?application_version=5.6
- InterchangeGenericTexturePipeline (`import_textures`): https://dev.epicgames.com/documentation/en-us/unreal-engine/python-api/class/InterchangeGenericTexturePipeline?application_version=5.6
- EditorAssetLibrary (`does_asset_exist`, `delete_asset`, `rename_asset`, `consolidate_assets`, `save_loaded_asset`, `get_metadata_tag`, `set_metadata_tag`, `remove_metadata_tag`): https://dev.epicgames.com/documentation/en-us/unreal-engine/python-api/class/EditorAssetLibrary?application_version=5.6
- AssetTools (`create_asset`, `import_asset_tasks`, `rename_assets`) and AssetRenameData (`asset`, `new_package_path`, `new_name`): https://dev.epicgames.com/documentation/en-us/unreal-engine/python-api/class/AssetTools?application_version=5.6 and https://dev.epicgames.com/documentation/en-us/unreal-engine/python-api/class/AssetRenameData?application_version=5.6
- StaticMeshEditorSubsystem (`import_lod`, `get_lod_count`, `remove_lods`, `set_lod_screen_sizes`, `get_nanite_settings`, `set_nanite_settings`, `remove_collisions`): https://dev.epicgames.com/documentation/en-us/unreal-engine/python-api/class/StaticMeshEditorSubsystem?application_version=5.6
- StaticMesh (`lod_for_collision`, `nanite_settings`, `body_setup`, `get_material`, `set_material`): https://dev.epicgames.com/documentation/en-us/unreal-engine/python-api/class/StaticMesh?application_version=5.6
- MaterialEditingLibrary: https://dev.epicgames.com/documentation/en-us/unreal-engine/python-api/class/MaterialEditingLibrary?application_version=5.6
- Material, MaterialInstance, MaterialInstanceConstant, SamplerSourceMode, Texture, TextureGroup: https://dev.epicgames.com/documentation/en-us/unreal-engine/python-api/class/Material?application_version=5.6 , https://dev.epicgames.com/documentation/en-us/unreal-engine/python-api/class/MaterialInstance?application_version=5.6 , https://dev.epicgames.com/documentation/en-us/unreal-engine/python-api/class/MaterialInstanceConstant?application_version=5.6 , https://dev.epicgames.com/documentation/en-us/unreal-engine/python-api/class/SamplerSourceMode?application_version=5.6 , https://dev.epicgames.com/documentation/en-us/unreal-engine/python-api/class/Texture?application_version=5.6 , https://dev.epicgames.com/documentation/en-us/unreal-engine/python-api/class/TextureGroup?application_version=5.6
- BodySetup (`collision_trace_flag`) and CollisionTraceFlag (`CTF_USE_COMPLEX_AS_SIMPLE`): https://dev.epicgames.com/documentation/en-us/unreal-engine/python-api/class/BodySetup?application_version=5.6 and https://dev.epicgames.com/documentation/en-us/unreal-engine/python-api/class/CollisionTraceFlag?application_version=5.6
- AssetImportTask, FbxImportUI, FbxStaticMeshImportData: https://dev.epicgames.com/documentation/en-us/unreal-engine/python-api/class/AssetImportTask?application_version=5.6 , https://dev.epicgames.com/documentation/en-us/unreal-engine/python-api/class/FbxImportUI?application_version=5.6 , https://dev.epicgames.com/documentation/en-us/unreal-engine/python-api/class/FbxStaticMeshImportData?application_version=5.6
- EditorActorSubsystem and UnrealEditorSubsystem: https://dev.epicgames.com/documentation/en-us/unreal-engine/python-api/class/EditorActorSubsystem?application_version=5.6 , https://dev.epicgames.com/documentation/en-us/unreal-engine/python-api/class/UnrealEditorSubsystem?application_version=5.6
- World and WorldSettings: https://dev.epicgames.com/documentation/en-us/unreal-engine/python-api/class/World?application_version=5.6 , https://dev.epicgames.com/documentation/en-us/unreal-engine/python-api/class/WorldSettings?application_version=5.6
- GeoReferencingSystem, PlanetShape, GeographicCoordinates: https://dev.epicgames.com/documentation/en-us/unreal-engine/python-api/class/GeoReferencingSystem?application_version=5.6 , https://dev.epicgames.com/documentation/en-us/unreal-engine/python-api/class/PlanetShape?application_version=5.6 , https://dev.epicgames.com/documentation/en-us/unreal-engine/python-api/class/GeographicCoordinates?application_version=5.6 , https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Plugins/GeoReferencing/AGeoReferencingSystem?application_version=5.6
- Actor, StaticMeshActor, StaticMeshComponent: https://dev.epicgames.com/documentation/en-us/unreal-engine/python-api/class/Actor?application_version=5.6 , https://dev.epicgames.com/documentation/en-us/unreal-engine/python-api/class/StaticMeshActor?application_version=5.6 , https://dev.epicgames.com/documentation/en-us/unreal-engine/python-api/class/StaticMeshComponent?application_version=5.6

Epic Games, Unreal Engine documentation:

- FBX Static Mesh Pipeline: https://dev.epicgames.com/documentation/en-us/unreal-engine/fbx-static-mesh-pipeline-in-unreal-engine
- Creating and Using LODs: https://dev.epicgames.com/documentation/en-us/unreal-engine/creating-and-using-lods-in-unreal-engine
- Simple versus Complex Collision: https://dev.epicgames.com/documentation/en-us/unreal-engine/simple-versus-complex-collision-in-unreal-engine
- Nanite supported platforms: https://dev.epicgames.com/documentation/en-us/unreal-engine/nanite-virtualized-geometry-in-unreal-engine?application_version=5.6
- World Partition: https://dev.epicgames.com/documentation/en-us/unreal-engine/world-partition-in-unreal-engine
- World Partition HLOD: https://dev.epicgames.com/documentation/en-us/unreal-engine/world-partition-hierarchical-level-of-detail-in-unreal-engine
- Georeferencing a Level in Unreal Engine: https://dev.epicgames.com/documentation/en-us/unreal-engine/georeferencing-a-level-in-unreal-engine?application_version=5.6

Blender FBX exporter source:

- https://projects.blender.org/blender/blender/src/branch/blender-v4.2-release/scripts/addons_core/io_scene_fbx/export_fbx_bin.py
- https://projects.blender.org/blender/blender/src/branch/blender-v4.2-release/scripts/addons_core/io_scene_fbx/__init__.py

If the terrain appears at the wrong scale or orientation, check the FBX import settings in Unreal. Review its LOD screen sizes and make sure that the Landscape material has its default textures.

### [Materials](./materials.md) | [Main page](../README.md)
