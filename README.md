# Terregio

Terregio builds a 3D model of the ground around a place you choose on a map. It runs in Blender 5.0 or later and can cover the terrain with aerial photos where national imagery is available.
It is a fork of [PTerrain](https://github.com/henrike586/pterrain) by Henrik Engström (GPL-3.0-or-later).

[Download Terregio 0.6.3](https://github.com/App0e/terregio/releases/tag/v0.6.3). In Blender Preferences, choose **Install from Disk** and select `terregio-0.6.3.zip`.

## What Terregio builds

- Ground shapes from elevation data. In some countries, those measurements are spaced a meter apart or closer. Terregio uses global data where local coverage is missing and warns when the site has coarser data.
- Aerial photos where configured national imagery is available (for example USGS NAIP in the United States, IGN BD ORTHO in France, PDOK in the Netherlands, PNOA in Spain, SwissIMAGE in Switzerland, and LINZ in New Zealand). Outside national imagery coverage, Terregio leaves the terrain neutral gray by default unless you configure a permitted **Fallback imagery URL** in add-on Preferences. Terregio blends across the boundaries where photos change resolution. New projects use lossless PNG files, while Blender files with a saved JPEG choice keep it.
- Separate pieces of terrain called chunks, each with its own image and material. Game engines can show simpler versions of distant chunks, called levels of detail (LODs), to reduce rendering work.
- **Site + surroundings** builds a detailed area you can walk around and simpler terrain farther out. It accounts for Earth's curvature and can skip distant areas blocked from view by hills. **Classic rings** builds the older nested grid layout without simplification or budgets. See [Parameters](doc/parameters.md) for the detail, budget, and export settings.
- glTF (`.glb`) files for general 3D tools, or an optional Unreal Engine 5.6+ export with FBX meshes, shared materials, and a PC Landscape option.

## Tutorials

1. [Install Terregio in Blender 5.0 or later](doc/tutorials/01-install-blender.md)
2. [Generate your first terrain and import it into a project](doc/tutorials/02-first-terrain-and-project-import.md) (includes the glTF handoff and where to find optional Unreal import steps)
3. [Standalone VR terrain for Quest 3](doc/tutorials/03-standalone-vr-quest-3.md)
4. [General PC terrain (and how it differs from PC VR)](doc/tutorials/04-general-pc.md)
5. [High-fidelity terrain for Blender renders](doc/tutorials/05-high-fidelity-blender.md)
6. [PC/Nanite builds and how Terregio budgets work](doc/tutorials/06-pc-nanite-and-budgets.md)

## First terrain in Blender

1. Install `terregio-0.6.3.zip` in Blender 5.0 or later and enable **Allow Online Access** in Blender Preferences. See [Add-on installation](doc/installation.md).
2. Save your `.blend` file into a project folder before you click **Generate**. Terregio writes chunk textures into a `textures/` folder next to your `.blend` file. If you want textures stored inside the `.blend` file instead, open **Chunks and output** and tick **Pack textures**.
3. Open a map and copy the coordinates for your site, or use Grand Canyon South Rim (`36.0544, -112.1401`) for a public site covered by USGS 3DEP elevation and NAIP aerial imagery.
4. In Blender's 3D Viewport, press **N** to open the right-hand sidebar and click the **Terregio** tab.
5. Paste `36.0544, -112.1401` into **Lat, lon**. Enter a **Site name** (for example `GrandCanyonSouthRim`), or leave it blank to name the terrain from the coordinates.
6. Set **Quality** to **Draft** and **Context radius** to **5 km** for a quick first build. Then click **Generate**.
   If **Auto** site resolution lookup fails (for example when USGS 3DEP does not answer in time), open **Detail**, set **Site resolution** to **1 m**, and click **Generate** again.
   The default layout is **Site + surroundings** with **Quest 3 (standalone VR)** as the target platform, **Balanced** quality, a 300 m site, a 40 km context, and PNG textures.
   - The first run at a new location downloads elevation and imagery tiles and can take a few minutes. Later runs reuse the cached files.
   - Blender stays responsive during generation. Press **Esc** or click **Cancel** to stop.
   - Read any warnings in the panel or Blender's Info log, for example if the site falls back to coarser elevation data or exceeds the triangle or chunk budget.
7. In the top-right corner of the 3D Viewport, switch Viewport Shading to **Material Preview** or **Rendered** so the aerial imagery appears on the terrain.
8. Press **Ctrl+S** to save the `.blend` file with the generated terrain.

### Rebuild an existing terrain

1. Set **Target platform** and the detail settings for the build you want.
2. Switch to Object Mode.
3. Choose the existing build under **Terrain to replace**.
4. Click **Replace Terrain** and make sure that the confirmation dialog shows the expected terrain name.

Terregio keeps the previous build in place until the new build succeeds.

### Optional: Export your terrain

- For general 3D tools and engines, click **Export chunks (glTF)** in the **Terregio** panel. Terregio writes `.glb` files (one per chunk or one combined file) with `ATTRIBUTION.txt` and `georef.json`. See [Tutorial 2](doc/tutorials/02-first-terrain-and-project-import.md#step-4-export-chunks-as-gltf-for-your-project).
- For Unreal Engine 5.6 or later, click **Export for Unreal** and follow [Unreal workflow (optional)](doc/unreal.md) to run `terregio_import.py` in Unreal. On PC VR and PC and console targets, you can also tick **Site as Landscape (PC)** during export to build an Unreal Landscape with a default material (`M_<Slug>_Landscape`).

### Optional: Use your own elevation files or point clouds

If you have a local GeoTIFF terrain model (`.tif`), add it under **Sources**, **Local elevation** before you click **Generate**. See [Local elevation files](doc/data-sources.md#local-elevation-files). To convert LiDAR point clouds (`.las`, `.laz`) into a terrain model first, click **Grid point cloud to DTM…** in the same panel. See [Point clouds](doc/data-sources.md#point-clouds).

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

## License and attribution

Terregio is licensed under **GPL-3.0-or-later**. See [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
The [source archive](https://github.com/App0e/terregio/releases/download/v0.6.3/terregio-0.6.3-source.zip) includes the Python code, bundled data, and build instructions for this version.

Elevation and imagery downloaded by Terregio remain subject to each data provider's license. Keep the generated `ATTRIBUTION.txt` file with any exported terrain.
