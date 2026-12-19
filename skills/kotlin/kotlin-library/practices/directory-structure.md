# Directory structure

Layout for a Kotlin library (JVM or Android, single module). Consumers use only `api` and the public types next to it. Everything else is implementation.

## Layout

```text
<library>/
├── build.gradle.kts
└── src/
    ├── main/kotlin/<group>/<library>/
    │   ├── api/            # classes consumers call
    │   ├── model/          # public data types used by api
    │   ├── exception/      # public exceptions and error types
    │   ├── config/         # public configuration and builders
    │   └── internal/       # implementation, not visible to consumers
    └── test/kotlin/<group>/<library>/   # mirrors main
```

- Add other public packages (for example `callback`, `extension`) only when needed. Public means consumers can see and depend on it.
- Public types that consumers see (`model`, `exception`, `config`) MUST NOT live under `internal`.

## Rules

- `api` is the facing surface. Keep it small. Consumers MUST NOT need anything from `internal` to use the library.
- `internal` MAY depend on `api`, `model`, `exception`, `config`. Those packages MUST NOT depend on `internal`.
- A package name is only a convention. Enforce it: mark every declaration in `internal` with the `internal` modifier, and turn on explicit API mode so public declarations are always deliberate.
- A type in `api` MUST NOT expose a type from `internal` in its signatures.
- Tests mirror the main package layout. Tests of `internal` live in the same module's test source set.

## Enforcement

- `internal` visibility: [Kotlin visibility modifiers](https://kotlinlang.org/docs/visibility-modifiers.html)
- Explicit API mode: [Kotlin explicit API mode](https://kotlinlang.org/docs/api-guidelines-backward-compatibility.html#explicit-api-mode)
