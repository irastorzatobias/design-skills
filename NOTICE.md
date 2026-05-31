# NOTICE

This repository contains design skills adapted from the upstream project
[pbakaus/impeccable](https://github.com/pbakaus/impeccable), licensed under
the Apache License 2.0.

## Provenance

Each skill file (`skills/<name>/SKILL.md`) is derived from the corresponding
reference document at:

`https://github.com/pbakaus/impeccable/blob/main/.claude/skills/impeccable/reference/<name>.md`

The following modifications were applied:

- Removed parent-skill (`/impeccable`) setup orchestration so each skill is
  invocable standalone.
- Stripped references to upstream CLI scripts that do not ship with this
  repository (`scripts/context.mjs`, `scripts/palette.mjs`,
  `scripts/critique-storage.mjs`, `scripts/detect.mjs`, `scripts/live-server.mjs`,
  `scripts/pin.mjs`).
- Rewrote cross-command references (`/impeccable polish`, `/impeccable critique`,
  etc.) as plain skill names so they resolve in any harness.
- Added standard YAML frontmatter (`name`, `description`) at the top of each
  skill file to match the Claude Code / Codex skill format.

All design guidance, scoring rubrics, checklists, persona definitions, and
prose content is upstream content under Apache 2.0. Attribution to the
original author (Paul Bakaus, `pbakaus`) is preserved in the header of each
skill file.

## License

See `LICENSE` for the full Apache License 2.0 text. The Apache 2.0 license
permits use, modification, and redistribution under the terms specified
therein; this NOTICE file documents the modifications made downstream.
