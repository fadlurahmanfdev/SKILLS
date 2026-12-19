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
npx skills add OWNER/skills --skill flutter-apps
npx skills add OWNER/skills --skill flutter-library
npx skills add OWNER/skills --skill cryptography
npx skills add OWNER/skills --skill kotlin-app
npx skills add OWNER/skills --skill kotlin-library
npx skills add OWNER/skills --skill ux-skills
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
├── cryptography/            # target layout: skills/<skill-name>/
│   ├── SKILL.md
│   ├── practices/
│   └── platforms/
├── ux-skills/               # target layout, SKILL.md only
│   └── SKILL.md
├── android/
│   └── monorepo-android/    # legacy layout, pending migration
├── flutter/
│   ├── flutter-apps/
│   ├── flutter-library/     # flutter-package/ (written), flutter-plugin/ (placeholder)
│   └── multi-repo-flutter/
├── kotlin/
│   ├── kotlin-app/          # legacy layout, has practices/
│   └── kotlin-library/      # legacy layout, has practices/
└── digital-credentials/
    └── digital-credentials/
```

- Target path pattern: `skills/<skill-name>/SKILL.md`. Skills still on `skills/<category>/<skill-name>/` are being migrated one at a time.
- AI agents creating or editing skills: read [AGENTS.md](AGENTS.md).
- No root `SKILL.md` (that would shadow nested skills).
- Optional per skill: `practices/`, `platforms/`, `references/`, `scripts/`, `assets/`.

## Current skills

| Skill | Category | Status |
|-------|----------|--------|
| `monorepo-android` | android | stub (internal) |
| `multi-repo-flutter` | flutter | stub (internal) |
| `flutter-apps` | flutter | stub (internal) |
| `kotlin-app` | kotlin | tooling guidance written (internal) |
| `kotlin-library` | kotlin | directory structure written (internal) |
| `flutter-library` | flutter | package structure written, plugin placeholder (internal) |
| `cryptography` | (flat) | in progress |
| `ux-skills` | (flat) | in progress |
| `digital-credentials` | digital-credentials | stub (internal) |

## Add a skill

See [AGENTS.md](AGENTS.md) for the layout and writing rules:

1. Create `skills/<skill-name>/SKILL.md`.
2. Fill `name` + `description` frontmatter.
3. Author instructions; remove `metadata.internal: true` when ready.

## License

[MIT](LICENSE)
