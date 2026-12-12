---
name: rule-tiles
description: "Rule Tiles: create_tiles templates, their sprite order, first-match rules, Inspector-only parts."
requires:
  unity: ">=6000.0"
packages:
  com.unity.2d.tilemap.extras: ">=4.1.0"
tools: [2d]
---

# Rule tiles

## When this applies

The user wants terrain, platforms or walls that draw the right edge and corner sprites by themselves while they paint.
A Rule Tile holds a list of tiling rules; each rule checks some neighbor cells and outputs a sprite. It comes from the
2D Tilemap Extras package (`com.unity.2d.tilemap.extras`: 4.1 is released for 6000.0, 6.0 for 6000.3). If
`list_packages` doesn't show it, load the `packages` family and install it with `add_package` (an approved plan step;
scripts reload).

**How rules match.** Unity checks the rules from the top and uses the **first** one whose neighbor conditions all hold;
a cell no rule matches shows the Default Sprite. A neighbor condition is "this tile" (the same Rule Tile asset) or "not
this tile" (anything else, including empty); a neighbor a rule doesn't mention is ignored. So specific rules go before
general ones, and two different Rule Tiles never count as each other's neighbors.

## The `create_tiles` templates

`create_tiles` with `source` (a sliced texture or a folder), `output_folder` and `rule_tile` `{"name", "template",
"sprites"?}` writes one Rule Tile asset. The source's sprites fill the template's slots **in order**; a sheet sliced with
`slice_sprite_sheet` is in reading order (top-left first, row by row), so a sheet drawn in the slot order below needs no
`sprites` list. Otherwise pass `sprites`: the sprite names in slot order.

| Template | Sprites, in slot order | Rules |
|---|---|---|
| `nine_slice` | 9: top_left, top, top_right, left, center, right, bottom_left, bottom, bottom_right | each slot checks the 4 side neighbors (up, left, right, down), filled or empty as that slot's position implies; default sprite: center |
| `nine_slice_inner_corners` | 13: the nine above, then inner_top_left, inner_top_right, inner_bottom_left, inner_bottom_right | the nine side rules, plus one rule per inner corner: all 4 sides filled and that diagonal empty, placed before the center rule |
| `horizontal` | 3 or 4: left, middle, right, optional single | checks left and right only; default sprite: single, else middle |
| `vertical` | 3 or 4: top, middle, bottom, optional single | checks up and down only; default sprite: single, else middle |
| `random` | 2 to 64 variants | one rule with Random output: each cell gets one of the sprites |

What the rules mean in practice:

- **`nine_slice`:** a slot matches only its exact pattern of side neighbors (top_left = nothing above or to the left,
  something to the right and below). A cell whose pattern isn't one of the nine, such as a single isolated tile or a
  strip one tile thick, matches no rule and shows the center sprite. Paint areas at least 2 tiles in both directions,
  or add rules by hand for thin strips and lone tiles.
- **Inner corners:** where a filled area turns a corner inward, the cell has all 4 sides filled and one diagonal empty.
  The four inner rules come first, in the order inner_top_left, inner_top_right, inner_bottom_left,
  inner_bottom_right, so when several diagonals are empty the first in that order wins. Diagonals are checked only by
  these rules.
- **`horizontal` / `vertical`:** left (top) = nothing before and something after; middle = both; right (bottom) =
  something before and nothing after; single = neither. Without a single sprite, a lone tile shows middle.

## Steps

1. Slice the sheet (`sprite-slicing`) with names you can list, and import it as the tiles need (PPU equal to the tile
   size, Point filtering for pixel art).
2. `create_tiles` with `rule_tile` and `dry_run:true`: the preview lists which sprite goes in which slot. Fix the order
   with `sprites` if needed.
3. Run it. To get a palette with the Rule Tile in it, pass `palette` in the **same** `create_tiles` call as
   `rule_tile` (the palette is laid out from what the call creates; a separate call makes a palette of plain tiles), or
   the user drags the Rule Tile asset into the Tile Palette window.
4. Paint a test patch with every case (a 3x3 block, an L-shaped area for inner corners, a lone tile, a 1-wide strip)
   and look at it with `capture_screenshot`.

## Changing a Rule Tile

Run `create_tiles` again with `overwrite:true`: an existing plain Rule Tile is rewritten in place (same file and GUID),
so tilemaps already painted with it keep it and redraw with the new rules. A Rule Tile subclass (Isometric, Hexagonal,
or a custom one) or a plain Tile at that path is refused. Hand edits in the Inspector are lost on a rewrite.

## Beyond the templates (in the Inspector)

The Rule Tile Inspector does what the templates don't: rules for thin strips and lone tiles, GameObject outputs,
per-rule colliders, Animation output (a frame list with min and max speed), the Random output's Noise and Shuffle
(rotations and mirrors), and Extend Neighbor for rules that look further than one cell. Rules are reordered by
dragging; keep specific rules above general ones. For variants that reuse the rules with other
sprites, a Rule Override Tile (Create > 2D > Tiles > Rule Override Tile) points at the Rule Tile and swaps sprites.
Extras 6.0 also has an Auto Tile, which matches sprites by masks painted on the texture instead of rules.

## Verify

- The `create_tiles` result: `ruleTile.slots` (which sprite is in which slot), `ruleCount` and `defaultSprite`. (A
  `get_asset_info` read, in the `assets` family, lists only the first items of long lists, so it isn't a full check of the rules.)
- The painted test patch shows the right sprite in every case.

## Pitfalls

- **Wrong sprite in a slot** is almost always the sprite order: check the preview's slot list against the sheet.
- **A thin strip or lone tile shows the center sprite**: no rule covers it (above).
- **Mixed tiles don't connect:** a plain Tile, or another Rule Tile, next to this one counts as "not this tile".

## Docs

`unity_docs` (the `docs` family) reads these (2D Tilemap Extras 4.1 for 6000.0, 6.0 for 6000.3):

- [Create a rule tile (4.1)](https://docs.unity3d.com/Packages/com.unity.2d.tilemap.extras@4.1/manual/RuleTile.html)
- [Rule Tile Inspector window reference (4.1)](https://docs.unity3d.com/Packages/com.unity.2d.tilemap.extras@4.1/manual/RuleTile-Inspector.html)
- [Rule Override Tile (4.1)](https://docs.unity3d.com/Packages/com.unity.2d.tilemap.extras@4.1/manual/RuleOverrideTile.html)
- [Create a rule tile (6.0)](https://docs.unity3d.com/Packages/com.unity.2d.tilemap.extras@6.0/manual/RuleTile.html)
- [Auto Tile (6.0)](https://docs.unity3d.com/Packages/com.unity.2d.tilemap.extras@6.0/manual/AutoTile.html)
