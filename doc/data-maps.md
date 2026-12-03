# Terregio: Data maps

**Data maps** (**Site + surroundings** layout, off by default) writes two RGBA mask textures per chunk for Unreal auto-materials and foliage scatter. The channels follow the heightfield masks offered by Houdini, Gaea, and World Machine: slope, curvature, occlusion, flow, and wetness. Erosion-only masks (wear and deposition) are omitted because a real DEM has no erosion simulation behind it.

## Files

For every kept chunk (chunks dropped by the viewshed get none), Terregio writes two PNG files beside the chunk imagery:

| File | Format | Size |
|---|---|---|
| `T_<chunk>_M0.png` | RGBA, 8-bit, lossless | `(q + 1) x (q + 1)` texels |
| `T_<chunk>_M1.png` | RGBA, 8-bit, lossless | `(q + 1) x (q + 1)` texels |

Here `q` is the chunk's quads per side, giving one texel per DEM lattice point. Row 0 is the north edge, and texel `(i, j)` is lattice point `(i, j)` of the chunk. Neighboring chunks in the same ring share their edge texels, and those edge texels are bitwise equal.

Each chunk mesh and LOD receives a second UV map, `UVMap_Data`, after `UVMap`. It places texel centers on the lattice points (UV range `0.5 / (q + 1)` to `1 - 0.5 / (q + 1)`). In Unreal Engine, this is UV channel 1: sample the data maps with a **TextureCoordinate** node set to Coordinate Index `1` (`TexCoord[1]`). The aerial photo keeps UV channel 0.

**Export for Unreal** copies the data maps to `textures/` and lists them in `terregio_unreal.json` (`chunks[].data_maps`, with `root.data_maps` storing the channel table, height range, and ring radii). `terregio_import.py` imports them as Texture2D assets `T_<chunk>_M0` and `T_<chunk>_M1` in `<dest>/Textures` with **sRGB** off and **Masks** compression (`TC_MASKS`), and assigns them to `Mask0` and `Mask1` on `MI_<chunk>`. The master material blends the Grass, Soil, Cliff, and Scree layers from these masks when `UseGroundLayers` is on. See [Unreal materials](./materials.md).

**Export chunks (glTF)** does not copy the data map PNGs. It writes the mesh UV maps supported by Blender's glTF exporter. Check that `TEXCOORD_1` is present before you rely on it in glTF.

## Channels

All encodings use fixed physical ranges rather than per-chunk normalization so chunk seams stay consistent. Values are clamped to `0..1` and rounded to 8 bits.

| Texture | Channel | Value | Encoding | Decode in an Unreal material |
|---|---|---|---|---|
| `data0` | `R` | Slope | `degrees / 90` | `slope_deg = R * 90` |
| `data0` | `G` | Small-scale convexity | `0.5 + 0.5 * tanh(c / 0.1)` | `c = 0.1 * atanh(2 * G - 1)` (above `0.5` ridge or edge, below `0.5` hollow or cavity) |
| `data0` | `B` | Sky-view (occlusion) | `1` = open sky | `sky = B` |
| `data0` | `A` | Height over the whole terrain | `(h - h_min) / (h_max - h_min)` | `h_m = h_min_m + A * (h_max_m - h_min_m)` |
| `data1` | `R` | Flow (specific catchment area `a`, m² per m of contour width) | `log10(clamp(a, 1, 1e6)) / 6` | `a = 10 ^ (6 * R)` |
| `data1` | `G` | Wetness (topographic wetness index) | `clamp(ln(a / tan(max(slope, 0.1 deg))) / 25, 0, 1)` | `twi = 25 * G` |
| `data1` | `B` | Northness (how much the slope faces north) | `0.5 + 0.5 * cos(aspect)` (`0.5` where slope is below `1 deg`) | `northness = 2 * B - 1` (`1` north, `-1` south) |
| `data1` | `A` | Large-scale convexity | Same as `data0.G` with radius `r_l` | `c = 0.1 * atanh(2 * A - 1)` |

`h_min_m` and `h_max_m` span every ring lattice and are stored in `root.data_maps` in the Unreal manifest and on the root empty (`terregio_data_maps`).

Material examples:

- Rock on steep slopes: `smoothstep(30, 45, R0 * 90)` with `R0 = data0.R`.
- Moss in cavities and shade: `(1 - G0) * (1 - B0)`.
- Wet ground and reeds: `smoothstep(0.35, 0.5, G1)` (TWI about 9 to 12).
- South-facing slopes (northern hemisphere): `1 - B1`, weighted by slope.

## How values are computed

Every value is computed per ring on that ring's conformed height lattice (the same heights as the mesh vertices), so all chunks of a ring slice their texels from one ring-wide array. Lattice spacing `s` is the ring step in meters at the site latitude. Where a stencil reaches beyond a ring's lattice edge, heights come from the next coarser ring so chunk and ring borders need no special case.

- **Slope and aspect**: central differences on the lattice.
- **Convexity**: `c = (h - mean of h on a circle of radius r) / r`, with 16 bilinear samples on the circle. Small scale uses `r_s = max(2 m, 2 s)`. Large scale uses `r_l = max(30 m, 8 s)`.
- **Sky-view**: over 16 azimuths, the largest horizon elevation angle within `r_o = max(50 m, 8 s)`, sampled at 16 geometric distances per azimuth on lattice points. Sky-view is the mean over all azimuths of `1 - sin(max(angle, 0))`. Flat ground gives `1`.
- **Flow**:
  1. Depressions are filled with priority-flood (Barnes, Lehman, and Mulla 2014). Flat regions that reach the border or a downhill cell through equal heights are resolved by breadth-first search, and remaining closed equal-height flats collapse into one basin node per connected component before running the flood on the basin graph.
  2. Each cell drains to its steepest lower D8 neighbor. Flat filled depressions drain by breadth-first search toward their outlet. Ring-border cells inspect one ring of outer heights from the coarser ring.
  3. Cell areas (`s²`, m²) accumulate down the D8 tree, giving specific catchment area `a = accumulated area / s`.
  4. Rings run coarse to fine. At each fine ring's border, inflow from the coarser ring is added where the coarse D8 receiver enters the fine ring.
- **Wetness**: `TWI = ln(a / tan(slope))`, with slope clamped to at least `0.1 deg` (Beven and Kirkby 1979).

## Known approximations

- **Flow across ring borders**: upstream area outside a ring comes from the coarser ring at half resolution. Its D8 channels can enter the fine ring roughly one coarse cell shifted from a full-resolution grid, and water running parallel to a ring edge at a corner misses area beyond the corner. Blend data maps across ring borders in your material if this is visible.
- **Ground layers require data maps**: **Data maps** is off by default. Tick **Data maps** before **Generate** if you plan to enable `UseGroundLayers` in Unreal. Without data maps, chunk instances have no `Mask0` or `Mask1`, and `UseGroundLayers` must stay off.
- **Outer terrain edge**: the outermost ring has no external inflow, so catchments starting beyond **Context radius** are cut off there.
- **Resolution steps at ring borders**: each ring is computed at its own spacing, so values step across ring borders while same-ring chunk seams stay exact.
- **Sky-view**: samples 16 distances per azimuth, so a thin ridge between sample steps can be missed. It ignores Earth curvature (under `0.2 mm` at `50 m`).
- **Lattice spacing**: uses the meters per Web Mercator unit at the site latitude for every ring. Over `80 km`, the true scale varies by under `1 %`.
- **D8 routing**: routes each cell to one neighbor, so flow on planar slopes forms parallel lines rather than dispersing.

## Run time

Data maps add computation time after mesh simplification. Larger sites and finer elevation grids take longer. The **Generate** progress message shows which ring Terregio is processing.

## Sources

- SideFX, Houdini: HeightField Mask by Feature: https://www.sidefx.com/docs/houdini/nodes/sop/heightfield_maskbyfeature.html
- SideFX, Houdini: HeightField Mask by Occlusion: https://www.sidefx.com/docs/houdini/nodes/sop/heightfield_maskbyocclusion.html
- SideFX, Houdini: Heightfield erosion: https://www.sidefx.com/docs/houdini/heightfields/erosion.html
- SideFX, Project Pegasus landscape creation: https://www.sidefx.com/tutorials/project-pegasus-landscape-creation
- QuadSpinner Gaea: Slope: https://docs.quadspinner.com/Reference/Data/Slope.html
- QuadSpinner Gaea: Curvature: https://docs.quadspinner.com/Reference/Data/Curvature.html
- QuadSpinner Gaea: Occlusion: https://docs.quadspinner.com/Reference/Data/Occlusion.html
- World Machine: Erosion device (flow, wear, deposition outputs): https://help.world-machine.com/topic/device-erosion/
- Barnes, R., Lehman, C., and Mulla, D. (2014). Priority-flood: An optimal depression-filling and watershed-labeling algorithm for digital elevation models. Computers & Geosciences 62, 117-127.
- Beven, K. J., and Kirkby, M. J. (1979). A physically based, variable contributing area model of basin hydrology. Hydrological Sciences Bulletin 24 (1), 43-69.
- Epic Games, UE 5.6 Python API: Texture2D (`srgb`, `compression_settings`): https://dev.epicgames.com/documentation/en-us/unreal-engine/python-api/class/Texture2D?application_version=5.6 and TextureCompressionSettings (`TC_MASKS`): https://dev.epicgames.com/documentation/en-us/unreal-engine/python-api/class/TextureCompressionSettings?application_version=5.6
