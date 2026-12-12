---
name: tile-palettes
description: "Tilemaps: tiles and Tile Palettes from sliced sprites, Grid setup, cell size vs PPU, colliders."
requires:
  unity: ">=6000.0"
packages:
  com.unity.2d.tilemap: ">=1.0.0"
tools: [2d, import]
---

# Tile palettes and tilemaps

## When this applies

The user has tileset art and wants to paint levels with Unity's Tilemap: tile assets, a Tile Palette to paint from, and
a Grid with Tilemaps in the scene. Tiles that pick their sprite from their neighbors are Rule Tiles (the `rule-tiles`
guide). Painting itself happens in the **Tile Palette** window (Window > 2D > Tile Palette); the assistant prepares the
assets and the scene objects, and the user paints.

Decide:

- **Cell size and PPU.** A tile fills one cell when the sprite's size in pixels equals its Pixels Per Unit times the
  Grid's cell size. With the default cell size (1, 1), import 16-pixel tiles at PPU 16.
- **Layout.** Rectangular (the default), hexagonal or isometric. The tools lay out rectangular palettes; hexagonal and
  isometric tilemaps are created from the Unity menus.
- **Layers.** Use several Tilemaps under one Grid (ground, walls, decoration), each with its own Tilemap Renderer
  sorting order; put collision on the wall layer only.

## Steps

1. **Slice the tileset** into sprites (`slice_sprite_sheet`, mode `grid_by_cell_size`, the `sprite-slicing` guide),
   and set PPU, Point filtering and no compression for pixel art with `set_import_settings`.
2. **Tiles and a palette:** `create_tiles` with `source` (the sliced texture, or a folder of textures),
   `output_folder` (for example `Assets/Tiles/Forest`), and `palette` `{"name": "Forest"}`. It writes one `Tile` asset
   per sprite, named by `naming` (default `{sprite}`), and a palette prefab `Forest.prefab` with the tiles on a
   near-square grid. `palette.cell_size` sets a manual cell size; leave it out for automatic. Preview with `dry_run:true`.
3. **Colliders:** `collider_type` on the tiles: `none` (default), `sprite` (the sprite's physics shape) or `grid` (the
   whole cell). For walls, create those tiles with `grid` or `sprite`.
4. **Scene objects:** the user can add them with GameObject > 2D Object > Tilemap > Rectangular, which makes a Grid
   and a child Tilemap. The tools can do the same: `create_gameobject` "Grid" with `add_component` `Grid`, then a child
   "Ground" with `Tilemap` and `TilemapRenderer` (for example `add_component` `type:"TilemapRenderer"`,
   `fields:{"sortingOrder":0}`).
5. **Collision on a layer:** on the wall Tilemap, `add_component` `TilemapCollider2D`. For one merged shape instead of
   one per tile (cheaper physics), add `CompositeCollider2D` too and set the Tilemap Collider 2D's `compositeOperation`
   to `Merge`. Unity adds a `Rigidbody2D` with the composite: set its `bodyType` to `Static` so the walls don't fall.
6. The user opens the Tile Palette window, picks the palette, sets Active Target to the Tilemap and paints.

## Re-running

`create_tiles` refuses to replace existing tiles or palettes unless this conversation created them or `overwrite` is
true. With `overwrite`, an existing palette keeps its file and GUID and is laid out again (losing any manual
arrangement in it), and a Rule Tile is rewritten in place. Plain tiles are written again over their paths, so cells
already painted with a replaced tile may lose it; check painted tilemaps after an overwrite.

## Verify

- `get_asset_info` (load the `assets` family) on the palette prefab and a few tiles: the tile's sprite and collider type.
- `get_scene_hierarchy`: the Grid with its Tilemaps; `get_components` on a Tilemap.
- After painting, `capture_screenshot`: tiles meet without gaps or overlaps.

## Pitfalls

- **Gaps or overlaps between tiles** mean the PPU doesn't match the cell size, or the tiles use bilinear filtering
  (seams); pack the tiles into an atlas with padding and Point filtering (`sprite-atlases`).
- **A tile references one sprite.** New frames in the texture add no tiles (run `create_tiles` again). Re-slicing
  keeps a sprite's ID when its name is unchanged, so its tile still shows it; a renamed or removed sprite leaves its
  tile empty.
- **Sorting:** give each Tilemap its own Order in Layer (on its Tilemap Renderer), so ground, walls and decoration
  draw in the order you mean.
- **Tilesets (6000.3).** The 6000.3 Manual adds tilesets: a Tile Set Importer asset (Assets > Create > 2D > Tile
  Palette > New Tile Set) that makes tiles from textures and updates when the texture changes. The 6000.0 Manual
  doesn't document it, and the tools don't create one.

## Limits

The tools don't paint tiles into a Tilemap, create hexagonal or isometric palettes, or make brushes; the user does
those in the Tile Palette window.

## Docs

The Manual links are the 6000.3 pages; for 6000.0, change `6000.3` to `6000.0` in the URL (the tileset page is
6000.3 only). `unity_docs` (the `docs` family) reads them.

- [Create a tile palette](https://docs.unity.com/en-us/engine/6000.3/manual/unity2d/tilemaps/create-tile-palette/assets.md)
- [Paint tiles into the scene](https://docs.unity.com/en-us/engine/6000.3/manual/unity2d/tilemaps/create-tilemap/create-tilemap.md)
- [Tile Palette window reference](https://docs.unity.com/en-us/engine/6000.3/manual/unity2d/tilemaps/create-tile-palette/tile-palette-editor-reference.md)
- [Tile asset Inspector window reference](https://docs.unity.com/en-us/engine/6000.3/manual/unity2d/tilemaps/reference/tile-asset.md)
- [Enable collision detection for tiles](https://docs.unity.com/en-us/engine/6000.3/manual/unity2d/tilemaps/tilemap-collider-2d/2d.md)
- [Tile Set Importer Inspector reference (6000.3)](https://docs.unity.com/en-us/engine/6000.3/manual/unity2d/tilemaps/create-tile-palette/tile-set-properties.md)
