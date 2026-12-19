---
name: kotlin-library
description: >-
  Placeholder. Guides Kotlin library development, plus shared tooling guidance
  for formatting, static analysis and dependency vulnerability scanning. Use
  when building, publishing, or maintaining a Kotlin library.
metadata:
  internal: true
---

# Kotlin Library

This file is an entry point. Pick the task and read the file named below.

Status: directory structure is written. API design, binary compatibility and publishing are still TODO.

| Task | Read |
|------|------|
| Organize packages and decide what consumers can see | [practices/directory-structure.md](practices/directory-structure.md) |

If a task has no file yet, say so. Do not invent rules.

## All libraries

- A library MUST ship its own minimal example that shows how to use its public API.
- Every public function MUST have a KDoc comment.
- `config` is what the consumer passes to the library. `model` is what the library returns. Both also exist under `internal` for the implementation. Public and internal types MUST be kept apart and mapped at the boundary. See "Config and model" in [practices/directory-structure.md](practices/directory-structure.md).

## Tooling guidance

The tooling files are shared with the app skill. Read them, then apply the library differences below.

| Task | Read |
|------|------|
| Check formatting, auto-format | [../kotlin-app/practices/code-formatting.md](../kotlin-app/practices/code-formatting.md) |
| Fix or configure static analysis issues | [../kotlin-app/practices/code-smell.md](../kotlin-app/practices/code-smell.md) |
| Scan dependencies for known vulnerabilities | [../kotlin-app/practices/code-and-dependency-scanner.md](../kotlin-app/practices/code-and-dependency-scanner.md) |

### Differences for a library

- code formatting (ktlint): same configuration. Keep `.editorconfig` in the library repository.
- code smell (detekt): same configuration. TODO: add library rules once public API guidance exists.
- dependency scanner (OWASP Dependency-Check): scan the dependencies the published artifact exposes to consumers (its runtime classpath). Run it before each release as well as on the schedule. When uploading SARIF to GitHub code scanning, use a distinct `category` per published module.
- A suppression hides a finding only from the library's own build. Consumers still inherit it, so note any known issue that ships in the release notes.
