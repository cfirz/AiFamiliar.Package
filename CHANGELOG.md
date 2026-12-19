# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.53.0] - 2026-12-19

### Added
- **ProBuilder Modeling**: with the ProBuilder package installed, `get_probuilder_mesh` reads a ProBuilder mesh (counts, materials, faces grouped by world direction) and `edit_probuilder_mesh` creates shapes, extrudes, bevels, subdivides, deletes, moves and flips faces, sets face materials, centres the pivot, combines objects, converts an ordinary mesh object (the mesh asset is untouched) and exports a mesh asset. Faces are picked by index, direction or all; edits are previewed with their resulting counts, are one Undo step each (export isn't undoable) and stay under 65,000 vertices; converting is limited to meshes of up to 21,000 triangles (larger than 1,000 keep triangle faces) bevel to 768 edges on meshes of up to 25,000 vertices, and subdivide and extrude are estimated before they run, so no call stalls the Editor. Boolean operations aren't offered (not in ProBuilder's public API). Under Tool Loading: All the group fits within the 128-tool limit (groups that can't run, then the play-test and running-build groups, are left out of a plan step first); On Demand loads it when needed.
- **Memory Breakdown And Snapshots**: `get_memory_breakdown` (read-only, no opt-in needed) reports the Editor's memory totals and the objects already in memory by kind (textures, meshes, audio clips, materials, animation clips, shaders, fonts, ScriptableObjects) with count and size, and the largest ones (5 to 50) with their asset paths. It loads, unloads and collects nothing, leaves hidden and not-saved objects (mostly the Editor's own) out unless asked while reporting how much they hold, and says that Editor numbers differ from a player's. `take_memory_snapshot` writes a Memory Profiler snapshot (`.snap`) of the Editor to `MemoryCaptures/` in the project folder; its preview shows the file name, the free disk space and a rough size estimate, and the real call (after approval) waits for Unity to finish, never overwrites a file, refuses low disk space, deletes a file Unity reports as failed, and when repeated within a minute without a new name reports the snapshot it just took instead of writing a second one. Opening a snapshot needs the Memory Profiler package.
- **Profile A Few Seconds Of Frames**: `profiler_capture` (read-only, no opt-in needed) records 10 to 300 Profiler frames of the running game or of the Editor and reports frame-time percentiles, GC allocations per frame, the top markers of a thread by self or total time (with calls and GC bytes) and the three worst frames with their own top markers. It puts back the recording settings it changed (a change you make during the capture is kept), never clears frames (though a full Profiler history may push its oldest frames out), only reports deep profiling, and never enters Play mode. If the Editor isn't focused and too few frames arrive, it says so and analyzes what came.
- **Terrain**: the assistant can read and build terrains. `get_terrain` describes a terrain (data asset, size, resolutions, layers, neighbours and settings), samples the height, steepness and normal at up to 16 points, and summarizes a region's heights (minimum, maximum, mean and a small grid) without ever returning the whole heightmap. `edit_terrain` creates a terrain or a grid of up to 16 linked tiles, resizes it (heights are resampled, not lost), changes its settings and neighbours, and edits heights in world units with brushes: set, raise, smooth, flatten, seeded noise that repeats exactly and joins across tiles, an explicit grid of heights, or a RAW (8- or 16-bit) or texture heightmap; it can also export a 16-bit RAW heightmap. Every change can be previewed first; one Ctrl+Z reverts a call's heights, sizes and settings and removes the terrains it created, while new terrain data assets and exported files stay on disk. Heightmaps up to 4097 × 4097 are supported, and large edits run in the background with progress and Cancel.
- **Paint And Dress Terrain**: `paint_terrain` adds and removes texture layers (an existing Terrain Layer asset, or a new one from a diffuse texture, optional normal map and tiling) and paints or fills them with a brush or a rectangle, keeping every point's weights summing to 1 (removing a layer gives its weight to the others); adds tree prototypes (prefabs Unity can draw as terrain trees; others are refused up front) and scatters trees by seed, count or density, with slope, height and painted-layer filters, scale and rotation ranges and a minimum spacing, the same seed giving the same result and, when scattering by density, neighbouring tiles joining without a seam, or places trees at given points and clears them by prototype or area; adds grass textures and detail meshes and paints, scatters or clears them; and cuts or fills holes. Every call is validated as a whole before anything changes, can be previewed, and is undone with one Ctrl+Z (a newly created Terrain Layer file stays on disk). A call places at most 20,000 trees, and large calls run in the background with progress and Cancel. `get_terrain` now also lists tree and detail prototypes with tree counts, reports the layer weights, detail values and holes at sample points, each layer's coverage, and a page of tree instances. A new built-in guide, `terrain-authoring`, walks through dressing a terrain.
- **List Tests**: `run_tests` with `action: "list"` lists the project's EditMode or PlayMode tests by full name, with their categories, without running them, a page at a time and optionally filtered.
- **Scene And Mesh Statistics**: `get_scene_info` now gives each loaded scene's object, mesh, vertex, triangle, light and collider counts, and `get_asset_info` gives a mesh's vertex, triangle and submesh counts, bounds and whether Read/Write is on (totals for a model file).
- **Find Objects By Material Or Shader**: `find_gameobjects` takes `material` and `shader` to find objects whose renderers use a given material or shader.
- **Edit A Sprite Atlas**: the assistant can add and remove sources on an existing Sprite Atlas and change its packing, texture and size settings (`edit_sprite_atlas`, in the 2D tools). The result lists what the atlas packed before and after and the previous settings, since Ctrl+Z can't undo it.
- **Compare And Copy Prefab Variants**: ask about a prefab variant asset and the assistant lists how it differs from its base prefab (`get_prefab_overrides` now accepts a variant's asset path). It can also copy one variant's changed values onto another variant of the same base (`prefab_overrides` action `transfer`), keeping the target's own name and position and listing the values it replaced.
- **Import A File From Outside The Project**: `manage_assets` can copy an image, sound, video, 3D model, font or data file from elsewhere on your computer into Assets/ and import it (`import_file`). The preview shows the source path, its size and the destination; scripts, libraries, packages and programs are refused, files over 200 MB too, and the original is never changed. Network paths, linked folders, system and settings folders and files named like keys or secrets are never read. On by default; turn off **Import External Files** in Settings ▸ Execution ▸ Scene / Editor Tools.
- **Point The Scene View**: the assistant can move the Scene View camera (`set_scene_view`): pivot, rotation, size, perspective or orthographic, 2D mode, framing an object, or a named side (top, bottom, front, back, left, right). It returns the view's state afterwards, only reports when given nothing, and refuses rather than opening a window when no Scene View is open. Like selecting, it changes the Editor's view only, so it runs while the assistant is still investigating.
- **Select Several Objects**: `select_gameobject` takes `targets`, a list of hierarchy paths or instance ids, to select several objects at once; an empty list clears the selection, and `additive` adds to the current one. The single `path` / `instance_id` form still works (a blank `path` or an `instance_id` of 0 counts as not given, and the flags also accept "true"/"false" strings), and a target that can't be found leaves the selection unchanged.
- **See An Asset**: `capture_asset_preview` returns an image of one asset, attached like a screenshot. Prefabs and models are rendered alone in an isolated preview scene from a chosen angle (nothing is added to your scenes; as with Unity's own prefab thumbnails, the prefab's edit-mode `[ExecuteAlways]` scripts run while it is instantiated, and the result says so if the open scenes changed); other assets, prefabs with only particle, trail or line renderers, and a render that comes back blank use Unity's asset preview, or the asset's icon when there is none. Size 64 to 512 pixels; read-only.
- **Ask What A Ray Or Shape Would Hit**: the assistant can run physics queries against the colliders of the open scene (`physics_query`, read-only, no opt-in needed): a raycast, sphere cast, box cast or capsule cast, or an overlap sphere or box test, in 3D or (with `dimension: "2d"`) 2D. Filter by layer name or bitmask and by trigger handling; ask for the nearest hit or every hit sorted by distance; `from` takes a GameObject as the default origin, forward direction and rotation. Each hit gives the object's hierarchy path, collider type, trigger flag, layer, point, normal, distance and Rigidbody. It works in Edit mode (new and moved colliders are found without entering Play mode), queries an open prefab stage's own physics scene and says which scene it used.
- **Undo And Redo**: the assistant can undo and redo (`undo_redo`, 1 to 20 steps), report the Undo history it knows, and take back the Undo group of its own last approved step ("undo last"), which changes nothing when anything newer is on top. Unity's Undo stack is shared with your edits, so the preview says the newest entries may be yours; an undo runs only after you approve it, once per plan step, and is refused in Play mode, while compiling or while importing.
- **Particle Systems**: the assistant can read a particle system (`get_particle_system`: which modules are on, its playback state and particle count, or any one of its 24 modules in full, curves, gradients and bursts included), create one with the render pipeline's default particle material (the built-in one on the built-in pipeline; when a pipeline has none, the system is left without a material and the assistant is told to assign one), switch modules on or off and set their values (`edit_particle_system`, previewed first and undone with Ctrl+Z; a value read can be sent back unchanged, and replacing a curve with a number says what was there), and play, pause, stop, restart, clear or simulate it to a given time, or capture an image of it from a copy rendered on its own (`preview_particle_system`, Edit mode only; playback changes nothing that is saved, a simulated system is left paused, and very long or very large simulations are refused with a shorter time to try).
- **Create uGUI Elements**: `create_ui_element` builds a Canvas, panel, text, image, raw image, button, toggle, slider, scrollbar, dropdown, input field, scroll view or layout group in one call, with its label, sprite, dropdown options, anchor preset, size and position. A missing Canvas is created with a CanvasScaler and GraphicRaycaster, plus an EventSystem whose input module matches Active Input Handling when none is loaded. TextMesh Pro is used when its essential resources are imported (never opening its importer window), otherwise legacy Text with a note. Previewable, one Undo step, Edit mode only.
- **Input Actions Assets**: with the Input System package installed, the assistant can list your `.inputactions` assets and read one in full (`get_input_actions`: maps, actions with their type, expected control type, interactions and processors, each action's bindings and composites with their parts, control schemes, and whether the asset generates a C# class), and create one or edit it (`edit_input_actions`): add, remove and rename maps and actions, add bindings and composites (1D axis, 2D and 3D vectors, one or two modifiers), remove bindings, and add or remove control schemes. Control paths, layouts, interactions, processors, composite parts and scheme groups are checked first, and the result must load in the Input System before anything is written. Existing ids and settings the assistant doesn't know about are kept, so references that use an action's id (such as `InputActionReference` fields) keep working, and an unchanged file is not rewritten; the assistant tells you when a rename affects code or components that use the name. Adding a binding or composite the action already has is skipped, so a retried step makes no copy. Ctrl+Z can't undo it; the result lists the names that were there before. Editing an asset that generates a C# class recompiles your scripts, so that edit runs after its plan step is saved. Edit mode only.
- **Read Editor And Player Preferences**: `get_prefs` reads named EditorPrefs or PlayerPrefs keys (read-only; nothing can write or delete them). AI Familiar's own keys, including your API-key backup, are always refused without saying whether they exist, and values whose key name or content looks like a secret are always hidden.
- **Scene Environment**: `get_scene_environment` reads the active scene's skybox, sun, ambient mode, colours and intensity, fog, default reflection, halo, flare and subtractive shadow colour, and `set_scene_environment` changes any of them under the same names. Only the settings given change (0 counts as a value), every value is checked before anything is written, the change can be previewed and is undone with one Ctrl+Z, and a call that changes nothing leaves the scene unmodified. Settings that won't show are named, and a change to the skybox ambient or the default reflection says it appears after the next lighting bake (nothing starts one). Active scene only, Edit mode only.
- **LOD Groups**: `edit_lod_group` sets a LOD group's levels from renderers on the object or below it, with screen heights that must decrease and an optional fade width, and its fade mode; it adds the LOD Group when missing and recalculates its bounds. Previewable, one Undo step, Edit mode only.
- **Light, Probe And Camera Presets**: `create_gameobject` takes `preset` (`directional_light`, `point_light`, `spot_light`, `area_light`, `reflection_probe`, `light_probe_group`, `camera`) to create the object with that component and sensible defaults; `components` can still set its fields. A camera gets an Audio Listener and the MainCamera tag only when the loaded scenes have none.
- **Assembly Definitions**: `get_assembly_definitions` lists the `.asmdef` and `.asmref` files under Assets/ and in embedded packages (registry packages on request) with their references by name, platforms, define constraints and non-default settings, reads one in full with the scripts it owns, and tells you which assembly a script compiles into and why. `edit_assembly_definition` creates an assembly definition or reference, adds or removes references (keeping the file's GUID or name style), sets platforms, and changes the root namespace, flags, precompiled references, define constraints and version defines, keeping everything else in a file Unity wrote as it was (a hand-formatted file is rewritten in Unity's layout, and the result says so). A list given to a setting replaces the whole list, with a warning naming what it drops. The preview lists the scripts that would move to another assembly and warns about Editor folders and Editor-only references; reference cycles, duplicate names, a second definition in a folder, package files and AI Familiar's own definitions and scripts are refused. Every edit recompiles your scripts, so it runs after its plan step is saved and takes a step of its own; it can't be undone with Ctrl+Z (the result lists the old values).
- **Shader Graph And VFX Graph**: `list_shaders` with `graphs: true` lists your Shader Graph, sub graph and VFX Graph files, and `get_shader_info` on a graph's path reports what it compiles into: a Shader Graph's shader, or a VFX Graph's exposed properties and events. The new `edit_shader_graph` opens a graph in its window (after your approval) and creates a blank URP Lit, URP Unlit or sub graph from a template AI Familiar ships (never overwriting a file; not undoable with Ctrl+Z). Unity has no public way to edit nodes and connections or to create a VFX Graph, so neither is possible; the `shader-graph-custom-nodes` guide covers the Custom Function node hand-off.

### Fixed
- **The Plugin Loads Without The Unity Test Framework**: installing from the `.unitypackage` into a project that has no Unity Test Framework package (`com.unity.test-framework`), such as a project created from the command line or one where you removed the package, no longer stops the whole plugin from loading with "Unable to resolve reference 'UnityEditor.TestRunner'". Only running tests needs the package: without it, the assistant tells you so and how to install it, and everything else works.

### Changed
- **Multiplayer Guide Covers Multiplayer Play Mode**: the built-in `multiplayer-services` guide has a new section on testing several players on one machine with Multiplayer Play Mode: you start the virtual players and scenarios yourself (the package offers no way for the assistant to do it), and the guide shows how player tags and `CurrentPlayer` let your code decide which player hosts and which joins.
- **The Test Framework Can Be Removed**: `remove_package` no longer refuses `com.unity.test-framework` as one of the plugin's own dependencies. Removing it only turns off the assistant's test runs until you add it back.
- **Tool Loading: All Makes Room For Tools That Can Run**: with **Tool Loading** set to **All**, a request that would carry more than 128 tools now leaves out the tools that can't run in your project first (the play-test tools while **Allow Play Mode Control** is off, the running-build tools while **Allow Player Connection** is off, a group whose package isn't installed), and only then whole groups from the end of the list; the setting's help text says which. Under the limit nothing changes. If the assistant calls a tool that was left out, it tells you why instead of asking for a load it can't do.
- **Tool Loading: All Leaves Analysis-Only Tools Out Of Plan Steps**: with the new Shader Graph tool the full set of tools passes the 128-tool limit, so under **All** a plan step now leaves out the play-test and running-build tools, which only work while the assistant analyzes your request, and keeps every group a plan can use, terrain included. The analysis turn's tools are still all sent. **On Demand** (the default) is unaffected.

### Removed
- **AWS Lambda Proxy**: the optional proxy is gone. The package no longer includes the `Proxy/` folder (Lambda source, deployment template and guides), and Settings no longer has a Connection Mode or a Proxy URL. Every request goes straight from the Editor to the provider you chose, with your own API key, which was already the default. If you had a Proxy URL set, requests now go direct, so make sure that provider's API key is entered under Settings ▸ Keys. After an upgrade from the `.unitypackage`, the old `Proxy/` files are moved to the trash.

## [1.52.0] - 2026-12-12

### Added
- **New Models From All Three Providers**: Anthropic's **Claude Opus 5.5** (the new overall default), **Claude Fable 5.2**, **Claude Fable 5.1**, **Claude Sonnet 5.5** and **Claude Haiku 5.5** (1M context); OpenAI's **GPT-6** family (**Sol**, the new OpenAI default, **Astra** with a Pro row, and **Luna**), **GPT-6.2 Sol** (with a Pro row), **GPT-6.2 Astra** and **GPT-6.1 Terra**; and Google's **Gemini 3.8 Flash** (the new Google default) and the **Gemini 4** family (**Carbon**, **Neon** and **Hydrogen**, 1,048,576 context). The GPT-6.2 models don't accept a reasoning effort of "none", so the plugin uses "low" for them. Sonnet 5.5 always thinks, and Haiku 5.5 ties its thinking to the conversation like the other 5.x models.
- **Drive A Running Development Build**: with **Allow Player Connection** on, the assistant can work with a Development Build that is running and connected to your Editor, on your computer or on an Android device over USB. `list_connected_players` lists the connected builds with their build info, and `player_command` runs one command in a build: read the scene hierarchy or one GameObject's component values, change the time scale and frame rate, read the recent log, take a screenshot (attached like the Editor's), act on the build's UI (`click`, `set_text`, `set_value`, `submit`, `scroll` on uGUI or UI Toolkit) and send keyboard, mouse, touch and gamepad input (Input System package). It changes the running build, never your project, and runs only on the assistant's investigation turn. It needs the small AI Familiar runtime inside the build: a new **Include AI Familiar runtime in development builds** setting adds the `AIFAMILIAR_RUNTIME` scripting define symbol for the active build target, Standalone, Server, Android and iOS, and the runtime is then included in Development Builds only, never in release builds. Both settings are off by default (**Allow Player Connection** also says that UI actions and input run the game's own code). Messages travel in chunks of at most 1 MB, so a phone isn't stalled by a large screenshot. The runtime reaches uGUI, UI Toolkit and the Input System by name, so a high Managed Stripping Level can remove what it needs: use a lower level for development builds if UI or input commands fail.
- **Built-In Guides For Online Services And More**: nine more skills the assistant loads when a task needs them, bringing the built-in skills to twenty-seven. Online services: `ugs-live-ops` (linking the project to Unity Cloud, sign-in, environments, Remote Config, Cloud Save, Cloud Code and deployment files, Analytics consent, and what to use now that Economy is closed to new projects), `multiplayer-services` (Multiplayer Services sessions, Relay, Netcode for GameObjects or Entities, Multiplayer Play Mode tests, and moving off Lobby and Relay) and `vivox-voice` (Vivox voice and text chat: sign-in, channels, devices, mute, microphone permissions, linking a channel to a session). Other: `localization` (locales, string and asset tables, Smart Strings, plurals, TextMesh Pro and UI Toolkit, CSV and XLIFF), `ai-navigation` (NavMesh surfaces, modifiers, links, carving, agents and upgrading from the legacy NavMesh), `audio-mixer-routing` (routing Audio Sources to mixer groups, snapshots, exposed parameters in dB, ducking, and why mixers themselves are made in the Audio Mixer window), `physics-collision-diagnostics` (body types, the layer matrix, trigger rules, continuous detection, 2D against 3D and mesh colliders), `asset-transformer-pixyz` (the Asset Transformer Toolkit, formerly Pixyz: CAD and large-model import, decimation, merging, LODs) and `package-picks-by-genre-platform` (Unity packages worth considering per genre and platform, with the questions to ask first). Each guide links the matching Unity pages, loads the tool groups it needs, and says where the Unity docs disagree with each other or with the API. They also appear as slash commands.
- **Find Out Which UI Framework A Project Uses**: ask "which UI framework does this project use?" and the assistant can check (`detect_ui_frameworks`, read-only, no opt-in needed). It counts UI Toolkit (UIDocuments, Panel Settings, UXML, USS and theme files), uGUI (Canvases, world-space Canvases, EventSystems, components, prefabs with a Canvas), TextMeshPro (components and font assets, next to legacy uGUI Text) and IMGUI (`OnGUI` scripts), and gives a verdict (UI Toolkit, uGUI, mixed, IMGUI only or none) with a reason and notes such as a Canvas with no EventSystem or UIDocuments with no Panel Settings. UXML and `OnGUI` scripts in Editor folders or Editor-only assemblies are reported as editor UI and left out of the verdict. Scene counts cover the loaded scenes (inactive objects included) and the result says how many scenes weren't loaded; `folder` limits the scan and `include_samples` adds up to five example paths per category. Large projects are scanned within a cap (500 prefabs, 3,000 scripts, 10 seconds) and the result says when a cap was hit. It runs in the background so the Editor stays responsive and Stop works.
- **Built-In Guides For UI And Optimization**: AI Familiar now ships five more skills the assistant loads when a task needs them, bringing the built-in skills to eighteen with the guides below. UI: `ui-framework-detection` (detect the UI stack and pick one for new UI) and `ui-toolkit-uxml-uss` (runtime UI Toolkit: UXML, USS selectors and precedence, themes, UIDocument and Panel Settings, C# queries, binding). Optimization: `audio-optimization` (load type, compression, quality, sample rate, mono and platform overrides), `tmp-fonts-cjk` (TextMesh Pro static and dynamic atlases, multi-atlas, fallback fonts and Chinese, Japanese and Korean character sets) and `webgl-build-size` (compression, stripping, exceptions, texture formats and size reports for Web builds). Each guide links the matching Unity pages, loads the tool groups it needs, and says what the assistant can't do itself (for example creating Panel Settings, or WebGL settings with no project-settings key).
- **Built-In Guides For In-App Purchases And Ads**: two more skills the assistant loads when a task needs them. `unity-iap` covers Unity IAP 5 (the `StoreController` setup, catalogs, store setup, receipts, restoring purchases, testing, and notes for moving from RevenueCat, Adapty or native billing) and `levelplay-ads` covers Unity LevelPlay (installing, initializing, rewarded, interstitial and banner ads, consent settings, the test suite and Android and iOS builds, plus moving off the legacy Unity Ads package). Each is checked against the Unity docs, names the tools it uses and links the product docs. They also appear as slash commands.
- **Built-In Guide For Trying Code Changes In Play Mode**: the `play-mode-fast-iterate` skill explains how to try a script change in a running game: stop Play mode, apply and recompile the change, and play again, with the Enter Play Mode Options (domain reload off) and what that leaves in place, or with Recompile And Continue Playing and the state that does not survive. AI Familiar does not patch method bodies in a running game.
- **Add Your Own Tools**: a static method in your project's Editor code marked `[AiFamiliarTool("name", "description")]` (with `[AiFamiliarToolParam]` on its parameters) is now a tool the assistant can call. Parameters can be `bool`, `string`, numbers, enums, `Vector2`, `Vector3`, `Color` or a `JObject`, and optional; a method can return nothing, text, a number, a bool, an enum, a `JObject`, or a `Task` of one of those (stopped after 120 seconds). Off by default: turn on **Allow Project Tools** and switch each tool on in Settings ▸ Execution ▸ Scene / Editor Tools, which also lists rejected methods with the reason, flags tools from packages, and shows whether the enabled tools fit under the per-request tool limit. Project tools run only after you approve an action or plan; a tool declared `ReadOnly = true` can also run while the assistant is investigating once you tick **Safe during analysis** for it. A tool that isn't read-only is refused while Write Scope Folders is set, runs in one named Undo step (call `Undo.RecordObject` yourself) and is marked "Undoable: no". The tools load with the new `project` group.
- **Built-In Guides For Rendering And 2D**: AI Familiar now ships nine more skills the assistant loads when a task needs them. Rendering: `birp-to-urp` (the order for moving a Built-in project to URP and what to check afterwards), `urp-post-processing` (Volumes, profiles and the overrides worth adding), `render-graph-review` (reviewing a renderer feature or pass for the render graph API) and `shader-graph-custom-nodes` (Custom Function nodes and their HLSL files). 2D: `pixel-perfect-2d`, `sprite-slicing`, `sprite-atlases`, `tile-palettes` and `rule-tiles`. Each is checked against the Unity docs for 6000.0 and 6000.3, names the tools it uses, and links the Manual and package pages. They also appear as slash commands.
- **Play-Test With Keyboard, Mouse, Touch And Gamepad Input**: with Allow Play Mode Control on, the assistant can now send player input to a running game that reads input directly, which `ui_action` (UI by target) can't reach. `simulate_input` taps, holds, presses and releases keys (including chords), types text, moves, clicks, drags and scrolls a mouse, taps and swipes a touchscreen, and presses gamepad buttons, sticks and triggers, or runs a sequence of up to 40 steps with waits between them (10 seconds in total). Coordinates are Game view pixels with (0,0) at the bottom left, or 0 to 1 fractions with `normalized`. It needs the Input System package with Active Input Handling set to Input System or Both (the classic Input Manager can't be driven from a script, and the tool says so), works only in Play mode and refuses while the game is paused. Keyboard, mouse and touch input reach the game only while the Game view has focus, so for those the assistant brings the Game view to the front for the call (at most 10 seconds) and then returns focus to the window you were using; the tool's description and result say so, and your own keyboard and mouse go to the game meanwhile. Gamepad input needs no focus. The virtual devices are named "AiFamiliar Keyboard", "AiFamiliar Mouse" and so on, and are removed when Play mode ends. It loads on demand with the `playtest` group, runs your game's own code like the other play-test tools, and changes nothing in your project.
- **Rule Tiles, Palette Overwrite And More Atlas Sources**: `create_tiles` can now build a Rule Tile from sprites with `rule_tile`: pick a template (nine-slice, nine-slice with inner corners, horizontal, vertical or random) and the sprites fill its slots in order, so a sheet sliced in reading order works as is, or name the sprites to use. It needs the 2D Tilemap Extras package and says so when it is missing. A Rule Tile that already exists is rewritten in place, so tilemaps painted with it keep working; a Rule Tile subclass (isometric, hexagonal or custom) or a plain Tile at that path is refused. An existing Tile Palette can now be replaced with `overwrite`: it is cleared and laid out again in place, keeping its file. `create_sprite_atlas` packables can also name one sprite of a sliced sheet or a file or folder by GUID. If `create_tiles` fails part-way, it removes the files it made and puts back any tile, Rule Tile or palette it replaced.
- **Bake A NavMesh Or Adaptive Probe Volumes**: `bake` now takes the kinds `navmesh` and `probe_volumes`. A NavMesh bake builds every enabled NavMeshSurface (or the ones you name with `surfaces`), saves the result next to the scene and marks the scene as changed; it needs the AI Navigation package. A probe volume bake runs Adaptive Probe Volumes in URP or HDRP, waits for it and needs every open scene saved. Clearing a NavMesh deletes only files the assistant made or that follow its naming and that nothing else uses; clearing probe volumes is not supported.
- **Bake Status Covers NavMesh And Probe Volumes**: `get_bake_status` now also reports the NavMesh surfaces and their data, and the state of Adaptive Probe Volumes.
- **Read And Edit Animation Clips**: ask the assistant to "make a bobbing animation for the coin" or "animate the door opening" and it can now work with animation clips. `get_animation_clip` reads a clip's length, frame rate, loop and other settings, curves, sprite swaps and events (with `include_keys`, the keyframes too), including a clip inside a model file. `edit_animation_clip` creates a `.anim` clip and writes curves for position, rotation (degrees), scale and whether an object is active, or any property by name, with automatic, linear or constant interpolation and optional tangents; builds sprite-swap animations from a list of sprites at a frame rate, or at exact times, for a Sprite Renderer or a UI Image, taking one slice of a sprite sheet when asked, and holds the last sprite for its full frame; sets events and the clip's settings; and removes curves. Give it an object in your scene and it checks that each curve animates something on that object. Everything is checked before anything is written, so one bad keyframe or argument changes nothing, in the preview too. Ctrl+Z reverts an edit to a clip; creating a clip writes a new file Ctrl+Z doesn't delete, and it won't replace an existing clip unless you asked or the assistant made it earlier in the same conversation. Clips inside a model file are read-only. The group loads on demand.
- **Set Up URP, Convert Materials And Edit Volume Profiles**: ask the assistant to "set up URP and convert my materials" or "add bloom and a vignette" and it can now work with the Universal Render Pipeline. `setup_urp` creates a URP asset and its renderer with post-processing wired in, converts Built-in materials to URP, and assigns URP as the Graphics default and every quality level's pipeline; the order is create the assets, convert the materials, then assign. The conversion covers Standard, Standard (Specular setup), Unlit, the legacy Diffuse and Specular shaders and the particle shaders (Transparent keeps its specular highlights, Fade fades everything, Additive and Multiply particles keep their blend mode, emission follows the material's own Emission toggle), converts the folders you name or everything under Assets, and lists what it skipped and why: custom shaders, Shader Graphs, material variants, Subtractive particles and materials embedded in model files. `edit_volume_profile` creates a Volume Profile, adds and removes overrides (Bloom, Tonemapping, Vignette and the like), sets their parameters (colors as `#rrggbb` or `[r,g,b,a]`, enums by name; a value outside a parameter's range is refused, and a missing override is added for you) and reads a profile back. Everything is checked before anything is written, in the preview too. Ctrl+Z reverts a material conversion in one step, a pipeline assignment and edits to an existing override; creating URP assets or a profile and adding or removing an override write files Ctrl+Z can't undo. Existing files are only replaced when you asked or the assistant made them earlier in the same conversation, and a failed conversion puts every material it changed back. Both tools need the Universal RP package and say so, with the install step, when it is missing. The group loads on demand.
- **Read And Edit Timelines**: ask the assistant to "build a cutscene timeline with an animation track and an audio track" and it can now work with Timeline assets. `get_timeline` reads a Timeline (a `.playable` asset, or a GameObject with a PlayableDirector, which also shows what each track is bound to): duration, frame rate, tracks of every type including groups and custom tracks, their clips (start, duration, clip-in, speed, asset) and markers. `edit_timeline` creates a Timeline, adds, renames, mutes, locks and removes tracks (inside groups too), adds, updates and removes clips (animation and audio clips, with loop for audio), adds and removes signal markers, and binds a track to a scene object. Clips are addressed by name or position, and a clip that overlaps another warns. Speed and clip-in are refused on clips that ignore them (activation clips), and a binding of the wrong type is refused. Everything is checked before anything is written, so one bad item changes nothing, in the preview too. Ctrl+Z reverts an edit to a Timeline; creating one writes a new file Ctrl+Z doesn't delete, and it won't replace an existing one unless you asked or the assistant made it earlier in the same conversation. Binding marks the scene as changed without saving it and is refused in Play mode. A control clip's source object and a signal receiver are not set. Both tools need the Timeline package (`com.unity.timeline`) and say so when it is missing. The group loads on demand.
- **Read And Edit Animator Controllers**: ask the assistant to "set up an idle, walk and run controller" and it can now work with Animator Controllers. `get_animator_controller` reads a controller's parameters, layers, states (with their clip or blend tree), transitions with conditions and timing, the Any State and Entry transitions and nested sub-state machines up to three levels deep; given an Animator Override Controller it reports the base controller and each clip override. `edit_animator_controller` creates a controller, adds and removes parameters, layers, states and transitions, updates a state's clip, speed, tag and write-defaults setting, sets the default state, builds 1D, 2D and direct blend trees, and creates an override controller. Conditions are checked against each parameter's type, and everything is checked before anything is written, so one bad item changes nothing, in the preview too. Removing a state also removes the transitions pointing at it, and removing a parameter warns if it is still used. Ctrl+Z reverts an edit to a controller; creating a controller or an override controller writes a new file Ctrl+Z doesn't delete, and it won't replace an existing one unless you asked or the assistant made it earlier in the same conversation. The group loads on demand.
- **Slice Sprite Sheets, Make Sprite Atlases And Tiles**: ask the assistant to "slice Hero.png into 16x16 sprites" and it can now work with 2D assets. `slice_sprite_sheet` slices a texture by cell size, by column and row count, or automatically by detecting separate shapes, with a pivot, a naming pattern and empty cells left out; re-slicing keeps the sprites whose names still match, so references to them survive, and the result lists the previous sprite rectangles. `create_sprite_atlas` creates a Sprite Atlas from folders, sprites and sliced sheets with padding, rotation, tight packing, filter, compression and maximum-size settings, in the format your project's Sprite Packer mode selects; if that mode is Disabled it says atlases won't pack and leaves the mode alone. `create_tiles` creates a Tile for each sprite of a sheet or folder and can lay them out in a new Tile Palette (needs the 2D Tilemap Editor package). Everything is checked before anything is written, in the preview too. Ctrl+Z can't undo these changes, they won't replace an existing file unless you asked or the assistant made it earlier in the same conversation, and an existing palette is only replaced when you asked. The group loads on demand.
- **Static Flags, And Baking Lighting And Occlusion**: `update_gameobject` can now set an object's static flags (Contribute GI, Occluder Static, Occludee Static, Batching Static, Reflection Probe Static, or "everything" / "nothing"), on one object or on it and its children, and Ctrl+Z undoes it; the obsolete Lightmap Static, Navigation Static and Off Mesh Link Generation flags are refused, and `get_gameobject` now reports an object's flags. The new `bake` tool starts, cancels or clears a lighting (lightmap) or an occlusion culling bake and, by default, waits for it to finish (300 seconds, 1,800 at most; if the wait runs out the bake keeps running and the result says so); occlusion bakes also take the smallest occluder, smallest hole and backface threshold. `get_bake_status` reports whether each bake is running and its progress, the baked data found, and a summary of the scene's lighting settings. A bake is refused while scripts compile, in Play mode, when one of the same kind is already running, and when the active scene was never saved; a bake leaves the open scenes with unsaved changes, so the assistant is told to save them afterwards to keep the link to the baked data. Stop cancels a bake that is running. The tools load with the new bake group.
- **List, Search, Install And Remove Packages, And Look At Shaders**: ask "which packages do I have?" and the assistant lists the installed ones with their versions and source, and whether your project asked for each or another package pulled it in (`list_packages`); with `check_updates` it goes online for newer versions of the ones you installed. It can search Unity's package registry by keyword (`search_packages`, online unless you ask for the cached list), and `remove_package` removes a package you installed. Installing and removing run only after you approve, as the last action of a plan step, and Unity then reloads scripts. `add_package` now has a preview that checks the name, version or git URL (a plain https URL needs `.git` before any `#revision`) and says whether the package is already installed, and at which version. `remove_package`'s preview lists the packages that depend on the one you remove and the assembly definitions under Assets that reference it. It refuses a package another package needs (naming it), an embedded package in your Packages folder (removing it would delete the folder) and the packages AI Familiar itself needs. A removal can't be undone with Ctrl+Z; a package from a folder or tarball on disk is only removed from the project. Package Manager requests now run one at a time, because Unity warns that overlapping ones give unpredictable results. For shaders, `list_shaders` lists the built-in, package and project shaders (filter by name or path, only the broken ones, `Hidden/` shaders on request) and `get_shader_info` reports one shader's properties with type, default, range and attributes, its keywords, pass count, render queue, render pipeline and render type, and its compile errors and warnings with file, line and platform. `get_material_info` points to it when property names are unknown. The tools join the packages and shaders groups, which the assistant loads on demand; listing, searching and the shader tools only read.
- **Project Auditor In The Audit**: with Unity's Project Auditor package installed (Unity 6000.1 to 6000.3; built in from 6000.4), `run_project_audit` also reports its project-settings findings and offers two opt-in categories, `code` (analysis of your project's own scripts) and `assets` (asset rules such as Resources-folder bloat). The default categories are unchanged, and without the package the audit runs as before and says what is missing. Project Auditor creates its own settings file in `ProjectSettings` the first time it runs.
- **Project Audit**: ask "audit my project" and the assistant scans it for performance and correctness traps (`run_project_audit`, read-only, no opt-in needed). Each issue has a severity (info, low, medium, high), the exact asset path, a one-sentence message with the numbers and a fix hint that names the tool that fixes it, so the assistant can act on the report after you approve. Checks: textures (Read/Write on, uncompressed on Android, iOS or WebGL, oversized sprites, mipmaps on UI art, normal maps imported as sRGB), audio (long clips set to Decompress On Load, stereo short effects, long preloaded music, PCM on mobile), models (Read/Write on, meshes over 100,000 vertices), missing scripts in prefabs and open scenes, references to assets that were deleted, shader compile errors, Build Settings (enabled scenes that no longer exist, no enabled scene, development flags left on) and Project Settings (Auto Sync Transforms, a Fixed Timestep under 0.01 s, WebGL compression off). Pick `categories`, limit the asset scans with `folders`, and set `max_issues` (default 50) and `severity_min`. The cheap, high-severity checks run first, the work runs in slices so the Editor stays responsive, progress shows in the footer and you can cancel; a cancel, a 120 s limit or an issue cap returns the issues found so far with `complete:false` and a note. References to objects deleted inside the same file are not detected.
- **Live Performance Stats**: ask "how is performance?" and the assistant can read memory (system, GC, graphics, textures, meshes, plus the Profiler's allocated, reserved and Mono totals) and the last frame's time in Edit or Play mode. In Play mode it also reads draw calls, batches, SetPass calls, triangles and vertices, or samples frames for 0.25 to 10 seconds and reports average, minimum, maximum and 95th-percentile values with the frame rate (`get_performance_stats`, read-only, no opt-in needed). Values Unity can't supply are reported as unavailable rather than as zeros; Edit mode reports rendering as unavailable because Unity's render counters only count Play-mode frames. CPU and GPU frame times lag about four frames.
- **Play-Test Your Game: Time Controls And UI Actions**: with Allow Play Mode Control on, the assistant can now test a running game. `set_time_controls` changes the game's speed (time scale, 0 to 100) and target frame rate, and puts both back when Play mode ends; it refuses in Edit mode, where changing the time scale would change your project's default, and notes when vSync overrides the frame rate. `ui_action` clicks, types into, sets a value on, submits or scrolls a control in your game's UI, by hierarchy path, for uGUI (Buttons, InputFields and TMP_InputFields, Sliders, Toggles, Dropdowns, Scrollbars, ScrollRects) and UI Toolkit (a UIDocument plus an element query such as `#start`, `.menu` or `Button`). It runs the same pointer sequence a player's click would, reports what was hit, what covered the control if something did, and which handlers received it, and refuses a control that is disabled, not laid out or not interactable. When several objects or elements match, it lists them and asks for an index instead of guessing. Both tools load on demand as the new `playtest` group, and they run your game's own code (button listeners, `PlayerPrefs`, save files), which is why they sit behind the same opt-in as entering Play mode.
- **Capture One UI Element As An Image**: with Allow Play Mode Control on, the assistant can look at a single button, panel or label in your game's UI. `capture_ui_element` takes the element's hierarchy path (for UI Toolkit, the UIDocument's GameObject plus an element query such as `#start`), crops it out of the Game view in Play mode (or out of the panel's render texture, when the panel draws into one), adds 4 pixels of context (0 to 64 with `padding`), attaches the image like a screenshot and saves a PNG. A uGUI canvas drawn by a camera can also be captured in Edit mode; Screen Space - Overlay canvases and UI Toolkit panels without a render texture need Play mode, while world-space UI Toolkit panels and elements behind the camera are refused. The result reports the crop rectangle and notes when the element looks invisible (a transparent CanvasGroup, a disabled Canvas, zero opacity). It changes nothing in your project and loads on demand with the `playtest` group.
- **Hook Up Buttons And Other Events**: ask the assistant to "hook the Play button to GameManager.StartGame" and it wires the button's On Click (or any other UnityEvent on a component) in one step — with a fixed argument when the method takes one — and can list, remove or clear existing listeners. It checks the method fits before changing anything, refuses links Unity would silently drop when the scene or prefab is saved, previews the change for your approval, and the change is undoable with Ctrl+Z. Inspecting a component now shows its event listeners instead of an opaque value.
- **Set Sprites, Audio Clips, Materials, Prefab Links And Other References**: the assistant can now fill in a component's object-reference fields — "use Hero.png as the Image sprite", "give the Spawner the Enemy prefab", "set the Door's audio clip" — whether it updates a component, adds one with starting values, or creates or updates a GameObject with components. The target can be an asset path, a scene path, a GUID, one named object inside a file (a single mesh or sprite), or another object's id, and `null` clears the field. It converts the obvious cases (a GameObject to the component the field takes, a component to its GameObject, a texture file imported as a Sprite to that Sprite) and otherwise says what the field takes and what it found, including a hint to set a texture's Texture Type to Sprite. It refuses links Unity would silently drop when the scene or prefab is saved (a prefab pointing at a scene object, or an object in another scene) and the links that tie a component to its object, script, parent or prefab, pointing to the right tool instead, and it checks that Unity actually kept the value instead of reporting success when Unity dropped it.
- **Inspecting A Component Shows Where References Point**: a reference field now includes the asset path and GUID (plus the object's name for one object inside a file), or the scene path for a scene object, and a reference whose target was deleted or destroyed is marked missing instead of looking empty. What is shown can be sent back to set the field again unchanged.
- **Fill In Lists, Arrays And Structs**: the assistant can now set a component field that holds a list, an array or a struct — "put the three enemy prefabs in the Spawner's list", "set the Button's highlighted color to light blue", "set the Spawner's wave sizes to 5, 8 and 12" — whether it updates a component, adds one with starting values, or creates or updates a GameObject with components. A list takes a whole new list, or an edit in place: add elements at the end, remove elements by index, move one to a new position, resize it, or set one element by its position, such as `spawns[2]` or `colors.normalColor` for a struct member. A struct takes an object of the members to change and keeps the rest. A new element starts as a copy of the last one, as in the Inspector, but without any event wiring or `[SerializeReference]` value it carried, so the copies never share them. Everything is checked before anything changes: one bad element fails the whole edit and leaves the component as it was, in the preview as well as the real action, and the message names the element, such as `spawns[2].prefab`. A value read from a component can be sent back unchanged, even the parts an edit can't change (an event's listeners, a `[SerializeReference]` value).
- **More Kinds Of Component Values**: the assistant can now also set integer vectors and rects (`Vector2Int`, `Vector3Int`, `RectInt`), `Bounds` and `BoundsInt`, a single character, a 128-bit hash (32 hex digits, validated), animation curves (a list of keys, with tangents, weights and wrap modes) and gradients (2 to 8 color keys and alpha keys, a mode and a color space). `long`, `uint` and `ulong` fields now take their full range and `double` fields keep their precision, where before they were limited to what fits in 32 bits or a float. Floats accept `"Infinity"` and `"-Infinity"`, which is how a joint's unbreakable force is stored.
- **Inspecting A Component Shows Lists And Structs**: reading a component's fields now shows what is inside a list (its length and its first ten elements) and a struct, down to three levels of nesting, instead of just a size or a placeholder. An event inside a struct or a list shows its listeners too. A component with very many fields, such as a particle system, is cut by size rather than by field count: the fields it leaves out are listed by name, so the assistant knows what it didn't see.
- **Keep The Assistant In Your Folders**: a new **Write Scope Folders** setting (Settings ▸ Execution ▸ Scene / Editor Tools, with Show advanced settings on) lists the folders the assistant may write to, one per line. While it is set, scripts, materials, prefabs and scenes are created, saved and edited only inside those folders — including saving changes to an existing scene or prefab that lives elsewhere, which is refused with a message that names the setting. Leave it empty to keep the current behavior (anywhere under Assets/). An entry the assistant can't use is flagged under the field and never widens the scope.
- **Plans That Recompile Scripts, Add Packages, Import Script Packages And Enter Play Mode**: a plan step can now end by recompiling scripts, installing a package, or importing a package that contains scripts. The action runs right after the step is saved, Unity reloads, and the plan continues with the next step instead of being cut off or looping. The assistant gives each of these a step of its own, after the steps that write scripts. With Allow Play Mode Control on, a plan can also finish by entering Play mode — as its last step only, because steps after it would run in Play mode, where every edit is discarded. A package install that fails stops the plan with Package Manager's error; on the plan's last step you get a warning instead and the plan stays completed. A plan that was running in a background tab when Unity reloaded carries on once you open that tab.
- **Tools Load On Demand**: requests no longer carry every tool description. Each one starts with the assistant's everyday tools, and the assistant loads a further group of tools the first time a task needs it. A loaded group stays available for the rest of the conversation, including after older turns are summarized, and a plan you approve starts with the groups already loaded and keeps what its steps load for the steps after them. A new **Tool Loading** setting (Settings ▸ Execution ▸ Plan Execution, with Show advanced settings on) switches between **On Demand** (the default) and **All**, which sends every tool with every request instead. A change applies from the next request, including inside a running plan.
- **See And Change A Prefab Instance's Overrides**: ask "what's different about this Enemy?" and the assistant lists how a prefab instance in your scene differs from its prefab — changed values, added and removed components, added and removed child objects — and which prefab assets each change can be applied to (for a nested prefab or a variant, the outer and the inner ones). It can then apply one change or all of them to the prefab, revert one or all back to what the prefab says, or unpack the instance, keeping nested prefab instances linked or unpacking them too. Applying writes the prefab, so every instance of it changes: the preview says how many instances in your open scenes use it (a minimum, because instances inside other prefabs or in scenes that aren't loaded aren't counted). The outermost prefab root's own position, rotation and name are per-instance, so they are never applied and the list leaves them out, noting a root that has really moved or turned; a nested prefab that was moved, resized or renamed is listed, and can be applied to the prefab that holds it. The change is previewed for your approval, and one Ctrl+Z undoes an apply, a revert or an unpack, the prefab file included.
- **Prefab Changes Don't Leave Unity Waiting On A Dialog**: in several situations Unity answers an apply or revert with a dialog that freezes the Editor until you close it. Before changing anything, the assistant now checks for them and refuses with a message that says what to do instead: the Animation window previewing or recording; applying the outermost prefab root's own position, rotation or name (or a nested prefab's own, to its own prefab); a value that points at an object in your scene, which a prefab can't hold; a list element beyond the end of the prefab's list; a `[SerializeReference]` value; a component that needs another one the prefab doesn't have yet, or that another component needs; a component that can't sit next to one the prefab already has (a second copy where only one fits, a MeshRenderer beside a SpriteRenderer, a Rigidbody beside a Rigidbody2D, a 3D collider beside a 2D one); a prefab that would end up nested inside itself; a prefab file under version control that isn't checked out, or that is read-only on disk; and a prefab outside your Write Scope Folders. A refused change leaves everything as it was. One case can't be predicted: after applying an added component in some variant or nested prefabs, Unity may show a "component order changed" message for you to dismiss.
- **Create Prefab Variants**: "make a variant of the Enemy prefab called EnemyBoss" creates a Prefab Variant of an existing prefab, or of a model file, at the path you give, and adds nothing to your scene. It replaces an existing prefab only if the assistant made it earlier in the same conversation and it hasn't changed since, and it refuses a variant that would be its own ancestor. Saving a scene object as a prefab works as before.
- **Inspect Any Asset**: ask about an asset in your project — "what's in Assets/Data/Settings.asset?" — and the assistant reports its type, GUID, labels, importer, the objects the file holds (the sprites in a sheet, the meshes in a model), its size and how many assets it depends on, and says whether it can edit the asset or why not. For a ScriptableObject it also reads the field values, including references, lists and structs, in a form it can send back unchanged. Scenes are refused with a pointer to the scene tools. The tools join the assets group, which the assistant loads on demand.
- **Edit Native Asset Fields**: the assistant can set the fields of any existing native Unity asset (a ScriptableObject, physics material, animation clip, Animator Controller, Audio Mixer and so on) — numbers, text, enums, references to other assets, lists and structs, one named object inside a file — checks every value before changing any, and saves that asset's file only. A reference to an object in a scene is refused, because an asset can't keep it. The preview shows the proposed values, and Ctrl+Z reverts the values in the Editor but not the file already saved. Writing the values an asset already holds changes nothing and doesn't touch the file. Scenes, scripts, materials, prefabs and assets Unity builds from a source file (textures, models, audio) are refused with a pointer to what changes them. Anything other than a ScriptableObject or physics material is written straight into its saved data, so the preview and the result warn that the asset's own Unity editor checks are bypassed and to check the asset in its window afterwards. It respects Write Scope Folders.
- **Create ScriptableObject Assets**: "create a GameSettings asset in Assets/Data with 3 lives" creates a ScriptableObject of one of your classes at a `.asset` path, with starting values that are checked before anything is written, so a bad value leaves no file and no folder. The class can be given by name or full name; an unknown name lists the ScriptableObject types in the project, `[CreateAssetMenu]` ones first. Abstract and generic classes, editor windows, inspectors and tools, `ScriptableSingleton` classes and a class nested inside another class are refused with the reason. An existing file is replaced only if the assistant created it earlier in the same conversation or you asked it to replace it (replacing it with a different class needs that explicit request even then), or the assistant picks a free name beside it. Missing folders are created, the path respects Write Scope Folders, and the result is marked "Undoable: no". Previewing a creation makes a temporary instance of your class, which runs its `Awake` and `OnEnable` code. A ScriptableObject from an editor-only script can be created, but a runtime asset that references one would break a player build.
- **Skills Are Slash Commands, With A Settings List And Requirements**: type `/` and pick a skill, add what you want (`/enemy-spawning add a boss wave`), and the assistant gets the skill's instructions together with your text; your message shows only what you typed, and a pill above the box shows the skill (close it to cancel). The new **Skills** section in Settings ▸ Memory lists each skill with its source, a switch to turn it off for the assistant and the command list, **Open folder**, **New skill...** (creates a ready-to-edit template) and **Reload**. A skill can now say what it needs: `requires` with a `unity` range (for example `">=6000.3"`) and package versions hides the skill, and Settings and `load_skill` say why, while `packages` stays informational. Built-in commands keep their names over a skill of the same name, `/new-chat some text` carries the text into the new conversation, and `/compact` and `/context` now tell you they take no arguments.
- **Skills: Instructions The Assistant Loads When A Task Needs Them**: put a skill in `Assets/AiFamiliarData/Skills/<name>/SKILL.md` — a short header with a `name` and a one-line `description`, then your instructions — and the assistant sees a one-line index of your skills with every request and loads one with the new `load_skill` tool when your request falls in its area. A skill can have other `.md` or `.txt` files in its folder (for example `references/api.md`) that the assistant reads on request, in pages of about 12,000 characters, and an optional `tools` line that loads tool groups together with the skill. The index is capped (descriptions are cut at 160 characters, and the list at about 3,000 before it shows names only) and sits in the cached part of the request, so it only changes when you edit a skill; a project with no skills sends no index. If you keep skills for Claude Code in the repository's `.claude/skills`, those are offered too while **Load repo rules and skills** is on, and a project skill with the same name replaces a repo skill. Project skills are tracked in git along with the project memory. Skills need a tool-capable model.
- **Find Assets, Search The Project And See What Uses What**: ask for assets by what they are — "list every Material in Assets/Art", "everything labeled environment" — and the assistant finds them by type, label, name, extension or folder, with each one's path, type and GUID. It can also run any query from Unity's Search window over the project, the open scenes' hierarchy, or both (`ref:`, size and other property filters, `and` / `or`), and reports clearly when Unity's search index is still building instead of returning an empty answer. "What uses Wood.mat?" and "what does this prefab depend on?" show an asset's dependencies and the scenes, prefabs and assets that use it, which is the check to run before moving or deleting something.
- **Reorganize Assets In A Batch**: the assistant can create folders and move, rename, copy, delete and label assets and folders in one batch — "move the wood textures into Assets/Art/Wood, then rename the old folder". Every operation is checked before any runs, so a problem anywhere changes nothing, and later operations can use folders and paths that earlier ones create or move. Moves and renames keep the asset's GUID, so references survive. The preview lists the resolved paths, lists what still refers to each asset about to be deleted, and warns when a move crosses a Resources, StreamingAssets, Editor or Plugins folder or an assembly boundary, or when a copy declares the same types twice. Deleted assets go to your operating system's trash, and a delete runs after the other operations when nothing depends on it. Asset operations can't be undone with Ctrl+Z; results give each old and new path, and a move is reversed by moving back. A batch that moves, copies or deletes scripts makes Unity recompile and reload, so inside a plan it runs after that step is saved. Scenes open in the Editor are protected: a loaded scene can't be deleted, and one with unsaved changes can't be moved or renamed. Everything it moves, copies, renames, deletes or creates stays inside your Write Scope Folders when you've set them, for the source as well as the destination.
- **Read And Change Texture, Audio And Model Import Settings**: ask how an asset is imported and the assistant reports its settings — for a texture, its type, sprite mode, filter and wrap mode, mipmaps, compression and max size; for an audio clip, the load type, compression format, quality, sample rate and mono setting; for a model, its scale, animation and mesh options — plus the per-platform overrides of each platform your Editor has build support for. It can change them for one asset or a whole folder (up to 200 assets in one request, optionally narrowed by a filter such as textures only) and reimports the changed assets in one batch. Every value is checked before anything changes, since Unity itself accepts values that make no sense, and one bad value anywhere changes nothing. The preview lists each setting's current and proposed value, including what changing a texture's type resets along with it. Import-settings changes can't be undone with Ctrl+Z, so the result lists the old values for every changed asset. Settings that configure compiled code (scripts, plugins, assembly definitions) are left alone, and the change respects Write Scope Folders. The tools join a new import group, which the assistant loads on demand; editing a texture, model or audio clip as an asset now points to them.
- **Check Unity APIs Before Writing Them**: a wrong API name costs a compile, a fix and another compile, so the assistant can now look a Unity type or member up in your Editor before it writes code that calls it: `Rigidbody.linearVelocity`, `NavMeshSurface`, `FindObjectsByType`, or a member with its parameter types such as `PlayerSettings.SetScriptingBackend(NamedBuildTarget)`. The answer comes from the Unity, package and project assemblies loaded in your project, so it is exact for your Unity version, and nothing is sent over the network. It reports the signature, whether the member is static, the assembly or package that declares it, whether it is obsolete (the message, whether it is an error, and the replacement Unity names), a short description when your Editor ships one, extension methods such as `VisualElement.Q`, and close names when the API doesn't exist. It changes nothing, so it is available while the assistant is still investigating. The tool joins a new docs group, which the assistant loads on demand.
- **A Built-In Skill For Unity 6 API Changes**: AI Familiar now ships its first skill, `unity6-api-pitfalls`. It lists 50 renamed or deprecated APIs a model tends to write from memory (`FindObjectOfType`, `Rigidbody.velocity` and `drag`, `Physics.autoSimulation`, the per-group `PlayerSettings` calls, `GraphicsSettings.renderPipelineAsset`, `WWW` and more) with what to use instead, explains how to write code that supports several Unity versions (a replacement is not always in every version a project supports), and covers changes that aren't renames, such as the legacy Input Manager, TextMesh Pro now living in the Unity UI package, and `[SerializeField]` applying to fields only from Unity 6000.3. The assistant loads it, together with the API lookup, when a request involves Unity APIs. A skill of your own with the same name replaces it. Its one-line entry adds about 90 tokens to every request that has tools.
- **Read And Change Project Settings**: ask about any Project Settings page — Player, Quality, Graphics, Physics, Physics 2D, Time, Audio, Input Manager or Editor — and the assistant reports its settings, or lists every stored field of the page on request. It can also change Time (fixed and maximum timestep, particle timestep, time scale), Physics and Physics 2D (gravity, solver iterations, thresholds, contact offsets, query options, simulation mode, the layer collision matrix as pairs of layers that stop or start colliding) and Audio (volume, doppler and rolloff, speaker mode, sample rate, DSP buffer size, disable audio, voice counts). Every value is checked before anything changes, and one bad value anywhere changes nothing. The preview lists each setting's current and proposed value and flags side effects, such as a changed fixed timestep altering physics behavior. A change applies in the Editor at once and Ctrl+Z undoes it, but Unity writes it to the Project Settings files when you save the project (File > Save Project) or quit the Editor. Active Input Handling and settings that reserialize or reimport the whole project are refused with a pointer to Edit > Project Settings; the Editor page is read-only.
- **Change Quality, Graphics And Input Manager Settings**: the assistant can now change three more Project Settings pages. Quality: each level's pixel light count, shadows, shadow resolution and distance, anti-aliasing, vSync, LOD bias, maximum LOD level, texture mipmap limit, anisotropic filtering, soft particles, realtime reflection probes and render pipeline override (levels are addressed by name; adding, removing and renaming levels stays in Edit > Project Settings > Quality), and each platform's default level. Graphics: the default render pipeline (the preview warns that every material renders differently and can turn pink), the always-included shaders, lightmap, fog and instancing stripping, the keep options, and the transparency sort mode and axis. Input Manager: the classic axes, added, modified and removed by name, and Use Physical Keys; a new axis starts from sensible defaults rather than copying the last one, and two axes of the same name and type are refused. An advanced `raw_fields` argument writes any other serialized field of these pages (and Time, Physics, Physics 2D and Audio) by property path, checked together with the dedicated settings, and refuses fields a dedicated setting already covers. Every value is checked before anything changes, the preview flags side effects, and one Ctrl+Z undoes a call; like other Project Settings, changes reach the files when you save the project or quit the Editor.
- **Change Player Settings**: the assistant can now change the Player page of Project Settings — company, product name and version, default window size, screen mode, run in background, resizable window, color space (the preview warns that it reimports every texture) and engine code stripping — and, for the active build target or one you name, the application identifier, managed stripping level, scripting backend (Mono or IL2CPP), scripting define symbols (a full list, or symbols to add and remove), API compatibility level, the WebGL compression format, exception support, data caching and decompression fallback, and the Android minimum and target SDK and iOS target version. Values are checked per platform before anything changes (for example Mono is refused on iOS and WebGL, and an application identifier must fit the platform). Scripting defines, the API compatibility level and the scripting backend recompile scripts, so a call that changes any of them is applied after the step is saved, together with the call's other Player settings, and Unity reloads scripts. When the active Build Profile overrides Player settings, a read shows the profile's value and the project-wide one, and a write says which it changed and saves the profile; keys for a platform the profile doesn't build are refused. Player changes are not undone by Ctrl+Z, so the result lists the previous values; like other Project Settings, they reach the files when you save the project or quit the Editor.
- **Read And Change Build Settings**: ask about your build setup — "which scenes are in the build?", "which platforms can I build for?" — and the assistant reports the active build platform and the platforms your Editor has build support for, the build scene list (each scene's position, whether it is enabled, and whether its file is missing), the development build flags, every Build Profile in the project with its platform and scenes, and the last build's summary. It can change the scene list (replace it, or add, remove, move, enable and disable a scene) and the development flags (Development Build, Autoconnect Profiler, Script Debugging, Deep Profiling Support). With a Build Profile active it edits that profile's own scene list when it has one, and its own flags, and says which it changed. Every value is checked before anything changes, and one bad value changes nothing. These changes can't be undone with Ctrl+Z, so the result lists the old scene list. A change to the project's shared scene list is written to the project files when you save the project (File > Save Project) or quit the Editor; a Build Profile's change is saved with the profile. The assistant can also switch the build platform or the active Build Profile: Unity then reimports your assets and reloads scripts, so the switch runs after the assistant's turn or plan step ends. Switching the platform on its own is refused while a Build Profile is active, and a platform whose build support isn't installed is refused with a pointer to Unity Hub. The tools join a new build group, which the assistant loads on demand.
- **Make A Scene The Active Scene When Opening It**: `load_scene` takes `set_active`, which makes the scene the active one (the scene new objects are created in) as it opens it. A scene that is already open is activated without being reopened.
- **Build A Player**: ask the assistant to build your game and, once you approve, `build_player` builds a player for the active build platform, or with the active Build Profile's own scenes and settings. It uses the enabled scenes of the build list (or the ones you name), writes to `Builds/<Platform>/<product name>` in your project unless you give another folder (never under `Assets/`, `Library/`, `ProjectSettings/` or `Packages/`), and can set a development build, the profiler and script-debugging options, and LZ4 or LZ4HC compression. It reports whether the build succeeded, how long it took, its size, the errors and the 20 largest output files. The preview checks everything first and warns when it would replace an earlier build or when scripts are compiling, the Editor is in Play mode or a scene has unsaved changes (the real build is refused in those cases). A build blocks the Editor for its length and can't be undone. The new **Allow Player Builds** setting (Settings ▸ Execution ▸ Scene / Editor Tools) is on by default; turn it off to keep the assistant from building.
- **Read Unity's Documentation**: the assistant can now read Unity's own documentation for your Unity version — Scripting API pages with their remarks and examples, Manual pages and package docs — from docs.unity.com and docs.unity3d.com, instead of writing from memory. Ask for an API by name ("how do I use Rigidbody.linearVelocity?") or by topic ("what are build profiles?"), or point it at a documentation link. A long page comes back about 6,000 characters at a time, with the rest on request. When docs.unity.com doesn't have your exact Unity version it reads the nearest earlier one and says so, and for an API it doesn't list it falls back to docs.unity3d.com. Package docs must name a version: a package link that says `@latest` is refused, and the message names the version your project has installed when it has the package. Pages are cached for 7 days in your project's `Library` folder, and a cached copy stands in, with a note, when a site can't be reached. It changes nothing in your project, so it is available while the assistant is still investigating, and it joins the docs group, which the assistant loads on demand. **Look Up Unity Documentation** (Settings ▸ Keys ▸ Unity Documentation) is on by default and says what is requested: only the pages the assistant looks up, so an API name can appear in a request, and your project's files and code are never sent. Turn it off to stop the requests. Its longer entry in the tool-group list adds about 23 tokens to each request on Claude, and the tool itself adds about 350 tokens when its group is loaded.

### Changed
- **Smaller Package, No Bundled Compiler**: the code outlines the assistant reads (`get_class_outline` and the project overview) now come from AI Familiar's own C# reader, so the package no longer ships the Microsoft Roslyn compiler libraries (about 12.7 MB of DLLs). Newtonsoft.Json is now the only third-party component. Outlines are rebuilt once after you update. If you install the `.unitypackage` over an older version, you can delete the leftover `Editor/Roslyn` folder inside the AI Familiar folder; nothing uses it any more.
- **Claude Haiku 4.5 Retired**: Anthropic has retired Haiku 4.5. A saved selection of it moves automatically, by model or by name, to **Claude Haiku 5.5**. No Claude model in the list is on a 200K context window any more.
- **Larger Skills Index**: the list of skill names and descriptions sent with each request now shows full descriptions up to about 4,000 characters (it was 3,000), so the built-in guides and your own project skills fit; past that, skills are listed by name only.
- **LevelPlay Guide Says The Legacy Unity Ads Package Is Unsupported**: `levelplay-ads` now states what the Unity docs say: direct integration of the legacy Unity Ads package for monetization is no longer supported as of 31 January 2026, and Unity recommends Ads Mediation (LevelPlay).
- **Previews Check Component Fields Before You Approve**: the preview of adding a component with starting values, updating a component, updating a GameObject's components, or creating a GameObject with components now checks every field value, including fields of a component the object doesn't have yet, so a bad value or reference is reported before you approve instead of failing afterwards. To check a component that isn't on the object yet, the preview adds it to a hidden throwaway object and discards it afterwards, so that component's `Reset` and `OnValidate` methods can run during a preview. The preview of updating a GameObject also checks the layer number and tag the real action checks.
- **Prefab Assets Respect Write Scope Folders**: adding or changing a component, or a GameObject's name, tag, layer or active state, on a prefab asset is now refused when the assistant isn't allowed to write that prefab (it is outside Write Scope Folders, or not under Assets/), in the preview as well as the real action and before anything is touched. A prefab that is part of an imported model file is always refused, because it can't be edited in place: add the model to a scene or make a prefab from it first.
- **The Color Shortcut No Longer Edits Built-in Or Package Materials**: setting a MeshRenderer's color tints the material asset itself, which every object using it shares. Changing the color of a freshly created cube used to tint Unity's built-in Default-Material, which every default object shares, and the tint didn't survive a restart. Now only a material the assistant may write (under Assets/, and inside Write Scope Folders when you've set them), or one that isn't saved as a file, is changed. Built-in materials, materials outside the scope and package materials are refused, and the assistant is pointed to create a new material and assign it instead.
- **Adding A Component Unity Refuses Says Why**: adding a second copy of a component that allows only one per object, or an abstract component type, now fails with a message that names the problem, in the preview and in the real action, instead of a vague failure message plus a Unity Console message.
- **Retired Models Removed From The Picker**: models the providers superseded or scheduled for shutdown are gone — Claude Sonnet 4.6, Opus 4.5, Opus 4.7, Opus 4.8, and Fable 5; the whole GPT-5.4 family and GPT-5.5 (with its Pro variant); and Gemini 3.5 Flash and Gemini 3.1 Flash-Lite. If your saved model was one of these, you're moved to that same provider's recommended replacement automatically — never to a different provider or a different API key, even when the plugin only remembers your old choice by name rather than by its internal id (previously that case could fall back to the wrong provider entirely).
- **Dollar Cost Estimates Removed, Token Usage Stays**: the cost figures depended on hand-maintained provider price tables that went stale quickly, so they were unreliable. The status footer now shows total tokens (for example `45.2k tok`) with a token-breakdown tooltip, the chip under each reply reads like `12.3k in / 800 out`, the plan summary card shows time, tokens and request count, and the exported execution transcript no longer has an "Estimated Cost" line. There is no pre-request "~$/msg" estimate any more. Conversations saved with the old cost fields still load. Check your provider's dashboard for billing.
- **Setup Check Now Names The Replacement Model**: the "default model no longer available" fix button reads "Switch to its replacement" and switches straight to the actual successor model instead of a generic reset.
- **The Assistant Now Says What Ctrl+Z Can't Undo**: the results and previews of actions Unity's Undo can't revert — creating a material, prefab or scene, saving a scene or prefab, changing tags and layers, adding a package, importing an asset package, downloading a CC0 asset, and running a menu item — are now marked "Undoable: no" instead of leaving you to assume Ctrl+Z will help. A batch of actions that includes such calls lists them, and its preview warns about them before you approve, so the "one Ctrl+Z reverts it" promise stays honest.
- **The Assistant Asks Before Replacing A Material Or Scene**: creating a material, or using Save As to put a scene over an existing file, used to overwrite whatever was there. It now replaces a file only when the assistant created it earlier in the same conversation and it hasn't changed since, or when you explicitly asked it to replace that file; otherwise the action is refused with a pointer to the right tool. A replaced material keeps its identity, so everything that uses it keeps working. Saving a prefab over an existing prefab is still allowed.
- **Script And File Changes Stay Under Assets/**: files the assistant changes must now be inside Assets/. Absolute paths, `..`, and names Windows or Unity treat specially (a trailing dot or space, reserved device names such as `CON`, hidden-file names, 8.3 short names) are refused when the change is proposed, and checked again when you approve it, so the assistant can pick a valid path instead.
- **AI Familiar's Own Folders Are Protected**: the assistant never writes inside AI Familiar's install folder (in any install layout) or `Assets/AiFamiliarData/`, which holds its settings, so it can't edit its own safeguards.
- **Menu Items And Silent Imports Are Refused While A Write Scope Is Set**: both can write anywhere, so with Write Scope Folders set the assistant can't run menu items or import a package without Unity's dialog. Imports through Unity's own import dialog still work, since you pick the files. Even with no scope, a silent import is now refused if the package would put files in AI Familiar's own folders or outside Assets/.
- **Reloading Actions Can't Be Part Of A Batch**: recompiling scripts, installing a package, importing a package with scripts and entering Play mode (where it reloads scripts) are refused when the assistant puts them inside a batch of actions. A batch is one Undo step and these run after the step is saved, so the assistant is told to call them directly as the last action of its step.
- **Adding A Package In A Plan Reports It As Scheduled**: the step's result says the install is scheduled rather than naming the installed version (the install runs after the step is saved, then Unity reloads). Whether it succeeded shows afterwards: a failure halts the plan with Package Manager's error, and an already-installed package just continues.
- **Reloading Actions Are Refused In Transactional Plans**: with Transactional Plans on, the assistant can't schedule a recompile, a package install, a script-package import or Play mode, because the plan's file changes roll back if a later step fails and a reload can't. It tells you to run the action from chat instead.
- **A Busy Conversation Holds Back Reloads**: the assistant won't schedule a script reload or enter Play mode while another conversation tab is running a plan or answering a request, since the reload would cut that work off. It says which conversation is busy; ask again when it's done.
- **PlayMode Tests Can't Run Inside A Plan Step On Projects That Reload On Play**: entering Play mode would reload scripts and cut the step off mid-run. The step is refused with a pointer to Unity's Test Runner; EditMode tests are unaffected.
- **Asset Sourcing, Package Install And Tags And Layers Tools Load On Demand**: searching and downloading CC0 assets, listing and importing downloaded Asset Store packages, installing a package, and reading or editing tags and layers are no longer sent with every request. The assistant loads each group when a task needs it, which costs one extra step the first time in a conversation and trims about 500 tokens from each request and about 1,250 from each plan step on Claude (OpenAI and Gemini are within a few percent). Installing a package is still available only after you approve an action or plan, and the step that installs it loads that group itself. Plans saved before this update keep every tool for their steps. To get every tool on every request, set Tool Loading to All.
- **The Context Meter Names The Attached Tools**: the hover tooltip's tool-definitions line now says which tool groups are attached ("core, assets", or "every family" with Tool Loading set to All), and a new Plan-step tools line shows the size of the tool list a plan step would send. `/context` shows the same before the first request of a session. The used total is unchanged.
- **Component Reads Say What They Left Out**: when the assistant reads a component's fields, a list used to come back as a flag and a length, and a component with more fields than fit carried a note inside the fields themselves. A list now reads as its length and first ten elements (with a `truncated` mark when there are more), and the note sits beside the fields as `fieldsTruncated`, `fieldsOmitted` (up to 40 names) and `fieldsOmittedCount`, so it can't be mistaken for a field that could be set. The size limit now counts the values a field expands to rather than the number of fields, and a field too big for it is left out whole and named instead of being cut off.
- **Old-Style Commands That Name A Tool Say Where To Find It**: when the assistant puts a tool's name into an old-style editor command instead of calling the tool, the error already pointed to the tool. For a tool outside the group that is always attached (installing a package, say) it now also names the group and says to load it first, so the assistant no longer needs an extra attempt to find out.
- **Package Installs, Imports And Test Runs Show In The Status Footer**: while a plan step waits for a package install or an import of a package with scripts to finish, and while the assistant runs your tests, the status footer shows what Unity is waiting for ("Running EditMode tests", the step's own description) and clears it when the wait ends. There is no Cancel button on these, because cancelling could only stop the waiting, not the install, the import or the test run; Stop on the plan still ends the wait. A test run that outlives its time limit still reports the counts so far.
- **"Load Repo Rules Files" Is Now "Load Repo Rules And Skills"**: the Settings ▸ Memory toggle also controls whether skills in the repository's `.claude/skills` are offered to the assistant, so its label and tooltip now say so. Your existing choice is kept.
- **Team Memory And Skills Are Tracked By Git Separately From The Protection Lines**: the `.gitignore` lines that keep API keys, settings and conversations out of git are now checked apart from the lines that keep the shared `Memory/` and `Skills/` folders tracked. A `.gitignore` that has the protection lines but not yet the new `Skills/` lines no longer triggers the "API keys could be committed" warning, in the console, in Settings or in the setup wizard. Instead, **Run Setup Check** lists a quiet "Track team memory and skills in git" item with an **Add entries** button, and Settings shows a **Track team memory and skills** button. The post-update scan never opens the Setup Check window for it. New projects get the `Skills/` lines along with the `Memory/` ones.
- **CC0 Library Requests Go Through The Same Checked Connection As Downloads**: the searches and file lists the assistant sends to Poly Haven and ambientCG now use the same checked HTTPS fetcher as CC0 downloads and documentation lookups. Only the two libraries' own hosts are allowed (an exact match, never a look-alike name), a redirect to any other host is refused instead of followed, a response is capped at 16 MB (the largest real one is about 1 MB) and a request times out after 30 seconds. Downloads work as before, except that stopping the assistant during a download now registers as a Stop instead of showing a failed download.

### Fixed
- **No Timer, Pause Or Stop Before You Approve A Plan**: the status line above the conversation showed "Plan awaiting approval" with a running timer and Pause and Stop buttons, though nothing runs until you approve. It now shows only the title until the plan starts.
- **A Halted Plan Says So**: when a step failed and the plan waited on Retry step or Skip step, the status line read "Executing plan" with a ticking timer and the plan card "executing". Both now read "halted" until you retry or skip.
- **Next Steps And The Closing Reply Know Whether An Import Ran**: a plan step that imports a package (or starts another editor action after the step is saved) kept the result "Scheduled: …, which runs after this step is saved", so the Next Steps card said a finished import was still to come, and after a cancelled import and Skip step the reply said it was "queued". The step now reads "Ran after the step was saved: …" once the action has run, or "Did not complete: …" with the reason when it failed or was cancelled.
- **A Successful Build With Logged Errors Says It Succeeded**: Unity counts every error logged while a build runs, including ones that don't fail it, so a successful `build_player` result could read "Error count: 5" with nothing else. It now notes that the build succeeded and that the error summary lists those errors.
- **Your Very First Prompt Shows Its Reply As It Arrives**: with no conversation open yet (a new install, or after closing the last one), the first prompt showed only your message; the thinking, tool and answer cards appeared only after Unity reloaded scripts. They now show as they arrive.
- **The Context Meter Shows, And `/context` Gives The Measured Breakdown**: the status footer never showed how much of the model's context window a request used, and `/context` always gave the rough estimate, even right after a turn. The footer now shows "Context: used / window (percent)" after each request, and `/context` breaks down that request (system prompt, tool definitions, history, current message).
- **A Plan Warns When Imported Scripts Don't Compile**: when a plan step imported a package whose scripts don't compile, the warning showed only briefly in the status footer and a banner, so it was easy to miss. It now also stays on the step's card and in the conversation, and the plan still goes on to the next step.
- **The Status Line Says "Executing plan" While A Plan Runs**: the status line above the conversation read "Plan awaiting approval" for the whole run. It now says that only until you answer the plan card.
- **No Pause And Stop Bar Before You Approve A Plan**: the plan bar reading "Executing Plan 0/2", with Pause and Stop, appeared as soon as a plan was proposed. It now appears when the plan starts; until then the plan card's own buttons are the controls.
- **A Plan Finished With A Skipped Step Reads As Complete**: after Skip step on a halted plan, the plan card read "cancelled" and the summary "Run cancelled · 1/2 steps" even though the plan ran to its end. They now read "complete" and "Run complete · 1/2 steps · 1 skipped". A plan you stop still reads as cancelled.
- **Text After A File Link Stays On The Same Line**: in a reply, the sentence after a file link or web link dropped to a new line when it was too long to fit, which left list items with a link alone beside the bullet. Links are now part of the sentence and wrap with it.
- **Submit And Stop Follow The Tab You Are On**: after switching tabs while a plan ran in another conversation, the message box kept that plan's Stop button. It now shows the button for the conversation on screen.
- **A Long Tool Title Leaves Room For Its Result**: a tool row whose title is a long file path could squeeze the result beside it to almost nothing. The result now always keeps at least 40% of the row.
- **Long Progress Text No Longer Pushes The Model Name Off The Status Footer**: during a package import, the progress text ran past the right edge of the window and took the model name with it. The progress and status texts now shorten with "…", and hovering shows the full text.
- **A Warning When An Import Or Install Leaves Scripts That Don't Compile**: when a plan step imported or installed something whose scripts fail to compile, Unity never reloaded and the plan went on to the next step without a word. The plan still goes on, but a warning now says the scripts don't compile and that the next step runs with the scripts as they were.
- **`/context` Explains Why It Shows An Estimate**: `/context` said "No request sent yet this session" in a conversation that already had replies, and its card was titled "Context · Context (rough estimate)". It now says the measured breakdown of the last request is no longer available (it is kept only for the most recent request and not across a script reload), and the card is titled "Context · Rough estimate".
- **`build_player` Reports The Output As Existing After A Successful Build**: the result of a finished build still said the output did not exist, because that was read before the build. `outputExists` is now read after the build, and `outputExistedBefore` says what was there beforehand.
- **A Request That Is Retried No Longer Logs A Console Error**: when the provider answered with a rate-limit or overload response and the request was retried, the response body was logged to the Console as an error even when the retry succeeded. Only a response that ends the request is logged as an error now.
- **The Local API Key Is Masked In Settings**: the Local API Key field showed its text; it is now masked like the other key fields.
- **Simulated Input Gives Focus Back When Unity Is In The Background**: when the assistant sent keyboard, mouse or touch input to your game while you were working in another app, Unity came to the front and stayed there, with the Game view holding keyboard focus. On Windows the app you were in is now put back in front once the input has been sent, and inside Unity the window that last had focus gets it back. On macOS and Linux Unity still stays in front, and the assistant's result says so.
- **Skill Descriptions No Longer Run Under The "skill" Tag**: in the `/` picker, a skill with a long description drew its text across the "skill" tag at the end of the row. The description now ends with "…" before the tag, and hovering the row's description shows the full text.
- **`<` And `>` Show Correctly In Replies**: angle brackets in the assistant's replies were drawn as `&lt;` and `&gt;`, so `FindObjectsByType<T>()` read `FindObjectsByType&lt;T&gt;()` and "Window > General" read "Window &gt; General". This affected inline code, bold text, tables, code blocks and the file comparison window, and `&` in a code block was drawn as `&amp;`. They now appear as written. Formatting tags the assistant writes as text, such as `<b>`, are still shown as text instead of being applied.
- **A Plan Can End With A Report**: a plan step that only looks something up and tells you about it, such as "switch the build target, then list the build settings", used to fail with "No changes were made", and the whole plan was marked failed even though the change worked. The assistant can now mark such a step as read-only; it succeeds and shows what it found. Steps that are supposed to change something still fail when they change nothing.
- **A Halted Plan Keeps Its Retry And Skip Buttons**: when a plan had stopped on a failed step and Unity then reloaded its scripts (or you switched to another conversation and back), the plan rail with Retry step, Skip step and Stop disappeared, the plan card read "cancelled", and the plan could no longer be continued. The rail now comes back with the reason the step failed, and the status line names the failed step.
- **Plans In Other Tabs Continue After A Script Reload**: when a plan step recompiled scripts, installed a package or imported a script package while a different conversation tab was on screen, the plan stopped at the reload and only went on once you opened its tab. It now carries on in the background, like a plan in the tab you are looking at.
- **Next Steps Stay With Their Own Conversation**: when a plan finished in a tab that wasn't on screen, its Next Steps card was added to the tab you were looking at, reading "No plan available for this run". The card now goes to the plan's own conversation.
- **Simulated Input In A Development Build No Longer Needs Low Stripping**: when "Include AI Familiar runtime in development builds" is on, a Development Build now keeps the Input System through managed code stripping, so `simulate_input` in the player is meant to work at Medium and High too. Release builds and development builds without the opt-in are unchanged. If a command still reports "stripped or missing", set Managed Stripping Level to Low for development builds.
- **Upgrade Clean-Up Runs With Unity In The Background**: after a package upgrade, moving the bundled Newtonsoft.Json.dll and removing files an older version left behind no longer wait until Unity is the focused app. The same goes for reconnecting to a running player and restoring play-test time controls and virtual input devices after a script reload.
- **Plans Keep Going While Unity Is In The Background**: when a plan step recompiled scripts, installed a package or imported a script package, Unity reloaded its scripts, and if you were in another app at that moment the plan didn't continue until you came back to Unity. An unfocused Unity doesn't draw the AI Familiar window or run the editor callbacks the plugin used to resume the plan and to reach Unity's main thread. The plan now resumes after the reload with Unity in the background, and the plugin's work on Unity's main thread no longer waits for you to switch back.
- **Taking Your Time In Unity's Import Dialog No Longer Stops The Plan**: a plan step that imported a package with scripts halted the plan if Unity's import dialog was still open 180 seconds later. The wait now runs for as long as the dialog is open, and the 180 seconds count from when it closes. If the import never reports back (the dialog didn't open, say), the halt now says to use **Skip step** once the package has imported, since **Retry step** imports it again. An import with no scripts waits for its dialog the same way.
- **A Halted Plan Can Be Retried Or Skipped**: when a plan step fails after its retries (or a domain reload cuts off its request), the plan halts and asks what to do, but there was no way to answer except Stop. The plan bar now shows why it stopped, with **Retry step** (run the failed step again) and **Skip step** (continue with the next one); Stop still ends the plan.
- **A Previewed Batch No Longer Changes Play Mode**: while the assistant investigates, a `batch_execute` only previews its commands, but Play-mode controls and the play-test tools inside it (stop, pause, step, time controls, UI clicks, input, a running build's commands) still ran for real. A preview batch now refuses them and the assistant calls them directly instead.
- **Plan Cost Uses Your Model's Price**: the cost in a plan's summary used a flat $2 to $3 per million tokens whatever model ran it, and didn't separate input from output. It now uses the same per-model rates as the conversation cost, including Claude's cache discounts.
- **OpenAI Prompt-Cache Discounts Show In The Cost**: OpenAI bills prompt tokens it serves from its cache at a fraction of the input price (a tenth on GPT-5 and GPT-6), but every input token was counted at the full price, so OpenAI conversations looked more expensive than they were. Cached tokens are now read from the response and priced at the cached rate.
- **Tag And Layer Changes Are Undoable**: `modify_tags_and_layers` was listed as a change Ctrl+Z can't revert, so a `batch_execute` that used it warned that its Undo step was incomplete. The change goes through Unity's Undo, so it can be reverted, and Unity writes `TagManager.asset` at the next File > Save Project, as with `set_project_settings`.
- **A Conversation's First Prompt Is Sent Once**: the first request of every conversation carried your prompt twice, once as history and once as the current message, which doubled its tokens (`/context` showed the same size for History and Current message). The prompt is now sent once. Semantic search also no longer offers your current prompt back as "relevant context from earlier conversation".
- **Unity Docs Lookups Keep Code Samples Intact**: docs.unity3d.com now redirects its Scripting API and Manual pages to docs.unity.com's web pages, and the text `unity_docs` made from those pages ran every line of a code sample together. The tool now reads the Markdown version each page links to, so code keeps its lines.
- **Local Reasoning Models No Longer Look Empty**: some reasoning models served by LM Studio put their answer in a separate reasoning field and leave the normal reply empty, so AI Familiar showed nothing. With a Local model, an empty reply now falls back to that field.
- **Runtime Code That Uses Newtonsoft Compiles Again**: the package's own copy of Newtonsoft.Json sat in its Editor folder, which made it an editor-only assembly, so in some projects your runtime code (and packages such as Unity's pipeline package) that use Newtonsoft stopped compiling. It now ships in `AiFamiliar/Plugins/`, set to the Editor only like Unity's own Newtonsoft package, and an existing copy is moved there the first time the Editor loads after the update.
- **Upgrades Clean Up Files The Package No Longer Uses**: importing a new `.unitypackage` never deletes anything, so an upgrade kept files older versions shipped, such as the five Roslyn DLLs (about 12.7 MB) in `AiFamiliar/Editor/Roslyn/`. The first time the Editor loads after the update, the plugin now moves them to the trash and removes the empty folder. It also removes a second Newtonsoft.Json left in `AiFamiliar/Editor/` by versions before 1.51.0.
- **Project Auditor Scans Work With The Version Built Into Unity 6.4**: the Project Auditor built into Unity 6000.4 (2.0.0) stores its category list and compilation mode in a new wrapper type, so `run_project_audit` couldn't start it and quietly ran only its own rules. It now handles both forms. In Unity 6000.4 Project Auditor's rules come from the separate Project Auditor Rules package (`com.unity.project-auditor-rules`); without it, Project Auditor finds nothing, and the audit result now says so instead of looking like a clean project.
- **Android Builds No Longer Stall On The Input Handling Dialog**: with Active Input Handling set to "Both", an Android build opens Unity's "Unsupported Input Handling" dialog, and `build_player` waited on it with the Editor blocked. `build_player` now refuses that build and tells you which setting to change.
- **Simulated Input Names The Stripping Level It Needs**: `simulate_input` in an IL2CPP build needs Managed Stripping Level Low (or Minimal), because Medium and High remove the Input System code it uses. The README and the error message said only "a lower level"; they now say Low.
- **A First Probe Volume Bake Respects Write Scope Folders**: when no baking set lists the scene, Unity creates one in `<scene folder>/<SceneName>/` during the bake, and that folder wasn't checked against Write Scope Folders. `bake` now predicts where Unity will save the new set and checks it before anything starts, in the preview too, so a refused bake creates nothing. The preview and the result say which baking set the bake uses and whether Unity created it. The bake result also no longer carries the occlusion-parameters reminder unless it was an occlusion bake that set them.
- **Upgrades No Longer Log "Overriding Existing Asset With New GUID"**: the package's text files (styles, docs, proxy files, `package.json`) got new GUIDs in every build, so each upgrade logged that warning for about 20 files. They now have fixed GUIDs, derived from their path in the package, like the DLLs. The upgrade to this version logs it one last time.
- **Volume Profile Advice Points To The Right Field**: the `edit_volume_profile` description told the assistant to set a Volume's `profile` field, which gives the Volume its own copy of the profile instead of the asset you edited. It now says `sharedProfile`.
- **Property Changes On Prefab Instances Are Recorded As Overrides**: a value the assistant set through a component's property (rather than a serialized field) on a prefab instance wasn't recorded as an override of the instance, so it might not survive saving and reloading the scene. It is recorded now.
- **Text That Looks Like A Date Is Stored As Typed**: setting a text field of a component, through an update, an add, a GameObject create or update, or a batch of actions, to something date-like, such as a version, a note or a timestamp like `2024-05-01T10:00:00`, could store it reformatted in your computer's date format. It now keeps exactly the text that was sent.
- **Whole Numbers Outside A Field's Range Are Refused, Not Squeezed In**: setting a byte, signed byte, short or unsigned short field to a number it can't hold, such as 300 for a byte, stored the nearest value Unity could keep (255) and reported success. The edit now fails with a message naming the field's range and changes nothing.
- **Gemini 3 Models Work With Tools Again**: with Gemini 3.x models (e.g. Gemini 3.6 Flash), any question that made the assistant inspect your project — "What's in my currently open scene?" — failed right after the first tool call with an HTTP 400 "Function call is missing a thought_signature" error. The assistant now sends Gemini's reasoning signature back with each tool result, so investigations, suggested actions and plans run normally on Gemini 3.
- **Claude Thinking Requests No Longer Fail Mid-Investigation**: extended-thinking models (Opus 5.5, Fable 5.1) could hit a hard error partway through a multi-step tool investigation once their reasoning had to be replayed back to Claude. Reasoning is now preserved in the exact order and shape Claude requires — including steps where the reasoning has no visible text — and the plugin now recovers automatically instead of failing outright on the rare case a reasoning signature is rejected.
- **Claude's Thinking Budget Setting Works When Connecting Directly**: with no proxy configured, setting a fixed thinking budget on an older Claude model was rejected outright by the API; it's now sent in the shape Claude actually expects.
- **Temperature No Longer Conflicts With Claude Thinking**: a leftover Temperature value alongside an active thinking budget used to make Claude reject the request outright; it's now automatically omitted whenever thinking is on.
- **Claude Safety Declines Now Show A Clear Message**: when Claude's safety classifier declines a request, you now see a plain explanation instead of a confusing empty or truncated reply.
- **Gemini Cost Reporting Is Now Accurate**: Gemini's reasoning ("thinking") tokens weren't being counted toward the reported cost, undercounting spend on longer investigations.
- **Gemini Tool Investigations Are More Reliable**: tool results now carry back a piece of information Gemini expects alongside each function result, and an empty Gemini reply now explains why (e.g. it hit the output limit) instead of showing a generic "client disconnected" message.
- **OpenAI Streaming Turns No Longer Show $0 Cost**: a streamed OpenAI response's token usage wasn't being read from the right place, so accurate per-turn cost was missing for the most common request shape.
- **OpenAI Responses No Longer Leak Raw JSON Into Answers**: an unrecognized event from OpenAI's streaming API could spill raw JSON into the assistant's reply; every event type is now handled explicitly, and refusals, errors, and cut-short responses now show a proper message instead.
- **OpenAI Reasoning Models Keep Their Train Of Thought Across Tool Calls**: previously, a reasoning model (GPT-5.4 and newer) re-thought from scratch on every tool round within the same turn; its reasoning, phase, and tool-call pairing now carry forward correctly, improving consistency on multi-tool investigations.
- **Momentary Provider Outages No Longer Fail A Request Immediately**: a transient "overloaded" response from Gemini or Anthropic now retries automatically instead of surfacing as an error right away.
- **Setup Check's Model Fix Now Actually Switches Your Model**: clicking "Switch to its replacement" on the "default model no longer available" item showed "Fixed", but an open AI Familiar window kept using the old model. The replacement now becomes your selected model right away, and an open window updates to show it.
- **Long Investigations No Longer Re-Read The Same Files**: on large-context models (Claude Opus 5.5, GPT-6, Gemini 3.x), a question that read several big files could trim the earlier file contents after just a few rounds. The assistant then read them again and again, making one question cost several times more than it should. Older tool results are now trimmed only when a request takes up a real share of the model's context window; small local models still trim early.
- **Deleted Conversations Stay Deleted**: a conversation you deleted while semantic search was still indexing it in the background could reappear afterwards. Background indexing now only updates conversations that still exist.
- **Long Prompts No Longer Hide Behind The Composer Buttons**: once a prompt filled the input box, its last lines ran underneath the model picker, camera and Submit buttons, with no scrollbar to reach them, and a long line ran off the right edge instead of wrapping. Text now stops above the buttons, long lines wrap to the box width, and a scrollbar appears whenever the prompt is taller than the box.
- **Slash Commands Fill In Their Details**: picking /fix, /explain, /test, /refactor, /optimize or /scene used to drop literal placeholders like `{lastError}` or `{selection}` into your prompt. /fix now inserts the newest Console error with the line it came from, the code commands insert the script selected in the Project window (attached just like an @-mention), and /scene inserts the open scene's name and top-level objects. When there's nothing to fill in you get a plain note instead of braces, and the code commands ask you to select a script first instead of inserting an empty prompt.
- **Edits Land On The Object The Assistant Picked**: when several GameObjects shared a name (a scene full of "Enemy" objects, say), updating or adding a component, assigning a material, or saving an object as a prefab could change a *different* same-named object than the one the assistant chose and previewed. Edits now always apply to that exact object. Inside a prefab opened for editing, these edits now reach the prefab's own objects instead of failing or changing a same-named object in your scene; adding a second component of a type the object already has (a second collider, say) now puts its starting values on the new component rather than the existing one; and creating a GameObject under a parent that doesn't exist now reports an error instead of quietly placing it at the scene root.
- **Positions And Colors Set By The Assistant Now Stick**: when the assistant changed a component's position, rotation, scale, size or color — for example moving an object or tinting a Light — or created a material with a color, the action could report success while actually writing zeros or plain white (or leaving the old value in place). Those values are now applied exactly as requested.
- **Component Edits That Can't Apply Now Say So**: a value a component couldn't take (a misspelled field name, a position with only two numbers, an option the component doesn't have, an asset reference) used to report success while writing zeros, plain white or nothing at all, sometimes after renaming the object or adding the component anyway. Such an edit now fails with a message naming the field and what it accepts, and leaves the object untouched, so the assistant can correct itself. Positions and colors written as number lists, rotations copied back from what the assistant read, option names like "SolidColor", layer masks and camera viewport rectangles now apply correctly too.
- **Materials Created By The Assistant Keep Their Textures**: creating a material with a main texture silently left the texture off, and a texture file that didn't exist, a property the material doesn't support, an unreadable metallic or smoothness value, or an unknown shader (which quietly fell back to Standard) were skipped the same way while the action still reported success. The main texture is now applied, and anything the material can't take fails the action with a message naming it and listing what it accepts, before any file is created, so the assistant can correct itself.
- **Materials Created By The Assistant No Longer Turn Pink In URP And HDRP**: a material the assistant created without naming a shader always got the built-in Standard shader, which renders solid pink (magenta) in projects on the Universal or High Definition Render Pipeline — URP is the default for new Unity 6 projects — even though the action reported success. New materials now get your render pipeline's own default shader (Lit in URP and HDRP, Standard in the built-in pipeline). Metallic, smoothness, emission and normal-map values now reach the settings that shader actually uses. Before, smoothness was silently lost on URP Lit, URP switched emission back off, and HDRP Lit never got emission or normal maps. A value the chosen shader has no setting for, such as metallic on an unlit shader, now fails the action with a message naming it, before any file is created.
- **GameObject Actions Work On Unity 6000.0–6000.2 Again**: on Unity versions before 6000.3 (Unity 6.3), every assistant action that targets a GameObject — reading its details or components, updating, moving, renaming, duplicating, reparenting, selecting or deleting it, adding or removing components — failed with an error, even when the object was named by its path, and sending a prompt with a GameObject dragged into the chat could fail the same way. The plugin was calling an object-lookup function that only exists from Unity 6000.3 on; it now picks whichever lookup your Unity version has. On Unity 6000.6 and newer, where Unity changed how object ids work, finding an object by its id no longer fails either.
- **A Batch Of Actions That All Failed No Longer Counts As Done**: when the assistant ran several actions as one batch and every one of them failed, the batch still reported success, so a plan step built on it was marked completed even though nothing had changed. Such a batch now reports an error naming the first failure, and the step fails and retries like any other step that made no changes. A batch in which at least one action succeeds, and dry-run previews of a batch, work as before.
- **Creating A Scene "Without Opening It" Really Leaves It Closed**: asking the assistant to create a new scene file but keep working in your current scene left the new scene open in the Hierarchy alongside yours. The new scene is now saved and closed again, and your open scenes and your active scene stay exactly as they were.
- **Screenshots Taken In Quick Succession No Longer Replace Each Other**: two screenshots captured within the same second got the same file name in the local screenshot cache, so the second overwrote the first and the saved-file path reported for the first capture then showed the wrong picture. Every capture now gets its own file; the cache still keeps the 10 most recent.
- **A Plan Step That Reloads Your Scripts Now Completes Instead Of Looping**: when a plan step triggered a script reload (asking the assistant to recompile scripts, for example), the plan re-ran that same step after every reload, spending tokens each time, until you pressed Stop. Such a step now finishes: the reload runs once the step is saved, and the plan continues with the next step. A reload that lands in the middle of a step for any other reason halts the plan at that step with an "Interrupted by domain reload" message.
- **Play Mode Requested Inside A Batch Is Refused With Guidance**: with Allow Play Mode Control on, the assistant could request Play mode as one entry of a batch of actions. That slipped past the normal hand-off that ends the turn and saves the conversation first, and the editor entered Play mode about three seconds later, in the middle of the turn. The batch entry is now refused, and the assistant is told to request Play mode directly, as the last action of its turn.
- **Play Mode Waits Until Your Conversation Is Saved**: entering Play mode reloads the editor, so the assistant ends its turn and lets the conversation save first. A safety timer that started Play mode on its own began counting before the turn's other tool calls had finished, so a slow call in the same round could let Play mode start (and the reload hit) before the conversation was saved, losing that turn's transcript and cost. The timer now starts only once the turn has ended.
- **Play Mode Entry Belongs To The Conversation That Asked For It**: with several conversation tabs working at once, a pending Play mode entry can no longer be started or cancelled by a turn in a different tab. A second request while one is pending is declined with an explanation.
- **A Script Change With An Absolute Or `..` Path Could Be Staged Outside The Project**: a proposed file change was only checked for being non-empty, so a path like `C:/…` or `../…` could be written into the staging area outside the project before you approved anything. It is now refused up front.
- **Saving A Never-Saved Scene No Longer Opens A Blocking Dialog**: asking the assistant to save a scene that had never been saved, without giving a path, made Unity open its Save dialog and wait. The assistant is now told to supply a path.
- **Saving A Prefab Copy Into A New Folder No Longer Loses Your Edits**: Save As into a folder that didn't exist yet failed and discarded the open prefab's changes. The folder is now created first, a refused save leaves the prefab open for another try, and the result reports the path that was written.
- **CC0 Downloads Check What The Server Sends**: file names from a download list are validated before anything is downloaded (a crafted name could have climbed out of the destination folder), and the CC0 Download Root setting is validated too, including `..`. A download that can't copy any file now fails instead of reporting success, and lists the files it skipped.
- **A Refused Or Missing Change No Longer Shows As Applied**: a staged script change that couldn't be written, because it was refused or its staged file had gone, was still marked as applied in the change list. It now stays unapplied.
- **Creating Materials, Prefabs And Scenes Is Cleaner On Failure**: a failed create no longer leaves new folders behind; creating a material or prefab saves only that asset instead of every unsaved asset in the project; and a material Unity didn't actually create is reported as an error instead of success.
- **A Script Staged Earlier In A Step Is No Longer Skipped**: when a plan step created or edited a file and then ended with an editor command, the file was never applied and (in step-by-step mode) never offered for your approval, because only the step's last action was looked at. Staged files are now applied, and the approval preview shows the first staged file, whatever the step ended with.
- **Rejecting A Change In Step-By-Step Mode Fails The Step**: rejecting a step's file change (or cancelling an object selection) used to re-run the same step and ask again. It now marks the step failed and the plan moves on to the next step.
- **A Pause No Longer Turns Into A False "Interrupted" Halt**: after you approved a file change in step-by-step mode, a script reload just before the next step could halt the plan as if a request had been cut off. Pausing and skipping now clear that mark.
- **Plan-Level Applies Report Refused Files**: when a staged file can no longer be applied because the Write Scope Folders list changed while the plan ran, automatic, step-by-step and transactional plans now say so in the transcript, the approval card shows each file's real outcome, and the script refresh and compile wait run only when something was actually applied.
- **A Step With One Refused File Path Stages Nothing**: every file in a multi-file step is checked against Write Scope Folders before any is read or staged, and the retry sees the actual write-scope reason instead of a compiler prompt.
- **A Batch Preview Keeps Going Past An Action It Can't Preview**: in a dry run of a batch, an action that can't be previewed (such as recompiling scripts) used to count as a failure and stop the preview of the actions after it. It is now reported as not previewable and the rest are still checked.
- **The Project Context's Package List No Longer Freezes The Editor**: the list of installed packages that goes into the project context was read by waiting on Package Manager with no time limit, which could freeze the Editor while Package Manager was busy. It now reads the registered packages directly, with nothing to wait for. The list is the same as before: the packages your project depends on.
- **The Unity 6 API Advice No Longer Recommends A Deprecated Method**: the built-in `unity6-api-pitfalls` skill, and the assistant's coding guidelines, told it to replace `FindObjectOfType` with `FindFirstObjectByType`, which Unity 6000.4 deprecates. They now recommend `FindAnyObjectByType`, which every Unity 6 version has, and the skill says that 6000.4 also deprecates the `FindObjectsSortMode` overloads of `FindObjectsByType` in favour of a new parameterless one.

## [1.51.0] - 2026-09-13

### Added
- **Previews Before Proposals**: while analyzing your request the assistant can now dry-run scene and asset changes — it checks that the target exists, which components and fields it would touch, and reports exactly what would change, without changing anything. Recommendations and plans get noticeably more precise as a result, and the analysis turn still never mutates your project. Every scene/asset tool also accepts `dry_run: true` during plan execution, so the assistant can validate a destructive batch before running it.
- **One Ctrl+Z Per Plan Step**: every scene change a plan step makes — including anything a retry re-applied — now collapses into a single Undo entry named after the step ("AI Familiar: Step 1/3 — …"), so reverting a step is one keystroke. Cancelling a batch of tool calls mid-way no longer leaves a half-open Undo group.
- **Instant Conversation Titles**: a new conversation's tab is titled the moment you send the first prompt (derived from your message), and a few seconds later a tiny background model call refines it into a short summary — no more tabs stuck on "Untitled". If that call fails or you're offline, the derived title simply stays; it runs alongside your actual request and never delays it.
- **Pause A Running Plan**: the Executing Plan bar's pause button now genuinely pauses — execution holds once the current step finishes (the button dims to "pausing…" until it does), and the same button becomes a resume control. A pause even survives the script recompiles that plan steps can trigger. Previously that button cancelled the plan outright; stopping is now only the stop button's job.

### Changed
- **A Calmer, Easier-To-Scan Conversation**: the transcript is redesigned around a timeline. Everything the assistant does — reading files, searching, inspecting your scene — renders as a compact one-line entry on a vertical spine with a status dot (blue while running, green or red when done) and its outcome right on the line ("Found 14 files"), expandable for full details. Runs of investigation work are grouped under a small "Investigating · N tool calls" caption, your messages and the assistant's replies become clean labeled blocks with timestamps, and the only framed cards left are the ones asking for your decision — plan approvals and suggested actions — so they stand out instead of competing with a wall of boxes.

### Fixed
- **Settings Now Persist On Fresh Installs**: a 1.35.0 regression made the plugin skip creating its settings file on any project where one didn't already exist — everything you changed in Settings looked saved but silently reverted to defaults on the next script recompile or editor restart. API keys were likewise kept only in a machine-wide backup instead of their intended per-project store. Both now save properly, including on the very first run in a brand-new project.
- **No More Raw Markdown In Cards**: approving a suggested action no longer shows the step header as raw markdown ("## What I'll do…", stray `**`, table pipes). Step cards now carry a clean one-line title and render the full description as formatted markdown inside the card body — and the same treatment covers every other surface that shows model text: plan summaries, notice/error card headers, the execution rail, plan review, the plan editor's read-only view, todo items, and more.
- **Readable Tool Results**: tool cards no longer dump raw JSON cut off mid-token. Every result gets a human summary line — with natural per-tool phrasing like "Created Root/Props/Crate", "12 passed, 1 failed", or "Downloaded wooden_crate_02 from Poly Haven — 3 files, 2.3 MB" — plus a plain-language Details foldout ("Label: value" lines and bullets, file sizes as KB/MB) instead of a JSON block. Failed calls are marked in red with their error selectable for copy-paste, reopened conversations show their tool results again (history replay previously dropped them), and results saved by older versions are converted to the readable format when displayed.
- **No More Leftover Plan Card After Taking An Action**: clicking **Take action** on a suggested action no longer drops a redundant "Plan · 1 step" card into the conversation — one that appeared mid-execution still offering Approve / Regenerate / Cancel. The suggestion card and the step below it now tell the whole story. **Make a plan instead** still opens the full, editable plan card.
- **Empty "Thinking" Rows Are Gone**: a thinking row now appears only when there is reasoning to read. Blocks the model returns without readable text — encrypted ones, and every block when **Show Thinking** is off on a model whose thinking can't be switched off — no longer leave a row that expands onto an empty panel, in new conversations and reopened ones alike.
- **Tools That Take No Arguments Work Again**: calls like saving the active scene in place came back as "Error: Invalid JSON arguments" whenever the assistant invoked them the documented way — with no arguments at all. Every no-argument tool now runs normally.
- **Lists And The Text Around Them Render Correctly**: when the assistant wrote a list with blank lines between its items, some items were followed by visibly taller gaps than the rest — the list now keeps even spacing throughout. Worse, a sentence placed between two list items (a short note after step 1, say) could vanish from the reply entirely; it now shows up where it was written.

## [1.50.0] - 2026-08-23

### Added
- **Search Free CC0 Assets**: The assistant can now search Poly Haven and ambientCG's public libraries for royalty-free, no-attribution-required HDRIs, PBR textures, and 3D models straight from chat — no account or extra API key needed for either service.
- **Download CC0 Assets Into Your Project**: Once the assistant has found something worth using, it can download it, unpack it, and drop it into `Assets/CC0Assets/` (path configurable) ready to use — each download comes with a `SOURCE.txt` noting the asset name, source, author, and license. Off by default; turn it on in Settings ▸ Execution ▸ Asset Import ("Allow CC0 Asset Download"). Searching works regardless of this setting.
- **Report an Issue**: A new **Tools ▸ AI Familiar ▸ Report an Issue** menu item, plus matching links on the Settings ▸ About tab, take you straight to the public issue tracker.
- **@-Mention Picker, Rebuilt**: Typing `@` in the composer now opens a fuzzy-ranked picker across scripts, scenes, prefabs, materials, text assets, folders, and scene GameObjects, instead of a flat file list — it opens just above the composer so you can still see what you're typing, and Up/Down + Enter picks a row. You can also attach just part of a file with a line range — e.g. `@Assets/Player.cs:10-50` — instead of the whole thing; the range you're typing shows on every row of the list so you can see what a pick will attach. And you don't have to pick from the list: a hand-typed `@Player.cs:10-50` (or `@Scripts/Player.cs`) attaches on send as long as it names exactly one file; if it's ambiguous, a banner asks you to pick it from the popover instead of guessing.
- **The Assistant Can See What It Just Did**: After a scene or UI change, the assistant can take its own screenshot of the Game or Scene view to check the result before telling you it's finished — the same capability behind the manual camera button, just agent-initiated. Governed by the existing "Attach Screenshots" setting, and only engages with a vision-capable model.
- **Play Mode Control**: Ask the assistant to enter, pause, resume, step, or exit Play mode and it does so directly from chat — no confirmation card — when it needs to verify runtime behavior. Off by default — turn it on in Settings ▸ Execution ▸ Scene / Editor Tools ▸ Allow Play Mode Control (with it off, the assistant tells you which setting to enable). Entering Play mode usually reloads the editor, which ends the assistant's current turn; the conversation is saved first, and it verifies what happened and reports back once you send your next message (e.g. "what do you see? stop play mode"). Play mode is never entered from inside a multi-step plan — build first, then ask to verify.
- **UI Layout Editing**: The assistant can now set a uGUI element's anchors, pivot, position, and size directly — including all 16 of Unity's named anchor presets (top-left, stretch-all, and so on) — instead of only nudging generic component fields.
- **More Editor Awareness**: The assistant can now read Editor state (play mode, compile status, active build target), read and define project tags and layers, ping or frame a GameObject in the Scene view when selecting it, and filter or clear Console output by severity.

### Removed
- **The Deprecated Legacy Lessons System**: The old embedding-only "lessons" capture tier — already superseded by the readable Project Memory system since 1.46.2, and hidden behind a deprecated toggle since then — has been removed entirely, along with its Settings ▸ Memory section. If you still had it switched on, your existing lessons are (as before) imported once into a Project Memory session log automatically; nothing is lost.

### Fixed
- **Attached Files Now Actually Reach The Assistant**: Files you explicitly attached — via the @-mention picker, drag-and-drop, or "Add to AI Chat" — previously went nowhere under the default context setting (JIT); the assistant never saw them unless you switched to a different context mode. They're now included regardless of which context mode you use.
- **Removing an Attached File's Chip Now Actually Detaches It**: Dismissing the chip for a file you'd picked via the @-mention picker could leave the file still riding along with your next message even though its chip was gone.

## [1.49.0] - 2026-08-05

### Added
- **New Models From All Three Providers**: OpenAI's **GPT-5.6** family (Sol, Terra, Luna — Sol is the new OpenAI default), Anthropic's **Claude Opus 5** (the new overall default), **Claude Sonnet 5**, and **Claude Fable 5**, and Google's **Gemini 3.6 Flash** (the new Google default), **Gemini 3.5 Flash-Lite**, and **Gemini 3.1 Pro (Preview)**.
- **Turn Down A Proposed Plan**: the plan approval card has a **Cancel** button, and the ⚡ suggested-action card has a **Dismiss** button. Either one discards the proposal — nothing runs and nothing is sent to the model — and the conversation goes quiet until you type your next prompt. Previously every button on those cards either executed something or spent another request, so the only way out was to ignore the card. The assistant is also told you turned it down, so your next message doesn't get met with the same suggestion again.
- **Third-Party License Notices**: the package now ships a `Third-Party Notices.txt` at its root covering the bundled MIT-licensed components (Newtonsoft.Json and the Microsoft Roslyn/.NET libraries).
- **GPT-5.6 Pro Mode**: OpenAI removed the separate `-pro` model for GPT-5.6 and made it a request setting instead. The picker still offers "GPT-5.6 Sol (Pro)" as its own entry, which now requests pro mode on the base model behind the scenes.
- **Reasoning Effort Gains `xhigh` and `max`**: the two highest settings OpenAI's current models accept.

### Changed
- **Retired Models Removed From The Picker**: models the providers have shut down or scheduled for shutdown are gone — Claude Opus 4.1 (retires August 5), GPT-5 / GPT-5 Mini / GPT-5 Nano / o3 / o3-mini (December 11), and Gemini 2.5 Pro / 2.5 Flash (October 16). **If your saved model was one of these, you're moved to that same provider's recommended replacement automatically** — you will not be switched to a different provider or asked for a different API key.
- **The Whole Memory Folder Is Now Shareable**: the .gitignore rules the plugin maintains now keep all of `Assets/AiFamiliarData/Memory/` tracked — session logs included — instead of just the curated `MEMORY.md`. Your team gets the full project memory, not only the hand-edited summary. Existing projects pick this up automatically the next time the setup check runs; everything else under `AiFamiliarData` stays local as before.
- **A Quieter Console**: the plugin's internal diagnostic chatter no longer prints to the Unity console. What remains is only what's meant for you — actionable warnings, errors, and a few deliberate notices (like the once-per-update version line).
- **Documentation Compliance Pass (Asset Store)**: the README's product pitch now uses generic provider language, the embedded marketing image was removed, and the license section correctly states distribution under the Asset Store EULA with MIT-licensed third-party components (see `Third-Party Notices.txt`).
- **Reasoning Effort Now Actually Reaches The API**: the Reasoning Effort setting was previously ignored for chat requests — it was only ever applied internally. Selecting a value now affects your requests.
- **Reasoning Effort Control Shows For All GPT-5.x Models**: it was previously hidden for plain GPT-5.4 and GPT-5.5 even though both accept the setting.
- **"Screenshot Validation" Setting Is Now "Attach Screenshots"**: the old toggle did nothing at all — no code read it. It is now the real master switch for the camera button, and it defaults to on.

### Fixed
- **The Screenshot Button Now Actually Sends The Screenshot**: clicking the camera icon captured your Game/Scene view and showed a "Screenshot" chip, but the image was never attached to the request — the assistant answered as if it had seen nothing. It is now sent to the model, and the chip no longer prepends a stray `[Context: Screenshot]` line to your prompt.
- **Taking A Second Screenshot No Longer Discards It**: re-clicking the camera while a screenshot was already attached quietly dropped the new capture, leaving a chip that promised an attachment that was gone. The same fault dropped a pending screenshot when you switched conversation tabs and came back.
- **Screenshots Survive Occluded Windows**: capture read raw desktop pixels at the Game/Scene view's position, so if the AiFamiliar window (or anything else) covered it, you sent a picture of that instead. Edit-mode capture now renders the camera directly and is unaffected by what's on top — and it no longer opens a Game view you didn't ask for. Note that in edit mode a camera render excludes Screen Space - Overlay UI; enter Play mode for a true-to-screen capture of your UI.
- **The Camera Button Explains Itself**: it is disabled with a reason in its tooltip on models that can't accept images (local LLMs), and capture failures now say what actually went wrong instead of a fixed "make sure a Game or Scene view is visible".
- **Screenshots No Longer Clutter Your Project**: captures were written into `Assets/AiFamiliarData/Screenshots/`, where Unity imported each one as a texture asset. They now go to `Library/AiFamiliarCache/screenshots/`, outside the asset pipeline.
- **Corrected Context Window For Claude Opus 4.8 / 4.7**: both were reported as 200K when they actually serve 1M. The context meter was showing a small fraction of the real budget, and plan-size limits were being capped far lower than necessary.
- **Corrected Cost Estimates Across Every Provider**: pricing had drifted badly — Claude Opus was billed at $15/$75 per million tokens instead of $5/$25, Haiku at a quarter of its real rate, and every GPT-5-class model at a flat $20/$60. An unrecognized OpenAI model was priced at legacy GPT-3.5 rates, under-reporting its cost by roughly 60×.
- **Corrected Claude Opus 4.1 Model ID**: the plugin sent a wrong date suffix, which the API would have rejected.
- **Requests To Claude Opus 5 No Longer Fail**: a leftover thinking-budget value from an older model would have been sent to models that no longer accept it, producing a hard API error.
- **Saved Model Selection Can No Longer Silently Switch Providers**: if your stored model was removed by a plugin update, the main window would fall back to an OpenAI model without saying so — producing a confusing "Invalid API key format" error for users with only an Anthropic or Google key.
- **"Regenerate" No Longer Reports A Cancellation**: clicking Regenerate on a plan dropped a misleading "Execution cancelled." notice into the conversation before the new plan appeared. Nothing had been cancelled — the old plan was just being torn down to make room.
- **Turned-Down Plans Stay Gone**: if you had automatic conversation saving switched off, a plan you walked away from could come back on the next script recompile, still waiting for approval.

## [1.48.0] - 2026-07-29

### Added
- **Prefab Editing**: The assistant can now open a prefab asset, change it (add/remove components, adjust transforms, rename or restructure children), and save it back — previously only scenes could be edited this way. While a prefab is open, inspection follows it inside: the hierarchy walk can target the prefab's contents and object searches include them, so the assistant works against the real prefab instead of guessing from its serialized text.

### Changed
- **Plan Steps Now Actually Perform Scene and Prefab Work**: Previously, a plan step describing a scene or prefab change (e.g. "add a Rigidbody to the Player prefab") could be marked "✓ completed" without making any change at all — the step-execution format had no way to express scene/prefab mutations, so the assistant silently produced nothing. Steps now use the same editor tools the assistant already has for scenes and prefabs, and finish with a plain summary of what was done.
- **No-Op Steps Are Now Retried, Then Honestly Failed**: A step that makes zero changes gets one retry with corrective guidance before being reported as a real failure, instead of being falsely marked complete. A step that answers with an invented operation name is likewise rejected and re-prompted rather than being accepted as "nothing to do". Weaker or less capable local models may see more step failures than before — those failures are real; previously they were hidden.
- **Step Results Describe What Actually Happened**: Instead of a generic "Staged changes for" message (sometimes with no file name at all), a completed step now lists the editor operations performed or the file that was changed.
- **Tool Activity Now Shows During Plan Steps**: With "Show Tool Activity" enabled, plan-step execution now displays the same live tool-activity cards already shown during investigation and single actions.
- **.gitignore Protection Now Covers the Whole Plugin Data Folder**: Setup previously listed individual entries (API-keys backup, settings folder, conversations). It now excludes `Assets/AiFamiliarData/` as a whole, plus its `.meta` file, so rules, session logs, and anything else the plugin writes locally stay out of your repository too — with one deliberate exception: the curated `Memory/MEMORY.md` (and its `.meta`) stays tracked, since it's meant to be committed and shared with your team. Projects that already ran the setup will see the prompt once more, offering to update their `.gitignore`.
- Scene and prefab files referenced by a plan step are no longer inlined into the request as raw text — they're pointed to for the assistant to inspect and edit via tools instead, saving tokens on plans that touch scenes.

## [1.47.1] - 2026-07-29

### Changed
- **Clearer Preflight Input Budget tooltip**: reworded to describe what the setting does rather than naming an internal component.

## [1.47.0] - 2026-07-26

### Added
- **Live Task Checklist**: For multi-step work, the assistant now maintains a visible task checklist — a collapsible "Tasks" pane above the conversation shows each step as pending (○), in progress (▶), done (✓), or cancelled (✗), updating live while the assistant investigates or executes a plan. The checklist is saved with the conversation, survives editor recompiles, and clears automatically when older conversation turns get summarized.
- **/compact Command**: Type `/compact` (or pick it from the slash-command menu) to summarize older conversation turns on demand instead of waiting for the automatic trigger — useful before pasting something large or when the context meter runs hot. It shows progress, can be cancelled, frees an estimated token count, and also works when automatic summarization is turned off.
- **/context Command**: Type `/context` to print the context-window breakdown for this conversation into the transcript — the same numbers as the footer meter's tooltip (system prompt, tool definitions, history, current message), without sending anything to the model.
- **Post-Update Setup Check**: After you import a new version of the plugin, AI Familiar now notices the version change and runs a quick setup health scan. If anything needs attention it opens a Setup Check window listing each item with a one-click fix — missing .gitignore protection, no API key configured (when the default model isn't local), proxy mode without a URL, a saved default model that's no longer in the catalog, the deprecated lessons toggle still on, or two copies of the plugin in the project. The window also has an on-demand "Test connection" button, and the same check can be run anytime via Tools > AI Familiar > Run Setup Check. It prompts once per version, stays silent when everything passes, and steps aside when the first-run wizard is about to handle setup instead.

### Changed
- **Slash Commands Now Run on Enter**: Typing a local command like `/compact`, `/context`, or `/new-chat` and pressing Enter now executes it directly. Previously only picking from the popup worked — a typed command was sent to the AI as a chat message.
- **.gitignore Protection Now Covers Conversations and Backups**: The "Setup .gitignore Protection" button (Settings and the setup wizard) now also adds `Assets/AiFamiliarData/Conversations/*` (conversation history) and `/Backups/` (the plugin's file-backup folder at the project root) alongside the existing API-key entries, so none of it ends up in your repository. Projects that already ran the setup will see the banner again once, offering to add the new entries.
- **.gitignore Prompt Actually Appears in New Projects**: The Settings banner and setup-wizard note previously only showed when a `.git` folder sat directly at the Unity project root — so projects whose repository root is a parent folder, or projects not yet under git, were never prompted. Git detection now walks parent directories, and even with no repository at all the prompt still appears (as a gentler notice) so the exclusions are in place before your first commit. The `.gitignore` is always written at the Unity project root, which git honors from a parent repository too.

### Fixed
- **Chat Cost Was Reported as $0 for Tool-Using Turns**: Token usage from turns where the assistant investigates with tools (which is every normal question on Claude, GPT, and Gemini) was silently dropped — the footer total, per-turn cost chips, and saved conversation totals all read zero, and only plan-execution spend ever showed up. Every tool round-trip is now counted and summed correctly per turn, a turn that fails partway (e.g. a rate limit mid-investigation) still records the rounds that ran, and plan steps now report their real token usage instead of a rough text-length estimate.

## [1.46.2] - 2026-07-19

### Added
- **Project Memory**: AI Familiar now keeps a persistent, human-readable memory of your project under `Assets/AiFamiliarData/Memory/` — a curated `MEMORY.md` you can edit and commit to share with your team, plus dated session logs that capture session summaries, plan outcomes, and durable lessons automatically as part of normal conversation summarization (no extra API calls). Relevant snippets are pulled into every conversation automatically, and the assistant can search for more with two new tools, `memory_search` and `memory_get`. On by default — manage it from the new Settings ▸ Memory tab: a master toggle, knobs for what gets captured and injected, a file browser (Preview / Open / Delete), and a manual Rebuild Index button. The previous lessons system (embedding-only, no readable file) is deprecated in favor of this; turning its legacy toggle off migrates old lessons into a session log automatically.
- **Context Usage Tooltip**: Hovering the status footer's context meter now shows a breakdown of where the tokens are going for the next request — system prompt, tool definitions, conversation history, and your current message.
- **Reads Your Project's Own Rule Files**: In addition to its own Rules folder, AI Familiar now also loads `CLAUDE.md` / `AGENTS.md` / `AGENT.md` from your project root plus any `.md` files under `.cursor/rules/` or `.claude/rules/` — so instructions you already maintain for other AI coding tools apply here too. Toggle off in Settings ▸ Memory if you'd rather it didn't.

### Changed
- **Long Conversations Compact Sooner When Needed**: Alongside the existing message-count trigger, conversations now also summarize older turns when the estimated next request gets close to the model's context window (default trigger: 80% of the window, adjustable in Settings ▸ Memory), with a status notice explaining what happened.

### Fixed
- **Approval Card Icon No Longer Corrupts After Recompiles**: The "Approval required" / "Accepted" / "Rejected" card titles (and the ambient rail's blocked-state dot) used a pause glyph that Unity renders as broken blocks after a domain reload — recompiling scripts or running editor tests would corrupt the icon on already-drawn cards. They now use reload-safe glyphs (‖ / ✓ / ✗).

## [1.46.1] - 2026-07-12

### Fixed
- **Text No Longer Clipped at Card Edges**: Wrapping text in cards could overrun the card's right padding and get clipped at the window edge — affecting markdown bullet lists (including "Next Steps"), plan-card step rows, and plan-summary decision rows. The text now shrinks and wraps correctly inside the card.
- **Setup Wizard Now Appears in Every New Project**: The first-run setup wizard could fail to auto-open in a brand-new project if you had ever finished (or dismissed) it in any other project on the same machine — the "already completed" flag was stored machine-wide. It is now remembered per project, so every fresh project without a configured key gets the guided setup. Projects that already have a key are unaffected.
- **Project-Map Progress Window No Longer Sticks Around**: After generating the Project Map from Settings ▸ Project Memory, the progress dialog could stay open indefinitely (eventually relabeled "Importing assets" by Unity, with a climbing "busy for…" timer) even though generation had finished and the editor kept working normally. Progress updates queued during generation could re-open the bar after it was closed; they are now ignored once the operation completes.

## [1.46.0] - 2026-07-06

### Added
- **Light & Dark Theme Support**: The AI Familiar window and every surface it opens — settings, the onboarding wizard, the diff viewer, message bubbles, cards, and pickers — now follow Unity's Editor Theme (Preferences ▸ General ▸ Editor Theme). On the Light theme the plugin renders light-on-light-safe with dark text instead of a fixed dark panel; the Dark theme is unchanged. (Switch themes and reopen the window to apply the new theme.)
- **Clickable Links in Answers**: File references in the assistant's replies are now clickable — bare paths like `Assets/Scripts/Player.cs` (including ones in backticks), `[text](url)` links, and web URLs. Clicking a project file pings it in the Project window and opens scripts in your IDE; web links open in the browser. All reply text is now selectable, too.
- **Better Diff Viewer**: The file-diff window is now a single unified inline view (like GitHub/VS Code) instead of two unsynced side-by-side panes — added/removed/context lines in one scroll, with line numbers for both sides, +/− markers, and syntax highlighting. The line pairing uses a proper diff algorithm, so small edits in large files show tight, readable changes.
- **Tiered Settings Inspector**: Selecting the AI Familiar settings asset now shows a grouped inspector — Basic (connection, model, tool use, transparency), Behavior (gates, memory, context mode, caching), and a collapsed Tuning section for the numeric knobs and network timeouts, with a "Reset tuning to defaults" button. Nothing about how settings are stored changed.

- **Welcome Card with Starter Prompts**: New and empty conversations now open with a short welcome card explaining the three ways the assistant responds (answer / quick ⚡ action / plan — nothing changes without your approval) plus clickable starter prompts like "What's in my currently open scene?" that submit with one click. It disappears the moment the conversation has real content and never clutters saved conversations.
- **"Don't have an API key?" Setup Path**: The first-run wizard now includes a zero-cost branch — a guided free Local option (LM Studio download and model-catalog links, with guidance to pick a tool-calling-capable model, and a one-click "Use Local (free)" switch) plus per-provider key-creation links, with Google Gemini's free tier called out as the fastest no-cost cloud start. Provider help URLs throughout the wizard are now clickable buttons instead of plain text.
- **Per-Turn Cost Chip**: Each completed assistant reply now shows a small dimmed line with what that turn actually cost and its token counts (e.g. "$0.014 · 12.3k in / 800 out"), persisted with the conversation so it survives recompiles. Free (Local) turns stay chip-less.
- **One Merged Cost Total**: The footer cost now includes plan-execution spend alongside chat spend, with a tooltip breakdown ("Chat $X + Plans $Y = $Z"). Previously plan cost appeared only on the plan's summary card and the footer total silently understated real spend; conversations whose only activity was a plan showed no total at all.
- **Rate on the Asset Store**: After the 5th successfully completed plan, a one-time dismissible card asks whether you'd like to leave a review (shown once ever — dismissing or ignoring it means it never returns). A permanent **Tools ▸ AI Familiar ▸ Rate on Asset Store** menu item is always available.
- **Plain-Language Connection Errors with One-Click Recovery**: A rejected or mistyped API key now shows a clear banner ("Your ⟨provider⟩ API key was rejected. It may have been revoked or mistyped.") with an "Open Settings" button, instead of raw HTTP error JSON. Before your first prompt with a provider that has never connected successfully, a quick connection check now runs automatically and explains common failures in plain language — invalid key, out of credit, rate limited, LM Studio not reachable at the configured address, or a timeout. A rejected key during plan execution is also no longer retried pointlessly.
- **Heads-Up When a Model Can't Take Actions**: Models without live tool support (for example Local models with tool use disabled) now show a one-time notice explaining that the assistant will answer questions only, with a link to the setting that enables actions and plans. Providers whose tool phase doesn't stream (Gemini, Local) now show an "Investigating…" status during it instead of appearing frozen.

### Changed
- **Long Conversations Open Instantly**: Reopening a conversation with hundreds of entries no longer freezes the editor while every card is built. The most recent 150 entries render immediately; older ones load on demand via a "Load earlier" button at the top, streamed in the background.
- **Much Cheaper Multi-Step Claude Turns (Prompt Caching)**: Claude requests now cache the tool definitions, system prompt, and the growing conversation across the tool round-trips of a turn. Repeat rounds re-read the prior context at a fraction of the input price, and cached reads don't count against Anthropic's rate-limit budget — so long investigations are both cheaper and throttled less. The system prompt is also assembled stable-part-first so consecutive prompts reuse the cache too.
- **"Take action" Builds on the Investigation**: When the assistant recommends a change after investigating your project, executing that change now receives the investigation's findings (what was read, what was concluded) instead of starting a fresh investigation — noticeably faster and cheaper single actions.
- **Semantic Features Now Work with Claude and Gemini**: Semantic file search, documentation discovery, prior-lesson recall, and conversation memory previously did nothing unless OpenAI or a Local model was the selected chat provider — silently, while the settings hint claimed otherwise. Now Google chat uses Gemini's own embeddings (billed to your Google key), and Claude chat uses a configured OpenAI key for embeddings (clearly disclosed in Settings; never without a key you entered, and never when Enable Semantic Search is off). Adding a key now takes effect immediately, without restarting the editor.
- **Embedding Calls Are Batched**: Building the semantic file index used to send one HTTP request per file — a 500-file project meant 500+ sequential calls right after setup. Requests now go out 32 at a time, and conversation embedding saves the conversation once per batch instead of once per message.
- **Better, Cheaper Embedding Model**: Embeddings upgraded from `text-embedding-ada-002` to `text-embedding-3-small` — measurably better retrieval at roughly a fifth of the price. Existing indexes rebuild automatically (one-time, and cheap now that calls are batched). Stored plan lessons reset once, since they were recorded in the retired model's embedding space.

### Fixed
- **Tool Results No Longer Trimmed Before the Model Reads Them**: On turns where the assistant issued several tool calls at once, the transcript-trimming that keeps long turns under rate limits could remove tool results the model had not seen yet — it paid for the calls and never got the answers. Results newer than the model's last reply are now never trimmed.
- **The Assistant Can Read What It Discovers**: File discovery could surface documentation paths (`Docs/`, `Packages/`, root markdown files) that the read-file tool then refused to open, because reading was restricted to `Assets/`. Read access now covers those project-local paths (with the same traversal protections); write access is unchanged.
- **Budget-Capped Turns Can Still Recommend an Action**: Hitting the tool-roundtrip cap used to force a text-only answer even when the assistant had already identified the fix. The wrap-up round now keeps the recommend-action tool available, so you still get the one-click action card.
- **Finished Step Cards No Longer Spin Forever After a Script Recompile**: When a plan step that wrote or edited a script triggered a recompile, the transcript card for that step (and its "Compiling · apply + recompile" card) could keep showing the spinning Running badge indefinitely, even though the step had actually finished. Cause: the code that marked those cards done ran after the recompile started, and the recompile's domain reload could destroy that code before it ran. Reopening the conversation now repairs any leftover spinning cards against the plan's real, saved status before they're redrawn.
- **Rate-Limit Pacer No Longer Over-Throttles**: The client-side pacer that spaces out requests to avoid tripping Anthropic's input-token rate limit was still targeting a retired 28,000-token/minute ceiling, stalling multi-step tool turns for 40-55 seconds even on accounts with much higher limits. It now auto-detects your account's real limit from Anthropic's response headers (falling back to a much higher default before the first response arrives), and cached prompt reads no longer count against its budget. The console notice for an active pacing delay also now appears once per wait instead of once per second. Existing settings migrate automatically — no action needed.
- **Icons No Longer Distort After a Script Recompile**: After a domain reload, several window icons could render corrupted — the settings gear squashed into a blob, the plan rail's pause/stop buttons going blank, and occasional giant glyph artifacts overlapping the tab strip. Cause: these were Unicode symbols served by the OS emoji fallback font, whose glyph atlas breaks on reload. The gear is now Unity's built-in settings icon, pause/stop are drawn as plain shapes, and the state-badge symbols were moved to reload-safe text glyphs.
- **Plans No Longer Get Stuck After a Script Recompile**: When a plan step created or edited a script, the resulting recompile could restore the plan into its pre-approval state — the step counter reset and execution silently never resumed. Three fixes land together: the plan's "executing" status is now written to disk the moment you approve (and plan-state saves are no longer skipped when conversation auto-save is off); after a recompile the restore keeps whichever snapshot is further along instead of blindly trusting the disk copy, repairing the stale one in place; and the restore no longer saves its own half-loaded state back over the good copy. Interrupted mid-call steps still halt safely for an explicit retry/skip/abort, and cancelled plans still stay cancelled.
- **`run_tests` Tool Actually Filters and Reports Failures**: The AI's `run_tests` tool documented substring filtering but performed exact-name matching — a natural filter like "RateLimitPacer" silently ran zero tests. Filters now match substrings of test full names as documented. Failed tests now return their assertion message and the first stack-trace line (previously only the test name), and a run that matches zero tests says so explicitly instead of reporting an empty success.
- **Silently Dropped Status Messages**: Several notifications were routed through a retired renderer and never appeared anywhere. Most visibly, clicking the attach-screenshot button with no Game or Scene view open did nothing at all — it now shows a warning banner explaining what to do. Cancelling a plan and a transactional plan failing ("rolled back") now leave a permanent card in the conversation transcript instead of vanishing, so you can still see what happened after switching tabs or a recompile.

## [1.45.0] - 2026-07-02

### Added
- **Watch the Assistant Think and Work**: For Claude models, the assistant's reasoning now streams into dimmed, collapsible "thinking" cards, and every tool it runs shows a live activity card — so you can follow the investigation in real time instead of waiting on a spinner. Both are on by default and toggleable under Settings ▸ Keys ▸ Transcript Transparency. Showing thinking changes only visibility, not billing.
- **Adjustable Tool Budget with Graceful Wrap-Up**: The number of tool round-trips the assistant may use per turn is now configurable (Settings ▸ Execution ▸ Network Tuning, default 16). Hitting the cap no longer fails the turn — the assistant is asked to wrap up with a best-effort answer from what it has already gathered.

### Changed
- **One Unified Assistant — no more Chat / Agent / Multi-Step modes**: The mode toggle is gone. Just type what you want; the assistant investigates your project with read-only tools first, then responds one of three ways — and nothing is changed until you click a button:
  - **Answer** — for questions and explanations: a normal reply, nothing to approve.
  - **Direct action** — for a small, single change: a lightweight card with **Take action** (applies it, then you accept or reject the diff) and **Make a plan instead**.
  - **Plan** — for multi-step work: the familiar plan card with **Approve / Revise / Reject**.
  - **Clarifying question** — when your request is ambiguous, the assistant asks one question with clickable option buttons instead of guessing; your pick re-runs the analysis.
- **Native Tool-Use for Local LLMs**: Local (LM Studio) models can now use live tools — read files, inspect the scene, recommend actions and plans — just like the cloud providers. Enable **Use Native Tools for Local** in Settings ▸ Execution. Requires a local model that supports function-calling (e.g. Qwen, Llama 3.1).
- **Chronological Transcript Log**: When the assistant investigates using multiple tool calls, its narration now appears as a true timeline — a bit of reasoning, then the tool cards for what it just did, then the next bit of reasoning — instead of one long reply dumped at the end. Reopening a past conversation replays the same interleaved order.
- **Friendly Tool Names in Activity Cards**: Tool-activity cards and the status rail now show plain-language labels ("Reading file", "Searching", "Updating component") with a category icon, instead of raw tool names like `read_file` or `get_scene_hierarchy`.
- **Thinking Cards Stay Open**: Extended-thinking cards no longer auto-collapse once the model finishes reasoning — the reasoning stays visible until you collapse it yourself via the card's chevron.
- **Flat, Selectable Prompt Bubbles**: Your own messages in the transcript now render as a single flat color instead of a bubble-within-a-bubble, while remaining fully selectable text.

### Fixed
- **Staged Changes Survive Mid-Commit Recompiles**: A script recompile that landed while a transactional plan's file changes were being committed could orphan staging files or leak a stale pending-changes list into the next plan. Commit cleanup now completes before the reload can interrupt it, leftovers from an interrupted run self-heal with a warning banner, and a re-apply after a reload can no longer overwrite the original backups.
- **Stray Tool Cards No Longer Appear in Conversations**: Tool-activity cards from background work (including one run's cards bleeding into every open conversation, and cards emitted by internal test runs) no longer pollute your open conversations or replay after a recompile.

## [1.44.0] - 2026-06-26

### Added
- **First-Run Setup Wizard**: The first time you open AI Familiar without an API key configured, a setup wizard now opens automatically and gets you started in three steps — pick your provider (OpenAI, Anthropic, Google, or Local), paste your API key (or set a Local base URL), and click **Test Connection** to confirm it reaches the provider — then **Get started** drops you straight into chat with that provider's default model selected. You can reopen it any time via **Tools ▸ AI Familiar ▸ Setup Wizard** or the **Run setup wizard** button in Settings ▸ Keys.
- **Import Assets from Your Local Asset Store Cache**: When native tool-use is enabled, the AI can now list and import `.unitypackage` files you have already downloaded from the Unity Asset Store — no scripting required.
  - **List downloaded packages**: the AI calls `list_downloaded_asset_packages` to scan your local Asset Store download cache and show package names, publishers, categories, sizes, and modification times. If a package you need isn't there, the AI will give you a direct Asset Store search link and ask you to Download it via Package Manager ▸ My Assets, then re-scan.
  - **Import a package**: `import_asset_package` triggers Unity's own import-selection dialog (the standard approval step). After import, the AI uses `list_files` / `find_files_semantic` to locate the new content and can place it in the scene via `add_asset_to_scene`.
  - **Silent import** (advanced): `import_asset_package(interactive:false)` skips the dialog and requires the new **Allow Silent Asset Import** toggle in Settings ▸ Execution ▸ Asset Import (default off). Silent import is irreversible — not Undo-tracked. Packages containing scripts will trigger a domain reload after import.
  - Security: only packages inside a recognized Asset Store cache directory may be imported — the tool refuses arbitrary disk paths.

### Changed
- **Simpler Settings for New Users**: The Settings window now shows only the **Keys**, **Models**, and **About** tabs by default. The advanced tabs (**Context**, **Conversations**, **Execution**, **Project Memory**) are revealed by a **Show advanced settings** toggle at the top of the window — so first-time setup isn't overwhelming, while every option stays one click away.
- **Menu Execution Toggle in Settings**: The **Allow Menu Execution** setting (which gates the `execute_menu_item` tool) can now be toggled from Settings ▸ Execution ▸ Scene / Editor Tools, instead of only by editing the settings asset in the Inspector. Still off by default.

## [1.43.0] - 2026-06-06

### Added
- **Google Gemini Models**: Google is now a fully functional provider. Pick **Google** in the model picker and choose **Gemini 3.5 Flash** (default), **Gemini 2.5 Pro**, **Gemini 2.5 Flash**, or **Gemini 3.1 Flash-Lite**. Enter a Google AI Studio API key in Settings ▸ Keys (**Google Gemini API Key**) and use Gemini across Chat, Agent, and Multi-Step modes — including **native tool-calling** (live `read_file` / scene / project tools), with accurate token + cost tracking in the status footer.
  - Connects directly to Google's **OpenAI-compatible** endpoint — no proxy/Lambda needed (Gemini is always direct).
  - Native tool-use uses the Chat-Completions `tool_calls` format, collected from the (non-streaming) response for deterministic dispatch.
  - Gemini embeddings are not wired yet, so semantic file search is skipped while Gemini is your selected provider — select OpenAI (or a Local LLM) as your provider if you want semantic search (see "Embeddings Follow Your Selected Provider" under Changed).
- **Claude Opus 4.8**: Anthropic's latest Opus model (`claude-opus-4-8`) is now available and is the new default model. It supports adaptive thinking (like Opus 4.7), a 200K context window, and native tool-use. Opus 4.7 / 4.5 / 4.1, Sonnet 4.6, and Haiku 4.5 all remain selectable; existing saved selections are unaffected.
- **Provider-First Model Picker**: Instead of one long flat list of every model, the picker now groups models by provider — pick **Anthropic**, **OpenAI**, **Google**, or **Local (LM Studio)** first, then choose from only that provider's models. The model selector is a button at the bottom-left of the prompt box that opens provider tabs + the filtered model list; the Settings ▸ Models ▸ Default Model picker is provider-first too. **Google** is fully wired (see the Google Gemini entry above).
- **Direct API Connection (No Proxy Required)**: Claude and OpenAI cloud requests can now go direct to the provider — no AWS Lambda deployment needed. Enter your API key in Settings ▸ Keys and start using the plugin immediately. Local LLMs were already direct.
  - New **Connection Mode** setting (Settings ▸ Proxy Configuration): `Auto` (default) — goes direct when no Proxy URL is set, otherwise uses the configured proxy, so existing proxy deployments keep working with zero changes; `Direct` — always bypass the proxy even if one is configured; `Proxy` — always route through the Lambda (server-side key custody / self-hosted backstop).
  - OpenAI direct path includes the full Chat → Responses API request reshaping that was previously handled by the Lambda, implemented in a new `OpenAIResponsesRequestBuilder`.
  - **Important**: going direct removes the Lambda's 15-minute execution ceiling — long-running requests (extended thinking, large plans) now run as long as needed, constrained only by the stream-idle timeout.
  - **Test Connection** button in Settings ▸ Keys sends a minimal probe through the actual request path and shows a green/red result.
- **Live Cost & Token Display**: The status footer now shows real token usage and cost actuals (`$x · Nk tok`) for every chat/agent streaming turn, with a per-turn breakdown in the tooltip. Costs persist across sessions and tab switches.
  - New `ConversationCostTracker` correctly MAX-merges token counts across Anthropic's split `message_start`/`message_delta` callbacks, avoiding both double-counting and the naive last-wins zero-input bug.
  - Cache-aware pricing via `TokenEstimator.CostFromUsage`: Anthropic cache-read tokens priced at ~0.10× the input rate, cache-write at ~1.25×. OpenAI and Local billed at the standard flat rates.
  - Five new fields persisted on `Conversation`: `cumulativeInputTokens`, `cumulativeOutputTokens`, `cumulativeCacheReadTokens`, `cumulativeCacheWriteTokens`, and `cumulativeCostUsd` — restored when a tab is reopened.
  - Multi-Step mode cost accounting is unchanged (reported via `ExecutionSummary.estimatedCost`); these two sources are disjoint and never double-counted.
- **Tier-Aware Rate-Limit Budget**: `RateLimitPacer` now auto-detects your Anthropic tier from the `anthropic-ratelimit-input-tokens-limit` response header on successful Claude responses (90% of the header value is used as the effective budget). Manual `rateLimitBudgetTpm` override still wins when set; falls back to the 28,000 default when neither is available. The `rateLimitBudgetTpm` tooltip documents the `0 = auto-detect` behavior.
- **About Tab in Settings**: A new **About** tab in the Settings window shows the installed plugin version (plus package ID, author, and Unity compatibility), so it's easy to confirm which version you're running for support and bug reports. The version resolves correctly whether installed via UPM, `.unitypackage`, or run from source.
- **Drag-and-Drop References**: Drag GameObjects from the Hierarchy or files/assets from the Project window directly onto the chat composer to attach them as references for your next message. Attached items appear as removable chips with a shared "Clear all" button, and a drop overlay guides you while dragging. Text files are inlined as context; GameObjects are resolved at send time, so they survive renames and moves.

### Changed
- **Embeddings Follow Your Selected Provider**: Semantic search now uses only your selected provider's embedding API instead of silently falling back to OpenAI. On Claude or Gemini (which don't expose an embeddings API) semantic search is skipped cleanly rather than making surprise OpenAI calls — so a stale or invalid OpenAI key no longer triggers repeated 401 auth errors while you're using another provider. OpenAI and Local LLM users are unaffected.

### Fixed
- **Plugin Now Loads When Imported Into a New Project**: The packaged plugin previously failed to load on import — Unity reported `Unable to resolve reference 'Microsoft.CodeAnalysis.CSharp'` (and `Microsoft.CodeAnalysis`) and disabled the entire assembly. The build now bundles the Roslyn assemblies that the C# code-analysis features depend on — `Microsoft.CodeAnalysis`, `Microsoft.CodeAnalysis.CSharp`, and the `System.*` assemblies they load at runtime — under `Editor/Roslyn/`, so both the UPM package and the `.unitypackage` import and load cleanly with no manual steps.
- **Agent-Mode Answers Render as Text, Not Raw JSON**: When Agent mode answered a question directly ("no plan needed"), the reply could appear as a raw JSON action object (`{"action":"comment_only","comment":"..."}`) instead of the formatted answer — both live and, after a reload or reopening the conversation from History. Agent-mode replies are now parsed into their human-readable text everywhere, and the formatted result is persisted so it survives a project reload or history reopen.
- **Fresh Chat on Editor Launch**: AI Familiar now opens a clean, empty conversation each time you start the Unity Editor instead of auto-restoring your last chat. (Recompiling/domain reloads still preserve your in-progress conversation — only a full editor restart starts fresh.) An existing empty chat is reused when available, so blank tabs don't accumulate.
- **Cancelled Plans No Longer Re-Run on Reload**: Cancelling a multi-step plan now persists correctly, so the cancelled plan is no longer recovered and re-executed after every domain reload — which previously could re-trigger background embedding work (and 401 spam against an invalid OpenAI key).

## [1.42.0] - 2026-05-31

Close-out of deferred backlog items: configurable request timeouts, code-block syntax highlighting, and reliability/test polish.

### Added
- **Configurable Request Timeouts** (`Settings > Execution > Network Tuning`): two new fields — **HTTP Timeout** (default 10 min) for plan generation and chat, and **Step Execution Timeout** (default 3 min) for individual multi-step requests, each 1–15 minutes. They bound the time to *receive the first response* (header fetch); the streaming generation itself is still governed by the separate Stream-Idle Timeout, so changing them can never cut off a healthy in-progress response. A request that exceeds the timeout now reports an actionable error pointing at the setting.
- **Syntax Highlighting in Code Blocks**: generated code blocks for C#, JavaScript/TypeScript, JSON, and shell now render with colored keywords, strings, comments, and numbers (previously plain monospace). Other languages fall back to plain text. Code blocks are now colorized read-only text — use the existing **Copy** / **Save** buttons to extract code.

### Changed
- **Error Banner No Longer Loses Stacked Notifications**: when a new banner replaces one that is still showing (e.g. during cascading failures), the previous message is carried over as a compact "(also: …)" prefix instead of vanishing silently. The banner also keeps the higher severity's color and dismissal behavior when a lower-severity message overwrites a still-shown error.

## [1.41.0] - 2026-05-31

### Added
- **Four New JIT Discovery Tools**: When native tool-use is enabled, the AI can now locate project content on demand without receiving a preloaded dump:
  - `list_files(glob, max)` — enumerate any files in the project matching a glob pattern (e.g. `Assets/**/*.unity`, `Docs/**/*.md`). Returns paths only; pair with `read_file` for content. Default 200 results, hard cap 1000. Excludes Library/Temp/.git/meta files automatically.
  - `find_files_semantic(query, top_k, kind)` — semantic search using the project's embedding index. Natural-language queries ("where is the audio mixer code?") match files by meaning, not just keywords. Optional `kind` filter: `script`, `doc`, or `any`. Returns `indexReady: false` when the index is still building so the AI falls back to `grep`/`list_files` gracefully.
  - `list_scenes()` — lists every `.unity` scene asset in the project with its build-settings index and current load state. Useful before calling `load_scene`.
  - `get_scene_hierarchy(scene_path?, root_path?, depth, max_nodes, include_components)` — walks a loaded scene's GameObject tree at a configurable depth (default 3, max 2000 nodes). Pass `root_path` to page into a deep subtree. Returns an error with guidance when the scene is not loaded.
- **Documentation Files in Semantic Search** (`Settings > Documentation Indexing > Index Documentation Files`, default on): `*.md` and `*.txt` files across the entire repo are now indexed alongside C# class outlines, making documentation discoverable via `find_files_semantic`. Disable if your project has large auto-generated doc trees you don't want indexed.
- **Cross-Scene Workflow Protocol**: A new built-in protocol in the system prompt teaches the AI the correct save → load → map → mutate → save sequence when working across multiple scenes. Only active when native tools are enabled.

### Changed
- **`AutoContextMode` "Lazy" renamed to "JIT"**: The option previously labelled "Lazy" is now labelled "JIT" (Just-In-Time) in Settings. The underlying value is unchanged — your existing saved settings migrate automatically with no action required.
- **Default context mode changed from Balanced to JIT**: New installs now default to JIT, which sends no file content upfront and lets the AI fetch what it needs via tools. This is the most effective mode for staying under Anthropic's tier-1 rate limit. If you have an existing project your saved mode is preserved.
- **Scene hierarchy snapshot in system prompt shrunk to roots only**: The `<SCENE_HIERARCHY>` block injected into the prompt is now roots-only with child and component counts (previously 2 levels / up to 200 lines). The AI uses `get_scene_hierarchy` to drill deeper when needed, saving roughly 1–2k tokens per request.
- **Tool roster summary in system prompt trimmed**: The per-tool enumeration inside the system prompt is replaced by a 2-line primer. The full tool schemas already travel in `request.tools`.
- **Tool-result elision tightened**: Old `tool_result` payloads are now replaced with an elision marker at 8,000 characters of accumulated content (previously 12,000). The number of recent results kept intact increased from 2 to 3, giving the AI a wider working memory at the tighter threshold.
- **Targeted requests skip expensive file retrieval**: When native tools are active and your message names a specific file, the keyword+semantic retrieval pass in the prompt builder is skipped — the AI fetches the file directly via `read_file`. Saves roughly 1–3k tokens on file-specific requests.

## [1.40.2] - 2026-05-31

T3.5 polish bundle — closes the deferred follow-ups from 1.40.0 and fixes two test infrastructure bugs that caused flaky failures on first run after C# changes.

### Fixed
- **Test Suite No Longer Stuck After a Crash**: `StepExecutorTests` used to leak an empty OpenAI API key into the global `EditorPrefs` if it crashed mid-test. Subsequent test runs failed with `api_key_missing` until the user manually re-entered the key in Settings. The fixture now snapshots the user's real EditorPref state at `[OneTimeSetUp]`, pins a known test value per `[SetUp]`, writes the empty test value directly to EditorPrefs (no longer via `SetApiKey`), and restores the original state at fixture exit even if any test throws.
- **Test Fixtures No Longer Race the Compiler**: `RateLimitPacerTests` and `RequestFactoryPromptCachingTests` now use the shared `TestHelpers.EnsureSettingsAvailableOrIgnore()` guard — when Unity is mid-compile and `AiFamiliarSettings.Instance` returns null, tests `Assert.Ignore` cleanly rather than throwing `NullReferenceException`. Extends the 1.39.1 fix that already covered `ConversationManagerTests` and `ProxyClientNetworkTuningTests`.
- **Agent-Mode Chat With Tools Could Write Empty Responses**: When the LLM finished the native-tool turn loop with only `tool_use` blocks (no JSON action body), the agent-mode chat path silently wrote an empty assistant message. Step execution had the same bug and shipped a workaround in 1.40.0; that workaround is now extracted into a shared helper (`NativeToolTurnLoop.EnsureJsonFinalizationAsync`) and reused by `ExecuteChatMode` when `_isAgentMode` is true. Non-agent chat is unchanged — free text without JSON has always been fine there.
- **`run_tests` / `add_package` Defensive Against Thread-Pool Continuations**: Both tools previously assumed the caller arrived on Unity's main thread. They now detect off-thread invocation via `EditorMainThreadDispatcher.IsOnMainThread` and hop to the main thread for the synchronous Unity API calls (`TestRunnerApi.Execute`, `ScriptableObject.CreateInstance`, `Client.Add`, callback registration, cleanup). The polling sections (`Task.WhenAny` / `Task.Delay`) stay thread-agnostic. The main-thread fast-path keeps zero overhead in the typical chat / plan / step-execution caller path.

### Changed
- **Truncation Marker In `get_gameobject` / `get_components` Output**: The `_truncated` sentinel was previously embedded as a JObject inside the `components` array, which the LLM occasionally treated as a real component. It now appears as sibling fields on the parent object (`componentsTruncated: true`, `componentsOmitted: N`, `componentsCap: 30`) so the array is homogeneous.
- **System Prompt — SHAPE-B References Removed When Tools Are Active**: The capability block (`SystemPrompts.ToolCallingInstructionsWithTools`) used to tell the model "prefer tools over SHAPE B missing_files". With native tools active, SHAPE B is moot — the model should just call `read_file`. References removed; the no-tools fallback prompt (`ToolCallingInstructions`) keeps its SHAPE-B guidance unchanged.
- **`PathResolver.Walk` Is Allocation-Free**: Tree-walking for hierarchy-path lookups used to allocate a string on every visited node via `sb.ToString()`. Now compares char-by-char against the target path. No behavior change; pure perf cleanup on large scenes.

## [1.40.1] - 2026-05-25

### Fixed
- **`editor_command` Step With `save_scene` No Longer Errors Out**: When native tools are active, the model sometimes emits a step with `action: editor_command, command_data.command_type: save_scene` instead of calling the native `save_scene` tool — the legacy dispatcher rejected this with `"Unknown command type: save_scene"`. Added a defensive bridge in `SceneOps.ExecuteCommand` so the legacy path saves the active scene in place when this happens. Save As (with an explicit path) still requires the native `save_scene` tool, which exposes `path` and `target_scene_path` arguments. New `SceneOpsSaveSceneTests` regression test included.
- **Multi-Step Plans No Longer Stall Forever After a Mid-Run Domain Reload**: A two-step plan whose Step 1 modified a C# file (triggering Unity assembly reload) would have its state correctly persisted and restored, but Step 2 never executed — the plan sat in `Executing` forever. Root cause was a delay-call ordering race in `AiFamiliarWindow.CreateGUI`: the post-reload resume check (`OnDelayedResumeCheck`) was registered against `EditorApplication.delayCall` *before* `LoadInitialConversation`, so on the same tick it fired first against the bootstrap orchestrator's default `Idle` state and silently no-op'd; by the time `LoadInitialConversation` restored `State=Executing, StepIndex=1`, nothing else triggered the resume. Resume is now driven from `OnConversationLoaded` after `RestoreExecutionPlanState`, which also fixes the related case where switching tabs to a conversation with a mid-flight plan didn't kick off `ResumeExecutionAsync`. Safe against duplicate loops via the existing `_isExecuting` guard in `AgentExecutionController.ResumeExecutionAsync` and the existing `HaltedOnFailure` short-circuit in `CheckAndResumeExecution`. New `DomainReloadResumeTests` locks in the contract.
- **No More Duplicate GameObjects When the LLM Adds a Child to a Populated Parent**: On an existing scene, asking the AI to "add a SelectButton to the UI panel" sometimes produced a *second* `SelectButton` sibling of an existing one. Root cause was a three-way gap: (1) `create_gameobject` had no parent-local duplicate check at the native-tool layer; (2) the only existing guard in `SceneOps.cs` was scene-*global*, so creating a same-named object under a different parent silently converted to a modify on the wrong target; (3) the LLM couldn't see what was already there — `AppendSceneHierarchy` walks only 2 levels and `get_gameobject` returned `childCount` but not child names. Fix: new `SiblingGuard` helper wires into `CreateGameObjectTool` and `AddAssetToSceneTool` and refuses the call with `error_code: "duplicate_sibling"` + `existing_path` + `existing_instance_id` when a child with the same name (case-insensitive) already exists under the target parent — pointing the LLM to `update_gameobject` instead. `get_gameobject` now takes `include_children: true` and returns up to 50 direct children (name, instance_id, active, childCount). The legacy `SceneOps` guard is tightened to parent-local. System prompts gained an explicit pre-flight rule. 9 new regression tests in `Phase1SceneToolsTests` and `Phase2MutationToolsTests`.
- **API Keys No Longer Disappear After a Unity Reimport All / Library Wipe**: `APIKeysConfig.Load()` had an ordering bug — when `Library/AiFamiliarCache/api_keys.json` was missing it saved an *empty* config to disk **before** the EditorPrefs-recovery step ran. So any operation that wiped `Library/` (Reimport All, build scripts, manual clean) left the cache file permanently zeroed even though EditorPrefs still held the user's keys. The in-memory singleton recovered, but next session the cycle repeated. Reordered: EditorPrefs recovery now runs before Save, and the file is re-written when recovery happens so the fix sticks. `Save` is also now atomic (write to `.tmp`, then `File.Replace` / `File.Move`) so a crash mid-write can no longer produce a truncated file, and `Save(null)` is now a guarded no-op. New `APIKeysConfigStorageTests` regression test.

## [1.40.0] - 2026-05-25

The big add this release: the AI can now inspect and modify the Unity Editor and the active scene directly via native tool-use — in Chat, Multi-Step planning, AND Multi-Step execution. Before, asking "what's on the Player object?" got back "I can't access the scene from here." Now it calls a tool, looks, and answers.

### Added
- **Editor & Scene Tool Surface (33 New Tools)**: When native tool-use is enabled (Settings ▸ Native Tool Use, default on, requires Claude or GPT-5.x), the LLM can call the following directly in Chat, Multi-Step planning, and Multi-Step execution:
  - **Inspect**: `get_scene_info` (active + additively loaded scenes), `find_gameobjects` (by name / tag / layer / component), `get_gameobject` (full snapshot including transform + components, with optional serialized field values), `get_components`, `select_gameobject`, `get_material_info`, `send_console_log`, `recompile_scripts`.
  - **Mutate (Unity Undo-tracked)**: `create_gameobject`, `update_gameobject`, `delete_gameobject`, `duplicate_gameobject`, `reparent_gameobject`, `set_transform_gameobject` (with `move_gameobject` / `rotate_gameobject` / `scale_gameobject` thin wrappers), `add_component`, `remove_component`, `update_component`, `create_material`, `assign_material`, `modify_material`, `create_prefab`, `add_asset_to_scene`, `create_scene`, `load_scene`, `save_scene`, `unload_scene`, `batch_execute` (atomic Undo group for multi-tool sequences), `run_tests`, `add_package`.
  - **Gated**: `execute_menu_item` — disabled by default behind the new **Allow Menu Execution** toggle (Settings ▸ Scene/Editor Tools). Menu items can enter Play Mode and trigger Build, so this requires explicit opt-in.
- **macOS ⌘ Shortcuts**: The Ctrl-based shortcuts (`Ctrl+Enter` to send, `Ctrl+K` for new conversation, `Ctrl+H` for history) now also accept ⌘ on macOS. Hint labels show the correct platform glyph.

### Fixed
- **"I Can't Access the Scene From The Planning Step"**: The system-prompt capability block no longer tells the LLM it has zero tool access — it enumerates the live tool roster when native tool-use is active. Models were declining scene questions because they trusted that statement; they now reach for `find_gameobjects` / `get_gameobject` instead.
- **Step Execution No Longer Empties Out When the Model Stops on Tool Calls**: A model that finished the native-tool turn loop without emitting any JSON would leave step execution with an empty response and a "No JSON found in response" parse error. Step execution now detects that case and sends one tool-free follow-up round explicitly asking for the step's JSON action object, recovering the workflow without losing the prior tool context.
- **Obfuscated Package Builds Lost JSON Keys**: Four call sites that built ad-hoc request and log objects via anonymous types serialized to wire JSON with renamed keys after the package's obfuscation pass — surfacing as Anthropic 400 `tool_choice.type: Field required` errors and a crash in the proxy's redacted-system log. Switched to literal-key serialization and added a build-time skip rule so the regression class fails the build instead of user-side. Affects packaged Asset Store builds; source-import users were unaffected.

## [1.39.1] - 2026-05-25

Close-the-loop patch — finishes the error-surfacing work from 1.39.0 on the failure path.

### Fixed
- **Failed Plans No Longer Orphan Staged Files Silently**: When a transactional plan fails hard and the rollback can't clean up staged files, the error banner now points you at `Library/AiFamiliarCache/staging/` instead of leaving the files there with no signal. Matches the existing cancel-time behavior.
- **Error Banner Crash-Safe After Window Close**: The banner now properly clears its internal references on dispose, so UI updates queued just before the window closes are dropped cleanly instead of writing to a detached element.

### Added
- **Local LLM Tool-Use Override**: New **Allow for Local LLM** checkbox under Settings ▸ Execution ▸ Native Tool Use lets you opt your LM Studio model into the native-tool turn loop. Default off — enable only after confirming your model emits clean function-call output.

### Changed
- **Project Memory Faster on `.cs` Rename/Delete**: Paths in stored lessons are now pre-normalized at write-time, so the cleanup pass on script renames/deletes does simple string compares instead of normalizing every path on every check. Behavior unchanged; existing cache files are forward-compatible.

## [1.39.0] - 2026-05-04

### Added
- **Error Banner**: A severity-tinted banner just under the toolbar surfaces errors that previously only hit the console. Info (blue) auto-dismisses after 6 s, Warning (amber) after 12 s, Error (red) stays until dismissed. Actionable errors carry an inline **Try again** button — for example, a failed conversation-restore offers one-click retry.
- **Embedding-Build Progress and Cancel**: When AI Familiar builds class-outline embeddings in the background, the status footer now shows a live `Embedding X/Y files (Z%)` label and a Cancel button. A regression where a previous cancel would brick later rebuilds is also fixed. Requires an embedding provider (OpenAI key) — the bar is hidden otherwise.
- **Network Tuning (Settings ▸ Execution)**: Three previously-hardcoded `ProxyClient` constants are now editable: **Max Rate-Limit Retries** (default 4), **Retry Cap** (default 75 s), **Stream-Idle Timeout** (default 300 s). Changes take effect on the next request.

### Fixed
- **Conversation Restore Failures No Longer Start a Blank Session**: A failed restore now shows the error banner with a Retry button and leaves the UI ready, instead of silently dropping you into an empty conversation.
- **Stale Apply/Revert Buttons After Approval-Card Failure**: Approval-card sync failures now surface through the error banner instead of leaving per-file Apply/Revert buttons in a permanently broken state.
- **Project Memory Stale Paths After `.cs` Rename/Delete**: Lessons now drop or rewrite their file references when scripts are renamed or deleted, so prior-lesson retrieval doesn't get polluted with paths that no longer exist.

## [1.38.0] - 2026-04-30

### Added
- **Conversation Tabs**: Browser/IDE-style tab strip above the output area for switching between open conversations in both Chat and Agent modes. Tabs sit just under the toolbar and above the status and execution rails. Each tab shows the conversation title, an active-state highlight, a busy dot during streaming or plan execution, a close button, and there's a trailing **+** to start a new conversation. Up to 10 tabs are kept open at once; the least-recently-focused is evicted when exceeded. Tabs persist across domain reloads (`[SerializeField]`) and Unity restarts (`EditorPrefs`); History sidebar selections auto-pin as tabs. Streaming chats pin to the originating tab so deltas, completions, and errors land on the conversation that initiated the request even if you've switched away. The execution rail aligns with the *active* tab's plan state, so an in-flight plan in tab A no longer bleeds an "Executing Plan" label into tab B.

### Changed
- **Lambda Proxy Rewritten in Node.js 20 with End-to-End Streaming**: The AWS Lambda proxy (in the package's `Proxy/` folder) was rewritten from Python (`lambda_function.py`) to Node.js 20 (`index.mjs`) using `awslambda.streamifyResponse`. The previous Python handler called `urlopen().read()` which buffered the entire upstream response before returning to API Gateway, defeating end-to-end streaming and causing 504 Gateway Timeout errors on slow models (GPT-5-pro, o3, Opus extended-thinking). The new handler pipes upstream chunks straight to the client. Provider routing (OpenAI Responses API / Anthropic Messages API), `Authorization`/`X-API-Key` validation, OpenAI Chat→Responses message-to-input conversion, native tool-use forwarding, and CORS behavior are preserved verbatim. The SAM template (`template.yaml`) now provisions both endpoints from one stack: the existing **Lambda Function URL** with `InvokeMode: RESPONSE_STREAM`, and a new **API Gateway REST API** with `ResponseTransferMode: STREAM` (the Response Streaming feature launched 2025-11-19). Both endpoints support 15-minute request timeouts. **Migration**: redeploy with `sam build && sam deploy` from the Proxy folder. The REST API endpoint type must be `REGIONAL` (not Edge-optimized — its 30s idle timeout would cut off slow reasoning models). Existing client needs no changes — it already streams and tolerates `:` SSE keep-alives. See `PROXY_SETUP_GUIDE.md` and `TROUBLESHOOTING_502.md`.

### Fixed
- **Truncated Responses After Switching to a Large-Output Model**: `RequestFactory.CreateSuggestRequest` only capped `max_tokens` at the per-model ceiling but never raised a stale low value. Switching from Claude Haiku to GPT-5.5 or Claude Opus 4.7 left the old 8192 in place, causing the OpenAI Responses API to return `status: "incomplete"` with `incomplete_details.reason: "max_output_tokens"`. A new per-model `RecommendedMaxOutputTokens` field in `ModelCapabilities` supplies a floor; `CreateSuggestRequest` now raises `maxTokens` to that floor before applying the ceiling cap. Recommended values: GPT-5.5 / 5.5-pro → 32,768; GPT-5.4 family / GPT-5 family → 16,384; Claude Opus 4.7 / 4.5 / 4.1 / Sonnet 4.6 → 65,536; Claude Haiku 4.5 → 16,384; O3 / O3-mini / LM Studio → unchanged at 8,192. `ModelSelector` defaults realigned to match.
- **OpenAI Replays Failing with `'input_text'` Error**: After the Node.js Lambda rewrite, conversations with replayed assistant turns (multi-step plan step 2+, follow-up chats) failed on OpenAI with `"Invalid value: 'input_text'. Supported values are: 'output_text' and 'refusal'."` The Node.js handler hardcoded `input_text` for every text part. A new `defaultTextType(role)` helper now routes assistant messages as `output_text` and user messages as `input_text` across all three text-emission paths (tool-use replay, structured content, plain string). Anthropic was unaffected.
- **Selected Model Drifting Out of Sync with Settings**: `InitializeDependencies` was unconditionally overwriting `_savedModelType` from `settings.defaultModel` on every startup, racing with the EditorPrefs read in `GetModelConfig`. The dropdown could show Claude (post-overwrite) while the actual request resolved to OpenAI — producing a confusing "API key not configured for provider: OpenAI" message even when Claude Opus 4.7 was selected. EditorPrefs now wins after first install; the user's selection mirrors back into `settings.defaultModel` so embedding-flow readers (`ConversationManager`) and any future consumers stay aligned. Missing-key errors now name the missing provider and point users to the gear icon (the actual UI affordance) instead of a non-existent Tools menu entry.
- **Phantom "OpenAI API key not configured" Console Spam**: A misleading `[EmbeddingService] OpenAI API key not configured` error fired as a side effect of `ShowErrorCard` saving a transcript-only entry — visible whenever Claude was the active provider. `GenerateEmbeddingsForNewMessages` now early-exits when no messages need embedding and skips silently when the embedding-capable provider is missing. The Enable Semantic Search tooltip in the API Keys window explains when an OpenAI key is actually required.
- **Rail Buttons Crushed by Long Titles**: Pause/Stop/collapse buttons in the execution rail compressed to unreadable widths when the conversation title or step description got long. Buttons now have explicit `min-width` and `flex-shrink: 0`, and plan-step descriptions truncate with ellipsis instead of pushing the controls off-screen.
- **History Tab Showing Live Spinners**: Replaying a non-live conversation (history tab, abandoned session) sometimes left spinners ticking and re-lit Pause/Stop on the ambient status rail because persisted Running/Blocked entry states were taken at face value. `TranscriptViewController.RenderAll` now takes an `isLiveConversation` flag — non-live replays downgrade Running/Blocked entries to Skipped and suppress rail-activity updates so old sessions render cleanly.
- **Numbered/Bulleted Prompts Reformatted as Styled Lists**: User-input bubbles render with plain-text segments, so prompts like "1. Do X. 2. Do Y." stay verbatim in the transcript instead of being transformed into styled list items. Code fences still route through the code block UI for paste-friendly display.

## [1.37.0] - 2026-04-27

### Fixed
- **GPT-5.5 Plan Generation No Longer 400s on `tool_choice`**: `PlanGenerator` and `StepExecutor` sent `tool_choice = { type: "auto" }` to all providers. Anthropic's Messages API requires the object form, but OpenAI's Responses API requires the bare string `"auto"` for generic auto/none/required and reserves the object form for selecting specific hosted/function tools. GPT-5.5 rejected with `"Invalid value: 'auto'. Value must be 'file_search'."`. New `PlanGenerator.BuildToolChoice(provider)` helper returns the right shape per provider; `StepExecutor` reuses it. Two new tests in `PlanGeneratorToolChoiceTests` lock in the JSON wire format.
- **IntentClassifier No Longer Silently Returns Empty for Reasoning Models**: The classifier capped `max_tokens` at 50 — fine for non-reasoning models but disastrous on GPT-5/5.4/5.5/o3, which burn the entire budget on hidden chain-of-thought before emitting any assistant text. With nothing returned, classification fell open to `NewFeature`. Bumped to 256 tokens and now forces `reasoning_effort = "low"` on the dedicated classifier `ModelConfig` so reasoning is minimal regardless of caller config. `gpt-5.5-pro` rejects `"low"` (only accepts `medium`/`high`/`xhigh`) so `MinReasoningEffortFor(modelName)` upgrades `-pro` variants to `"medium"`. Coverage in new `IntentClassifierReasoningTests`.
- **OpenAI Responses Streaming No Longer Doubles Final JSON**: `OpenAIResponsesParser.TryExtractStreamDelta` returned the `text` field of `response.output_text.done` events as a delta. But that field is the *cumulative* text already streamed via preceding `output_text.delta` events — the caller appended both, doubling the response and producing `"Additional text encountered after finished reading JSON content"` parse failures (visible at boundary between `{plan}{plan}`). `done` events now return `true` (still recognized) but no `deltaText`. New `OpenAIResponsesParserTests` asserts accumulated deltas equal final text exactly.
- **Selected Model Survives Domain Reload and Library/ Wipes**: `AiFamiliarWindow.GetModelConfig` was reading `_modelField?.value` from a UI Toolkit element rebuilt by `CreateGUI()` on every domain reload. The post-reload resume path fired via `EditorApplication.delayCall` and raced with UI construction; when `_modelField` was null the null-coalesce defaulted to `ModelType.ClaudeOpus47`, silently switching the request mid-run from OpenAI to Claude (and producing `"Invalid API key format. Claude keys start with 'sk-ant-'"` when only an OpenAI key was configured). Two-layer fix: `GetModelConfig` now reads from the `[SerializeField] _savedModelType` backing store, and the selection is also mirrored into `EditorPrefs` (key `AiFamiliar_SelectedModelType_v1`) which survives `Library/` wipes, window recreation, and any path that nukes EditorWindow serialized state. `OnEnable` hydrates the field from EditorPrefs.
- **API Keys Persist Across Recompiles**: `APIKeysConfig` primary storage moved from `Assets/AiFamiliarData/.api_keys.json` (inside `Assets/`, so reimported on every recompile and racing with Save → users reported keys "disappearing" mid-task) to `Library/AiFamiliarCache/api_keys.json` — outside the AssetDatabase, untouched by recompiles. Save no longer calls `AssetDatabase.Refresh`. EditorPrefs remains a defense-in-depth secondary. Legacy `.api_keys.json` is read once on first load if the new file is absent and migrated forward; subsequent runs ignore it. Coverage in new `APIKeysConfigStorageTests`.
- **Friendlier 504 Error**: The verbose three-paragraph AWS-jargon block returned for API Gateway timeouts now reads as a single actionable line: *"The model took too long to respond (504 timeout). Try a faster model (e.g. gpt-5.5 instead of -pro), or raise the AWS API Gateway timeout to 120+ seconds."*
- **Step Failure Errors Surface the Underlying Cause**: `StepExecutor` previously emitted only generic `"(failed)"` system messages when an internal action failed, swallowing the actual `ExecutionResult.Error` text (e.g. *"GameObject 'Player' not found"*). The error string is now appended to the system message so the user sees the cause without digging through stack traces.
- **Step Execution No Longer Returns "No JSON found in response"**: The native tool turn loop is now disabled for step-execution requests, which emit a structured-JSON-only output contract. The two were protocol-incompatible — when the model emitted only `tool_use` blocks the loop returned `FinalText == ""` and the parser failed. Native tools remain enabled for plan generation and intent classification (free-text outputs). Removed the misleading "(Note: File content could not be loaded.)" hint that tempted the model into reading phantom paths; replaced with directive "(This file does not exist yet. Create it as part of this step. Do not attempt to read it.)".
- **Plan No Longer Barrels Forward After a Hard Step Failure**: Non-transactional plans previously kept executing later steps after a step exhausted its retries, leading to cascading failures (e.g. step 4 trying to attach a component whose script step 1 had failed to create). Plans now halt on hard failure with a new `OrchestratorState.HaltedOnFailure` state and a clear status message — the user can cancel and restart instead of inheriting a corrupt scene. Transactional plans continue to use the existing rollback path.
- **Domain Reload No Longer Silently Re-runs an In-Flight Step**: When a step's LLM call was interrupted by a Unity domain reload (e.g. triggered by a previous step's `.cs` file write), the orchestrator would silently re-execute the step on resume, doubling cost and history. `PlanStep` now carries a per-attempt `inFlightCallId` (persisted to the conversation) that's set when the LLM call starts and cleared when it returns. On resume, a non-null id means the previous call was interrupted — the step is marked Failed and the plan halts so the user explicitly chooses to retry, skip, or abort. Belt-and-suspenders: `StepExecutor` now waits for `EditorApplication.isCompiling` to clear before launching the next LLM call, narrowing the in-flight-during-reload window.
- **Diagnostic Logging for Anthropic Prompt Caching**: When `cache_control` is set on a Claude system prompt, `ProxyClient.LogRequest` now emits the redacted on-wire JSON shape so it's possible to verify the array-of-blocks structure matches Anthropic's spec. The streaming pipeline now also captures `cache_creation_input_tokens` / `cache_read_input_tokens` from the Anthropic `message_start` SSE event (previously only `message_delta` was parsed, which omits cache fields), and `LogCollectedResponseIfAvailable` emits a `[ProxyClient] LLM cache usage (...)` line summarizing the hit on every request — so cache effectiveness is visible without parsing raw SSE.
- **Per-Model Cache Threshold Documented**: Anthropic only engages prompt caching when the cacheable prefix exceeds a per-model token threshold (Opus 4.7/4.6/4.5 and Haiku 4.5: ≥4096 tokens, Sonnet 4.6: ≥2048, older Sonnet 4.5 / Opus 4.1: ≥1024). Below threshold the `cache_control` marker is silently ignored, which previously looked like "caching is broken". The `enablePromptCaching` settings tooltip now explains this and suggests Sonnet 4.6 for workflows that depend on cache hit-rate.
- **Default `max_tokens` Raised to 8192**: The legacy default in `APIKeysConfig` was 2000 — a GPT-3.5-era cap that routinely truncated Claude responses mid-output when a step generated a substantial source file (the response would end with `stop_reason="max_tokens"` and unparseable JSON, triggering an unnecessary retry round-trip). New installs now default to 8192; existing user configs persisted in EditorPrefs keep their stored value. `ModelCapabilities.MaxOutputTokensCeiling` still clamps any pathological value (Claude non-Haiku: 65,536, Haiku: 16,384, GPT-5.x: 16,384–32,768).

### Added
- **`create_asset` Now Supports `asset_type: "Prefab"`**: `SceneOps.CreateAsset` previously rejected anything other than `Material` with *"Unsupported asset type"*. The Prefab branch resolves the GameObject by name, defaults `asset_path` to `Assets/Prefabs/{name}.prefab`, validates the path is under `Assets/`, auto-appends `.prefab`, and saves via `PrefabUtility.SaveAsPrefabAssetAndConnect` (so the source GO becomes a prefab instance). Planner and executor system prompts updated to document the option with concrete examples. Coverage in new `SceneOpsCreatePrefabTests` (8 cases including default path, lowercase asset_type, missing extension, missing GO, path outside Assets/).
- **GPT-5.5 Family**: Registered OpenAI's new `gpt-5.5` (flagship) and `gpt-5.5-pro` models (GA April 24, 2026) with a 1,000,000-token context window and 32K output ceiling. Reasoning effort controls follow the same pattern as `gpt-5.4-pro` — exposed in the UI for `gpt-5.5-pro`, omitted by default for the flagship (the API picks `medium` automatically per the new GPT-5.5 default). Added entries to `ModelConfig`, `ModelCapabilities`, and `ModelSelector.GetAvailableModels`. The default model in `AIConfig.json` is now `gpt-5.5` (was `gpt-5.4-mini`); the GPT-5.4 family stays available as prior-gen since GPT-5.5 mini / nano variants are not yet released.
- **1M Context Window on Claude Sonnet 4.6**: `ModelConfig.GetContextWindowSize` now reports 1,000,000 tokens for Sonnet 4.6, matching Anthropic's GA 1M context (April 2026). Replaces the retired `context-1m-2025-08-07` beta on Sonnet 4 / 4.5 (which were never registered in this plugin). `PlanLimits.GetContextCapsForWindow` adds a corresponding ≥1M tier (40 / 50 / 150) so 1M-window models retrieve more files for the planner. Other Claude 4.x models (Opus 4.7 / 4.5 / 4.1, Haiku 4.5) retain the 200K standard window.
- **Rate-Limit Mitigation for Claude Tier-1 Users**: Claude users on Anthropic's default tier (30k input tokens/minute) no longer hit hard rate-limit failures during multi-step plan execution. Seven layered mitigations ship by default:
  - **Anthropic prompt caching** (`enablePromptCaching`, default on): the system prompt is sent as a cacheable content block. On steps 2+ of a plan, the invariant prefix is billed at the cache-read rate and counts against a separate (higher) cache-read TPM bucket — the primary cause of previous over-limit errors.
  - **Client-side token-bucket pacer** (`enableRateLimitPacing`, default on; `rateLimitBudgetTpm`, default 28000): tracks a rolling 60-second window of estimated input tokens per model and proactively delays outgoing requests that would exceed the budget, preventing rapid-fire plan steps from tripping the ceiling before they start.
  - **AutoContextMode** (`autoContextMode`, default Balanced): controls how much file content is pushed into the prompt upfront. `Balanced` includes the selection file and user-referenced files only; prompt-detected files are dropped and fetched via `read_file` when the model asks. `Eager` restores previous behavior; `Lazy` sends nothing upfront.
  - **Preflight input budget trim** (`preflightInputTokenBudget`, default 20000): a final pass in `MessageBuilder` caps large file bodies in the outgoing user message to ~5000 chars each when the estimated token count would exceed the budget, with a hint pointing to the `read_file` tool.
  - **Tool-result elision**: within a native-tool turn loop, once cumulative message content exceeds ~12k chars, older `tool_result` payloads are replaced with an elision marker so repeated `read_file` calls across 10 rounds don't accumulate unbounded history. The most recent 2 tool results are always preserved intact.
  - **Header-aware retry with longer retries**: `ProxyClient` now reads `Retry-After` and `anthropic-ratelimit-*-reset` headers on 429 responses to use the authoritative wait time instead of fixed backoff. Retry count raised from 2 to 4; retry cap raised from 60s to 75s.
  - **Visible retry countdown**: a live "Rate limited — retrying in Xs (attempt N/M)" message appears in the status footer during any retry or pacer delay instead of a silent freeze.
  - **`read_file` range reads**: `MaxBytes` lowered from 100k to 20k (~5k tokens); optional `offset` (1-based line) and `limit` (line count) arguments let the model read specific ranges of large files without hitting the cap.
- **Transactional Plan Execution** (opt-in via Settings ▸ Transactional Execution): When enabled, multi-step plan file changes are deferred and applied atomically after the final step completes. Any hard step failure discards every staged change and transitions the plan to a new `Failed` terminal state. Backups survive crashes via a persisted registry at `Library/AiFamiliarCache/backup_registry.json`. Scene mutations stay direct (not rolled back) — a pre-execution warning surfaces on mixed file + scene plans.
- **Native Tool Use** (opt-in via Settings ▸ Native Tool Use, Claude-only for now): The LLM can call `read_file`, `grep`, `get_console`, and `get_class_outline` on demand during plan generation and step execution, instead of receiving a bundled context dump. Tools are built on a new `ToolRuntime` registry + `NativeToolTurnLoop` that handles the multi-round dispatch cycle. Built-in tools are path-allowlisted (`read_file`) and ReDoS-bounded (`grep` has a 2-second per-file regex timeout). OpenAI support pending Lambda transform (`Docs/todo.md`).
- **Cross-Conversation Project Memory** (opt-in via Settings ▸ Project Memory): After each completed plan, a compact "lesson" (intent + prompt + files touched + outcome) is embedded and stored in `Library/AiFamiliarCache/project_memory.json`. On new plans, the top-3 most similar prior lessons are injected as a `<PRIOR_LESSONS>` block so the agent learns from prior outcomes across conversations. New menu: Tools ▸ AI Familiar ▸ Project Memory ▸ (Clear All Lessons / Show Status / Reveal Cache File).
- **Intent Classifier**: Requests are now classified before plan generation (regex-first, LLM-fallback). QnA and Explain requests short-circuit directly to chat mode without generating a plan. BugFix intent lifts console errors into the planning prompt as a `<CONSOLE_ERRORS>` block. SceneSetup intent appends a two-level `<SCENE_HIERARCHY>` snapshot. AmbiguousShouldAsk forces a clarifying-question response instead of a speculative plan. Local provider skips the LLM fallback; any error defaults to NewFeature.
- **Project Map**: One-time LLM-generated architectural summary of the project, generated on demand via a new button in Settings. Cached at `Library/AiFamiliarCache/project_map.md` and prepended to every system prompt as a `<PROJECT_MAP>` block. A staleness warning is shown (but the map is still used) when the file set has changed by 15% or more since generation.
- **Semantic File Relevance**: Class outlines from the Knowledge Base are embedded in the background (`FileEmbeddingBuilder`) and used to augment keyword scoring in `MessageBuilder`. Final score blends keyword score with cosine similarity (up to +10 points), surfacing files the keyword pass would miss. Embeddings are persisted to `Library/AiFamiliarCache/file_embeddings.json`. Falls back to keyword-only when no embedding provider is available (e.g., Claude provider with no OpenAI key configured).
- **Adaptive Context Caps** (`PlanLimits.ContextCaps`): File caps for "Likely Relevant Scripts", fallback sample, and `MaxFilesForContextRetrieval` now scale with the model's context window — ≥200K tokens uses 25/30/80, ≥64K uses 15/20/45, baseline stays at 10/15/30.

### Changed
- **Settings Window Reorganized into 6 Tabs**: The single ~765-line scrolling Settings form is now a tabbed window — **Keys**, **Models**, **Context**, **Conversations**, **Execution**, and **Project Memory**. The reorganization surfaces 10 previously-buried settings: transactional plans, native tool-use, screenshot validation, prompt caching, rate-limit pacing + budget, auto-context mode, preflight token budget, capture / inject prior lessons, and local model context window. Project Map controls move under Project Memory alongside the new Clear Lessons / Status / Reveal Cache buttons. The window now picks up the plugin's dark-blue palette.
- **Plan Regeneration Steered by User Feedback**: The plan card's "Edit plan" button is replaced with an inline **Feedback for next plan** notes field. Type guidance like *"use fewer steps"* or *"skip the test step"* and click Regenerate — the notes are appended to the original prompt so the next plan reflects your correction. Approving a plan now also auto-collapses the plan card (per-step cards already show their own timers).
- **Plan Clarification Types**: `PlanClarificationRequiredException` now carries a `PlanClarificationType` — `Disambiguation`, `MissingInfo`, or `MissingFiles`. `MissingFiles` requests are resolved silently by auto-loading the requested paths and re-invoking plan generation without any UI prompt. Up to 3 refinement rounds are allowed before the error surfaces to the user.
- **Plan Editor — Step Controls**: Each plan step now has a skip toggle (marks `StepStatus.Skipped`; orchestrator advances past skipped steps) and a collapsible "files (N)" panel for adding or removing `contextFiles` before approving the plan.
- **Pinned Step-Execution System Prompt**: `StepExecutor` builds the system prompt once per plan and reuses it across all steps, saving ~3-4K tokens × (N-1) steps and keeping the block byte-identical for Anthropic prompt-cache hits.
- **Plan-Generation Prompt Structure**: `BuildPlanGenerationPrompt` now uses XML-delimited sections (`<ROLE>`, `<CONTEXT_CHECK>`, `<OUTPUT_CONTRACT>`, `<RESPONSE_SHAPES>`, `<WHEN_TO_ASK>`, `<PLAN_RULES>`, `<INTERNAL_ACTIONS>`, `<FILE_DISCOVERY>`, `<DOMAIN_RELOAD>`). A `<CONTEXT_CHECK>` preamble biases the model toward asking clarifying questions when intent is ambiguous.
- **Honest Capability Statement** (`SystemPrompts.ToolCallingInstructions`): Rewritten to accurately describe what the model has access to — no live tool access; use SHAPE B to request missing files, or state caveats explicitly in chat mode.
- **Renamed `CursorSystemPrompts` → `SystemPrompts`**: Class and all constants renamed (e.g., `CursorBasePrompt` → `BasePrompt`). GUID preserved; no behaviour change.
- **Roslyn-based `CodeParser`**: The C# class-outline extractor was rewritten from regex to `Microsoft.CodeAnalysis` (`CSharpSyntaxTree`). The public API is preserved so downstream consumers needed no changes, but `#if UNITY_EDITOR` is now honored correctly, generics in base lists parse cleanly, partial and nested classes are recognized, and the `ProjectKnowledgeBase` cache schema bumps to v2 to force a rebuild. Roslyn DLLs are shipped at `Assets/Plugins/Roslyn/` and auto-referenced by the Editor assembly.

### Removed
- `IterativeRefinementHandler.cs` — superseded by the inline clarification loop in `AgentExecutionController`.
- `PersistentMemory.cs`, `UserProfile.cs`, `DataCache.cs`, `ContextCache.cs` — legacy persistence layer removed.
- `PlanningTodoPanelUI.cs`, `ThinkingPanelUI.cs`, `WindowEvents.cs`, `PromptSizeChecker.cs` — legacy UI components removed.

## [1.36.0] - 2026-04-18

### Added
- **Activity Transcript**: New card-based output view inspired by modern AI IDEs — each assistant turn, phase, plan, step, tool call, approval, and run summary renders as its own collapsible card with a live elapsed-time badge. Now the default output mode.
- **Ambient Status Rail**: A pinned header above the transcript mirrors the topmost running or blocked activity alongside the current model, context usage, and cost readouts, so you always know what the agent is doing without scrolling.
- **Screenshot Capture**: New camera button in the prompt input captures the Game or Scene view and attaches it to your next request as multimodal visual context for the LLM.
- **Clarifying Questions**: When a request is ambiguous, the agent can now ask a short, structured clarifying question before planning. Questions render as a dedicated card with selectable options and an optional free-text answer.
- **Plan Summary Cards**: Before executing a plan or applying edits, the agent can emit a plan-summary card that spells out the headline action, key non-trivial decisions, their rationale, and the next action — so you see *what* and *why* up front.
- **Next Steps Loading Indicator**: The Next Steps card now appears immediately with a spinner and live elapsed-time badge while guidance is being generated, instead of popping in only once finished.
- **Refreshed Model Catalog (2026 lineup)**:
  - OpenAI: `gpt-5.4`, `gpt-5.4-mini`, `gpt-5.4-nano`, `gpt-5.4-pro`, `gpt-5`, `gpt-5-mini`, `gpt-5-nano`, `o3`, `o3-mini`
  - Anthropic: Claude Opus 4.7 (new default), Sonnet 4.6, Haiku 4.5, Opus 4.5, Opus 4.1
- **Adaptive Thinking**: Claude Opus 4.7 and Sonnet 4.6 support adaptive thinking mode alongside the legacy token-budget mode for older Claude models.
- **Expanded Reasoning Effort Levels**: OpenAI reasoning effort now accepts `none`, `low`, `medium`, `high`, and `xhigh`.

### Changed
- **Default Model**: New default is Claude Opus 4.7 (was Claude Sonnet 4.5).
- **GPT-5.4 Output Ceiling**: Raised to 32K output tokens.
- **API Keys & Proxy URL Persistence**: Credentials now persist through `EditorPrefs` instead of a JSON file, fixing the issue where keys were lost after domain reloads or Unity restarts due to reload-timing race conditions.
- **Output Panel Cleanup**: Removed duplicate file-change representations and the non-functional placeholder Accept/Reject buttons on code blocks to reduce visual noise around agent edits.
- **Rebrand Cleanup (Asset Store compliance)**: Removed remaining legacy "AI Editor Agent" / "AI Assistant" references — package id is now `com.cfirz.aifamiliar`, UI element names and internal symbols updated, and legacy `.unitypackage` artifacts are no longer shipped.
- **Unified Context Toggles Row**: Context toggles are consolidated into a single compact row; the redundant "Include Context:" label and duplicated Console Logs toggle were removed, and the remaining toggle is now labeled "Include Console Logs".
- **Editor Tab Renamed**: The EditorWindow tab label is now "Ai Familiar" to match the rebrand.
- **Conversation Title Overflow**: Long conversation titles now ellipsize and shrink gracefully instead of pushing the side action buttons off the window.
- **Screenshot Button Placement**: Repositioned so it no longer overlaps the Submit button on narrow window widths.

### Fixed
- **Card Timers Freeze on History View**: Activity card elapsed-time timers now freeze and clear correctly when browsing past conversations so old sessions no longer show counting clocks.
- **Plan Card Duplication on Domain Reload**: Plan cards are now deduped by plan id, preventing a fresh plan card from being appended on every script recompile.
- **Orphaned Step Spinner After Domain Reload**: When execution resumes post-recompile, re-emitted step cards now re-point to the still-running card in the transcript instead of leaving a stale spinner alongside a fresh one.
- **Auto-Collapse on Resolution**: Approval cards now auto-collapse on Accept / Reject / Fail; empty Phase and Step cards hide the expand chevron so there's nothing misleading to click.
- **Embedding Service Console Spam**: Background embedding tasks no longer touch `EditorPrefs` from a worker thread, eliminating the 1000+ console error spam on session start.
- **Step Result Rendering**: Completed step cards now show their result summary inline in the card body.
- **Deprecated Model Migration**: Conversations saved with removed model ids are automatically migrated to Claude Opus 4.7 on load.

### Removed
- **Bottom Plan-Editor Dock**: Inline plan cards are now the only plan-approval surface.
- **Legacy Model IDs**: Stale OpenAI and Anthropic model entries (GPT-4.x, o1, Claude 3.x) removed from the catalog.

## [1.35.1] - 2026-04-11

### Changed
- **Project Rebrand**: Renamed from "AI Editor Agent" to "AI Familiar" — updated package name (`com.cfirz.aifamiliar`), assembly, namespace, menu items, and display name throughout

## [1.35.0] - 2026-04-10

### Added
- **Slash Commands**: Type `/` in the prompt to access quick commands — `/fix`, `/explain`, `/test`, `/refactor`, `/optimize`, `/scene`, and `/new-chat`
- **Context Picker**: Type `@` to add project files, scenes, and scripts as context for your prompt, with visual pills showing active context items
- **Model Selector**: Switch between AI models (Claude, OpenAI, local LLMs) mid-session via a popover in the top bar
- **Execution Rail**: Collapsible progress panel during agent execution showing step-by-step progress with pause/stop controls
- **History Sidebar**: Toggle with Ctrl+H to browse, search, and restore past conversations
- **Plan Review Panel**: Review and approve agent execution plans before they run, with step-by-step file context
- **Keyboard Shortcuts**: Press `?` to view all available shortcuts (Ctrl+K for new chat, Ctrl+Shift+A to toggle mode, Ctrl+H for history, and more)
- **Next Steps Output**: After agent execution completes, the assistant automatically generates guidance on what to do next with the generated code
- **Status Footer**: Bottom bar showing connection status, context count, token cost estimate, and current model
- **Inline Diff View**: Code blocks now support a Diff/Full toggle to view only changed lines, plus Accept/Reject buttons for proposed changes
- **New Model Support**: Added Claude Sonnet 4.5 (now default), Claude Opus 4/4.1, GPT-5/5 Mini/5 Nano, GPT-4.1 family, and O3/O3 Mini reasoning models

### Changed
- **Default Model**: Changed from Claude Sonnet 4 to Claude Sonnet 4.5
- **Mode Toggle**: Chat and Agent modes are now switched via a segmented control at the top of the window
- **Prompt Input**: Enhanced input field with `/` and `@` trigger detection, improved submit behavior (Ctrl+Enter)
- **Code Block UI**: Redesigned with language detection, line numbers, file path breadcrumbs, and save/copy actions
- **Scene Operations**: Duplicate GameObjects are now detected and treated as modify operations instead of creating duplicates; unresolved object names suggest similar matches
- **Approval Panel**: Hidden during active execution to reduce UI clutter; reappears when user input is needed

### Removed
- **Legacy Window**: Removed the original monolithic `AIAssistantWindow` in favor of the decomposed controller-based architecture introduced in v1.34.0

## [1.34.0] - 2026-02-27

Internal maintenance release.

## [1.33.0] - 2026-01-31

### Added
- **Persistent Execution Plans**: Chat sessions now retain execution plan history with full state metadata. All plans executed within a conversation are stored with their completion status, timestamps, and results.
- **Context Window Tracking**: Real-time display of context usage percentage based on the selected model's token limits. Supports all providers (OpenAI, Claude, local LLMs) with per-model context window sizes.
- **Conversation Resume**: Seamlessly resume interrupted plan executions. When switching between conversations, active plans are automatically restored with full execution state.
- **Execution Metadata**: New `ExecutionPlanMetadata` class tracks plan lifecycle including start time, completion time, final state, execution summary, and model configuration used.
- **Message Type Classification**: Messages are now categorized by type (UserPrompt, AssistantResponse, SystemMessage, PlanGenerated, ExecutionStarted, etc.) for better organization and future filtering capabilities.
- **Context Usage Color Coding**: Visual feedback for context usage - gray (<70%), orange (70-90%), red (≥90%) - helps prevent exceeding model limits.
- **Smart Context Calculation**: Intelligent token estimation using recent messages (last 20) plus summarized older messages, context bundles (referenced files, console logs), system prompts, and active plan tokens.
- **Local Model Context Configuration**: Support for custom context window sizes when using local LLM providers via LM Studio or similar endpoints.

### Changed
- **Conversation Data Model**: Extended with `executionPlans` list, `activeExecutionPlanId`, and `lastExecutionState` fields for comprehensive execution tracking.
- **Chat Message Model**: Added `linkedExecutionPlanId` and `messageType` fields to link messages with their originating plans and categorize message types.
- **Model Configuration**: Updated `ModelConfig.GetContextWindowSize()` with accurate token limits for all supported models (GPT-4o: 128k, Claude Sonnet 4.5: 200k, GPT-5: 1M, o1/o3 reasoning models: 200k, etc.).
- **Multi-Step Orchestrator**: Enhanced with state persistence methods (`LoadStateFromConversation()`, `SaveStateToConversation()`) to enable execution resume across domain reloads and conversation switches.
- **Conversation Manager**: Index now includes execution state metadata (`hasActivePlan`, `lastExecutionState`) for fast filtering and display of active executions.
- **UI Context Display**: Context usage percentage now updates dynamically on model selection, file references changes, message sends, plan completion, and conversation loading.

### Fixed
- **Domain Reload Resilience**: Execution plans now survive Unity domain reloads during compilation. State is automatically restored when scripts reload.
- **Backward Compatibility**: Existing conversations load seamlessly with null-safe deserialization. Missing execution plan fields default to empty lists/null values.
- **Context Calculation Accuracy**: Context bundle tokens (referenced files, console logs, project context) are now properly included in usage calculations.

## [1.32.0] - 2026-01-24

Internal maintenance release.

## [1.31.0] - 2026-01-18

### Added
- **LLM request/response logging**: Proxy requests now log request metadata and collected response content to make provider debugging easier.
- **Material persistence docs**: Added troubleshooting and testing notes for the material application fix.

### Changed
- **Scene object lookup preference**: GameObject resolution now prefers matches in the active scene before other loaded scenes to reduce cross-scene collisions.
- **Step execution logs**: Step execution now logs the selected provider/model and retry attempt count; non-cancellation LLM errors log as warnings.
- **Scene operation retries**: Scene operations allow one extra retry beyond `MaxRetries` before stopping.

### Fixed
- **Scene changes persist**: Scene-modifying operations now mark scenes dirty after changes so create/modify/delete/set_active/instantiate/apply_material persist after save/reload.
- **Timeout detection**: "Timed out" errors are now classified as connection issues so retries use the correct backoff.

## [1.30.0] - 2026-01-18

### Added
- **Optimized plan sizing (Multi-Step)**: Plan validation and plan-generation instructions now share a single max-step limit (`MaxPlanSteps`), and the planner is guided to bundle related work into fewer external steps.
- **Multi-action step execution**: Step execution now supports returning an `actions[]` array (or a single action for backward compatibility) so one external step can perform multiple internal actions sequentially.
- **Internal progress messages**: Multi-action steps now emit progress updates in the output (e.g., `Internal step i/N: <action>...`) as each internal action runs.
- **Expanded editor test coverage**: Added integration/unit tests for multi-action parsing/execution, retry strategy behavior, object resolution flows, and internal-action label caching.

### Changed
- **Step execution maintainability**: Refactored `StepExecutor` into focused helpers (retry strategy, action labeling, object resolution, compilation fix loop, and shared timeout handling) while keeping the orchestration behavior consistent.

### Fixed
- **More actionable resolution errors**: Improved warnings when object-resolution LLM responses can’t be parsed by including a (truncated) response snippet for debugging.
- **Consistent timeout handling**: Unified timeout behavior and logging across step execution and compilation-fix requests.

## [1.29.0] - 2026-01-18

### Added
- **Multi-material support for `apply_material`**: Added optional `material_index` (0-based) to select a specific renderer material slot. If omitted, the material is applied to all slots.
- **Editor tests for `apply_material`**: Added `SceneOpsApplyMaterialTests.cs` covering single/multi-material renderers, derived material name resolution, error cases, and `material_index` validation.

### Fixed
- **`apply_material` on multi-material renderers**: Now correctly supports applying to a specific slot (via `material_index`) or all slots when index is omitted, instead of only affecting the first slot.

## [1.28.0] - 2026-01-18

### Added
- **GameObject disambiguation (Multi-Step / Agent Mode)**: When a scene operation fails with "GameObject not found", the agent can collect candidate objects (including **hierarchy path**, active state, tag/layer, and components), ask the LLM for a likely match, and request **user confirmation** before retrying.
- **Hierarchy path targeting**: Scene operations can now target objects by full hierarchy path (e.g., `Parent/Child/ObjectName`) for more reliable selection when names are ambiguous.

### Changed
- **UPM (Git URL) package build output**:
  - No longer copies `UnityAgent.Editor.asmdef` into the built package (avoids DLL/asmdef assembly name conflicts in Unity).
  - Excludes `Config.meta` / `Rules.meta` from package output (these folders are intentionally excluded when empty).
  - Creates/updates a package `.gitignore` to ignore `*.unitypackage` and common build artifacts.
- **EmbeddingService quota handling**: When OpenAI returns quota/rate-limit errors (e.g., HTTP 429 / `insufficient_quota`), embeddings are temporarily disabled (5 minute cooldown) and warnings are de-duplicated to avoid log/API spam.
- **Lambda proxy update required**: If using the AWS Lambda proxy, redeploy your Lambda's `lambda_function.py` to prevent "Unsupported parameter: 'response_format'" errors with OpenAI

### Fixed
- **Scene operations on inactive objects**: GameObject lookups now include inactive objects, so `modify_gameobject`, `delete_gameobject`, `set_active`, and parent lookups work even when objects (or parents) are inactive.
- **Delete retry loop**: Stop retrying deletion steps when the error indicates the object was "not found for deletion" (non-retryable).
- **EmbeddingService JSON serialization**: Fixed JSON serialization errors after code obfuscation that caused "A member with the name '' already exists" errors when opening the AI Assistant window in a clean project
  - Request body is now built manually to avoid obfuscation issues with anonymous types
  - Added obfuscation rules to skip all JSON-related classes (Message, SuggestRequest, ResponseFormat, etc.)
- **OpenAI Responses API compatibility**: Removed unsupported `response_format` parameter from Responses API requests
  - OpenAI's Responses API doesn't support the `response_format` parameter that was previously used for structured outputs
  - The proxy now relies on instructions to request JSON format instead

## [1.27.0] - 2026-01-14

### Added
- **GameObject rename support**: `modify_gameobject` command now supports renaming GameObjects via the `new_name` field in `EditorCommandData`
- **Scene operation error detection**: New error type classification for scene operations (GameObject/Component/Property not found)
- **Intelligent error messages**: Error messages now include suggestions for similar names and common mistakes
  - GameObject not found errors suggest similar names in the scene
  - Component errors suggest correct component name casing (e.g., "Transform" not "transform")
  - Property errors list available properties and provide Transform-specific guidance

### Changed
- **Retry logic for scene operations**: Scene operations now allow more retry attempts (up to MaxRetries + 1) before stopping
- **Error guidance**: Enhanced retry prompts with actionable guidance for scene operation errors
  - GameObject name mismatch detection (case-sensitivity, renamed objects)
  - Component type verification (correct casing, common components)
  - Property path correction (lowercase for Transform properties, dot notation)
  - Value format validation (Vector3, Color structures)
- **Logging improvements**: Detailed command execution logs include command type, target name, step number, and retry attempt

### Fixed
- **Scene operation retry logic**: Fixed issue where scene manipulation steps would fail prematurely with "Same error type 'unknown' repeating, stopping retries" warning
  - Scene operation errors are now properly classified instead of falling to "unknown" error type
  - LLM receives specific guidance to correct scene operation mistakes on retry
- **Execution loop warning**: Suppressed harmless warning "Cannot execute step in state: Completed" that appeared at the end of successful multi-step executions

## [1.26.1] - 2026-01-10

### Fixed
- **UPM (Git URL) installs**: Package builds now include (or generate) required `.meta` files so Unity doesn’t ignore assets in immutable Git-based UPM installs.

### Changed
- **UPM build output**: `CHANGELOG.md` is now copied into the built UPM package alongside `README.md`.

## [1.26.0] - 2026-01-10

### Added
- **⚠️ Lambda update required (existing proxy users)**: If you use the included AWS Lambda proxy, you must redeploy/update your deployed Lambda's `lambda_function.py` to this version to keep OpenAI requests working correctly (Responses API routing + request/response shaping).
- **OpenAI Responses API support (proxy + client parsing)**: The included Lambda proxy now routes OpenAI requests via the Responses API, and the Unity client can parse both streaming and non-streaming Responses formats.
- **Expanded model catalog**: Added support for newer OpenAI/Anthropic model IDs (including GPT-5 family, GPT-4.1 family, o3 family, and Claude Opus 4 / 4.1).
- **Model capability shaping**: Requests are now shaped per provider/model (token limit field selection, temperature support, structured output support, and conservative output ceilings).
- **Reasoning controls in Settings**:
  - **Reasoning Effort** for OpenAI o-series models (low/medium/high)
  - **Thinking Budget** (tokens) for Claude extended thinking models

### Changed
- **Token limit handling**: OpenAI requests prefer `max_output_tokens` (Responses API), and agent-mode output caps are no longer universally clamped to 4096 (now capped per model capability).
- **Settings/model persistence**: Model selection and provider inference are now provider-aware (including Local model round-trip), reducing config drift across reloads.

### Fixed
- **Agent JSON extraction**: Improved JSON extraction so validation produces clearer errors (e.g., missing required fields) and JSON-in-code-block cases parse more reliably.

## [1.25.0] - 2025-12-12

### Added
- **Manual vs Auto Confirmation for Multi-Step**: Multi-step plans can now run in **Manual** mode (explicit approval) or **Auto** mode (auto-approve and execute).
- **Domain Reload Resume for Plans**: Multi-step execution state is persisted so execution can resume after Unity script compilation / domain reloads.
- **Plan UI Improvements**:
  - **Cancel Plan** action added to the plan UI.
  - Clear **“Waiting for user action…”** status surfaced when a plan is awaiting approval / paused.
  - Step list status indicators updated for better readability.

### Changed
- **Multi-Step Behavior**: Plan generation no longer always auto-executes; it now respects the selected confirmation mode (Manual vs Auto).
- **Repo Cleanup**: Removed old loading demo scripts from `Assets/Scripts/`.

### Fixed
- **Manual Approval Deadlock**: Pending changes are surfaced immediately during manual approval so Approve/Discard can reliably unblock execution.
- **Plan Persistence Edge Cases**: Failure/skip progress and selection-only context now persist correctly across reloads; invalid saved state is safely reset.
- **SceneOps Component Errors**: Adding invalid/missing components now returns a clear error instead of silently continuing.

## [1.24.0] - 2025-12-11

### Added
- **Advanced Scene Operations**: Expanded Agent Mode commands for scene management
  - **Instantiate Prefab**: Spawn prefabs while preserving prefab links via `instantiate_prefab`
  - **Delete GameObject**: Remove objects using `delete_gameobject`
  - **Set Active State**: Enable/disable objects using `set_active`
  - **Tag and Layer Support**: Set `tag` and `layer` when creating or modifying GameObjects
- **Schema Enhancements**: Agent JSON schema now includes scene properties (`prefab_path`, `active_state`, `tag`, `layer`)

## [1.23.0] - 2025-12-09

### Added
- **Scene Operations Support**: Agent Mode can now directly manipulate the Unity Scene and create assets
  - **Create GameObjects**: Support for creating primitives (Cube, Sphere, etc.) and empty GameObjects
  - **Modify GameObjects**: Add components and modify properties/fields on existing objects
  - **Create Assets**: Support for creating material assets with shader and color properties
  - **Undo Support**: All scene operations register undo steps for safety
- **New Models Support**: Added support for OpenAI o1 and o3 reasoning models
  - **Model Types**: Support for `o1-preview`, `o1-mini`, and `o3` models
  - **API Compatibility**: Automatic handling of `max_completion_tokens` and parameter restrictions for reasoning models
- **Unity 6000+ Compatibility**: Improved compilation error retrieval
  - Made console error reading reliable on Unity 6000+
  - Added fallback mechanisms for error retrieval

### Changed
- **Agent Response Parsing**: Enhanced validation and error handling
  - Improved detection of placeholder text to reject non-functional code responses
  - Better handling of malformed JSON with unescaped newlines in string values
- **Project Operations**: Refactored path handling
  - improved reliability of backup and staging directory paths across platforms
- **UI**: Improved "Apply Changes" button visibility logic in Agent Mode

## [1.22.0] - 2025-12-04

### Changed
- **Proxy Files Included in the Package**: The optional AWS Lambda proxy's setup guides and Lambda function code now ship inside the installed package's `Proxy/` folder, so you can deploy or troubleshoot it without visiting the repository.
- Internal build-pipeline improvements.

## [1.21.0] - 2025-12-04

### Added
- **Plan Generation Status Indicators**: Real-time progress feedback during plan generation
  - Status messages displayed during plan generation: "Analyzing...", "Planning...", "Formatting...", "Arranging..."
  - Status indicators show in conversation window for Chat/Agent modes
  - Status updates integrated into Planning Todo Panel for Multi-Step Mode
  - Loading spinner animation provides visual feedback during plan generation
- **StatusIndicatorUI Component**: Reusable status indicator component for better code organization
  - Extracted status indicator logic from `AIAssistantWindow` into dedicated `StatusIndicatorUI` class
  - Encapsulates streaming box, loading spinner, and text display logic
  - Reduces complexity of main window class (~60 lines moved to component)
  - Reuses existing "streaming box" styling for consistency

### Changed
- **Code Organization**: Refactored status indicator implementation for better maintainability
  - Status indicator logic moved to separate `StatusIndicatorUI` component class
  - `AgentExecutionController.GeneratePlanAsync()` now accepts optional `statusCallback` parameter
  - `StepExecutor` methods updated to support status callbacks during execution
  - Status display logic unified across different execution modes

### Fixed
- **Proxy Cleanup**: Removed unused JavaScript Lambda function implementation
  - Deleted `proxy/lambda_function.js` (Python version is the maintained implementation)
  - Updated proxy documentation to reflect Python-only deployment

## [1.20.0] - 2025-12-04

### Added
- **Smart Context & History Optimization**: Intelligent system for managing conversation context within token limits
  - **Token-Aware History**: Automatically calculates and truncates conversation history to fit within model context windows
  - **Adaptive Summarization**: Automatically summarizes older parts of the conversation when space is running low
  - **Noise Filtering**: Filters out UI status messages (ticks, loading indicators) from the context sent to the AI
- **Semantic Memory Foundation**: Added infrastructure for message embeddings and semantic search integration
- **Design Decision Tracking**: New system to track and retrieve architectural decisions linked to specific files

### Fixed
- **Domain Reload State**: Fixed issue where applying pending changes would sometimes lose state during domain reload
  - Implemented proper state saving before triggering AssetDatabase.refresh
- **Prompt Construction**: Improved "Cursor-style" prompt building for better agent reliability

## [1.19.0] - 2025-12-04

Internal maintenance release.

## [1.18.0] - 2025-12-03

### Added
- **Staged File Execution**: Multi-step plan execution now stages changes to a temporary directory instead of modifying project files directly
  - **Safety**: Changes are isolated in `Temp/AIAssistant/Staging/` until explicitly applied
  - **Review Workflow**: New "Pending Changes" UI section allows reviewing all staged changes before they affect the project
  - **Atomic Application**: "Apply All" button to commit all staged changes at once
  - **Discard Option**: "Discard All" button to safely clear staged changes without modifying the project
  - **File Comparison**: Comparison window now works with staged files to preview changes before application
- **Step Execution Timeout Monitoring**: Real-time timeout warnings for long-running LLM requests
  - Warnings logged at 30 seconds, then every 60 seconds during request execution
  - Helps identify slow LLM servers or network issues before timeout occurs
  - Background monitoring runs without blocking the main request
- **Request Duration Tracking**: Comprehensive timing information for all API requests
  - Request duration logged on completion and in error handlers
  - Helps identify performance patterns and debug timeout issues

### Changed
- **Step Execution Timeout**: Reduced timeout for step execution from 10 minutes to 3 minutes
  - Step execution requests now use dedicated `HttpClient` with 3-minute timeout
  - Plan generation requests continue using 10-minute timeout for complex operations
  - Faster failure detection when LLM server is slow or unresponsive
- **Execution Workflow**: Multi-step execution no longer validates compilation after each step (since changes are staged, not applied)
  - Compilation validation happens only after applying pending changes
- **Error Handling**: Enhanced timeout and error messages with actionable guidance
  - All timeout errors now include elapsed time and HttpClient timeout value
  - Improved error messages distinguish between different error types (timeout, connection, cancellation)

### Fixed
- **Silent Timeout Failures**: Fixed issue where step execution would hang silently when LLM requests timed out
  - Intermediate timeout warnings now provide visibility into long-running requests
  - Proper error handling ensures timeouts are caught and logged with full context

## [1.17.0] - 2024-12-01

### Added
- **Step Execution Timeout Monitoring**: Real-time timeout warnings for long-running LLM requests
  - Warnings logged at 30 seconds, then every 60 seconds during request execution
  - Helps identify slow LLM servers or network issues before timeout occurs
  - Background monitoring runs without blocking the main request
- **Request Duration Tracking**: Comprehensive timing information for all API requests
  - Request duration logged on completion and in error handlers
  - Helps identify performance patterns and debug timeout issues
  - Duration information included in all timeout error messages

### Changed
- **Step Execution Timeout**: Reduced timeout for step execution from 10 minutes to 3 minutes
  - Step execution requests now use dedicated `HttpClient` with 3-minute timeout
  - Plan generation requests continue using 10-minute timeout for complex operations
  - Faster failure detection for step execution when LLM server is slow or unresponsive
- **Error Handling**: Enhanced timeout and error messages with actionable guidance
  - All timeout errors now include elapsed time and HttpClient timeout value
  - Improved error messages distinguish between different error types (timeout, connection, cancellation)
  - Standardized error message format with consistent troubleshooting guidance
- **StepExecutor Logging**: Enhanced logging throughout step execution lifecycle
  - Detailed logging around request start, completion, and error handling
  - Request duration logged for both successful and failed requests
  - Improved visibility into step execution progress and failures

### Fixed
- **Silent Timeout Failures**: Fixed issue where step execution would hang silently when LLM requests timed out
  - Intermediate timeout warnings now provide visibility into long-running requests
  - Proper error handling ensures timeouts are caught and logged with full context
  - Request duration tracking helps identify patterns in timeout behavior

## [1.16.0] - 2025-11-30

### Added
- **Cursor-Adapted System Prompts**: Centralized prompt system adapted from Cursor IDE (`CursorSystemPrompts.cs`)
  - Defines distinct personas, tool usage guidelines, and code editing protocols
  - **Agent Mode Protocols**: Specialized instructions for code editing, including strict JSON schema enforcement
  - **Response Formatting**: Standardized markdown formatting instructions for consistent output
- **Enhanced Agent Capabilities**: Improved file handling and response reliability
  - **Full File Context**: Agent mode now includes complete file content for editing operations to ensure context awareness
  - **Strict JSON Schema**: Explicit JSON schema validation added to prompts to reduce parsing errors
  - **Step-Specific Prompts**: New `BuildStepExecutionPrompt` for executing plan steps with focused, minimal context
- **Context Awareness Improvements**: Reduced hallucinations and improved relevance
  - **Available Scripts List**: Plan generation prompts now include a list of actual project scripts (from Knowledge Base) to prevent hallucinated file paths
  - **Persistent User Memory**: Automatically includes "User Preferences and Facts" from persistent profile in all prompts
  - **Rules Integration**: Automatically injects custom rules from `Assets/Editor/AIAssistant/Rules/` into the system prompt

### Changed
- **Prompt Construction Refactoring**: Complete rewrite of prompt generation logic
  - Replaced `PromptBuilder` with `MessageBuilder` for asynchronous, context-aware message construction
  - unified "Chat" and "Agent" prompt logic with mode-specific specialized instructions
  - Better handling of conversation history with token-based limiting
- **Model Selection Logic**: Replaced `ModelRecommender` with `ModelSelector`
  - Cross-provider model recommendation (checks both OpenAI and Claude models)
  - Selects best model based on context size requirements vs. available token limits
- **Token Estimation**: Replaced `TokenCalculator` with `TokenEstimator`
  - Centralized token counting and cost estimation logic
  - Updated pricing models for latest GPT-4o and Claude 3.5 Sonnet models
- **Type System**: Centralized core types in `AIAssistantTypes.cs`
  - `ContextBundle` and `Message` types moved to dedicated file for better organization

### Fixed
- **JSON Response Parsing**: Improved `UnescapeContent` method to correctly handle double-escaped characters (newlines, quotes) in agent responses

## [1.15.0] - 2025-01-27

### Added
- **Fixed-Position Streaming Box**: Real-time streaming text display during AI response generation
  - Streaming box appears at fixed position in output window during response generation
  - Height set to 3 lines for consistent display
  - Auto-scrolls to keep streaming box visible during text generation
  - Automatically removed when streaming completes
  - Styled with semi-transparent background for visual distinction
- **Thinking Steps as Assistant Messages**: Thinking steps now integrated directly into conversation flow
  - Thinking steps displayed as assistant messages in the output window
  - Status indicators (⟳ in progress, ✓ completed, ✗ error, • pending) shown in messages
  - Special styling with reduced opacity and italic text to distinguish from final responses
  - Thinking steps preserved in conversation history for context

### Changed
- **Assistant Message Styling**: Removed background color from assistant messages
  - Assistant messages now display without bubble background for cleaner, document-style appearance
  - Maintains consistent spacing and padding for readability
  - User messages retain background color for visual distinction
- **Thinking Panel Repurposed as Todo List**: Thinking panel now displays execution plans
  - Panel title changed from "Thinking Steps" to "Todo list"
  - Displays execution plan steps when available (Multi-Step Mode)
  - Shows progress counter in "To-dos X/Y:" format
  - Expandable/collapsible panel with step status indicators
  - Backward compatible with thinking steps display when no execution plan is present
- **Message Spacing**: Consistent spacing between user and assistant messages
  - Uniform margin-bottom values applied to all message types
  - Even line spacing maintained throughout conversation

### Fixed
- **Streaming Display**: Improved streaming text display with fixed-position box prevents text jumping during generation
- **Message Layout**: Consistent message spacing prevents layout shifts when thinking steps are added

## [1.14.0] - 2025-11-25

### Added
- **Local LM Studio Support**: Connect to local LLM servers running via LM Studio without requiring a proxy server
  - **Local Model Type**: Added "Local" option to model selection dropdown
  - **Local API Provider**: New `APIProvider.Local` provider type for direct local server connections
  - **Local Configuration**: Configurable local server settings stored in `APIKeysConfig`
    - **Local API Base URL**: Default `http://localhost:1234/v1` (configurable)
    - **Local API Key**: Default `lm-studio` (configurable)
    - **Local Model Name**: Free-text field for entering model name as shown in LM Studio (e.g., `deepseek-coder-v2-lite-instruct`)
  - **Direct Connection**: Local requests bypass proxy URL and connect directly to local server
  - **OpenAI-Compatible API**: Uses OpenAI-compatible API format (`/chat/completions` endpoint with `Authorization: Bearer` header)
  - **UI Integration**: Local model name field appears automatically when "Local" model is selected
  - **Settings Window**: Local LLM Configuration section added to API Keys Config Window for easy setup

### Changed
- **ProxyClient**: Enhanced to detect Local provider and route requests directly to local server
  - Local requests use `localApiBase` from `APIKeysConfig` instead of proxy URL
  - Constructs URL as `{localApiBase}/chat/completions` for local requests
  - Uses OpenAI-compatible headers (`Authorization: Bearer`) for local provider
- **ModelConfig**: Updated to handle Local model type
  - `GetModelNameFromEnum()` returns empty string for Local (model name comes from UI field)
  - `GetProviderFromModelType()` returns `APIProvider.Local` for Local model type
- **AIAssistantWindow**: Enhanced model selection UI
  - Shows/hides local model name TextField based on model selection
  - Local model name field persists user input and saves to `APIKeysConfig`
  - Validates local model name is not empty before sending requests
- **APIKeysConfigWindow**: Added Local LLM Configuration section
  - TextField for Local API Base URL with default value and tooltip
  - TextField for Local API Key with default value and tooltip
  - TextField for Local Model Name with tooltip guidance
  - All fields auto-save on change

### Fixed
- **Model Name Handling**: Fixed model name retrieval for Local provider to use UI field value instead of enum conversion

## [1.13.0] - 2025-11-18

### Added
- **Markdown-Based Rich Text Formatting**: LLM messages now display with proper document-style formatting using GitHub-style Markdown
  - **Markdown Parser** (`MarkdownParser.cs`): Converts Markdown text into structured block trees
    - Supports paragraphs, headings (H1-H6), bullet lists, ordered lists, and horizontal rules
    - Handles nested lists with proper indentation tracking
    - Preserves list item continuations (multi-line list items)
    - Integrates seamlessly with existing code block extraction
  - **Markdown Renderer** (`MarkdownRenderer.cs`): Renders Markdown blocks into UI Toolkit VisualElement trees
    - Converts each block type to appropriate VisualElement structure with proper styling
    - Applies USS classes for consistent styling across all Markdown elements
    - Handles spacing, margins, and indentation for proper visual hierarchy
    - Supports nested list rendering with correct layout
  - **Markdown Stylesheet** (`MarkdownStyles.uss`): Comprehensive styling for all Markdown elements
    - Paragraph spacing and margins for readability
    - Heading styles (H1-H6) with progressive font sizes and weights
    - List styles (bullets and numbered) with proper indentation and alignment
    - Horizontal rule styling for visual separators
  - **System Prompt Enhancement**: AI now instructed to format responses in GitHub-style Markdown
    - Uses headings (###) for section titles
    - Uses bulleted lists (-) and numbered lists (1. 2. etc.) for structured content
    - Avoids HTML formatting in favor of Markdown

### Changed
- **Message Display**: Assistant messages now render with full Markdown formatting instead of plain text
  - Replaced `TextField`-based text rendering with `MarkdownRenderer` for structured display
  - Text segments between code blocks are parsed and rendered as Markdown
  - Code blocks remain unchanged and display with syntax highlighting as before
  - Original message content preserved for copy functionality
- **MessageContentParser**: Updated to work with Markdown rendering pipeline
  - `formatText` parameter now defaults to `false` (Markdown rendering replaces TextFormatter)
  - Text segments passed to MarkdownRenderer instead of TextFormatter
  - Maintains backward compatibility with existing code block extraction
- **Streaming Support**: Enhanced streaming message display to support Markdown
  - During streaming, messages display as plain text for immediate feedback
  - After streaming completes, messages are re-rendered with full Markdown parsing
  - Ensures Markdown stylesheet is applied during re-render

### Fixed
- **Message Formatting**: Improved readability of assistant messages with proper document structure
  - Headings now display with appropriate font sizes and spacing
  - Lists display with proper indentation and bullet/number alignment
  - Paragraphs have consistent spacing for better readability

## [1.12.0] - 2025-11-17

### Added
- **Planning Todo Panel**: Expandable todo panel that displays planning steps and progress during plan generation and execution
  - `PlanningTodoPanelUI` component displays execution plan steps as a todo list
  - Shows progress counter in "To-dos X/Y:" format
  - Expandable/collapsible panel with expand button (+/−)
  - Minimized view shows current step description inline with progress
  - Expanded view shows full list of all steps with status indicators
  - Step status indicators: ✓ (completed), ⟳ (in progress), → (current pending), • (pending), ✗ (failed), ⊘ (skipped)
  - Panel positioned at bottom of output container with semi-transparent overlay
  - Automatically shows/hides based on orchestrator state (visible during Planning, AwaitingApproval, Executing, Paused states)
  - Expansion state persists across Unity domain reloads
  - Real-time progress updates during step execution
  - Efficient single-step updates without full panel rebuild
  - Text truncation with tooltips for long step descriptions
  - Custom USS styling via `PlanningTodoPanelStyles.uss`

### Changed
- **AIAssistantWindow**: Integrated planning todo panel into main window
  - Panel created and positioned in `CreateGUI()` method
  - Panel updated when plan is generated via `OnPlanGenerated()` event
  - Panel visibility controlled by `OnOrchestratorStateChanged()` event handler
  - Step progress updated during execution via `OnStepCompleted()` and `ExecutePlanAsync()`
  - Expansion state saved to `_savedPlanningTodoPanelExpanded` field for persistence

## [1.11.0] - 2025-11-16

### Added
- **Auto-Execute Plans**: Multi-step plans now automatically execute without requiring manual approval
  - Plans are generated and immediately executed in Auto mode
  - Planning progress displayed in conversation window: "Planning: Analyzing your request..."
  - Plan summary shown in conversation before execution begins
  - Seamless transition from planning to execution
- **File Change Tracking**: Comprehensive tracking of all file modifications during step execution
  - `FileChangeMetadata` class tracks original content, new content, and change summaries
  - Tracks change types: Created, Modified, Deleted
  - Stores backup paths for revert functionality
  - Associates changes with specific execution steps
- **File Change List UI**: Visual display of all file changes in conversation window
  - `FileChangeListUI` component displays file changes after each step
  - Shows file path, change type badge (NEW/MOD/DEL), and change summary
  - Clickable file paths open comparison window
  - Accept (✓) and Revert (✗) buttons for each file change
  - Reverted files automatically filtered from display
- **File Comparison Window**: Side-by-side comparison view for reviewing changes
  - `FileComparisonWindow` EditorWindow displays original vs modified content
  - Side-by-side layout with line numbers
  - Header shows file path, change type badge, and change summary
  - Footer with Accept, Revert, and Close buttons
  - Handles empty states for created/deleted files
  - Proper UI initialization handling to prevent display issues

### Changed
- **Multi-Step Mode Workflow**: Plans now auto-execute instead of requiring approval step
  - `OnPlanGenerated()` automatically calls `ApprovePlan()` and `ExecutePlanAsync()`
  - Execution mode set to Auto before approval
  - Plan summary displayed in conversation before execution starts
- **Step Execution**: Enhanced to track file changes during execution
  - `StepExecutor.ExecuteStepAttemptAsync()` reads original file content before changes
  - Creates `FileChangeMetadata` objects for each file modification
  - Stores file changes in `StepExecutionResult.FileChanges` list
  - File changes displayed in conversation after each step completes
- **ChatMessage**: Extended to support file change metadata
  - Added `fileChanges` property to `ChatMessage` class
  - File changes serialized with conversation history
  - File change lists displayed when rendering messages
- **ProjectOps**: Added file revert functionality
  - `RevertFileChange()` method restores files from backups
  - Handles Created, Modified, and Deleted file types
  - Deletes created files if no backup exists
  - Returns success/failure status for UI feedback

### Fixed
- **Compilation Error Retrieval**: Improved reliability of reading compile errors from the console
  - Added fallback to assembly-based approach if primary method fails
  - Improved error logging with full stack traces for debugging
  - Per-entry error handling to continue processing even if individual entries fail
  - Enhanced fallback method provides helpful guidance when errors can't be retrieved

## [1.10.0] - 2025-11-16

### Added
- **Hybrid Context-Sharing System**: Intelligent project-aware context system that balances token efficiency with contextual fidelity
  - **Project Knowledge Base**: Persistent knowledge base that parses and caches project structure
    - Automatic project scanning on initialization (limited to 1000 files)
    - Caches class outlines, dependencies, and project summaries to disk
    - Thread-safe singleton pattern with automatic cache invalidation
    - File change detection via `KnowledgeBaseAssetPostprocessor` for automatic updates
    - Cache stored in `Library/AIAssistantCache/knowledge_base.json` for fast loading
  - **Code Parsing**: Regex-based C# code parser extracts project structure
    - Extracts class names, namespaces, base classes, and interfaces
    - Parses method signatures, parameters, and field declarations
    - Builds dependency relationships between classes
    - Generates class descriptions from XML documentation comments
  - **Query Analysis**: Intelligent query analyzer determines relevant code files
    - Extracts explicit file paths from user queries
    - Identifies class names and finds matching files
    - Detects query scope (Broad, Specific, Debug) based on keywords
    - Suggests relevant files based on class relationships and dependencies
    - Event-driven architecture for UI progress updates
  - **Context Retrieval**: Detail-level-based context retrieval system
    - Four detail levels: Minimal, Summary, Standard, Full
    - Minimal: Project summary only (~100 tokens)
    - Summary: Project summary + class outlines (~500 tokens)
    - Standard: Project summary + relevant file summaries (~2000 tokens)
    - Full: Project summary + complete relevant file contents (~8000 tokens)
    - Automatic file limit enforcement (max 10 files) to prevent token overflow
  - **Iterative Refinement Handler**: Detects when LLM requests more context and automatically provides it
    - Pattern matching for context requests ("need more context", "show me the code", etc.)
    - Retrieves additional files based on LLM requests
    - Limits refinement to 5 additional files to control token usage
    - Integrates seamlessly with existing conversation flow
  - **Dependency Graph**: Tracks code dependencies across the project
    - Builds dependency relationships from namespace hierarchies
    - Tracks base classes and interface implementations
    - Provides dependency and dependent lookups for context retrieval
    - Normalized path handling for consistent lookups
  - **Thinking Panel UI**: Visual feedback system showing AI "thinking" steps
    - `ThinkingPanelUI` component displays processing steps in real-time
    - Shows steps like "Analyzing query...", "Found class: X", "Retrieving context..."
    - Status indicators: Pending, InProgress, Completed, Failed
    - Collapsible panel with progress bar and summary statistics
    - Custom USS styling with `ThinkingStepStyles.uss`
  - **Path Utilities**: Centralized path normalization utility
    - `PathUtils.NormalizePath()` ensures consistent path handling
    - Converts absolute paths to relative paths from project root
    - Handles Windows/Unix path separators
    - Used across all context system components
  - **Prompt Size Checking**: Utility for monitoring prompt token usage
    - `PromptSizeChecker` estimates token counts for prompts
    - Helps prevent token limit errors
    - Provides warnings when prompts approach limits
  - **Request Queue**: Queue system for managing API requests
    - Prevents concurrent request conflicts
    - Handles request ordering and cancellation
    - Integrates with rate limit handling

### Changed
- **AIAssistantSettings**: Extended with context system configuration options
  - `contextDetailLevel`: Default context detail level (0-3, default: 2 = Standard)
  - `autoDetectQueryScope`: Enable automatic query scope detection (default: true)
  - `enableSemanticSearch`: Enable semantic search with embeddings (default: false, future feature)
  - `knowledgeBaseAutoRefresh`: Auto-refresh knowledge base on file changes (default: true)
  - `maxProjectSummaryTokens`: Maximum tokens for project summary (default: 500)
- **PromptBuilder**: Enhanced to integrate with context-sharing system
  - `BuildMessages()` now accepts `ContextDetailLevel` parameter
  - Automatically uses `ProjectKnowledgeBase` for project context
  - Integrates `QueryAnalyzer` and `ContextRetriever` for intelligent context selection
  - Includes dependency information for context files
  - Respects detail level settings for token optimization
- **ContextCache**: Extended with knowledge base caching methods
  - `CacheClassOutline()` and `GetCachedClassOutline()` for class outline caching
  - `CacheDependencyGraph()` and `GetCachedDependencyGraph()` for dependency caching
  - Reduces redundant parsing when knowledge base is used
- **ProjectContextProvider**: Enhanced to work with knowledge base system
  - Integrates with `ProjectKnowledgeBase` for richer project summaries
  - Uses cached knowledge base data when available
  - Falls back to basic project info if knowledge base not initialized
- **AIAssistantWindow**: Integrated thinking panel and context system
  - Thinking panel displays during query analysis and context retrieval
  - Automatic knowledge base initialization on window open
  - Context detail level selector in UI
  - Progress indicators for knowledge base operations

### Fixed
- **Path Normalization**: Consistent path handling across all context system components
  - All components now use `PathUtils.NormalizePath()` for consistency
  - Prevents dependency graph lookup failures due to path mismatches
  - Handles both Windows and Unix path separators correctly

## [1.9.0] - 2025-11-16

### Added
- **Multi-Step LLM Execution Flow**: Structured "plan → approve → execute" workflow for complex tasks
  - **Plan Generation**: AI breaks down user tasks into numbered, atomic steps (2-10 steps per plan)
    - Plans generated via structured JSON output from LLM
    - Plan includes step descriptions and context file references
    - Plans validated for structure and step count before approval
  - **Plan Editor UI**: Interactive plan review and editing interface
    - View all steps in an editable list with descriptions
    - Reorder steps using up/down buttons
    - Edit step descriptions inline
    - Delete individual steps
    - Regenerate plan if unsatisfied with initial result
  - **Step Execution**: Sequential execution of plan steps with progress tracking
    - Each step executes with minimal context (only files referenced in step)
    - Step status indicators: Pending, InProgress, Completed, Failed, Skipped
    - Real-time progress updates during execution
    - Automatic retry logic (up to 2 retries) for failed steps
    - Compilation validation after code changes
  - **Execution Controls**: Pause, resume, and cancel execution at any time
    - Pause execution between steps
    - Resume from paused state
    - Cancel execution and return to idle state
  - **Context Caching**: Intelligent file content caching to reduce token usage
    - File content cached with hash-based change detection
    - Cache invalidated when files are modified
    - Reduces redundant file reads and API costs
  - **File Backup System**: Automatic backups before file modifications
    - Backups created in `Backups/` directory with timestamps
    - Backup registry tracks all backups created during execution
    - Restore functionality available for all backed up files
  - **Execution Summary**: Comprehensive summary after plan completion
    - Tracks files created, modified, and deleted
    - Step completion statistics (completed, failed, skipped)
    - Token usage tracking and cost estimation
    - Execution time measurement
  - **Execution Transcripts**: Markdown transcripts saved after execution
    - Complete execution log with step-by-step results
    - Saved to `Assets/Editor/AIAssistant/ExecutionTranscripts/` directory
    - Includes plan details, step results, and summary
  - **Token Usage Tracking**: Per-step and total token usage monitoring
    - Tracks input and output tokens for each step
    - Estimates API costs based on provider pricing
    - Token usage included in execution summary
  - **Integration with Conversation System**: Multi-step plans integrated with existing conversation history
    - Plans and execution results saved as conversation messages
    - Execution history accessible via conversation system
    - Plan context maintained across conversation sessions

### Changed
- **Mode Selection**: Added "MultiStep" mode option alongside "Chat" and "Agent" modes
  - Default mode set to "MultiStep" in `AIConfig.json`
  - Mode toggle in UI switches between Chat, Agent, and MultiStep modes
- **PromptBuilder**: Enhanced with plan-specific prompt building methods
  - `BuildPlanGenerationPrompt()` - Creates prompts for plan generation with structured output instructions
  - `BuildStepExecutionPrompt()` - Creates prompts for executing individual steps with minimal context
  - Plan prompts include JSON schema requirements for structured responses
- **AIAssistantWindow**: Extended with multi-step workflow UI
  - Plan editor panel for viewing and editing execution plans
  - Execution controls (Pause, Resume, Stop buttons)
  - Step status indicators in plan display
  - Execution progress tracking in conversation messages

## [1.8.0] - 2025-01-XX

### Added
- **External Rules Loading**: Users can now add custom rule files to automatically include in AI prompt context
  - Created `Assets/Editor/AIAssistant/Rules/` folder for user-defined rule files
  - Supports `.txt`, `.md`, and `.text` file extensions
  - Files are loaded in alphabetical order and automatically appended to system prompts
  - Rules are loaded fresh on each prompt build, allowing changes without Unity restart
  - Graceful error handling: missing folder or file read errors are logged but don't block functionality
  - Rules are appended after system prompts and project context, before user messages
  - System prompts remain hardcoded in code to prevent breaking response structure

## [1.7.1] - 2025-11-10

### Changed
- **Plugin Folder Organization**: Reorganized AIAssistant plugin folder structure for better maintainability
  - Created logical subfolders: `Core/`, `UI/`, `Styles/`, `API/`, `Agents/`, `Context/`, `Parsing/`, and `Config/`
  - Moved all C# scripts to appropriate folders based on functionality
  - Moved all USS style files to `Styles/` folder
  - Updated hardcoded paths in `AIAssistantWindow.cs` to reference new `Styles/` folder location
  - Improved code organization and navigation within the plugin

## [1.7.0] - 2025-11-10

### Added
- **Assistant Message Text Formatting**: Improved readability of assistant messages with automatic text formatting
  - **Sentence Breaks**: Automatically adds line breaks after sentences (periods) for better readability
    - Intelligently avoids breaking after decimals, URLs, file paths, version numbers, and abbreviations
    - Skips sentence breaks within list items to preserve list formatting
  - **Bullet Point Formatting**: Formats various bullet point styles (`-`, `*`, `•`) with consistent indentation and spacing
    - Normalizes different bullet styles to a consistent format
    - Handles nested bullets with proper indentation
    - Adds proper spacing before and after bullet lists
  - **Numbered List Formatting**: Formats numbered lists (`1)`, `2)`, `1.`, `2.`, etc.) with proper alignment
    - Converts inline numbered items to line-start format for better readability
    - Handles multi-line list items with proper indentation
    - Aligns numbers consistently regardless of digit count
  - **Formatting Preservation**: Original unformatted text is preserved for copy functionality
    - Users can copy the original text without formatting modifications
    - Formatting is applied only to the display, not the stored content
  - **Smart Formatting Rules**: Intelligent detection of edge cases
    - Recognizes common abbreviations (Dr., Mr., etc., i.e., e.g., etc.)
    - Detects URLs and prevents breaking within them
    - Identifies file paths and version numbers to avoid incorrect breaks
    - Handles decimal numbers and prevents breaking within them

### Changed
- **Message Display**: Assistant messages now display with improved formatting for better readability
  - Text formatting is applied automatically to all assistant messages
  - User messages remain unformatted (preserve original input)
  - Formatting works for both streaming and completed messages
- **Code Block Handling**: Text formatting is applied to text segments while preserving code blocks
  - Code blocks remain unformatted (preserve code structure)
  - Text segments between code blocks are formatted for readability
  - Formatting is integrated into the message parsing pipeline

## [1.6.0] - 2025-11-09

### Added
- **Code Block Collapse/Expand**: Code blocks in conversation messages can now be collapsed and expanded
  - Click the arrow (▼/▶) next to the language label to toggle code block visibility
  - Code blocks start expanded by default
  - Arrow indicator changes direction to reflect current state (▼ = expanded, ▶ = collapsed)
  - Improves UI organization when viewing long code snippets

### Fixed
- **JSON Parsing**: Fixed parsing errors when AI generates JSON with literal newlines in string values
  - Added `FixMalformedJson()` method to automatically escape newlines and special characters
  - Handles cases where AI generates JSON with unescaped newlines, tabs, and other control characters
  - Prevents "Invalid JSON" errors when parsing agent mode responses
- **Agent Response Formatting**: Improved display of agent mode responses
  - Comment-only actions now display formatted text instead of raw JSON
  - Agent responses are properly rebuilt after formatting to show readable content
  - Better handling of escaped content in comments and responses

## [1.5.0] - 2025-11-08

### Added
- **Conversation History System**: Continuous chat flow with persistent conversation history
  - `Conversation` and `ChatMessage` classes for managing conversation data
  - `ConversationManager` singleton for save/load/delete operations
  - Conversations automatically saved to `Assets/Editor/AIAssistant/Conversations/` directory
  - Automatic cleanup of old conversations (configurable max count, default: 50)
  - Conversation index file for fast metadata loading
- **Chat-Style UI**: Messaging app-style interface for conversations
  - `MessageBubbleUI` for displaying user and assistant messages in chat bubbles
  - `CodeBlockUI` for syntax-highlighted code blocks within messages
  - `MessageContentParser` for parsing markdown and code blocks in messages
  - Real-time streaming updates in message bubbles
  - Auto-scroll to latest message
- **Conversation History Panel**: History dropdown with advanced features
  - `ConversationUI` component for managing conversation list
  - Search functionality to find conversations by title or message content
  - Date grouping (Today, This Week, This Month, older by month/year)
  - Favorites/star functionality to mark important conversations
  - "New Conversation" button to start fresh conversations
  - Conversation selection to load and continue previous chats
- **Context Integration**: Conversation history automatically included in LLM context
  - `PromptBuilder.BuildMessages()` now accepts `Conversation` parameter
  - Previous messages from conversation included in context (configurable max, default: 20)
  - Conversation history helps AI maintain context across multiple messages
  - User message context (selection, console errors) preserved in conversation history

### Changed
- **AIAssistantWindow**: Major UI overhaul for conversation-based workflow
  - Replaced single output text field with message container showing chat bubbles
  - Added conversation header with title display and history button
  - Integrated conversation loading on window open (loads most recent conversation)
  - Auto-save conversations after each message exchange
  - Conversation title auto-generated from first user message
- **AIAssistantSettings**: Added conversation configuration options
  - `maxConversations`: Maximum number of conversations to keep (default: 50)
  - `maxHistoryMessages`: Maximum previous messages to include in context (default: 20)
  - `autoSaveConversations`: Whether to auto-save conversations (default: true)
- **PromptBuilder**: Enhanced to support conversation history
  - `BuildMessages()` method now accepts optional `Conversation` parameter
  - Automatically includes previous messages from conversation in LLM context
  - Respects `maxHistoryMessages` setting to limit context size
- **Git Ignore**: Added `Assets/Editor/AIAssistant/Conversations/` to exclude conversation files from version control

## [1.4.0] - 2025-11-08

### Added
- **Multi-Provider AI Support**: Full support for both OpenAI and Anthropic Claude AI providers
  - `APIProvider` enum and `ProviderConfig` class for provider abstraction
  - Provider-specific API handling (base URLs, endpoints, authentication headers)
  - Automatic provider detection based on selected model type
  - Support for Claude models: Claude 3 Opus, Claude 3.5 Sonnet, Claude 3 Sonnet, Claude 3 Haiku
  - Default model changed to Claude 3.5 Sonnet (ClaudeSonnet45)
- **Secure API Key Management**: Local storage system for API keys with per-provider support
  - `APIKeysConfig` class for managing API keys stored in `Assets/Editor/AIAssistant/.api_keys.json`
  - Separate API keys for OpenAI and Claude providers
  - Automatic `.gitignore` exclusion to prevent accidental commits
  - `APIKeysConfigWindow` editor window for easy API key configuration
  - Settings button (⚙) in main window to access API key configuration
- **Provider-Specific API Handling**: Intelligent handling of API differences between providers
  - Claude uses `x-api-key` header with `anthropic-version` header
  - OpenAI uses `Authorization: Bearer` header
  - Claude uses `max_tokens` parameter (not `max_completion_tokens`)
  - Automatic parameter selection based on provider and model type
  - Provider routing via `X-Provider` header for proxy compatibility

### Changed
- **Default Model**: Changed default model from GPT-5 to Claude 3.5 Sonnet (ClaudeSonnet45)
- **Model Configuration**: Added `provider` field to `ModelConfig` class
  - Models now include provider information for proper API routing
  - Model selection automatically switches to appropriate provider
- **Request Factory**: Enhanced to handle provider-specific request building
  - Provider-specific parameter handling (max_tokens vs max_completion_tokens)
  - Provider-specific temperature support (Claude supports temperature, GPT-5 doesn't)
  - Provider-specific JSON response format (OpenAI only)
- **Proxy Client**: Enhanced to handle provider-specific authentication
  - Automatic header selection based on provider type
  - Provider information included in request headers for proxy routing
  - Improved error handling for provider-specific API errors

### Fixed
- **API Key Storage**: Fixed API key persistence to use secure local storage
  - Keys stored in `.api_keys.json` (excluded from git)
  - Per-provider key management prevents key conflicts
  - Automatic key loading on window initialization

## [1.3.0] - 2025-11-06

### Added
- **GPT-5 Model Support**: Full support for GPT-5 and newer OpenAI models
  - Automatic detection of GPT-5+ models and use of `max_completion_tokens` instead of `max_tokens`
  - Special handling for GPT-5 temperature restrictions (uses default temperature of 1.0)
  - Support for GPT-4o and GPT-4oMini models
  - Default model changed to GPT-5
- **Lambda Function URL Support**: Enhanced proxy to support both API Gateway and Lambda Function URLs
  - Lambda Function URLs support up to 15 minutes timeout (vs API Gateway's 29 seconds)
  - Automatic event format normalization for seamless compatibility
  - Improved CORS configuration for Function URLs
- **Enhanced Error Handling**: Better detection and handling of Cloudflare blocking and HTML error responses
  - Detects HTML error pages and provides meaningful error messages
  - Improved timeout handling for slower models (GPT-5 requires extended timeouts)
  - Enhanced logging with masked API keys for security
- **Improved Debugging**: Comprehensive request/response logging
  - Full request logging including model, temperature, token limits, and message content
  - Response status and header logging for troubleshooting
  - Request size warnings for large file content requests

### Changed
- **System Prompt**: Simplified and optimized system prompt for better AI responses
  - More concise instructions focusing on Unity and C# best practices
  - Enhanced refactoring guidelines with incremental, safe approach
  - Better emphasis on code completeness and compilation readiness
- **Request Factory**: Enhanced token limit handling
  - Automatic detection of GPT-5+ models requiring `max_completion_tokens`
  - Conditional temperature parameter (omitted for GPT-5 models)
  - Backward compatibility with older models using `max_tokens`
- **Lambda Proxy Timeout**: Extended timeouts for GPT-5 models
  - GPT-5 non-streaming requests: 120 seconds (2 minutes)
  - File content requests: 180 seconds (3 minutes)
  - Streaming requests: 290 seconds (up to API Gateway limit)
  - Default non-streaming: 90 seconds
- **Model Configuration**: Updated default model to GPT-5
  - Added GPT5, GPT4o, GPT4oMini to ModelType enum
  - Reordered enum to prioritize newer models

### Fixed
- **Parameter Compatibility**: Fixed parameter handling for GPT-5 models
  - Correctly uses `max_completion_tokens` for GPT-5+ models instead of `max_tokens`
  - Omits temperature parameter for GPT-5 (which doesn't support custom temperature)
  - Prevents sending incompatible parameters that could cause API errors
- **Lambda Event Handling**: Fixed compatibility issues between API Gateway and Function URL event formats
  - Automatic event normalization ensures both formats work seamlessly
  - Proper header extraction for both event types
- **Error Response Parsing**: Improved handling of HTML error responses from Cloudflare or gateways
  - Detects HTML responses and extracts meaningful error messages
  - Provides specific error messages for 502, 503, and 504 status codes

## [1.2.0] - 2025-01-05

### Changed
- **Agent Mode UI Improvements**: Removed popup confirmation dialog; replaced with "Apply Changes" button positioned next to the output area for better workflow
- **Output Formatting**: Agent Mode now displays formatted, readable code suggestions instead of raw JSON responses
  - Code content is properly unescaped with correct line breaks and formatting
  - Displays action type, file path, comment, and formatted code content in a readable format
- **JSON Parser Enhancements**: Improved JSON extraction to intelligently skip non-JSON code blocks (C#, Python, JavaScript, etc.)
  - Parser now correctly identifies and extracts JSON from markdown code blocks while ignoring code examples
  - Better validation ensures only JSON matching the expected schema is parsed
  - Prevents "No JSON found" errors when responses contain code examples

### Fixed
- **Parsing Errors**: Fixed issue where parser would incorrectly extract C# code blocks as JSON, causing parse failures
- **Apply Button Visibility**: Fixed Apply button not appearing in Agent Mode after successful parsing
- **Response Display**: Fixed Agent Mode showing raw JSON with escaped sequences instead of formatted, readable code
- **Error Handling**: Improved error messages and debug logging for better troubleshooting of parsing issues

## [1.1.0] - 2024-12-28

### Added
- **Agent Mode**: New interactive mode that allows AI to automatically modify Unity project files based on structured JSON responses
  - Supports file operations: create, edit, delete, and comment-only actions
  - Automatic file path detection from user prompts
  - Full file content inclusion for better context when editing files
  - Agent mode toggle in UI with Chat/Agent selection
  - "Apply Change" button for manual application in Chat mode
  - Structured JSON response parsing from AI model
  - File operation logging to `AI_Agent_Log.txt` for audit trail
  - Configuration via `Assets/Editor/AIConfig.json` with mode, autoCommit, and contextLines settings
- **Enhanced Lambda Proxy**:
  - Automatic timeout detection for file content requests (extends to 120 seconds)
  - Improved response validation and error handling
  - Better CloudWatch logging for debugging
  - Enhanced JSON response validation
  - Header validation for API Gateway compatibility
- **Troubleshooting Documentation**:
  - `proxy/TROUBLESHOOTING_502.md` - Comprehensive guide for fixing 502 Bad Gateway errors
  - `proxy/LAMBDA_TESTING_GUIDE.md` - Guide for testing Lambda function directly
  - Test event JSON files for both agent and chat modes

### Changed
- **Prompt Builder**: Enhanced to detect file paths in prompts and automatically include full file content
- **Request Factory**: Increased max_tokens to 4000 when file content is detected in agent mode
- **Proxy Client**: Added support for non-streaming responses required for agent mode JSON parsing
- **Lambda Function**: Major improvements to error handling, timeout management, and response format validation

### Fixed
- **Lambda Timeout Issues**: Fixed 502 Bad Gateway errors caused by Lambda function timeout being too low (3 seconds) for file content requests
  - Lambda now automatically detects file content and uses extended timeout (120 seconds)
  - Added comprehensive troubleshooting guide for timeout configuration
- **Response Validation**: Enhanced validation of Lambda responses to ensure API Gateway compatibility
- **Error Handling**: Improved error messages and logging for better debugging

## [Previous Versions]

_Note: Previous versions were not tracked in this changelog._
