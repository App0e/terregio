# Notice

Terregio is a modified version of **PTerrain** by Henrik Engström
(<https://github.com/henrike586/pterrain>), copyright (C) 2026 Henrik Engström,
licensed under the GNU General Public License v3.0 or later.

Terregio modifications are copyright (C) 2026 Adam Appleton, and are distributed under the
same licence (see `LICENSE`).

Main changes from PTerrain (from 2026-11-27):

- National 1 m LiDAR elevation sources with global fallback (`src/sources/`).
- National high-resolution orthophoto sources.
- Chunked output for real-time engines, per-chunk textures, glTF export.

The Terregio source for this version is in the [release archive](https://github.com/App0e/terregio/releases/download/v0.6.3/terregio-0.6.3-source.zip).

Data downloaded by Terregio is subject to each provider's own licence. See [Data sources](doc/data-sources.md).

## Bundled software

The release includes these Python packages. Their wheels contain their licence
texts.

- [Pillow 13.0.0](https://pypi.org/project/pillow/13.0.0/#files). See the upstream source distribution and the licence files in each Pillow wheel.
- [laspy 2.7.0](https://pypi.org/project/laspy/2.7.0/#files). BSD 2-Clause.
- [lazrs 0.8.2](https://pypi.org/project/lazrs/0.8.2/#files). MIT.
- [Esri LERC 4.3.0](https://github.com/Esri/lerc/tree/v4.3.0). Apache 2.0. The Terregio wheel repackages Esri's Python files and platform binaries. See [LERC notice](LICENSES/LERC-NOTICE.txt).

## Bundled data

- `src/sources/data/crs_table.json`: A Terregio lookup table derived from
  selected entries in the EPSG Geodetic Parameter Dataset v11.022 via PROJ
  and pyproj. The International Association of Oil & Gas Producers (IOGP) owns
  the EPSG Dataset. The subset is distributed at no charge and without warranty
  under the [IOGP EPSG Dataset Terms of Use](https://iogp.georepository.com/terms-of-use.html).
  Keep this acknowledgement and inform recipients of those terms if you
  redistribute the data. For full official definitions, consult the
  [EPSG Registry](https://epsg.org/).
- `src/data/egm2008_10min.zlib`: EGM2008 geoid heights on a 10 minute grid, derived by
  `tools/build_egm2008_grid.py` from the NGA EGM2008 2.5 minute grid (`us_nga_egm08_25.tif`
  from the PROJ data CDN, <https://cdn.proj.org/>). EGM2008 is a product of the US National
  Geospatial-Intelligence Agency, approved for public release with unlimited distribution.
- `src/sources/data/ostn15_shifts.zlib`: OSTN15, see `LICENSES/OSTN15-BSD-2-Clause.txt`.
