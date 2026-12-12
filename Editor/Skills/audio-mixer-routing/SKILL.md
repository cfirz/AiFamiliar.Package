---
name: audio-mixer-routing
description: "Route AudioSources to mixer groups; snapshots, exposed params, SetFloat in dB, ducking."
requires:
  unity: ">=6000.0"
tools: [assets, docs]
---

# Audio Mixer routing

## When this applies

The user wants volume sliders (music, SFX, voice), a pause or underwater mood, music that ducks under dialogue, or
asks why a sound ignores the mixer. Clip import settings (load type, compression, memory) are a different job: load
the `audio-optimization` skill for those.

How a mixer is built (Manual, *Introduction to the Audio Mixer*): a `.mixer` asset holds a tree of **groups**
(always a **Master** group) and **snapshots**, both as sub-assets of the file. An AudioSource's **Output**
(`AudioSource.outputAudioMixerGroup`) names one group; with None it bypasses every mixer. Distance attenuation and
spatialization happen at the source, before the mixer. A mixer's own output can feed a group of another mixer.

Decisions to make with the user:

- **Groups.** Usually Master > Music, SFX (> UI, Footsteps...), Voice, Ambience. One group per category the player
  or the game controls separately.
- **Runtime control.** Exposed parameters with `AudioMixer.SetFloat` for settings sliders; snapshots for whole-mix
  moods (pause, combat, underwater). A parameter set with `SetFloat` stops following snapshots until `ClearFloat`.
- **Ducking.** A Duck Volume effect on the group to lower (Music), fed by a Send on the trigger group (Voice).

## What AI Familiar can and can't do

- **Can't create** a mixer, a group, a snapshot, an effect, a send or an exposed parameter. Unity has no public API
  for any of these: the Scripting API (6000.0 and 6000.3) has only `AudioMixer` (`outputAudioMixerGroup`,
  `updateMode`, `FindMatchingGroups`, `FindSnapshot`, `GetFloat`, `SetFloat`, `ClearFloat`,
  `TransitionToSnapshots`), `AudioMixerGroup` (`audioMixer`), `AudioMixerSnapshot` (`TransitionTo`) and
  `AudioMixerUpdateMode` (`AudioMixerPlayable` is a Playables node, not a mixer asset), and nothing for mixers
  under `UnityEditor`. Don't write a `.mixer` with `update_asset`
  either: it is a raw serialized write that bypasses the Audio Mixer window's consistency checks.
- **Can** find mixers, list their groups and snapshots, route sources to groups, assign mixer, group and snapshot
  references to script fields, and write the scripts that call the runtime API.

## Steps

1. **Find what exists (analysis turn).** `find_assets` with `extension:".mixer"` lists the mixers.
   `get_asset_info` with `path` set to one lists the objects the file holds (`subAssets`, `{name, type}`): the
   groups and snapshots by name (the types may read as Unity's internal controller classes). Exposed parameter
   names aren't in `get_asset_info`'s fields; they are in the file's YAML (`read_file` on the `.mixer` with text
   serialization; look for `m_ExposedParameters`), or the user reads them from the window's **Exposed Parameters** list.
   `find_gameobjects` with `component:"AudioSource"` lists the sources in the open scenes; `get_components` with
   `include_fields:true` shows each one's output under `OutputAudioMixerGroup` (`{assetPath, guid, subAsset, ...}`,
   the group's name in `subAsset`; `null` means None).
2. **Create what's missing (the user, in the Editor).** Give exact steps; the Manual documents these:
   - Create a mixer from the Project window's **Create** menu (its Audio Mixer item), or with **+** in the
     **Mixers** panel of the **Audio Mixer** window, which opens when you double-click a `.mixer` asset.
   - Groups: in the **Hierarchy** panel, right-click a group > **Add child group** / **Add sibling group**, or
     select a group and press **+**. Right-click > **Rename** to name it (scripts and AI Familiar find it by name).
   - Snapshots: **+** in the **Snapshots** panel, then name it; right-click > **Set as Start Snapshot**. Edits in the
     window change the selected snapshot.
   - Exposed parameter: select the group, right-click a parameter's name in its Inspector (Volume, Pitch, Send
     Level, an effect's parameter) > **Expose ... to script**, then rename it under **Exposed Parameters** (for
     example `MusicVolume`).
   - Ducking: on the Music group **Add Effect** > **Duck Volume**; on the Voice group **Add Effect** > **Send**,
     pick the Duck Volume as its receiver and raise **Send Level** (a new Send starts at -80 dB, silent).
   - Chaining mixers: drag one mixer onto another in the **Mixers** panel and pick the target group.
3. **Route sources (plan step).** `update_component` with `type:"AudioSource"` and
   `fields:{"outputAudioMixerGroup": {"asset": "Assets/Audio/Main.mixer", "sub_asset": "SFX"}}`: always pass
   `sub_asset` with the group's name. `update_component` adds the AudioSource if the object has none. On the analysis turn
   it is a preview; it applies in a plan step and Ctrl+Z reverts it. For a prefab, edit it in an `open_prefab`
   session, then `save_prefab`. `null` clears the output.
4. **Script fields.** A field typed `AudioMixer` takes the bare `.mixer` path; `AudioMixerGroup` and
   `AudioMixerSnapshot` fields take `{"asset": ..., "sub_asset": "<name>"}` the same way, through
   `update_component` (scene objects) or `update_asset` (a ScriptableObject).
5. **Runtime code (a C# file change in a plan step, before any step that uses it).**
   - Volume slider, linear 0..1 to decibels (the Attenuation range is -80 dB, silence, to +20 dB):
     `mixer.SetFloat("MusicVolume", Mathf.Log10(Mathf.Max(value, 0.0001f)) * 20f);` (0.0001 maps to -80 dB).
     The parameter takes dB, so passing the raw slider value is the classic bug.
   - Call `SetFloat` from `Start` or later: the Scripting API says not to call it in `Awake`, `OnEnable` or
     `RuntimeInitializeLoadType.AfterSceneLoad`. It returns false when the name isn't exposed.
   - Read back with `GetFloat`; `ClearFloat` hands the parameter back to the snapshots.
   - Moods: `mixer.FindSnapshot("Paused").TransitionTo(0.3f);` (exact name), or `TransitionToSnapshots` with
     weights for a blend. Set `updateMode` to `UnscaledTime` when transitions must run while `Time.timeScale` is 0.
   - Code-side group lookup: `FindMatchingGroups("SFX")` matches a substring of the group path
     (`Master/SFX/UI`), so it can return several.
   - Save settings with `PlayerPrefs` and re-apply them in `Start`.

## Verify

- `get_components` `include_fields:true` on a routed source shows `OutputAudioMixerGroup` with the mixer's
  `assetPath` and the group name in `subAsset` (`null` = None).
- `get_console` after a Play-mode run: no errors from `SetFloat` callers; log its return value while testing.
- In Play mode the window's VU meters show which groups carry signal. To mix live, the user turns on **Edit in
  Play Mode** in the group's Inspector; those edits change the current snapshot.

## Pitfalls

- **Output left at None** is the usual reason a source ignores mixer volume. Prefab instances can override it.
- **Linear values into a dB parameter:** 0.5 sets +0.5 dB (full volume), not half; use the log formula.
- **`SetFloat` locks the parameter** away from snapshots: transitions no longer move it until `ClearFloat`.
- **Duplicate group names** in one mixer make a `sub_asset` lookup ambiguous; rename them in the window.
- **Web builds** support only group volume (`SetFloat` on volume); other parameters and effects don't apply.
- **Solo on a Receive** silences it by design; check Solo/Mute/Bypass (S, M, B) before debugging code.

## Docs

The Manual and Scripting API links are the 6000.3 pages; for 6000.0, change `6000.3` to `6000.0` in the URL (every
page below exists in both). `unity_docs` (the `docs` family) reads them; `unity_api` checks a member in this Editor.

- [Audio Mixer](https://docs.unity.com/en-us/engine/6000.3/manual/audio/mixer.md)
- [Introduction to the Audio Mixer](https://docs.unity.com/en-us/engine/6000.3/manual/audio/mixer/overview.md)
- [Specifics on the Audio Mixer window](https://docs.unity.com/en-us/engine/6000.3/manual/audio/mixer/specifics.md)
- [AudioGroup Inspector (effects, sends, ducking, exposed parameters)](https://docs.unity.com/en-us/engine/6000.3/manual/audio/mixer/inspectors.md)
- [Audio in Web](https://docs.unity.com/en-us/engine/6000.3/manual/platform-specific/webgl/develop/audio.md)
- [AudioMixer](https://docs.unity.com/en-us/engine/6000.3/script-reference/unityengine/audio/audiomixer.md)
- [AudioMixer.SetFloat](https://docs.unity.com/en-us/engine/6000.3/script-reference/unityengine/audio/audiomixer/setfloat.md)
- [AudioMixer.FindMatchingGroups](https://docs.unity.com/en-us/engine/6000.3/script-reference/unityengine/audio/audiomixer/findmatchinggroups.md)
- [AudioMixerSnapshot](https://docs.unity.com/en-us/engine/6000.3/script-reference/unityengine/audio/audiomixersnapshot.md)
- [AudioSource.outputAudioMixerGroup](https://docs.unity.com/en-us/engine/6000.3/script-reference/unityengine/audiosource/outputaudiomixergroup.md)
