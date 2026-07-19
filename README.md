# compose-mp-skills

Claude Code skills for Compose Multiplatform development, packaged as a plugin.

## Skills

- **compose-multiplatform-design** — Guidance for distinctive, intentional
  visual design when building or reshaping Compose Multiplatform UI in Kotlin:
  themes, typography, color, layout, and motion that don't read as templated
  Material defaults.

## Install

In Claude Code:

```
/plugin marketplace add coreykaylor/compose-mp-skills
/plugin install compose-mp-design@corey-skills
```

## Layout

```
.claude-plugin/
  plugin.json        # plugin manifest
  marketplace.json   # makes this repo installable as its own marketplace
skills/
  compose-multiplatform-design/
    SKILL.md
```

Add new skills as sibling directories under `skills/` and bump the version in
`plugin.json`; installed users pick up changes via `/plugin marketplace update`.
