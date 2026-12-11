# claude_code_design_craft_skill — harness notes

There is no README. The skill itself, `design-craft/SKILL.md`, is the entry point.

## Facts a new session needs

| Thing | Where / value |
|---|---|
| Purpose | `design-craft`: a visual and product design method for any UI surface. Pick a structural archetype, parametrize it with semantic tokens, apply the surface guide, then verify against a checklist. |
| Layout | `design-craft/SKILL.md`: the workflow. `design-craft/references/archetypes/` (one file per archetype, `INDEX.md`), `references/guides/` (landing page, web app, mobile app, slides, product patterns), `references/tokens/` (palettes, fonts, imagery, `tokens.json`) and `references/token-mapping.md`. `design-craft.skill`: a zip package of `design-craft/`. `workspace/`: the eval run from skill creation (eval prompts, iteration-1 outputs, `grade.py`, a review viewer). |
| Install on this machine | `~/.claude/skills/design-craft/` is a plain copy of `design-craft/`, not a symlink. After editing here, copy the folder there again and rebuild `design-craft.skill`. |
| Testing | `workspace/evals/evals.json` holds the eval prompts. `workspace/grade.py` and the viewer come from the skill-creator flow. |
| Remote | `git@github.com:ShlomoSerber/claude_code_design_craft_skill.git`, branch `main`. |

## Invariants

1. **Structure, color, type, shape and elevation are independent axes.** Each one is chosen from a closed set in `references/`. Do not add free-form styling advice to `SKILL.md`.
2. **Charts are out of scope.** They belong to the `dataviz` skill, as the skill description says.
3. **`design-craft/` is the source.** `design-craft.skill` and the installed copy are derived from it and must match it.

## Conventions

Docs in English, terse. The user writes in Spanish (es-AR, voseo) and prefers autonomy: do the work, ask only before destructive or outward-facing actions. Commit and push only when asked.
