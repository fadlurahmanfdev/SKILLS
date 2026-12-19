# Android / Kotlin

Platform reference for cryptography on Android. The rules live in the practice files; this file only says which libraries and platform features to use.

- Practice: [HPKE](../practices/hpke.md)
- Practice: [AES](../practices/aes.md)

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

## Mapping practice rules to Android

| Rule | Android feature |
|------|-----------------|
| Private keys must not be exportable | Generate the key inside the Keystore (`"AndroidKeyStore"` provider) |
| One unique name per key | A constant `keystoreAlias` per purpose |
| Prefer secure hardware | `setIsStrongBoxBacked(true)` when the device reports `FEATURE_STRONGBOX_KEYSTORE` (API 28+) |
| Gate use on the user | `setUserAuthenticationRequired(true)` with `BiometricPrompt` |
| One key per purpose (AES) | One Keystore alias per purpose; Keystore keys cannot be used for derivation |
| Wrap an exportable data key (AES) | Encrypt it with a Keystore AES key and store only the wrapped bytes |

## Gotchas

- StrongBox can be missing for a given algorithm or key size. Generation then throws `StrongBoxUnavailableException`; retry without the flag.
- Keystore keys are not backed up and do not survive reinstall or device restore. Never treat encrypted data as the only copy.
- A key can be invalidated (for example after biometric enrollment changes). Catch `KeyPermanentlyInvalidatedException`, delete the alias and regenerate.
- Do not log keys, plaintext or ciphertext.
- AES: the Keystore rejects a caller-supplied IV for encryption while randomized encryption is required (the default). Do not disable it with `setRandomizedEncryptionRequired(false)`.
- AES: the Keystore does not count operations per key. The app counts messages and rotates before the limit in the practice.
- AES: Keystore keys are not exportable, so a backup of the data cannot be decrypted after reinstall. See the key-loss rule in the practice.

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
- [`Cipher`](https://developer.android.com/reference/javax/crypto/Cipher)
- [`KeyGenParameterSpec`](https://developer.android.com/reference/android/security/keystore/KeyGenParameterSpec)
- [RFC 9180: HPKE](https://www.rfc-editor.org/rfc/rfc9180)
