# Flutter / Dart

Platform reference for cryptography in a Flutter app. The rules live in the practice files; this file only says which approach and features to use.

- Practice: [HPKE](../practices/hpke.md)
- Practice: [AES](../practices/aes.md)
- Also read [Android / Kotlin](kotlin.md) and [iOS / Swift](swift.md): keys and key storage live in the native layer.

## Approach

- Prefer a plugin that calls the native key store (Android Keystore, iOS Keychain and Secure Enclave) so keys stay non-exportable and never enter Dart.
- A pure Dart implementation is acceptable only for exportable keys, and the key MUST still be kept in a secure store.

## Libraries and APIs

| Need | Use | Notes |
|------|-----|-------|
| AES-GCM in Dart (exportable key) | TODO: pick a vetted package (for example `cryptography`) | TODO: verify the package, version and minimum SDK on pub.dev before recommending it |
| Key storage | TODO: a secure-storage plugin (for example `flutter_secure_storage`) | TODO: verify on pub.dev. It stores a key, it does not make it non-exportable |
| Non-exportable keys | The native key store through the plugin | See the Android and iOS files |

## Mapping practice rules to Flutter

| Rule | Flutter |
|------|---------|
| Keys, nonce and plaintext are bytes | Use `Uint8List` end to end. Avoid `String` for secrets |
| Wipe plaintext | Overwrite the `Uint8List` (`fillRange`) after use. Dart cannot guarantee that copies are gone |
| Payload crosses the plugin boundary | Send and receive bytes only, through a typed channel API |
| One uniform error | Map every native and Dart failure to one error type before it reaches the UI |
| Store-generated nonce (AES) | Return the nonce from the native call. Do not pass one in |
| No keys over the channel | Pass a key alias, not key bytes, when the key is non-exportable |

## Gotchas

- Dart strings are immutable and garbage collected. Do not hold keys or plaintext in a `String`.
- Debug logging and crash reporters can capture arguments. Do not log keys, plaintext or ciphertext.
- Android and iOS differ in backup and key-invalidation behaviour. Read the gotchas in both platform files.

## References

- [Platform channels](https://docs.flutter.dev/platform-integration/platform-channels)
- [Writing a plugin](https://docs.flutter.dev/packages-and-plugins/developing-packages#plugin)
