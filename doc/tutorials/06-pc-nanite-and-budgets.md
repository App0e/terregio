# Tutorial 6: PC/Nanite builds and how Terregio budgets work

This tutorial explains how **PC and console (Nanite)** handles geometry and texture budgets in Terregio 0.6.3, including how to disable budget-driven simplification without promising an "unlimited" mode that does not exist.

## There is no "unlimited" budget switch

Terregio 0.6.3 does not have an "unlimited" toggle for triangles or chunks. Instead, budgets work through three separate controls:

1. **Tris** (`budget_triangles`): an editable integer (minimum `10,000`, slider soft maximum `20,000,000`). You can type a larger integer up to Blender's 32-bit integer limit. **PC and console (Nanite)** fills this with `8,000,000` as a memory and file-size guard.
2. **Chunks** (`budget_chunks`): an editable integer (minimum `1`, slider soft maximum `5,000`). You can type a larger integer. **PC and console (Nanite)** fills this with `2,000`.
3. **Auto error growth** (in the **Detail** sub-panel): when on, Terregio raises **Error growth** from **Min growth** up to `20 m/km` until the estimated LOD0 triangles in view fit **Tris**. It never changes **Site error (cm)**. When off, Terregio does not simplify to meet **Tris** at all. It builds every chunk at your exact **Site error (cm)** and **Error growth (m/km)** values, and **Tris** and **Chunks** only trigger status warnings in **Budget (last terrain)**.

Texture memory works differently on **PC and console (Nanite)**:

- There is no texture memory budget limit (`texture_budget_mb` is unset). Unreal uses mip streaming, and the **Budget (last terrain)** panel prints `(streamed)`.
- Chunk photo and normal map sizes are still capped at `2048 px` per chunk on every ring by the **PC and console (Nanite)** target (and by the **Imagery** preset if you choose **Low** at `1024 px`). Setting **Imagery** to **High** raises the maximum imagery zoom to zoom 21, while chunk photo size stays at most `2048 px` in **Site + surroundings**.

## Real limits that still apply

Even with **Auto error growth** off and high **Tris** and **Chunks** values, these limits still apply:

- **Site error (cm)** has a minimum of `0.1 cm`.
- **Error growth (m/km)** has a minimum of `0.0 m/km`.
- **Site size** has a maximum of `1000 m`.
- **Context radius** has a maximum of `80 km`.
- **Chunk size** has a maximum of `512 quads`.
- Elevation detail cannot exceed the source's native resolution or **DEM max res** in **Advanced** (zoom 18, about `0.6 m` at the equator).
- Your machine's RAM, GPU VRAM, disk space, and download time limit how large a build you can finish and import.

## Step 1: Build a PC/Nanite terrain with generous or disabled budget fitting

1. Save your `.blend` file in a project folder, for example `MyNaniteProject/stonehenge_nanite.blend`.
2. Press **N** in the 3D Viewport and open the **Terregio** tab.
3. Enter `51.1789, -1.8262` in **Lat, lon**.
4. Enter `StonehengeNanite` in **Site name**.
5. Set **Terrain layout** to **Site + surroundings**.
6. Set **Target platform** to **PC and console (Nanite)**.
   Terregio sets **Tris** to `8000000` and **Chunks** to `2000`. In **Detail**, the **LODs**, **LOD factor**, and **LOD pixel error** controls become disabled because Nanite builds its own continuous LOD from one full-detail mesh per chunk.
7. Set **Quality** to **Best**.
8. Set **Site size** to **500 m** and **Context radius** to **40 km**.
9. Choose how you want budgets to behave:
   - **Keep the 8M / 2000 guard**: leave **Auto error growth** on and keep **Tris** at `8000000`. Terregio only increases distant simplification if the in-view LOD0 count exceeds 8 million triangles.
   - **Disable budget-driven simplification**: open **Detail** and untick **Auto error growth**. Set **Site error (cm)** (for example `1.0` or `0.5`) and **Error growth (m/km)** (for example `0.25` or `0.1`). If you do not want a warning in **Budget (last terrain)**, also raise **Tris** (for example `20000000`) and **Chunks** (for example `5000`).
10. Click **Generate**.

Great Britain has no built-in national aerial imagery provider in Terregio, so Stonehenge builds as neutral gray terrain by default. That neutral gray surface is normal. To show aerial photos on this site, configure a permitted **Fallback imagery URL** in add-on Preferences (see [Global imagery fallback](../data-sources.md#global-imagery-fallback)), or use a site with built-in national imagery such as Grand Canyon South Rim (`36.0544, -112.1401`).

## Step 2: Inspect the Budget readout

1. Open **Budget (last terrain)** in the **Terregio** panel.
2. Confirm that **Target** reads `PC and console (Nanite) (one LOD, Nanite in Unreal)`.
3. Confirm that **Textures** shows `(streamed)` and **Error growth** shows `(manual)` if you turned **Auto error growth** off, or `(auto, minimum fits)` / `(auto, fitted to budget)` if you left it on.
4. Press **Ctrl+S** to save the `.blend` file.

## Step 3: Export for Unreal Engine with Nanite (optional)

1. Click **Export for Unreal** and choose an export folder.
2. If you want to sculpt or paint the walkable site in Unreal, tick **Site as Landscape (PC)** in the export options.
3. Run `terregio_import.py` in Unreal Engine 5.6 or later as described in [Unreal workflow](../unreal.md#import-in-unreal-engine).

Because `terregio_unreal.json` sets `"nanite": true`, `terregio_import.py` enables Nanite on every imported chunk mesh and keeps 100 % of the fallback triangles on site chunks (ring 0) so complex-as-simple walking collision matches the ground. See [Target "PC and console (Nanite)"](../unreal.md#target-pc-and-console-nanite).
