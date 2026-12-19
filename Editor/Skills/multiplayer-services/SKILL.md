---
name: multiplayer-services
description: "Multiplayer Services sessions: create/join, Relay, netcode, Play Mode tests, Lobby migration."
requires:
  unity: ">=6000.0"
packages:
  com.unity.services.multiplayer: ">=2.4.0"
  com.unity.netcode.gameobjects: ">=2.13.0"
tools: [packages, docs, build]
---

# Multiplayer Services (sessions, Lobby, Relay)

## When this applies

Online play (join by code, list or quick join, through Relay), or a project on the standalone Lobby, Relay or
Matchmaker packages. The Multiplayer Services SDK (`com.unity.services.multiplayer`) puts them behind one **Sessions**
API: a session creates the lobby, keeps its heartbeat, allocates Relay and starts the netcode. These products change
fast: read the current pages with `unity_docs` (`url`, the Docs list below) before writing code.

Check: `list_packages` with `name:"multiplayer"`, `"netcode"` and `"services"`, then `search_packages` for this
Editor's version. Checked against **Multiplayer Services 2.4.1** (16 October 2026). `grep` hits for `Lobbies.Instance`,
`Relay.Instance` or `RelayServerData` are standalone-SDK code (last releases Lobby 1.3.0, Relay 1.2.0, Feb 2025).

Decisions to make with the user:

- **Netcode.** Netcode for GameObjects (`com.unity.netcode.gameobjects`, GameObjects and MonoBehaviours, most games)
  or Netcode for Entities (`com.unity.netcode`, DOTS, server-authoritative with prediction, competitive games).
  `search_packages` shows what fits this Editor; on Unity 6.0 to 6.3 expect NGO 2.x and Entities 1.x. The 6000.0
  and 6000.3 Manuals list every NGO version (1.14 to 2.13.3) as pre-release: install it pinned.
  NGO 3.x hard-depends on Netcode for Entities 7.x (Entities 7.1 docs require Unity 6.7; core package from 6.5).
- **Topology.** Client-hosted through Relay (`WithRelayNetwork()`, the recommended default: hides IP addresses,
  handles NAT); Distributed Authority (`WithDistributedAuthorityNetwork()`, NGO only, clients share authority);
  direct (`WithDirectNetwork()`, LAN or a known address; exposes player IPs); or a dedicated server. Multiplay
  Hosting was removed in Multiplayer Services 2.0.0: dedicated servers now come from a hosting provider, allocated
  by Matchmaker through a Cloud Code module.
- **Session size.** `MaxPlayers` counts the host (1 to 150; Relay also caps at 150), but every message goes through
  the host's machine and one Relay region: for large or competitive games, choose a dedicated server.
- **How players find each other.** Join code, a browsable list (public sessions), quick join, or Matchmaker.

## Steps

1. **Unity Cloud project (the user):** link it in **Edit > Project Settings > Services**, and pick the environment.
   Sessions call Lobby and Relay, which bill by usage.
2. **Install,** each `add_package` as the last call of its own plan step (one package per step):
   `com.unity.services.multiplayer`, the netcode package, then `com.unity.multiplayer.playmode` for local tests.
   Run `search_packages` first and pin `identifier:"<name>@<latest_compatible>"` (required for NGO). The
   Multiplayer Center (**Window > Multiplayer > Multiplayer Center**) recommends a package set per game type.
3. **Netcode scene setup (NGO), in a plan step after the install:** `create_gameobject` `name:"NetworkManager"`,
   then `add_component` `NetworkManager` and `UnityTransport`. The player prefab needs a `NetworkObject` (and a
   `NetworkTransform` to sync movement); make it with `create_prefab`. Read the field names with `get_components`
   `include_fields:true` (NGO 2.13 names weren't checked here; expect `NetworkConfig.NetworkTransport` and
   `NetworkConfig.PlayerPrefab`), then `update_component` `type:"NetworkManager"` with `fields` using those dotted
   paths: the transport takes `{"path":"NetworkManager","component":"UnityTransport"}`, the player prefab its
   asset path (`"Assets/....prefab"`). With scene management on (the default), the scene must be in the build:
   `manage_build_settings` `action:"add_scene"` `path:"Assets/..."`. Netcode for Entities: since Multiplayer
   Services 1.2 the session creates the client and server worlds itself.
4. **Initialize and sign in** (`using Unity.Services.Core;`, `using Unity.Services.Authentication;`,
   `using Unity.Services.Multiplayer;`): write the script in one plan step, attach it in a later step
   (`create_gameobject`, then `add_component`). It calls `await UnityServices.InitializeAsync();`, then
   `await AuthenticationService.Instance.SignInAnonymouslyAsync();` before any session call. EU players: games
   using Authentication must integrate the DSA notifications API (see the Authentication docs).
5. **Create (host):** `var session = await MultiplayerService.Instance.CreateSessionAsync(`
   `new SessionOptions { MaxPlayers = 4 }.WithRelayNetwork());` then show `session.Code`. The network (NetworkManager
   host or client) starts on its own once the session exists; don't also call `StartHost`. Leave out
   `With...Network()` to wait (ready checks, character select), then the host calls `StartRelayNetworkAsync` on
   `session.AsHost().Network`; watch `session.Network.StateChanged`.
   `CreateOrJoinSessionAsync(sessionId, options)` creates once even when several clients race.
6. **Join:** `JoinSessionByCodeAsync(code)`; a browser uses `QuerySessionsAsync(new QuerySessionsOptions())`
   (non-full public sessions only) and then `JoinSessionByIdAsync(id)`. Quick join:
   `MatchmakeSessionAsync(new QuickJoinOptions { Filters = ..., Timeout = TimeSpan.FromSeconds(5),`
   `CreateSession = true }, sessionOptions)`. The session ID isn't the join code.
7. **Session properties (host):** `var host = session.AsHost();`
   `host.SetProperty("map", new SessionProperty("forest", VisibilityPropertyOptions.Public, PropertyIndex.String1));`
   `await host.SavePropertiesAsync();` Public, Member or Private visibility. A session holds 20 properties, of which
   5 string and 5 number can be indexed (queryable with `FilterField.StringIndex1`...); an indexed value is limited
   to 128 B, others to 2 KB. `WithPlayerName()` shares display names as player properties.
8. **Leave and reconnect:** `await session.LeaveAsync();` (a leaving host hands over to a random member; the last
   out deletes it). After a drop, `GetJoinedSessionIdsAsync()`, then `ReconnectToSessionAsync(id)` within 120 s.
9. **Dedicated server builds:** the user creates a Dedicated Server Build Profile (its module installed from Unity
   Hub); `manage_build_settings` `action:"set_active_profile"` `profile:"Assets/..."` as the last call of its plan
   step, then `build_player`; switch back with `set_active_profile` `profile:"platform"` (or the client profile)
   as the last call of a later step. The server signs in with a service account (`ServerAuthenticationService`).

## Migrating from Lobby, Relay or Matchmaker packages

Unity's order: remove the old package (`remove_package` `dry_run` lists the asmdefs using it; each removal ends its
own plan step), install Multiplayer Services, then fix the code in one step: `Lobbies.Instance` to
`LobbyService.Instance`, `Relay.Instance` to `RelayService.Instance`, `new RelayServerData(allocation, connectionType)`
to `allocation.ToRelayServerData(connectionType)` (`Unity.Services.Relay.Models.AllocationUtils`); asmdef references move
to the Multiplayer Services assembly. Scripts won't compile in between. Then consider one session call in place of
the hand-made ticket, lobby, heartbeat and allocation flow (the migration page has the table).

## Verify

- `set_play_mode` `action:"play"` (needs Settings > Allow Play Mode Control), then on the next turn `get_console`:
  the sign-in line, the session ID and join code, no `SessionException`; stop with `set_play_mode` `action:"stop"`.
- **Sessions Viewer** (**Services > Multiplayer > Sessions Viewer**) shows the joined session in Play mode.
- Two players on one machine: *Multiplayer Play Mode* below. A build: `get_build_settings`, then `build_player`.

## Multiplayer Play Mode (local players)

No tool drives it (no public API for scenarios or virtual players): the user starts the players; `get_console` and
`capture_screenshot` see the main Editor only.

- **Players:** up to four on one machine, the main Editor plus virtual players (each its own Editor process).
  **Window > Multiplayer > Play Mode Scenarios** (MPPM 1.6 on Unity 6.0 also has **Multiplayer Play Mode**, where
  Player 2 is enabled); a scenario picks which instances start together.
- **Tags tell players apart:** the user tags each player (e.g. `Host`); code reads `Unity.Multiplayer.PlayMode.`
  `CurrentPlayer` (on Unity 6.3 an engine class: `ReadOnlyTags()`, `Tags`, `IsMainEditor`; else ask `unity_api`).
  Auto-host when tagged `Host`, else join; untagged players and builds take the default path.
- **Test:** the user clicks Host, then Join (with the code) in Player 2. One PlayerId in both logs means a shared
  anonymous sign-in: give each player its own profile (`InitializationOptions.SetProfile`, e.g. from MPPM's `-name`).

## Pitfalls

- Calling a session API before `UnityServices.InitializeAsync` and sign-in finish. Before init,
  `MultiplayerService.Instance` is null in 2.4.1 (2.4.0 threw). Confirm session API names with `unity_api`.
- Starting the NetworkManager by hand (`StartHost`) while the session also starts it.
- WebGL: no UDP, so Relay uses WSS and DTLS is unavailable; QoS needs a WebTransport browser.
- One indexed slot (`String1`) reused for different meanings across sessions gives wrong query results.
- Removing Lobby or Relay but leaving asmdefs that reference them.

## Docs

`unity_docs` (`docs` family) reads these with `url`; Lobby and Relay guides are in the Multiplayer Services index.

- [Multiplayer Services docs index (llms.txt)](https://docs.unity.com/en-us/mps-sdk/llms.txt)
- [Get started](https://docs.unity.com/en-us/mps-sdk/get-started.md)
- [Install the SDK](https://docs.unity.com/en-us/mps-sdk/install-and-upgrade.md)
- [Migrate to the Multiplayer Services SDK](https://docs.unity.com/en-us/mps-sdk/migration-path.md)
- [Initialize UGS and sign in](https://docs.unity.com/en-us/mps-sdk/init-ugs.md)
- [Create a session](https://docs.unity.com/en-us/mps-sdk/create-session.md)
- [Find and join a session](https://docs.unity.com/en-us/mps-sdk/join-session.md)
- [Quick join](https://docs.unity.com/en-us/mps-sdk/matchmake-lobby.md)
- [Manage properties as a host](https://docs.unity.com/en-us/mps-sdk/session-op-host.md)
- [Session networking](https://docs.unity.com/en-us/mps-sdk/session-networking.md)
- [Session configuration options](https://docs.unity.com/en-us/mps-sdk/config-options.md)
- [Relay limitations](https://docs.unity.com/en-us/mps-sdk/relay-limitations.md)
- [Build a session with Netcode for GameObjects](https://docs.unity.com/en-us/mps-sdk/tutorials/build-your-first-session.md)
- [Build a session with Netcode for Entities](https://docs.unity.com/en-us/mps-sdk/build-with-netcode-for-entities.md)
- [Sessions Viewer](https://docs.unity.com/en-us/mps-sdk/session-viewer.md)
- [Multiplayer overview (6000.0 Manual)](https://docs.unity.com/en-us/engine/6000.0/manual/multiplayer.md)
- [IMultiplayerService API (2.4)](https://docs.unity3d.com/Packages/com.unity.services.multiplayer@2.4/api/Unity.Services.Multiplayer.IMultiplayerService.html)
- [SessionOptionsExtensions API (2.4)](https://docs.unity3d.com/Packages/com.unity.services.multiplayer@2.4/api/Unity.Services.Multiplayer.SessionOptionsExtensions.html)
- [Multiplayer Services changelog (2.4)](https://docs.unity3d.com/Packages/com.unity.services.multiplayer@2.4/changelog/CHANGELOG.html)
- [Netcode for GameObjects (2.13, Unity 6.0 to 6.3)](https://docs.unity3d.com/Packages/com.unity.netcode.gameobjects@2.13/manual/index.html)
- [Netcode for Entities (1.12, Unity 6.0 to 6.3)](https://docs.unity3d.com/Packages/com.unity.netcode@1.12/manual/index.html)
- [Multiplayer Play Mode scenarios (1.6, Unity 6.0)](https://docs.unity3d.com/Packages/com.unity.multiplayer.playmode@1.6/manual/play-mode-scenario/play-mode-scenario-create.html)
- [Multiplayer Play Mode (3.0, Unity 6.3 and later)](https://docs.unity3d.com/Packages/com.unity.multiplayer.playmode@3.0/manual/index.html)
