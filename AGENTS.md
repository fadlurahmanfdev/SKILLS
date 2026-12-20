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
├── practices/        # one file per scheme: the flow a library implements, then the best practice an app follows
│   ├── <topic>.md
│   └── <shared>.md   # scheme-neutral files that several schemes use (payload, challenge, signed message, key registry)
└── platforms/        # how to do it on one platform
    └── <platform>.md
```

Every folder is optional. A small skill MAY hold all its content directly in `SKILL.md` and have no `practices/` or `platforms/`. Add a folder only when the skill needs it. Optional extras: `scripts/`, `assets/`.

### `SKILL.md`

- Frontmatter: `name` and `description`. The description says what the skill does and when to use it, in third person.
- Body: when the skill has `practices/` or `platforms/`, a short router that tells the reader which file to read for each task and each platform, and in what order, with no rules or code. When the skill has neither, the rules live directly in the body.
- Keep stubs marked with `metadata.internal: true` until the skill is ready.

### `practices/`

Rules that stay true in any language. Each scheme file has two parts, so a reader or a prompt can take the library side or the app side.

- Shape of a scheme file, in this order: title and intro, an optional "When to use it", `## Flow (the library implements)`, `## Best practice (the app follows to use the flow)`, `## Checklist` with a "Library" list and an "App" list, "Platform implementations", "References".
- Flow: the steps and checks that are the same in every app, such as suite, nonce, validation, the order of verify and open, atomic challenge consume and envelope checks. A library MUST implement them. Sequence diagrams (Mermaid) of these flows belong here.
- Best practice: what the app decides and does to use the flow. Open with "Decisions to write down", a table with the columns `Decision`, `Example (non-normative)` and `Constraint from the flow`. The last column links to the Flow rule that limits the app's choice. Then give the rules for the bytes the caller builds (length-prefixed fields, one label per flow, rebuild from own state) and for keys (storage, rotation, logging).
- The caller supplies the content of `aad`, `info`, the salt and the signed bytes, because standards and mainstream libraries take them from the caller. A library MUST use those bytes unchanged in the primitive call. It MAY offer an optional helper that encodes fields in a fixed order with length prefixes. It MUST NOT hard-code a label, a key ID, a version or a layout: it takes them as configuration from the app.
- Shared files hold flows that several schemes use. A scheme file links to a shared file and MUST NOT borrow flows or rules from another scheme's file. A scheme that carries another scheme's payload (RSA key transport with an AES payload) MAY link to that file for the payload only.
- Examples are illustrations. Mark them non-normative, because each app chooses its own values.
- In a skill that spans several platforms, a practice MUST NOT name a programming language, library, class, method or exception.
- The one exception: a closing "Platform implementations" list of links to `../platforms/` files. Link labels may name the platform; the body may not.
- In a skill that targets one platform (for example a Kotlin skill), do not create `platforms/`. A practice MAY name that platform's tools and hold their configuration, as an "Options" section with one subsection per tool, after the tool-neutral rules.
- MUST NOT reference example projects or their names. Use neutral placeholders such as `<app>/v1/<flow>`.
- Test (multi-platform skills): if the app were rewritten in another language, the file would still be correct.
- One file per topic or scheme. Do not create practices the user did not ask for.

### Flow or best practice?

| Kind | Question it answers | Who can enforce it | Part |
|------|---------------------|--------------------|------|
| Flow | Which steps and checks does every app run, in the same order? (suite, key size, nonce, key validation, order of verify and open, atomic challenge consume, envelope checks, uniform error) | A library, without knowing the app | Flow |
| Best practice rule | How should the app build the bytes and use keys around the flow? (length-prefixed fields, one label per flow, rebuild from own state, key storage, rotation, logging) | The app. A library can offer helpers | Best practice |
| Decision | Which concrete bytes and numbers did this app choose? (label string, field order, key ID width, freshness window, size limits) | Only the app | Best practice, in "Decisions to write down", with a non-normative example |

Sort a rule with these questions, in order:

1. Could a library check or run it without knowing the app? It is Flow.
2. Is it a rule about the bytes the caller builds or about keeping keys? It is a best practice rule.
3. Is it a concrete value the app picks? It is a decision: write it as a table row with an example, never as a rule.

The Flow part never says what goes inside `aad`, `info` or the signed bytes. The Best practice part never says how to choose a nonce, validate a key or pick a curve.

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
- [ ] In multi-platform skills, `practices/` mentions no language, library or platform API
- [ ] Each scheme file has a Flow part and a Best practice part, in that order, and a Library and an App checklist
- [ ] The Flow part holds no content of `aad`, `info` or signed bytes, and the Best practice part holds no rule about the suite, nonce, key validation or curve
- [ ] No scheme file borrows flows or rules from another scheme's file: shared rules live in a shared file
- [ ] Every example is marked non-normative
- [ ] `platforms/` files link to their practices and to official docs
- [ ] Every relative link resolves
- [ ] No vendor-specific wording in skill content
- [ ] `README.md` layout and skill table updated
