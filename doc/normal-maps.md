# Terregio: Normal maps

**Normal maps** (in the **Detail** sub-panel of **Site + surroundings**, on by default for **Balanced** and **Best**, off for **Draft**) builds an object-space normal map for every context chunk outside the site using finer elevation data than the chunk mesh. Distant ridges, gullies, and slopes keep their shading without adding triangles. If the available elevation source is no finer than the chunk mesh, Terregio skips normal maps for those chunks and logs coarse-source warnings in the panel and Info log.

## Why normal maps help

The site ring is built at full detail. Each ring outside it doubles the vertex spacing (2, 4, 8, and more times the site spacing), and error-bounded simplification removes additional vertices. A normal map stores surface orientation at a finer spacing so light and shadow recover the simplified detail. With aerial photos, baked photo shadows hide part of the loss, but with custom PBR materials in Unreal, normal maps prevent distant hills from looking flat.

## Which chunks get a normal map

A chunk gets a normal map only when finer elevation data exists for it. The normal map's elevation zoom is the finest allowed by:

- the zoom of the chunk's photo texture,
- the site zoom,
- the native resolution of the elevation source (for example 1 m for USGS 3DEP LiDAR), and
- **DEM max res** in the **Advanced** sub-panel.

If that zoom is not finer than the chunk's own ring zoom, the chunk gets no normal map. The site ring never gets a normal map, and the first ring outside the site usually does not either when the source is no finer than its mesh. Chunks hidden by the viewshed get no normal map.

## Files

| File | Format | Size |
|---|---|---|
| `T_<chunk>_N.png` | RGB, 8-bit, lossless | Same dimensions as the chunk's photo texture |

Texels sit at the same ground positions as the photo texture, so the normal map shares `UVMap` (UV channel 0) and works on every LOD of the chunk. Neighboring chunks in the same ring share their edge texels so there are no seams inside a ring.

## Space and encoding

Normals are stored in terrain **object space**: `X` east, `Y` north, `Z` up (Blender axes, with unrotated chunk objects). `RGB = normal * 0.5 + 0.5`. `Z` is always positive because terrain faces upward. Each normal is computed from the projected positions of neighboring texels, so the projection and Earth curvature drop are baked in.

Terregio uses object space rather than tangent space so one normal map matches every simplified LOD of a chunk accurately.

## Blender

Each chunk material connects an **Image Texture** node (set to **Non-Color**) to a **Normal Map** node set to **Object Space**, and then to the Principled BSDF **Normal** input. Shading appears in **Material Preview** and **Rendered** viewport modes.

## Unreal Engine

**Export for Unreal** copies normal maps to `textures/` and lists them in `terregio_unreal.json` (`chunks[].normal_map` and `root.normal_maps`). `terregio_import.py` imports each map as `T_<chunk>_N` in `<dest>/Textures` with **Normalmap** compression, **sRGB** off, and **Flip Green Channel** on, and assigns it to `NormalMap` on `MI_<chunk>` with `UseNormalMap` enabled. Flipping the green channel converts Blender `+Y` north into Unreal `-Y` north.

`M_Terregio_Terrain` samples `NormalMap` on UV channel 0 with **Tangent Space Normal** turned off. See [Unreal materials](./materials.md). Keep terrain actors unrotated in Unreal because object-space normals assume world-aligned axes.

## glTF

glTF supports only tangent-space normal maps, so **Export chunks (glTF)** detaches object-space normal maps during export.

## Cost

- **Downloads**: the first **Generate** at a new location downloads extra elevation tiles. At Stonehenge with 1 m LiDAR, this adds roughly 500 DEM tiles at **Texels per quad** `4` (and about 1,500 at `8`), compared with about 85 tiles for the mesh alone. Terregio caches all tiles for later runs.
- **Disk and memory**: one RGB texture per context chunk matching its photo size (a `1024 x 1024` map uses about 3 MB in Blender and 1 MB in Unreal with BC5 compression).

Turn **Normal maps** off in **Detail** for a faster first build or smaller output.
