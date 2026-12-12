---
name: sprite-atlases
description: "Sprite Atlases for fewer 2D draw calls: grouping, Sprite Atlas mode, V1/V2, late binding."
requires:
  unity: ">=6000.0"
tools: [2d, settings]
---

# Sprite atlases

## When this applies

A 2D scene or UI draws many sprites from separate textures, so each texture costs its own draw call, or the user asks
for an atlas. A Sprite Atlas packs several sprites into one texture so they can be drawn together. (With the SRP
Batcher, Unity notes the draw-call count may not drop, but performance improves by a similar amount.)

Decide what goes together. Unity's guidance is separate atlases for:

- sprites used at the same time (one atlas per scene or per screen), so a scene doesn't load sprites it never shows;
- sprites that need different compression (detailed characters versus simple environment art);
- frequently and rarely used sprites.

A sprite should be in one atlas only: when it is in several, Unity picks one of them at random at runtime.

## The Sprite Atlas mode

Packing depends on **Project Settings > Editor > Sprite Atlas > Mode**. Read it with `get_project_settings`
`section:"editor"` (`spritePackerMode`); the assistant can't change it, so the user does:

| Inspector name | `spritePackerMode` | Packs |
|---|---|---|
| Disabled (the default) | `Disabled` | nothing |
| Sprite Atlas V1 - Enabled For Builds | `BuildTimeOnlyAtlas` | builds only (V1 `.spriteatlas`) |
| Sprite Atlas V1 - Always Enabled | `AlwaysOnAtlas` | builds and before Play mode (V1) |
| Sprite Atlas V2 - Enabled | `SpriteAtlasV2` | builds and before Play mode (V2 `.spriteatlasv2`) |
| Sprite Atlas V2 - Enabled For Builds | `SpriteAtlasV2Build` | builds (the Editor settings page says builds only; the Create a sprite atlas page adds Play mode); edit-time views use the original textures |
| (obsolete legacy Sprite Packer values) | `BuildTimeOnly`, `AlwaysOn` | ignores Sprite Atlas assets; the tool's result says to switch to a Sprite Atlas mode |

V1 was the format up to 2022.2. Choosing V2 - Enabled migrates every `.spriteatlas` to `.spriteatlasv2` and removes
the old files, with no way back, so back up first. `create_sprite_atlas` follows the mode: a V1 mode writes a V1
atlas, anything else a V2 atlas, with a note when the mode means it won't pack yet.

## Steps

1. Check the mode (above) and tell the user if it needs changing.
2. Prepare the sprites: Read/Write off unless a script reads their pixels; sprites sliced and named (`sprite-slicing`).
3. `create_sprite_atlas` with `path` (for example `Assets/Art/Atlases/Characters`; the extension is added) and
   `packables`: folders, sprite textures or sliced sheets. A folder packs everything in it, a sliced sheet all its
   sprites, and `{asset, sub_asset}` one sprite of a sheet. Preview with `dry_run:true`.
4. Settings:
   - `padding`: pixels between sprites (1 to 32; the Inspector's default is 4). More padding stops neighbors bleeding
     in with filtering and mipmaps.
   - `allow_rotation`: off for UI (Canvas) sprites, which would show rotated.
   - `tight_packing`: packs along each sprite's outline instead of its rectangle.
   - `filter_mode` (`point` for pixel art), `compression` (`none`, `low`, `normal`, `high`), `max_size`.
   - `include_in_build` (default true): Unity loads the atlas at startup and binds it to its sprites. Off means the
     game loads it itself (late binding, below).
5. Replace an existing atlas only when asked: `overwrite:true`.

## Late binding

With `include_in_build:false` the atlas isn't loaded automatically. Sprites stay invisible until a script answers
`SpriteAtlasManager.atlasRequested` with the atlas (loaded from Resources or an AssetBundle). Use it for atlases
of content that loads on demand, such as per-level art.

## Verify

- The `create_sprite_atlas` result: `packables` (what was packed), `settings` and any `packerModeNote`.
- The Inspector's **Pack Preview** button shows the packed texture; the user can press it. In Play mode (or a build,
  depending on the mode) sprites draw from the atlas texture; the Frame Debugger shows fewer texture switches.
- `get_performance_stats` (load the `diagnostics` family) in Play mode compares draw calls and batches before and after.

## Pitfalls

- **Mode Disabled:** the atlas asset exists but nothing packs; this is the default and the most common surprise.
- **Atlas settings win:** a packed sprite draws from the atlas texture, so its filter mode and compression are the
  atlas's, not the source texture's. Set pixel-art atlases to Point and no compression.
- **Max size:** if a sprite is larger than `max_size`, Unity ignores the setting and uses the smallest size that
  fits the sprites.
- **Secondary textures** (normal and mask maps): pack sprites that have the same set, or the combined secondary
  textures waste space.
- **Variant atlases** (lower-resolution copies of a master atlas, for low-end devices) are set up in the Inspector
  (Type: Variant, Master Atlas, Scale); the tool creates master atlases only.

## Docs

The Manual links are the 6000.3 pages; for 6000.0, change `6000.3` to `6000.0` in the URL. `unity_docs` (the `docs` family) reads them.

- [Sprite atlases](https://docs.unity.com/en-us/engine/6000.3/manual/unity2d/sprite/atlas/atlas-introduction.md)
- [Create a sprite atlas](https://docs.unity.com/en-us/engine/6000.3/manual/unity2d/sprite/atlas/create-sprite-atlas.md)
- [Sprite Atlas Inspector window reference](https://docs.unity.com/en-us/engine/6000.3/manual/unity2d/sprite/atlas/sprite-atlas-reference.md)
- [Upgrade Sprite Atlas V1 assets](https://docs.unity.com/en-us/engine/6000.3/manual/unity2d/sprite/atlas/sprite-atlas-v2.md)
- [Load sprite atlases manually at runtime](https://docs.unity.com/en-us/engine/6000.3/manual/unity2d/sprite/atlas/load-sprite-atlas-spriteatlasmanageratlasrequested.md)
- [Create lower resolution versions of sprite atlases](https://docs.unity.com/en-us/engine/6000.3/manual/unity2d/sprite/atlas/master-variant-sprite-atlases.md)
- [Editor settings (Sprite Atlas mode)](https://docs.unity.com/en-us/engine/6000.3/manual/unity-editor/editor-settings-reference/comp-manager-group/class-editor-manager.md)
- [SpritePackerMode](https://docs.unity.com/en-us/engine/6000.3/script-reference/unityeditor/spritepackermode.md)
