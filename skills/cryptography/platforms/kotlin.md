# Android / Kotlin

Platform reference for cryptography on Android. The rules live in the practice files; this file only says which libraries and platform features to use.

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
| Key generation and storage | [Android Keystore](https://developer.android.com/privacy-and-security/keystore) | Keys are non-exportable. Hardware-backed (TEE) by default; StrongBox where available. |
| HPKE (platform API) | [`android.crypto.hpke.Hpke`](https://developer.android.com/reference/android/crypto/hpke/Hpke) | `Hpke` is available from API level 37 (the `android.crypto.hpke` package and `HpkeSpi` start at API level 35). Check the class page before relying on it. |
| HPKE and other schemes (library) | [Tink hybrid encryption](https://developers.google.com/tink/hybrid) | Tink documents HPKE per RFC 9180. TODO: confirm the Android/Java artifact, version and minimum SDK before recommending one. |
| AES-GCM with a non-exportable key | Android Keystore with `KeyGenParameterSpec`, and `javax.crypto.Cipher` (`AES/GCM/NoPadding`) | Key: `KeyProperties.KEY_ALGORITHM_AES`, `BLOCK_MODE_GCM`, `ENCRYPTION_PADDING_NONE`, key size 256. |
| AES-GCM with an exportable key | [Tink AEAD](https://developers.google.com/tink/aead) (AES-GCM) | TODO: confirm the Android artifact, version and minimum SDK before recommending one. |
| Ed25519 signatures (library) | [Tink digital signatures](https://developers.google.com/tink/digital-signature) (Ed25519, `PublicKeySign`) | TODO: confirm the Android artifact, version, minimum SDK and the Ed25519 key template name before recommending one. |
| Ed25519 in Android Keystore | `KeyPairGenerator` with `AndroidKeyStore`, digest `NONE` | Platform CTS tests state Keystore Ed25519 from the Android V preview (API level 35): see [`Curve25519Test`](https://android.googlesource.com/platform/cts/+/refs/heads/main/tests/tests/keystore/src/android/keystore/cts/Curve25519Test.java). TODO: confirm the algorithm name and API level on the [`KeyGenParameterSpec`](https://developer.android.com/reference/android/security/keystore/KeyGenParameterSpec) reference before relying on it. Below that level, use the library with a wrapped seed. |
| RSA with a Keystore key | Android Keystore with `KeyGenParameterSpec`, `KeyPairGenerator` (`KEY_ALGORITHM_RSA`), `Cipher` and `Signature` | Non-exportable. See [RSA notes](#rsa-client-notes) for the two key types |
| RSA with a software key | JCA `KeyPairGenerator` (`RSA`), `Cipher` and `Signature` from the app, or Tink | The private key is exportable, so it MUST be wrapped. TODO: confirm Tink RSA-OAEP support and the Android artifact before recommending it |
| ECDSA P-256 with a Keystore key (preferred) | Android Keystore: `KeyPairGenerator` (`KEY_ALGORITHM_EC`, provider `AndroidKeyStore`), `KeyGenParameterSpec` with `ECGenParameterSpec("secp256r1")`, `Signature` (`SHA256withECDSA`) | Non-exportable, hardware-backed (TEE), StrongBox where available. The [Keystore guide](https://developer.android.com/privacy-and-security/keystore) lists "ECDSA, ECDH P-256" as the StrongBox set. See [ECDSA notes](#ecdsa-p-256-client-notes) |
| ECDSA P-256 with a software key | JCA `KeyPairGenerator` (`EC`, `secp256r1`) and `Signature`, or Tink | The private key is exportable, so it MUST be wrapped. TODO: confirm Tink ECDSA P-256 key templates, the Android artifact and the minimum SDK before recommending it |
| ECDH P-256 with a Keystore key | Android Keystore: `KeyPairGenerator` (`KEY_ALGORITHM_EC`, provider `AndroidKeyStore`), `KeyGenParameterSpec` with `PURPOSE_AGREE_KEY` and `ECGenParameterSpec("secp256r1")`, `KeyAgreement` (`ECDH`) | `PURPOSE_AGREE_KEY` is new in API level 31 ([API diff](https://developer.android.com/sdk/api_diff/31/changes/android.security.keystore.KeyProperties)). Non-exportable. The [Keystore guide](https://developer.android.com/privacy-and-security/keystore) lists ECDH P-256 for StrongBox. See [ECDH and HKDF notes](#ecdh-and-hkdf-client-notes) |
| ECDH P-256 or X25519 with a software key | JCA `KeyPairGenerator` (`EC` with `secp256r1`, or `XDH` with `NamedParameterSpec.X25519`) and `KeyAgreement` (`ECDH` or `XDH`) | The [`KeyAgreement`](https://developer.android.com/reference/javax/crypto/KeyAgreement) reference lists `ECDH` from API level 11 and `XDH` from API level 33. Use for the ephemeral sender key. TODO: below API level 33, confirm a library (Tink or Bouncy Castle) and its Android artifact before recommending one |
| X25519 in Android Keystore | `KeyPairGenerator` with `AndroidKeyStore` and `PURPOSE_AGREE_KEY` | The platform CTS tests state Keystore X25519 key agreement: see [`Curve25519Test`](https://android.googlesource.com/platform/cts/+/refs/heads/main/tests/tests/keystore/src/android/keystore/cts/Curve25519Test.java). TODO: confirm the algorithm name and API level on the `KeyGenParameterSpec` and `KeyProperties` references before relying on it |
| HKDF-SHA256 | A vetted library: Tink or Bouncy Castle `HKDFBytesGenerator` | The platform has no HKDF API. TODO: confirm the Tink class and artifact, or the Bouncy Castle artifact and version, and the minimum SDK. If neither fits, HKDF over `Mac` (`HmacSHA256`) is allowed by the practice only when it passes the RFC 5869 test vectors |

Pick the platform API when `minSdk` allows it, otherwise a library. Record the choice in the app, not here.

## AES client notes

Maps the rules in [the AES practice](../practices/aes.md#encrypt) to Android. The version byte, key ID, label and `aad` contents are the app's [decisions](../practices/aes.md#best-practice-the-app-follows-to-use-the-flow), not part of the library.

| Rule | Android |
|------|---------|
| Store-generated nonce | After `Cipher.init` in encrypt mode, read `cipher.iv` and return it with the ciphertext. Do not set your own IV |
| Open with the sent nonce | Init decrypt mode with `GCMParameterSpec(128, iv)` using the nonce that came with the ciphertext |
| Bind `aad` | Call `cipher.updateAAD(...)` before `doFinal`, with the same bytes on both sides |
| Tag layout | `doFinal` returns `ciphertext ‖ tag` for encrypt and expects the same for decrypt |
| Uniform error | Catch `AEADBadTagException` and every other failure of `doFinal` and return one error |
| Wipe plaintext | Keep it as a `ByteArray` and `fill(0)` it in a `finally` block |
| Encode the payload | `Base64.NO_WRAP` over the bytes |

## HPKE client notes

Maps the rules in [the HPKE practice](../practices/hpke.md#seal-and-open) to Android. The `info` and `aad` contents are the app's [decisions](../practices/hpke.md#best-practice-the-app-follows-to-use-the-flow).

| Rule | Android |
|------|---------|
| Validate the recipient public key | Base64-decode it and check the length (32 bytes for X25519) before creating the sender context |
| Fresh ephemeral key per message | Create a new sender context for every message, with the platform API or the chosen library. Do not cache or share a context |
| Use the caller's `info` | Pass the `ByteArray` the app built, unchanged |
| Encode the payload | `Base64.NO_WRAP` over the returned bytes |
| Wipe plaintext | Keep the secret as a `ByteArray` and `fill(0)` it in a `finally` block |
| No logging | Do not log keys, plaintext or ciphertext |

## Ed25519 client notes

Maps the rules in [the Ed25519 practice](../practices/ed25519.md#signing) to Android. The signed-message layout is the app's [decisions](../practices/ed25519.md#best-practice-the-app-follows-to-use-the-flow). This file covers the sender (signer) only; the recipient is on the server.

| Rule | Android |
|------|---------|
| Public key comes from the private key | Use the library's key pair or key handle, which derives the public key. Never pass a public key to the sign call |
| Deterministic signing | Do not set any nonce or random parameter. Call the library's `sign` with the message only |
| Sign the exact bytes | Sign the `ByteArray` the caller passes, unchanged. The app builds it, not the signer |
| Own-signature check | Verify with the matching public key right after signing, for high-value keys |
| Signature and key length | A signature is 64 bytes and a public key is 32 bytes. Check both before verifying |
| Verification profile | TODO: confirm whether the chosen library rejects a scalar half not smaller than the group order and small-order points. Until confirmed, check the length and scalar range yourself |
| Uniform error | Catch `GeneralSecurityException` and every other failure and return one error |
| Wipe the seed | Keep it as a `ByteArray` and `fill(0)` it in a `finally` block |
| Encode the payload | `Base64.NO_WRAP` over the bytes |
| Tink output prefix | A Tink key variant with an output prefix adds bytes to the signature. Use the variant with no prefix, or put the prefix in the payload layout (TODO: confirm the variant names in the Tink docs) |

## RSA client notes

Maps the sender rules in [the RSA practice](../practices/rsa.md) to Android: encrypt to the server public key, and sign with a key held on the device. The recipient (decrypt and verify) is on the server.

### Two key types

| | Keystore key (preferred) | Software key |
|---|---|---|
| Where the private key lives | Inside the Keystore (TEE, or StrongBox). Non-exportable | In app memory when used. Stored only as wrapped bytes |
| Create | `KeyPairGenerator.getInstance(KEY_ALGORITHM_RSA, "AndroidKeyStore")` with `KeyGenParameterSpec` | `KeyPairGenerator.getInstance("RSA")` with a 3072-bit size |
| Parameters | Key size 3072, `setDigests(DIGEST_SHA256)`, `ENCRYPTION_PADDING_RSA_OAEP` for a decryption key, `SIGNATURE_PADDING_RSA_PSS` for a signing key, one alias per purpose | Export the private key as PKCS#8 bytes |
| Protect at rest | The Keystore | Encrypt the PKCS#8 bytes with a Keystore AES-GCM key (see the AES rows) and store only the wrapped bytes. Unwrap only to use, then `fill(0)` |
| Use when | The Keystore can make the key at the size and scheme you need | The Keystore cannot make it (size or scheme), or the key must be exportable |
| Assurance | Higher: the key never enters app memory | Lower: the key is plain data while in use |

### Size fallback

Follows [the key size order in the practice](../practices/rsa.md#key-size-and-fallback). Try each step; move on when generation throws or the result is not the size you asked for.

| Step | Android |
|------|---------|
| 1. Hardware 3072 | Keystore with `setIsStrongBoxBacked(true)` when `FEATURE_STRONGBOX_KEYSTORE` is present, then without the flag (TEE) |
| 2. Hardware 2048, or software 3072 | Keystore at 2048, or a software 3072 key. The app chooses |
| 3. Software 2048 | JCA key pair, wrapped |
| Record the result | Read the key size from the public key. Read the security level from `KeyInfo` (`KeyFactory.getInstance(...).getKeySpec(key, KeyInfo::class.java)`). Send both at enrollment |

TODO: confirm on the official reference which Keystore tiers (StrongBox, TEE) limit RSA to 2048 bits and the largest size the Keystore accepts.

### Sender rules

| Rule | Android |
|------|---------|
| Validate the recipient public key | Decode with `KeyFactory.getInstance("RSA")` and `X509EncodedKeySpec`, then check the modulus `bitLength` is 2048 to 4096 and the exponent is 65537 |
| Wrap the symmetric key | `Cipher.getInstance("RSA/ECB/OAEPPadding")` with an explicit `OAEPParameterSpec` (SHA-256, MGF1, the MGF1 digest from the app's decisions, `PSource.PSpecified.DEFAULT`). Never use the default spec |
| Do not encrypt data directly | Wrap a 32-byte AES key only. Check the input is within the OAEP limit first |
| Sign | `Signature.getInstance("RSASSA-PSS")` with an explicit `PSSParameterSpec`. TODO: confirm the PSS parameters and salt length the Keystore accepts on the [`KeyGenParameterSpec`](https://developer.android.com/reference/android/security/keystore/KeyGenParameterSpec) reference |
| Gate use on the user | `setUserAuthenticationRequired(true)` with `BiometricPrompt`, then use the key in the `CryptoObject` |
| Uniform error | Catch `GeneralSecurityException` and every other failure and return one error |
| Wipe | `fill(0)` the symmetric key, the plaintext and any unwrapped PKCS#8 bytes in `finally` |
| Encode the payload | `Base64.NO_WRAP` over the bytes |

## ECDSA P-256 client notes

Maps the rules in [the ECDSA P-256 practice](../practices/ecdsa-p256.md#signing) to Android. The signed-message layout is the app's [decisions](../practices/ecdsa-p256.md#best-practice-the-app-follows-to-use-the-flow). This file covers the sender (signer) only; the recipient is on the server.

### Create the key

| Rule | Android |
|------|---------|
| Key inside the key store | `KeyPairGenerator.getInstance(KeyProperties.KEY_ALGORITHM_EC, "AndroidKeyStore")` with `KeyGenParameterSpec.Builder(alias, KeyProperties.PURPOSE_SIGN)`, `setAlgorithmParameterSpec(ECGenParameterSpec("secp256r1"))` and `setDigests(KeyProperties.DIGEST_SHA256)`. The `KeyGenParameterSpec` reference shows this pattern |
| Prefer StrongBox | `setIsStrongBoxBacked(true)` when `FEATURE_STRONGBOX_KEYSTORE` is present, then retry without the flag (TEE) on `StrongBoxUnavailableException` |
| One purpose per key | `PURPOSE_SIGN` only. Never add `PURPOSE_AGREE_KEY` to a signing key. One alias per purpose and key ID |
| Gate use on the user | `setUserAuthenticationRequired(true)` with `BiometricPrompt`, then use the key in the `CryptoObject`. TODO: confirm the builder API levels for the authentication parameters on the `KeyGenParameterSpec` reference |
| Record the protection level | For an app that targets API 29 or higher, read `KeyInfo.getSecurityLevel()` (`TRUSTED_ENVIRONMENT` or `STRONGBOX`); below that, `KeyInfo.isInsideSecurityHardware()`. Get `KeyInfo` with `KeyFactory.getInstance(privateKey.algorithm, "AndroidKeyStore").getKeySpec(privateKey, KeyInfo::class.java)`. Send the level with the public key at enrollment |
| Attestation | When the recipient policy needs proof of hardware, add an attestation challenge from the recipient with `KeyGenParameterSpec.Builder.setAttestationChallenge` and send the certificate chain at enrollment. TODO: confirm the API level and the chain format on the reference |
| Public key bytes | `keyStore.getCertificate(alias).publicKey.encoded` is the X.509 form. Send it as the registered key. TODO: confirm on the `Key` reference that `getEncoded()` returns X.509 SubjectPublicKeyInfo for Keystore EC keys |

### Sign

| Rule | Android |
|------|---------|
| Hash once | `Signature.getInstance("SHA256withECDSA")` hashes inside the call. Pass the message bytes, never a digest of them |
| No nonce | Do not set any random or nonce parameter. The Keystore generates it |
| Sign the exact bytes | Call `update` with the `ByteArray` the caller passes, unchanged. The app builds it, not the signer |
| Signature encoding | `Signature.sign()` for `SHA256withECDSA` returns a DER-encoded value in the JCA convention. TODO: confirm on the `Signature` reference and by a test on a real Keystore key. Convert to raw `r ‖ s` with the tested converter before sending when the app's decisions is raw |
| Own-signature check | Verify with the matching public key right after signing, for high-value keys |
| Uniform error | Catch `GeneralSecurityException` and every other failure and return one error |
| Encode the payload | `Base64.NO_WRAP` over the bytes |
| Software key | Follow the wrapped-key pattern in [the Ed25519 mapping](#mapping-practice-rules-to-android) and wipe the PKCS#8 bytes in `finally` |

## ECDH and HKDF client notes

Maps the sender rules in [the ECDH and HKDF practice](../practices/ecdh-hkdf.md) to Android. This file covers the sender only; the recipient is on the server. In [Flow A](../practices/ecdh-hkdf.md#flow-a-one-shot-exchange) the sender key pair is software and ephemeral, so no Keystore key is needed. A Keystore agreement key is for a device that is itself the recipient.

### Agree and derive (sender)

| Rule | Android |
|------|---------|
| Ephemeral key per exchange | A new `KeyPairGenerator` pair for every exchange (`EC` with `secp256r1`, or `XDH` with `NamedParameterSpec.X25519`). Drop every reference after the agreement. JCA keys cannot be zeroed reliably |
| Validate the recipient key (X25519) | Base64-decode, check exactly 32 bytes, then build the key with `KeyFactory` (`XDH`) and `XECPublicKeySpec`. The wire form is little-endian and the spec takes a `BigInteger`, so reverse the bytes in one converter. TODO: confirm on the `XECPublicKeySpec` reference |
| Validate the recipient key (P-256) | Decode the agreed encoding with `KeyFactory` (`EC`) and `X509EncodedKeySpec`, or from an uncompressed point with `ECPublicKeySpec`. Then apply the checks in the [verification profile](../practices/ecdsa-p256.md#verification-profile): curve, range and on-curve. TODO: confirm whether the Android provider checks that the point is on the curve; until then check it in your own code |
| Agree | `KeyAgreement.getInstance("ECDH")` or `"XDH"`, `init(privateKey)`, `doPhase(publicKey, true)`, then `generateSecret()` returning a `ByteArray`. Do not use the overload that returns a `SecretKey` |
| Length and all-zero checks | X25519: end the exchange when `MessageDigest.isEqual(secret, ByteArray(32))` is true. P-256: require 32 bytes. TODO: confirm whether the provider already rejects an all-zero X25519 result |
| `info` bytes | Pass the `ByteArray` the app built, unchanged. When the app puts a public key in `info`, the canonical forms are X25519 raw 32 bytes and P-256 uncompressed 65 bytes. `getEncoded()` returns X.509, which is not canonical |
| Public key for the payload | X25519: the `XECPublicKey` `u` value as 32 little-endian bytes. P-256: `0x04 ‖ x ‖ y` from `ECPublicKey.w`, each coordinate left-padded to 32 bytes. Test both against the server |
| Derive | HKDF-SHA256 from the libraries table, with the agreed salt, one call per key, each with its own `info` |
| Wipe | `fill(0)` the secret, the derived key bytes and the `info` buffer in a `finally` block. `SecretKeySpec` copies its input, so wipe both |
| Uniform error | Catch `GeneralSecurityException` and every other failure and return one error |
| Encode the payload | `Base64.NO_WRAP` over the bytes |

### Device as the recipient (Keystore key)

| Rule | Android |
|------|---------|
| P-256 key in the Keystore | `KeyGenParameterSpec.Builder(alias, KeyProperties.PURPOSE_AGREE_KEY)` with `ECGenParameterSpec("secp256r1")`. Needs API level 31. Prefer StrongBox as in [the ECDSA notes](#create-the-key), with the same fallback |
| One purpose per key | `PURPOSE_AGREE_KEY` only. Never add `PURPOSE_SIGN`. A separate alias from any signing key |
| X25519 in the Keystore | See the libraries table. Below the API level it needs, use a short-lived software key, held in memory for one exchange and never stored |
| The secret leaves the Keystore | `generateSecret()` returns the raw secret to app memory. Derive and wipe at once |
| Gate use on the user | `setUserAuthenticationRequired(true)` as in [the ECDSA notes](#create-the-key) |

## Mapping practice rules to Android

| Rule | Android feature |
|------|-----------------|
| Private keys must not be exportable | Generate the key inside the Keystore (`"AndroidKeyStore"` provider) |
| One unique name per key | A constant `keystoreAlias` per purpose |
| Prefer secure hardware | `setIsStrongBoxBacked(true)` when the device reports `FEATURE_STRONGBOX_KEYSTORE` (API 28+) |
| Gate use on the user | `setUserAuthenticationRequired(true)` with `BiometricPrompt` |
| One key per purpose (AES) | One Keystore alias per purpose; Keystore keys cannot be used for derivation |
| Wrap an exportable data key (AES) | Encrypt it with a Keystore AES key and store only the wrapped bytes |
| Wrap the Ed25519 seed (Ed25519) | Encrypt the seed with a Keystore AES-GCM key (see the AES rows) and store only the wrapped bytes. Unwrap only to sign, then wipe it |
| Non-exportable Ed25519 key (Ed25519) | Where the Keystore supports Ed25519 (see the libraries table), generate the key there and skip the wrapping |
| One key per purpose (Ed25519) | One alias, and one wrapped seed, per purpose and key ID |
| Separate encryption and signing keys (RSA) | Two aliases: one with OAEP padding and one with PSS padding. A Keystore key is bound to the purposes and padding it was created with |
| Wrap a software RSA key (RSA) | Same as the Ed25519 seed: encrypt the PKCS#8 bytes with a Keystore AES-GCM key and store only the wrapped bytes |
| Non-exportable signing key (ECDSA P-256) | Generate the EC `secp256r1` key in the Keystore with `PURPOSE_SIGN`. No wrapping |
| Software signing key fallback (ECDSA P-256) | Same as the RSA row: encrypt the PKCS#8 bytes with a Keystore AES-GCM key and store only the wrapped bytes. Record software as the protection level |
| One key per purpose (ECDSA P-256) | One alias per purpose and key ID, signing only |
| Short-lived agreement key (ECDH and HKDF) | Generate the pair in memory for one exchange and drop it. No alias |
| Non-exportable agreement key (ECDH and HKDF) | Keystore EC `secp256r1` key with `PURPOSE_AGREE_KEY`, one alias per purpose and key ID |
| No key for two jobs (ECDH and HKDF) | A separate alias from every `PURPOSE_SIGN` key. Never use a signing key for agreement |

## Gotchas

- StrongBox can be missing for a given algorithm or key size. Generation then throws `StrongBoxUnavailableException`; retry without the flag.
- Keystore keys are not backed up and do not survive reinstall or device restore. Never treat encrypted data as the only copy.
- A key can be invalidated (for example after biometric enrollment changes). Catch `KeyPermanentlyInvalidatedException`, delete the alias and regenerate.
- Do not log keys, plaintext or ciphertext.
- AES: the Keystore rejects a caller-supplied IV for encryption while randomized encryption is required (the default). Do not disable it with `setRandomizedEncryptionRequired(false)`.
- AES: the Keystore does not count operations per key. The app counts messages and rotates before the limit in the practice.
- AES: Keystore keys are not exportable, so a backup of the data cannot be decrypted after reinstall. See the key-loss rule in the practice.
- Ed25519: a wrapped seed is lost with its Keystore wrapping key (reinstall, restore, invalidation). Re-register a new public key with the recipient: see the key-loss rule in the practice.
- Ed25519: do not rely on a crypto provider bundled with the platform for Ed25519. Its version depends on the device and is not under your control.
- Ed25519: where the Keystore generates the key, the private key cannot be read, and the sign call needs digest `NONE`.
- RSA, interop: the Keystore uses SHA-1 as the OAEP **MGF1 digest** by default, even when the OAEP digest is SHA-256. The server must use the same pair, or the app must set the MGF1 digest where the API allows it. The [Android cryptography guide](https://developer.android.com/privacy-and-security/cryptography) describes this difference. An Android change adds a setter for MGF1 digests behind a feature flag; TODO: confirm the API level before relying on it. Record the real pair in the app's decisions and see [the matching server row](java-spring-boot.md#rsa-decryption-and-verification-on-the-server).
- RSA: key generation can take seconds. Run it off the main thread, once, before the first use.
- RSA: do not create a Keystore RSA key with PKCS#1 v1.5 padding for new code. Allow only OAEP for decryption keys and PSS for signing keys.
- RSA: a software key is lost with its Keystore wrapping key (reinstall, restore, invalidation). Re-provision a new key and re-enroll the public key.
- ECDSA P-256: StrongBox supports only the P-256 set. Do not ask it for another curve; a P-256 key is the right choice when StrongBox is wanted.
- ECDSA P-256: a Keystore key is lost on reinstall, restore or invalidation (see `KeyPermanentlyInvalidatedException` above). Register a new public key: see the key-loss rule in [the practice](../practices/ecdsa-p256.md#key-handling).
- ECDSA P-256: the platform signature may be DER while the server or a JWT expects raw `r ‖ s`. Convert in one place, and test a payload from a real device against the server before release.
- ECDSA P-256: never self-report hardware protection as proof. Send the level for policy, and send attestation when the recipient needs proof.
- ECDH and HKDF: `PURPOSE_AGREE_KEY` starts at API level 31, and the `XDH` `KeyAgreement` listing at API level 33. Below them, use a software key or a library.
- ECDH and HKDF: the Keystore does not derive keys. The raw secret reaches app memory, so derive and wipe at once.
- ECDH and HKDF: X25519 bytes are little-endian on the wire and `BigInteger` is big-endian. Reverse once, in one converter, and test it with the RFC 7748 vectors.
- ECDH and HKDF: a `BigInteger` conversion drops leading zero bytes. Left-pad P-256 coordinates and the shared secret to 32 bytes.
- ECDH and HKDF: do not rely on a crypto provider bundled with the platform for HKDF. Its version depends on the device and is not under your control.
- ECDH and HKDF: the sender public key for the payload is a raw encoding, not `getEncoded()`. A mismatch between the wire form and the `info` form derives a different key on each side.

## Snippet

```kotlin
val parameterSpec = KeyGenParameterSpec
    .Builder(keyStoreAlias, purposes)
    .apply {
        setIsStrongBoxBacked(strongBoxBacked)
    }
    .build()
```

## References

- [Android Keystore system](https://developer.android.com/privacy-and-security/keystore)
- [Tink: hybrid encryption](https://developers.google.com/tink/hybrid)
- [Tink: AEAD](https://developers.google.com/tink/aead)
- [Tink: digital signatures](https://developers.google.com/tink/digital-signature)
- [RFC 8032: EdDSA](https://www.rfc-editor.org/rfc/rfc8032.html)
- [RFC 8017: PKCS #1 v2.2](https://www.rfc-editor.org/rfc/rfc8017.html)
- [Android cryptography](https://developer.android.com/privacy-and-security/cryptography)
- [`Cipher`](https://developer.android.com/reference/javax/crypto/Cipher)
- [`KeyGenParameterSpec`](https://developer.android.com/reference/android/security/keystore/KeyGenParameterSpec)
- [RFC 9180: HPKE](https://www.rfc-editor.org/rfc/rfc9180)
- [FIPS 186-5: Digital Signature Standard](https://csrc.nist.gov/pubs/fips/186-5/final)
- [`Signature`](https://developer.android.com/reference/java/security/Signature)
- [`KeyInfo`](https://developer.android.com/reference/android/security/keystore/KeyInfo)
- [`KeyAgreement`](https://developer.android.com/reference/javax/crypto/KeyAgreement)
- [`KeyProperties` API level 31 changes](https://developer.android.com/sdk/api_diff/31/changes/android.security.keystore.KeyProperties)
- [RFC 7748: Elliptic Curves for Security](https://www.rfc-editor.org/rfc/rfc7748)
- [RFC 5869: HKDF](https://www.rfc-editor.org/rfc/rfc5869)
