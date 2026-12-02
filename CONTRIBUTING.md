# Contributing

Thanks for helping grow this Agent Skills monorepo.

## Layout rules

- Put every skill under `skills/<category>/<skill-name>/`.
- Each skill directory **must** contain a `SKILL.md`.
- **Do not** add a `SKILL.md` at the repository root — it shadows nested skill discovery for `npx skills` / [skills.sh](https://skills.sh/).
- Optional supporting folders (one level deep from `SKILL.md`):
  - `references/` — detailed docs the agent reads on demand
  - `scripts/` — helper scripts the agent can run
  - `assets/` — templates and static resources

## SKILL.md frontmatter

Required fields:

| Field | Rules |
|-------|--------|
| `name` | Lowercase letters, numbers, hyphens; max 64 chars; should match the skill folder name |
| `description` | Non-empty; third person; include **what** the skill does and **when** to use it |

Example:

```markdown
---
name: example-skill
description: >-
  Does X for Y. Use when the user asks about Y or works with Z.
---
```

### Work-in-progress skills

While a skill is unfinished, keep:

```yaml
metadata:
  internal: true
```

Internal skills stay out of normal public discovery. Remove `metadata.internal` (or set it to `false`) when the skill is ready to publish.

## Adding a new skill

1. Choose a single-noun category (e.g. `android`, `flutter`) or reuse an existing one.
2. Create `skills/<category>/<skill-name>/SKILL.md`.
3. Set `name` to match `<skill-name>`.
4. Write a specific description with trigger terms.
5. Keep the main `SKILL.md` concise (ideally under 500 lines); move deep detail into `references/`.
6. Open a PR describing the skill’s purpose and when agents should load it.

## Style

- Prefer concrete steps and examples over vague guidance.
- Assume the agent is already capable; only add domain knowledge it would not already know.
- Use POSIX-style paths (`scripts/helper.py`), not Windows-style paths.
