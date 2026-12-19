# Directory structure

Layout for a Swift package (single library target). Consumers use only the public declarations in `API`, `Model`, `Exception` and `Configuration`. Everything else is implementation.

## Layout

```text
<Library>/
├── Package.swift
├── Sources/<Library>/
│   ├── API/             # types consumers call
│   ├── Model/           # public output: data types the package returns to the consumer
│   ├── Exception/       # public error types
│   ├── Configuration/   # public input: what the consumer passes to the package
│   └── Internal/        # implementation, internal access
│       ├── Configuration/   # internal input: normalized form of the public configuration
│       └── Model/           # internal data: wire, storage or generated types
├── Tests/<Library>Tests/   # mirrors Sources
└── Example/                # minimal example
```

- Add other public folders (for example `Extension`) only when needed. Public means consumers can see and depend on it.
- Public types that consumers see (`Model`, `Exception`, `Configuration`) MUST NOT live under `Internal`.

## Configuration and model

`Configuration` and `Model` are a naming convention for the two directions of data across the package boundary. Swift does not enforce them.

| | `Configuration` | `Model` |
|---|-----------------|---------|
| Direction | Consumer to package | Package to consumer |
| Meaning | The parameters the consumer supplies | The results the package hands back |
| Covers | Options set once at setup, and the parameters of a single call | Return values, callback payloads and emitted events |
| Built by | The consumer | The package only, by mapping from internal data |

- A per-call parameter is still `Configuration`. Do not add a separate `Request` folder.
- `Internal/Configuration` and `Internal/Model` follow the same split inside the package. They are free to change shape between releases. A consumer never sees them.
- The public types are the stable contract. The internal types may mirror a network format, a storage format or generated code.
- Flow: consumer, public configuration, internal configuration, implementation, internal model, public model, consumer. The package maps at both ends of the boundary and nowhere else.

## Rules

- `API` is the facing surface. Keep it small. Consumers MUST NOT need anything from `Internal` to use the package.
- `Internal` MAY depend on `API`, `Model`, `Exception`, `Configuration`. Those folders MUST NOT depend on `Internal`.
- A folder name is only a convention. Declarations default to `internal`, so mark only the deliberate API `public` (or `open` when consumers must subclass).
- A type in `API` MUST NOT expose a type from `Internal` in its signatures.
- Tests mirror the `Sources` layout. Tests of `Internal` use `@testable import`.
- Start with one target. Split into several targets only when needed. To share a declaration between targets of the same package without making it public, use `package` access.
- TODO: no compiler option that forces explicit access modifiers is verified. A lint rule can require them (see below).
- Public configuration MUST be an immutable value type. Give each option a default, so a new option can be added without breaking existing callers.
- Public configuration MUST be validated when it is built or first used. An invalid value MUST fail early with a public `Exception` type.
- The package MUST convert public configuration to an internal configuration once, at the boundary, and resolve defaults there. The implementation MUST NOT read raw consumer input.
- Public models MUST be value types and MUST be created only by mapping from internal data. The package MUST NOT return an internal or generated type.
- Adding a case to a public enum can break consumers that switch over it. Prefer adding a property to an existing type.

## Enforcement

- Default `internal`, `public`, `open`, `package`: [Swift access control](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/accesscontrol/)
- `package` access (Swift 5.9 or later): [SE-0386](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0386-package-access-modifier.md)
- Require an explicit access modifier on every declaration (opt-in rule): [SwiftLint `explicit_acl`](https://realm.github.io/SwiftLint/explicit_acl.html)

## Reference

- [Swift Package Manager](https://www.swift.org/documentation/package-manager/)
- [DocC](https://www.swift.org/documentation/docc/) for `///` documentation comments
- [Swift API Design Guidelines](https://www.swift.org/documentation/api-design-guidelines): clarity at the point of use.
- The `Configuration` and `Model` split and the mapping at the boundary are common SDK practice. No official Swift page states them as a rule.
