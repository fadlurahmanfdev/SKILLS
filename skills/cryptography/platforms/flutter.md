# Flutter / Dart

Platform reference for cryptography in Flutter apps. The rules live in the practice files.

- Practice: [HPKE](../practices/hpke.md)

## Approach

Do not implement cryptography in Dart. Call the native implementations through a typed bridge:

- Generate the bridge with [Pigeon](https://docs.flutter.dev/interop/pigeon). Raw [platform channels](https://docs.flutter.dev/platform-integration/platform-channels) are the fallback.
- Keep the bridge small: pass bytes and identifiers (such as a key alias) across it. Never pass private keys.

## Native sides

- MUST read and follow [kotlin.md](kotlin.md) when implementing the Android side (`android/`).
- MUST read and follow [swift.md](swift.md) when implementing the iOS side (`ios/`).

## Gotchas

- Both native sides must implement the same ciphersuite and payload format, or data will not decrypt across platforms.
- Do not log keys, plaintext or ciphertext on the Dart side either.

## References

- [Pigeon](https://docs.flutter.dev/interop/pigeon)
- [Platform channels](https://docs.flutter.dev/platform-integration/platform-channels)
