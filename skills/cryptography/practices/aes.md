# AES: Symmetric Encryption

Best practice for encrypting data with AES in an authenticated mode ([NIST SP 800-38D](https://csrc.nist.gov/pubs/sp/800/38/d/final), [RFC 5116](https://www.rfc-editor.org/rfc/rfc5116.html)). This file is independent of any language, library or platform. For platform notes, see the files in `../platforms/`.

This file holds only the cryptography. What goes into `aad` (labels, key IDs, identifiers, sequence numbers), the version byte and key ID in the payload, and key distribution rules are the contract of the app that uses the cipher. They are in [the AES contract](../contracts/aes.md), and a library MUST NOT impose them. A library encrypts and decrypts with the `aad` bytes it is given.

Both sides hold the same key. AES does not distribute keys: agree on one with a key-exchange scheme (for example [HPKE](hpke.md)) or provision it securely.

## Suite and mode

| Item | Choice |
|------|--------|
| Key | 256 bits (32 bytes) |
| Mode | Authenticated (AEAD), such as GCM |
| Nonce | 96 bits (12 bytes), unique per message under one key |
| Tag | 128 bits (16 bytes), never truncated |

- MUST use an authenticated mode.
- MUST NOT use ECB, or an unauthenticated mode without a separate verified MAC.
- MUST use a vetted implementation. Never build the scheme from raw blocks, or write your own padding, chaining or MAC.
- SHOULD use a misuse-resistant AEAD when unique nonces cannot be guaranteed.

## Sealed output

The cryptographic output is the nonce, the ciphertext and the tag:

```text
| nonce (12 bytes) | ciphertext (message length) | tag (16 bytes) |
```

- The nonce is not secret. Send it with the ciphertext.
- A library SHOULD return this form and accept it back, without a version byte, key ID or label. Anything the app adds around it is its [contract](../contracts/aes.md#payload-layout).
- The output length shows the message length. Pad the message if the length is sensitive.

## Encrypt

- MUST use a new nonce for every message. Reuse under one key breaks confidentiality and authenticity.
- MUST authenticate the `aad` bytes the caller passes, unchanged. A library MUST NOT add to them or build them.
- MUST reject a key that is not 256 bits.
- MUST wipe plaintext buffers after use, where the platform allows it.

## Decrypt

- MUST reject an input shorter than nonce + tag before calling the library.
- MUST NOT use plaintext before the tag is verified.
- MUST open with the same `aad` bytes that were used to seal.

## Nonce rules

| Strategy | Use when | Watch for |
|----------|----------|-----------|
| Random 96-bit | Many messages, simple design | Collision risk grows after about 2^32 messages per key (NIST SP 800-38D, Section 8.3). Rotate before that. |
| Counter | One writer, durable state | A reset after restart, restore or clone repeats nonces |

- MUST generate random nonces from a cryptographically secure source.
- If the key store or the library creates the nonce, MUST read it from the encrypt output and send it with the ciphertext. MUST NOT supply your own.
- MUST NOT share a key and a counter across devices or processes.
- MUST define a message limit per key and rotate before it. A library cannot count messages for the caller: say so in its documentation.

## Key handling

- MUST generate keys from a cryptographically secure random source at full length.
- MUST NOT use a password or its hash directly as a key. Derive it with a slow password-based key derivation function and a unique salt.
- MUST use a separate key per purpose. Never use one key for two jobs.
  - Exportable master key: derive each key with a key derivation function and a distinct context label.
  - Non-exportable key: it cannot be derived from, so create one key per purpose in the store.
- MUST NOT hard-code keys or ship them in source, config or the app package.
- MUST NOT log, print or send keys.
- Keep keys in a platform secure store or key management service when one exists. Prefer non-exportable keys.
- To keep an exportable data key at rest, wrap it with a non-exportable key and store only the wrapped form. The wrapping key MAY be asymmetric when the store has no non-exportable symmetric keys.
- If the data key must stay in the secure store itself, limit its accessibility to this device and to the unlocked state, and do not sync it to other devices.
- SHOULD require user authentication to use a high-value key, when the store supports it.
- Treat a lost or invalidated key (reinstall, restore, enrollment change) as unrecoverable data. MUST NOT keep encrypted data as the only copy.
- On rotation, encrypt new data with the new key, keep the old key only to decrypt, re-encrypt old data, then destroy the old key. Rotate at once if a key may be exposed.
- Wipe keys from memory after use, where the platform allows it.

## What AES does not give you

Each of these is the caller's job. The [contract](../contracts/aes.md) says how.

| Property | Consequence |
|----------|-------------|
| No sender identity | Anyone with the key can create a valid message. Use a key per party, or sign |
| No replay protection | The caller defines a replay rule and rejects repeats |
| No ordering or completeness | The caller defines an ordering rule and rejects gaps and repeats |
| No length hiding | Pad when length is sensitive |

## Large data and streams

- MUST NOT encrypt a large file as one message (GCM is limited to about 64 GiB per message).
- Split into chunks, each with its own nonce.
- Use a vetted streaming construction instead of building your own.
- How chunks are ordered and how the last chunk is marked is the app's [contract](../contracts/aes.md#large-data-and-chunking).

## Errors

- Any open failure (bad length, wrong key, wrong `aad`, changed byte) MUST end in the same error and the same response. Do not say which check failed.
- A decrypt failure is a hard failure. Never return partial plaintext.
- Log the event without keys, plaintext or ciphertext.

## Checklist

- [ ] Authenticated mode, 256-bit key, 96-bit nonce, 128-bit tag
- [ ] The library authenticates the caller's `aad` unchanged and adds no label, key ID or version
- [ ] Key from a secure random source or key derivation, never a raw password
- [ ] Nonce unique per message, made by the library, never supplied
- [ ] Input length is checked before opening
- [ ] Plaintext used only after the tag is verified
- [ ] One uniform error for all failures
- [ ] Keys in a secure store, never in source or logs
- [ ] Large data is chunked, never encrypted as one message
- [ ] Failure-case tests exist: wrong key, wrong `aad`, changed byte, short input, truncated tag

## Platform implementations

- [Kotlin / Android](../platforms/kotlin.md)
- [Java / Spring Boot](../platforms/java-spring-boot.md)
- [Swift / iOS](../platforms/swift.md)
- [Flutter / Dart](../platforms/flutter.md)

## References

- [FIPS 197: Advanced Encryption Standard](https://csrc.nist.gov/pubs/fips/197/final)
- [NIST SP 800-38D: Galois/Counter Mode (GCM)](https://csrc.nist.gov/pubs/sp/800/38/d/final)
- [RFC 5116: An Interface and Algorithms for Authenticated Encryption](https://www.rfc-editor.org/rfc/rfc5116.html)
