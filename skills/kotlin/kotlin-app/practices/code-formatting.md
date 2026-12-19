# Code formatting

Guidance for formatting check and auto-format. The rules apply whatever tool is used. Tools are listed as options at the end. To add an alternative tool, add another subsection under Options.

## Rules

- **Check** only reports and fails with a non-zero exit. CI MUST run check. **Format** rewrites files and MUST run only locally or in a pre-commit step, never as a silent CI step.
- MUST keep one style config (`.editorconfig`) in the repository as the single source of truth. Editor settings MUST NOT override it.
- MUST pin the formatter version so local and CI results match.
- MUST keep exactly one tool in charge of formatting.
- MUST expose check and format as separate tasks. SHOULD run format before commit.
- When adopting on an existing code base, format everything in one dedicated commit with no logic changes.
- MUST NOT disable a rule project-wide to silence one file. Suppress narrowly and add a reason.

Preferable (no config kept): use the default style of the editor, format on save, run check by hand before review, leave tunables at defaults.

```mermaid
flowchart LR
    A[Edit code] --> B[Format locally]
    B --> C[Commit]
    C --> D[CI runs check]
    D -->|violations| E[Fail build]
    E --> B
    D -->|clean| F[Merge]
```

## Options

### ktlint

Versions were the latest release when written (2026-12). Re-check before use. `TODO` marks anything not verified against official docs. Prefer a version catalog; snippets inline versions for readability.

Docs: [code styles](https://ktlint.github.io/ktlint/latest/rules/code-styles/), [ktlint-gradle](https://github.com/JLLeitschuh/ktlint-gradle).

#### Choosing a code style

| Option | Style | When |
|--------|-------|------|
| Preferable | `intellij_idea` (Kotlin coding conventions) or `android_studio` (Android style guide) | You want to keep the editor's default formatter. No configuration is kept here. |
| Best practice | `ktlint_official` (the default since ktlint 1.0) | You want the strictest, most complete style. It combines the Kotlin coding conventions and the Android style guide and adds rules for topics they do not cover. |

`ktlint_official` can format code differently from the editor's default formatter, so turn editor auto-format off for Kotlin when using it.

#### Best practice configuration

`.editorconfig` at the repository root:

```ini
root = true

[*.{kt,kts}]
ktlint_code_style = ktlint_official
max_line_length = 140
indent_size = 4
insert_final_newline = true
```

`build.gradle.kts` (apply to every Kotlin module, for example from a convention plugin or `subprojects {}`):

```kotlin
plugins {
    id("org.jlleitschuh.gradle.ktlint") version "15.0.1"
}

ktlint {
    version.set("1.8.0") // pin the ktlint engine
}
```

| Practice rule | Command |
|---------------|---------|
| Check (CI) | `./gradlew ktlintCheck` |
| Auto-format (local) | `./gradlew ktlintFormat` |
| Format before commit | `./gradlew addKtlintFormatGitPreCommitHook` (TODO verify task name) |

- Do not also apply another formatter (for example the ktlint wrapper inside detekt, or Spotless with ktlint) to the same files.
- To suppress one finding, use `@Suppress("ktlint:standard:<rule-id>")` on the narrowest declaration and add a comment with the reason.
