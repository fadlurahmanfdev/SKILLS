# Android / Kotlin

Platform reference for cryptography on Android. The rules live in the practice files; this file only says which libraries and platform features to use.

- Practice: [HPKE](../practices/hpke.md)
- Practice: [AES](../practices/aes.md)
- Practice: [Ed25519](../practices/ed25519.md)
- Practice: [RSA](../practices/rsa.md)
- Practice: [ECDSA P-256](../practices/ecdsa-p256.md)

## Libraries and APIs

Prefer a vetted implementation. Do not build a scheme from raw primitives.

| Need | Use | Notes |
|------|-----|-------|
| Key generation and storage | [Android Keystore](https://developer.android.com/privacy-and-security/keystore) | Keys are non-exportable. Hardware-backed (TEE) by default; StrongBox where available. |
| HPKE (platform API) | [`android.crypto.hpke.Hpke`](https://developer.android.com/reference/android/crypto/hpke/Hpke) | `Hpke` is available from API level 37 (the `android.crypto.hpke` package and `HpkeSpi` start at API level 35). Check the class page before relying on it. |
| HPKE and other schemes (library) | [Tink hybrid encryption](https://developers.google.com/tink/hybrid) | Tink documents HPKE per RFC 9180. TODO: confirm the Android/Java artifact, version and minimum SDK before recommending one. |
| HPKE (first-party library) | `com.fadlurahmanfdev:crypto_vault` (`CryptoVaultHPKE`) | Used by the example client at version 3.1.0. One `encrypt` call returns `enc ‖ ciphertext ‖ tag` for the X25519 suite and creates a new ephemeral key each time. TODO: add an official link to the library docs. |

| AES-GCM with a non-exportable key | Android Keystore with `KeyGenParameterSpec`, and `javax.crypto.Cipher` (`AES/GCM/NoPadding`) | Key: `KeyProperties.KEY_ALGORITHM_AES`, `BLOCK_MODE_GCM`, `ENCRYPTION_PADDING_NONE`, key size 256. |
| AES-GCM with an exportable key | [Tink AEAD](https://developers.google.com/tink/aead) (AES-GCM) | TODO: confirm the Android artifact, version and minimum SDK before recommending one. |
| Ed25519 signatures (library) | [Tink digital signatures](https://developers.google.com/tink/digital-signature) (Ed25519, `PublicKeySign`) | TODO: confirm the Android artifact, version, minimum SDK and the Ed25519 key template name before recommending one. |
| Ed25519 in Android Keystore | `KeyPairGenerator` with `AndroidKeyStore`, digest `NONE` | Platform CTS tests state Keystore Ed25519 from the Android V preview (API level 35): see [`Curve25519Test`](https://android.googlesource.com/platform/cts/+/refs/heads/main/tests/tests/keystore/src/android/keystore/cts/Curve25519Test.java). TODO: confirm the algorithm name and API level on the [`KeyGenParameterSpec`](https://developer.android.com/reference/android/security/keystore/KeyGenParameterSpec) reference before relying on it. Below that level, use the library with a wrapped seed. |

| RSA with a Keystore key | Android Keystore with `KeyGenParameterSpec`, `KeyPairGenerator` (`KEY_ALGORITHM_RSA`), `Cipher` and `Signature` | Non-exportable. See [RSA notes](#rsa-client-notes) for the two key types |
| RSA with a software key | JCA `KeyPairGenerator` (`RSA`), `Cipher` and `Signature` from the app, or Tink | The private key is exportable, so it MUST be wrapped. TODO: confirm Tink RSA-OAEP support and the Android artifact before recommending it |

| ECDSA P-256 with a Keystore key (preferred) | Android Keystore: `KeyPairGenerator` (`KEY_ALGORITHM_EC`, provider `AndroidKeyStore`), `KeyGenParameterSpec` with `ECGenParameterSpec("secp256r1")`, `Signature` (`SHA256withECDSA`) | Non-exportable, hardware-backed (TEE), StrongBox where available. The [Keystore guide](https://developer.android.com/privacy-and-security/keystore) lists "ECDSA, ECDH P-256" as the StrongBox set. See [ECDSA notes](#ecdsa-p-256-client-notes) |
| ECDSA P-256 with a software key | JCA `KeyPairGenerator` (`EC`, `secp256r1`) and `Signature`, or Tink | The private key is exportable, so it MUST be wrapped. TODO: confirm Tink ECDSA P-256 key templates, the Android artifact and the minimum SDK before recommending it |

Pick the platform API when `minSdk` allows it, otherwise a library. Record the choice in the app, not here.

## AES client notes

Maps the rules in [the AES encrypt flow](../practices/aes.md#encrypt-flow-sender) and [decrypt flow](../practices/aes.md#decrypt-flow-recipient) to Android.

| Rule | Android |
|------|---------|
| Store-generated nonce | After `Cipher.init` in encrypt mode, read `cipher.iv` and put it in the payload. Do not set your own IV |
| Open with the sent nonce | Init decrypt mode with `GCMParameterSpec(128, iv)` using the nonce from the payload |
| Bind `aad` | Call `cipher.updateAAD(...)` before `doFinal`, with the same bytes on both sides |
| Tag layout | `doFinal` returns `ciphertext ‖ tag` for encrypt and expects the same for decrypt |
| Uniform error | Catch `AEADBadTagException` and every other failure of `doFinal` and return one error |
| Wipe plaintext | Keep it as a `ByteArray` and `fill(0)` it in a `finally` block |
| Encode the payload | `Base64.NO_WRAP` over the bytes |

## HPKE client notes

Maps the sender rules in [the request flow](../practices/hpke.md#request-flow-sender) to Android.

| Rule | Android |
|------|---------|
| Validate the recipient public key | Base64-decode it and check the length (32 bytes for X25519) before calling `encrypt` |
| Fresh ephemeral key per message | Call the library's `encrypt` once per message; do not cache or share a context |
| Same `info` as the recipient | Build `info` from a constant per flow, with `toByteArray(Charsets.UTF_8)` |
| Encode the payload | `Base64.NO_WRAP` over the returned bytes |
| Wipe plaintext | Keep the secret as a `ByteArray` and `fill(0)` it in a `finally` block |
| No logging | Do not log keys, plaintext or ciphertext. Example apps log them for learning only; remove it before release |

## Ed25519 client notes

Maps the sender rules in [the sign flow](../practices/ed25519.md#sign-flow-sender) to Android. This file covers the sender (signer) only; the recipient is on the server.

| Rule | Android |
|------|---------|
| Public key comes from the private key | Use the library's key pair or key handle, which derives the public key. Never pass a public key to the sign call |
| Deterministic signing | Do not set any nonce or random parameter. Call the library's `sign` with the message only |
| Sign the exact bytes | Build the signed message as a `ByteArray` (length-prefixed fields) and sign that value |
| Own-signature check | Verify with the matching public key right after signing, for high-value keys |
| Signature and key length | A signature is 64 bytes and a public key is 32 bytes. Check both before verifying |
| Verification profile | TODO: confirm whether the chosen library rejects a scalar half not smaller than the group order and small-order points. Until confirmed, check the length and scalar range yourself |
| Uniform error | Catch `GeneralSecurityException` and every other failure and return one error |
| Wipe the seed | Keep it as a `ByteArray` and `fill(0)` it in a `finally` block |
| Encode the payload | `Base64.NO_WRAP` over the bytes |
| Tink output prefix | A Tink key variant with an output prefix adds bytes to the signature. Use the variant with no prefix, or put the prefix in the contract (TODO: confirm the variant names in the Tink docs) |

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
| 2. Hardware 2048, or software 3072 | Keystore at 2048, or a software 3072 key. The contract chooses |
| 3. Software 2048 | JCA key pair, wrapped |
| Record the result | Read the key size from the public key. Read the security level from `KeyInfo` (`KeyFactory.getInstance(...).getKeySpec(key, KeyInfo::class.java)`). Send both at enrollment |

TODO: confirm on the official reference which Keystore tiers (StrongBox, TEE) limit RSA to 2048 bits and the largest size the Keystore accepts.

### Sender rules

| Rule | Android |
|------|---------|
| Validate the recipient public key | Decode with `KeyFactory.getInstance("RSA")` and `X509EncodedKeySpec`, then check the modulus `bitLength` is 2048 to 4096 and the exponent is 65537 |
| Wrap the symmetric key | `Cipher.getInstance("RSA/ECB/OAEPPadding")` with an explicit `OAEPParameterSpec` (SHA-256, MGF1, the MGF1 digest from the contract, `PSource.PSpecified.DEFAULT`). Never use the default spec |
| Do not encrypt data directly | Wrap a 32-byte AES key only. Check the input is within the OAEP limit first |
| Sign | `Signature.getInstance("RSASSA-PSS")` with an explicit `PSSParameterSpec`. TODO: confirm the PSS parameters and salt length the Keystore accepts on the [`KeyGenParameterSpec`](https://developer.android.com/reference/android/security/keystore/KeyGenParameterSpec) reference |
| Gate use on the user | `setUserAuthenticationRequired(true)` with `BiometricPrompt`, then use the key in the `CryptoObject` |
| Uniform error | Catch `GeneralSecurityException` and every other failure and return one error |
| Wipe | `fill(0)` the symmetric key, the plaintext and any unwrapped PKCS#8 bytes in `finally` |
| Encode the payload | `Base64.NO_WRAP` over the bytes |

## ECDSA P-256 client notes

Maps the sender rules in [the ECDSA P-256 sign flow](../practices/ecdsa-p256.md#sign-flow-sender) to Android. This file covers the sender (signer) only; the recipient is on the server.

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
| Hash once | `Signature.getInstance("SHA256withECDSA")` hashes inside the call. Pass the signed message bytes, never a digest of them |
| No nonce | Do not set any random or nonce parameter. The Keystore generates it |
| Sign the exact bytes | Build the signed message as a `ByteArray` (length-prefixed fields) and call `update` with that value |
| Signature encoding | `Signature.sign()` for `SHA256withECDSA` returns a DER-encoded value in the JCA convention. TODO: confirm on the `Signature` reference and by a test on a real Keystore key. Convert to raw `r ‖ s` with the tested converter before sending when the contract is raw |
| Own-signature check | Verify with the matching public key right after signing, for high-value keys |
| Uniform error | Catch `GeneralSecurityException` and every other failure and return one error |
| Encode the payload | `Base64.NO_WRAP` over the bytes |
| Software key | Follow the wrapped-key pattern in [the Ed25519 mapping](#mapping-practice-rules-to-android) and wipe the PKCS#8 bytes in `finally` |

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
- RSA, interop: the Keystore uses SHA-1 as the OAEP **MGF1 digest** by default, even when the OAEP digest is SHA-256. The server must use the same pair, or the app must set the MGF1 digest where the API allows it. The [Android cryptography guide](https://developer.android.com/privacy-and-security/cryptography) describes this difference. An Android change adds a setter for MGF1 digests behind a feature flag; TODO: confirm the API level before relying on it. Record the real pair in the contract and see [the matching server row](java-spring-boot.md#rsa-decryption-and-verification-on-the-server).
- RSA: key generation can take seconds. Run it off the main thread, once, before the first use.
- RSA: do not create a Keystore RSA key with PKCS#1 v1.5 padding for new code. Allow only OAEP for decryption keys and PSS for signing keys.
- RSA: a software key is lost with its Keystore wrapping key (reinstall, restore, invalidation). Re-provision a new key and re-enroll the public key.
- ECDSA P-256: StrongBox supports only the P-256 set. Do not ask it for another curve; a P-256 key is the right choice when StrongBox is wanted.
- ECDSA P-256: a Keystore key is lost on reinstall, restore or invalidation (see `KeyPermanentlyInvalidatedException` above). Register a new public key: see the key-loss rule in [the practice](../practices/ecdsa-p256.md#key-handling).
- ECDSA P-256: the platform signature may be DER while the server or a JWT expects raw `r ‖ s`. Convert in one place, and test a payload from a real device against the server before release.
- ECDSA P-256: never self-report hardware protection as proof. Send the level for policy, and send attestation when the recipient needs proof.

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
