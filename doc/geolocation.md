# Terregio: Geolocation

Every generated terrain records its position on Earth so you can light it with the real sun and align it with the real sky. This georeference record travels with the terrain from Blender into glTF and Unreal exports.

Terregio uses **WGS84**, the coordinate system used by GPS, Google Earth, Cesium, and Unreal GeoReferencing. Elevation and imagery sources arrive as WGS84 latitude and longitude, and the default **Orthographic** terrain is built in the exact WGS84 local frame at its origin.

## What is recorded

The record (format `terregio-georef`, version 1) holds these fields:

| Field | Meaning |
|---|---|
| `frame` | `local-enu` (**Orthographic** projection), `geocentric`, or `web-mercator`, matching **Projection** |
| `origin` | Latitude and longitude (degrees) of Blender `(0, 0)`, `height_m` (orthometric height above sea level at `z = 0`), and `ellipsoidal_height_m` (height above the WGS84 ellipsoid) |
| `axes` | `x` east, `y` north, `z` up in meters (in `web-mercator`, `x` and `y` are Web Mercator meters, where at latitude 51 degrees one ground meter is about 1.6 Web Mercator meters) |
| `ellipsoid` | WGS84: `a_m` `6378137`, `inv_f` `298.257223563` |
| `geoid` | `EGM2008` and its height at the origin (`height_m`): `ellipsoidal height = orthometric height + geoid height` |
| `curvature` | Whether Earth curvature was applied and the refraction coefficient |
| `z_offset_m` | Vertical shift added to every height (the negative of `origin.height_m`) |
| `height_reference`, `vertical_datums` | Mesh heights are orthometric. Lists the vertical datums of the elevation sources used (for example `ODN (Newlyn)` or `NAVD88`) |
| `horizontal_datums` | Horizontal datums of the elevation sources (for example `NAD83` or `ETRS89`, see [Datums](#datums)) |
| `site_centre` | Latitude and longitude you entered and the ground height measured there |
| `estimated` | Present and `true` only for terrains generated with Terregio 0.4.0 or earlier |

Tools that read `georef.json` must ignore unknown keys so future versions can add optional fields safely.

## The local frame

In the `local-enu` frame, a point at latitude `phi`, longitude `lambda`, and orthometric height `H` is placed as follows:

1. Its ellipsoidal height is `h = H + N0`, where `N0` is the EGM2008 geoid height at the origin (one value for the whole terrain).
2. `(e, n, u)` are its exact east, north, and up coordinates on the WGS84 ellipsoid relative to the origin at ellipsoidal height `h0 = origin.ellipsoidal_height_m`.
3. `x = e` and `y = n`.
4. With **Earth curvature** on and refraction `k`, `z = (h - h0) - (1 - k) * ((h - h0) - u)`. With `k = 0`, `z = u`: the terrain matches the WGS84 local frame used by Cesium and matches Unreal GeoReferencing (Round Planet) within millimeters at low sites (`6 mm` at `80 km` at Stonehenge). Because Unreal builds its frame from the raised origin, the gap grows with origin height (about `0.1 m` at `80 km` for an origin `2550 m` up). With the default `k = 0.13`, distant terrain stands slightly higher to match atmospheric refraction (`14 m` at `37 km`).
5. With **Earth curvature** off, `z = h - h0 = H + z_offset`, keeping heights above the flat tangent plane.

For accurate bearings far from the origin, convert with the georeference coordinates rather than raw mesh `x` and `y`, because grid north and true north diverge with distance.

## Where the record is stored

- **Blender**: the `terregio_georef` custom property on the terrain root empty (JSON text).
- **Export chunks (glTF)**: `georef.json` beside `ATTRIBUTION.txt`. A single-file `.glb` export also writes `terregio_georef` in the root node's extras. Per-chunk `.glb` files have no root node.
- **Export for Unreal**: `georef.json` in the export folder and `root.georef` inside `terregio_unreal.json`.

Terrains generated with Terregio 0.4.0 or earlier have no stored record and used a sphere of radius `6378137 m`. On export, Terregio writes an estimated record with `"estimated": true`, `earth_radius_m` instead of `ellipsoid`, and `height_m: null`. Generate older terrains again to get an exact WGS84 record.

## Blender: the real sun

1. Open **Edit**, select **Preferences**, open **Get Extensions**, search for **Sun Position**, and install and enable it.
2. Generate the terrain. Terregio sets Sun Position's latitude and longitude to the terrain origin and its north offset to `0`, because `+Y` is north.
3. For a terrain generated earlier, open **Terregio**, **Location**, and click **Set Sun Position from terrain**.
4. In the **Sun Position** panel, set the date, time, and time zone. The sun lamp then follows the real sun over the site.

The **Location** sub-panel shows the origin, the height at `z = 0`, the geoid and ellipsoidal heights, and the datums.

## Unreal Engine: the globe and the sun

- When the **GeoReferencing** plugin is enabled, `terregio_import.py` adds a `GeoReferencingSystem` actor (**Round Planet**) at the origin with the ellipsoidal origin height if the level has none. See [Unreal workflow](./unreal.md#georeference).
- For sunlight, copy the latitude and longitude from `georef.json` into Unreal's **Sun Position Calculator** (`SunSky` actor). North in the Terregio Unreal frame is `-Y`. Set the `SunSky` north offset so its compass points along `-Y`, then check it: at Stonehenge on 21 June at 12:09 UTC, the sun is due south at `62.3` degrees altitude.

## Stellarium: the real horizon

Terregio can export the skyline seen from a point on the terrain as a [Stellarium](https://stellarium.org/) landscape so you can check sunrise, sunset, and star risings behind the real hills.

### Export a horizon

1. Open **Terregio**, **Location**, and click **Export horizon for Stellarium**.
2. Choose an output folder. In the file browser sidebar, set:
   - **Observer**: **Site centre** (default) or **3D cursor** (only the cursor's horizontal position over the ground matters).
   - **Eye height**: meters above the ground (default `1.7`).
   - **Azimuth step**: degrees between horizon points (default `0.1`, adjusted slightly if needed so an even number of steps fills 360 degrees).
3. Click **Export horizon for Stellarium**. Terregio reports the elapsed time and the number of edge-limited azimuths.

This operator requires an Orthographic terrain with an exact WGS84 record (generated with Terregio 0.5.0 or later). Remove or apply any object constraint on a chunk before exporting.

Terregio writes `terregio_<site>_<place>.zip` and a folder `terregio_<site>_<place>/` containing four files (`<place>` encodes the observer coordinates, such as `51p178861n_1p826187w`). Re-exporting from the same observer in the same folder overwrites the previous files.

| File | Content |
|---|---|
| `landscape.ini` | Stellarium landscape metadata: name, location, and colors |
| `horizon.txt` | Azimuth (clockwise from true north) and altitude, one line per step |
| `horizon.csv` | Same data plus distance, latitude, longitude, height, and `edge_limited` per azimuth |
| `ATTRIBUTION.txt` | Data sources and licenses for the terrain |

### Install in Stellarium

1. In Stellarium, press **F4** to open **Sky and viewing options**, open **Landscape**, click **Add/remove landscapes**, and install the `.zip` archive.
   Alternatively, copy the `terregio_<site>_<place>/` folder into `<user directory>/landscapes/` (on Windows, `%APPDATA%\Stellarium`) and restart Stellarium.
2. Select the new landscape. If **Location from landscape** is enabled, Stellarium moves to the observer coordinates automatically.

To replace a landscape after a new export from the same observer, remove the old landscape in **Add/remove landscapes** first, because Stellarium refuses duplicate IDs or names.

### Horizon accuracy

- Altitudes are **geometric**: straight lines from the eye to the terrain on the WGS84 ellipsoid, without refraction, regardless of the terrain's **Earth curvature** setting. Stellarium applies refraction to the sky, not to the horizon. Real air lifts distant horizons slightly (about `0.006` degrees at `10 km`, `0.02` degrees at `30 km`, and `0.05` degrees at `80 km`).
- Distance simplification adds roughly `atan(error per meter)` of angular error (`0.03` degrees at `0.5 m/km`). The file headers report this bound.
- **Edge-limited** azimuths hit their highest point within the outer `5 %` of the terrain radius (or see no terrain). If more than `5 %` of azimuths are edge-limited, Terregio logs a warning so you can rebuild with a larger **Context radius** (up to `80 km`).
- The profile includes only the terrain mesh. Added Blender objects are excluded, and trees or buildings appear only if present in the elevation source.

## Heights

- The terrain mesh keeps orthometric heights (above sea level): at `z = 0`, the ground stands at `origin.height_m` above sea level.
- GPS, Cesium, and Unreal GeoReferencing use ellipsoidal heights. Terregio adds the EGM2008 geoid height (for example `+48.0 m` at Stonehenge).
- Terregio bundles EGM2008 on a 10-minute grid (`3.8 MB`), which agrees with the full NGA 2.5-minute grid within `0.15 m` across `99 %` of the Earth and `1.5 m` at worst in high mountains.
- National vertical datums (`NAVD88`, `ODN`, and others listed in `vertical_datums`) differ from EGM2008 by up to about `1 m`.

## Datums

National sources publish positions in their national datum. Servers (or Terregio, for the UK, Switzerland, and New Zealand) convert them to latitude and longitude while treating the national datum as WGS84. This is accurate enough for sun and sky alignment, while leaving small offsets that matter only when overlaying survey-grade LiDAR or photogrammetry:

| Datum (`horizontal_datums`) | Region / Source | Typical offset from WGS84 in 2026 |
|---|---|---|
| `NAD83` | USGS 3DEP (US) | About `1 to 1.5 m` |
| `ETRS89` (`RGF93`, `CHTRF95`) | UK (via OSTN15), France, Spain, Netherlands, Switzerland | About `0.9 m`, growing `2.5 cm` per year |
| `NZGD2000` | New Zealand | About `1 to 1.3 m`, growing `5 cm` per year |
| `WGS84` | Copernicus, global fallback | None |

Terregio records these datums without shifting for them. To align survey data to centimeter precision, transform it to WGS84 at the survey epoch first (for example with PROJ).

## Limits

- Terregio uses one geoid height at the origin for the whole terrain rather than following the geoid's slope (typically under `1 m` over `50 km`).
- **Geocentric** and **Web Mercator** terrains are not in the WGS84 local ENU frame. They store the georeference record without `local_to_lla` conversion.
