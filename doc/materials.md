# Terregio: Unreal materials (optional)

When you import a Terregio terrain into Unreal Engine 5.6 or later, `terregio_import.py` builds one shared master material (`M_Terregio_Terrain`), one site material instance (`MI_<Slug>_Terrain`), and one child material instance per chunk (`MI_<chunk>`). You configure the site's ground layers once on `MI_<Slug>_Terrain`, and every chunk inherits them while keeping its own photo, normal map, and data masks.

## Material hierarchy

| Asset | Location | Parent | Created | Re-import behavior |
|---|---|---|---|---|
| `MF_Terregio_Layer` | `/Game/Terregio/Materials` | None | Once per project | Kept unless `--rebuild-masters` is passed |
| `M_Terregio_Terrain` | `/Game/Terregio/Materials` | None | Once per project | Kept unless `--rebuild-masters` is passed |
| `MI_<Slug>_Terrain` | `<dest>/Materials` | `M_Terregio_Terrain` | Once per site | Layer settings kept untouched, parent verified as `M_Terregio_Terrain` |
| `MI_<chunk>` | `<dest>/Materials` | `MI_<Slug>_Terrain` | Per chunk | Updates only `Photo`, `NormalMap`, `Mask0`, `Mask1`, and `UseNormalMap` |

Each Static Mesh `SM_<chunk>` is imported with FBX materials off and assigned `MI_<chunk>` on slot 0 (custom materials you assign stay untouched. See [How hand edits survive a re-import](#how-hand-edits-survive-a-re-import)). Every chunk shares shaders from one master material and renders in one draw call.

## Set up a site's ground layers

New imports start in **photo locator mode** (`UseGroundLayers = false`) so you can check placement against the aerial imagery first. Ground layers blend using per-chunk data maps (`Mask0` and `Mask1`), which are off by default in Blender:

1. In Blender, tick **Data maps** before you click **Generate**, then run **Export for Unreal**.
   If an export has no data maps, `terregio_import.py` logs a note to keep `UseGroundLayers` off until you enable **Data maps** and export again.
2. In Unreal Engine, open `<dest>/Materials/MI_<Slug>_Terrain`.
3. Under **Layer - Grass**, **Layer - Soil**, **Layer - Cliff**, and **Layer - Scree**, assign your tiling albedo and normal textures (plus ORM textures on **PC VR** or **PC and console (Nanite)**).
4. Adjust `<Layer>_Tiling_m` (meters per tile), `<Layer>_Roughness` (used when `UseLayerORM` is off), and `<Layer>_Tint`.
5. Under **Switches**, enable **UseGroundLayers**.
6. Under **Blend**, tune the slope and wetness thresholds until rock, scree, soil, and grass match your scene.

Because every `MI_<chunk>` inherits from `MI_<Slug>_Terrain`, one edit updates the entire terrain. Layer UVs derive from world position in meters (`WorldPosition.XY / (<Layer>_Tiling_m * 100)`), so texture scale stays identical across every chunk and LOD ring.

## Parameters

### Switches (`Switches` group)

| Parameter | Default | Role |
|---|---|---|
| `UseGroundLayers` | `false` | `false`: Base Color from `Photo`, Roughness `0.9`, AO `1.0`. `true`: four mask-blended PBR layers (`Grass`, `Soil`, `Cliff`, `Scree`). |
| `UseNormalMap` | `false` (set per chunk) | `true`: macro normal from the chunk's object-space `NormalMap`. `false`: mesh custom split normals (`VertexNormalWS`). |
| `UseLayerORM` | `false` on Quest 3, `true` on PC VR and PC/console (set on `MI_<Slug>_Terrain`) | `false`: Roughness from `<Layer>_Roughness`, AO `1.0`, ORM textures compiled out. `true`: Roughness from `<Layer>_ORM.G`, AO from `<Layer>_ORM.R`. |

### Chunk textures (`Chunk` group)

Set automatically on each `MI_<chunk>` by `terregio_import.py`.

| Parameter | UV channel | Sampler type | Role |
|---|---|---|---|
| `Photo` | UV0 (`TexCoord[0]`) | Color | Chunk aerial imagery (`T_<chunk>_D`) |
| `NormalMap` | UV0 (`TexCoord[0]`) | Normal | Chunk object-space normal map (`T_<chunk>_N`) |
| `Mask0` | UV1 (`TexCoord[1]`) | Masks | Data map 0 (`T_<chunk>_M0`), where `R * 90` is slope in degrees |
| `Mask1` | UV1 (`TexCoord[1]`) | Masks | Data map 1 (`T_<chunk>_M1`), where `G` is wetness (`0..1`) |

### Blend thresholds (`Blend` group)

All blend weights sum to `1` at every pixel. Defaults match [Data maps](./data-maps.md).

| Parameter | Default | Formula |
|---|---|---|
| `CliffSlopeMin`, `CliffSlopeMax` | `35.0`, `45.0` (degrees) | `Cliff = smoothstep(CliffSlopeMin, CliffSlopeMax, slope)` |
| `ScreeSlopeMin`, `ScreeSlopeMax` | `25.0`, `35.0` (degrees) | `Scree = smoothstep(ScreeSlopeMin, ScreeSlopeMax, slope) * (1 - Cliff)` |
| `SoilWetnessMin`, `SoilWetnessMax` | `0.35`, `0.50` (`0..1`) | `Soil = smoothstep(SoilWetnessMin, SoilWetnessMax, wetness) * (1 - Cliff - Scree)` |
| Grass weight | Computed | `Grass = saturate(1 - Cliff - Scree - Soil)` |

### Ground layers (`Layer - Grass`, `Layer - Soil`, `Layer - Cliff`, `Layer - Scree`)

Each layer calls `MF_Terregio_Layer` with six parameters:

| Parameter | Default | Role |
|---|---|---|
| `<Layer>_Albedo` | Engine default texture | Tiling sRGB albedo texture |
| `<Layer>_Normal` | Engine default normal | Tiling tangent-space normal map |
| `<Layer>_ORM` | Engine default mask | Packed linear mask (`R` = AO, `G` = Roughness, `B` unused because terrain is non-metallic and Metallic is not wired). Unused when `UseLayerORM` is off. |
| `<Layer>_Tiling_m` | Grass `4.0`, Soil `3.0`, Cliff `8.0`, Scree `4.0` | World-space repeat period in meters |
| `<Layer>_Roughness` | Grass `0.85`, Soil `0.90`, Cliff `0.85`, Scree `0.88` | Constant roughness used when `UseLayerORM` is off |
| `<Layer>_Tint` | `(1, 1, 1, 1)` | Linear RGB multiplier on `<Layer>_Albedo` |

## Combining tangent-space layer normals with the object-space normal map

`M_Terregio_Terrain` has **Tangent Space Normal** turned off because chunk normal maps (`T_<chunk>_N`) are stored in terrain object space and terrain actors are spawned unrotated (object space equals world space. See [Normal maps](./normal-maps.md)).

- When `UseNormalMap` is off, the base world-space normal `N_base` is `VertexNormalWS`, matching an unconnected Normal input with Tangent Space Normal off.
- When `UseNormalMap` is on, `N_base` is `NormalMap.RGB` (imported with `TC_NORMALMAP`, `sRGB = false`, and `Flip Green Channel = true`).
- When `UseGroundLayers` is on, the four tangent-space layer normals blend by their weights and normalize to `n_layer_ts`. A **Transform** node (`TRANSFORMSOURCE_TANGENT` to `TRANSFORM_WORLD`) maps `n_layer_ts` into world space using the mesh tangent frame, and the perturbation adds to `N_base`:

```text
N_final = normalize(N_base + (Transform(Tangent -> World, n_layer_ts) - VertexNormalWS))
```

This is exact when `UseNormalMap` is off (`N_base == VertexNormalWS`) and wherever the layer normal is flat `(0, 0, 1)`. On distant rings where `NormalMap` tilts away from the coarse mesh normal, adding the perturbation in the mesh tangent frame is a first-order approximation that avoids custom HLSL nodes.

## Per-platform advice

### Meta Quest 3 (`QUEST3`)

- **Four layers without ORM**: `MI_<Slug>_Terrain` sets `UseLayerORM = false`. Keep `UseLayerORM` off on Quest so each layer samples two textures (albedo and normal) and reads roughness from `<Layer>_Roughness`.
- **Layer texture sizes**: keep your four layer albedo and normal textures at `1024 x 1024` or smaller (8 textures at `1024 px` with ASTC 4x4/6x6 use roughly `10 MB` total).
- **Sampler budget**: chunk samplers (`Photo`, `NormalMap`, `Mask0`, `Mask1`) use the shared clamp sampler (`SSM_CLAMP_WORLD_GROUP_SETTINGS`) so half-texel borders do not bleed from the opposite edge at lower mips. Layer samplers in `MF_Terregio_Layer` use the shared wrap sampler (`SSM_WRAP_WORLD_GROUP_SETTINGS`). With `UseGroundLayers = true`, `UseNormalMap = true`, and `UseLayerORM = false`, Quest uses 11 active texture lookups (16 across the unstripped graph), staying within the 16-sampler mobile limit even without shared samplers.
- **Chunk textures**: `terregio_import.py` sets `virtual_texture_streaming = false`, caps `max_texture_size` per ring (`1024` on rings 0 and 1, `512` on ring 2, `256` on ring 3 and outward), sets `TEXTUREGROUP_WORLD` and `sRGB = true` on photos, `TEXTUREGROUP_WORLD_NORMAL_MAP`, `TC_NORMALMAP`, `sRGB = false`, and `Flip Green = true` on normals, and `TC_MASKS` and `sRGB = false` on masks.

### PC VR (`PCVR`)

- `MI_<Slug>_Terrain` sets `UseLayerORM = true` (15 active texture lookups with ground layers and normal maps, with shared clamp and wrap samplers keeping hardware samplers within 16).
- Chunk photos and normal maps are capped at `1024 px` across all rings with `virtual_texture_streaming = false`.
- The `1024 MB` texture budget counts chunk textures only. Layer textures (for example `1024` or `2048 px`) are additional.

### PC and console (`FLAT`)

- `MI_<Slug>_Terrain` sets `UseLayerORM = true`, meshes use Nanite, and chunk photos and normal maps are capped at `2048 px` with `virtual_texture_streaming = false`. Unreal's standard mip streaming loads the detail each chunk needs on screen.
- Data masks (`T_<chunk>_M0`, `_M1`) keep `virtual_texture_streaming = false` because they are `(q + 1) x (q + 1)` texels (non-power-of-two with no mip chain, whereas UE 5.6 Streaming Virtual Texturing requires power-of-two textures).
- **Virtual texturing**: Terregio exports do not use streaming virtual textures because one shared `M_Terregio_Terrain` cannot mix virtual and non-virtual samplers. To use them in your project, open **Project Settings**, **Engine**, **Rendering**, **Virtual Textures**, and tick **Enable virtual texture support**. Then duplicate `M_Terregio_Terrain`, change `Photo` and `NormalMap` to **Virtual Color** and **Virtual Normal**, convert the chunk photos and normal maps in the Content Browser (**Convert to Virtual Texture**), and reparent `MI_<Slug>_Terrain` to your copy.

## How hand edits survive a re-import

- **Custom material on a chunk mesh**: a material you assign to slot 0 of `SM_<chunk>` survives every re-import, including `--replace` and moved meshes. The importer assigns `MI_<chunk>` only when slot 0 is empty, holds an `/Engine/` default material, or already holds that `MI_<chunk>`. Otherwise it logs a note naming the chunk. To restore `MI_<chunk>`, clear slot 0 and run the import again.
- **Master material and layer function**: `M_Terregio_Terrain` and `MF_Terregio_Layer` are built once, saved, and tagged with `TerregioImport` (graph version). Hand edits to a tagged master or layer function survive every ordinary re-import, including `--replace`. Pass `--rebuild-masters` to discard hand edits and rebuild both in place. If either asset exists without a valid tag, or if `MF_Terregio_Layer` is missing while `M_Terregio_Terrain` exists, an ordinary import stops before touching any chunk and tells you to pass `--rebuild-masters`.
- **Site instance**: `MI_<Slug>_Terrain` is created once. Its layer textures, tints, tilings, thresholds, and switches are never overwritten on re-import (even with `--replace` or `--rebuild-masters`). Its parent (`M_Terregio_Terrain`) is restored if missing or changed.
- **Chunk instances**: on re-import, `MI_<chunk>` updates in place rather than being deleted. Only `Photo`, `NormalMap`, `Mask0`, `Mask1`, and `UseNormalMap` are updated (and removed roles are cleared). Any per-chunk overrides you added survive re-import. See [Interrupted imports (version 2)](./unreal.md#interrupted-imports-version-2).

## UE 5.6 Python API notes

Every Unreal class, method, and property used by `terregio_import.py` is documented in the Epic UE 5.6 Python API reference and cited in the script header, including `MaterialEditingLibrary.set_material_instance_static_switch_parameter_value`, `MaterialInstance.parent`, `AssetTools.rename_assets` / `AssetRenameData`, `SamplerSourceMode.SSM_WRAP_WORLD_GROUP_SETTINGS`, and `SamplerSourceMode.SSM_CLAMP_WORLD_GROUP_SETTINGS`.

Items not covered by the Python API class reference (verify in your Unreal editor on first test):

- Built-in `/Engine/` default texture paths (`/Engine/EngineResources/DefaultTexture`, `/Engine/EngineMaterials/DefaultNormal`, `/Engine/EngineMaterials/T_Default_Material_Grid_M`) are engine content paths rather than Python API symbols. If a path is missing in an engine install, the script leaves that slot unassigned.
- Epic's Python API does not expose an automated way to mix virtual and non-virtual chunk textures under one `TextureSampleParameter2D` node.
- Material Layer stacks (`ML_` assets) have no documented Python API for building instance stacks in UE 5.6, so ground layers use calls to `MF_Terregio_Layer` inside `M_Terregio_Terrain`.

### [Unreal workflow](./unreal.md) | [Main page](../README.md)
