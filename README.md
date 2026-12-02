# Skills

Open-source [Agent Skills](https://agentskills.io/) monorepo — reusable instructions for AI coding agents (Cursor, Claude Code, Codex, and others that follow the `SKILL.md` standard).

Skills are organized by category under `skills/`. Stub skills ship with placeholder content; replace the TODOs before treating a skill as production-ready.

> Replace `OWNER` below (and in [LICENSE](LICENSE)) with your GitHub user or org once the repo is published.

## Install

Requires the [skills CLI](https://skills.sh/) (`npx skills`).

```bash
# List skills in this monorepo
npx skills add OWNER/skills --list

# Install one skill by frontmatter name
npx skills add OWNER/skills --skill monorepo-android
npx skills add OWNER/skills --skill multi-repo-flutter
npx skills add OWNER/skills --skill flutter
npx skills add OWNER/skills --skill cryptography
npx skills add OWNER/skills --skill digital-credentials

# Install everything (use sparingly)
npx skills add OWNER/skills --skill '*'
```

Work-in-progress stubs use `metadata.internal: true`. To see/install them before they are published:

```bash
INSTALL_INTERNAL_SKILLS=1 npx skills add OWNER/skills --list
```

Browse the ecosystem at [skills.sh](https://skills.sh/).

## Repository layout

```text
skills/
├── android/
│   └── monorepo-android/
├── flutter/
│   ├── flutter/
│   └── multi-repo-flutter/
├── cryptography/
│   └── cryptography/
└── digital-credentials/
    └── digital-credentials/
```

- Path pattern: `skills/<category>/<skill-name>/SKILL.md` (depth-2 catalog).
- No root `SKILL.md` (that would shadow nested skills).
- Optional per skill: `references/`, `scripts/`, `assets/`.

## Current skills

| Skill | Category | Status |
|-------|----------|--------|
| `monorepo-android` | android | stub (internal) |
| `multi-repo-flutter` | flutter | stub (internal) |
| `flutter` | flutter | stub (internal) |
| `cryptography` | cryptography | stub (internal) |
| `digital-credentials` | digital-credentials | stub (internal) |

## Add a skill

See [CONTRIBUTING.md](CONTRIBUTING.md). Short version:

1. Create `skills/<category>/<skill-name>/SKILL.md`.
2. Fill `name` + `description` frontmatter.
3. Author instructions; remove `metadata.internal: true` when ready.

## License

[MIT](LICENSE)
