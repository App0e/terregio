# Fidelity report: Mesh against source data

**Check fidelity** compares the site mesh against its elevation source data and reports the vertical error in meters and as a heat map. Use it to verify that earthworks, banks, and ditches survived simplification.

## Run a fidelity check

1. Generate a terrain in **Site + surroundings** and select any of its objects.
2. Open the **Detail** sub-panel in the **Terregio** tab and click **Check fidelity**.
3. Set the dialog options and click **Check**:
   - **Output folder**: `terregio_fidelity` beside your `.blend` file, or inside the extension user folder while the file is unsaved.
   - **Max samples** (default `16,000,000`, range `1,000,000` to `64,000,000`): maximum data samples compared. A larger site is compared at a coarser data zoom.
   - **Colour limit (m)**: error threshold where the heat map reaches full color. `0` uses three times the site error.
4. Watch progress in the 3D Viewport. Press **Esc** or click **Cancel** to stop. A cancelled or failed check writes no files.

The check uses the same data sources and cache as **Generate**, so **Allow Online Access** must be enabled. Tiles already downloaded by **Generate** are reused from the cache.

If no elevation source supplies heights for the site square, the check fails and writes nothing. If the check reads heights from a different source than the one **Generate** used (for example when a 1 m service timed out during generation but answered during the check), Terregio logs a warning because `d` then reflects the difference between the two sources.

**Classic rings** terrains, terrains without a current Orthographic georeference, and linked or library-override terrains are refused with a message. Make linked terrains local (**Object**, **Relations**, **Make Local**) before checking them.

## What is compared

- **Area**: the built site square centered on the site center, with **Re-center** on or off.
- **Reference**: elevation data at its native resolution (capped by **DEM max res** and **Max samples**), sampled at each data pixel center inside the site square.
- **Mesh**: the evaluated LOD0 mesh of each chunk, including active modifiers. If you sculpted or deformed a chunk, the report reflects your edits. If a chunk is disabled in the viewport and has modifiers or shape keys, enable it or apply them first. Geometry Nodes instances on a chunk are not compared unless realized.
- **Difference (`d`)**: `mesh height - data height` at the same ground point. Positive values mean the mesh sits above the source data.
- **No data**: pixels with no elevation data are counted separately. If a source covers only part of a tile and no fallback fills the rest, missing pixels read as `0.0 m` and the report logs a warning.

### What `d` includes

- The spacing difference between the mesh lattice and the elevation data.
- Simplification error (bounded by **Site error (cm)** at every lattice point).
- **Spike filter** (only affects rings coarser than `20 m`, never national LiDAR).
- **Clamp to sea level**.
- Older terrains generated before site-edge stitching can show flattened edges. Regenerate them to preserve source heights along the perimeter.

`d` measures how closely the mesh follows the elevation data, not the accuracy of the survey data itself.

## Results

The report message and the **Detail** panel line show:

- **p95** and **max**: 95 % of samples differ by less than `p95`, and `max` is the largest difference.
- **Within the site error**: share of samples within **Site error (cm)**, rounded down.

Three files are written to **Output folder**. Existing files are never replaced, and Terregio appends `_2`, `_3`, and so on:

| File | Content |
|---|---|
| `<name>_fidelity.png` | Heat map image |
| `<name>_fidelity.csv` | 100 largest differences: latitude, longitude, data height, mesh height, and `d` (heights are Blender Z values in the terrain's local frame) |
| `<name>_fidelity.txt` | Summary (bias, RMS, p50, p95, p99, max), zoom, sample spacing, site error, and data sources |

The terrain root empty stores the summary in its `terregio_fidelity` custom property. Terregio also loads the PNG as a new image datablock named `<name>_fidelity` without changing earlier images or materials.

## Read the heat map

Open the loaded image in Blender's **Image Editor**. One pixel equals one elevation sample, and north is up.

| Color | Meaning |
|---|---|
| Blue | Mesh is below the source data |
| White | Mesh matches the source data |
| Red | Mesh is above the source data |
| Transparent | No mesh (for example a chunk dropped by viewshed) or no elevation data |

Fine, even pale speckle is normal for RTIN simplification. A line, ring, or patch of strong blue or red along a ridge or ditch means simplification lost part of that feature.

## Act on the result

| Observation | Action |
|---|---|
| Differences near the site error across the whole site | Lower **Site error (cm)** (for example to `1.0 cm`) and rebuild |
| Strong blue and red along narrow ditches or banks | Set a finer **Site resolution** if the elevation source supports it, then rebuild |
| Real features flattened on coarse data | Untick **Spike filter** and rebuild |
| Isolated differences along the outer site edge | Expected at the perimeter. Use a larger **Site size** if a feature sits on the edge |
