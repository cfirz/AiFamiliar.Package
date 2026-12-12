---
name: ai-navigation
description: "AI Navigation 2.0: NavMeshSurface bakes, modifiers, links, carving, agents, legacy upgrade."
requires:
  unity: ">=6000.0"
packages:
  com.unity.ai.navigation: ">=2.0.0"
tools: [packages, bake, docs]
---

# AI Navigation (NavMesh)

## When this applies

Characters should walk around a level (NavMesh agents), a bake fails or gives an empty or wrong navmesh, agents
won't move, or a project still uses the built-in navigation of Unity 2021 and earlier. In Unity 6 navigation is the
AI Navigation package (`com.unity.ai.navigation`, 2.0.x; 2.0.16 is the version released for 6000.0 and 6000.3):
NavMeshSurface, NavMeshModifier, NavMeshModifierVolume and NavMeshLink come from the package; NavMeshAgent and
NavMeshObstacle are engine components (`UnityEngine.AI`). `UnityEditor.AI.NavMeshBuilder` is deprecated, and the
Navigation Static and OffMeshLink Generation static flags are obsolete (`update_gameobject` refuses them).

Decisions to make with the user:
- **Agent types.** One NavMeshSurface bakes for one agent type (radius, height, step height, max slope). A second
  size of character needs its own agent type and its own surface.
- **What goes in.** Collect Objects: All Game Objects, Volume, Current Object Hierarchy, or NavMeshModifier
  Component Only; Include Layers; Use Geometry: Render Meshes or Physics Colliders (agents get closer to walls).
- **Static or changing.** Bake in the Editor for fixed levels; rebuild at runtime (below) for generated levels;
  NavMeshObstacle carving for things that move now and then (doors, crates).

## Steps

1. **Read the state (analysis turn):** `get_bake_status` (its `navmesh` section): the installed package version,
   `agentTypes` (id, name, radius, height, slope, climb) and every NavMeshSurface with its `agentTypeId`,
   `collectObjects`, `hasData`, `dataAssetPath` and `inMemoryOnly`. Read one component's fields with
   `get_components` `include_fields:true`; it prints them in the shape `update_component` takes back.
2. **Install (plan step):** when `installed` is null, `add_package` `identifier:"com.unity.ai.navigation"` as the
   last call of its own plan step; scripts reload. The components exist only after that step.
3. **Add a surface (later plan step):** `add_component` `type:"NavMeshSurface"` on the level root (or on each
   region), then `update_component` with field names as `get_components` printed them (`m_AgentTypeID`) or without
   the `m_` prefix, for example
   `{"agentTypeID": 0, "collectObjects": "Children", "layerMask": ["Default", "Ground"], "useGeometry": "PhysicsColliders"}`.
   The agent type id comes from `agentTypes`. New agent types are made in **Window > AI > Navigation**, Agents
   tab (the user does this; no tool writes them).
4. **Adjust input:** `add_component` `NavMeshModifier` on an object or a parent (Mode Add or Modify / Remove Object,
   Override Area, Apply to Children, Affected Agents); `NavMeshModifierVolume` to give a box region an area type
   (Not Walkable always wins; otherwise the highest area index wins). Areas and costs live on the Navigation
   window's Areas tab (Walkable, Not Walkable and Jump are built in).
5. **Bake (plan step):** `bake` `kind:"navmesh"`, optionally `surfaces:["Level/Ground"]` (hierarchy paths; default
   every enabled surface in the loaded scenes, disabled ones are listed as `skippedDisabled`). On the analysis turn
   the call is a preview with the output paths. The build is synchronous, so `wait` doesn't apply and it needn't
   be the step's last call. Each surface's scene must have been saved once (have a file; unsaved edits are fine);
   the data goes to `<scene folder>/<SceneName>/NavMesh-<GameObject>.asset` (a rebake reuses the surface's own
   file). Then `save_scene`, or the scene loses its reference. Ctrl+Z doesn't undo a bake. `action:"clear"`
   unassigns the data; the file goes to the OS trash only if AI Familiar made it (or it is at that conventional
   path), no other surface uses it, and it is inside the write scope.
6. **Links:** `add_component` `NavMeshLink` between two navmeshes of the same agent type (start and end points or
   Transforms, Width, Bidirectional, Area Type, Cost Override, Activated). Surfaces can also generate links when
   baking (Generate Links in the Inspector, limited by the agent type's Drop Height and Jump Distance).
7. **Obstacles:** `add_component` `NavMeshObstacle` (Box or Capsule). Without Carve agents only steer around it;
   with Carve it cuts a hole the pathfinder routes around. Carve Only Stationary (default) re-carves after the
   obstacle rests for Time To Stationary; turned off, it re-carves after each Move Threshold of movement.
8. **Agents:** `add_component` `NavMeshAgent` with `agentTypeID` matching the surface; Speed, Angular Speed,
   Acceleration, Stopping Distance, Auto Braking, Radius, Height, Priority (0-99, lower is more important), Area
   Mask. A script (a C# change in an earlier plan step) sets `NavMeshAgent.destination` or calls `SetDestination`.

## Runtime baking

For procedural levels a script calls `NavMeshSurface.BuildNavMesh()` (synchronous) or
`NavMeshSurface.UpdateNavMesh(surface.navMeshData)` (returns an `AsyncOperation`; rebuilds the changed regions of
existing data). `UnityEngine.AI.NavMeshBuilder` builds from your own `NavMeshBuildSource` lists. A smaller Tile Size
keeps runtime memory low. Confirm signatures with `unity_api` (`NavMeshSurface.UpdateNavMesh`).

## Moving from built-in navigation

Old projects get the package installed automatically, and their old navmesh keeps working. To convert, the user
opens **Window > AI > Navigation Updater**: NavMesh Scene Converter (moves the scene's baked navmesh to a
NavMeshSurface on a new `Navigation` GameObject and turns Navigation Static objects into NavMeshModifiers) and
OffMesh Link Converter (OffMeshLink to NavMeshLink in scenes and prefabs). The converters don't edit scripts:
replace the `OffMeshLink` class with `NavMeshLink` there. If scenes were baked with different agent settings, create matching agent types
first and assign them to the surfaces and agents. Delete any old NavMeshComponents GitHub scripts before
installing the package, or the duplicate classes conflict. `get_bake_status` lists surfaces only, so an
unconverted scene shows none.

## Verify

- `get_bake_status`: each surface `hasData:true` with a `dataAssetPath` (not `inMemoryOnly`).
- A bake result whose `note` says no geometry was collected means Collect Objects, Include Layers or Use Geometry
  excluded everything; fix them with `update_component` and bake again.
- `set_play_mode` `action:"play"` (needs Settings > Allow Play Mode Control); if entering Play reloads scripts, the
  turn ends: continue on the next turn. Then `get_console` and `capture_screenshot`; stop with `stop`.
  The navmesh shows as a blue overlay in the Scene view while the Navigation window is open.

## Pitfalls

- **Agent type mismatch:** an agent only uses navmesh baked for its own agent type; a surface baked for
  Humanoid ignores a second agent type.
- **Agent not on the navmesh:** an agent placed too far from the baked navmesh logs a warning and can't take a
  destination; move it onto the navmesh or bake where it stands.
- **Agent plus non-kinematic Rigidbody** fight over the transform: make the Rigidbody kinematic. Agent plus
  NavMeshObstacle on one object makes the agent avoid itself: enable only one. Agent plus root-motion Animator:
  let one drive the other (read `NavMeshAgent.velocity`, or turn off `updatePosition`).
- **Modifiers act at bake time only:** change one, then bake again. NavMeshModifierVolume changes only navmesh
  built for its Affected Agents.
- **Disabled surface or GameObject** unloads its navmesh; a default `bake` skips it (listed in `skippedDisabled`),
  and naming it in `surfaces` is refused.
- **Terrain trees (2.0.16):** a terrain bake now includes its painted trees; a NavMeshModifier set to Remove Object
  on a tree prefab, or the define `AI_NAVIGATION_IGNORE_TERRAIN_TREES`, keeps them out.
- **Carving costs a frame:** a NavMesh query sees an obstacle change one frame later.
- **OffMeshLink** is deprecated and can't be added from the Add Component menu; use NavMeshLink.

## Docs

`unity_docs` (the `docs` family) reads these with `url`; the package manual is pinned to 2.0.

- [AI Navigation manual (2.0)](https://docs.unity3d.com/Packages/com.unity.ai.navigation@2.0/manual/index.html)
- [Create a NavMesh](https://docs.unity3d.com/Packages/com.unity.ai.navigation@2.0/manual/CreateNavMesh.html)
- [NavMesh Surface](https://docs.unity3d.com/Packages/com.unity.ai.navigation@2.0/manual/NavMeshSurface.html)
- [NavMesh Modifier](https://docs.unity3d.com/Packages/com.unity.ai.navigation@2.0/manual/NavMeshModifier.html)
- [NavMesh Modifier Volume](https://docs.unity3d.com/Packages/com.unity.ai.navigation@2.0/manual/NavMeshModifierVolume.html)
- [NavMesh Link](https://docs.unity3d.com/Packages/com.unity.ai.navigation@2.0/manual/NavMeshLink.html)
- [NavMesh Obstacle](https://docs.unity3d.com/Packages/com.unity.ai.navigation@2.0/manual/NavMeshObstacle.html)
- [About NavMesh obstacles (carving)](https://docs.unity3d.com/Packages/com.unity.ai.navigation@2.0/manual/AboutObstacles.html)
- [NavMesh Agent](https://docs.unity3d.com/Packages/com.unity.ai.navigation@2.0/manual/NavMeshAgent.html)
- [Agents with other components](https://docs.unity3d.com/Packages/com.unity.ai.navigation@2.0/manual/MixingComponents.html)
- [Navigation window](https://docs.unity3d.com/Packages/com.unity.ai.navigation@2.0/manual/NavigationWindow.html)
- [Upgrade from built-in navigation](https://docs.unity3d.com/Packages/com.unity.ai.navigation@2.0/manual/UpgradeGuide.html)
- [NavMeshSurface API (2.0)](https://docs.unity3d.com/Packages/com.unity.ai.navigation@2.0/api/Unity.AI.Navigation.NavMeshSurface.html)
- [AI Navigation changelog (2.0)](https://docs.unity3d.com/Packages/com.unity.ai.navigation@2.0/changelog/CHANGELOG.html)
- [NavMeshAgent (6000.3)](https://docs.unity.com/en-us/engine/6000.3/script-reference/unityengine/ai/navmeshagent.md)
- [UnityEngine.AI.NavMeshBuilder (6000.3)](https://docs.unity.com/en-us/engine/6000.3/script-reference/unityengine/ai/navmeshbuilder.md)
