---
name: localization
description: "Localization 1.5: locales, string/asset tables, Smart Strings, TMP, UI Toolkit, CSV/XLIFF."
requires:
  unity: ">=6000.0"
packages:
  com.unity.localization: ">=1.5.0"
tools: [packages, assets, docs]
---

# Localization (com.unity.localization)

## When this applies

The user wants the game in more than one language, a language menu, per-language assets (voice, textures, fonts),
or to send strings to translators. This guide was checked against **Localization 1.5.13** (September 2026), the
version the 6000.0 and 6000.3 Manuals list as released. It installs Addressables as a dependency: localized tables
and Locales are Addressable assets.

Check first: `list_packages` with `name:"localization"`; `find_assets` once per type (`type:"LocalizationSettings"`,
then `"StringTableCollection"`, then `"Locale"`) shows what already exists. For the UI side,
`detect_ui_frameworks` (load the `diagnostics` family) says whether the project uses uGUI, TextMesh Pro (TMP)
or UI Toolkit.

Decisions to make with the user:
- **Locales** and the **project locale** (the language the game is written in, English by default).
- **Startup locale**: the Locale Selectors are tried top-down until one returns a Locale: Command Line
  (`-language=ja`), System (device language), Specific (a fixed Locale) and Player Pref (the player's saved choice).
  Player Pref must sit above System, or the device language always wins over the saved choice.
- **Table layout**: one String Table Collection per area (UI, dialogue, items) keeps translator files small.
- **Preloading**: tables load on first use unless marked Preload; the settings' Preload Behavior chooses No
  Preloading, the selected locale, the selected locale and fallbacks, or all locales.
- **Translation pipeline**: CSV, XLIFF (1.2 or 2.0) or Google Sheets (below).

## Steps

1. **Install.** `add_package` `identifier:"com.unity.localization"` (or the version `search_packages` recommends), as
   the last call of its own plan step; Unity reloads scripts afterwards.
2. **Settings and Locales (the user does these).** Edit > Project Settings > Localization > **Create** makes the
   Localization Settings asset. In the same page, **Locale Generator** > tick languages > **Create Locales**; this
   saves each Locale as an Addressable asset with the `Locale` label, which is how the player finds it. Don't make
   Locales with `create_scriptable_object`: the file would lack that Addressables entry and label. Make the settings
   from this page too, not by tool. Then add a Locale to the **Specific Locale Selector** as the fallback.
3. **Tables (the user, or an import).** Window > Asset Management > Localization Tables > **New Table Collection**,
   Type **String Table Collection** (or **Asset Table Collection** for textures, audio, fonts, prefabs), choose the
   Locales, **Create**. Add keys with **New Entry**. A collection is a Shared Table Data asset plus one table per
   Locale, kept in step by the window; editing those assets with `update_asset` risks mismatched key IDs. To add many
   strings, write a CSV (below) as a file change in a plan step, then have the user import it.
4. **Smart Strings.** Mark an entry Smart in the entry's ⋮ menu (Smart Format). Placeholders: `{0}`, named `{Name}`,
   plurals `{0:plural:{} apple|{} apples}`. Arguments come from code (`LocalizedString.Arguments`), the component's
   Local Variables, or a global Variables Group added under Smart Format > Sources.
5. **uGUI and TMP text.** In the Editor: right-click a Text or Text - TextMeshPro component > **Localize** adds a
   **Localize String Event** wired to the text. With tools, in a plan step:
   - `add_component` `type:"LocalizeStringEvent"` on the text's GameObject (it does not auto-wire);
   - `get_components` with `include_fields:true` to read its String Reference fields, then `update_component` with
     the table and entry fields exactly as shown; if they don't take, the user picks the entry in the String
     Reference pop-up;
   - `wire_unity_event` with `path:<the text's GameObject>`, `component:"LocalizeStringEvent"`,
     `event:"OnUpdateString"`, `action:"add"`, `listener:{target_path:<same GameObject>, component:"TextMeshProUGUI",
     method:"text"}` with no `argument`, so the event passes the localized string (`component:"Text"` for legacy
     Text). `action:"list"` shows what is wired.
   The same pattern covers **LocalizeSpriteEvent**, **LocalizeTextureEvent**, **LocalizeAudioClipEvent** and
   **LocalizeStringListEvent** (dropdowns, 1.5.12+).
6. **UI Toolkit (Unity 6+).** Localization uses data bindings: in UI Builder, right-click a field > Add binding, or in
   UXML add a `<Bindings>` child with `<LocalizedString property="text" table="UI" entry="PLAY" />` (namespace
   `UnityEngine.Localization`; `table` can be `GUID:...`, `entry` can be `Id(...)`). In C#:
   `label.SetBinding("text", new LocalizedString("UI", "PLAY"))`. There is no file-writing tool, so `.uxml` and C#
   are file changes in a plan step. Dropdown choices bind to a LocalizedStringList (1.5.12+).
7. **Language menu.** A script (C# in an earlier plan step) waits for `LocalizationSettings.InitializationOperation`,
   lists `LocalizationSettings.AvailableLocales.Locales`, and sets `LocalizationSettings.SelectedLocale`. Keep the
   Player Pref selector above System so the choice sticks; the user reorders selectors in Project Settings >
   Localization (the tools can't: they read back as `[ManagedReference]`). Confirm members with `unity_api` when unsure.
8. **Settings fields.** `get_asset_info` on the Localization Settings asset shows its fields (preload, initialize
   synchronously); change one with `update_asset` in a plan step. Selectors and providers that read
   back as `[ManagedReference]` can't be set by the tools: the user edits them in Project Settings > Localization.
9. **Builds.** Localized content ships through Addressables. Either the user builds it (Window > Asset Management >
   Addressables > Groups > Build > New Build > Default Build Script) before each player build, or turns on **Build
   Addressables on Player Build** in the Addressable Asset Settings. Run Window > Asset Management > Addressables >
   Analyze: the three Localization rules (Locales, String Tables, Asset Tables) find and fix group and label problems.

## Translators: import and export

- **CSV**: in the collection's ⋮ menu, Export > CSV (or CSV With Comments); Import > CSV replaces, CSV (Merge) updates
  only the rows in the file. A Key or Id column is required, one column per Locale. Turn on **Include Id** in the CSV
  extension, or a renamed key comes back as a new key.
- **XLIFF**: Localization Tables window > Export > XLIFF (1.2 is the most widely supported); import a file, a
  directory, or into one collection.
- **Google Sheets**: needs a Google Cloud project and a Sheets Service Provider asset on the collection's Google Sheet
  extension. An API key can only pull; OAuth can push and pull. **Remove Missing Pulled Keys** deletes keys absent
  from the sheet.

## TMP fonts and CJK

Read `tmp-fonts-cjk` before adding Chinese, Japanese or Korean. Each CJK language needs its own font asset (shared
code points draw differently). Swap fonts per locale with Localized Property Variants (Window > Asset Management >
Localization Scene Controls > Track Changes, then change the TMP font while that Locale is active; TMP is supported),
or an Asset Table entry of `TMP_FontAsset` loaded through `LocalizedTmpFont` in a script (1.5 has no TMP font
component). For static atlases, export the collection to CSV and feed that language's column to the Font Asset
Creator's Characters from File.

## Verify

- `get_console` is clean after the install and the recompile.
- Play mode: the Game view's Locale dropdown switches languages (Edit > Preferences > Localization if it is hidden).
- Missing entries show the String Database's **No Translation Found Format** text, or the fallback Locale's value when
  Use Fallback is on.
- A Pseudo-Locale (Assets > Create > Localization > Pseudo-Locale) exposes truncation, hard-coded strings that skip
  the tables, and missing glyphs before real translations arrive.
- A player build shows translated text: if it shows keys or nothing, the Addressables content wasn't built.

## Pitfalls

- **Initialize Synchronously** blocks the main thread and isn't supported on WebGL.
- Removing the `Locale` label hides a Locale from the player.
- An asset already in a group the localization system doesn't manage stays there unless **Always Move To
  Localization Group** is on in Addressable Group Rules.
- `GetLocalizedString` with arguments always regenerates the string; don't call it every frame.
- The plain CSV import replaces a table's contents; test on a copy, or use CSV (Merge).

## Docs

`unity_docs` (the `docs` family) reads these with `url`; package pages are pinned to 1.5.

- [Localization in the 6000.3 package list](https://docs.unity.com/en-us/engine/6000.3/manual/packages-list/packages-all/pack-safe/com-unity-localization.md)
- [Quick start guide](https://docs.unity3d.com/Packages/com.unity.localization@1.5/manual/QuickStartGuide.html)
- [Localization Settings](https://docs.unity3d.com/Packages/com.unity.localization@1.5/manual/LocalizationSettings.html)
- [Locale Selector](https://docs.unity3d.com/Packages/com.unity.localization@1.5/manual/LocaleSelector.html)
- [Addressables integration](https://docs.unity3d.com/Packages/com.unity.localization@1.5/manual/Addressables.html)
- [Component Localizers](https://docs.unity3d.com/Packages/com.unity.localization@1.5/manual/ComponentLocalizers.html)
- [Smart Strings](https://docs.unity3d.com/Packages/com.unity.localization@1.5/manual/Smart/SmartStrings.html)
- [UI Toolkit](https://docs.unity3d.com/Packages/com.unity.localization@1.5/manual/UIToolkit.html)
- [Localized Property Variants](https://docs.unity3d.com/Packages/com.unity.localization@1.5/manual/LocalizedPropertyVariants.html)
- [Asset Tables](https://docs.unity3d.com/Packages/com.unity.localization@1.5/manual/AssetTables.html)
- [CSV](https://docs.unity3d.com/Packages/com.unity.localization@1.5/manual/CSV.html)
- [XLIFF](https://docs.unity3d.com/Packages/com.unity.localization@1.5/manual/XLIFF.html)
- [Google Sheets authentication](https://docs.unity3d.com/Packages/com.unity.localization@1.5/manual/Google-Sheets-Configuring-Authentication.html)
- [Syncing with Google Sheets](https://docs.unity3d.com/Packages/com.unity.localization@1.5/manual/Google-Sheets-Syncing-StringTableCollections.html)
- [Pseudo-Localization](https://docs.unity3d.com/Packages/com.unity.localization@1.5/manual/Pseudo-Localization.html)
- [Scripting](https://docs.unity3d.com/Packages/com.unity.localization@1.5/manual/Scripting.html)
- [LocalizeStringEvent API](https://docs.unity3d.com/Packages/com.unity.localization@1.5/api/UnityEngine.Localization.Components.LocalizeStringEvent.html)
- [LocalizedTmpFont API](https://docs.unity3d.com/Packages/com.unity.localization@1.5/api/UnityEngine.Localization.LocalizedTmpFont.html)
- [Build Addressables with a player build (Addressables 2.10)](https://docs.unity3d.com/Packages/com.unity.addressables@2.10/manual/build-player-builds.html)
