# Tutorial 5: High-fidelity terrain for Blender renders

This tutorial shows how to build a high-detail terrain for offline rendering inside Blender, using Stonehenge as the example.

## Choose a terrain layout for Blender

Terregio offers two layouts in **Terrain layout**:

- **Site + surroundings**: builds a detailed site square surrounded by context rings with Earth curvature, optional viewshed culling, error-bounded simplification, and object-space normal maps on distant rings. Chunk photos are capped at `2048 px` on the **PC and console (Nanite)** target.
- **Classic rings**: builds nested rings of unsimplified regular grids (`128` to `1024` quads per ring) with no viewshed culling, no normal maps, and no data maps. With **Imagery** set to **High**, chunk textures can reach `4096 px`.

Use **Site + surroundings** for most Blender scenes that need a real horizon, Earth curvature, and object-space normal maps. Use **Classic rings** when you want an unsimplified regular grid or `4096 px` chunk textures.

## Approach A: High-fidelity Site + surroundings (recommended)

1. Save your `.blend` file in a project folder, for example `MyRenderProject/stonehenge_render.blend`.
2. Press **N** in the 3D Viewport and open the **Terregio** tab.
3. Enter `51.1789, -1.8262` in **Lat, lon**.
4. Enter `StonehengeRender` in **Site name**.
5. Set **Terrain layout** to **Site + surroundings**.
6. Set **Target platform** to **PC and console (Nanite)**.
   This builds one full-detail mesh per chunk, caps chunk photos at `2048 px` on every ring, and disables automatic texture size halving.
7. Set **Quality** to **Best**.
   Best sets **Site error (cm)** to `1.0`, **Min growth (m/km)** to `0.25`, **Imagery** to **High** (up to zoom 21), **Texels per quad** to `4`, and **Normal maps** to on.
8. Set **Site size** to **500 m** or **1000 m**, and set **Context radius** to **40 km** or **80 km**.
9. Open the **Detail** sub-panel if you want tighter geometry control:
   - Lower **Site error (cm)** (minimum `0.1 cm`) for closer agreement with the elevation data.
   - Untick **Auto error growth** if you want Terregio to keep your exact **Error growth (m/km)** instead of raising simplification to fit **Tris**. (Quality changes to **Custom**.)
   - Keep **Site resolution** on **Auto** so Terregio uses the finest native elevation source at the site.
10. Open the **Viewshed** sub-panel.
    - If your camera stays at ground level inside the site, leave **Viewshed** on **Drop hidden chunks**.
    - If your camera will fly above or outside the site, set **Viewshed** to **Off** so every distant chunk is present.
11. Open **Chunks and output** and make sure that **Texture format** is set to **PNG** (lossless).
12. Click **Generate**.

Great Britain has no built-in national aerial imagery provider in Terregio, so Stonehenge builds as neutral gray terrain by default. That neutral gray surface is normal. To show aerial photos on this site, configure a permitted **Fallback imagery URL** in add-on Preferences (see [Global imagery fallback](../data-sources.md#global-imagery-fallback)), or use a site with built-in national imagery such as Grand Canyon South Rim (`36.0544, -112.1401`).

### Verify accuracy and light with the real sun

1. Switch Viewport Shading to **Material Preview** or **Rendered**.
   Because **Normal maps** is on, distant rings shade with object-space normal maps in Blender.
2. Open **Detail** and click **Check fidelity** to compare the site mesh against the source elevation data. Open the generated heat map in Blender's **Image Editor** to inspect any differences. See [Fidelity report](../fidelity.md).
3. To light the scene with the real sun, enable Blender's **Sun Position** add-on. Terregio sets **Sun Position** to the terrain origin on generation, or you can click **Set Sun Position from terrain** under **Location**. See [Geolocation](../geolocation.md#blender-the-real-sun).
4. Adjust camera and viewport clipping before final rendering, because Terregio sets viewport clipping to `1 m` and `10000 km` when **Adjust clipping** is on.
5. Press **Ctrl+S** to save the `.blend` file.

## Approach B: High-fidelity Classic rings

Use this approach when you want an unsimplified regular mesh grid or `4096 px` chunk textures.

1. Set **Terrain layout** to **Classic rings**.
2. Set **DEM preset** to **High** (`512` quads per ring) or **Ultra** (`1024` quads per ring).
3. Set **Imagery** to **High** (imagery up to zoom 21, chunk textures up to `4096 px`).
4. Set **Centre resolution** to **Auto** and **Texels per quad** to **4** or **8**.
5. Open **Chunks and output** and make sure that **Texture format** is **PNG**.
6. Click **Generate**.

## Next steps

To understand the exact budget limits and how **PC and console (Nanite)** handles budgets, see [Tutorial 6: PC/Nanite builds and how budgets work](./06-pc-nanite-and-budgets.md).
