# Tutorial 4: General PC terrain (and how it differs from PC VR)

This tutorial builds a desktop PC terrain at Stonehenge and explains when to pick **PC and console (Nanite)** versus **PC VR**.

## PC and console (Nanite) versus PC VR

In **Site + surroundings**, Terregio has two desktop targets:

| Setting | PC and console (Nanite) | PC VR |
|---|---|---|
| Intended use | Flat-screen PC, console, and Nanite workflows | Tethered desktop VR headsets |
| Field of view for budget estimate | `90` degrees | `104` degrees |
| Default **Tris** / **Chunks** in view | `8,000,000` / `2,000` | `1,500,000` / `250` |
| Mesh LODs per chunk | `1` full-detail LOD (LOD controls disabled) | `4` authored LODs (Nanite off) |
| Chunk photo size cap | `2048 px` on all rings | `1024 px` on all rings |
| Texture memory budget | None (Unreal streams mips) | `1024 MB` |
| Unreal `UseLayerORM` default | On | On |

Use **PC and console (Nanite)** for flat-screen PC projects, Unreal Nanite builds, or any engine where you want one full-detail mesh per chunk. Use **PC VR** for desktop VR headsets, or when a non-Nanite PC engine needs authored mesh LOD chains (LOD0 to LOD3).

## Step 1: Set up a general PC build

1. Save your `.blend` file in a project folder, for example `MyPCProject/stonehenge_pc.blend`.
2. Press **N** in the 3D Viewport and click the **Terregio** tab.
3. Enter `51.1789, -1.8262` in **Lat, lon**.
4. Enter `StonehengePC` in **Site name**.
5. Set **Terrain layout** to **Site + surroundings**.
6. Choose your **Target platform**:
   - Select **PC and console (Nanite)** for a single full-detail mesh per chunk and `2048 px` chunk photos.
   - Select **PC VR** if you are targeting a desktop VR headset or need authored LOD chains (`LODs` = `4`). You can raise **Tris** and **Chunks** by hand if your non-VR PC engine has a larger budget.
7. Set **Quality** to **Balanced** for moderate file sizes, or **Best** for finer site detail (`1.0 cm` site error) and sharper imagery.
8. Set **Site size** to **300 m** or **500 m**, and set **Context radius** to **40 km**.
9. If your Unreal material will blend ground layers by slope and wetness, tick **Data maps**.
10. Click **Generate**.

Great Britain has no built-in national aerial imagery provider in Terregio, so Stonehenge builds as neutral gray terrain by default. That neutral gray surface is normal. To show aerial photos on this site, configure a permitted **Fallback imagery URL** in add-on Preferences (see [Global imagery fallback](../data-sources.md#global-imagery-fallback)), or use a site with built-in national imagery such as Grand Canyon South Rim (`36.0544, -112.1401`).

## Step 2: Review the result

1. Switch Viewport Shading to **Material Preview** or **Rendered**.
2. Open **Budget (last terrain)** in the **Terregio** panel and check the chunk count, triangle count, and texture memory.
3. If you want to test different detail settings without creating a duplicate terrain, select `StonehengePC` in **Terrain to replace**, adjust your settings, and click **Replace Terrain** in Object Mode.
4. Press **Ctrl+S** to save the `.blend` file.

## Step 3: Export to your PC engine

1. For general 3D engines (Godot, Unity, custom glTF loaders), click **Export chunks (glTF)** and choose **One file per chunk** or **One file**. See [Tutorial 2](./02-first-terrain-and-project-import.md#step-4-export-chunks-as-gltf-for-your-project).
2. For Unreal Engine 5.6 or later, click **Export for Unreal**.
   - On both **PC VR** and **PC and console (Nanite)** targets, you can tick **Site as Landscape (PC)** in the export options if you want the walkable site as an Unreal Landscape that you can sculpt and paint.
   - See [Unreal workflow (optional)](../unreal.md) and [Site as Landscape (PC)](../unreal.md#site-as-landscape-pc).

## Next steps

- For offline renders inside Blender, see [Tutorial 5: High-fidelity terrain for Blender](./05-high-fidelity-blender.md).
- For Nanite and budget overrides, see [Tutorial 6: PC/Nanite builds and how budgets work](./06-pc-nanite-and-budgets.md).
