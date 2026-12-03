# Tutorial 3: Standalone VR terrain for Quest 3

This tutorial builds a terrain for standalone VR on Meta Quest 3, checks the in-view budget, and prepares it for export.

## How the Quest 3 target works

In **Site + surroundings**, **Quest 3 (standalone VR)** is the default target platform. It allocates roughly a quarter of a 1.5 million triangle and 200 draw-call Quest 3 frame budget to the terrain:

- **Tris** (LOD0 triangles in view): `400,000`
- **Chunks** (draw calls in view): `60`
- **LODs**: `4` authored mesh LODs per chunk (Nanite is off)
- **Texture budget**: `256 MB` across all chunk textures
- **Photo caps**: `1024 px` on rings 0 and 1, `512 px` on ring 2, and `256 px` on ring 3 and outward

If textures exceed `256 MB`, Terregio halves the texture size of the outermost ring first, then moves inward, down to `128 px`, until the textures fit.

## Step 1: Configure the Quest 3 build

1. Save your `.blend` file in a project folder, for example `MyVRProject/stonehenge_quest.blend`.
2. Press **N** in the 3D Viewport and open the **Terregio** tab.
3. Enter `51.1789, -1.8262` in **Lat, lon**.
4. Enter `StonehengeQuest` in **Site name**.
5. Set **Terrain layout** to **Site + surroundings**.
6. Set **Target platform** to **Quest 3 (standalone VR)**.
   Make sure that **Tris** shows `400000` and **Chunks** shows `60`.
7. Set **Quality** to **Balanced**.
   Balanced sets **Site error (cm)** to `3.0`, **Auto error growth** to on, **Min growth (m/km)** to `0.5`, **Imagery** to **Medium**, **Texels per quad** to `4`, and **Normal maps** to on.
8. Set **Site size** to **300 m** and **Context radius** to **40 km**.
   If you want a smaller download or fewer distant chunks, set **Context radius** to **20 km**.
9. Open the **Viewshed** sub-panel and make sure that **Viewshed** is set to **Drop hidden chunks**.
   This removes distant chunks that no observer on the site can see while keeping a one-chunk margin and all skyline chunks.
10. Click **Generate**.

Great Britain has no built-in national aerial imagery provider in Terregio, so Stonehenge builds as neutral gray terrain by default. That neutral gray surface is normal. To show aerial photos on this site, configure a permitted **Fallback imagery URL** in add-on Preferences (see [Global imagery fallback](../data-sources.md#global-imagery-fallback)), or use a site with built-in national imagery such as Grand Canyon South Rim (`36.0544, -112.1401`).

## Step 2: Check the budget readout

1. After generation finishes, open **Budget (last terrain)** in the **Terregio** panel.
2. Read the top status line. It shows **Fits the budget** or **Over budget** with the items that exceeded the limit.
3. Check the in-view numbers for chunks, LOD0 triangles, triangles with LODs, and texture memory.

If the build is over budget, adjust one setting and rebuild with **Replace Terrain**:

- If the site alone exceeds `400,000` triangles, choose a smaller **Site size** (for example **200 m**) or increase **Site error (cm)** in the **Detail** sub-panel.
- If chunks in view exceed `60`, reduce **Context radius** or select a larger **Chunk size** under **Chunks and output**.
- If texture memory is over `256 MB` even after automatic halving, lower **Quality** to **Draft** or turn **Normal maps** off in **Detail**.

## Step 3: Export the terrain

1. For general VR engines, click **Export chunks (glTF)** and export one `.glb` per chunk or a single `.glb` file. See [Tutorial 2](./02-first-terrain-and-project-import.md#step-4-export-chunks-as-gltf-for-your-project).
2. For Unreal Engine 5.6 or later, click **Export for Unreal** and leave **Site as Landscape (PC)** off.
   Quest 3 uses Static Mesh chunks with authored LODs, not Unreal Landscape. On import, `terregio_import.py` keeps Nanite off and sets `UseLayerORM = false` on `MI_StonehengeQuest_Terrain` to stay within mobile sampler limits. See [Unreal workflow](../unreal.md#advice-for-quest-3) and [Unreal materials](../materials.md#meta-quest-3-quest3).
3. Press **Ctrl+S** to save your `.blend` file.

## Next steps

Compare this setup with desktop builds in [Tutorial 4: General PC terrain](./04-general-pc.md).
