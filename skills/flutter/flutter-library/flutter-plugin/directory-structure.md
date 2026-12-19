# Flutter plugin directory structure

Layout for a Flutter plugin with native Android and iOS code, in a single (non-federated) package. Only the Dart side is public to consumers. The native code is implementation.

## Layout

```text
<plugin>/
├── lib/
│   ├── <plugin>.dart           # barrel: the only file consumers import
│   └── src/
│       ├── api/  model/  exception/  config/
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

## TODO

- Federated layout (platform interface and per-platform packages).
- Whether to keep a CocoaPods podspec next to `Package.swift`. Check the official guide before writing steps.

## Reference

- [Swift Package Manager for plugin authors](https://docs.flutter.dev/packages-and-plugins/swift-package-manager/for-plugin-authors)
- [Developing packages and plugins](https://docs.flutter.dev/packages-and-plugins/developing-packages)
- [Pigeon](https://pub.dev/packages/pigeon)
