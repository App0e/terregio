# Terregio: Parameters

## Terregio Blender panel

The panel is in the 3D Viewport sidebar under the **Terregio** tab.

The main panel holds the everyday controls:

- Location and layout: **Lat, lon**, **Site name**, **Re-center**, and **Terrain layout**.
- **Site + surroundings** layout: **Target platform**, budget numbers (**Tris** and **Chunks**), **Quality**, **Site size**, **Context radius**, and **Data maps**.
- **Classic rings** layout: **DEM preset**, **Imagery**, **Centre resolution**, **Texels per quad**, and **Spike filter**.
- **Budget (last terrain)** (shown after generation), **Generate** (or **Cancel**), **Terrain to replace**, **Replace Terrain**, **Export chunks (glTF)**, and **Export for Unreal**.

The remaining controls live in collapsed sub-panels below the main panel:

- **Detail** (**Site + surroundings** layout): **Site error (cm)**, **Auto error growth**, **Min growth (m/km)** (or **Error growth (m/km)** when Auto is off), **Normal maps**, LOD settings, **Check fidelity**, **Imagery**, **Site resolution**, **Texels per quad**, and **Spike filter**.
- **Viewshed** (**Site + surroundings** layout): **Viewshed**, **Eye height**, **Extra height**, **Observer spacing**, **Earth curvature**, and **Refraction**.
- **Chunks and output**: **Chunk size**, **Skirts**, **Skirt depth**, **Projection**, **Chunk origin**, **Texture format**, **Pack textures**, **Snap centre to z=0**, **Clamp to sea level**, and **Adjust clipping**.
- **Location**: georeference summary, **Set Sun Position from terrain**, and **Export horizon for Stellarium**.
- **Sources**: read-only list of data sources covering the center point, plus **Local elevation** files and **Grid point cloud to DTM…**.
- **Advanced**: **DEM max res** and **Imagery max res**.

## Parameters

### Lat, lon

The center point of the generated terrain in latitude and longitude, separated by a comma. Enter a known position, or copy it from Google Maps as described in [First terrain in Blender](../README.md#first-terrain-in-blender).

### Site name

The name of the place, for example `Stonehenge`. It names the terrain and every asset Terregio creates from it in Blender and Unreal. Terregio converts it to PascalCase ASCII (`sample site` becomes `SampleSite`). If you leave it empty, Terregio builds a name from the coordinates, for example `Site_N51d179_W001d826`.

If a terrain or collection in the file already uses the name, the new terrain gets `_2`, `_3`, and so on. In Unreal, that creates a new folder and a new site instance (`MI_<Name>_2_Terrain`) without the layer setup of the first one. Use **Terrain to replace** and **Replace Terrain** to rebuild a terrain under the same name. Latin letters without an ASCII form are spelled out (`Ærø` becomes `Aero`, `Łódź` becomes `Lodz`). Scripts other than Latin fall back to the coordinate name, so type a Latin name for those.

| What | Name |
|---|---|
| Root empty and collection | `SampleSite` |
| Chunk object and mesh | `SampleSite_L01_E03_N02` (ring 1, third chunk east and second north of the site center, using `W`, `S`, and `C00` for the center line) |
| LOD meshes | `SampleSite_L01_E03_N02_LOD1` and higher |
| Material | `MI_SampleSite_L01_E03_N02` |
| Textures | `T_SampleSite_L01_E03_N02_D` (photo), `_N` (normal map), `_M0` and `_M1` (data maps) |
| Unreal | `SM_` static mesh, `MI_` material instance, `T_` textures (see [Unreal workflow](./unreal.md)) |

### Terrain layout

- **Site + surroundings** (default): builds a detailed walkable site and simpler context rings farther out. Choose **Quest 3 (standalone VR)**, **PC VR**, or **PC and console (Nanite)** under **Target platform**.
- **Classic rings**: builds nested rings of unsimplified regular grids using **DEM preset** and **Imagery**. Classic rings does not use target budgets, viewshed culling, LOD chains, normal maps, or data maps.

### Quality (Site + surroundings layout)

One preset that sets six detail controls together. **Balanced** is the default and matches the default values of the individual controls. **Target platform** is separate, so budgets still come from **Target platform**.

- **Draft**: fast first build with coarser detail and lower imagery resolution.
- **Balanced**: good detail within the target platform's budget.
- **Best**: finest site detail and sharper imagery, with larger downloads and higher memory use.
- **Custom**: shown automatically when you edit a controlled setting by hand. Choosing **Custom** changes nothing. Editing the values back to a preset's exact values selects that preset again.

| Setting | Draft | Balanced | Best |
|---|---|---|---|
| Site error (cm) | `5.0` | `3.0` | `1.0` |
| Auto error growth | On | On | On |
| Min growth (m/km) | `1.0` | `0.5` | `0.25` |
| Imagery | Low | Medium | High |
| Texels per quad | `2` | `4` | `4` |
| Normal maps | Off | On | On |

**Imagery** and **Texels per quad** are shared with **Classic rings**, so changing **Quality** in **Site + surroundings** also updates those two fields in **Classic rings**.

### Site + surroundings options

- **Site size** (`100 m`, `200 m`, `300 m`, `500 m`, `1000 m`, default `300 m`): side of the square site area. Terregio builds the site at the best native resolution that the DEM service reports for the center point (**Site resolution** can override it). The built square rounds up to whole chunks, so it is at least the requested size. Site perimeter and triangle budget calculations use the built site area.
- **Context radius** (`5 km`, `10 km`, `20 km`, `40 km`, `80 km`, default `40 km`): context rings outside the site halve in resolution and stop at this distance.
- **Viewshed**: **Drop hidden chunks** (default) removes context chunks that no observer on the site can see, keeping a one-chunk safety margin and every skyline chunk. **Simplify hidden chunks** keeps hidden chunks with a 16 x larger error bound. **Off** keeps every chunk. **Eye height** (`1.7 m`), **Extra height** (for towers or raised viewpoints), and **Observer spacing** (`25 m`, at most `21 x 21` observers) define the observers.
- **Earth curvature** and **Refraction** (`0.13`): lower distant terrain by the curvature drop, reduced by refraction, in the **Orthographic** projection. Setting **Refraction** to `0` applies the pure geometric drop.
- **Site error (cm)** (default `3.0`, minimum `0.1`) and **Error growth (m/km)** (default `0.5`, minimum `0.0`): maximum vertical error of the simplified mesh inside the site, and its growth with distance from the site edge. Terregio checks the error against every elevation sample.
- **Target platform** (**Quest 3 (standalone VR)** by default): sets the editable **Tris** (minimum `10,000`, slider soft maximum `20,000,000`) and **Chunks** (minimum `1`, slider soft maximum `5,000`) budgets, plus the field of view and screen size used for the in-view estimate and LOD distances.
  - **Quest 3 (standalone VR)**: `400,000` triangles, `60` chunks, 4 authored LODs, `256 MB` texture budget.
  - **PC VR**: `1,500,000` triangles, `250` chunks, 4 authored LODs (Nanite off), `1024 MB` texture budget.
  - **PC and console (Nanite)**: one full-detail LOD per chunk (LOD controls disabled, Nanite enabled in Unreal), `8,000,000` triangles and `2,000` chunks as a memory guard, and no texture memory budget (Unreal streams mips).
- **Auto error growth** (on by default): raises the error growth until the terrain triangles in view at LOD0 fit **Tris**, up to `20 m/km`. When on, the error growth field is labeled **Min growth (m/km)**. **Site error (cm)** is never changed. If the site alone exceeds **Tris**, the context uses `20 m/km` and a warning reports the site's triangle count. There is no "unlimited" budget switch in Terregio 0.6.3. To disable budget-driven simplification, untick **Auto error growth** in **Detail** and optionally raise **Tris** and **Chunks**. See [Tutorial 6: PC/Nanite builds and how Terregio budgets work](./tutorials/06-pc-nanite-and-budgets.md).
- **LODs** (`4`), **LOD factor** (`4.0`), and **LOD pixel error** (`1.0` pixel): number of mesh LODs per chunk, error ratio between LODs, and screen error at which Unreal switches LOD. Identical coarse LODs are dropped. These three fields are disabled when **Target platform** is **PC and console (Nanite)**.
- **Data maps** (off by default): writes two RGBA mask textures per chunk at DEM resolution (slope, convexity, sky-view, height, flow, wetness, northness, and large-scale convexity) and a second UV map `UVMap_Data` for Unreal auto-materials and scatter. See [Data maps](./data-maps.md).
- **Normal maps** (in **Detail**, on by default in **Balanced** and **Best**): writes an object-space normal map per chunk outside the site from finer elevation data than the chunk mesh, so distant ridges and gullies keep their shading. It uses the photo texture's UV map and works on every LOD. The first run at a place downloads more elevation tiles. If the available elevation data is coarser than expected, Terregio warns in the panel and Info log. See [Normal maps](./normal-maps.md).

### DEM and imagery presets

- **DEM preset** (**Classic rings** only): **Low** (`128`), **Medium** (`256`), **High** (`512`), or **Ultra** (`1024`) quads per ring side, which also sets the coarsest ring.
- **Imagery**: **Low** (up to zoom 19, max `1024 px`), **Medium** (up to zoom 20, max `2048 px`), or **High** (up to zoom 21, max `4096 px`). In **Site + surroundings**, the target platform's photo cap still applies (`2048 px` max on **PC and console (Nanite)**, `1024 px` max on **PC VR** and **Quest 3**).

Higher presets increase file sizes and generation times. See [Performance](./performance.md).

### Centre resolution (Site resolution in Site + surroundings)

The vertex spacing of the center ring in **Classic rings**, or of the site area in **Site + surroundings**.

- **Auto** (default): uses the finest native resolution reported by the DEM service at the center point (for example zoom 18 where a 1 m LiDAR source exists). If a source that can be finer does not report its resolution (for example when USGS 3DEP gives no reply after two tries), **Auto** stops **Generate** with a message.
- **0.5 m**, **1 m**, **2 m**, and **5 m**: selects the zoom whose spacing at this latitude is nearest the chosen value, with a warning if the oversampling check is skipped.

**DEM preset** (in **Classic rings**) and **DEM max res** (in **Advanced**) still cap the result.

### Chunk size

**Auto** (default) gives site chunks of about `96 m` in **Site + surroundings** (scaling up to `512` quads for 500 m and 1000 m sites) and `64` quads in **Classic rings**. Context chunks grow with the ring spacing. Each ring is split on a square grid of chunks so every chunk has a similar vertex count. Each ring has its own collection under the root collection named after the site, and every chunk is a child of the root empty of the same name.

### Texels per quad

The texture resolution of the center ring, in texels per quad side (`1`, `2`, `4`, or `8`). Outer rings use the same zoom offset between elevation and imagery. The **Imagery** preset, the target platform's photo cap, and the best imagery source at the center cap the zoom.

### Skirts

Adds a vertical skirt of the configured **Skirt depth** (default `5.0 m`) on chunk borders to hide thin edge gaps between chunks or LODs in real-time engines. Configure **Skirts** and **Skirt depth** under **Chunks and output**.

### Chunk origin

- **Chunk centre** (default): puts each chunk's origin at the center of its bounding box for better culling bounds and float precision in engines.
- **World origin**: keeps every chunk's origin at the world origin.

### Texture format and Pack textures

Terregio saves textures as **PNG** (default, lossless) or **JPEG** (quality 90) files in a `textures/` folder next to your `.blend` file, using relative paths. Tick **Pack textures** to store textures inside the `.blend` file without leaving an external copy on disk. If the `.blend` file is not saved and **Pack textures** is off, Terregio writes textures to a temporary folder and warns you to save.

**PNG** is the default for new Blender files and files where you never changed this setting. A `.blend` file with a saved format keeps its saved choice. **JPEG** uses less disk space, but because each chunk is compressed on its own, high-contrast features that cross a chunk edge can show a faint seam.

Both layouts use sharper photos closer to the site. Terregio fades between adjoining rings where photo resolution changes:

- The fade runs inside the sharper ring along its outer edge. It starts at 8 pixels of the coarser texture, with a maximum of a quarter of the finer chunk and a minimum of 4 finer pixels.
- At the edge and within one finer pixel of it, Terregio matches the coarser color at the same ground position. Terregio filters and blends in linear light, then saves the result in sRGB.
- Rings with the same imagery zoom and aligned texel grids already share their edge colors.

#### Limits of the imagery fade

- At the finer texel centers, the coarse color matches within 1 of 255 before engine texture compression. Between centers, different texel grids can still show slight color differences on high-contrast features.
- Mipmaps and engine texture compression can also shift edge colors.
- The sharper image loses detail gradually as it approaches the edge.

### Projection

- **Orthographic** (default, recommended for chunks): creates a 2D tangent-plane terrain mesh in the WGS84 local ENU frame. Distances are accurate near the center point, and **Earth curvature** applies in this projection.
- **Geocentric**: wraps the 3D terrain mesh around the globe at 1:1 scale. Chunking is not tested in this projection.
- **Web Mercator**: creates a 2D terrain mesh matching the downloaded tile grid. Distances are stretched away from the equator.

### Snap centre to z=0

When ticked, Terregio shifts the elevation data vertically so the center sits at `z = 0`. When unticked (default), Terregio leaves the elevation data at its orthometric height above sea level.

### Re-center

When ticked (default), Terregio places the site at Blender's origin. When unticked, Terregio uses the map center saved by the last terrain in the current scene so multiple terrains line up.

1. Generate the first terrain with **Re-center** ticked.
2. Untick **Re-center** before you generate additional terrains in the same scene.

Notes on **Re-center**:

- Each Blender scene saves its own map center in the `.blend` file, so alignment keeps working after you reopen the file.
- If a scene has no terrain yet, Terregio centers the map on the new site.
- Terregio refuses a site more than `50 km` from the saved center because single-precision float coordinates lose detail farther away. Tick **Re-center** for sites farther than `50 km`.
- For scenes saved by Terregio 0.5.0 without a saved center, unticking **Re-center** uses the shared origin of the existing terrains if they agree and stay on the same side of the 180th meridian. Otherwise, Terregio asks you to tick **Re-center**.

### Adjust clipping

Blender's default viewport clipping (`0.01 m` to `1000 m`) cuts off large terrains. When **Adjust clipping** is ticked (default), Terregio sets viewport clipping to `1 m` and `10000 km` after generation. Adjust viewport and camera clipping before final rendering.

### Clamp to sea level

When ticked, Terregio clamps all elevation values below zero to `0`. Use this when ocean elevation tiles include sea-floor depth and you want a flat sea surface.

### Spike filter (Suppress DEM spikes)

Applies a thresholded median filter to suppress isolated elevation spikes. Terregio runs it only on rings whose vertex spacing is coarser than `20 m` (global fallback data). It never runs on national LiDAR rings, so real earthworks such as banks and ditches are not smoothed.

### DEM max res and Imagery max res (Advanced)

These settings cap the finest resolution Terregio will generate (**DEM max res** down to zoom 18 at `0.6 m` equator spacing, **Imagery max res** down to zoom 21 at `0.075 m` equator spacing). You can only lower the cap below the default maximum.

### Sources

Displays a read-only list of the elevation and imagery data sources covering the current center point, with their native resolution and license, plus **Local elevation** files and **Grid point cloud to DTM…**.

### Generate

Starts terrain generation in a background thread so Blender stays responsive. The 3D Viewport and status bar show progress. Press **Esc** or click **Cancel** to stop. A cancelled or failed run removes every object and file it created. A step that waits on a network reply finishes before cancellation takes effect.

### Replace Terrain

Rebuilds an existing terrain in place under the same name:

1. Switch to Object Mode.
2. Select the existing terrain under **Terrain to replace**.
3. Set the **Target platform** and detail settings for the rebuild.
4. Click **Replace Terrain** and confirm the terrain name in the dialog.

Terregio keeps the old build until the new build succeeds. Replacement removes edits you made to the generated terrain. Move any objects you added out of its collection before you replace it. Terregio keeps earlier texture files on disk for older saves of your project.

### Budget (last terrain)

After generation in **Site + surroundings**, **Budget (last terrain)** opens with a status line: **Fits the budget** or **Over budget** with the exceeded items (`triangles`, `chunks`, or `textures`). Below it are the total chunks and LOD0 triangles, the estimated chunks and triangles in view from the site center (worst horizontal view direction for the target field of view) at LOD0 and with LODs, the error growth used, the chunks and triangles removed by the viewshed, and the estimated texture memory.

**Textures** estimates the GPU memory of all chunk textures in Unreal (compressed, with mipmaps): photo `0.5` byte per texel, normal map and data maps `1.0` byte per texel. Each target sets per-ring photo (and normal map) size caps and a texture memory budget:

| Target platform | Rings 0 and 1 | Ring 2 | Ring 3 and outward | Texture budget |
|---|---|---|---|---|
| Quest 3 (standalone VR) | `1024 px` | `512 px` | `256 px` | `256 MB` |
| PC VR | `1024 px` | `1024 px` | `1024 px` | `1024 MB` |
| PC and console (Nanite) | `2048 px` | `2048 px` | `2048 px` | None (Unreal streams mips) |

The **Imagery** preset's maximum texture size also applies. If textures exceed the budget, Terregio halves the texture size of the outermost ring first, then moves inward, down to `128 px`, and adds `(sizes reduced)` to the readout. A normal map always matches its chunk photo's size because both share `UVMap`.

### Export for Unreal

Writes one FBX file per chunk and LOD, chunk textures, `terregio_unreal.json`, `georef.json`, `terregio_import.py`, and `ATTRIBUTION.txt` into a folder. See [Unreal workflow (optional)](./unreal.md).

### Export chunks (glTF)

Exports the chunks of the active (or last) generated terrain with Blender's built-in glTF exporter:

- **One file per chunk** (default): writes `<chunk name>.glb` for every chunk into a subfolder named after your chosen file name. It refuses to overwrite existing files unless **Overwrite existing files** is ticked.
- **One file**: writes one `.glb` file with every chunk as a separate node under the root empty.

Both modes write `ATTRIBUTION.txt` and `georef.json` beside the exported files, and export chunk custom properties (`terregio_lod`, `terregio_chunk_x`, `terregio_chunk_y`, `terregio_ground_res_m`, `terregio_source_ids`, `terregio_attribution`, and others) as glTF extras.

## Add-on preferences

Open **Edit**, select **Preferences**, open **Add-ons**, and expand **Terregio** to configure:

- **Cache folder**: folder for SQLite tile caches and downloaded survey archives. Leave empty to use the extension user folder.
- **Cache size limit (GB)**: maximum combined size of survey archives and tile caches (default `10.0 GB`, `0` disables automatic trimming). After a successful **Generate**, if the cache exceeds the limit, Terregio trims it to `90 %` of the limit in a background thread. It deletes the least recently used survey archives first, compacts tile databases, and then evicts the least recently used cached tiles. Files and tiles used by the generation that just finished are kept. **Generate** is unavailable while **Trimming cache…** shows.
- **Delete survey archives after use** (off by default): deletes all survey archives after a successful **Generate** (the same as **Clear archives**) before applying the cache size limit. Decoded tiles stay in the SQLite tile caches.
- **Cache size**, **Clear archives**, and **Clear tile caches**: shows the combined cache size with a warning when above the limit, and provides confirmation-guarded buttons to delete survey archives or Terregio `*.sqlite` tile databases. Both buttons are disabled while **Generate** or cache trimming runs.
- **Enabled sources**, **API keys**, **Fallback DEM URL**, and **Fallback imagery URL**: control which elevation and imagery providers Terregio queries. **Fallback imagery URL** is blank by default (disabled, leaving uncovered areas neutral gray) and accepts a permitted XYZ `{z}/{x}/{y}` PNG, JPEG, or WebP endpoint. See [Global imagery fallback](./data-sources.md#global-imagery-fallback).

### [Main page](../README.md)
- [Add-on installation](./installation.md)
- [Parameters](./parameters.md)
- [Data sources](./data-sources.md)
- [Performance](./performance.md)
- [Unreal workflow (optional)](./unreal.md)
