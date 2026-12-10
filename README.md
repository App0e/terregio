# Terregio

Terregio builds a 3D model of the ground around a location that you select on a map. It is an add-on for Blender 5.0 or later. Where national aerial imagery is available, Terregio puts aerial photos on the terrain.
Terregio is a fork of [PTerrain](https://github.com/henrike586/pterrain) by Henrik Engström (GPL-3.0-or-later).

[Download Terregio 0.6.4](https://github.com/App0e/terregio/releases/tag/v0.6.4). To install it, do the steps in [Add-on installation](doc/installation.md).

## What Terregio builds

- **Ground shape from elevation data.** In some countries, the distance between measurements is one metre or less. Where local data is not available, Terregio uses global data and shows a warning.
- **Aerial photos from national imagery.** Examples are USGS NAIP (United States), IGN BD ORTHO (France), PDOK (Netherlands), PNOA (Spain), SwissIMAGE (Switzerland), and LINZ (New Zealand). Where no national imagery is available, the terrain is neutral grey. To change this, enter a permitted **Fallback imagery URL** in the add-on Preferences.
- **Smooth photo borders.** Where the photo resolution changes, Terregio blends the photos. New projects use lossless PNG files. A Blender file that has a saved JPEG selection keeps it.
- **Chunks.** A chunk is one piece of terrain with its own image and material. A game engine can show a simpler version of a distant chunk, a level of detail (LOD). This decreases the rendering work.
- **Two terrain layouts.** **Site + surroundings** builds a detailed area for people to walk on, and simpler terrain farther out. This layout includes the curvature of the Earth and can remove distant areas that hills hide. **Classic rings** builds the older layout of nested grids, without simplification or budgets. See [Parameters](doc/parameters.md) for the detail, budget, and export settings.
- **Export.** Terregio writes glTF (`.glb`) files for general 3D tools. An optional export for Unreal Engine 5.6 or later writes FBX meshes and shared materials. On PC targets, this export can also write an Unreal Landscape.

## New in 0.6.4

- **Unreal materials.** The terrain material has three new optional features: anti-tiling, landform rock, and a site mask. The Cliff layer uses side projection, and thus the rock texture does not stretch on steep faces. See [Unreal materials](doc/materials.md).
- **Collision.** The two rings where people walk use LOD0 for collision by default. On the Nanite target, collision uses the Nanite fallback mesh.
- **Import script.** In Unreal Engine 5.8, the script applies the final settings of each texture with one change notification. Then it waits for the texture build. The script has a new `--no-dynamic-shadow` option for baked lighting. It also shows its progress for each chunk. See [Unreal workflow](doc/unreal.md).

If your Unreal project has a terrain from Terregio 0.6.3 or earlier, read [Upgrade from Terregio 0.6.3 or earlier](doc/unreal.md#upgrade-from-terregio-063-or-earlier) before you import again.

## Tutorials

1. [Install Terregio in Blender 5.0 or later](doc/tutorials/01-install-blender.md)
2. [Generate your first terrain and import it into a project](doc/tutorials/02-first-terrain-and-project-import.md) (includes the glTF export and the location of the optional Unreal steps)
3. [Standalone VR terrain for Quest 3](doc/tutorials/03-standalone-vr-quest-3.md)
4. [General PC terrain (and the differences from PC VR)](doc/tutorials/04-general-pc.md)
5. [High-fidelity terrain for Blender renders](doc/tutorials/05-high-fidelity-blender.md)
6. [PC/Nanite builds and Terregio budgets](doc/tutorials/06-pc-nanite-and-budgets.md)

## First terrain in Blender

1. Install `terregio-0.6.4.zip` in Blender 5.0 or later. See [Add-on installation](doc/installation.md).
2. In Blender Preferences, turn **Allow Online Access** on.
3. Save your `.blend` file into a project folder. Terregio writes the chunk textures into a `textures/` folder adjacent to the `.blend` file.
   - To keep the textures in the `.blend` file, select **Pack textures** in **Chunks and output**.
4. Get the coordinates of your site from a map. If you do not have a site, use Grand Canyon South Rim (`36.0544, -112.1401`). USGS 3DEP elevation and NAIP aerial imagery are available for this public site.
5. In the 3D Viewport, press **N** to open the sidebar. Then click the **Terregio** tab.
6. Paste the coordinates into **Lat, lon**.
7. Enter a **Site name** (for example `GrandCanyonSouthRim`). If you keep this field empty, Terregio makes the name from the coordinates.
8. For a quick first build, set **Quality** to **Draft**.
9. Set **Context radius** to **5 km**.
10. Click **Generate**.
   - If the **Auto** lookup of the site resolution fails, set **Site resolution** to **1 m** in **Detail**. Then click **Generate** again.
11. In the top-right corner of the 3D Viewport, set **Viewport Shading** to **Material Preview** or **Rendered**. Then the aerial imagery shows on the terrain.
12. Press **Ctrl+S** to save the `.blend` file.

Notes:

- The default layout is **Site + surroundings**. The default target platform is **Quest 3 (standalone VR)**, with **Balanced** quality, a 300 m site, a 40 km context, and PNG textures.
- The first build at a new location downloads elevation and imagery tiles. This can take some minutes. Subsequent builds use the cached files.
- Blender stays responsive while Terregio builds the terrain. To stop the build, press **Esc** or click **Cancel**.
- Terregio shows warnings in the panel and in the Info log of Blender. Examples are coarser elevation data at the site, and a terrain that is larger than the triangle budget or the chunk budget.

### Rebuild an existing terrain

1. Set **Target platform** for the new build.
2. Set the detail settings for the new build.
3. Go to Object Mode.
4. Select the existing build in **Terrain to replace**.
5. Click **Replace Terrain**.
6. Make sure that the confirmation dialog shows the correct terrain name.

Terregio keeps the previous build until the new build is complete.

### Optional: Export your terrain

- **General 3D tools and engines.** Click **Export chunks (glTF)** in the **Terregio** panel. Terregio writes `.glb` files (one for each chunk, or one combined file) with `ATTRIBUTION.txt` and `georef.json`. See [Tutorial 2](doc/tutorials/02-first-terrain-and-project-import.md#step-4-export-chunks-as-gltf-for-your-project).
- **Unreal Engine 5.6 or later.** Click **Export for Unreal**. Then obey the instructions in [Unreal workflow (optional)](doc/unreal.md) to run `terregio_import.py` in Unreal.
- **Unreal Landscape.** On the PC VR target and the PC and console target, you can select **Site as Landscape (PC)** during the export. Then Terregio also writes the data for an Unreal Landscape with a default material (`M_<Slug>_Landscape`).

### Optional: Use your own elevation files or point clouds

If you have a local terrain model as a GeoTIFF file (`.tif`), add it in **Sources**, **Local elevation**. Do this before you click **Generate**. See [Local elevation files](doc/data-sources.md#local-elevation-files).

If you have a LiDAR point cloud (`.las`, `.laz`), click **Grid point cloud to DTM…** in the same panel. This command makes a terrain model from the point cloud. See [Point clouds](doc/data-sources.md#point-clouds).

## Documentation

- [Add-on installation](doc/installation.md)
- [Parameters](doc/parameters.md)
- [Data sources](doc/data-sources.md)
- [Performance](doc/performance.md)
- [Unreal workflow (optional)](doc/unreal.md)
- [Unreal materials (optional)](doc/materials.md)
- [Data maps](doc/data-maps.md)
- [Normal maps](doc/normal-maps.md)
- [Geolocation (real sun and sky)](doc/geolocation.md)
- [Fidelity report (mesh against source data)](doc/fidelity.md)

## Licence and attribution

The licence of Terregio is **GPL-3.0-or-later**. See [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
The [source archive](https://github.com/App0e/terregio/releases/download/v0.6.4/terregio-0.6.4-source.zip) contains the Python code, the bundled data, and the build instructions for this version.

The licence of each data provider applies to the elevation data and imagery that Terregio downloads. Keep the generated `ATTRIBUTION.txt` file with each terrain that you export.
