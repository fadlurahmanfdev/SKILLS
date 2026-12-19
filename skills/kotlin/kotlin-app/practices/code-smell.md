# Code smell

Guidance for static analysis for code smells and bugs. The rules apply whatever tool is used. Tools are listed as options at the end. To add an alternative tool, add another subsection under Options.

## Rules

Fixing an issue:

```mermaid
flowchart TD
    A[Issue reported] --> B{Real problem?}
    B -->|yes| C[Fix the code]
    B -->|no, false positive| D[Suppress at the narrowest scope with a reason]
    B -->|rule does not fit| E[Change shared config in its own change]
    C --> F[Re-run analysis]
    D --> F
    E --> F
```

- Fix the code first. Suppress only a confirmed false positive, at the smallest scope, with a reason.
- Changing the shared rule config MUST be a separate, reviewed change.
- MUST pin the analyzer version and build on the default rule set. The config lists differences only.
- MUST fail CI on any issue, and MUST run the type-resolution tasks in CI.
- MUST NOT enable rules that overlap with the formatter. Keep shared settings (line length) equal.
- For legacy code, commit a baseline and fail on any new issue. Shrink it over time. Never add new issues to it.
- Test code may have looser limits only for noisy rules, not be exempt from analysis.

Preferable (no config kept): run from the editor, enable extra rules one at a time, tune thresholds per module, treat warnings as advice.

## Options

### detekt

Versions were the latest release when written (2026-12). Re-check before use. `TODO` marks anything not verified against official docs. Prefer a version catalog; snippets inline versions for readability.

Docs: [style rule set](https://detekt.dev/docs/rules/style/), [getting started](https://detekt.dev/docs/intro).

The linked style page documents `2.0.0-alpha.8`. Use the stable `1.23.8` line until 2.0 is released. The 2.0 line uses plugin id `dev.detekt` and has renamed rules and config keys (see the detekt migration guide). Every rule below exists in 1.23.8 (TODO verify each against the 1.23.8 docs).

#### Choosing rules

| Option | What | Where |
|--------|------|-------|
| Preferable | Use the default rule set as is. Many style rules (for example `MagicNumber`, `WildcardImport`, `UnusedImport`, `ReturnCount`, `MaxLineLength`, `ForbiddenComment`) are already active by default. | No configuration kept here. |
| Best practice | Build on the defaults, align with the formatter, enable a few extra rules, and add a baseline. | Config below. |

#### Best practice configuration

`build.gradle.kts`:

```kotlin
plugins {
    id("io.gitlab.arturbosch.detekt") version "1.23.8"
}

detekt {
    buildUponDefaultConfig = true
    allRules = false
    parallel = true
    config.setFrom(files("$rootDir/config/detekt/detekt.yml"))
    baseline = file("$rootDir/config/detekt/baseline.xml") // only for legacy issues
}
```

`config/detekt/detekt.yml` (only the differences from the defaults):

```yaml
style:
  MaxLineLength:
    maxLineLength: 140        # keep equal to max_line_length in .editorconfig
  CanBeNonNullable:
    active: true              # needs type resolution
  NullableBooleanCheck:
    active: true              # needs type resolution
  ForbiddenMethodCall:
    active: true              # needs type resolution
    methods:
      - 'kotlin.io.println'
      - 'kotlin.io.print'
```

| Practice rule | Command |
|---------------|---------|
| Fast check, no type resolution | `./gradlew detekt` |
| Deep check in CI (type resolution) | `./gradlew detektMain detektTest` on JVM modules. On Android modules use the per-variant tasks, for example `detektDebug` (TODO verify names for the AGP version in use). |
| Create the baseline for legacy issues | `./gradlew detektBaseline` |

- Rules that need type resolution do nothing in plain `detekt`. CI MUST run the type-resolution tasks.
- Do not add the `detekt-formatting` plugin when ktlint already formats the code.
- To suppress one finding, use `@Suppress("<RuleName>")` on the narrowest declaration and add a comment with the reason.
