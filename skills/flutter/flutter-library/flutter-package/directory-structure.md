# Flutter package directory structure

Layout for a pure Dart/Flutter package with no native code. Consumers import one barrel file. Everything under `internal` is never exported.

## Layout

```text
<package>/
├── lib/
│   ├── <package>.dart      # barrel: the only file consumers import
│   └── src/
│       ├── api/            # classes consumers call
│       ├── model/          # public data types used by api
│       ├── exception/      # public exceptions and error types
│       ├── config/         # public configuration
│       └── internal/       # implementation, never exported
├── test/                   # mirrors lib/src
├── example/
└── pubspec.yaml
```

- There is no `lib/api` folder. The barrel file is the public API.
- Add other public folders under `src/` only when needed.

## Rules

- Consumers MUST import only `package:<package>/<package>.dart`. They MUST NOT need a `src/` import.
- The barrel MUST export only `api`, `model`, `exception`, `config` files that are meant to be public. Prefer `export ... show <Name>` so each public name is deliberate.
- The barrel MUST NOT export anything from `internal`.
- `internal` MAY depend on `api`, `model`, `exception`, `config`. Those folders MUST NOT depend on `internal`.
- A public type MUST NOT expose an `internal` type in its signatures.
- Public types that consumers see MUST NOT live under `internal`.
- Dart cannot enforce this. `src/` is a convention, so keep the barrel strict.

## Reference

- [Dart package layout conventions](https://dart.dev/tools/pub/package-layout)
- [Create packages](https://docs.flutter.dev/packages-and-plugins/developing-packages)
