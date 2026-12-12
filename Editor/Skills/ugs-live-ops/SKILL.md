---
name: ugs-live-ops
description: "UGS live ops: cloud link, sign-in, environments, Remote Config, Cloud Save/Code, deployments."
requires:
  unity: ">=6000.0"
packages:
  com.unity.services.authentication: ">=3.8.0"
  com.unity.remote-config: ">=4.2.0"
  com.unity.services.cloudsave: ">=3.4.0"
  com.unity.services.cloudcode: ">=2.10.0"
  com.unity.services.deployment: ">=1.7.0"
tools: [packages, docs, settings]
---

# Unity Gaming Services live ops

## When this applies

The user wants server-side features without running a server: tune values or flip features without a new build
(Remote Config), save progress across devices (Cloud Save), run trusted logic (Cloud Code), rank players
(Leaderboards) or record events (Analytics). UGS docs aren't versioned and change often: read the current page
with `unity_docs` (`url`, the Docs list below) before writing code.

What is there: `list_packages` `name:"services"` (and `name:"remote-config"`; Remote Config doesn't match
"services"). `grep` `pattern:"UnityServices\.InitializeAsync|SignInAnonymouslyAsync"` finds existing setup code.
Checked 2 November 2026 against the package registry: Core 1.18.0 (every service pulls it in; no need to install
it), Authentication 3.8.1, Remote Config 4.2.5 (with Remote Config Runtime 4.0.4), Cloud Save 3.4.2,
Cloud Code 3.0.0 / 2.10.4, Leaderboards 2.3.4, Analytics 6.3.0, Deployment 1.7.2, Economy 3.5.4.

Decisions to make with the user:

- **Which services.** Small teams usually need Authentication + Remote Config + Cloud Save, then Cloud Code when
  the client can't be trusted (currencies, rewards, anything players could cheat).
- **Identity.** Anonymous sign-in is the start, but an anonymous account is lost on reinstall unless it is linked
  to a platform account (Google Play Games, Game Center, Steam, Unity Player Accounts, ...).
- **Environments.** Keep `production` for live players and work in a second environment (for example
  `development`) created in the Unity Dashboard.
- **Economy: not for new projects.** Since 8 September 2026 Economy takes no new project sign-ups (existing
  projects keep working). Unity recommends Cloud Code + Cloud Save + Remote Config, and Unity IAP for real money
  (load the `unity-iap` guide).

## Steps

1. **Link the project (the user).** **Edit > Project Settings > Services**: **Use an existing Unity project
   ID**, pick the organization and project, **Link project ID** (or create one). Check the link with `read_file`
   `path:"ProjectSettings/ProjectSettings.asset"` (it is large: page with `offset`/`limit`) and look for a
   non-empty `cloudProjectId`. Enable each service in the Unity Dashboard (cloud.unity.com).
2. **Install, one package per plan step,** each `add_package` the last call of its step:
   `com.unity.services.authentication`, then the services chosen. Cloud Code 3.0.0 requires Unity 6000.7 or newer:
   on older Editors pin `identifier:"com.unity.services.cloudcode@<v>"` with the `latest_compatible` that
   `search_packages` reports (2.10.4 on 2 Nov 2026). Add `com.unity.services.deployment` for config as code (step 7).
3. **Init and sign in once** (a bootstrap `MonoBehaviour`, `DontDestroyOnLoad`): write the script in one plan step,
   attach it in a later step (`create_gameobject`, then `add_component`) in the first scene:
   - `await UnityServices.InitializeAsync(options)` (`Unity.Services.Core`) before any service call; pick the
     environment with `new InitializationOptions().SetEnvironmentName("development")`
     (`Unity.Services.Core.Environments`).
   - `await AuthenticationService.Instance.SignInAnonymouslyAsync()` when `!IsSignedIn`. It restores a cached
     session token if one exists, else creates a player. `PlayerId` identifies the player.
   - Catch `AuthenticationException` and `RequestFailedException`; handle `AuthenticationService.Instance.Expired`
     (the access token lasts an hour and refreshes automatically; sign in again if it expired).
   - Testing two players on one machine: `options.SetProfile("p2")` (or `SwitchProfile` while signed out).
4. **Remote Config.** `using Unity.Services.RemoteConfig;` Declare `public struct userAttributes {}` and
   `public struct appAttributes {}` yourself (fields only for Game Overrides conditions), subscribe
   `RemoteConfigService.Instance.FetchCompleted`, then
   `await RemoteConfigService.Instance.FetchConfigsAsync(new userAttributes(), new appAttributes())`. Read values
   with `RemoteConfigService.Instance.appConfig.GetInt("key", fallback)` (also `GetFloat`, `GetBool`, `GetString`,
   `GetLong`, `GetJson`). Always pass a fallback: the first launch has no cache. Feature flags are bool keys;
   targeting and A/B rollouts are Game Overrides (Dashboard).
5. **Cloud Save** (player data, needs sign-in): `CloudSaveService.Instance.Data.Player.SaveAsync(dict)` and
   `LoadAsync(new HashSet<string>{...})`, then `item.Value.GetAs<T>()`. Access classes: Default (the player),
   Public (others can read: `SaveOptions(new PublicWriteAccessClassOptions())`), Protected (player reads,
   only a server writes). Game-wide data is Custom items, read-only from clients.
6. **Cloud Code** (trusted logic): the client calls
   `CloudCodeService.Instance.CallEndpointAsync<T>("ScriptName", args)` for a published JavaScript script, or
   `CallModuleEndpointAsync` for a C# module. Only published scripts can be called. Server code can write
   Protected Cloud Save data and grant rewards, so the client never grants value itself.
7. **Config as code (Deployment window).** Service config lives in JSON files under `Assets`, versioned with the
   game, created by the user from **Create > Services** (Remote Config, Leaderboard Configuration, Cloud Code Js
   Script) or written as file changes in a plan step: Remote Config `.rc`, Leaderboards `.lb`, Cloud Code
   scripts `.js`, module references `.ccmr` (`.ccmu` Unity-authored modules need Unity 6000.7 and Cloud Code 3),
   Economy `.ecc` `.eci` `.ecv` `.ecr`. Each file starts with its `$schema`; read the product's file page first.
   The user deploys in **Services > Deployment** (Deploy Selected / Deploy All) to the environment shown there.
   Economy changes also need **Publish** in the Dashboard.
8. **Leaderboards / Analytics (short).** `LeaderboardsService.Instance.AddPlayerScoreAsync(id, score)` and
   `GetScoresAsync(id)` after sign-in, once the leaderboard is deployed. Analytics events must exist in the
   Dashboard Event Manager (custom events) or they are rejected; record with
   `AnalyticsService.Instance.RecordEvent(...)`; uploads batch every 60 s.

## Environments and consent

- The active environment resolves `InitializationOptions` first, then the Editor's **Project Settings > Services >
  Environments** selector, then `production`. A build ships whatever the selector says unless code sets it, so
  set it in code (or a build-time define) and check it before a release.
- **Analytics consent:** on Unity 6000.2 and later with Analytics 6.1+, consent goes through the Developer Data
  framework: `EndUserConsent.GetConsentState()`, set `AnalyticsIntent` to `ConsentStatus.Granted` or `Denied`,
  `EndUserConsent.SetConsentState(state)`; the old `StartDataCollection()` / `StopDataCollection()` must be
  removed there. On 6000.0 and 6000.1 call `AnalyticsService.Instance.StartDataCollection()` after consent.
  Confirm the API on the running Editor with `unity_api`. Data deletion: deny consent, then `RequestDataDeletion()`.
- EU players: games using Authentication must integrate the DSA notifications API (see the Authentication docs).

## Verify

- `list_packages` shows the services. After the plan step that adds code (it recompiles when applied),
  `get_console` on the next turn shows no compile errors.
- `set_play_mode` `action:"play"` (needs Settings > Allow Play Mode Control), then on the next turn `get_console`:
  log the `PlayerId`, the environment and a fetched Remote Config value; stop with `set_play_mode` `action:"stop"`.
  Init or sign-in errors usually mean step 1 (link, service enabled); values stuck at their fallback usually mean
  the key isn't deployed to that environment.
- Verbose Core logs: add `ENABLE_UNITY_SERVICES_CORE_VERBOSE_LOGGING` with `set_project_settings`
  `section:"player"`, a `target` (defines are per build target) and `settings:{"scriptingDefines":{"add":[...]}}`,
  as the last call of its own plan step (it recompiles); remove it after.
- The Dashboard's Player Management shows the player and their Cloud Save data; `list_files`
  `glob:"Assets/**/*.rc"` lists the config files the Deployment window will show.

## Pitfalls

- Calling a service before `InitializeAsync` finished, or before sign-in (Cloud Save, Cloud Code, Leaderboards).
- Testing against `production` by accident, or deploying files to the wrong environment.
- Trusting the client: writes to Default/Public Cloud Save are player-editable; grant value in Cloud Code and
  restrict client writes with Access Control.
- Cloud Code 3.0.0 on Unity before 6000.7 (pin 2.10), or following 3.0 module docs (`.ccmu`, .NET 10) there.
- Starting a new project on Economy.

## Docs

`unity_docs` (the `docs` family) reads these with `url`; each product has its own `llms.txt` index.

- [UGS docs index (llms.txt)](https://docs.unity.com/en-us/services/llms.txt)
- [Get started with UGS](https://docs.unity.com/en-us/services/getting-started.md)
- [Services Core API](https://docs.unity.com/en-us/services/services-core-api.md)
- [Environments API](https://docs.unity.com/en-us/services/environments-api.md)
- [Configuration as code](https://docs.unity.com/en-us/services/configuration-as-code.md)
- [Authentication index (llms.txt)](https://docs.unity.com/en-us/authentication/llms.txt)
- [Anonymous sign-in](https://docs.unity.com/en-us/authentication/use-anon-sign-in.md)
- [Sessions and cached players](https://docs.unity.com/en-us/authentication/session-management.md)
- [Remote Config code integration](https://docs.unity.com/en-us/remote-config/code-integration.md)
- [Remote Config files](https://docs.unity.com/en-us/remote-config/remote-config-files.md)
- [Cloud Save Unity SDK](https://docs.unity.com/en-us/cloud-save/tutorials/unity-sdk.md)
- [Cloud Code index (llms.txt)](https://docs.unity.com/en-us/cloud-code/llms.txt)
- [Cloud Code: call from Unity (3.0 docs; check 2.10 differences)](https://docs.unity.com/en-us/cloud-code/3.0.0/scripts/how-to-guides/run-scripts/unity-runtime.md)
- [Cloud Code JavaScript files (3.0 docs; check 2.10 differences)](https://docs.unity.com/en-us/cloud-code/3.0.0/scripts/how-to-guides/script-files.md)
- [Leaderboard assets](https://docs.unity.com/en-us/leaderboards/leaderboards-assets.md)
- [Analytics consent](https://docs.unity.com/en-us/analytics/privacy-and-consent/manage-data-privacy.md)
- [Economy implementation (status)](https://docs.unity.com/en-us/economy/implementation.md)
- [Deployment window (1.7)](https://docs.unity3d.com/Packages/com.unity.services.deployment@1.7/manual/deployment_window.html)
- [Cloud Code changelog (3.0)](https://docs.unity3d.com/Packages/com.unity.services.cloudcode@3.0/changelog/CHANGELOG.html)
- [RuntimeConfig API (Remote Config Runtime 4.0)](https://docs.unity3d.com/Packages/com.unity.remote-config-runtime@4.0/api/Unity.Services.RemoteConfig.RuntimeConfig.html)
