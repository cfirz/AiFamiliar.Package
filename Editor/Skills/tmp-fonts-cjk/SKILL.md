---
name: tmp-fonts-cjk
description: "TextMesh Pro fonts: static vs dynamic atlases, multi-atlas, fallbacks, CJK sets, clearing data."
requires:
  unity: ">=6000.0"
packages:
  com.unity.ugui: ">=2.0.0"
tools: [assets, diagnostics]
---

# TextMesh Pro fonts and CJK

## When this applies

TextMesh Pro (TMP) text shows empty boxes for some characters (usually Chinese, Japanese or Korean), font assets
bloat the build or keep changing in version control, or the user is adding a language. On Unity 6, TMP is part of
the `com.unity.ugui` 2.0 package (namespace `TMPro`); there is no separate TextMesh Pro package to install. Its
shaders and default settings come from Window > TextMeshPro > Import TMP Essential Resources.

A TMP font asset (`TMP_FontAsset`, a `.asset`) holds a glyph atlas texture and a material as sub-assets, made from a
font file (`.ttf`, `.otf`). UI Toolkit doesn't use TMP font assets: it has its own TextCore font assets and a Text
Settings asset (links below), with the same ideas.

## Decisions

- **Atlas Population Mode.**
  - **Static:** characters are baked in the Font Asset Creator (Window > TextMeshPro > Font Asset Creator). The
    source font isn't needed in the build. Best for text known at build time.
  - **Dynamic:** the atlas starts empty and glyphs are added as text uses them. It costs CPU when new glyphs appear,
    and the source font file is included in builds (CJK fonts are often several to tens of MB). Needed for player
    input, names and chat.
  - **Dynamic OS** (`AtlasPopulationMode.DynamicOS`): like Dynamic but reads the font from the operating system, so
    no font file ships; the font must exist on every target device. A good fallback candidate.
- **Multi Atlas Textures:** when the atlas is full, TMP adds another texture of the same size instead of failing.
  Use it with dynamic CJK fonts, and where a mobile texture-size limit stops one atlas from holding the glyphs.
- **One font asset per CJK language.** Chinese, Japanese and Korean share Unicode code points for Han characters but
  draw some of them differently, so a Japanese font is wrong for Chinese text and the reverse. Use the right font per
  language (for example by locale) rather than one fallback for all.
- **Character sets.** The Font Asset Creator takes ASCII sets, a decimal range, a Unicode hex range, custom characters,
  or **Characters from File** (a text asset). For CJK, bake the characters the game's strings actually use (export the
  localized strings to a text file) instead of a whole standard: common references are about 3,500 characters for
  everyday Simplified Chinese, the 2,136 Jōyō kanji plus kana for Japanese, and 2,350 common Hangul syllables (of
  11,172) for Korean. Then add a Dynamic or Dynamic OS fallback for anything the file missed.
- **Render mode and size.** SDF modes keep text sharp when scaled. Unity's TextCore guidance: SDFAA for dynamic
  assets (fast), SDF16 or SDF32 for static ones, and a padding of about one tenth of the sampling point size. A
  bigger atlas or a smaller sampling size fits more glyphs; the Creator reports characters that didn't fit.

## The fallback chain

When a glyph is missing, TMP searches in this order, each asset once:
1. the text object's font asset; 2. that asset's Fallback Font Assets, in list order and recursively;
3. the text object's sprite asset; 4. the General Fallback Font Assets in TMP Settings, recursively;
5. the default sprite asset; 6. the default font asset; 7. the Missing Glyphs character (the box).

## Steps

1. `detect_ui_frameworks` (its text_mesh_pro group): whether TMP is present, how many TMP components the loaded scenes
   use, and the font assets in the project. `find_assets` with type `TMP_FontAsset` lists them with paths.
2. `get_asset_info` on a font asset: its serialized `fields` (population mode, fallback list, multi-atlas and
   clear-on-build flags, creation settings) and its sub-assets (one atlas texture per page). Read the field names
   there; don't guess them.
3. Fallbacks and flags: `update_asset` with the field names `get_asset_info` showed, in a plan step (the analysis
   turn only previews it); a fallback list takes font asset paths. The project-wide General Fallback Font Assets
   and the default font are fields of the TMP Settings asset (find it with `find_assets` type `TMP_Settings`).
4. Creating or re-baking a font asset is the user's job in the Font Asset Creator, or Assets > Create > TextMeshPro >
   Font Asset on a selected font (an empty, dynamic asset). The assistant has no font-asset tool. A script can call
   `TMP_FontAsset.CreateFontAsset`; the public overloads in ugui 2.0 are:
   - `CreateFontAsset(Font font)`
   - `CreateFontAsset(Font font, int samplingPointSize, int atlasPadding, GlyphRenderMode renderMode, int atlasWidth,
     int atlasHeight, AtlasPopulationMode atlasPopulationMode = AtlasPopulationMode.Dynamic, bool
     enableMultiAtlasSupport = true)`
   - `CreateFontAsset(string fontFilePath, int faceIndex, int samplingPointSize, int atlasPadding, GlyphRenderMode
     renderMode, int atlasWidth, int atlasHeight)`
   - `CreateFontAsset(string familyName, string styleName, int pointSize = 90)` (an installed OS font)

   These create the asset in memory; saving it needs `AssetDatabase` calls for the asset, its atlas and its
   material. Check signatures with `unity_api` (load the `docs` family) first. `TryAddCharacters(string)` adds
   glyphs to a dynamic asset at run time.
5. Before committing or building, clear dynamic data: the font asset's context menu **Clear Dynamic Data** empties
   the character and glyph tables and shrinks the atlas to zero while keeping font features (kerning, ligatures);
   the **Clear Dynamic Data on Build** option in Generation Settings does it on every build and when the Editor
   closes. From code: `ClearFontAssetData(setAtlasSizeToZero: true)`.

## Verify

- Enter Play mode (`set_play_mode`) on a screen with the new language, then `capture_screenshot`; `get_console` shows
  TMP's warning for each character missing from a font asset and all its fallbacks.
- After a build (`build_player`, in the `build` family), `largestFiles` shows whether the data files grew; the
  Editor log after a build lists assets by size, which the user can open.

## Pitfalls

- **Dynamic atlases grow in the Editor.** Every glyph shown in Play mode is saved into the asset, which bloats it and
  creates version-control noise. Clear it, or turn on Clear Dynamic Data on Build.
- **A static asset can't show new characters:** re-bake it or give it a dynamic fallback.
- **Fallback cost:** each fallback asset that supplies glyphs adds a draw call, and searching the list costs CPU.
- **Rich-text `<font="Name">`** finds font assets only in the TMP Settings font path (by default
  `Assets/TextMesh Pro/Resources/Fonts & Materials`); assets referenced directly by a component work from anywhere.
- **Dynamic OS fonts** differ per device and may be missing; test on each target platform.
- **Deleting the source font** breaks Dynamic assets (they keep a link to it); static assets don't need it.

## Docs

`unity_docs` (the `docs` family) reads these pages. TextMesh Pro is documented in the uGUI 2.0 package; the two
UI Toolkit links are the 6000.3 Manual pages (change `6000.3` to `6000.0` for 6000.0).

- [Font assets](https://docs.unity3d.com/Packages/com.unity.ugui@2.0/manual/TextMeshPro/FontAssets.html)
- [Font Asset Creator](https://docs.unity3d.com/Packages/com.unity.ugui@2.0/manual/TextMeshPro/FontAssetsCreator.html)
- [Font asset properties](https://docs.unity3d.com/Packages/com.unity.ugui@2.0/manual/TextMeshPro/FontAssetsProperties.html)
- [Dynamic font assets](https://docs.unity3d.com/Packages/com.unity.ugui@2.0/manual/TextMeshPro/FontAssetsDynamicFonts.html)
- [Fallback font assets](https://docs.unity3d.com/Packages/com.unity.ugui@2.0/manual/TextMeshPro/FontAssetsFallback.html)
- [TMP_FontAsset API](https://docs.unity3d.com/Packages/com.unity.ugui@2.0/api/TMPro.TMP_FontAsset.html)
- [UI Toolkit font assets](https://docs.unity.com/en-us/engine/6000.3/manual/uitoolkits/uielements/uie-work-with-text/uie-font-asset/uie-font-asset.md)
- [UI Toolkit fallback font](https://docs.unity.com/en-us/engine/6000.3/manual/uitoolkits/uielements/uie-work-with-text/uie-fallback-font.md)
