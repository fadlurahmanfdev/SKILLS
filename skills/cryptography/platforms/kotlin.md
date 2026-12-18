# Android / Kotlin

Platform reference for cryptography on Android. The rules live in the practice files; this file only says which libraries and platform features to use.

- Practice: [HPKE](../practices/hpke.md)

## Libraries and APIs

Prefer a vetted implementation. Do not build a scheme from raw primitives.

| Need | Use | Notes |
|------|-----|-------|
| Key generation and storage | [Android Keystore](https://developer.android.com/privacy-and-security/keystore) | Keys are non-exportable. Hardware-backed (TEE) by default; StrongBox where available. |
| HPKE (platform API) | [`android.crypto.hpke.Hpke`](https://developer.android.com/reference/android/crypto/hpke/Hpke) | `Hpke` is available from API level 37 (the `android.crypto.hpke` package and `HpkeSpi` start at API level 35). Check the class page before relying on it. |
| HPKE and other schemes (library) | [Tink hybrid encryption](https://developers.google.com/tink/hybrid) | Tink documents HPKE per RFC 9180. TODO: confirm the Android/Java artifact, version and minimum SDK before recommending one. |

Pick the platform API when `minSdk` allows it, otherwise a library. Record the choice in the app, not here.

## Mapping practice rules to Android

| Rule | Android feature |
|------|-----------------|
| Private keys must not be exportable | Generate the key inside the Keystore (`"AndroidKeyStore"` provider) |
| One unique name per key | A constant `keystoreAlias` per purpose |
| Prefer secure hardware | `setIsStrongBoxBacked(true)` when the device reports `FEATURE_STRONGBOX_KEYSTORE` (API 28+) |
| Gate use on the user | `setUserAuthenticationRequired(true)` with `BiometricPrompt` |

## Gotchas

- StrongBox can be missing for a given algorithm or key size. Generation then throws `StrongBoxUnavailableException`; retry without the flag.
- Keystore keys are not backed up and do not survive reinstall or device restore. Never treat encrypted data as the only copy.
- A key can be invalidated (for example after biometric enrollment changes). Catch `KeyPermanentlyInvalidatedException`, delete the alias and regenerate.
- Do not log keys, plaintext or ciphertext.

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
- [RFC 9180: HPKE](https://www.rfc-editor.org/rfc/rfc9180)
