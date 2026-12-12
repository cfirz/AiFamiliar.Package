---
name: render-graph-review
description: "Review URP renderer features for render graph: Compatibility Mode (gone in 6000.3), mistakes."
requires:
  unity: ">=6000.0"
packages:
  com.unity.render-pipelines.universal: ">=17.0.0"
tools: [docs, assets]
---

# Render graph review

## When this applies

The project has URP Scriptable Renderer Features or Scriptable Render Passes (classes deriving from
`ScriptableRendererFeature` and `ScriptableRenderPass`), and the user is upgrading Unity, sees a pass that no longer
draws, gets obsolete warnings, or wants a review. This is a code review: the assistant reads and explains the user's
C# and proposes edits as file changes the user reviews. No tool converts a pass, and the frame itself is inspected in
Unity's windows, not by a tool.

Background that decides the verdict:

- URP 17 (Unity 6.0) introduced the render graph system. A pass written for it overrides `RecordRenderGraph`.
- Passes written for older URP override `Execute(ScriptableRenderContext, ref RenderingData)`, often with `Configure`,
  `OnCameraSetup`, `OnCameraCleanup`, `RTHandle` targets and `CommandBufferPool`. That path is **Compatibility Mode**
  (Project Settings > Graphics > Render Graph > "Compatibility Mode (Render Graph Disabled)"). Unity 6.0 turns it on
  automatically when it opens a project made with a URP version that had no render graph, and no longer develops it.
- **6000.3 removed Compatibility Mode.** `RenderGraphSettings.enableRenderCompatibilityMode` is read-only and returns
  false. The `URP_COMPATIBILITY_MODE` scripting define brings the code back only to convert a project, and Unity says it
  stops working in 6.4. So on 6000.3 a pass with only `Execute` must be rewritten.
- **6.2** deprecated `ScriptableRendererFeature.SetupRenderPasses`: enqueue passes in `AddRenderPasses`. It also made
  the `AfterRendering` injection point always run after the final blit to the back buffer; a pass that relied on
  rendering into the intermediate texture should use `AfterRenderingPostProcessing` (that works on every Unity 6).

## Steps

1. **Find the code:** `grep` for `ScriptableRendererFeature` and `ScriptableRenderPass` (and `ScriptableRenderer`
   subclasses), then `get_class_outline` and `read_file` each class.
2. **Find where features are used:** `find_assets` with type `UniversalRendererData` lists the renderer assets;
   `get_asset_info` `include_fields:true` on one shows its `m_RendererFeatures` list. (`grep` searches C# only, not
   asset files.)
3. **Check the mode:** on 6000.0 to 6000.2, `find_assets` with type `UniversalRenderPipelineGlobalSettings`, then
   `read_file` that asset's YAML and look for `m_EnableRenderCompatibilityMode`: `1` means Compatibility Mode is on.
   (The setting sits in a `[SerializeReference]` list, which `get_asset_info` shows only as a managed reference.)
   `get_project_settings` `section:"player"` (load the `settings` family) shows whether `URP_COMPATIBILITY_MODE` is
   among the scripting defines.
4. **Confirm the APIs in this Editor** with `unity_api` (for example `ScriptableRenderPass.Execute`,
   `ScriptableRendererFeature.SetupRenderPasses`, `RenderGraph.AddBlitPass`): it reports `[Obsolete]` status and the
   replacement for this exact Unity and URP version. Read usage with `unity_docs`.
5. **Review against the checklist below**, then write the findings as a list: file, line, problem, fix. Propose code
   changes as file edits in a plan step; after they apply, `recompile_scripts` and `get_console`.

## Checklist

Structure:

- Each pass overrides `RecordRenderGraph(RenderGraph, ContextContainer)`. One that overrides only `Execute` is
  Compatibility Mode code.
- `AddRenderPasses` only enqueues (`renderer.EnqueuePass`). URP calls it every frame for every camera: no
  allocation of materials, textures or passes there. Create them in `Create`, release them in `Dispose`.
- No `SetupRenderPasses` (deprecated from 6.2).
- Camera filtering (`renderingData.cameraData.cameraType`) is deliberate: without it the pass runs for every camera,
  the Scene view's included.

Inside `RecordRenderGraph`:

- Frame resources come from the frame data: `frameContext.Get<UniversalResourceData>()` (`activeColorTexture`,
  `cameraDepthTexture`, ...) and `UniversalCameraData`. Textures are `TextureHandle`s from `renderGraph.CreateTexture`
  or imported; the pass never allocates or releases render textures itself.
- Every texture a pass reads is declared with `builder.UseTexture`, and every target with `builder.SetRenderAttachment`.
  Render graph orders, merges and culls passes from these declarations, so they must match what the pass does.
- `PassData` holds only what the render function needs; `SetRenderFunc` gets a `static` lambda (no captured state,
  no allocation each frame).
- `builder.AllowPassCulling(false)` is only for debugging: in production it stops render graph from removing an
  unused pass.
- Prefer `AddRasterRenderPass`. `AddUnsafePass` gives `SetRenderTarget` and more `CommandBuffer` calls, but render
  graph can't merge or optimize it, and `SetRenderAttachment` can't be used with it.
- Don't blit the camera color to a temporary and back: write to a new texture and set `resourceData.cameraColor` to
  it, and use the blit helpers (`AddBlitPass`) where this URP version has them.
- If the pass needs the depth or opaque texture, request it with `ConfigureInput` and use URP's copies (Copy Color,
  Copy Depth) instead of copying again.

## Verify

The user checks the frame: **Window > Analysis > Render Graph Viewer** lists every pass with the resources it reads and
writes and which passes were merged; the Frame Debugger and the Rendering Debugger also show render graph data. A pass
missing from the viewer was culled (it writes nothing anyone reads) or never enqueued. `capture_screenshot` shows
whether the effect draws.

## Pitfalls

- Upgrading Unity can flip behavior without a compile error: Compatibility Mode was on for the project, then is gone
  in 6000.3, and an `Execute`-only pass silently stops drawing.
- Code that must run on 6000.0 and 6000.3 should use the render graph path only; guard any version-specific API with
  `#if UNITY_6000_3_OR_NEWER` (see the `unity6-api-pitfalls` guide).
- Unity's URP package samples (Package Manager > Universal RP > Samples > URP RenderGraph Samples) have complete
  render graph features to compare against.

## Docs

The Manual links are the 6000.3 pages; for 6000.0, change `6000.3` to `6000.0` in the URL (the 6.2 and 6.3 upgrade
guides exist only in the newer Manuals). `unity_docs` (the `docs` family) reads them.

- [Introduction to the render graph system in URP](https://docs.unity.com/en-us/engine/6000.3/manual/render-pipelines/universal-render-pipeline/customizing-urp/render-graph/introduction.md)
- [Write a render pass using the render graph system](https://docs.unity.com/en-us/engine/6000.3/manual/render-pipelines/universal-render-pipeline/customizing-urp/render-graph/write-render-pass.md)
- [Inject a render pass with a Scriptable Renderer Feature](https://docs.unity.com/en-us/engine/6000.3/manual/render-pipelines/universal-render-pipeline/customizing-urp/inject-a-render-pass/inject-a-pass-using-a-scriptable-renderer-feature.md)
- [Optimize a render graph](https://docs.unity.com/en-us/engine/6000.3/manual/render-pipelines/universal-render-pipeline/customizing-urp/render-graph/optimize.md)
- [Use the CommandBuffer interface in a render graph](https://docs.unity.com/en-us/engine/6000.3/manual/render-pipelines/universal-render-pipeline/customizing-urp/render-graph/unsafe-pass.md)
- [Analyze a render graph](https://docs.unity.com/en-us/engine/6000.3/manual/render-pipelines/universal-render-pipeline/customizing-urp/render-graph/view.md)
- [Upgrade to Unity 6.3 (Compatibility Mode removal)](https://docs.unity.com/en-us/engine/6000.3/manual/upgrade-guides/upgrade-guide-unity63.md)
- [Upgrade to Unity 6.2 (SetupRenderPasses, AfterRendering)](https://docs.unity.com/en-us/engine/6000.3/manual/upgrade-guides/upgrade-guide-unity62.md)
- [Compatibility Mode in URP (6000.0)](https://docs.unity.com/en-us/engine/6000.0/manual/render-pipelines/universal-render-pipeline/customizing-urp/compatibility-mode.md)
