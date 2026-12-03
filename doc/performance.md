# Terrain performance

## Build a small area first

1. Select **Draft** quality and a **Context radius** of **5 km** for your first build.
2. Check the terrain from the height and position where a viewer or player will stand.
3. Increase **Context radius** if you need more of the horizon in view.

The first build at a new place downloads elevation and imagery tiles. A repeat build at the same location reuses the local cache. Increasing **Site size**, **Context radius**, or **Quality** increases download size, build time, and memory use.

## Plan for your target platform

In **Site + surroundings**, select **Target platform** before you click **Generate**. The **Budget (last terrain)** panel estimates how many terrain chunks and triangles are in view from the site center in the worst horizontal view direction. It also estimates terrain texture memory. Measure the full scene on your target device to see how it performs with your other assets.

- Reduce **Site size** if the detailed site uses too many triangles.
- Set **Viewshed** to **Drop hidden chunks** or **Simplify hidden chunks** to reduce areas hidden behind hills. Set **Viewshed** to **Off** if viewers or cameras can move above or outside the site.
- Lower **Imagery** or **Quality**, or turn **Normal maps** off in **Detail**, if terrain textures use too much memory.
- On **PC and console (Nanite)**, **Tris** (`8,000,000`) and **Chunks** (`2,000`) act as a memory guard rather than a frame-rate limit, and textures are streamed without a memory budget cap. See [Tutorial 6: PC/Nanite builds and how Terregio budgets work](./tutorials/06-pc-nanite-and-budgets.md).

## Adjust Classic rings

1. Start with a low **DEM preset** and **Imagery** preset.
2. Raise **DEM preset** if the terrain shape is too coarse.
3. Raise **Imagery** if the aerial photo is too blurry at your viewing distance.

See [Parameters](./parameters.md) for all settings in both layouts, or follow the platform walkthroughs in [Tutorial 3 (Quest 3)](./tutorials/03-standalone-vr-quest-3.md) and [Tutorial 4 (General PC and PC VR)](./tutorials/04-general-pc.md).
