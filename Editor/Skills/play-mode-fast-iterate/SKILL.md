---
name: play-mode-fast-iterate
description: "Hot reload in Play mode: stop, apply, recompile, replay; reload off; Recompile And Continue."
requires:
  unity: ">=6000.0"
tools: [playtest, settings]
---

# Fast iterate in Play mode

## When this applies

The user is play-testing and wants a code change tried in the running game ("fix the jump and let me try again",
"hot reload this"). Say this plainly first: **AI Familiar does not patch method bodies at runtime.** A C# change
always goes through a recompile and a domain reload. What this guide makes fast is the loop around it:
stop Play mode, apply the accepted change, recompile, enter Play mode again, and put the game back where it was.

Read the setup before choosing a route:

- `get_editor_state`: `isPlaying`, `isCompiling`, `enterPlayModeOptionsEnabled` and `domainReloadDisabledOnPlay`.
- `get_project_settings` `section:"editor"`: `enterPlayModeOptions` (`DisableDomainReload`, `DisableSceneReload`).
  The assistant can read Enter Play Mode Options but can't change them (`set_project_settings` doesn't write the
  editor section), so the user changes them.
- **Preferences > General > Script Changes While Playing** is a per-user preference no tool reads. Ask the user
  which option is set when it matters (route B).
- `set_play_mode` and the `playtest` tools need **Allow Play Mode Control** in AI Familiar Settings. If a call
  returns the gate error, name that setting and stop.

## Route A: stop, apply, recompile, replay (recommended)

1. **Stop Play mode on the analysis turn**, before the plan is approved: first tell the user you are stopping the
   game to apply the change, then `set_play_mode` `action:"stop"` (stop also works inside any plan step, but stopping
   first lets the user see the stopped state before approving). Edits made to scene objects in Play mode are
   discarded on exit, so note the play-test state you'll need to rebuild (scene, position, menu, score).
2. **Propose a plan** whose steps are:
   - the C# edits. A step that edits C# recompiles when its changes apply. Use `recompile_scripts` only when
     nothing in the plan edits a script (for example the user changed files outside Unity), as the last call of
     its own step;
   - a **last step that first calls** `get_console` and ends with `set_play_mode` `action:"play"` as its LAST call.
     If the console shows compile errors, skip the Play call and report the errors instead: Unity won't enter
     Play mode while scripts fail to compile (the step then fails the no-change check, which halts the plan). Read-only calls before the Play call are fine; the hand-off keys on
     the last call. Play is allowed only as the last call of the plan's last runnable step; anywhere else it is
     refused, because later steps would run in Play mode where edits are discarded. It is always deferred, even with
     domain reload off, and Play starts after the plan is saved.
   - Never put the C# edits in the Play step: the step ends at the Play call with no finalization round, so its
     file changes would never be staged. C# edits go in an earlier step.
   - **Transactional Plans on:** Play can't be a plan step (a deferred action is refused in a transactional plan,
     because its rollback can't undo it). End the plan after the edits and call `set_play_mode` `action:"play"` on
     the next analysis turn.
3. **Restore the play-test state on the next analysis turn**, after the user's next message. In Route A no plan
   step runs in Play mode (Play starts after the plan is saved), so this is analysis-turn work with the `playtest`
   tools:
   - `ui_action` (`click`, `set_text`, `set_value`, `submit`, `scroll`) to walk menus back to where they were;
   - `simulate_input` (`key`, `mouse`, `touch`, `gamepad`, `sequence`) to replay movement; needs the Input System
     package and brings the Game view to the front;
   - `set_time_controls` to slow or speed the game again: Play exit restored the old values, so set them anew;
   - `capture_ui_element` or `capture_screenshot`, and `get_console`, to check the fix.

On a project with domain reload off, `set_play_mode` `action:"play"` on the analysis turn starts at once and the
turn can go on with the steps above; with domain reload on it ends the turn and Play starts after the turn is saved.

## Make the loop short: Enter Play Mode Options

Entering Play mode normally reloads the scripting domain and the scene. Turning these off is the main speed-up,
and it is a project setting the user changes: **Edit > Project Settings > Editor > Enter Play Mode Settings > When
entering Play Mode**: Reload Domain and Scene (the default), Reload Scene Only, Reload Domain Only, or Do not reload
Domain or Scene.

Domain reload off only skips the reload on Play entry. A script change still recompiles and reloads the domain
(through the Asset Database refresh), so the recompile in step 2 happens either way.

Trade-offs with **domain reload off** (tell the user before they switch):

- Static fields keep their values between Play sessions, and static events keep their subscribers, so a handler
  can run twice. Non-serialized fields keep Play-mode values after Play exit too.
- `[ExecuteInEditMode]` and `[ExecuteAlways]` scripts get no extra `OnEnable`/`OnDisable` calls.
- The fix is code that resets state. Unity's patterns:
  - runtime code: a static method with `[RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.SubsystemRegistration)]`
    that resets statics on Play entry;
  - Editor code: `[InitializeOnEnterPlayMode]`, or an `[InitializeOnLoad]` class that handles
    `EditorApplication.playModeStateChanged`;
  - unsubscribe static event handlers on `PlayModeStateChange.ExitingPlayMode`; Unity's guidance is to unregister on
    exit rather than on the next entry, which can unregister the wrong handler.
- Find candidates with `grep` for `static` fields and `+=` on static events in the user's scripts. Third-party
  packages can break too; for example the Advertisement Legacy (Unity Ads) docs say disabling domain reload isn't
  supported for that package.

Trade-offs with **scene reload off**: smaller. Unity resets only the modified scene contents and still calls
`OnEnable`, `OnDisable` and `OnDestroy`, but startup time no longer matches a build (turn it back on to profile
startup), non-serialized fields keep their values, and `[ExecuteAlways]` scripts get no `Awake`/`OnDestroy`.

## Route B: Recompile And Continue Playing

**Preferences > General > Script Changes While Playing** decides what a script change does while the game runs:

| Option | Effect |
|---|---|
| Recompile And Continue Playing | the Manual's stated default: recompiles and keeps the scene running |
| Recompile After Finished Playing | waits until the user stops Play mode |
| Stop Playing And Recompile | stops Play mode right away, then recompiles |

With **Recompile And Continue Playing**, an accepted plan that edits only C# files recompiles while the game keeps
running, and Play mode never stops. Offer it only when the user asks to keep playing: a plan running while the
game plays is untested, so keep this one to script edits (scene-object edits made in Play mode are lost on
exit, and it needs no `set_play_mode` step). Tell the user which state won't survive the reload:

- static variables (never restored);
- `readonly` fields (back to their initializers) and fields of types Unity can't serialize: dictionaries,
  multidimensional and jagged arrays, nested containers, delegates, classes without `[Serializable]`;
- fields marked `[NonSerialized]`, and auto-property backing fields marked `[field: NonSerialized]`. Private fields
  of serializable types do survive: a reload serializes them even without `[SerializeField]`;
- threads (the domain unload terminates them) and anything else held only in managed memory.

If the game relies on any of that, Unity itself suggests another option, and Route A is the safer loop. The
`playtest` tools cope with a reload during Play (time controls and virtual input devices are restored or cleaned up).

## Verify

- After the recompile: `get_console` shows no compile errors, and `get_editor_state` shows `isCompiling:false`.
- After Play starts: `get_editor_state` `isPlaying:true`, then check the change with the `playtest` tools.

## Pitfalls

- A plan step whose only calls are play-test tools fails the no-change check. Restore state on the analysis turn
  instead.
- Don't use `execute_menu_item` for `Edit/Play`: it is blocked; `set_play_mode` is the way.
- Don't promise "hot reload": every change reloads the domain. Method-body patching (Harmony/MonoMod-style
  detours) is deliberately not offered.

## Docs

The Manual links are the 6000.3 pages; for 6000.0, change `6000.3` to `6000.0` in the URL. `unity_docs` (the `docs` family) reads them.

- [Configuring how Unity enters Play mode](https://docs.unity.com/en-us/engine/6000.3/manual/programming-environment/code-reload-serialization/code-reloading-editor/configurable-enter-play-mode.md)
- [Enter Play mode with domain reload disabled](https://docs.unity.com/en-us/engine/6000.3/manual/programming-environment/code-reload-serialization/code-reloading-editor/domain-reloading.md)
- [Enter Play mode with scene reload disabled](https://docs.unity.com/en-us/engine/6000.3/manual/programming-environment/code-reload-serialization/code-reloading-editor/scene-reloading.md)
- [Details of disabling domain and scene reload](https://docs.unity.com/en-us/engine/6000.3/manual/programming-environment/code-reload-serialization/code-reloading-editor/configurable-enter-play-mode-details.md)
- [General preferences (Script Changes While Playing)](https://docs.unity.com/en-us/engine/6000.3/manual/unity-editor/editor-settings-reference/preferences/general.md)
- [How Unity uses serialization (hot reloading)](https://docs.unity.com/en-us/engine/6000.3/manual/programming-environment/code-reload-serialization/script-serialization/how-unity-uses.md)
- [Refreshing the Asset Database (hot reloading)](https://docs.unity.com/en-us/engine/6000.3/manual/assets-and-media/asset-database/refreshing.md)
- [Editor settings (Enter Play Mode Settings)](https://docs.unity.com/en-us/engine/6000.3/manual/unity-editor/editor-settings-reference/comp-manager-group/class-editor-manager.md)
- [EnterPlayModeOptions](https://docs.unity.com/en-us/engine/6000.3/script-reference/unityeditor/enterplaymodeoptions.md)
- [RuntimeInitializeLoadType.SubsystemRegistration](https://docs.unity.com/en-us/engine/6000.3/script-reference/unityengine/runtimeinitializeloadtype/subsystemregistration.md)
- [InitializeOnEnterPlayModeAttribute](https://docs.unity.com/en-us/engine/6000.3/script-reference/unityeditor/initializeonenterplaymodeattribute.md)
