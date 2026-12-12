---
name: urp-post-processing
description: "URP post-processing: Volume profiles, overrides like Bloom, camera setup, effects not showing."
requires:
  unity: ">=6000.0"
packages:
  com.unity.render-pipelines.universal: ">=17.0.0"
tools: [rendering, settings]
---

# URP post-processing

## When this applies

URP is the active pipeline (`get_project_settings` `section:"graphics"`: `currentRenderPipeline` is a URP asset) and
the user wants effects such as bloom, tonemapping, vignette, color grading or depth of field. If the project is still
on the Built-in pipeline, use `birp-to-urp` first. URP has its own post-processing built on the Volume framework; the
old Post Processing Stack v2 package (`com.unity.postprocessing`) does not work with URP.

Decide where the effects live:

- **A Volume in the scene** (most cases): a Global Volume affects the camera everywhere; a local volume (Box, Sphere or
  mesh collider) only near its bounds. Higher `priority` wins where volumes overlap.
- **The project's Default Volume** (Project Settings > Graphics > URP > Default Volume Profile) or **a quality level's
  profile** (the URP asset > Volumes): they apply to every scene at the lowest priority, and URP evaluates them only
  when a scene loads or the quality level changes. Script changes to these profiles have no effect until the cache is
  refreshed, so effects a script animates belong in a scene volume.
- **Mobile:** Unity lists Bloom (High Quality Filtering off), Chromatic Aberration, Color Grading, Lens Distortion
  and Vignette as the mobile-friendly effects; prefer Gaussian depth of field on low-end devices.

## Steps

1. **Profile:** `edit_volume_profile` `action:"create"`, `path:"Assets/Settings/PostProcessing.asset"`.
2. **Overrides:** `action:"add_override"` with `type` set to a Volume Override class name: `Bloom`, `Tonemapping`,
   `Vignette`, `ColorAdjustments`, `DepthOfField`, `ChromaticAberration`, `FilmGrain`, `MotionBlur` and so on.
3. **Parameters:** `action:"set_parameters"` with `type` and `parameters`; it switches each parameter's override on.
   The `add_override` result lists the override's parameter names, and `get` with `type` shows their values; a value
   outside a parameter's range is refused with the range. Common ones:
   - `Bloom`: `intensity` (default 0, which means off), `threshold` (0.9), `scatter` (0.7), `tint`,
     `highQualityFiltering`. `filter` (Gaussian, Dual, Kawase) exists in URP 17.3 but not 17.0.
   - `Tonemapping`: `mode` (`None`, `Neutral`, `ACES`).
   - `Vignette`: `intensity`, `smoothness`, `color`, `rounded`.
   - `ColorAdjustments`: `postExposure`, `contrast`, `colorFilter`, `hueShift`, `saturation`.
4. **Volume in the scene:** `create_gameobject` (for example "Global Volume"), `add_component` `type:"Volume"`, then
   `update_component` with `type:"Volume"` and
   `fields:{"isGlobal":true,"sharedProfile":"Assets/Settings/PostProcessing.asset"}`. Use `sharedProfile`, not
   `profile`: the `profile` property makes a per-volume copy of the profile instead of using the asset.
5. **Camera:** `update_component` on the camera with `type:"UniversalAdditionalCameraData"`, `renderPostProcessing:
   true`. The camera's `volumeLayerMask` must include the volume GameObject's layer.
6. Save the scene (`save_scene`).

A local volume also needs a collider on its GameObject (Unity's example uses a Box Collider with Is Trigger on), and
`blendDistance` controls how far outside it the effect fades in.

## Verify

- `edit_volume_profile` `action:"get"` lists each override with the values you set and their override switches on.
- `get_components` on the volume and the camera: `isGlobal`, `sharedProfile`, `renderPostProcessing`, the layer mask.
- `capture_screenshot` of the Game view before and after; bloom needs something brighter than `threshold` to show.

## Why an effect doesn't show

Work through these in order:

1. **Camera:** Post Processing is off on the camera (`renderPostProcessing`), or its Volume Mask leaves out the
   volume's layer.
2. **Renderer:** the Universal Renderer asset's Post-processing section is disabled or has no data assigned. Read it
   with `get_asset_info` `include_fields:true` (load the `assets` family). A renderer made with `ScriptableObject.CreateInstance` has no
   post-processing data; `setup_urp` `create_assets` assigns the default one.
3. **Override values:** a parameter whose override switch is off keeps the default, and Bloom's default intensity is 0.
4. **Volume:** `weight` is 0, the GameObject or component is disabled, a local volume has no collider or the camera
   is outside it, or a higher-`priority` volume overrides it.
5. **HDR:** bright values above 1 (what bloom feeds on) need HDR on in the URP asset.
6. **Pipeline:** another quality level uses a different URP asset (`get_project_settings` `section:"quality"`).

## Limits

There is no dedicated tool for the URP asset's or Graphics settings' volume profiles: assigning one means editing the
asset's fields (`update_asset` on the URP asset after `get_asset_info` shows the field) or the Project Settings window.
Custom effects (a shader plus a renderer feature, or a Full Screen Pass Renderer Feature) are code the user reviews:
see `render-graph-review`.

## Docs

The Manual links are the 6000.3 pages; for 6000.0, change `6000.3` to `6000.0` in the URL (Troubleshooting volumes
is in the 6000.3 Manual only). `unity_docs` (the `docs` family) reads them.

- [Add post-processing in URP](https://docs.unity.com/en-us/engine/6000.3/manual/post-processing-and-full-screen-effects/urp/add-post-processing.md)
- [Understand volumes in URP](https://docs.unity.com/en-us/engine/6000.3/manual/post-processing-and-full-screen-effects/urp/volumes-landing-page/volumes.md)
- [Set up a volume in URP](https://docs.unity.com/en-us/engine/6000.3/manual/post-processing-and-full-screen-effects/urp/volumes-landing-page/set-up-a-volume.md)
- [Troubleshooting volumes](https://docs.unity.com/en-us/engine/6000.3/manual/post-processing-and-full-screen-effects/urp/volumes-landing-page/volumes-troubleshooting.md)
- [Post-processing Volume Overrides reference](https://docs.unity.com/en-us/engine/6000.3/manual/post-processing-and-full-screen-effects/urp/effect-list.md)
- [Bloom Volume Override reference](https://docs.unity.com/en-us/engine/6000.3/manual/post-processing-and-full-screen-effects/urp/effect-list/bloom.md)
- [Introduction to post-processing in URP](https://docs.unity.com/en-us/engine/6000.3/manual/post-processing-and-full-screen-effects/urp/integration-with-post-processing.md)
- [Volume API (Core 17.0)](https://docs.unity3d.com/Packages/com.unity.render-pipelines.core@17.0/api/UnityEngine.Rendering.Volume.html)
- [UniversalAdditionalCameraData API (URP 17.0)](https://docs.unity3d.com/Packages/com.unity.render-pipelines.universal@17.0/api/UnityEngine.Rendering.Universal.UniversalAdditionalCameraData.html)
