# iOS / Swift

Platform reference for cryptography on iOS. The rules live in the practice files; this file only says which libraries and platform features to use.

- Practice: [HPKE](../practices/hpke.md)
- Practice: [AES](../practices/aes.md)
- Practice: [Ed25519](../practices/ed25519.md)
- Practice: [RSA](../practices/rsa.md)

## Libraries and APIs

Prefer a vetted implementation. Do not build a scheme from raw primitives.

| Need | Use | Notes |
|------|-----|-------|
| AES-GCM | [CryptoKit `AES.GCM`](https://developer.apple.com/documentation/cryptokit/aes/gcm) with `SymmetricKey(size: .bits256)` | `seal(_:using:nonce:authenticating:)` and `open(_:using:authenticating:)` |
| HPKE | [CryptoKit `HPKE`](https://developer.apple.com/documentation/cryptokit/hpke) | Available from iOS 17. For an earlier target, TODO: confirm [swift-crypto](https://github.com/apple/swift-crypto) HPKE availability and parity before recommending it |
| Store a symmetric key | Keychain generic password item | See [Storing CryptoKit keys in the Keychain](https://developer.apple.com/documentation/cryptokit/storing-cryptokit-keys-in-the-keychain) |
| Non-exportable key | [Secure Enclave](https://developer.apple.com/documentation/cryptokit/secureenclave) | P-256 keys only, created inside the enclave. It cannot hold an AES key, an Ed25519 key or an RSA key: use it as a wrapping key |
| RSA (OAEP, PSS) | Security framework [`SecKey`](https://developer.apple.com/documentation/security/seckey): `SecKeyCreateRandomKey`, `SecKeyCreateEncryptedData`, `SecKeyCreateSignature`, `SecKeyIsAlgorithmSupported` | CryptoKit has no RSA. Algorithms: `kSecKeyAlgorithmRSAEncryptionOAEPSHA256`, `kSecKeyAlgorithmRSASignatureMessagePSSSHA256`. See [RSA notes](#rsa-notes) |
| Ed25519 signatures | [CryptoKit `Curve25519.Signing`](https://developer.apple.com/documentation/cryptokit/curve25519) (`PrivateKey`, `PublicKey`) | Sign with `PrivateKey.signature(for:)`, verify with `PublicKey.isValidSignature(_:for:)`. TODO: confirm the minimum iOS version on the reference page |
| Wrap an AES key or an Ed25519 seed | Security framework `SecKeyCreateEncryptedData` with a Secure Enclave P-256 key | See [Wrap a key with the Secure Enclave](#wrap-a-key-with-the-secure-enclave) |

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

## Ed25519 notes

Maps the sender rules in [the sign flow](../practices/ed25519.md#sign-flow-sender) to iOS. This file covers the sender (signer) only; the recipient is on the server.

| Rule | iOS |
|------|-----|
| Generate the seed | `Curve25519.Signing.PrivateKey()` uses a secure random source. `rawRepresentation` is the 32-byte seed |
| Public key comes from the private key | Read `privateKey.publicKey`. Never build a key pair from two separate inputs |
| Deterministic signing | `signature(for:)` takes only the message. Do not look for a nonce parameter |
| Sign the exact bytes | Build the signed message as `Data` (length-prefixed fields) and sign that value, not a re-encoded one |
| Own-signature check | `privateKey.publicKey.isValidSignature(sig, for: data)` right after signing |
| Validate a recipient or registered public key | Check the length (32 bytes), then `Curve25519.Signing.PublicKey(rawRepresentation:)`, which throws on invalid input |
| Signature length | A valid signature is 64 bytes. Check it before calling `isValidSignature` |
| Verification profile | TODO: confirm whether CryptoKit rejects a scalar half not smaller than the group order and small-order points. Until confirmed, check the length and the scalar range yourself before `isValidSignature` |
| Uniform error | Catch every error from key creation and verification and return one error |

## RSA notes

Maps the sender rules in [the RSA practice](../practices/rsa.md) to iOS: encrypt to the server public key, and sign with a key held on the device. The recipient (decrypt and verify) is on the server.

### Where the RSA key lives

The Secure Enclave holds only P-256 keys, and cannot import a key. An RSA key can never be created or kept inside it: asking for a Secure Enclave RSA key fails at creation. Choose one of these:

| Option | How | Assurance |
|--------|-----|-----------|
| Wrapped by a Secure Enclave key (preferred) | Create the RSA key pair in software, export the private key, wrap it with a Secure Enclave P-256 key, and store only the wrapped bytes in the Keychain | Higher: the private key is encrypted at rest by a hardware key, and the user gate applies when it is unwrapped |
| Permanent `SecKey` in the Keychain | `SecKeyCreateRandomKey` with `kSecAttrIsPermanent` and `kSecAttrAccessibleWhenUnlockedThisDeviceOnly`, no sync | Lower: protected at rest by the Keychain, but a software key |
| Do not use RSA | If the contract does not require RSA and you want a hardware-bound key, use a Secure Enclave P-256 key directly for signing or key agreement | Highest: the key never leaves the hardware. Needs a contract that accepts P-256 instead of RSA |

### Store the RSA key with the Secure Enclave (wrapped option)

| Step | iOS |
|------|-----|
| 1. Create the key pair | `SecKeyCreateRandomKey` with `kSecAttrKeyType` RSA and `kSecAttrKeySizeInBits` 3072. If it fails or `SecKeyIsAlgorithmSupported` is false, try 2048, then record the size you got ([key size order](../practices/rsa.md#key-size-and-fallback)) |
| 2. Export the private key | `SecKeyCopyExternalRepresentation` returns the PKCS#1 DER bytes. Send the public key to the server as the registered key |
| 3. Wrap it | Follow [Wrap a key with the Secure Enclave](#wrap-a-key-with-the-secure-enclave). An RSA private key is about 2 KB at 3072 bits; the hybrid wrap accepts that size |
| 4. Store | Only the wrapped bytes, as a Keychain item (`ThisDeviceOnly`, no sync) |
| 5. Use | Unwrap inside the Secure Enclave (this applies the user gate), rebuild the key with `SecKeyCreateWithData`, decrypt or sign, then release it |
| 6. Clean up | Overwrite the exported `Data` where you can, and keep the key in the narrowest scope |

### Operations

| Rule | iOS |
|------|-----|
| Wrap a symmetric key | `SecKeyCreateEncryptedData` with the recipient public key and `kSecKeyAlgorithmRSAEncryptionOAEPSHA256`. Wrap a 32-byte AES key only |
| Sign | `SecKeyCreateSignature` with `kSecKeyAlgorithmRSASignatureMessagePSSSHA256` |
| Contract parameters | TODO: confirm the MGF1 hash and the PSS salt length these constants use on the [`SecKeyAlgorithm`](https://developer.apple.com/documentation/security/seckeyalgorithm) reference, and record them in the contract. The server MUST use the same values |
| Validate the recipient public key | Decode with `SecKeyCreateWithData` (`kSecAttrKeyClassPublic`), check the size with `SecKeyCopyAttributes`, and check the exponent. The range is 2048 to 4096 bits |
| Check support first | `SecKeyIsAlgorithmSupported` for the algorithm and the operation before using it |
| Uniform error | Catch every `CFError` and return one error |

## Mapping practice rules to iOS

| Rule | iOS feature |
|------|-------------|
| Non-exportable wrapping key | Secure Enclave P-256 key; wrap the AES data key with it and store only the wrapped bytes. See [Wrap a key with the Secure Enclave](#wrap-a-key-with-the-secure-enclave) |
| One key per purpose | One Keychain item per purpose (distinct account or tag) |
| Key stays on this device, unlocked only | `kSecAttrAccessibleWhenUnlockedThisDeviceOnly`, no `kSecAttrSynchronizable` |
| Gate use on the user | `SecAccessControl` with `.userPresence` or `.biometryCurrentSet` |
| Wrap the Ed25519 seed (Ed25519) | Encrypt the seed with a Secure Enclave P-256 key and store only the wrapped bytes as a Keychain item. Unwrap only to sign, then release the seed |
| One key per purpose (Ed25519) | One wrapped seed and one Keychain item per purpose and key ID |
| Wrap a software RSA key (RSA) | Wrap the exported private key with the Secure Enclave key and store only the wrapped bytes. See [RSA notes](#rsa-notes) |
| Separate encryption and signing keys (RSA) | Two RSA key pairs, each with its own wrapped item and key ID |

## Wrap a key with the Secure Enclave

Use this for any exportable key the Secure Enclave cannot hold (an AES data key, an Ed25519 seed or an RSA private key). Do not use it when the job is signing or key agreement with a P-256 key: use the Secure Enclave key directly, so no plain key ever exists.

| Step | iOS |
|------|-----|
| Create the wrapping key | A P-256 key created inside the Secure Enclave, with the access control from the table above. It cannot be imported |
| Keep the wrapping key | Either a Keychain item for the key (Security framework), or the opaque `dataRepresentation` of a CryptoKit `SecureEnclave.P256` key stored as a Keychain item. The blob only works on the same device |
| Wrap | `SecKeyCreateEncryptedData` with the wrapping key's public key and an ECIES algorithm. Wrapping needs no Secure Enclave and no user authentication |
| Store | Keep only the wrapped bytes in the Keychain (`ThisDeviceOnly`, no sync) |
| Unwrap | `SecKeyCreateDecryptedData` with the same algorithm. This runs inside the Secure Enclave and applies the access control, so it can require the user |
| After unwrapping | The key is plain data in app memory. Use it, then drop it: the Secure Enclave protects the key at rest, not while it is in use |

- MUST use the same ECIES algorithm for wrap and unwrap, and record it in the contract. TODO: confirm the algorithm constant (for example `eciesEncryptionCofactorVariableIVX963SHA256AESGCM`) in the [`SecKeyAlgorithm`](https://developer.apple.com/documentation/security/seckeyalgorithm) reference. Apple documents the Secure Enclave key but not this wrap pattern.
- MUST NOT write your own wrap from raw ECDH and a hand-built key derivation unless the contract requires it.
- If the Secure Enclave key is lost or invalidated, the wrapped key is unrecoverable. See the key-loss rule in the [AES practice](../practices/aes.md#key-handling).

## Gotchas

- The Secure Enclave is not available in the Simulator and on some devices. Handle creation failure.
- A Keychain item can outlive an app reinstall. Do not assume a reinstall removes the key, and do not rely on it for key loss.
- With `.biometryCurrentSet`, a change in enrolled biometrics invalidates the key. Handle the error, delete the item and re-provision.
- CryptoKit does not count operations per key. The app counts messages and rotates before the limit in the practice.
- `SealedBox.combined` is `nil` for a non-12-byte nonce. Keep the default nonce size.
- TODO: confirm in Apple's Keychain documentation how `ThisDeviceOnly` items behave in device backups.
- Ed25519: the Secure Enclave cannot create or hold Ed25519 keys. Do not try to generate one there; wrap a software seed instead.
- Ed25519: a wrapped seed is bound to its Secure Enclave key. If that key is lost or invalidated, the seed is unrecoverable: re-register a new public key with the recipient.
- Ed25519: `PrivateKey` and its `rawRepresentation` cannot be zeroed reliably. Create the key only when signing and drop it at once.
- RSA: the Secure Enclave cannot create or hold an RSA key. Do not request one with the Secure Enclave token.
- RSA: a wrapped RSA key is bound to its Secure Enclave key. If that key is lost or invalidated, re-provision a new RSA key and re-enroll the public key.
- RSA: an exported private key and the rebuilt `SecKey` are plain data in app memory. Use them, then release them at once.
- RSA: key generation can take seconds. Run it off the main thread, once, before the first use.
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
- [CryptoKit: Curve25519](https://developer.apple.com/documentation/cryptokit/curve25519)
- [RFC 8032: EdDSA](https://www.rfc-editor.org/rfc/rfc8032.html)
- [`SecKey`](https://developer.apple.com/documentation/security/seckey)
- [RFC 8017: PKCS #1 v2.2](https://www.rfc-editor.org/rfc/rfc8017.html)
