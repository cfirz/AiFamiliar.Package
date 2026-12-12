---
name: asset-transformer-pixyz
description: "Asset Transformer Toolkit (ex Pixyz): CAD/large-model import, decimate, merge, LODs, rules."
requires:
  unity: ">=6000.0"
packages:
  com.unity.industry.toolkit: ">=4.0.0"
tools: [packages, assets, import]
---

# Asset Transformer Toolkit (formerly Pixyz)

## When this applies

The user has CAD or BIM data (STEP, IGES, JT, CATIA, NX, SolidWorks, Creo, Revit, IFC, Navisworks...), a point
cloud (E57, PTS, PLY...), or a mesh far too heavy for real time (millions of triangles, thousands of parts), and
wants it in Unity optimized: tessellated, decimated, merged, with UVs and LODs.

**The product.** *Asset Transformer Toolkit* (formerly Pixyz Plugin for Unity), package
`com.unity.industry.toolkit`. This guide was checked against **4.0.0** (Unity registry, November 2026; it supports
Unity 2022.3 and Unity 6, and its 4.0.0 changelog adds Unity 6.6 and 6.7). It installs two support packages,
`com.unity.pixyz.unity-sdk` and `com.unity.pixyz.sdk-plus`, which the docs say must not be used directly. The
older Pixyz Plugin 2.0 has its own docs; the standalone *Asset Transformer SDK* (Python and C# outside the Editor)
is a different product.

**Licensing (from Unity's docs and product page).** It is an entitled package of the **Unity Industry**
subscription, the only way to get it since 3 September 2024: a Unity Industry seat must be assigned to the user and
activated. It doesn't work with serial-based licenses; with floating licenses the license server must be up to date.
Without a seat, Package Manager doesn't show it. It is Editor-only (no runtime). It runs on Windows 10/11 x64
(Vulkan 1.3 runtime) and macOS 14+ on Apple silicon. Don't quote prices: the docs list none.

Decisions to make with the user:

- **Do you need it?** An FBX, OBJ or other model Unity imports natively, at a sane triangle count, needs only
  Unity's model importer (below) and an LOD Group. The toolkit earns its cost on CAD formats Unity can't read,
  very large assemblies, metadata/PMI, and automated decimation, merging, LODs and UVs.
- **Prefab or Scene import mode.** Prefab (default) is reusable; a file with over 10,000 meshes prompts to switch
  to Scene mode, which is faster but stores the assets inside the scene and erases it on reimport.
- **Toolbox (manual, lost on reimport) or Rule Engine (rules re-run on every reimport).** Prefer rules for
  data that will be re-exported from CAD.

## What AI Familiar can and can't do

- **Can:** check and install the package, find and inspect what the import produced, read the importer asset, read
  and change Unity's own model import settings, and measure the result.
- **Can't:** run the toolkit's import, Toolbox actions, Rule Sets or LOD generation; those are buttons and windows
  in the toolkit UI, so the user runs them. It also can't check the user's Industry entitlement.

## Steps

1. **Check (analysis turn).** `list_packages` with `name:"industry"` (also try `"pixyz"`); `search_packages`
   with `query:"com.unity.industry.toolkit"` shows what the registry offers to this account.
2. **Install (plan step).** `add_package` with `identifier:"com.unity.industry.toolkit"` (or the version
   `search_packages` returned), as the last call of its own plan step; Unity reloads scripts afterwards. If Package
   Manager refuses it, the account has no Industry seat: the user fixes that in the Unity Hub / Dashboard, not here.
3. **Import (the user).** In the Scene view's toolkit Toolbox overlay (bottom of the Scene view; if missing,
   right-click the Scene view tab > Overlay Menu > Asset Transformer Toolkit Toolbox): **Import Model** (CAD or
   mesh) or **Import Point Cloud**, then pick the file (it can stay outside the project; the importer keeps a link).
   A *CAD Importer* asset is created in the `3DModels` folder and shown in the Inspector:
   - **Model** tab: **Scale** (toolkit unit is mm, so 0.001 keeps the real size in meters), orientation (Left
     Handed, Z up), **Mesh Quality** preset (tessellation for CAD, decimation for meshes), **Repair Instances**
     (fewer unique meshes and draw calls), **Create Ch.0 UVs**, **Create Lightmaps UVs**, metadata, PMI, variants.
   - **Rule Engine** tab: a Rule Set to run after import. **LOD** tab: LOD rules. Then **Import**.
4. **Optimize (the user).** Toolbox actions on a selection (keep it under about 1,000 GameObjects): Decimate
   (quality preset or target ratio/triangle count), Remove Occluded (hidden interior triangles), Merge (all, by
   material, by hierarchy level, by name, by regions), Bake Materials, Retopologize / impostors, normals and hole
   repair. To make them repeatable, **Create > Asset Transformer > Rule Set** in the Project window, add filters and
   actions, **Run** to test, then attach it in the importer's Rule Engine tab. LODs: an **LOD Generator** component
   on the root (Decimation, ProxyMesh or Impostor strategies per level); the toolkit adds it after an import with LODs.
5. **Inspect the result (analysis turn).** `find_assets` with `type:"Prefab"` and `folders` set to the import
   folder; `get_asset_info` on the prefab lists the first 40 objects in it (`subAssetCount` gives the total if cut;
   GameObjects come first in a big prefab, then meshes and materials, stored inside the prefab by default);
   `get_asset_references` shows what uses it. `get_asset_info` on the CAD Importer asset returns its serialized
   fields (it is a ScriptableObject). If its `edit` value is `update_asset`, that tool can change them in a plan
   step, but only the importer's **Re-import** button applies them; read the field names first.
6. **Measure (after the plan, on the analysis turn).** Place the prefab in a scene in a plan step
   (`add_asset_to_scene` with `asset_path`). Then `get_components` on the placed instance shows the LOD Group, and
   `set_play_mode` `action:"play"` enters Play mode (or the user presses Play if Play-mode control is off). With
   domain reload on, the turn ends there, so call `get_performance_stats` (load the `diagnostics` family) on the
   next turn for triangles, vertices, draw calls and batches, then `set_play_mode` `action:"stop"`. In Edit mode it
   reports memory only. Take the "before" numbers the same way, before the import.

## Plain model import (no toolkit)

`get_import_settings` with `path` (one `.fbx`/`.obj`) returns the curated model keys `globalScale`,
`useFileScale`, `importAnimation`, `animationType`, `materialImportMode`, `meshCompression`, `isReadable`,
`importBlendShapes`, `generateSecondaryUV`. `set_import_settings` with `paths`, or `folder` plus
`filter:"t:Model"`, and `settings:{...}` changes them (a preview on the analysis turn; applies in a plan step,
reimports, Ctrl+Z can't revert it). Unity's importer doesn't decimate or merge; for that, the toolkit's Toolbox
and Rule Engine also work on FBX models imported by Unity. `run_project_audit` (`diagnostics` family) with `categories:["meshes"]` flags Read/Write
and meshes over 100,000 vertices in model files only: it doesn't scan the toolkit's prefabs.

## Pitfalls

- **Reimport discards Toolbox edits** (the prefab keeps its scene instances and overrides). Put repeatable steps
  in a Rule Set attached to the importer.
- **Create Ch.0 UVs overwrites existing UVs** of a mesh model.
- **Merge** drops Metadata components and the sharing of instanced meshes; merge per subassembly when the model is
  mostly instances.
- **Save Volatile Assets** (Project Settings > Asset Transformer) deletes assets the prefab no longer uses, even if
  something else references them. Use version control.
- A prefab over 4 GB throws: set **Save Assets in** to **In Folder**. Textures save as PNG by default.
- The render-pipeline page says Built-in and URP projects are supported only with deferred rendering; check it
  against the project before committing.
- Some formats need third-party software on the same machine (Alias, VRED, ReCap SDK), set in Preferences.

## Docs

`unity_docs` (load the `docs` family) reads these with `url`; they are the toolkit package docs pinned to 4.0. The
Engine Manual pages are 6000.3; for 6000.0, change `6000.3` to `6000.0`.

- [Toolkit manual](https://docs.unity3d.com/Packages/com.unity.industry.toolkit@4.0/manual/index.html)
- [Installation (licensing)](https://docs.unity3d.com/Packages/com.unity.industry.toolkit@4.0/manual/installation.html)
- [Compatibility](https://docs.unity3d.com/Packages/com.unity.industry.toolkit@4.0/manual/compatibility.html)
- [Supported formats](https://docs.unity3d.com/Packages/com.unity.industry.toolkit@4.0/manual/supported-formats.html)
- [Import models](https://docs.unity3d.com/Packages/com.unity.industry.toolkit@4.0/manual/import-models.html)
- [Import Model parameters](https://docs.unity3d.com/Packages/com.unity.industry.toolkit@4.0/manual/import-model-parameters.html)
- [Toolbox](https://docs.unity3d.com/Packages/com.unity.industry.toolkit@4.0/manual/use-the-toolbox.html)
- [Rule Engine](https://docs.unity3d.com/Packages/com.unity.industry.toolkit@4.0/manual/use-the-rule-engine.html)
- [LOD Generator](https://docs.unity3d.com/Packages/com.unity.industry.toolkit@4.0/manual/lod-generator.html)
- [Optimization guidelines](https://docs.unity3d.com/Packages/com.unity.industry.toolkit@4.0/manual/optimization-guidelines.html)
- [Asset management](https://docs.unity3d.com/Packages/com.unity.industry.toolkit@4.0/manual/assets-management.html)
- [Render pipelines](https://docs.unity3d.com/Packages/com.unity.industry.toolkit@4.0/manual/unity-render-pipelines.html)
- [Changelog (4.0)](https://docs.unity3d.com/Packages/com.unity.industry.toolkit@4.0/changelog/CHANGELOG.html)
- [Model tab (Unity importer)](https://docs.unity.com/en-us/engine/6000.3/manual/assets-and-media/asset-types/models/importing/fbximporter-model.md)
