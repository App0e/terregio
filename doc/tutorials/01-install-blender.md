# Tutorial 1: Install Terregio in Blender 5.0 or later

This tutorial shows how to install the Terregio extension in Blender 5.0 or later and open the Terregio panel.

## Requirements

- Blender 5.0 or later on 64-bit Windows, macOS (Apple Silicon), or Linux (x64).
- An internet connection to download public elevation and aerial imagery tiles, unless you only use local elevation files.

## Step 1: Download the extension archive

1. Open the [Terregio 0.6.4 release page](https://github.com/App0e/terregio/releases/tag/v0.6.4).
2. Download `terregio-0.6.4.zip` to a folder on your computer.
3. Keep the file zipped. Blender installs the `.zip` archive directly.

## Step 2: Enable online access in Blender

Terregio downloads terrain and imagery from public servers. You must enable network access in Blender before you generate terrain.

1. Open the **Edit** menu and select **Preferences**.
2. Open the **System** tab.
3. Expand the **Network** section.
4. Tick **Allow Online Access**.

## Step 3: Install Terregio from disk

1. In **Preferences**, open **Get Extensions** or **Add-ons**.
2. Click the drop-down arrow (**v**) in the top-right corner of the panel.
3. Select **Install from Disk…**.
4. Select `terregio-0.6.4.zip` and click **Install from Disk**.
5. Open **Add-ons** and make sure that **Terregio** is ticked.
6. Close **Preferences**.

## Step 4: Open the Terregio panel

1. Return to the 3D Viewport.
2. Press **N** to open the right-hand sidebar.
3. Click the **Terregio** tab.

The panel opens with **Site + surroundings** selected as the default layout and **Quest 3 (standalone VR)** as the default target platform.

## Next steps

Continue to [Tutorial 2: Generate your first terrain and import it into a project](./02-first-terrain-and-project-import.md). For updating, uninstalling, or cache preferences, see [Add-on installation](../installation.md).
