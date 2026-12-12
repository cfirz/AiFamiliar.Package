---
name: physics-collision-diagnostics
description: "Why collisions or triggers don't fire: body types, layer matrix, CCD, 2D vs 3D, mesh colliders."
requires:
  unity: ">=6000.0"
tools: [settings, docs]
---

# Physics collision and trigger diagnostics

## When this applies

`OnCollisionEnter` or `OnTriggerEnter` (or the 2D versions) never runs, objects pass through each other, a raycast
hits or misses a trigger unexpectedly, or a collider seems to be in the wrong place. Work through the checks in
order. Everything up to the fix is read-only and runs on the analysis turn.

## Which pairs send messages (3D)

A collider with no Rigidbody (or ArticulationBody) is **static**; with a Rigidbody it is **dynamic**, or
**kinematic** when Is Kinematic is on. A trigger is a collider with Is Trigger on.

| Pair | Collision messages | Trigger messages |
|---|---|---|
| dynamic + anything (static, kinematic, dynamic) | yes | yes, if either is a trigger |
| kinematic + kinematic, kinematic + static | no | yes, if either is a trigger |
| static + static (trigger or not) | no | no |

Collision messages need at least one dynamic body. Triggers need at least one Rigidbody in the pair (a static
trigger fires only for a body moving through it). The Physics setting Contact Pairs Mode can enable
kinematic-kinematic and kinematic-static pairs; it has no typed key, so read `get_project_settings`
`section:"physics"` `raw:true` for its path before using `raw_fields`.

## Steps

1. **Find both objects:** `find_gameobjects` with `name` or `component` (a substring: `"Collider"` also matches
   `BoxCollider2D`, `"Rigidbody"` also matches `Rigidbody2D`), then `get_gameobject` `include_fields:true` on each:
   its `layer`, active flags, and every component's fields (`m_IsTrigger`, `m_IsKinematic`, the collision detection
   mode, `m_Convex`, Include/Exclude Layers). A Rigidbody on a parent counts for its child colliders: read the
   parents too (`get_scene_hierarchy`). The transform scale is local; check the parents' scale as well.
2. **Same physics world.** 3D and 2D physics never interact: a `BoxCollider2D` ignores a `Rigidbody` and a
   `BoxCollider`. Both objects must use one family: `Collider` + `Rigidbody` with `OnCollisionEnter(Collision)` /
   `OnTriggerEnter(Collider)`, or `Collider2D` + `Rigidbody2D` with `OnCollisionEnter2D(Collision2D)` /
   `OnTriggerEnter2D(Collider2D)`.
3. **The script.** `grep` the project for the handler name, then `read_file` it: the method must be on a
   MonoBehaviour on the collider's GameObject or on its Rigidbody's GameObject, spelled exactly, with the parameter
   type the docs give; either object's script can handle it. A disabled MonoBehaviour still receives
   physics messages; an inactive GameObject receives none.
4. **Layers.** `get_project_settings` `section:"physics"` (or `"physics2d"`) returns `layerCollisionMatrix` as the
   ignored layer pairs, named layers already by name. A pair listed there never collides. (`get_tags_and_layers`
   gives the index `update_gameobject` `layer` takes.) Then check
   the Rigidbody's and collider's Layer Overrides (Include Layers, Exclude Layers, Layer Override Priority), which
   override the matrix for that body.
5. **Speed and tunnelling.** With Discrete detection a fast body can move past a thin collider in one physics
   step. In order: Continuous Speculative; then Continuous (against static colliders) or Continuous Dynamic
   (against moving ones). CCD covers Box, Sphere and Capsule colliders; sweep CCD misses contacts caused by rotation. A shorter
   fixed timestep (`get_project_settings` `section:"time"`, `fixedDeltaTime`) also helps and costs CPU.
6. **Mesh colliders.** A concave (non-convex) MeshCollider can only be static or kinematic, and two concave mesh
   colliders never collide: set Convex (255 triangles at most) on one, or build a compound of primitive colliders.
   Collision faces are one-sided.
7. **Simulation and transforms.** `simulationMode` `script` means nothing moves until a script calls
   `Physics.Simulate` (`Physics2D.Simulate` for 2D). Moving a Rigidbody's Transform directly, or moving a static
   collider, bypasses the solver and misses contacts: move bodies with `Rigidbody.MovePosition` (or forces)
   and make a moving collider a kinematic body. A query right after a Transform change sees the old position
   unless the script calls `Physics.SyncTransforms` (`Physics2D.SyncTransforms`) before the query; prefer that. The
   `autoSyncTransforms` setting syncs before every query, costs performance, and its scripting property is obsolete
   on 6000.3.
8. **Queries.** Raycasts hit triggers when `queriesHitTriggers` is on (the default); a call can override it with
   `QueryTriggerInteraction.Ignore` or `Collide`. `queriesHitBackfaces` (off by default) controls mesh back faces.
   2D has `queriesHitTriggers` and `queriesStartInColliders`.

## Fixing (plan steps)

- Components: `update_component` (for example `type:"BoxCollider"`, `fields:{"isTrigger": true}`;
  `type:"Rigidbody"`, `fields:{"isKinematic": true}` or `{"collisionDetectionMode": "ContinuousSpeculative"}`), or
  `add_component` `Rigidbody` / `Rigidbody2D`. Use the field names `get_gameobject` printed when in doubt. Each
  previews on the analysis turn and applies in a plan step; Ctrl+Z undoes them.
- Layers: `update_gameobject` `layer` (an index); `set_project_settings` `section:"physics"`
  `settings:{"layerCollisionMatrix": {"collide": [["Player", "Pickups"]]}}` (or `ignore`). The setting is written
  to `ProjectSettings/` at the next File > Save Project.
- Script edits (handler signature, `MovePosition`, `SyncTransforms`, logging) are C# changes in an earlier step.

## Verify (play-test)

1. Add a `Debug.Log` in each handler (a C# change in a plan step), then `set_play_mode` `action:"play"` (needs
   Settings > Allow Play Mode Control); if entering Play reloads scripts, the turn ends: continue on the next turn.
2. Load the `playtest` family: `set_time_controls` `time_scale:0.1` slows the game to watch a fast contact;
   `simulate_input` can drive the player (Input System only). These run on the analysis turn, never in a plan.
3. `get_console` for the log lines, `capture_screenshot` for the Game view, then `set_play_mode` `action:"stop"`.
4. The user can open **Window > Analysis > Physics Debugger**: it draws collision geometry, contacts and queries in
   the Scene view, and its Info tab shows a selected body's velocity and sleep state.

## Pitfalls

- **Unity 6 renames** (see the `unity6-api-pitfalls` skill): `Rigidbody.velocity` is `linearVelocity`, `drag` is
  `linearDamping`, `angularDrag` is `angularDamping`; `Rigidbody2D.isKinematic` became `bodyType`;
  `Physics.autoSimulation` became `simulationMode`; `PhysicMaterial` is `PhysicsMaterial`. `Physics.autoSyncTransforms` /
  `Physics2D.autoSyncTransforms` are `[Obsolete]` on 6000.3 (use `SyncTransforms`); confirm with `unity_api`.
- **Disabled or destroyed inside a trigger:** no `OnTriggerExit` (or `OnCollisionExit`) is sent for that pair.
  In 2D, Callbacks On Disable (Physics 2D settings) sends collision callbacks when a collider with contacts is disabled.
- **2D kinematic bodies** collide only with dynamic bodies unless Use Full Kinematic Contacts is on.
- **Reuse Collision Callbacks** (on by default) reuses the `Collision` object: copy what you need, don't keep it.
- **A NavMeshAgent** with a non-kinematic Rigidbody fights the physics; make it kinematic for triggers.
- **A trigger collider** with no Rigidbody on either side fires nothing, however much it overlaps.

## Docs

The Manual links are the 6000.3 pages; for 6000.0, change `6000.3` to `6000.0` in the URL (all exist on both, but
the 6000.0 OnTrigger page lacks the disabled-collider section). `unity_docs` (the `docs` family) reads them.

- [Interaction between collider types](https://docs.unity.com/en-us/engine/6000.3/manual/physics-section/physics-overview/collision-section/collider-interactions/collider-types-interaction.md)
- [Introduction to collider types](https://docs.unity.com/en-us/engine/6000.3/manual/physics-section/physics-overview/collision-section/collider-types-introduction.md)
- [OnTrigger events](https://docs.unity.com/en-us/engine/6000.3/manual/physics-section/physics-overview/collision-section/collider-interactions/ontrigger.md)
- [OnCollision events](https://docs.unity.com/en-us/engine/6000.3/manual/physics-section/physics-overview/collision-section/collider-interactions/oncollision.md)
- [Layer-based collision detection](https://docs.unity.com/en-us/engine/6000.3/manual/physics-section/physics-overview/collision-section/collision-detection/layer-based-collision.md)
- [Choose a collision detection mode](https://docs.unity.com/en-us/engine/6000.3/manual/physics-section/physics-overview/collision-section/collision-detection/choose-collision-detection-mode.md)
- [Introduction to Mesh colliders](https://docs.unity.com/en-us/engine/6000.3/manual/physics-section/physics-overview/collision-section/collider-shapes/mesh-colliders/introduction.md)
- [Rigidbody component reference](https://docs.unity.com/en-us/engine/6000.3/manual/physics-section/physics-overview/rigidbody/class-rigidbody.md)
- [Physics settings](https://docs.unity.com/en-us/engine/6000.3/manual/unity-editor/editor-settings-reference/comp-manager-group/class-physics-manager.md)
- [Physics 2D settings](https://docs.unity.com/en-us/engine/6000.3/manual/unity-editor/editor-settings-reference/comp-manager-group/class-physics2dsettings.md)
- [Kinematic Rigidbody 2D reference](https://docs.unity.com/en-us/engine/6000.3/manual/unity2d/2d-physics/rigidbody-2d/body-types/kinematic-body-type/reference.md)
- [Optimize transform value syncing](https://docs.unity.com/en-us/engine/6000.3/manual/physics-section/physics-overview/physics-optimization/cpu/transform-sync.md)
- [Manually set physics simulation](https://docs.unity.com/en-us/engine/6000.3/manual/physics-section/physics-overview/physics-optimization/cpu/manual-simulation.md)
- [Physics Debug window](https://docs.unity.com/en-us/engine/6000.3/manual/physics-section/physics-overview/physics-debug-visualization.md)
- [QueryTriggerInteraction](https://docs.unity.com/en-us/engine/6000.3/script-reference/unityengine/querytriggerinteraction.md)
