# Terregio: Add-on installation

## Requirements

- Blender 5.0 or later on 64-bit Windows, macOS (Apple Silicon), or Linux (x64).
- An internet connection to download elevation and imagery. When you use local elevation files, configured sources can still fill gaps and supply imagery.

## 1. Download the Terregio `.zip` file

1. Open the [Releases](https://github.com/App0e/terregio/releases) page.
2. Download `terregio-0.6.4.zip`.
3. Keep the file zipped for **Install from Disk**.

## 2. Allow online access in Blender

To click **Generate**, enable **Allow Online Access** in Blender. This setting also applies when you use local elevation files.

1. Open the **Edit** menu and select **Preferences**.
2. Open the **System** tab and expand **Network**.
3. Tick **Allow Online Access**.

## 3. Install the extension from disk

1. In **Preferences**, open **Get Extensions** or **Add-ons**.
2. Click the drop-down arrow (**v**) in the top-right corner of the preferences panel.
3. Choose **Install from Disk…**.
4. Select `terregio-0.6.4.zip` and click **Install from Disk**.
5. Make sure that **Terregio** is enabled (ticked) in **Add-ons**.

## 4. Open the Terregio panel and run a first test

1. Close **Preferences** and return to the 3D Viewport.
2. Open the **File** menu, select **Save**, and save your `.blend` file in a project folder before you click **Generate**. Terregio writes chunk textures into a `textures/` folder next to your `.blend` file. If you want textures stored inside the `.blend` file instead, open **Chunks and output** and tick **Pack textures**.
3. Press **N** to open the right-hand sidebar and click the **Terregio** tab.
4. Enter `36.0544, -112.1401` (Grand Canyon South Rim, covered by public USGS 3DEP elevation and NAIP imagery) into **Lat, lon**, or paste coordinates for another site.
5. Select **Draft** quality and **5 km** context radius for a faster first run, then click **Generate**.
   If **Auto** site resolution lookup fails, open **Detail**, set **Site resolution** to **1 m**, and click **Generate** again.
   The default layout is **Site + surroundings** with the **Quest 3 (standalone VR)** target. It uses **Balanced** quality, a 300 m site, a 40 km context, and PNG textures.
6. In the top-right corner of the 3D Viewport, switch Viewport Shading to **Material Preview** or **Rendered** so the aerial imagery appears on the terrain.

Outside national imagery coverage, Terregio builds neutral gray terrain by default unless you configure a permitted **Fallback imagery URL** in add-on Preferences. See [Data sources](./data-sources.md#global-imagery-fallback).

For step-by-step walkthroughs, see [Tutorial 1: Install Terregio in Blender](./tutorials/01-install-blender.md), [Tutorial 2: Generate your first terrain and import it into a project](./tutorials/02-first-terrain-and-project-import.md), and [First terrain in Blender](../README.md#first-terrain-in-blender).

## Updating or removing

- To update, open **Edit**, select **Preferences**, and install the newer `.zip` archive with **Install from Disk…**. Reopen your project and use **Terrain to replace** to choose the build you want to regenerate.
- Uninstalling the add-on does not delete downloaded tiles if you set a custom **Cache folder**. You can clear cached archives or tile databases from **Edit**, **Preferences**, **Add-ons**, **Terregio**.

### [Main page](../README.md)
- [Add-on installation](./installation.md)
- [Parameters](./parameters.md)
- [Data sources](./data-sources.md)
- [Performance](./performance.md)
- [Unreal workflow (optional)](./unreal.md)
