# Flutter / Dart

Platform reference for cryptography in a Flutter app. The rules live in the practice files; this file only says which approach and features to use.

- Practice: [HPKE](../practices/hpke.md)
- Practice: [AES](../practices/aes.md)
- Practice: [Ed25519](../practices/ed25519.md)
- Practice: [RSA](../practices/rsa.md)
- Practice: [ECDSA P-256](../practices/ecdsa-p256.md)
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
| Ed25519 in Dart | [`cryptography`](https://pub.dev/packages/cryptography) (`Ed25519()`) | Creates key pairs, signs and verifies. TODO: verify the version, minimum SDK, and whether verification rejects a scalar half not smaller than the group order and small-order points |
| Ed25519 through native code | [`flutter_eddsa`](https://pub.dev/packages/flutter_eddsa) (FFI) | Keeps secrets in native memory. TODO: verify the maintainer, version and platform support before recommending it |
| RSA through native code (preferred) | A plugin that calls the Android Keystore and the iOS Security framework | Only an alias and message bytes cross the channel. See [Android RSA notes](kotlin.md#rsa-client-notes) and [iOS RSA notes](swift.md#rsa-notes) |
| RSA in Dart (software key only) | [`pointycastle`](https://pub.dev/packages/pointycastle) | Has RSA OAEP and PSS. TODO: verify the class names and the version, and that the OAEP hash, the MGF1 hash and the PSS salt length can be set explicitly. Do not use a package that cannot |
| RSA OAEP wrapper | [`rsa_oaep_dart`](https://pub.dev/packages/rsa_oaep_dart) | OAEP only, SHA-256. TODO: verify the maintainer and that MGF1 is configurable before recommending it |
| ECDSA P-256 through native code (preferred) | A plugin that calls the Android Keystore and the iOS Secure Enclave | The key is non-exportable and never enters Dart. Only an alias and message bytes cross the channel. See [Android ECDSA notes](kotlin.md#ecdsa-p-256-client-notes) and [iOS ECDSA notes](swift.md#ecdsa-p-256-notes) |
| ECDSA P-256 in Dart (software key only) | [`cryptography`](https://pub.dev/packages/cryptography) (`Ecdsa.p256(Sha256())`) | Creates key pairs, signs and verifies. TODO: verify the current maintainer and version (some forks state they are unmaintained), the minimum SDK, the signature and public key encodings it returns, and the web behaviour |
| ECDSA P-256 in Dart (alternative) | [`pointycastle`](https://pub.dev/packages/pointycastle) | Works on every Dart target. TODO: verify the class names, that the hash can be fixed to SHA-256, how a nonce is chosen, and that it validates public keys. Do not use it if it cannot |
| Ed25519 packages to avoid | `ed25519_edwards` | Its pub.dev listing shows an unverified uploader. Do not recommend it until the publisher is verified |

## Mapping practice rules to Flutter

| Rule | Flutter |
|------|---------|
| Keys, nonce and plaintext are bytes | Use `Uint8List` end to end. Avoid `String` for secrets |
| Wipe plaintext | Overwrite the `Uint8List` (`fillRange`) after use. Dart cannot guarantee that copies are gone |
| Payload crosses the plugin boundary | Send and receive bytes only, through a typed channel API |
| One uniform error | Map every native and Dart failure to one error type before it reaches the UI |
| Store-generated nonce (AES) | Return the nonce from the native call. Do not pass one in |
| No keys over the channel | Pass a key alias, not key bytes, when the key is non-exportable |

## Ed25519 notes

Maps the sender rules in [the sign flow](../practices/ed25519.md#sign-flow-sender) to Flutter. This file covers the sender (signer) only; the recipient is on the server. The key is software, wrapped by a native non-exportable key: read the Ed25519 notes in [Android / Kotlin](kotlin.md#ed25519-client-notes) and [iOS / Swift](swift.md#ed25519-notes).

| Rule | Flutter |
|------|---------|
| Wrapped seed lives in the native layer | The plugin wraps, stores and unwraps the seed. Dart never persists a raw seed |
| Prefer signing natively | When the key is held natively, pass the message bytes to the plugin and receive only the signature bytes. The seed does not enter Dart |
| Pure Dart signing | Use it only when the native layer cannot sign. Take the seed from the plugin for one call, sign, then overwrite the `Uint8List` |
| Public key comes from the private key | Use the key pair object the package returns. Never build a key pair from two separate inputs |
| Sign the exact bytes | Build the signed message as a `Uint8List` (length-prefixed fields) and sign that value |
| Signature and key length | Check 64 and 32 bytes before verifying, in Dart as well as native |
| Verification profile | Apply the same extra checks as the platform files until the package's behaviour is confirmed (see the libraries table) |
| Uniform error | Map every native and Dart failure to one error type before it reaches the UI |

## RSA notes

Maps the sender rules in [the RSA practice](../practices/rsa.md) to Flutter. This file covers the sender only; the recipient is on the server. The key lives in the native layer: read [Android RSA notes](kotlin.md#rsa-client-notes) (Keystore key and software key) and [iOS RSA notes](swift.md#rsa-notes) (wrapped by a Secure Enclave key).

| Rule | Flutter |
|------|---------|
| Private key stays native | Create, store, unwrap, sign and decrypt in the plugin. Dart sends the message bytes and a key alias, and receives only the result |
| Return the key facts | The native layer returns the public key, the key size and the protection level (hardware or software) to Dart, and Dart sends them at enrollment |
| Size fallback | The fallback order runs in the native layer, as in the practice. Dart never picks a smaller size on its own |
| Pure Dart | Only for a software key, and only when a native path does not exist. Take the unwrapped key from the plugin for one call, then overwrite the `Uint8List` |
| Contract parameters | Set the OAEP hash, MGF1 hash and PSS salt length explicitly to the contract values on both native sides and in Dart. Never rely on a package default |
| Validate the recipient public key | Check the size range (2048 to 4096) and exponent before wrapping, in Dart as well as native |
| Uniform error | Map every native and Dart failure to one error type before it reaches the UI |

## ECDSA P-256 notes

Maps the sender rules in [the ECDSA P-256 practice](../practices/ecdsa-p256.md) to Flutter. This file covers the sender (signer) only; the recipient is on the server. The key is non-exportable and lives in the native layer: read [Android ECDSA notes](kotlin.md#ecdsa-p-256-client-notes) (Keystore key) and [iOS ECDSA notes](swift.md#ecdsa-p-256-notes) (Secure Enclave key).

| Rule | Flutter |
|------|---------|
| Private key stays native | Create, store and sign in the plugin. Dart sends the message bytes and a key alias, and receives only the signature bytes |
| Return the key facts | The native layer returns the public key (contract encoding), the key ID and the protection level (hardware or software, and attestation when the policy needs it). Dart sends them at enrollment |
| One signature encoding | Android and iOS return different encodings by default. The plugin converts to the contract encoding in each native layer, with the tested converter, so Dart always receives the same bytes. Dart never re-encodes |
| Same signed message on both platforms | Build the signed message once, as a `Uint8List` (length-prefixed fields), and pass it to the native signer. Do not let each platform assemble it |
| Pure Dart | Only for a software key, and only when no native path exists. Take the wrapped key from the plugin for one call, sign, then overwrite the `Uint8List` |
| Signature and key checks | Check the signature length (64 bytes for raw) and the public key encoding before verifying, in Dart as well as native |
| No nonce | Never pass a nonce or random value into the signing call, native or Dart |
| Uniform error | Map every native and Dart failure to one error type before it reaches the UI |

## Gotchas

- Dart strings are immutable and garbage collected. Do not hold keys or plaintext in a `String`.
- Debug logging and crash reporters can capture arguments. Do not log keys, plaintext or ciphertext.
- Android and iOS differ in backup and key-invalidation behaviour. Read the gotchas in both platform files.
- Ed25519: a seed that was ever passed to Dart cannot be reliably erased. Keep that to the cases where native signing is not possible.
- Ed25519: a lost wrapping key makes the seed unrecoverable on both platforms. Re-register a new public key with the recipient.
- RSA: key generation can block. Run it off the main isolate, once, before the first use.
- RSA: Android and iOS may report different OAEP and PSS parameters by default (for example the MGF1 hash). Test a payload from each platform against the server before release.
- RSA: a lost wrapping key makes the private key unrecoverable on both platforms. Re-provision a new key and re-enroll the public key.
- ECDSA P-256: a signature from Android and one from iOS can differ in encoding until the plugin normalizes them. Test a payload from each platform against the server before release.
- ECDSA P-256: a lost Keystore or Secure Enclave key is unrecoverable and is not restored on a new device. Register a new public key: see the key-loss rule in [the practice](../practices/ecdsa-p256.md#key-handling).
- ECDSA P-256: Dart cannot tell whether a key is in hardware. Trust only the protection level the native layer reports, and attestation for proof.
- ECDSA P-256: the web target has no Keystore or Secure Enclave. Treat any key there as software, and report that level.
- Ed25519: the web target runs a different code path from mobile. TODO: confirm the `cryptography` package behaviour on web before using it there.

## References

- [Platform channels](https://docs.flutter.dev/platform-integration/platform-channels)
- [Writing a plugin](https://docs.flutter.dev/packages-and-plugins/developing-packages#plugin)
- [`cryptography` package](https://pub.dev/packages/cryptography)
- [RFC 8032: EdDSA](https://www.rfc-editor.org/rfc/rfc8032.html)
- [RFC 8017: PKCS #1 v2.2](https://www.rfc-editor.org/rfc/rfc8017.html)
- [`pointycastle` package](https://pub.dev/packages/pointycastle)
- [FIPS 186-5: Digital Signature Standard](https://csrc.nist.gov/pubs/fips/186-5/final)
