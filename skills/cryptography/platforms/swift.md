# iOS / Swift

Platform reference for cryptography on iOS. The rules live in the practice files; this file only says which libraries and platform features to use.

- Practice: [HPKE](../practices/hpke.md)

## Libraries and APIs

| Need | Use | Notes |
|------|-----|-------|
| HPKE | [CryptoKit `HPKE`](https://developer.apple.com/documentation/cryptokit/hpke) | `HPKE.Sender` and `HPKE.Recipient`, with ciphersuite selection via `HPKE.Ciphersuite`. TODO: confirm the minimum iOS version on the Apple page (third-party sources say iOS 17). |
| Key storage | Keychain and Secure Enclave | TODO: add official links and which key types the Secure Enclave supports. |

Prefer CryptoKit. Do not build a scheme from raw primitives.

## Mapping practice rules to iOS

TODO: map each rule in the practice files to an iOS feature (non-exportable keys, hardware-backed storage, user-presence gating).

## Gotchas

TODO: keychain behaviour on reinstall and backup, Secure Enclave key type limits.

## References

- [CryptoKit HPKE](https://developer.apple.com/documentation/cryptokit/hpke)
- [RFC 9180: HPKE](https://www.rfc-editor.org/rfc/rfc9180)
