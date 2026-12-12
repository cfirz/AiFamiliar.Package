---
name: ui-framework-detection
description: "Detect the UI stack (UI Toolkit, uGUI, IMGUI, TextMeshPro) and pick one for new UI."
requires:
  unity: ">=6000.0"
packages:
  com.unity.ugui: ">=2.0.0"
tools: [diagnostics, settings]
---

# UI framework detection

## When this applies

Before writing or changing UI when it isn't clear what the project already uses, or when the user asks "should this
be UI Toolkit or uGUI?". Unity has three UI systems:

- **UI Toolkit**: UXML documents, USS style sheets, a UI Document component and a Panel Settings asset. Built into the
  engine. Retained mode, web-like.
- **uGUI (Unity UI)**: GameObjects under a Canvas (Image, Button, ScrollRect...), driven by an EventSystem. It is the
  `com.unity.ugui` package (2.0 on Unity 6), which also contains **TextMesh Pro** (TMP).
- **IMGUI**: code-only `OnGUI` calls. Today it is for editor tools and quick debug overlays, not shipped game UI.

Unity's comparison page (6000.0 and 6000.3 alike) recommends **uGUI for runtime UI with UI Toolkit as the
alternative**, and **UI Toolkit for Editor UI with IMGUI as the alternative**. The decisions:

- **Follow the project.** A project with working uGUI screens keeps uGUI for new screens unless the user asks to
  migrate; mixing frameworks per screen costs two input paths, two styling systems and two text stacks.
- **New runtime UI, no existing stack:** uGUI when designers author in the scene, when UI needs keyframed animation
  (Animation clips, Timeline) or serialized UnityEvents, or when scripts reference UI objects from MonoBehaviours.
  UI Toolkit for UI-heavy projects (menus and HUDs across many resolutions), global styling, data binding, transition
  animations, textureless elements, SVG, and right-to-left text. For world-space and VR UI, the 6000.3 page names UI
  Toolkit (its World Space panel mode is documented from 6000.3, not in 6000.0); on 6000.0 the page names uGUI.
- **Editor UI** (custom inspectors, windows): UI Toolkit; IMGUI only for small or legacy tools.
- **Text in uGUI:** TextMeshPro (`TextMeshProUGUI`), not the legacy `Text` component. UI Toolkit has its own text
  engine (TextCore) and its own font assets; TMP font assets don't apply to it (see `tmp-fonts-cjk`).

## Steps

1. `detect_ui_frameworks` (optional `folder`, default `Assets`, which must be `Assets` or a folder under it;
   `include_samples`, default true, adds up to 5 sample paths per category). It counts:
   - ui_toolkit: UI Documents in the loaded scenes, Panel Settings assets, `.uxml`, `.uss` and `.tss` files;
   - ugui: whether the package's types exist, Canvases (and world-space ones), EventSystems, uGUI components by type,
     and prefabs that contain a Canvas (up to 500 prefabs; `truncated` says when the cap was hit);
   - text_mesh_pro: whether TMP's types exist, `TextMeshProUGUI` and 3D `TextMeshPro` components, TMP font assets,
     and legacy uGUI `Text` components in the scenes;
   - imgui: scripts with an `OnGUI` method, split into runtime and Editor-only (up to 3,000 scripts).

   Then a `verdict` with a `reason` and `notes`. Only **loaded** scenes are counted; scenes that aren't loaded are
   reported, not counted. `list_scenes` lists them: ask the user to open the ones that hold the UI, or open them in a
   plan step with `load_scene` `mode:"additive"` (it can't run on the analysis turn), then run the tool again.
2. Check the input side: `get_project_settings` `section:"player"` returns `activeInputHandling` (`input_manager`,
   `input_system` or `both`). `find_gameobjects` with `component:"EventSystem"`, then `get_components` on it,
   shows which input module it has.
3. Read the samples before deciding. A `.uxml` under an `Editor` folder is editor UI, not game UI: it is reported as
   `uxml_in_editor_folders` and left out of the verdict. Editor-only `OnGUI` scripts are left out the same way.

## Acting on the verdict

- **ui_toolkit**: build new screens as UXML + USS with a UI Document (`ui-toolkit-uxml-uss`). A UI Document without a
  Panel Settings asset renders nothing; the notes say when none was found in the folder.
- **ugui**: build with GameObjects in a plan step (`create_gameobject`, `add_component`, `set_rect_transform`,
  `update_component`; the analysis turn only previews them).
  Use TMP for text; if TMP is installed but unused and legacy `Text` is everywhere, ask before converting.
- **mixed**: find out which screens use which (the samples list paths). Keep each screen in one framework and see the
  pitfalls below.
- **imgui**: runtime `OnGUI` only. Fine for a debug overlay; for real game UI, propose uGUI or UI Toolkit.
- **none**: no UI yet. Ask the user which framework they want, with the trade-offs above, before creating anything.

## Verify

- After changes, run `detect_ui_frameworks` again; the counts should move the way the plan said.
- In Play mode, `ui_action` and `capture_ui_element` (load the `playtest` family; both need Allow Play Mode Control)
  click a control and crop a screenshot of it, for uGUI objects and for UI Toolkit elements found with a `query`.

## Pitfalls

- **Both frameworks in one scene need one EventSystem.** UI Toolkit has a built-in event system when no EventSystem
  exists. Once an EventSystem is in the scene, UI Toolkit creates `PanelRaycaster` and `PanelEventHandler` per panel
  and stops its own input processing, so the EventSystem's input module drives both.
- **Match the input module to Active Input Handling.** Input Manager (Old): Standalone Input Module. Input System
  Package (New): Input System UI Input Module. A Standalone module with the new Input System active gives dead UI.
- **Draw order across frameworks** follows the Panel Settings `Sort Order` against the Canvas sorting order; pointer
  events go to whichever is on top, and selecting a uGUI object takes focus away from UI Toolkit panels.
- **Coordinates differ:** uGUI screen positions start bottom-left, UI Toolkit panel positions top-left.
- **Counts are lower bounds** when `truncated` is true, and unloaded scenes are invisible to the tool.
- **Canvases without an EventSystem** draw but don't receive clicks; the notes flag it.
- The tool scans assets and scripts under the folder, not `Packages/`; UI that lives in a package is not counted.

## Docs

The Manual links are the 6000.3 pages; for 6000.0, change `6000.3` to `6000.0` in the URL (the World Space UI page
exists in 6000.3 only). `unity_docs` (the `docs` family) reads them.

- [Comparison of UI systems in Unity](https://docs.unity.com/en-us/engine/6000.3/manual/uitoolkits/ui-system-compare.md)
- [Runtime UI event system and input handling](https://docs.unity.com/en-us/engine/6000.3/manual/uitoolkits/uielements/uie-support-for-runtime-ui/uie-render-runtime-ui/uie-runtime-event-system.md)
- [FAQ for input and event systems with UI Toolkit](https://docs.unity.com/en-us/engine/6000.3/manual/uitoolkits/uielements/uie-support-for-runtime-ui/uie-render-runtime-ui/uie-faq-event-and-input-system.md)
- [Migrate from uGUI to UI Toolkit](https://docs.unity.com/en-us/engine/6000.3/manual/uitoolkits/uielements/uie-migration-guides/uie-transitioning-from-ugui.md)
- [Migrate from IMGUI to UI Toolkit](https://docs.unity.com/en-us/engine/6000.3/manual/uitoolkits/uielements/uie-migration-guides/uie-imgui-migration.md)
- [World Space UI (6000.3)](https://docs.unity.com/en-us/engine/6000.3/manual/uitoolkits/uielements/uie-support-for-runtime-ui/world-space-ui.md)
- [uGUI package manual](https://docs.unity3d.com/Packages/com.unity.ugui@2.0/manual/index.html)
- [Event System (uGUI)](https://docs.unity3d.com/Packages/com.unity.ugui@2.0/manual/EventSystem.html)
- [TextMesh Pro (uGUI 2.0)](https://docs.unity3d.com/Packages/com.unity.ugui@2.0/manual/TextMeshPro/index.html)
