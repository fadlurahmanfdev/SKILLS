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

TODO: Replace this stub with real skill instructions for Kotlin libraries (API design, binary compatibility, publishing).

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
