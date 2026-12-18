# HPKE - Hybrid Public Key Encryption

HPKE is a combination process from KEM (Key Encapsulation Mechanism), 
KDF (Key Derivation Function), AEAD (Authenticated Encryption Associated Data)

## Algorithm

- Use a best practice Algorithm provided by Android.
- EC For Sign & Verify
- ECDH For Key Exchange
- AES For Symmetric Key
- RSA For Encryption, Decryption, Sign & Verify
- ED25519 For Sign & Verify

## Key Generation & Android Keystore

- Use `keystoreAlias` unique per key
- Always check if device have a hardware backed capabiltiy, if device have hardware backed capability, use `setIsStrongBoxBacked(true)` for `KeyGenParameterSpec`

```kotlin
val parameterSpec = KeyGenParameterSpec
    .Builder(keyStoreAlias, purposes)
    .apply {
        setIsStrongBoxBacked(strongBoxBacked)
    }
    .build()
```

## Hardware-Backed Capability Check

- TODO:

```kotlin
// TODO:
```


## Encryption & Decryption

- TODO:

```kotlin
// TODO:
```

## Signing & Verification

- TODO:

```kotlin
// TODO:
```

## Error Handling

- TODO:

## Checklist

- [ ] TODO:
- [ ] TODO:
- [ ] TODO:
