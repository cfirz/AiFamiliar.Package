---
name: package-picks-by-genre-platform
description: "Unity-official packages to consider per genre and platform: questions to ask, ids, guides."
requires:
  unity: ">=6000.0"
tools: [packages, build, docs]
---

# Package picks by genre and platform

## When this applies

The user starts a project, asks "what packages do I need for a racing game / a mobile game / VR", or wants a second
opinion on the manifest. This is a menu, not an install list: ask, check what is there, then propose only what the
answers call for, one package per plan step. Unity-registry packages only; Asset Store and third-party packages are
out of scope. Ids were checked against the 6000.0 and 6000.3 Manual package lists (November 2026).

## Ask first

1. **Platforms** (mobile, Web, desktop, console, XR headset, phone AR)? `get_build_settings` shows the active and
   installed platforms; a missing platform module is installed through Unity Hub, not by a package.
2. **2D or 3D**, and which render pipeline? `list_packages` `name:"render-pipelines"`. URP suits every target here.
3. **Single-player or online**; if online, how many players and who hosts?
4. **Monetization** (free with ads, in-app purchases, premium)? **Languages** at launch?
5. **Team**: are designers scripting (Visual Scripting, Behavior graphs) or is it code-only?

## Check before proposing

- `list_packages` (direct and indirect) shows what is installed; `check_updates:true` adds newer versions.
- `search_packages` `query:"<id>"` gives the version Package Manager recommends for this Editor; install that, not
  the newest docs version. Some ids exist only on 6000.3 (marked below); `search_packages` says if it is missing.
- `add_package` previews on the analysis turn; the install is the last call of its own plan step and reloads scripts.
  `remove_package` drops a package nobody uses; it is deferred too, so it is the last call of its own step.
  `unity_docs` reads any page linked below.
- Feature sets (2D, Mobile, Gameplay and Storytelling, ECS on 6000.3) install a bundle from the Package Manager;
  the VR and AR feature sets are deprecated in both Editors, so install their packages one by one.

## By genre

**2D platformer**
- `com.unity.2d.animation`: bone and frame-by-frame characters (`sprite-slicing`).
- `com.unity.2d.tilemap.extras`: Rule Tiles and brushes (`rule-tiles`, `tile-palettes`).
- `com.unity.2d.psdimporter` or `com.unity.2d.aseprite`: layered art straight from the art tool.
- `com.unity.2d.spriteshape`: spline-shaped terrain.
- `com.unity.2d.pixel-perfect`: Built-in pipeline only; URP has its own Pixel Perfect Camera (`pixel-perfect-2d`).
- `com.unity.cinemachine`: follow camera with confiner; `com.unity.inputsystem`: gamepad and rebinding.
- Atlases: built in (`sprite-atlases`).

**Top-down or 3D action**
- `com.unity.inputsystem`, `com.unity.cinemachine` (3.x).
- `com.unity.ai.navigation`: NavMeshSurface for enemies (`ai-navigation`).
- `com.unity.behavior`: behavior graphs for enemy AI.
- `com.unity.animation.rigging`: aim and look-at constraints.
- `com.unity.probuilder`: greybox levels; `com.unity.terrain-tools` for outdoor maps.
- Collisions and triggers are built in (`physics-collision-diagnostics`).

**Racing**
- `com.unity.splines`: track layout, racing lines, AI paths.
- `com.unity.cinemachine`: chase and replay cameras; `com.unity.inputsystem`: wheels and gamepads.
- No official vehicle package is in the Manual's list; WheelCollider is built in.
- `com.unity.recorder`: replays and trailers in the Editor.

**Strategy or simulation**
- `com.unity.ai.navigation` (`ai-navigation`) and `com.unity.behavior`.
- Thousands of units: `com.unity.entities` with `com.unity.entities.graphics`, `com.unity.burst` and
  `com.unity.collections`; ECS is a different architecture, so decide early.
- `com.unity.localization` (`localization`): text-heavy UI. UI framework: `ui-framework-detection`.

**Narrative**
- `com.unity.timeline` and `com.unity.cinemachine`: cutscenes.
- `com.unity.localization` (`localization`), with CJK fonts (`tmp-fonts-cjk`).
- `com.unity.visualscripting`: writers who don't code. Dialogue systems are third-party, so out of scope here.
- `com.unity.addressables`: load chapters and voice on demand.

**Multiplayer**
- `com.unity.services.multiplayer`: sessions, Relay, matchmaking (`multiplayer-services`, `ugs-live-ops`).
- `com.unity.netcode.gameobjects` (GameObjects) or `com.unity.netcode` (Netcode for Entities); `com.unity.transport`.
- `com.unity.multiplayer.playmode`: extra Editor instances on one machine; `com.unity.multiplayer.tools`: workflow tools.
- `com.unity.services.vivox`: voice and text chat (`vivox-voice`).
- `com.unity.dedicated-server`: Dedicated Server build workflow. `com.unity.multiplayer.center` (core) recommends a stack.

**VR, AR, XR**
- `com.unity.xr.management` and `com.unity.xr.openxr`: the runtime layer.
- `com.unity.xr.interaction.toolkit`: grab, teleport, UI; `com.unity.xr.hands`: hand tracking.
- Meta Quest: `com.unity.xr.meta-openxr` (or `com.unity.xr.oculus`); Android XR: `com.unity.xr.androidxr-openxr`
  (6000.3); Apple Vision Pro: `com.unity.xr.visionos`.
- Phone AR: `com.unity.xr.arfoundation` with `com.unity.xr.arcore` (Android) and `com.unity.xr.arkit` (iOS).

**Mobile casual**
- `com.unity.services.levelplay` (`levelplay-ads`); `com.unity.purchasing` (`unity-iap`). Not `com.unity.ads`
  (Advertisement Legacy): the Manual says direct Unity Ads SDK integration is no longer supported for monetization
  as of 31 January 2026. It still installs, but don't build on it; use LevelPlay.
- `com.unity.mobile.notifications`: retention; `ugs-live-ops` for Remote Config, Cloud Save, Analytics.
- `com.unity.addressables` with `com.unity.addressables.android`: Play Asset Delivery under store size limits.

## By platform

**Mobile**
- Adaptive Performance (thermal and performance scaling): `com.unity.adaptiveperformance` 5.1 on 6000.0; a core
  package (6.0) on 6000.3, whose docs say it now contains only samples and Visual Scripting nodes.
- `com.unity.mobile.android-logcat`: device logs in the Editor; `com.unity.device-simulator.devices`: more devices.
- Assets: `audio-optimization`, `sprite-atlases`, `tmp-fonts-cjk`.

**Web (WebGL)**
- URP, compressed textures and a small manifest matter most (`webgl-build-size`).
- `com.unity.web.stripping-tool` (6000.3): reduces the code size of Web builds.
- `com.unity.addressables`: download content after the first load.

**Desktop and console**
- HDRP (`com.unity.render-pipelines.high-definition`, core) for high-end visuals; otherwise URP (`birp-to-urp`).
- `com.unity.steamworks-api`: Steam achievements and friends; `com.unity.microsoft.gdk`: Xbox and Microsoft Store
  (approved developers, needs Microsoft's own tools). Other consoles need the vendors' private packages.
- `com.unity.platformtoolkit` (6000.3): platform-agnostic system APIs with per-platform implementations.
- Profiling: `com.unity.memoryprofiler`, `com.unity.performance.profile-analyzer`, `com.unity.project-auditor`
  (6000.3).

**XR**: see VR, AR, XR above; CAD or huge models: `asset-transformer-pixyz` (needs a Unity Industry seat).

## Every project

- `com.unity.inputsystem`: the replacement for the classic `UnityEngine.Input`; prefer it for new code.
- Audio mixing is built in (`audio-mixer-routing`); post-processing is in URP (`urp-post-processing`).
- Don't install everything up front: each package adds compile time and import time, and some add build size.

## Pitfalls

- The Manual lists `com.unity.netcode.gameobjects` 2.x as "pre-release" in both 6000.0 and 6000.3; trust
  `search_packages` for the version to install.
- `com.unity.2d.pixel-perfect` and URP's own Pixel Perfect Camera conflict; pick by pipeline.
- Several packages ship different majors per Editor (2D Animation 10 on 6000.0, 13 on 6000.3): don't copy a
  version from another project, and pin docs to the installed version.
- XR provider packages need XR Plug-in Management set up per platform (Project Settings > XR Plug-in Management),
  which the user does.

## Docs

`unity_docs` (the `docs` family) reads these with `url`. For 6000.0, change `6000.3` to `6000.0`.

- [Released packages (6000.3)](https://docs.unity.com/en-us/engine/6000.3/manual/packages-list/packages-all/pack-safe.md)
- [Feature sets (6000.3)](https://docs.unity.com/en-us/engine/6000.3/manual/packages-list/feature-sets.md)
- [2D feature set](https://docs.unity.com/en-us/engine/6000.3/manual/packages-list/feature-sets/2dfeature.md)
- [Mobile feature set](https://docs.unity.com/en-us/engine/6000.3/manual/packages-list/feature-sets/mobile-feature.md)
- [Gameplay and Storytelling feature set](https://docs.unity.com/en-us/engine/6000.3/manual/packages-list/feature-sets/gameplay-storytelling-feature.md)
- [VR feature set (deprecated)](https://docs.unity.com/en-us/engine/6000.3/manual/packages-list/feature-sets/vrfeature.md)
- [Netcode for GameObjects in the package list](https://docs.unity.com/en-us/engine/6000.3/manual/packages-list/packages-all/pack-preview/com-unity-netcode-gameobjects.md)
- [Unity Ads legacy package note](https://docs.unity.com/en-us/engine/6000.3/manual/packages-list/packages-all/pack-safe/com-unity-ads.md)
- [Web Stripping Tool (6000.3 only)](https://docs.unity.com/en-us/engine/6000.3/manual/packages-list/packages-all/pack-safe/com-unity-web-stripping-tool.md)
- [Platform Toolkit (6000.3 only)](https://docs.unity.com/en-us/engine/6000.3/manual/packages-list/packages-all/pack-safe/com-unity-platformtoolkit.md)
