---
name: ui-toolkit-uxml-uss
description: "Runtime UI Toolkit: UXML, USS selectors/precedence, themes, UIDocument, C# queries, binding."
requires:
  unity: ">=6000.0"
tools: [assets]
---

# UI Toolkit: UXML and USS

## When this applies

Building or fixing runtime (in-game) UI with UI Toolkit. If the project's UI stack isn't known, run
`ui-framework-detection` first; a uGUI project usually keeps uGUI. The pieces:

- **UXML** (`.uxml`, a VisualTreeAsset): the element tree. **USS** (`.uss`, a StyleSheet): the styles.
  **TSS** (`.tss`): a theme, a USS file that mostly `@import`s others.
- **Panel Settings** asset: how a panel renders (Theme Style Sheet, Scale Mode, Reference Resolution, Sort Order,
  Target Texture, Text Settings).
- **UI Document** component on a GameObject: `sourceAsset` (the UXML) and `panelSettings`. Several UI Documents can
  share one Panel Settings, and then share one panel and one focus navigation.

What the assistant can and can't do here:

- It writes `.uxml`, `.uss`, `.tss` and C# files as file changes in a plan step, which the user reviews. They are not
  tool calls. It reads existing ones with `read_file` and finds them with `list_files` (`Assets/**/*.uxml`) or
  `find_assets` (type `VisualTreeAsset`, `StyleSheet`, `PanelSettings`). `grep` searches only indexed C# files, so it
  can't search UXML or USS.
- It doesn't edit in UI Builder; the user can open the UXML there afterwards.

## Steps

1. **Panel Settings.** `find_assets` with type `PanelSettings`. If there is none, the user creates one (Assets >
   Create > UI Toolkit > Panel Settings), or uses the Hierarchy's UI Toolkit > UI Document item, which creates a Panel
   Settings asset, a default runtime theme and a GameObject with a UI Document in one go. Read its fields with
   `get_asset_info`; set them with `update_asset` in a plan step (send the names `get_asset_info` lists). For
   screens that must fit many resolutions, Scale Mode Scale With Screen Size with a Reference Resolution is the usual choice.
2. **UXML.** One root `ui:UXML` element; give elements a `name` for code and USS classes for styling:

   ```xml
   <ui:UXML xmlns:ui="UnityEngine.UIElements">
       <Style src="MainMenu.uss" />
       <ui:VisualElement name="menu" class="panel">
           <ui:Label text="Main menu" class="title" />
           <ui:Button name="play" text="Play" class="menu-button" />
           <ui:Toggle name="music" label="Music" />
       </ui:VisualElement>
   </ui:UXML>
   ```

   `<Style src>` is relative to the UXML file, or absolute from the project (`/Assets/UI/MainMenu.uss` or
   `project://database/Assets/UI/MainMenu.uss`). Runtime UXML must not use `UnityEditor.UIElements` elements.
3. **USS.** Selectors: type (`Button`), class (`.menu-button`), name (`#play`), universal (`*`), descendant
   (`.panel Label`), child (`.panel > Label`), several at once (`Button.menu-button`), and pseudo-classes
   (`:hover`, `:active`, `:focus`, `:checked`, `:disabled`). Layout is flexbox (the default direction is column);
   lengths are `px`, `%` or `auto`. Variables: `--accent: #3a7bd5;` then `color: var(--accent);`.

   ```css
   .panel { flex-grow: 1; align-items: center; justify-content: center; }
   .menu-button { width: 240px; height: 48px; font-size: 20px; }
   .menu-button:hover { background-color: var(--accent); }
   ```
4. **Theme.** The Panel Settings' Theme Style Sheet should import Unity's default runtime theme, or the built-in
   controls lose their look: `@import url("unity-theme://default");` (this URL works only for the default theme),
   then `@import` the project's own USS files. A TSS on Panel Settings is not a project-wide style; UXML still
   references its own USS.
5. **UI Document**, in a plan step (the analysis turn only previews these): `create_gameobject`, then `add_component`
   type `UIDocument` and `update_component` with `fields` `{"sourceAsset": "Assets/UI/MainMenu.uxml",
   "panelSettings": "Assets/UI/PanelSettings.asset"}` (reference fields take an asset path; `get_components` shows the
   field names), then `save_scene`.
6. **C#.** A MonoBehaviour on the same GameObject queries the tree in `OnEnable`, because the UI Document builds its
   tree in `OnEnable` and clears it in `OnDisable`, so references from an earlier enable are stale:

   ```csharp
   using UnityEngine;
   using UnityEngine.UIElements;

   public class MainMenu : MonoBehaviour
   {
       Button _play;
       void OnEnable()
       {
           var root = GetComponent<UIDocument>().rootVisualElement;
           _play = root.Q<Button>("play");          // by name; root.Q(className: "menu-button") by class
           _play.clicked += OnPlay;
           root.Q<Toggle>("music").RegisterValueChangedCallback(e => Debug.Log(e.newValue));
       }
       void OnDisable() { if (_play != null) _play.clicked -= OnPlay; }
       void OnPlay() => Debug.Log("Play");
   }
   ```

   In the plan step that applies the file change, follow it with `recompile_scripts` and `get_console`.
7. **Runtime data binding** (in 6000.0 and later) binds a property of any C# object to a control property: set
   `element.dataSource`, then `field.SetBinding("value", new DataBinding { dataSourcePath = new
   PropertyPath(nameof(Settings.volume)) })`. A bindable C# property needs `[CreateProperty]` (namespace
   `Unity.Properties`). Check the exact API with `unity_api` (the `docs` family) before writing it.

## Precedence

- Same style sheet: the more specific selector wins; equal specificity, the later rule wins.
- Specificity: name, then class, then type, then universal.
- Different style sheets: project style sheets beat Unity's default ones; then specificity; then the sheet applied
  lower in the hierarchy; then the later rule.
- Styles that target the element beat inherited ones; inline UXML `style="..."` beats USS; styles set from C#
  (`element.style.width = 200`) beat both. USS has no `!important`.

## Verify

- `set_play_mode` to enter Play mode, load the `playtest` family, then `capture_ui_element` with `target` set to the
  UI Document's GameObject path and `query` `#play` crops a screenshot of the button; `ui_action` `action:"click"`
  with the same `target` and `query` clicks it (`set_text`, `set_value`, `submit` and `scroll` also work). Both need
  Allow Play Mode Control. `get_console` shows the handler's log.
- A panel without a Target Texture draws only in Play mode or the Game view; the Scene view doesn't show it.

## Pitfalls

- **Nothing shows:** the UI Document has no Panel Settings, the root element has no size (add `flex-grow: 1`), or
  another panel with a higher Sort Order covers it.
- **Default controls look unstyled:** the theme doesn't import `unity-theme://default`.
- **`Q` returns null:** wrong name (names are case-sensitive and set with `name=`, not `text=`), or a query that runs before the
  tree exists.
- **Mixed with uGUI:** once a uGUI EventSystem is in the scene it drives UI Toolkit input too; see
  `ui-framework-detection`.
- **CSS habits that don't carry over:** no `!important`, no `display: grid` (flexbox only), and only the properties
  the USS reference lists.

## Docs

The Manual links are the 6000.3 pages; for 6000.0, change `6000.3` to `6000.0` in the URL. `unity_docs` (the `docs` family) reads them.

- [Get started with runtime UI](https://docs.unity.com/en-us/engine/6000.3/manual/uitoolkits/uielements/uie-support-for-runtime-ui/uie-get-started-with-runtime-ui.md)
- [Introduction to UXML](https://docs.unity.com/en-us/engine/6000.3/manual/uitoolkits/uielements/uie-structure-ui/uie-uxml/uie-writing-uxmltemplate.md)
- [Find visual elements with UQuery](https://docs.unity.com/en-us/engine/6000.3/manual/uitoolkits/uielements/uie-structure-ui/uie-uxml/uie-uquery.md)
- [Introduction to USS](https://docs.unity.com/en-us/engine/6000.3/manual/uitoolkits/uielements/uie-uss/uie-about-uss.md)
- [Selector precedence](https://docs.unity.com/en-us/engine/6000.3/manual/uitoolkits/uielements/uie-uss/selectors/selector-precedence.md)
- [Best practices for USS](https://docs.unity.com/en-us/engine/6000.3/manual/uitoolkits/uielements/uie-uss/writing-style-sheets.md)
- [Theme Style Sheet (TSS)](https://docs.unity.com/en-us/engine/6000.3/manual/uitoolkits/uielements/uie-uss/uie-tss.md)
- [UI Document component](https://docs.unity.com/en-us/engine/6000.3/manual/uitoolkits/uielements/uie-support-for-runtime-ui/uie-render-runtime-ui/uie-create-ui-document-component.md)
- [Panel Settings properties reference](https://docs.unity.com/en-us/engine/6000.3/manual/uitoolkits/uielements/uie-support-for-runtime-ui/uie-render-runtime-ui/uie-runtime-panel-settings.md)
- [Runtime data binding](https://docs.unity.com/en-us/engine/6000.3/manual/uitoolkits/uielements/uie-data-binding/uie-runtime-binding.md)
- [Create a runtime binding in C# scripts](https://docs.unity.com/en-us/engine/6000.3/manual/uitoolkits/uielements/uie-data-binding/uie-runtime-binding/types.md)
