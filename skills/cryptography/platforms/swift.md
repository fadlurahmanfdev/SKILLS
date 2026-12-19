# iOS / Swift

Platform reference for cryptography on iOS. The rules live in the practice files; this file only says which libraries and platform features to use.

- Practice: [HPKE](../practices/hpke.md)
- Practice: [AES](../practices/aes.md)

## Libraries and APIs

Prefer a vetted implementation. Do not build a scheme from raw primitives.

| Need | Use | Notes |
|------|-----|-------|
| AES-GCM | [CryptoKit `AES.GCM`](https://developer.apple.com/documentation/cryptokit/aes/gcm) with `SymmetricKey(size: .bits256)` | `seal(_:using:nonce:authenticating:)` and `open(_:using:authenticating:)` |
| HPKE | [CryptoKit `HPKE`](https://developer.apple.com/documentation/cryptokit/hpke) | Available from iOS 17. For an earlier target, TODO: confirm [swift-crypto](https://github.com/apple/swift-crypto) HPKE availability and parity before recommending it |
| Store a symmetric key | Keychain generic password item | See [Storing CryptoKit keys in the Keychain](https://developer.apple.com/documentation/cryptokit/storing-cryptokit-keys-in-the-keychain) |
| Non-exportable key | [Secure Enclave](https://developer.apple.com/documentation/cryptokit/secureenclave) | P-256 keys only, created inside the enclave. It cannot hold an AES key: use it as a wrapping key |

## AES notes

Maps the rules in [the AES encrypt flow](../practices/aes.md#encrypt-flow-sender) and [decrypt flow](../practices/aes.md#decrypt-flow-recipient) to iOS.

| Rule | iOS |
|------|-----|
| Library-generated nonce | Omit `nonce:` in `seal`. CryptoKit creates a random 12-byte nonce; read it from the returned `SealedBox` |
| Payload layout | `SealedBox.combined` is `nonce ‖ ciphertext ‖ tag` (12-byte nonce only). Prepend the version byte yourself |
| Open from the payload | `AES.GCM.SealedBox(combined:)` then `open`. A short or malformed payload throws |
| Bind `aad` | Pass the same bytes in `authenticating:` on both sides |
| Uniform error | Catch every error from `SealedBox(combined:)` and `open` and return one error |
| Wipe plaintext | `Data` and `SymmetricKey` cannot be zeroed reliably. Keep secrets in the narrowest scope and release them early |

## HPKE notes

Maps the sender rules in [the request flow](../practices/hpke.md#request-flow-sender) to iOS.

| Rule | iOS |
|------|-----|
| Suite from the contract | CryptoKit's predefined X25519 suite uses ChaCha20-Poly1305. The contract suite needs a custom `HPKE.Ciphersuite(kem:kdf:aead:)`, see the snippet |
| Validate the recipient public key | Check the length (32 bytes), then `Curve25519.KeyAgreement.PublicKey(rawRepresentation:)`, which throws on invalid input |
| Fresh ephemeral key per message | Create a new `HPKE.Sender` for every message. Do not reuse a sender or `encapsulatedKey` |
| Payload layout | `sender.encapsulatedKey ‖ sender.seal(...)` (ciphertext and tag together). Check the length before building a `Recipient` |
| Same `info` as the recipient | Constant `Data` per flow, built with `Data(label.utf8)` |
| Bind `aad` | Pass it in `authenticating:` of `seal` and `open` |

## Mapping practice rules to iOS

| Rule | iOS feature |
|------|-------------|
| Non-exportable wrapping key | Secure Enclave P-256 key; wrap the AES data key with it and store only the wrapped bytes |
| One key per purpose | One Keychain item per purpose (distinct account or tag) |
| Key stays on this device, unlocked only | `kSecAttrAccessibleWhenUnlockedThisDeviceOnly`, no `kSecAttrSynchronizable` |
| Gate use on the user | `SecAccessControl` with `.userPresence` or `.biometryCurrentSet` |

## Gotchas

- The Secure Enclave is not available in the Simulator and on some devices. Handle creation failure.
- A Keychain item can outlive an app reinstall. Do not assume a reinstall removes the key, and do not rely on it for key loss.
- With `.biometryCurrentSet`, a change in enrolled biometrics invalidates the key. Handle the error, delete the item and re-provision.
- CryptoKit does not count operations per key. The app counts messages and rotates before the limit in the practice.
- `SealedBox.combined` is `nil` for a non-12-byte nonce. Keep the default nonce size.
- TODO: confirm in Apple's Keychain documentation how `ThisDeviceOnly` items behave in device backups.
- Do not log keys, plaintext or ciphertext.

## Snippet

Custom suite that matches the contract (X25519, HKDF-SHA256, AES-256-GCM). Verified against the swift-crypto source; TODO: confirm on the CryptoKit reference page.

```swift
let suite = HPKE.Ciphersuite(kem: .Curve25519_HKDF_SHA256, kdf: .HKDF_SHA256, aead: .AES_GCM_256)
```

## References

- [CryptoKit](https://developer.apple.com/documentation/cryptokit)
- [Storing CryptoKit keys in the Keychain](https://developer.apple.com/documentation/cryptokit/storing-cryptokit-keys-in-the-keychain)
- [Protecting keys with the Secure Enclave](https://developer.apple.com/documentation/security/protecting-keys-with-the-secure-enclave)
- [RFC 9180: HPKE](https://www.rfc-editor.org/rfc/rfc9180)
- [NIST SP 800-38D: GCM](https://csrc.nist.gov/pubs/sp/800/38/d/final)
