# iOS / Swift

Platform reference for cryptography on iOS. The rules live in the practice files; this file only says which libraries and platform features to use.

- Practice: [HPKE](../practices/hpke.md)
- Practice: [AES](../practices/aes.md)
- Practice: [Ed25519](../practices/ed25519.md)
- Practice: [RSA](../practices/rsa.md)
- Practice: [ECDSA P-256](../practices/ecdsa-p256.md)
- Practice: [ECDH and HKDF](../practices/ecdh-hkdf.md)
- App decisions: the app owns them. They are in the Best practice part of each scheme file. The notes below link to the scheme file they depend on.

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
| ECDSA P-256 with a Secure Enclave key (preferred) | CryptoKit [`SecureEnclave.P256.Signing.PrivateKey`](https://developer.apple.com/documentation/cryptokit/secureenclave/p256/signing/privatekey) | Non-exportable, created inside the enclave with a `SecAccessControl`. Available from iOS 13. See [ECDSA notes](#ecdsa-p-256-notes) |
| ECDSA P-256 with a software key | CryptoKit [`P256.Signing`](https://developer.apple.com/documentation/cryptokit/p256/signing) (`PrivateKey`, `PublicKey`, `ECDSASignature`) | Available from iOS 13. The private key is exportable, so wrap it. Use only when the enclave is not available |
| Wrap an AES key or an Ed25519 seed | Security framework `SecKeyCreateEncryptedData` with a Secure Enclave P-256 key | See [Wrap a key with the Secure Enclave](#wrap-a-key-with-the-secure-enclave) |
| X25519 agreement | CryptoKit [`Curve25519.KeyAgreement`](https://developer.apple.com/documentation/cryptokit/curve25519/keyagreement) (`PrivateKey`, `PublicKey`), `sharedSecretFromKeyAgreement(with:)` | Software key only. The Secure Enclave cannot hold it. TODO: confirm the minimum iOS version on the reference page |
| P-256 agreement, software key | CryptoKit [`P256.KeyAgreement`](https://developer.apple.com/documentation/cryptokit/p256/keyagreement) | Use for the ephemeral sender key |
| P-256 agreement, Secure Enclave key | CryptoKit [`SecureEnclave.P256.KeyAgreement.PrivateKey`](https://developer.apple.com/documentation/cryptokit/secureenclave/p256/keyagreement/privatekey) | Non-exportable. For a device that is itself the recipient. See [ECDH and HKDF notes](#ecdh-and-hkdf-notes) |
| HKDF-SHA256 | CryptoKit [`SharedSecret`](https://developer.apple.com/documentation/cryptokit/sharedsecret): `hkdfDerivedSymmetricKey(using:salt:sharedInfo:outputByteCount:)` | The shared secret goes straight into the derivation and never becomes `Data`. Do not use `x963DerivedSymmetricKey` unless the app's decisions names that KDF |

## AES notes

Maps the rules in [the AES practice](../practices/aes.md#encrypt) to iOS. The version byte, key ID, label and `aad` contents are the app's [decisions](../practices/aes.md#best-practice-the-app-follows-to-use-the-flow), not part of the library.

| Rule | iOS |
|------|-----|
| Library-generated nonce | Omit `nonce:` in `seal`. CryptoKit creates a random 12-byte nonce; read it from the returned `SealedBox` |
| Sealed output | `SealedBox.combined` is `nonce ‖ ciphertext ‖ tag` (12-byte nonce only). Return it as it is. A version byte or key ID in front is part of the app's payload layout |
| Open from the payload | `AES.GCM.SealedBox(combined:)` then `open`. A short or malformed payload throws |
| Bind `aad` | Pass the same bytes in `authenticating:` on both sides |
| Uniform error | Catch every error from `SealedBox(combined:)` and `open` and return one error |
| Wipe plaintext | `Data` and `SymmetricKey` cannot be zeroed reliably. Keep secrets in the narrowest scope and release them early |

## HPKE notes

Maps the rules in [the HPKE practice](../practices/hpke.md#seal-and-open) to iOS. The `info` and `aad` contents are the app's [decisions](../practices/hpke.md#best-practice-the-app-follows-to-use-the-flow).

| Rule | iOS |
|------|-----|
| Suite from the app's decisions | CryptoKit's predefined X25519 suite uses ChaCha20-Poly1305. The agreed suite needs a custom `HPKE.Ciphersuite(kem:kdf:aead:)`, see the snippet |
| Validate the recipient public key | Check the length (32 bytes), then `Curve25519.KeyAgreement.PublicKey(rawRepresentation:)`, which throws on invalid input |
| Fresh ephemeral key per message | Create a new `HPKE.Sender` for every message. Do not reuse a sender or `encapsulatedKey` |
| Payload layout | `sender.encapsulatedKey ‖ sender.seal(...)` (ciphertext and tag together). Check the length before building a `Recipient` |
| Use the caller's `info` | Pass the `Data` the app built, unchanged |
| Bind `aad` | Pass it in `authenticating:` of `seal` and `open` |

## Ed25519 notes

Maps the rules in [the Ed25519 practice](../practices/ed25519.md#signing) to iOS. The signed-message layout is the app's [decisions](../practices/ed25519.md#best-practice-the-app-follows-to-use-the-flow). This file covers the sender (signer) only; the recipient is on the server.

| Rule | iOS |
|------|-----|
| Generate the seed | `Curve25519.Signing.PrivateKey()` uses a secure random source. `rawRepresentation` is the 32-byte seed |
| Public key comes from the private key | Read `privateKey.publicKey`. Never build a key pair from two separate inputs |
| Deterministic signing | `signature(for:)` takes only the message. Do not look for a nonce parameter |
| Sign the exact bytes | Sign the `Data` the caller passes, unchanged. The app builds it, not the signer |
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
| Do not use RSA | If the app does not require RSA and you want a hardware-bound key, use a Secure Enclave P-256 key directly for signing (see [ECDSA P-256 notes](#ecdsa-p-256-notes)) or key agreement | Highest: the key never leaves the hardware. Needs a recipient that accepts P-256 instead of RSA |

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
| Agreed parameters | TODO: confirm the MGF1 hash and the PSS salt length these constants use on the [`SecKeyAlgorithm`](https://developer.apple.com/documentation/security/seckeyalgorithm) reference, and record them in the app's decisions. The server MUST use the same values |
| Validate the recipient public key | Decode with `SecKeyCreateWithData` (`kSecAttrKeyClassPublic`), check the size with `SecKeyCopyAttributes`, and check the exponent. The range is 2048 to 4096 bits |
| Check support first | `SecKeyIsAlgorithmSupported` for the algorithm and the operation before using it |
| Uniform error | Catch every `CFError` and return one error |

## ECDSA P-256 notes

Maps the rules in [the ECDSA P-256 practice](../practices/ecdsa-p256.md#signing) to iOS. The signed-message layout is the app's [decisions](../practices/ecdsa-p256.md#best-practice-the-app-follows-to-use-the-flow). This file covers the sender (signer) only; the recipient is on the server. Unlike Ed25519 and RSA, the Secure Enclave holds this key type, so the key can stay non-exportable and nothing needs wrapping.

### Create and keep the key

| Rule | iOS |
|------|-----|
| Key inside the enclave | `SecureEnclave.P256.Signing.PrivateKey(compactRepresentable:accessControl:authenticationContext:)`, or the variant without the context. The key never leaves the hardware |
| Access control | A `SecAccessControl` with `.privateKeyUsage` plus `.userPresence` or `.biometryCurrentSet`, on `kSecAttrAccessibleWhenUnlockedThisDeviceOnly`. TODO: confirm the exact flags on the [Secure Enclave guide](https://developer.apple.com/documentation/security/protecting-keys-with-the-secure-enclave) |
| Keep the key | Store the opaque `dataRepresentation` as a Keychain item (`ThisDeviceOnly`, no sync). Restore with `init(dataRepresentation:authenticationContext:)`. The blob only works on the same device |
| One purpose per key | A separate key and Keychain item per purpose and key ID. A signing key never does key agreement |
| Software fallback | `P256.Signing.PrivateKey()` only when the enclave is missing (Simulator, some devices). Wrap its `rawRepresentation` with [a Secure Enclave key](#wrap-a-key-with-the-secure-enclave) if one is available, and record software as the protection level |
| Record the protection level | The enclave type is the level: send "hardware" for a Secure Enclave key and "software" otherwise, with the public key at enrollment |
| Attestation | TODO: confirm the Apple mechanism (App Attest or key attestation) for proving a key is in the enclave before recommending one |

### Sign and public key

| Rule | iOS |
|------|-----|
| Hash once | `signature(for: data)` hashes with SHA-256 inside the call. Pass the message `Data`, never a digest of it. Use the digest overload only when the app's decisions say so |
| No nonce | `signature(for:)` takes only the message. Do not look for a nonce parameter |
| Sign the exact bytes | Sign the `Data` the caller passes, unchanged. The app builds it, not the signer |
| Signature encoding | `ECDSASignature.rawRepresentation` is the raw form and `derRepresentation` the DER form. Use the one the app's decisions name. TODO: confirm the raw size is 64 bytes by a test; the reference gives no byte sizes |
| Public key bytes | `publicKey.derRepresentation` is the DER form for the registered key, `x963Representation` is the ANSI X9.63 form (the SEC 1 uncompressed point). TODO: confirm that `derRepresentation` is SubjectPublicKeyInfo by a test against the server |
| Own-signature check | `privateKey.publicKey.isValidSignature(sig, for: data)` right after signing, for high-value keys |
| Validate a recipient or registered key | Build `P256.Signing.PublicKey(derRepresentation:)` (or `x963Representation:`), which throws on an invalid key. Still check the curve and the encoding the app's decisions name |
| High-S | TODO: the reference does not say whether `isValidSignature` rejects the twin signature `(r, n-s)`. Do not rely on it; apply the app's policy on the server |
| Uniform error | Catch every error from key creation, signing and verification and return one error |

### Do not mix the two signing paths

CryptoKit and the Security framework (`SecKeyCreateSignature` with an ECDSA algorithm constant) can produce different signature encodings for the same key. Pick one path per key and use it for every sign and verify. See [this Apple Developer Forums thread](https://developer.apple.com/forums/thread/747176) for the difference. For a CryptoKit enclave key, stay on `SecureEnclave.P256.Signing`.

## ECDH and HKDF notes

Maps the sender rules in [the ECDH and HKDF practice](../practices/ecdh-hkdf.md) to iOS. This file covers the sender only; the recipient is on the server. In [Flow A](../practices/ecdh-hkdf.md#flow-a-one-shot-exchange) the sender key pair is software and ephemeral. A Secure Enclave agreement key is for a device that is itself the recipient, and only P-256 is possible there.

### Agree and derive (sender)

| Rule | iOS |
|------|-----|
| Ephemeral key per exchange | `Curve25519.KeyAgreement.PrivateKey()` or `P256.KeyAgreement.PrivateKey()`, created for each exchange and dropped after the agreement |
| Validate the recipient key (X25519) | Check 32 bytes, then `Curve25519.KeyAgreement.PublicKey(rawRepresentation:)`, which throws on invalid input |
| Validate the recipient key (P-256) | `P256.KeyAgreement.PublicKey(x963Representation:)` for a SEC 1 uncompressed point, or `derRepresentation:` for SubjectPublicKeyInfo. TODO: the reference does not say whether these reject an off-curve point or the point at infinity. Add those test vectors, and check in your own code until a test shows the initializer throws |
| Agree | `privateKey.sharedSecretFromKeyAgreement(with: publicKey)` returns a `SharedSecret`. Do not copy its bytes out except for the all-zero check |
| All-zero check | X25519: read the secret once with `withUnsafeBytes`, compare to zero without an early exit, and end the exchange when it is zero. TODO: confirm whether CryptoKit already throws, and add a small-order test vector |
| Derive | `sharedSecret.hkdfDerivedSymmetricKey(using: SHA256.self, salt: agreedSalt, sharedInfo: info, outputByteCount: 32)`, one call per key with its own `info`. It returns a `SymmetricKey` |
| Public key for the payload | X25519: `rawRepresentation` (32 bytes). P-256: `x963Representation` (65 bytes). The P-256 `rawRepresentation` is `x ‖ y` without the `0x04` prefix: never send it as the uncompressed form. TODO: confirm both sizes by a test |
| `info` bytes | Pass the `Data` the app built, unchanged. When the app puts a public key in `info`, the canonical forms are X25519 `rawRepresentation` and P-256 `x963Representation`. `derRepresentation` is not canonical |
| Use the key | Pass the `SymmetricKey` to `AES.GCM.seal` as in [the AES notes](#aes-notes). Do not turn it into `Data` |
| Wipe | `SharedSecret`, `SymmetricKey` and `Data` cannot be zeroed reliably. Keep them in the narrowest scope and release them early |
| Uniform error | Catch every error from key creation, agreement and derivation and return one error |

### Device as the recipient (Secure Enclave key)

| Rule | iOS |
|------|-----|
| Key inside the enclave | `SecureEnclave.P256.KeyAgreement.PrivateKey` with a `SecAccessControl`, as in [the ECDSA notes](#create-and-keep-the-key). TODO: confirm the initializer arguments on the reference |
| Keep the key | Store the opaque `dataRepresentation` as a Keychain item (`ThisDeviceOnly`, no sync), as in the ECDSA notes |
| One purpose per key | A separate key and item from any signing key. A signing key never does agreement |
| X25519 | The Secure Enclave cannot hold it. Use a short-lived software key held in memory for one exchange, never stored |
| Agree and derive | The same `sharedSecretFromKeyAgreement(with:)` and `hkdfDerivedSymmetricKey` calls as above |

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
| Non-exportable signing key (ECDSA P-256) | `SecureEnclave.P256.Signing.PrivateKey`, kept as its `dataRepresentation` in a `ThisDeviceOnly` Keychain item. No wrapping |
| Gate use on the user (ECDSA P-256) | The `SecAccessControl` passed at key creation, or an `LAContext` as `authenticationContext` |
| Software signing key fallback (ECDSA P-256) | `P256.Signing.PrivateKey`, wrapped with a Secure Enclave key. Record software as the protection level |
| Short-lived agreement key (ECDH and HKDF) | `Curve25519.KeyAgreement.PrivateKey()` or `P256.KeyAgreement.PrivateKey()` in memory for one exchange. Never stored |
| Non-exportable agreement key (ECDH and HKDF) | `SecureEnclave.P256.KeyAgreement.PrivateKey`, kept as its `dataRepresentation` in a `ThisDeviceOnly` Keychain item |
| No key for two jobs (ECDH and HKDF) | A separate key and Keychain item from every signing key |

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

- MUST use the same ECIES algorithm for wrap and unwrap, and record it in the app's decisions. TODO: confirm the algorithm constant (for example `eciesEncryptionCofactorVariableIVX963SHA256AESGCM`) in the [`SecKeyAlgorithm`](https://developer.apple.com/documentation/security/seckeyalgorithm) reference. Apple documents the Secure Enclave key but not this wrap pattern.
- MUST NOT write your own wrap from raw ECDH and a hand-built key derivation unless the app requires it.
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
- ECDSA P-256: a Secure Enclave key blob is bound to the device. Reinstall on a new device, restore, or `.biometryCurrentSet` invalidation loses it. Register a new public key: see the key-loss rule in [the practice](../practices/ecdsa-p256.md#key-handling).
- ECDSA P-256: the Secure Enclave is missing in the Simulator and on some devices. Handle creation failure, and send the lower protection level rather than hiding it.
- ECDSA P-256: a new CryptoKit Secure Enclave key is not stored anywhere on its own. Persist the `dataRepresentation` yourself, or the key is gone after the next launch.
- ECDSA P-256: `P256.Signing.PrivateKey` and its `rawRepresentation` cannot be zeroed reliably. Create a software key only when signing and drop it at once.
- ECDH and HKDF: the Secure Enclave holds P-256 only. Do not look for an X25519 enclave key.
- ECDH and HKDF: P-256 public keys have three forms in CryptoKit (`rawRepresentation` 64 bytes, `x963Representation` 65 bytes, `derRepresentation`). Use the one the app's decisions name, and convert once, at the edge.
- ECDH and HKDF: derive with `hkdfDerivedSymmetricKey`, not `x963DerivedSymmetricKey`. A mismatch with the recipient KDF derives a different key on each side with no error until decryption fails.
- ECDH and HKDF: a Secure Enclave key blob is bound to the device. Reinstall on a new device, restore, or `.biometryCurrentSet` invalidation loses it, so the exchange starts again with a new key.
- ECDH and HKDF: `SharedSecret` equality is constant time, but its bytes still sit in memory until released. Derive at once and drop it.
- Do not log keys, plaintext or ciphertext.

## Snippet

Custom suite that matches the agreed suite (X25519, HKDF-SHA256, AES-256-GCM). Verified against the swift-crypto source; TODO: confirm on the CryptoKit reference page.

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
- [CryptoKit: `P256.Signing`](https://developer.apple.com/documentation/cryptokit/p256/signing)
- [CryptoKit: `SecureEnclave.P256.Signing.PrivateKey`](https://developer.apple.com/documentation/cryptokit/secureenclave/p256/signing/privatekey)
- [FIPS 186-5: Digital Signature Standard](https://csrc.nist.gov/pubs/fips/186-5/final)
- [CryptoKit: `Curve25519.KeyAgreement`](https://developer.apple.com/documentation/cryptokit/curve25519/keyagreement)
- [CryptoKit: `P256.KeyAgreement`](https://developer.apple.com/documentation/cryptokit/p256/keyagreement)
- [CryptoKit: `SecureEnclave.P256.KeyAgreement.PrivateKey`](https://developer.apple.com/documentation/cryptokit/secureenclave/p256/keyagreement/privatekey)
- [CryptoKit: `SharedSecret`](https://developer.apple.com/documentation/cryptokit/sharedsecret)
- [RFC 7748: Elliptic Curves for Security](https://www.rfc-editor.org/rfc/rfc7748)
- [RFC 5869: HKDF](https://www.rfc-editor.org/rfc/rfc5869)
