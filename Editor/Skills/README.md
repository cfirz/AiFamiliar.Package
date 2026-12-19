# Built-in skills

Each subfolder here with a `SKILL.md` is a skill that ships with AI Familiar. Skills are on-demand
knowledge: the assistant sees a one-line index (`name - description`) and loads a skill with `load_skill`
only when the task needs it.

This folder ships with these skills:

- `unity6-api-pitfalls`: Unity 6's renamed and deprecated APIs, and how to target several Unity versions.
- Rendering: `birp-to-urp` (moving a Built-in project to URP), `urp-post-processing` (Volumes and their overrides),
  `render-graph-review` (reviewing renderer features and passes for the render graph API) and
  `shader-graph-custom-nodes` (Custom Function nodes and their HLSL files).
- 2D: `pixel-perfect-2d`, `sprite-slicing`, `sprite-atlases`, `tile-palettes` and `rule-tiles`.
- World building: `terrain-authoring` (texture layers, trees, grass and detail meshes, and holes on a terrain).

AI Familiar also reads project skills from
`Assets/AiFamiliarData/Skills/<name>/SKILL.md` (tracked by git, so a team shares them) and, when
"Load repo rules and skills" is on in Settings, from the repository's `.claude/skills/<name>/SKILL.md`.
A project skill with the same name replaces a repo skill, and a repo skill replaces a built-in one.

## Layout

```
<skill-name>/
  SKILL.md          required: frontmatter, then the instructions
  references/*.md   optional: other .md and .txt files the assistant can read with load_skill
```

`SKILL.md` frontmatter:

```
---
name: <skill-name>            # kebab-case, the same as the folder name
description: One line saying what the skill covers and when to load it (the index cuts it at 160 characters).
requires:                     # optional hard gate: the Unity version and packages the skill can't work without
  unity: ">=6000.0"           # also ">=6000.3.10f1"; a bare "6000.3" means any 6000.3.x, "6000" any 6000.x
packages:                     # optional, informational: what the skill is about (never hides it)
  com.unity.render-pipelines.universal: ">=14.0.0"
tools: [assets]               # optional: tool families to load together with the skill
user-invocable: true          # optional, default true
model-invocable: true         # optional, default true; false = slash command only
---
```

A skill also appears as a slash command: type `/skill-name` and what you want, and the assistant gets the skill together with your text. Set `user-invocable: false` to keep it out of the list. Switch any skill off in Settings > Skills; a skill whose `requires` are not met is hidden, and Settings says why.

## Writing a good skill

- Keep `description` short and specific. It is sent with every request; the body costs nothing until it is loaded.
- Put the instructions the assistant needs in `SKILL.md`, and longer reference material in separate `.md` or `.txt`
  files that `SKILL.md` points to. Each file is read in pages of about 12,000 characters.
- Skill and folder names use lowercase letters, digits and single hyphens. Don't name a folder `config` or `rules`,
  or start it with a dot: the package build skips those folders.
