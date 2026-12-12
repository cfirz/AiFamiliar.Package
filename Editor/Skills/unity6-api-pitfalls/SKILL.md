---
name: unity6-api-pitfalls
description: Unity 6 renamed and deprecated APIs (FindObjectOfType, Rigidbody.velocity, per-group PlayerSettings, WWW) and code that must support several Unity versions.
requires:
  unity: ">=6000.0"
tools: [docs]
---

# Unity 6 API pitfalls

Code written from memory of older Unity versions compiles with warnings at best and fails at worst. Check every
Unity API you aren't sure of with `unity_api`: it reads the running Editor, so it is exact for this project's Unity
version, and it reports `[Obsolete]` members with their replacement.

Reading a result:

- `obsolete.error: false`: still compiles, with a warning. Don't write it in new code.
- `obsolete.error: true`: no longer compiles. Use the replacement.
- `obsolete.replacement` comes from the API Updater, which rewrites old calls in existing scripts on import. Code you
  write now must use the new name.
- No match: the member doesn't exist in this version. Read `suggestions` before you guess another name.

## Targeting several Unity versions

A replacement isn't always in every version a project supports: `EditorUtility.EntityIdToObject` and
`Selection.activeEntityId` are documented from 6000.3, while 6000.0 has only the `InstanceID` versions. Check the
oldest version the project supports before you switch.

- **Scripts Unity compiles** (in `Assets/` or a package) are compiled again by each Editor, so a version guard works:
  `#if UNITY_6000_3_OR_NEWER` ... `#else` ... `#endif`. Unity defines `UNITY_<major>_<minor>_OR_NEWER` for its own
  version and every earlier one.
- **A precompiled DLL** is built once, against one Unity version, so its `#if` guards are settled at that build. If it
  calls a member the user's Editor lacks, the runtime rejects the *whole method* the first time it compiles it, even
  when that line would never run. Look such members up by name with reflection, and fall back when the lookup fails.
- Deprecation warnings aren't errors yet, but Unity turns many of them into errors in a later version. Switch as soon
  as every version you support has the replacement.

## Renamed and deprecated APIs

A test checks every row against the Unity 6 Editor: "Instead of" is deprecated (or gone, where the notes say
"removed"), and "Use" exists and isn't deprecated, unless it says "(package)".

| Instead of | Use | Notes |
|---|---|---|
| `UnityEngine.Object.FindObjectOfType` | `UnityEngine.Object.FindAnyObjectByType` | Not `FindFirstObjectByType`: 6000.4 deprecates it. When the result must be the same object every time, keep one reference (a field set in `Awake`) instead of searching. |
| `UnityEngine.Object.FindObjectsOfType` | `UnityEngine.Object.FindObjectsByType` | Up to 6000.3 pass `FindObjectsSortMode.None`; 6000.4 deprecates the sort-mode overloads and adds a parameterless `FindObjectsByType<T>()`. |
| `UnityEngine.Rigidbody.velocity` | `UnityEngine.Rigidbody.linearVelocity` | |
| `UnityEngine.Rigidbody.drag` | `UnityEngine.Rigidbody.linearDamping` | |
| `UnityEngine.Rigidbody.angularDrag` | `UnityEngine.Rigidbody.angularDamping` | |
| `UnityEngine.Rigidbody.SetDensity` | `UnityEngine.Rigidbody.mass` | Deprecated in 6.1. It scaled the mass by collider volume; work out the mass you want and set it. |
| `UnityEngine.Rigidbody2D.velocity` | `UnityEngine.Rigidbody2D.linearVelocity` | Likewise `drag` and `angularDrag`. |
| `UnityEngine.Rigidbody2D.drag` | `UnityEngine.Rigidbody2D.linearDamping` | |
| `UnityEngine.Rigidbody2D.isKinematic` | `UnityEngine.Rigidbody2D.bodyType` | `RigidbodyType2D.Kinematic`. |
| `UnityEngine.Physics.autoSimulation` | `UnityEngine.Physics.simulationMode` | `SimulationMode.Script` replaces `false`. |
| `UnityEngine.Physics2D.autoSimulation` | `UnityEngine.Physics2D.simulationMode` | |
| `UnityEngine.PhysicMaterial` | `UnityEngine.PhysicsMaterial` | Renamed type; so is `PhysicMaterialCombine`. |
| `UnityEngine.Component.rigidbody` | `UnityEngine.Component.GetComponent` | The shortcut properties (`rigidbody`, `renderer`, `collider`...) are gone: `GetComponent<T>()`. |
| `UnityEditor.PlayerSettings.SetScriptingDefineSymbolsForGroup` | `UnityEditor.PlayerSettings.SetScriptingDefineSymbols` | Takes a `NamedBuildTarget`, such as `NamedBuildTarget.Standalone`. |
| `UnityEditor.PlayerSettings.GetScriptingDefineSymbolsForGroup` | `UnityEditor.PlayerSettings.GetScriptingDefineSymbols` | |
| `UnityEditor.PlayerSettings.SetScriptingBackend(BuildTargetGroup)` | `UnityEditor.PlayerSettings.SetScriptingBackend(NamedBuildTarget)` | Each `BuildTargetGroup` overload in `PlayerSettings` has a `NamedBuildTarget` one; convert with `NamedBuildTarget.FromBuildTargetGroup`. |
| `UnityEditor.PlayerSettings.SetApiCompatibilityLevel(BuildTargetGroup)` | `UnityEditor.PlayerSettings.SetApiCompatibilityLevel(NamedBuildTarget)` | |
| `UnityEditor.PlayerSettings.SetIl2CppCompilerConfiguration(BuildTargetGroup)` | `UnityEditor.PlayerSettings.SetIl2CppCompilerConfiguration(NamedBuildTarget)` | |
| `UnityEditor.PlayerSettings.SetApplicationIdentifier(BuildTargetGroup)` | `UnityEditor.PlayerSettings.SetApplicationIdentifier(NamedBuildTarget)` | |
| `UnityEditor.PlayerSettings.GetIconsForTargetGroup` | `UnityEditor.PlayerSettings.GetIcons` | |
| `UnityEditor.EditorUserBuildSettings.SwitchActiveBuildTarget(BuildTarget)` | `UnityEditor.EditorUserBuildSettings.SwitchActiveBuildTarget(NamedBuildTarget)` | Pass the named target (or group) as well. |
| `UnityEngine.Rendering.GraphicsSettings.renderPipelineAsset` | `UnityEngine.Rendering.GraphicsSettings.defaultRenderPipeline` | A quality level can override it (`QualitySettings.renderPipeline`); `currentRenderPipeline` reads the one in use. |
| `UnityEditor.ShaderUtil.GetPropertyCount` | `UnityEngine.Shader.GetPropertyCount` | Instance methods on the `Shader`, as are `GetPropertyName`, `GetPropertyType` and `GetPropertyDescription`. |
| `UnityEditor.ShaderUtil.GetPropertyName` | `UnityEngine.Shader.GetPropertyName` | |
| `UnityEditor.ShaderUtil.GetPropertyType` | `UnityEngine.Shader.GetPropertyType` | |
| `UnityEditor.TextureImporter.spritesheet` | `ISpriteEditorDataProvider` (package) | 2D Sprite package (`com.unity.2d.sprite`), through `SpriteDataProviderFactories`. |
| `UnityEditor.AI.NavMeshBuilder` | `NavMeshSurface` (package) | AI Navigation package (`com.unity.ai.navigation`). `UnityEngine.AI.NavMeshBuilder` builds at runtime from `NavMeshBuildSource` lists. |
| `UnityEngine.WWW` | `UnityEngine.Networking.UnityWebRequest` | |
| `UnityEngine.Networking.UnityWebRequest.isNetworkError` | `UnityEngine.Networking.UnityWebRequest.result` | Compare `result` with `UnityWebRequest.Result.ConnectionError`; `isHttpError` is `ProtocolError`. |
| `UnityEngine.Networking.UnityWebRequest.Send` | `UnityEngine.Networking.UnityWebRequest.SendWebRequest` | |
| `UnityEngine.Application.LoadLevel` | `UnityEngine.SceneManagement.SceneManager.LoadScene` | `LoadLevelAsync` is `LoadSceneAsync`. |
| `UnityEngine.Application.loadedLevel` | `UnityEngine.SceneManagement.SceneManager.GetActiveScene` | `GetActiveScene().buildIndex`; `.name` for `loadedLevelName`. |
| `UnityEditor.PrefabUtility.CreatePrefab` | `UnityEditor.PrefabUtility.SaveAsPrefabAsset` | `SaveAsPrefabAssetAndConnect` keeps the scene object linked. |
| `UnityEditor.PrefabUtility.GetPrefabParent` | `UnityEditor.PrefabUtility.GetCorrespondingObjectFromSource` | |
| `UnityEditor.PrefabUtility.GetPrefabType` | `UnityEditor.PrefabUtility.GetPrefabAssetType` | Plus `GetPrefabInstanceStatus` for instances. |
| `UnityEditor.Experimental.SceneManagement.PrefabStageUtility` | `UnityEditor.SceneManagement.PrefabStageUtility` | Removed from `Experimental`. |
| `UnityEngine.ParticleSystem.startColor` | `UnityEngine.ParticleSystem.MainModule.startColor` | Copy the module first: `var main = ps.main; main.startColor = ...`. Same for `startSize`, `loop` and the rest. |
| `UnityEngine.ParticleSystem.emissionRate` | `UnityEngine.ParticleSystem.EmissionModule.rateOverTime` | Through `ps.emission`. |
| `UnityEngine.Resolution.refreshRate` | `UnityEngine.Resolution.refreshRateRatio` | A `RefreshRate` ratio, not an int. |
| `UnityEngine.Texture2D.Resize` | `UnityEngine.Texture2D.Reinitialize` | It reallocates the texture; it never scaled pixels. |
| `UnityEditor.EditorApplication.playmodeStateChanged` | `UnityEditor.EditorApplication.playModeStateChanged` | Capital M; pausing is `pauseStateChanged`. |
| `UnityEditor.EditorApplication.hierarchyWindowChanged` | `UnityEditor.EditorApplication.hierarchyChanged` | `projectWindowChanged` is `projectChanged`. |
| `UnityEditor.SceneView.onSceneGUIDelegate` | `UnityEditor.SceneView.duringSceneGui` | |
| `UnityEditor.EditorUtility.InstanceIDToObject` | `UnityEditor.EditorUtility.EntityIdToObject` | Deprecated in 6000.3, where the replacement first appears: see *Targeting several Unity versions*. |
| `UnityEditor.Selection.activeInstanceID` | `UnityEditor.Selection.activeEntityId` | Same 6000.3 caveat. |
| `UnityEngine.UIElements.VisualElement.transform` | `UnityEngine.UIElements.IStyle.translate` | Deprecated in 6.2. Set `style.translate`, `style.rotate` and `style.scale`; read `resolvedStyle`. |
| `UnityEngine.UIElements.EventBase.PreventDefault` | `UnityEngine.UIElements.EventBase.StopPropagation` | UI Toolkit event handling was reorganized in Unity 6. |
| `UnityEditor.CustomEditorForRenderPipelineAttribute` | `UnityEditor.CustomEditor` | Add `SupportedOnRenderPipelineAttribute` to limit it to one pipeline. |
| `UnityEngine.LightingSettings.filteringGaussRadiusAO` | `UnityEngine.LightingSettings.filteringGaussianRadiusAO` | Now floats; likewise `Direct` and `Indirect`. |
| `UnityEngine.Accessibility.AccessibilityNode.selected` | `UnityEngine.Accessibility.AccessibilityNode.invoked` | Renamed in 6000.3; `invoked` doesn't exist earlier. |

## Changes that aren't renames

- **Legacy input.** `UnityEngine.Input` belongs to the old Input Manager. When Player Settings ▸ *Active Input
  Handling* is the Input System package only, calling it throws at runtime. Check the setting, and use
  `UnityEngine.InputSystem` in projects that use the package.
- **TextMesh Pro** ships inside the Unity UI package (`com.unity.ugui` 2.0) in Unity 6. Don't install a separate TextMesh Pro
  package; a project still needs *Window ▸ TextMeshPro ▸ Import TMP Essential Resources* once.
- **`[SerializeField]` is for fields only** from 6000.3; anywhere else it is a compile error. For an auto-property's
  backing field, write `[field: SerializeField]`.
- **URP render passes.** URP's Compatibility Mode was removed in 6000.3 (the `URP_COMPATIBILITY_MODE` define restores it
  only to convert a project, and not in 6000.4), so a `ScriptableRenderPass` needs the render graph path.
  `SetupRenderPasses` on a renderer feature is deprecated from 6.2: add passes in `AddRenderPasses`.
- **Baked lighting.** Unity 6 has no Enlighten *baked* global illumination (the Progressive Lightmapper replaces it), and
  the ambient probe and skybox reflection are no longer baked automatically: a scene needs *Generate Lighting*.
- **Precompiled assemblies.** 6000.3 changed some types underneath (`Scene.handle` is a `SceneHandle`; several GI
  `instanceID` fields became `EntityId`). Source code still compiles, but a DLL built against an older Unity can throw
  `MissingFieldException` until it is rebuilt.
