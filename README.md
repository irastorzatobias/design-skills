# design-skills

Six standalone design-review skills for Claude Code, Codex, and other
skill-aware AI harnesses. Adapted from
[pbakaus/impeccable](https://github.com/pbakaus/impeccable) (Apache 2.0).

| Skill | When to use |
|---|---|
| **polish** | Final pass before shipping: alignment, spacing, interaction states, design-system drift |
| **critique** | UX review with Nielsen heuristic scoring, cognitive load checklist, anti-pattern verdict, persona red flags, P0–P3 priorities |
| **bolder** | Design feels safe / generic / underwhelming; amplify hierarchy, scale, color while rejecting AI cliches |
| **quieter** | Design feels loud / saturated / overstimulating; reduce intensity without going generic |
| **distill** | Design feels cluttered / overloaded; strip redundant elements, decoration, competing actions |
| **delight** | Add surgical personality to success / empty / loading / error / milestone moments |

Each skill is fully self-contained — no parent skill, no CLI scripts, no
external dependencies.

## Install in a project

The repo follows the canonical `skills/<name>/SKILL.md` layout, so any of
the common skill loaders work:

### Claude Code / Codex (manual)

```bash
git clone https://github.com/irastorzatobias/design-skills.git
cd your-project

# Option A: copy individual skills you want
cp -r ../design-skills/skills/polish .agents/skills/

# Option B: symlink the whole pack
ln -s ../../design-skills/skills .agents/skills/design-skills
```

If your harness reads from `.claude/skills/` or `.codex/skills/`, mirror
with symlinks pointing at `.agents/skills/`.

### npx skills (if you use the upstream installer)

```bash
npx skills add https://github.com/irastorzatobias/design-skills --skill polish
npx skills add https://github.com/irastorzatobias/design-skills --skill critique
# ...etc
```

## Recommended flow

`critique` produces a scored report with P0–P3 issues. The other five skills
are the fix steps:

```
critique  →  (bolder | quieter | distill | delight)  →  polish
```

`polish` is always the last step before shipping.

## Provenance

See `NOTICE.md` for the modifications applied to the upstream content and
`LICENSE` for the Apache 2.0 license text. Original author: Paul Bakaus
([`pbakaus/impeccable`](https://github.com/pbakaus/impeccable)).
