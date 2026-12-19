# Flutter package directory structure

Layout for a pure Dart/Flutter package with no native code. Consumers import one barrel file. Everything under `internal` is never exported.

## Layout

```text
<package>/
├── lib/
│   ├── <package>.dart      # barrel: the only file consumers import
│   └── src/
│       ├── api/            # classes consumers call
│       ├── model/          # public output: data types the package returns to the consumer
│       ├── exception/      # public exceptions and error types
│       ├── config/         # public input: what the consumer passes to the package
│       └── internal/       # implementation, never exported
│           ├── config/     # internal input: normalized form of the public config
│           └── model/      # internal data: wire, storage or generated types
├── test/                   # mirrors lib/src
├── example/
└── pubspec.yaml
```

- There is no `lib/api` folder. The barrel file is the public API.
- Add other public folders under `src/` only when needed.

## Config and model

`config` and `model` are a naming convention for the two directions of data across the package boundary. Dart does not enforce them.

| | `config` | `model` |
|---|----------|---------|
| Direction | Consumer to package | Package to consumer |
| Meaning | The parameters the consumer supplies | The results the package hands back |
| Covers | Options set once at setup, and the parameters of a single call | Return values, stream events and callback payloads |
| Built by | The consumer | The package only, by mapping from internal data |

- A per-call parameter is still `config`. Do not add a separate `request` folder.
- `internal/config` and `internal/model` follow the same split inside the package. They are free to change shape between releases. A consumer never sees them.
- The public types are the stable contract. The internal types may mirror a network format, a storage format or generated code.
- Flow: consumer, public config, internal config, implementation, internal model, public model, consumer. The package maps at both ends of the boundary and nowhere else.

## Rules

- Consumers MUST import only `package:<package>/<package>.dart`. They MUST NOT need a `src/` import.
- The barrel MUST export only `api`, `model`, `exception`, `config` files that are meant to be public. Prefer `export ... show <Name>` so each public name is deliberate.
- The barrel MUST NOT export anything from `internal`.
- `internal` MAY depend on `api`, `model`, `exception`, `config`. Those folders MUST NOT depend on `internal`.
- A public type MUST NOT expose an `internal` type in its signatures.
- Public types that consumers see MUST NOT live under `internal`.
- Dart cannot enforce this. `src/` is a convention, so keep the barrel strict.
- Public `config` MUST be immutable (`final` fields, `const` constructor where possible). Use named parameters with defaults, so a new option can be added without breaking existing callers.
- Public `config` MUST be validated when it is built or first used. An invalid value MUST fail early with a public `exception` type.
- The package MUST convert public `config` to an internal config once, at the boundary, and resolve defaults there. The implementation MUST NOT read raw consumer input.
- Public `model` MUST be immutable and MUST be created only by mapping from internal data. The package MUST NOT return an internal or generated type.
- Public `model` SHOULD expose unmodifiable collections.
- Adding a value to a public enum or a subtype to a sealed class can break consumers that match on it. Prefer adding a field to an existing type.

## Reference

- [Dart package layout conventions](https://dart.dev/tools/pub/package-layout)
- [Create packages](https://docs.flutter.dev/packages-and-plugins/developing-packages)
- [Effective Dart: Design](https://dart.dev/effective-dart/design)
- The `config` and `model` split and the mapping at the boundary are common SDK practice. No official Dart page states them as a rule.
