---
name: pixel-perfect-2d
description: "Crisp pixel art: PPU, Point, no compression, pixel pivots, Pixel Perfect Camera (URP/Built-in)."
requires:
  unity: ">=6000.0"
packages:
  com.unity.render-pipelines.universal: ">=17.0.0"
  com.unity.2d.pixel-perfect: ">=5.0.0"
tools: [import, 2d, settings]
---

# Pixel-perfect 2D

## When this applies

A 2D game with pixel art looks blurry, shimmers when sprites move, or has pixels of different sizes. Three things make
pixel art crisp: every sprite imported the same way, pivots on whole pixels, and a Pixel Perfect Camera that scales the
view by whole multiples.

Decide first:

- **Which Pixel Perfect Camera.** With URP, the component is part of URP (`UnityEngine.Rendering.Universal.PixelPerfectCamera`);
  Unity says not to install the separate 2D Pixel Perfect package, which works only with the Built-in Render
  Pipeline. With the Built-in pipeline, install `com.unity.2d.pixel-perfect` (5.0 for 6000.0, 5.1 for 6000.3) and use
  `UnityEngine.U2D.PixelPerfectCamera`. Check the pipeline with `get_project_settings` `section:"graphics"`.
- **Pixels per unit (PPU).** One value for all the art, usually the tile size (16 or 32), so one tile is one unit.
- **Reference resolution.** The resolution the art is drawn for, such as 320 x 180 or 640 x 360.
- **Snapping** (URP's Grid Snapping): None; Pixel Snapping, which draws sprites on the pixel grid without moving their
  Transforms; or Upscale Render Texture, which renders at the reference resolution and scales up, so rotated sprites
  keep square, upright pixels.

## Steps

1. **Import settings** for every sprite texture: `get_import_settings` on one, then `set_import_settings` with `folder`
   (or `paths`) and `settings` `{"textureType": "Sprite", "spritePixelsPerUnit": 16, "filterMode": "Point",
   "textureCompression": "Uncompressed"}`. Unity's own steps are the same PPU everywhere, Point filtering and no
   compression. Mipmaps are usually off for 2D art (`mipmapEnabled: false`). Preview with `dry_run:true`; the change
   is saved to the `.meta` files and Ctrl+Z can't revert it, so keep the `old` values the result lists.
2. **Pivots on whole pixels.** When slicing, choose `pivot_x`/`pivot_y` so that pivot times the sprite's size is a
   whole number (`slice_sprite_sheet`, the `sprite-slicing` guide). A center pivot on an odd-sized sprite lands on half
   a pixel. Unity's manual way is Sprite Editor > Pivot: Custom, Pivot Unit Mode: Pixels.
3. **Camera.** On the main camera, `add_component` with `type` `UnityEngine.Rendering.Universal.PixelPerfectCamera`
   (URP) or `UnityEngine.U2D.PixelPerfectCamera` (package), then `update_component` with `fields`, for example
   `fields:{"assetsPPU":16,"refResolutionX":320,"refResolutionY":180,"gridSnapping":"PixelSnapping"}`:
   - URP: `assetsPPU`, `refResolutionX`, `refResolutionY`, `gridSnapping` (`None`, `PixelSnapping`,
     `UpscaleRenderTexture`), `cropFrame` (`None`, `Pillarbox`, `Letterbox`, `Windowbox`, `StretchFill`).
   - Package: `assetsPPU`, `refResolutionX`, `refResolutionY`, `upscaleRT`, `pixelSnapping`, `cropFrameX`,
     `cropFrameY`, `stretchFill`.

   `assetsPPU` must equal the sprites' PPU.
4. **Atlases:** a packed sprite draws from the atlas texture, so set the atlas the same way: `create_sprite_atlas`
   with `filter_mode:"point"` and `compression:"none"` (the `sprite-atlases` guide).
5. **Scene snapping** is an Editor setting the user changes: in the Scene view's Grid and Snap overlay, set Grid Size
   to 1 / PPU (0.0625 for 16) and turn Grid Snapping on, so placed objects sit on pixels.

## Verify

- `set_import_settings` with the same `folder` and settings and `dry_run:true`: no changes reported means every
  texture already matches; otherwise `get_import_settings` on the ones it lists.
- `get_components` on the camera: the Pixel Perfect Camera's values. Its Inspector shows the Current Pixel Ratio,
  which should be a whole ratio such as 3:1 at the target resolution.
- `capture_screenshot` of the Game view at the target resolution; zoom in on edges for blur or uneven pixel sizes.

## Pitfalls

- **Mixed PPU** gives pixels of different sizes; one stray texture at 100 (Unity's default) is enough.
- **Bilinear filtering or compression** blurs edges and adds color noise; check overrides per platform too
  (`get_import_settings` lists them).
- **URP Filter Mode** on the camera: Retro AA (the default) reduces shimmer when stretching but softens pixels; Point
  is sharper but can shimmer.
- **Cinemachine** fights the Pixel Perfect Camera over the orthographic size; add the Cinemachine Pixel Perfect
  extension to the virtual cameras.
- **Sub-pixel movement:** Pixel Snapping or code that rounds positions (`RoundToPixel` on the component) keeps sprites
  from jittering between pixels.

## Docs

The Manual links are the 6000.3 pages; for 6000.0, change `6000.3` to `6000.0` in the URL. `unity_docs` (the `docs` family) reads them.

- [Add a pixel perfect camera (URP)](https://docs.unity.com/en-us/engine/6000.3/manual/unity2d/2d-urp/2d-pixelperfect/prep-sprites.md)
- [Configure a pixel perfect camera (URP)](https://docs.unity.com/en-us/engine/6000.3/manual/unity2d/2d-urp/2d-pixelperfect/configure.md)
- [Pixel Perfect Camera component reference (URP)](https://docs.unity.com/en-us/engine/6000.3/manual/unity2d/2d-urp/2d-pixelperfect/ref.md)
- [PixelPerfectCamera API (URP 17.0)](https://docs.unity3d.com/Packages/com.unity.render-pipelines.universal@17.0/api/UnityEngine.Rendering.Universal.PixelPerfectCamera.html)
- [2D Pixel Perfect package (Built-in only)](https://docs.unity3d.com/Packages/com.unity.2d.pixel-perfect@5.0/manual/index.html)
- [PixelPerfectCamera API (2D Pixel Perfect 5.0)](https://docs.unity3d.com/Packages/com.unity.2d.pixel-perfect@5.0/api/UnityEngine.U2D.PixelPerfectCamera.html)
