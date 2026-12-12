---
name: sprite-slicing
description: "Slice sprite sheets by grid or transparency: pivots, naming, re-slicing without broken refs."
requires:
  unity: ">=6000.0"
packages:
  com.unity.2d.sprite: ">=1.0.0"
tools: [2d, import]
---

# Sprite slicing

## When this applies

A texture holds several images (an animation strip, a character sheet, a tileset) and needs to become separate
sprites, or a sheet was sliced wrongly and needs slicing again. `slice_sprite_sheet` does what the Sprite Editor's
Slice menu does: it sets the texture to Sprite with Sprite Mode Multiple and writes one rectangle per sprite. It needs
the 2D Sprite package (`com.unity.2d.sprite`), a core package in Unity 6; `list_packages` (the `packages` family) confirms it.

Decide the mode from the image:

- **`grid_by_cell_size`** (`cell_width`, `cell_height`): every frame has the same pixel size. The usual choice for
  tilesets and animation strips.
- **`grid_by_count`** (`columns`, `rows`): you know the layout, not the pixel size.
- **`automatic`** (`min_size`): irregular images separated by fully transparent pixels. Each island of touching
  pixels (diagonals count) becomes a sprite; `min_size` drops specks smaller than that many pixels.

Grids also take `offset_x`/`offset_y` (pixels skipped at the left and **top** edges) and `padding_x`/`padding_y` (the
gap between cells), for sheets with a border or gutters. Sprites are numbered from the top-left, row by row.

## Steps

1. **Look at the texture:** `get_import_settings` shows its type and sprite mode. If the cell size isn't known, ask,
   or work it out from the image size and the frame count.
2. **Preview:** `slice_sprite_sheet` with `path`, `mode`, the size arguments and `dry_run:true`. Check the sprite count
   and the first rectangles it reports before writing.
3. **Pivot:** `pivot` takes a preset (`center` by default, `bottom` for characters standing on the ground, `top_left`
   and so on), or `pivot_x` and `pivot_y` from 0 to 1 for a custom one. For pixel art, choose a pivot that lands on a
   whole pixel (the `pixel-perfect-2d` guide).
4. **Names:** `naming` uses `{name}` (the texture's name) and `{index}`; the default is `{name}_{index}`. Pick names
   that say what each frame is when the order means something (`hero_run_{index}`).
5. **Empty cells:** `skip_empty` (default true) leaves out cells that are fully transparent, so a half-filled last row
   doesn't make blank sprites.
6. Run it for real, then set the other import settings the art needs with `set_import_settings` (PPU, filter mode,
   compression).

## Re-slicing

A re-slice keeps the ID of every sprite whose name is unchanged, so animations, prefabs and tiles that use those
sprites keep working. A sprite whose name disappears is removed, and whatever referenced it loses the reference. So
when correcting a slice, keep the naming pattern, and check what uses the sheet first with `get_asset_references` (load the `assets` family). The
result lists the previous rectangles (`previousRects`), and the change can't be undone with Ctrl+Z. Slicing again
puts back an earlier grid or automatic slice when you know its arguments; a sprite that was removed comes back with a
new ID, so references to it stay broken, and hand-edited rectangles go back through the Sprite Editor.

## Verify

- The result's sprite count and names match the frames you expect.
- `get_asset_info` on the texture lists the sprites as sub-assets.
- `capture_screenshot` after placing a sprite, or check an animation that uses them.

## Pitfalls

- **Automatic needs real transparency.** A pixel counts as content when its alpha is above 0, so a faint shadow or a
  background color joins images into one island. JPG has no alpha at all: use a grid with `skip_empty:false`.
- **Formats other than PNG and JPG** are read through the imported texture: `isReadable` must be on, and a
  `maxTextureSize` smaller than the image shrinks it, so the rectangles wouldn't match. The tool refuses and points at
  `set_import_settings`.
- **Offsets are from the top**, as in an image editor, though Unity's sprite rectangles count from the bottom; the
  tool converts.
- **Gutters:** if frames are drawn edge to edge, packing them into an atlas with padding (and Point filtering) avoids
  pixels bleeding from the neighbor frame.
- A single call writes at most 16,384 sprites.

## Limits

The tool doesn't do the Sprite Editor's Isometric Grid slicing, 9-slice borders (for UI and tiled sprites), custom
outlines or custom physics shapes. Those are set in the Sprite Editor window (select the texture > Sprite Editor).

## Docs

The Manual links are the 6000.3 pages; for 6000.0, change `6000.3` to `6000.0` in the URL. `unity_docs` (the `docs` family) reads them.

- [Import a sprite or spritesheet texture](https://docs.unity.com/en-us/engine/6000.3/manual/unity2d/sprite/import-images-sprites.md)
- [Cut out sprites from a texture](https://docs.unity.com/en-us/engine/6000.3/manual/unity2d/sprite/use-editor.md)
- [Sprite Editor tab reference](https://docs.unity.com/en-us/engine/6000.3/manual/unity2d/sprite/sprite-editor-window-reference/reference.md)
- [9-slice a sprite](https://docs.unity.com/en-us/engine/6000.3/manual/unity2d/sprite/9-slice/set-sprite-9slicing.md)
- [2D Sprite package 1.0](https://docs.unity3d.com/Packages/com.unity.2d.sprite@1.0/manual/index.html)
