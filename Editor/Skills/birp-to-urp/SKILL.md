---
name: birp-to-urp
description: "Built-in to URP: install, create and assign the URP asset, convert materials, what stays manual."
requires:
  unity: ">=6000.0"
packages:
  com.unity.render-pipelines.universal: ">=17.0.0"
tools: [rendering, packages, settings, shaders]
---

# Built-in Render Pipeline to URP

## When this applies

The project renders with the Built-in Render Pipeline (`get_project_settings` with `section:"graphics"` shows
`defaultRenderPipeline` null, and no quality level sets `renderPipeline`) and the user wants the Universal Render Pipeline.
The switch is project-wide. Unity's own converter page warns that conversion changes are irreversible, so make sure
the project is committed to version control or backed up before the first write.

Survey first, and tell the user what is manual before you start:

- **Custom shaders.** `list_shaders` lists the project's shaders. Hand-written Built-in shaders don't work in URP and
  can't be converted automatically: each must be rewritten for URP or rebuilt in Shader Graph. Materials that use them
  render magenta once URP is active. This is usually the real cost of the migration.
- **Post Processing Stack v2.** If `list_packages` shows `com.unity.postprocessing`, note that URP is not compatible
  with it and Unity says to remove it before installing URP. Its effects are rebuilt as URP volumes (the
  `urp-post-processing` guide).
- **Camera scripts.** `OnRenderImage` is called only in the Built-in pipeline, and camera command buffers
  (`CameraEvent`) are a Built-in feature. `grep` for `OnRenderImage` and `AddCommandBuffer`; in URP that work becomes a
  Scriptable Renderer Feature (the `render-graph-review` guide).
- **2D projects.** `setup_urp` creates a Universal Renderer (the 3D renderer). A 2D project wants URP's 2D Renderer:
  Unity's Render Pipeline Converter has its own "Built-In Render Pipeline 2D to URP 2D" conversion, which the user runs
  from **Window > Rendering > Render Pipeline Converter**.

## Steps

1. **Remove PPv2** if it is installed: `remove_package` `com.unity.postprocessing`.
2. **Install URP:** `add_package` `com.unity.render-pipelines.universal`. Installs and removals run only in an approved
   plan step and reload scripts, so put them in their own step, before the steps that use `setup_urp`.
3. **Create the assets:** `setup_urp` with `action:"create_assets"` and a `folder` such as `Assets/Settings`. It writes
   `UniversalRP.asset` and `UniversalRP_Renderer.asset` (`name` changes the prefix) and gives the renderer the package's
   default post-processing data. Creating them activates nothing.
4. **Convert materials before activating:** `setup_urp` with `action:"convert_materials"` and `folders` (or `all:true`),
   first with `dry_run:true`. Each material gets one verdict: converted, already URP, or skipped with a reason. Convert
   before `assign`, because materials still on Built-in shaders turn magenta as soon as URP is active. The conversion is
   one Undo group.
5. **Activate:** `setup_urp` with `action:"assign"` and `asset` (the URP asset path). It sets the Graphics default and
   every quality level's render pipeline through `set_project_settings`, so it is undoable. Unity writes
   `ProjectSettings/` at the next **File > Save Project**; tell the user to save.
6. **Rebuild what didn't convert:** custom shaders (rewrite, or Shader Graph), post-processing (volumes), camera effects
   (renderer features). Re-bake baked lighting afterwards (`bake`, in the `bake` family) and compare the result.

### What `convert_materials` skips, and the alternatives

- **Materials inside a model file or another asset** can't be edited. After `assign`, reimporting the model lets URP's
  importer create URP materials.
- **Material variants:** convert the parent; overrides of Built-in properties don't carry over.
- **Shader Graphs, HDRP and custom shaders**, `Hidden/`, UI, Sprites, TextMeshPro, GUI and Skybox shaders (those last
  ones already work in URP), and Subtractive particles (URP has no equivalent).
- **Unity's Render Pipeline Converter** (the window above) also converts Unity's read-only built-in materials (such as
  Default-Diffuse), animation clips that animate material properties, and PPv2 volumes and profiles. The assistant
  can't run that window; the user can. Its "Rendering Settings" converter creates its own URP assets, so use either it
  or `create_assets`, not both.

## Verify

- `get_project_settings` `section:"graphics"`: `currentRenderPipeline` is the new asset; `section:"quality"`: every
  level's `renderPipeline` is it too (a level that names another asset overrides the default).
- Run `convert_materials` again as a dry run: nothing is left to convert, and every skip has a reason you reported.
- `get_material_info` on a few converted materials: the shader is `Universal Render Pipeline/Lit` (or Unlit, or
  Particles) and textures and colors carried over.
- `get_console` for shader errors, then `capture_screenshot` of the main scene and look for magenta surfaces.

## Pitfalls

- **Order matters:** `create_assets`, `convert_materials`, then `assign`. Assigning first turns the scene magenta.
- **Transparent and Fade** Standard materials map to URP's Alpha blend (with and without preserve-specular), not
  Premultiply, which expects premultiplied textures.
- **Light falloff** differs between the pipelines; Unity documents how to make URP's lights fade like the Built-in
  ones if the scene looks different.
- **Quality presets** don't carry over by themselves: each quality level uses the URP asset's settings (shadows, HDR,
  MSAA). Unity documents how to match Built-in's Low and High presets.
- **Scriptable render passes** in URP use the render graph API; on 6000.3 the old Compatibility Mode path is removed.

## Docs

The Manual links are the 6000.3 pages; for 6000.0, change `6000.3` to `6000.0` in the URL. `unity_docs` (the `docs` family) reads them.

- [Install URP into an existing project](https://docs.unity.com/en-us/engine/6000.3/manual/render-pipelines/universal-render-pipeline/introduction/installing-and-configuring-urp/creating-a-urp-project/install-urpinto-aproject.md)
- [Convert assets using the Render Pipeline Converter](https://docs.unity.com/en-us/engine/6000.3/manual/render-pipelines/universal-render-pipeline/introduction/installing-and-configuring-urp/upgrading-from-birp/rp-converter.md)
- [Upgrade custom shaders for URP compatibility](https://docs.unity.com/en-us/engine/6000.3/manual/render-pipelines/universal-render-pipeline/introduction/installing-and-configuring-urp/upgrading-from-birp/upgrade-shaders/birp-urp-custom-shader-upgrade-guide.md)
- [Change how lights fade to match the Built-In Render Pipeline](https://docs.unity.com/en-us/engine/6000.3/manual/render-pipelines/universal-render-pipeline/introduction/installing-and-configuring-urp/upgrading-from-birp/birp-light-falloff-in-urp.md)
- [Convert quality settings from the Built-In Render Pipeline to URP](https://docs.unity.com/en-us/engine/6000.3/manual/render-pipelines/universal-render-pipeline/introduction/installing-and-configuring-urp/upgrading-from-birp/quality-presets.md)
- [Introduction to post-processing in URP](https://docs.unity.com/en-us/engine/6000.3/manual/post-processing-and-full-screen-effects/urp/integration-with-post-processing.md)
