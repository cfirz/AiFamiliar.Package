---
name: terrain-authoring
description: "Terrain dressing: texture layers, painting, trees, grass and detail meshes, holes; seeded scatter with slope and height filters."
requires:
  unity: ">=6000.0"
tools: [terrain]
---

# Terrain authoring

## When this applies

The user wants a terrain to look like a place: ground textures, forests, grass, rocks, cave openings. Shape comes
first (`edit_terrain`: `set`, `raise`, `smooth`, `flatten`, `noise`), dressing second (`paint_terrain`), because the
slope and height filters read the finished heights. Read before writing: `get_terrain` lists the layers, tree and
detail prototypes (with tree counts) and resolutions; `sample` points return the layer weights, detail values and
holes there; `layer_coverage:true` gives each layer's share of the surface; `trees` pages through instances.

Every `paint_terrain` call is one ordered `operations` list, validated as a whole before anything changes. Preview
it with `dry_run:true`, then run it. Every call is one Undo step; a new layer file it creates stays on disk after
Ctrl+Z (then the result's first key, `undoable`, is false).

## Areas and filters

Most operations take an area: `center` + `radius` (a circle, with `falloff` for a soft edge), `min` + `max` world
corners (a rectangle), `whole:true`, or `center` alone (one cell; refused by `scatter_trees` and `clear_trees`, which
need a radius or corners). Positions are world x/z in metres.

Scatter operations take filters: `min_slope`/`max_slope` in degrees, `min_height`/`max_height` in metres above the
terrain's base, and `layer` + `min_weight` (only where that layer is painted at least that much). A filter left at
0 or blank is ignored; it never filters everything out.

## Texture layers

A Terrain Layer is an asset (diffuse texture, optional normal map, tiling) shared by every tile that uses it. The
first layer added covers the whole terrain; the others start at 0 and are painted on. Weights at each point always
add up to 1, so painting one layer takes weight from the others.

1. `add_layer` with `layer` (an existing `.terrainlayer`), or a new one: `layer_path` + `diffuse` (+ `normal`,
   `tile_size` in metres, `tile_offset`). Textures are used as they are; a normal map that isn't imported as one
   gets a note (fix it with `set_import_settings`; load the `import` family).
2. `fill_layer` sets a layer to full weight (area default: whole). `paint_layer` blends it in with `opacity`.
3. `remove_layer` gives its weight to the remaining layers.

Plan four layers per tile on URP and the Built-in pipeline (each further four costs another render pass) and at
most eight on HDRP, where layers past eight show black. Typical setup: a base ground layer, then rock on slopes
and snow on peaks. `paint_layer` has no slope filter: find the steep or high ground with `get_terrain`
(`height_region`, `sample` steepness) and paint circles or rectangles there.

## Trees

1. `add_tree_prototype` with a `prefab`. Unity draws terrain trees from a MeshRenderer on the prefab's root or a
   LODGroup; prefabs that have neither are refused, because Unity would drop every instance. `bend_factor` only
   matters for Tree Editor trees.
2. `scatter_trees` with `prototype`, and `count` or `density` (trees per hectare), `seed`, filters, `min_scale`/
   `max_scale`, `rotation` (a fixed yaw, 0 included; omit it for random), `min_spacing` in metres. The same seed
   gives the same forest. With `density`, the pattern is anchored in the world and keyed on the prefab, so
   neighbouring tiles scattered with one seed meet without a seam; `count` spaces trees by the area, so it doesn't,
   and `min_spacing` isn't kept across a tile edge. The result reports how many spots each filter rejected; loosen
   the one that rejected most when too few trees land.
3. `place_trees` with `positions` for individual trees (they stand on the ground).
4. `clear_trees` needs `all:true`, a `prototype`, an area, or a prototype in an area. `remove_tree_prototype`
   removes the prototype and its trees.

A call places at most 20,000 new trees; cover a large world tile by tile or with a lower density. Trees on a
terrain aren't GameObjects: they have no scripts, and colliders come from a Capsule Collider on the prefab.

## Grass and detail meshes

Details need a detail resolution: `edit_terrain` `resize` with `detail_resolution` (for example equal to the
alphamap resolution) when `get_terrain` shows 0.

1. `add_detail_prototype` with `texture` (a grass billboard) or `prefab` (an instanced mesh, Unity's recommended
   mode for rocks and bushes), with `width`/`height` as `[min, max]` size ranges.
2. `paint_detail` with `value` (1-255, the density in each cell), `scatter_detail` with `value`, `coverage` (0-1,
   the share of cells) and filters, `clear_detail` with a `prototype` or `all:true`.

What a value means depends on the terrain's detail scatter mode (`get_terrain` `detailScatterMode`): in coverage
mode it is how much of the cell is covered, scaled by the prototype's density; in instance-count mode it is the
number of instances in the cell. Start low and raise it after a look in the Scene view.

## Holes

`set_holes` with `mode:"cut"` or `"fill"` and an area. A hole removes the surface and its collider, for cave or
tunnel entrances; build the cave itself with meshes. On URP, enable Terrain Holes in the URP asset or holes vanish
in builds.

## Steps for a quick landscape

1. `get_terrain` for the target; shape it with `edit_terrain` if needed.
2. One `paint_terrain` call: `add_layer` grass (new, at `Assets/Terrain/Layers/Grass`), `add_layer` rock,
   `paint_layer` rock in the steep or high areas.
3. A second call (filters on a layer read the painted weights, so paint first): `add_tree_prototype`,
   `scatter_trees` with `max_slope:30`, `min_spacing:3`, and `layer` + `min_weight:0.5` on the grass.
4. A third: `add_detail_prototype` with a grass texture, `scatter_detail` with `coverage:0.6`, `max_slope:35`.
5. `capture_screenshot` to show the result.

## Docs

The Manual links are the 6000.3 pages; for 6000.0, change `6000.3` to `6000.0` in the URL. `unity_docs` (the `docs` family) reads them.

- [Terrain Layers](https://docs.unity.com/en-us/engine/6000.3/manual/creating-environments/script-terrain/terrain-textures/class-terrain-layer.md)
- [Paint Texture](https://docs.unity.com/en-us/engine/6000.3/manual/creating-environments/script-terrain/terrain-textures/terrain-paint-texture.md)
- [Add trees to the terrain](https://docs.unity.com/en-us/engine/6000.3/manual/creating-environments/script-terrain/terrain-trees/terrain-trees.md)
- [Grass and other details](https://docs.unity.com/en-us/engine/6000.3/manual/creating-environments/script-terrain/terrain-grass.md)
- [Paint holes in the terrain](https://docs.unity.com/en-us/engine/6000.3/manual/creating-environments/script-terrain/terrain-height/terrain-basic-sculpting/terrain-paint-holes.md)
- [Terrain Settings reference](https://docs.unity.com/en-us/engine/6000.3/manual/creating-environments/script-terrain/terrain-other-settings.md)
- [TerrainData](https://docs.unity.com/en-us/engine/6000.3/script-reference/unityengine/terraindata.md)
- [DetailPrototype](https://docs.unity.com/en-us/engine/6000.3/script-reference/unityengine/detailprototype.md)
