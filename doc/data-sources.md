# Terregio: Data sources

## Elevation (DEM) and imagery

Terregio reads elevation and imagery through its built-in data-source service. For each `256 x 256` Web Mercator tile, the service queries national sources covering the tile first, then regional sources, then any enabled global fallback. National sources include 1 m LiDAR terrain models (for example USGS 3DEP, Environment Agency LiDAR, and IGN RGE ALTI) and national orthophotos (for example USGS NAIP, IGN BD ORTHO, PDOK, PNOA, SwissIMAGE, and LINZ). Outside national coverage, elevation comes from Terrarium tiles. Imagery has no fallback by default, so uncovered areas build as neutral gray terrain unless you configure **Fallback imagery URL** in add-on Preferences.

The **Sources** sub-panel in the **Terregio** tab lists the providers available at the current center point. Each generated terrain stores the sources it used, with licenses and attribution, in the `terregio_sources` custom property of its root empty (named after the site slug, for example `GrandCanyonSouthRim`). Exports include these credits in `ATTRIBUTION.txt`.

### New Zealand imagery

New Zealand sites use LINZ aerial photos (`nz_linz_imagery`) from the public LINZ bucket on AWS Open Data. Photo resolution is `4 to 20 cm` per pixel in towns and `7.5 to 100 cm` in rural areas. For each tile, Terregio selects the sharpest photo set the tile can show, prefers finished sets over drafts, and then picks the newest year. Gaps fall back to the next photo set, then to your configured fallback imagery URL if set, or neutral gray if blank.

Terregio reads a bundled index of photo sets built on 28 November 2026 and skips sets that LINZ has since removed. Historical black-and-white scans and false-color images are excluded.

The first **Generate** at a New Zealand site downloads photos for every ring from servers in Australia, which can take up to 25 minutes for a 40 km context on a distant connection. Later runs at the same site read from the local cache in seconds. Choose a smaller **Context radius** for a faster first build.

Each photo set has its own licensor (for example Auckland Council). Terregio records the attribution for every set used ("sourced from the LINZ Data Service and licensed by ... for re-use under CC BY 4.0") in the terrain's `terregio_attribution` property. When tiles come from the cache, Terregio credits every photo set that covers the tile, so the attribution list can be longer than on the first run.

## Global imagery fallback

Configured national imagery providers work automatically wherever they have coverage. Outside national imagery coverage (including Great Britain, which has no built-in national aerial imagery provider), Terregio does not download fallback imagery by default and renders uncovered chunks as neutral gray terrain.

To supply your own fallback imagery outside national coverage:

1. Open **Edit**, select **Preferences**, open **Add-ons**, and expand **Terregio**.
2. Enter an XYZ URL template with `{z}`, `{x}`, and `{y}` placeholders in **Fallback imagery URL**.
   The fallback accepts PNG, JPEG, and WebP tiles.
3. Leave **Fallback imagery URL** blank to disable the fallback.

Configure a fallback URL only if the provider's terms permit downloading tiles, storing them in a local cache, and exporting any textures you plan to create. Terregio 0.6.3 does not include a legacy Google Maps satellite tile URL. For Google Maps tile restrictions, see the [Google Maps Map Tiles API Policies](https://developers.google.com/maps/documentation/tile/policies).

## Local elevation files

You can generate terrain from elevation files that you already own, such as a site survey, a downloaded USGS or NOAA tile, or a national product that Terregio does not query directly.

### Supported files

- A single-band GeoTIFF terrain model (DTM): north-up, integer or floating-point heights, tiled or striped, classic or BigTIFF. A surface model (DSM) also loads, but buildings and trees become part of the ground mesh.
- Compression: uncompressed, LZW, Deflate, or LERC, with no predictor, predictor 3, or predictor 2 for integer heights.
- No-data pixels: marked with a nodata value or a GDAL internal mask. Separate `.msk` files are not read.
- Overviews: supported in the main IFD chain (as GDAL writes them) or as SubIFDs. In a file with an internal mask, only overviews with their own mask are used.
- Coordinate systems: latitude and longitude, Transverse Mercator (including UTM), or Lambert Conformal Conic on WGS 84, NAD83, ETRS89, GDA94, GDA2020, NZGD2000, JGD2000, JGD2011, or SIRGAS 2000, in meters or feet. British National Grid (`EPSG:27700`), Swiss LV95 (`EPSG:2056`), NZTM2000 (`EPSG:2193`), and Web Mercator (`EPSG:3857`) are also supported.
- Reproject other coordinate systems to UTM before loading, for example `gdalwarp -t_srs EPSG:326zz in.tif out.tif` (`zz` is the UTM zone. Use `327zz` south of the equator).

To grid LiDAR point clouds (`.las` or `.laz`) into a GeoTIFF first, see [Point clouds](#point-clouds).

### Adding local files

1. In the **Terregio** tab, open **Sources**, then expand **Local elevation**.
2. Click **+** and select one or more `.tif` files.
3. Select a file in the list to read its status line: coordinate system, pixel size, whether it covers the center point, and height unit when not meters. If a file cannot be used, the status line states the reason.
4. Click **Generate**.

Untick a file's checkbox to disable it without removing it from the list. Where files overlap, the first file in the list wins and later files fill only its gaps. The list is saved in the `.blend` file. Enter your credit line in **Attribution**. If left empty, Terregio lists the file names. Folder paths are never stored in the terrain or its exports.

Local files take priority over national sources where they have data. National sources and global fallbacks fill outside them and blend at the edges. Local files are also used for coarse distant rings through their overviews. If a tile needs more than 16 million pixels from a local file at once, other sources fill that tile.

### Heights and units

- **Heights**: **Orthometric, sea level** (default) treats values as heights above sea level. **Ellipsoidal** treats values as heights above the WGS84 ellipsoid (as in raw GNSS surveys) and converts them with EGM2008.
- **Height unit**: **Auto** uses the height unit named in the file, then the vertical coordinate system's unit (for example meters for `EPSG:5703`), then the horizontal coordinate system's unit, then meters. If a file uses a different vertical unit, Terregio stops until you select **Metre**, **US survey foot**, or **Foot**. Check the status line, because some files in a foot coordinate system store heights in meters without declaring it.
- **EPSG code**: overrides or supplies a missing coordinate system. `0` reads the coordinate system from the file.

### Limits

- Horizontal coordinates are used as WGS84 latitude and longitude without a datum shift, matching the national sources (NAD83 differs from WGS84 by about `1 to 2 m`. See [Geolocation](./geolocation.md#datums)).
- Terregio reads local files in place. If you move or rename a file, its status line shows `file not found` and **Generate** stops until you remove it, untick it, or select the new path.
- Large files read faster as tiled GeoTIFFs with overviews: `gdal_translate -of COG in.tif out.tif`. Rewrite files whose tiles or strips exceed 16 million pixels per block the same way, because Terregio skips blocks above that size.
- Internal masks must be 1-bit and uncompressed, LZW, or Deflate. Other mask formats stop loading with an error message.

## Point clouds

Terregio converts LiDAR point clouds (`.las` or `.laz`) directly into a GeoTIFF terrain model and adds it to **Local elevation**.

### Grid a point cloud

1. Save your `.blend` file.
2. Open **Terregio**, **Sources**, **Local elevation**, and click **Grid point cloud to DTM…**.
3. Select one or more `.las` or `.laz` files. Multiple files build one terrain model and must share a coordinate system and height unit. Adjust the settings in the file browser sidebar.
4. Read the confirmation dialog: point count, grid size, cell count, estimated memory, coordinate system, and height unit. Adjust any setting if needed, then click **Grid**.
5. Watch the progress overlay in the 3D Viewport. Press **Esc** or click **Cancel** to stop and remove the unfinished file.
6. Terregio writes `<first file name>_dtm_<cell size>cm.tif` (for example `site_dtm_50cm.tif`) into **Output folder** (`terregio_dtm` beside the `.blend` file, or inside the extension folder if unsaved). Existing files are never overwritten, and Terregio appends `_2`, `_3`, and so on.
7. Terregio adds the new GeoTIFF to **Local elevation**, ticked and ready. Click **Generate**.

### Point classes

- **Ground** (default): class 2, using the mean height in each cell.
- **Ground and water**: classes 2 and 9, using the mean height in each cell.
- **All points, lowest per cell**: every class except noise (7 and 18), using the lowest point in each cell. This produces a rough ground surface for unclassified clouds, where roofs, dense vegetation, and unmarked low outliers can remain.

Withheld points are always excluded.

### Cell size

Choose a **Cell size (m)** of about twice the average point spacing. `0.5 m` (default) fits typical surveys of `8 to 20` points per square meter. Smaller cells leave more empty cells, while larger cells blur narrow banks and ditches.

### Gaps

Empty cells within **Max gap (m)** (default `10 m`) of a cell with points are filled smoothly from surrounding heights (for example under buildings). Cells farther away stay empty so national data fills them during **Generate**. Set **Max gap (m)** to `0` to disable gap filling. The solver runs to about `1 mm`. If part of a gap does not converge, that gap stays empty and the report logs the cell count.

### Coordinate system and heights

- The coordinate system is read from GeoTIFF keys or WKT in the point cloud and must be one supported by [Local elevation files](#supported-files). Set **EPSG code** to override or supply a missing system. Reproject unsupported systems first, for example with `pdal translate in.laz out.laz reprojection --filters.reprojection.out_srs=EPSG:326zz`.
- **Height unit: Auto** follows the same priority as [Heights and units](#heights-and-units). Check the confirmation dialog and set **Metre**, **US survey foot**, or **Foot** if the file does not match its horizontal unit.
- Heights are treated as heights above sea level. If your survey uses ellipsoidal heights, set **Heights** to **Ellipsoidal** on the resulting file in **Local elevation**.

### Point cloud limits

- Terregio does not classify ground points. Use classified national LiDAR or classify the cloud in external software first.
- Breaklines are not supported.
- Gaps are filled smoothly rather than by a triangulated surface (TIN).
- Maximum grid size is 150 million cells (about `6 km` square at `0.5 m`). Memory scales at roughly 36 bytes per cell plus the active points (about `6.3 GB` at the limit).
- Typical gridding time on an 8-core desktop CPU for 20 million points over `2 km²` at `0.5 m` is about 25 seconds with the default **Max gap (m)**, or about 4 seconds with **Max gap (m)** set to `0`.

## Licenses and attribution

Downloaded elevation and imagery data remain subject to each provider's license. Many licenses require attribution in derived work. Keep `ATTRIBUTION.txt` with exports, or read the `terregio_attribution` custom property on the terrain root empty.

## Preferences

In **Edit**, **Preferences**, **Add-ons**, **Terregio**:

- **Cache folder**: folder for tile caches and survey archives. Empty uses the extension user folder.
- **Cache size limit (GB)**: maximum combined size of survey archives and tile caches (default `10.0 GB`, `0` disables automatic trimming).
- **Delete survey archives after use**: deletes all survey archives after each successful **Generate** (same as **Clear archives**).
- **Enabled sources**: source IDs to query, separated by commas or spaces. Empty uses every source that needs no API key.
- **API keys**: `source_id=key` pairs separated by semicolons.
- **Fallback DEM URL**: Terrarium-encoded XYZ tile template used outside every national elevation source.
- **Fallback imagery URL**: optional XYZ `{z}/{x}/{y}` template (PNG, JPEG, or WebP) used outside national imagery coverage. Blank by default (disabled, neutral gray terrain). Use only a provider whose terms permit downloading, caching, and your planned export. See [Global imagery fallback](#global-imagery-fallback).

## Data caching

Terregio stores downloaded tiles in SQLite databases (`<source_id>.sqlite`) inside the cache folder so repeated builds at the same location run faster. You can delete the cache safely at any time.

Some sources download whole survey archives (such as DEFRA 25/50 cm LiDAR 5 km ZIP files or Castilla y León MDT02 blocks) into `archives/<source_id>/` inside the cache folder. These archives can take several gigabytes. Preferences show the total cache size and per-source archive sizes:

- **Clear archives** deletes survey archives after confirmation. Decoded tiles remain in the SQLite caches, so regenerating with the same settings does not re-download them. A larger site or finer zoom downloads the archives again.
- **Clear tile caches** deletes verified Terregio `<source_id>.sqlite` databases (and their `-wal`, `-shm`, and `-journal` files) after confirmation.

Foreign `.sqlite` files and non-Terregio folders stay untouched. Symlinks and junctions inside the cache folder are refused and reported. Both clear buttons are disabled while **Generate** runs.

After each successful **Generate**, Terregio enforces **Cache size limit (GB)** in a background thread. If **Delete survey archives after use** is on, it removes survey archives first. If total cache size still exceeds the limit, Terregio trims it to `90 %` of the limit by deleting the least recently used survey archives first, compacting tile databases, and then evicting the least recently used cached tiles. Files and tiles used during the generation that just finished are never deleted. If they alone exceed the limit, Terregio keeps them and logs a warning in Blender's Info area.

When upgrading with an existing cache over the limit, Terregio trims it after the first successful **Generate**. The first trim of each older tile database rewrites it once and briefly needs free disk space equal to that database's size. **Generate** is unavailable while **Trimming cache…** shows. If another Blender window shares the same cache folder, a database in use for writing is skipped and reported, and a database open for reading is not compacted until closed.

Fallback caches are named `<source_id>_<URL hash>.sqlite` and are managed the same way.

---

### [Main page](../README.md)
- [Add-on installation](./installation.md)
- [Parameters](./parameters.md)
- [Data sources](./data-sources.md)
- [Performance](./performance.md)
