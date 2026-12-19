# Directory structure

Layout for a Kotlin library (JVM or Android, single module). Consumers use only `api` and the public types next to it. Everything else is implementation.

## Layout

```text
<library>/
├── build.gradle.kts
└── src/
    ├── main/kotlin/<group>/<library>/
    │   ├── api/            # classes consumers call
    │   ├── model/          # public output: data types the library returns to the consumer
    │   ├── exception/      # public exceptions and error types
    │   ├── config/         # public input: what the consumer passes to the library, plus builders
    │   └── internal/       # implementation, not visible to consumers
    │       ├── config/     # internal input: normalized form of the public config
    │       └── model/      # internal data: wire, storage or generated types
    └── test/kotlin/<group>/<library>/   # mirrors main
```

- Add other public packages (for example `callback`, `extension`) only when needed. Public means consumers can see and depend on it.
- Public types that consumers see (`model`, `exception`, `config`) MUST NOT live under `internal`.

## Config and model

`config` and `model` are a naming convention for the two directions of data across the library boundary. Kotlin does not enforce them.

| | `config` | `model` |
|---|----------|---------|
| Direction | Consumer to library | Library to consumer |
| Meaning | The parameters the consumer supplies | The results the library hands back |
| Covers | Options set once at setup, and the parameters of a single call | Return values, callback payloads and emitted events |
| Built by | The consumer | The library only, by mapping from internal data |

- A per-call parameter is still `config`. Do not add a separate `request` package.
- `internal/config` and `internal/model` follow the same split inside the library. They are free to change shape between releases. A consumer never sees them.
- The public types are the stable contract. The internal types may mirror a network format, a storage format or generated code.

Data flows through the boundary like this:

```mermaid
flowchart LR
    C[Consumer] -->|public config| A[api]
    A -->|map, validate, apply defaults| IC[internal config]
    IC --> I[implementation]
    I --> IM[internal model]
    IM -->|map| M[public model]
    M --> C
```

## Rules

- `api` is the facing surface. Keep it small. Consumers MUST NOT need anything from `internal` to use the library.
- `internal` MAY depend on `api`, `model`, `exception`, `config`. Those packages MUST NOT depend on `internal`.
- A package name is only a convention. Enforce it: mark every declaration in `internal` with the `internal` modifier, and turn on explicit API mode so public declarations are always deliberate.
- A type in `api` MUST NOT expose a type from `internal` in its signatures.
- Tests mirror the main package layout. Tests of `internal` live in the same module's test source set.
- Public `config` MUST be immutable. Prefer a builder DSL with a lambda parameter over a long parameter list, so a new option can be added without breaking existing callers.
- Public `config` MUST be validated when it is built. An invalid value MUST fail early with a public `exception` type.
- The library MUST convert public `config` to an internal config once, at the boundary, and resolve defaults there. The implementation MUST NOT read raw consumer input.
- Public `model` MUST be immutable and MUST be created only by mapping from internal data. The library MUST NOT return an internal or generated type.
- Public `model` SHOULD avoid arrays and mutable collections. Expose read-only collections.
- Adding a case to a public enum or sealed hierarchy can break consumers that match on it. Prefer adding a field to an existing type.

## Enforcement

- `internal` visibility: [Kotlin visibility modifiers](https://kotlinlang.org/docs/visibility-modifiers.html)
- Explicit API mode: [Kotlin explicit API mode](https://kotlinlang.org/docs/api-guidelines-backward-compatibility.html#explicit-api-mode)

## Reference

- [Kotlin API guidelines for library authors](https://kotlinlang.org/docs/api-guidelines-introduction.html): minimal public API, builder DSLs, backward compatibility.
- The `config` and `model` split and the mapping at the boundary are common SDK practice. No official Kotlin page states them as a rule.
