# Agent guide

This repository is a collection of Agent Skills. This file is the single source of truth for any AI agent that creates or edits a skill here, whatever model or tool it runs on. `CLAUDE.md` and `GEMINI.md` only point here.

## Layout

- Target layout: `skills/<skill-name>/SKILL.md`. No category folder.
- The folder name MUST equal the `name` in the `SKILL.md` frontmatter.
- MUST NOT add a `SKILL.md` at the repository root.
- Migration status: only `skills/cryptography/` uses the target layout. The other skills still use `skills/<category>/<skill-name>/` and will be migrated one at a time. Do not move a skill unless asked.

## Anatomy of a skill

```text
skills/<skill-name>/
├── SKILL.md          # entry point and switcher only
├── practices/        # what to do, independent of any language or platform
│   └── <topic>.md
├── contracts/        # what an app defines around a scheme, owned by the app and not by a library
│   └── <topic>.md
└── platforms/        # how to do it on one platform
    └── <platform>.md
```

Every folder is optional. A small skill MAY hold all its content directly in `SKILL.md` and have no `practices/` or `platforms/`. Add a folder only when the skill needs it. Optional extras: `scripts/`, `assets/`.

### `SKILL.md`

- Frontmatter: `name` and `description`. The description says what the skill does and when to use it, in third person.
- Body: when the skill has `practices/` or `platforms/`, a short router that tells the reader which file to read for each task and each platform, and in what order, with no rules or code. When the skill has neither, the rules live directly in the body.
- Keep stubs marked with `metadata.internal: true` until the skill is ready.

### `practices/`

Best practices that stay true in any language.

- Content: do's and don'ts, flows, checklists, and sequence diagrams (Mermaid).
- In a skill that spans several platforms, a practice MUST NOT name a programming language, library, class, method or exception.
- The one exception: a closing "Platform implementations" list of links to `../platforms/` files. Link labels may name the platform; the body may not.
- In a skill that targets one platform (for example a Kotlin skill), do not create `platforms/`. A practice MAY name that platform's tools and hold their configuration, as an "Options" section with one subsection per tool, after the tool-neutral rules.
- MUST NOT reference example projects or their names. Use neutral placeholders such as `<app>/v1/<flow>`.
- Test (multi-platform skills): if the app were rewritten in another language, the file would still be correct.
- One file per topic or scheme. Do not create practices the user did not ask for.

### `contracts/`

What the parties of one app agree on around a scheme: labels, key IDs, identifiers, message and `aad` layouts, payload formats, challenge and replay flows, key registration. A library does not own any of it.

- MUST NOT mix a contract rule into a `practices/` file, or a cryptographic rule into a `contracts/` file. Link between them instead.
- A practice that needs context bytes says the caller supplies them and links to the contract file. It MUST NOT say what they contain.
- A library built from a practice MUST use the caller's bytes (message, `aad`, `info`, salt) unchanged. It MUST NOT add a label, a key ID, a version or a layout of its own.
- Same rules as `practices/`: no language, library, class or method names, no example project names, neutral placeholders such as `<app>/v1/<flow>`.
- One file per scheme, named like its practice file. Open with a statement that the contract belongs to the app, then a "Decisions to write down" list and a checklist.

### `platforms/`

Material specific to one platform.

- One file per platform (for example `kotlin.md`, `swift.md`, `flutter.md`). Do not split per scheme.
- Content: recommended libraries and native APIs with minimum versions, links to official docs, a table mapping practice rules to platform features, and platform-only gotchas.
- Prefer links to official documentation over pasted code. Allow a snippet only when a rule is easy to get wrong, and keep it to a few lines.
- A platform with no guidance yet gets a file that only points to the practice file. Do not invent platform steps.
- Open the file with links to the related practice files. Verify library claims against official sources before writing them. Mark anything unverified `TODO`.

## Writing rules (model-agnostic)

- Write plain markdown. No tool names, vendor names or vendor-specific syntax in skill content.
- Say "read `path`" in plain words and use relative links only.
- Use imperative, unambiguous wording: MUST, MUST NOT, "read this next".
- Diagrams are Mermaid code blocks, which are plain text.
- Keep `SKILL.md` under 500 lines; push detail into `practices/` and `platforms/`.
- Do not copy the same rule into two files; link instead.

## Before finishing

- [ ] Folder name equals frontmatter `name`
- [ ] If the skill has `practices/` or `platforms/`, `SKILL.md` only routes and every file it names exists
- [ ] In multi-platform skills, `practices/` and `contracts/` mention no language, library or platform API
- [ ] `practices/` holds no contract rule (label, key ID, identifier, layout, flow) and `contracts/` holds no cryptographic rule
- [ ] `platforms/` files link to their practices and to official docs
- [ ] Every relative link resolves
- [ ] No vendor-specific wording in skill content
- [ ] `README.md` layout and skill table updated
