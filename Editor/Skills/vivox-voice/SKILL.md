---
name: vivox-voice
description: "Vivox voice and text chat: UGS sign-in, channels, devices, mute, mic permissions, sessions."
requires:
  unity: ">=6000.0"
packages:
  com.unity.services.vivox: ">=16.12.1"
tools: [packages, docs, settings]
---

# Vivox voice and text chat

## When this applies

The user wants voice chat (team, party or proximity voice) or in-game text chat, or has pre-16 Vivox code to
update. Vivox is Unity's hosted voice and text service; the Unity package is `com.unity.services.vivox`. It changes
fast: read the current pages with `unity_docs` (`url`, the Docs list below) before writing code.

Check what is there with `list_packages` `name:"vivox"`, and `search_packages` `query:"com.unity.services.vivox"`
for the version this Editor gets. This guide was checked against **Vivox 16.12.1** (16 September 2026). 16.12.0
raised the minimum Editor to 6000.0 and was unusable on Android; 16.12.1 fixed that, so don't stay on 16.12.0.
`grep` for `VivoxUnity` or `ILoginSession`: hits are pre-16 code (the `Client` object and the `VivoxUnity`
namespace are gone; the 16.0.0 upgrade guide maps each call).

Decisions to make with the user:

- **Channel types.** Group (non-positional: team, squad, party), positional (3D proximity voice; one at a time), echo
  (hear yourself: a microphone and connectivity test). `ChatCapability` picks text, audio or both per channel.
- **Who may join what.** With Unity Authentication the package fetches Vivox tokens itself. For control over channel
  access (kick, join muted), a secure server vends Vivox Access Tokens; the Project Settings Test Mode, which keeps
  the signing key on the client, is for testing only.
- **Talking.** Open mic or push-to-talk (the transmission mode), and which channel the player talks into.
- **Platforms.** Supported: Windows, Android, iOS, Linux, consoles, visionOS (16.12+). macOS and WebGL are Limited;
  WebGL allows one channel, no positional channels, no display names and no participant update events.

## Steps

1. **Dashboard and project (the user):** in the Unity Dashboard, open **Products > Vivox Voice and Text Chat** and
   finish onboarding. In the Editor, **Edit > Project Settings > Services** must show the project ID, and
   **Services > Vivox** the credentials.
2. **Install:** `add_package` `identifier:"com.unity.services.vivox"` as the last call of its own plan step. Add
   `com.unity.services.authentication` the same way if `list_packages` doesn't show it.
3. **Initialize and sign in** (`using Unity.Services.Core;`, `using Unity.Services.Authentication;`,
   `using Unity.Services.Vivox;`): write the script in one plan step, attach it in a later step
   (`create_gameobject`, then `add_component`). It calls `await UnityServices.InitializeAsync();`,
   `await AuthenticationService.Instance.SignInAnonymouslyAsync();`, `await VivoxService.Instance.InitializeAsync();`
   (once: a second call fails with error 5041), then
   `await VivoxService.Instance.LoginAsync(new LoginOptions { DisplayName = name });`. The display name isn't checked
   by Vivox (127 bytes at most): filter it yourself. Subscribe to `LoggedIn`, `ChannelJoined`, `ChannelLeft`,
   `ParticipantAddedToChannel` and `ParticipantRemovedFromChannel` before joining.
4. **Ask for the microphone before the first join** (Android, iOS, macOS, Windows): skipping it can leave capture or
   all channel audio silent until the player leaves and rejoins. Android: check and request `RECORD_AUDIO` (and
   `BLUETOOTH_CONNECT` on Android 12+) with `UnityEngine.Android.Permission`. iOS: for example
   `Application.RequestUserAuthorization(UserAuthorization.Microphone)` (iOS only).
5. **Join channels:** `JoinGroupChannelAsync(name, ChatCapability.TextAndAudio)`,
   `JoinPositionalChannelAsync(name, ChatCapability.AudioOnly, new Channel3DProperties())` or
   `JoinEchoChannelAsync(name, ChatCapability.AudioOnly)` on `VivoxService.Instance`. A channel is created by its
   first join. Names: up to 200 characters of letters, digits and `!()+-.=_~`, unique across channel types, and
   never two case variants of one name. Join the positional channel before any group channel; use echo only when in
   no other channel. Leave with `LeaveChannelAsync(name)` or `LeaveAllChannelsAsync()`; `LogoutAsync()` on quit.
6. **Positional voice:** call `VivoxService.Instance.Set3DPosition(playerGameObject, channelName)` 2 to 4 times a
   second (not every frame); Vivox converts Unity's coordinates itself. `Channel3DProperties` sets the audible
   distance and fade model.
7. **Mute and talk:** mute your own mic with `MuteInputDevice()` / `UnmuteInputDevice()` (recommended), or route it
   with `SetChannelTransmissionModeAsync(mode, channelName)`, `mode` one of `TransmissionMode.All`,
   `TransmissionMode.Single` or `TransmissionMode.None` (Single needs the channel name; push-to-talk switches it).
   Mute someone for yourself only with `participant.MutePlayerLocally()`; `BlockPlayerAsync(playerId)` blocks both
   ways. On iOS a muted device keeps the recording indicator on: a hard mute selects the
   input device named "No Device" with `SetActiveInputDeviceAsync`.
8. **Devices:** list `AvailableInputDevices` and `AvailableOutputDevices`, refresh on `AvailableInputDevicesChanged`
   and `AvailableOutputDevicesChanged`, apply with `SetActiveInputDeviceAsync` / `SetActiveOutputDeviceAsync`;
   `EffectiveInputDevice` names the real device behind "Default System Device". Mobile echo:
   `EnableAcousticEchoCancellation()`.
9. **Text:** `SendChannelTextMessageAsync(channelName, text)` in a text-capable channel, `ChannelMessageReceived` for
   incoming `VivoxMessage`s, `GetChannelTextMessageHistoryAsync(channelName)` for history (newest first),
   `SendDirectTextMessageAsync` for one player.
10. **With a Multiplayer Services session** (the `multiplayer-services` guide): the current Vivox and Multiplayer
    Services docs describe no built-in link. A common pattern is to join a group channel named from the session ID
    after the session join and leave it when the session ends; check `unity_docs` first in case a newer page exists.

## Platform settings

- **Background (Windows, macOS):** Vivox needs Run In Background: read it with `get_project_settings`
  `section:"player"`, set it in a plan step with `set_project_settings` `section:"player"`
  `settings:{"runInBackground":true}`. On iOS the Vivox page says to set **Behavior in Background** to **Exit**;
  there is no key for it, so the user sets it in Player > iOS > Other Settings. A suspended app loses its connection:
  log in and rejoin channels after resuming.
- **iOS microphone text:** the App Store requires a microphone usage description. AI Familiar has no key for it
  (`set_project_settings` refuses raw fields for `player`). Read the current value with `read_file`
  `path:"ProjectSettings/ProjectSettings.asset"` (look for `microphoneUsageDescription`; pass `offset` and `limit`,
  the file is long). The user fills **Microphone Usage Description** in Player > iOS > Other Settings (the API is
  `PlayerSettings.iOS.microphoneUsageDescription`).
- **Android permissions:** the Vivox library adds `INTERNET`, `RECORD_AUDIO` and the recommended ones
  (`MODIFY_AUDIO_SETTINGS`, network and Wi-Fi state, `BLUETOOTH`, `BLUETOOTH_CONNECT`) to the manifest on its own.
  To drop an optional one, the user enables Player > Android > Publishing Settings > **Custom Main Manifest**; the
  generated `AndroidManifest.xml` then takes `<uses-permission android:name="..." tools:node="remove" />` as a file
  change in a plan step. If the build minifies, read the Vivox ProGuard page.
- A device build: load the `build` family; `manage_build_settings` `action:"switch_target"` (the last call of its
  own plan step; with a Build Profile active, use `set_active_profile` instead), then `build_player`.

## Verify

- Join an echo channel in Play mode: `set_play_mode` `action:"play"` (needs Settings > Allow Play Mode Control);
  the user speaks, and hearing themselves proves the microphone, login and connection. On the next turn
  `get_console` shows the `ChannelJoined` handling and any `VivoxApiException` (with `StatusCode`); stop with
  `set_play_mode` `action:"stop"`.
- Two players: a build plus the Editor, or Multiplayer Play Mode instances. Instances on one machine sign in as the
  same anonymous player unless each uses its own Authentication profile (`InitializationOptions.SetProfile`).
- On Android and iOS, deny the permission once and check the game explains and asks again.

## Pitfalls

- Joining before `LoginAsync` finishes, or before the microphone permission is granted.
- Positional updates every frame, or a group channel joined before the positional one.
- Test Mode or a signing key left in a release build.
- The docs' samples are loose: the quickstart writes `Transmission.None` and `participant.InAudio`; the 16.12 API
  names are `TransmissionMode.None` and `IsInAudio`. Confirm a name with `unity_api` once the package is installed.

## Docs

`unity_docs` (the `docs` family) reads these with `url`.

- [Vivox Unity docs index (llms.txt)](https://docs.unity.com/en-us/vivox-unity/llms.txt)
- [Quickstart](https://docs.unity.com/en-us/vivox-unity/vivox-unity-first-steps.md)
- [Supported platforms](https://docs.unity.com/en-us/vivox-unity/developer-guide/supported-platforms.md)
- [Release notes](https://docs.unity.com/en-us/vivox-unity/release-notes.md)
- [16.0.0 upgrade guide](https://docs.unity.com/en-us/vivox-unity/v16-upgrade-guide.md)
- [Initialize the SDK](https://docs.unity.com/en-us/vivox-unity/developer-guide/vivox-unity-sdk-basics/initialize-voice-client-object.md)
- [Sign in with the Authentication package](https://docs.unity.com/en-us/vivox-unity/developer-guide/vivox-unity-sdk-basics/sign-in-with-authentication-package.md)
- [Sign in to a game](https://docs.unity.com/en-us/vivox-unity/developer-guide/vivox-unity-sdk-basics/sign-in-to-game.md)
- [Channel types](https://docs.unity.com/en-us/vivox-unity/developer-guide/channels/channel-types.md)
- [Channel name criteria](https://docs.unity.com/en-us/vivox-unity/developer-guide/channels/channel-names.md)
- [Request capture device access](https://docs.unity.com/en-us/vivox-unity/developer-guide/channels/request-capture-device-access.md)
- [Positional channel configuration](https://docs.unity.com/en-us/vivox-unity/developer-guide/channels/positional-channel-configuration.md)
- [Mute the local user](https://docs.unity.com/en-us/vivox-unity/developer-guide/muting/mute-user-microphone.md)
- [Audio device management](https://docs.unity.com/en-us/vivox-unity/developer-guide/in-game-audio-control/in-game-audio-device-selection.md)
- [Channel messages](https://docs.unity.com/en-us/vivox-unity/developer-guide/messaging/channel-messages.md)
- [Project settings](https://docs.unity.com/en-us/vivox-unity/developer-guide/implement-vivox-unity/project-settings.md)
- [Android permissions](https://docs.unity.com/en-us/vivox-unity/developer-guide/android/android-sdk-permission-requirements.md)
- [Android runtime permissions](https://docs.unity.com/en-us/vivox-unity/developer-guide/android/request-runtime-permissions.md)
- [Android ProGuard rules](https://docs.unity.com/en-us/vivox-unity/developer-guide/android/proguard.md)
- [iOS recording indicator](https://docs.unity.com/en-us/vivox-unity/developer-guide/ios/ios-recording-indicator.md)
- [WebGL support](https://docs.unity.com/en-us/vivox-unity/developer-guide/vivox-webgl.md)
- [IVivoxService API (16.12)](https://docs.unity3d.com/Packages/com.unity.services.vivox@16.12/api/Unity.Services.Vivox.IVivoxService.html)
- [Request runtime permissions (6000.0 Manual)](https://docs.unity.com/en-us/engine/6000.0/manual/platform-specific/android/developing/device-features-and-permissions/requesting-permissions.md)
- [PlayerSettings.iOS.microphoneUsageDescription (6000.0)](https://docs.unity.com/en-us/engine/6000.0/script-reference/unityeditor/playersettings/ios/microphoneusagedescription.md)
