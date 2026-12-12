---
name: shader-graph-custom-nodes
description: "Shader Graph Custom Function nodes: the HLSL file (suffixes, guard, textures) and the node."
requires:
  unity: ">=6000.0"
packages:
  com.unity.shadergraph: ">=17.0.0"
tools: [shaders, docs]
---

# Shader Graph Custom Function nodes

## When this applies

The user wants HLSL inside a Shader Graph: math the node library lacks, a loop, a lighting call into URP's shader
library, or a function shared by several graphs. A Custom Function node runs either a short body typed into the node
(**String** mode) or a function from an `.hlsl` file in the project (**File** mode).

What the assistant does and doesn't do here:

- It writes the `.hlsl` file as a file change in a plan step, which the user reviews and accepts. It is not a tool call.
- It does not edit `.shadergraph` files. The user adds and wires the node in the Shader Graph window; give them the
  exact port names, types and settings to enter.

Decide:

- **File or String.** Prefer File for anything over a few lines or reused: it is versioned, diffable and shareable.
  String mode generates the function signature from the ports; write only the body, and use `$precision` instead of
  `float` or `half` so the node's precision applies.
- **Precision.** File-mode functions carry a suffix: `_float` for full precision, `_half` to save resources on some
  platforms. Provide the variant(s) the graph uses; the node's Name field omits the suffix.
- **Reuse.** One node is one instance. To reuse it, put it in a Sub Graph (right-click the node > Convert to Sub Graph);
  the Sub Graph then appears in the Create Node menu.

## Steps

1. Find the graph: `list_files` (or `find_assets`, in the `assets` family) for `*.shadergraph`; `list_shaders` shows the shader it imports as.
2. Write the file (any folder under `Assets/`, extension `.hlsl`). Keep these rules:
   - wrap it in `#ifndef` / `#define` / `#endif` with an identifier unique to this file, or a graph that includes it
     twice fails to compile;
   - the parameters follow the node's ports: inputs first, then `out` parameters for the outputs;
   - texture ports arrive as `UnityTexture2D` (also `UnityTexture2DArray`, `UnityTexture3D`, `UnityTextureCube`) and a
     sampler port as `UnitySamplerState`. Sample with Unity's macros; the struct also has `.samplerstate` and
     `.texelSize`, and the raw texture is `.tex`.

   ```hlsl
   #ifndef MYPROJECT_RIM_INCLUDED
   #define MYPROJECT_RIM_INCLUDED

   void Rim_float(float3 Normal, float3 ViewDir, float Power, UnityTexture2D Ramp, float2 UV, out float3 Out)
   {
       float rim = pow(1.0 - saturate(dot(normalize(Normal), normalize(ViewDir))), Power);
       Out = rim * SAMPLE_TEXTURE2D(Ramp.tex, Ramp.samplerstate, UV).rgb;
   }

   #endif // MYPROJECT_RIM_INCLUDED
   ```

3. Tell the user how to wire it: in the graph, Create Node > Utility > **Custom Function**; in the Graph Inspector >
   Node Settings set **Type** to File, **Source** to the `.hlsl` file and **Name** to `Rim` (no suffix); add the inputs
   `Normal` (Vector 3), `ViewDir` (Vector 3), `Power` (Float), `Ramp` (Texture 2D), `UV` (Vector 2) and the output
   `Out` (Vector 3), in that order. Then save the graph.
4. **Calling URP's library** (for example `GetMainLight`): the node previews in the graph window can't see the render
   pipeline's library and show errors even though the shader works. Guard the call:

   ```hlsl
   #ifdef SHADERGRAPH_PREVIEW
       half3 color = half3(1, 1, 1);   // a stand-in for the previews
   #else
     #if defined(UNIVERSAL_PIPELINE_CORE_INCLUDED)
       half3 color = GetMainLight().color;
     #else
       half3 color = half3(1, 1, 1);
     #endif
   #endif
   ```

   The Built-in library's guard is `BUILTIN_PIPELINE_CORE_INCLUDED`, HDRP's `UNITY_HEADER_HD_INCLUDED`. Library functions
   change between Unity versions; check them again after an upgrade.

## Verify

- `get_shader_info` on the graph's shader: its compile messages show whether the function compiled.
- `get_console` for import errors after saving the graph.
- `create_material` with the graph's shader (or `modify_material`), then `capture_screenshot` to see the result.

## Pitfalls

- A missing suffix, or a Name that doesn't match, is a compile error: the Name field is the function name without
  `_float` or `_half`.
- Ports and parameters must agree in order and type; a renamed port needs the parameter renamed too.
- A variable declared outside the function (`float4x4 _MyMatrix;`) is a global uniform: it is set only with
  `Shader.SetGlobal...`, never per material, because it isn't in the material's constant buffer or properties.
- Nodes made with Shader Graph before 10.3 use "Bare" texture types; Shader Graph flags them with a warning. Upgrade
  them by switching the ports off Bare and changing `Texture2D` parameters to `UnityTexture2D`.
- The `.hlsl` file can `#include` others by project path (`#include "Assets/Shaders/Common.hlsl"`); each needs its own
  include guard.

## Docs

`unity_docs` (the `docs` family) reads these (Shader Graph 17.0 ships with 6000.0, 17.3 with 6000.3):

- [Custom Function Node](https://docs.unity3d.com/Packages/com.unity.shadergraph@17.0/manual/Custom-Function-Node.html)
- [Custom Function Node (17.3)](https://docs.unity3d.com/Packages/com.unity.shadergraph@17.3/manual/Custom-Function-Node.html)
- [Sub Graph](https://docs.unity3d.com/Packages/com.unity.shadergraph@17.0/manual/Sub-graph.html)
- [Custom Port Menu](https://docs.unity3d.com/Packages/com.unity.shadergraph@17.0/manual/Custom-Port-Menu.html)
