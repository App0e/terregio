# Tutorial 2: Generate your first terrain and import it into a project

This tutorial builds a quick test terrain at Grand Canyon South Rim (covered by public USGS 3DEP elevation and NAIP aerial imagery), exports it as glTF (`.glb`), and explains how to import it into your 3D project.

## Step 1: Save a project file

Terregio writes chunk textures into a `textures/` folder next to your `.blend` file.

1. Open Blender and create a new file.
2. Open the **File** menu and select **Save**.
3. Save the file into a project folder, for example `MyTerrainProject/grand_canyon.blend`.
4. If you want textures stored inside the `.blend` file instead, open **Chunks and output** in the **Terregio** panel and tick **Pack textures**.

## Step 2: Generate a quick test terrain

1. Press **N** in the 3D Viewport and click the **Terregio** tab.
2. Enter `36.0544, -112.1401` in **Lat, lon**.
   You can copy coordinates for any other place from a map.
3. Enter `GrandCanyonSouthRim` in **Site name**.
   If you leave **Site name** blank, Terregio names the terrain from the coordinates.
4. Make sure that **Terrain layout** is set to **Site + surroundings**.
5. Set **Quality** to **Draft**.
6. Set **Context radius** to **5 km**.
7. Click **Generate**.
8. If **Auto** site resolution lookup fails (for example when USGS 3DEP does not answer in time), open **Detail**, set **Site resolution** to **1 m**, and click **Generate** again.

The first run at a new location downloads elevation and imagery tiles and can take a few minutes. Later runs at the same location reuse the cached tiles. Blender stays responsive during generation, and you can press **Esc** or click **Cancel** to stop.

Outside national imagery coverage (for example in Great Britain), Terregio builds neutral gray terrain by default unless you configure a permitted **Fallback imagery URL** in add-on Preferences. See [Global imagery fallback](../data-sources.md#global-imagery-fallback).

## Step 3: View and save the terrain

1. In the top-right corner of the 3D Viewport, switch Viewport Shading to **Material Preview** or **Rendered**.
   Aerial imagery from USGS NAIP now appears on the terrain.
2. Open **Budget (last terrain)** in the **Terregio** panel and read the status line and any warnings.
3. Press **Ctrl+S** to save the `.blend` file.

## Step 4: Export chunks as glTF for your project

Use glTF (`.glb`) to bring Terregio terrain into general 3D editors, web viewers, or game engines.

1. Select the terrain root empty (`GrandCanyonSouthRim`) or any chunk object in the 3D Viewport.
2. Click **Export chunks (glTF)** in the **Terregio** panel.
3. Choose an output folder and file name, for example `grand_canyon_terrain.glb`.
4. In the file browser sidebar, set **Files** to one of these options:
   - **One file per chunk** (default): writes `<chunk name>.glb` for every chunk into a subfolder named after your chosen file name (for example `grand_canyon_terrain/`). Tick **Overwrite existing files** if you want to replace an earlier export in that subfolder.
   - **One file**: writes one `.glb` file with the root empty and every chunk as a separate node.
5. Click **Export chunks**.

Terregio writes `ATTRIBUTION.txt` and `georef.json` beside the exported `.glb` file or files.

## Step 5: Import the glTF handoff into your project

1. Open your target 3D tool or engine and run its standard glTF or `.glb` import command.
2. If you exported **One file per chunk**, import the `.glb` files from the export subfolder into your scene. Each chunk keeps its world position, object name, aerial photo texture, and custom properties as glTF extras (`terregio_lod`, `terregio_chunk_x`, `terregio_chunk_y`, `terregio_ground_res_m`, `terregio_source_ids`, and `terregio_attribution`).
3. If you exported **One file**, import the single `.glb` file. The root node carries `terregio_georef` in its extras.
4. Keep `ATTRIBUTION.txt` with your project and derived work to satisfy data provider license terms.

Notes on glTF exports:

- glTF only supports tangent-space normal maps, so Terregio detaches object-space normal maps during glTF export.
- Data map PNG files are not copied by **Export chunks (glTF)**.

## Optional: Import into Unreal Engine 5.6 or later

If your project uses Unreal Engine 5.6 or later and you want FBX chunks with authored LODs, Nanite, shared materials, collision, or a PC Landscape, use **Export for Unreal** instead of glTF. See [Unreal workflow (optional)](../unreal.md) for the full export steps and the `terregio_import.py` import guide.

## Next steps

- For standalone headsets, see [Tutorial 3: Standalone VR terrain for Quest 3](./03-standalone-vr-quest-3.md).
- For desktop engines and PC VR, see [Tutorial 4: General PC terrain](./04-general-pc.md).
- For offline renders in Blender, see [Tutorial 5: High-fidelity terrain for Blender](./05-high-fidelity-blender.md).
