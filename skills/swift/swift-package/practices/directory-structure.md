# Directory structure

Layout for a Swift package (single library target). Consumers use only the public declarations in `API`, `Model`, `Exception` and `Configuration`. Everything else is implementation.

## Layout

```text
<Library>/
├── Package.swift
├── Sources/<Library>/
│   ├── API/             # types consumers call
│   ├── Model/           # public data types used by API
│   ├── Exception/       # public error types
│   ├── Configuration/   # public configuration
│   └── Internal/        # implementation, internal access
├── Tests/<Library>Tests/   # mirrors Sources
└── Example/                # minimal example
```

- Add other public folders (for example `Extension`) only when needed. Public means consumers can see and depend on it.
- Public types that consumers see (`Model`, `Exception`, `Configuration`) MUST NOT live under `Internal`.

## Rules

- `API` is the facing surface. Keep it small. Consumers MUST NOT need anything from `Internal` to use the package.
- `Internal` MAY depend on `API`, `Model`, `Exception`, `Configuration`. Those folders MUST NOT depend on `Internal`.
- A folder name is only a convention. Declarations default to `internal`, so mark only the deliberate API `public` (or `open` when consumers must subclass).
- A type in `API` MUST NOT expose a type from `Internal` in its signatures.
- Tests mirror the `Sources` layout. Tests of `Internal` use `@testable import`.
- Start with one target. Split into several targets only when needed. To share a declaration between targets of the same package without making it public, use `package` access.
- TODO: no compiler option that forces explicit access modifiers is verified. A lint rule can require them (see below).

## Enforcement

- Default `internal`, `public`, `open`, `package`: [Swift access control](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/accesscontrol/)
- `package` access (Swift 5.9 or later): [SE-0386](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0386-package-access-modifier.md)
- Require an explicit access modifier on every declaration (opt-in rule): [SwiftLint `explicit_acl`](https://realm.github.io/SwiftLint/explicit_acl.html)

## Reference

- [Swift Package Manager](https://www.swift.org/documentation/package-manager/)
- [DocC](https://www.swift.org/documentation/docc/) for `///` documentation comments
