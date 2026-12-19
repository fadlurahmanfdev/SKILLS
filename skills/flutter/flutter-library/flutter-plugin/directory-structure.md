# Flutter plugin directory structure

Layout for a Flutter plugin with native Android and iOS code, in a single (non-federated) package. Only the Dart side is public to consumers. The native code is implementation.

## Layout

```text
<plugin>/
├── lib/
│   ├── <plugin>.dart           # barrel: the only file consumers import
│   └── src/
│       ├── api/  model/  exception/
│       ├── config/             # public config: AndroidConfig, DarwinConfig types
│       └── internal/           # includes the generated Dart file
├── pigeons/
│   └── messages.dart           # Pigeon input, the single source of the channel contract
├── android/src/main/kotlin/<group>/<plugin>/   # plugin entry class, generated Kotlin, internal
├── ios/<plugin>/               # Package.swift
│   └── Sources/<plugin>/       # plugin entry class, generated Swift, internal
├── test/                       # mirrors lib/src
├── example/
└── pubspec.yaml
```

## Rules

- The Dart side MUST follow [../flutter-package/directory-structure.md](../flutter-package/directory-structure.md): one barrel file, `src/` layout, `internal` never exported.
- Generated Dart code MUST live under `internal`. A public type MUST NOT expose a generated type in its signatures.
- Pigeon message classes are internal models. Public `config` is mapped to them on the way to native code, and they are mapped to public `model` on the way back. See "Config and model" in [../flutter-package/directory-structure.md](../flutter-package/directory-structure.md).
- Calls between Dart and native code MUST be type safe, see [../SKILL.md](../SKILL.md).
- Native code is implementation. Keep it behind the generated interface and do not expose it to consumers.
- Organize the Android side as in [../../../kotlin/kotlin-library/practices/directory-structure.md](../../../kotlin/kotlin-library/practices/directory-structure.md), and the iOS side as in [../../../swift/swift-package/practices/directory-structure.md](../../../swift/swift-package/practices/directory-structure.md).
- The iOS side uses the Swift Package Manager layout: `ios/<plugin>/Package.swift` and `ios/<plugin>/Sources/<plugin>/`.

## Platform-specific config

A plugin parameter is either understood by more than one platform or exists on one platform only. Where it lives depends on which.

| Parameter | Where it goes |
|-----------|---------------|
| Exists on more than one platform | A plain variable (named parameter) of the API method. MUST NOT be repeated in a platform config. |
| Exists on one platform only | That platform's config: `androidConfig` for Android, `darwinConfig` for iOS and macOS. |

- There is no shared config type. A parameter that more than one platform understands is a plain variable, even if each platform maps it to a different native API.
- A platform config MUST hold only parameters that no other platform has. If a parameter later appears on a second platform, move it out to a plain variable and treat it as a breaking change.
- `androidConfig` and `darwinConfig` are optional named parameters of the API method. Each is its own public `config` type in `lib/src/config/`, such as `AndroidConfig` and `DarwinConfig`.
- Each platform config MUST follow the `config` rules in [../flutter-package/directory-structure.md](../flutter-package/directory-structure.md): immutable, named parameters with defaults, validated early.
- A platform config MUST be ignored on the other platforms. Passing `androidConfig` on iOS MUST NOT throw or change behavior.
- A plain variable MUST NOT be named after a platform, for example `androidTimeout`. Put it in the platform config instead.
- Map the plain variables and the active platform config to one internal config at the boundary, then to the Pigeon message class. The native side MUST NOT receive the other platform's config.
- A platform config SHOULD be added only when a parameter needs it. Do not create an empty `androidConfig` or `darwinConfig`.

```mermaid
flowchart LR
    V[Plain variables] --> M[Internal config]
    A[androidConfig] -->|Android only| M
    D[darwinConfig] -->|iOS and macOS only| M
    M --> P[Pigeon message] --> N[Native code]
```

## TODO

- Federated layout (platform interface and per-platform packages).
- Whether to keep a CocoaPods podspec next to `Package.swift`. Check the official guide before writing steps.

## Reference

- [Swift Package Manager for plugin authors](https://docs.flutter.dev/packages-and-plugins/swift-package-manager/for-plugin-authors)
- [Developing packages and plugins](https://docs.flutter.dev/packages-and-plugins/developing-packages)
- [Pigeon](https://pub.dev/packages/pigeon)
