# AES: Symmetric Encryption

Rules for encrypting data with AES in an authenticated mode ([NIST SP 800-38D](https://csrc.nist.gov/pubs/sp/800/38/d/final), [RFC 5116](https://www.rfc-editor.org/rfc/rfc5116.html)). This file is independent of any language, library or platform. For platform notes, see the files in `../platforms/`.

Both sides hold the same key. AES does not distribute keys: agree on one with a key-exchange scheme (for example [HPKE](hpke.md)) or provision it securely.

## Suite and mode

Use one suite and write it into the API contract between the parties.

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

## Payload layout

Fix one layout in the contract and keep it identical on both sides, for example:

```text
| version (1 byte) | nonce (12 bytes) | ciphertext (message length) | tag (16 bytes) |
```

- The nonce is not secret. Send it with the ciphertext.
- The version or key ID lets you rotate keys and change the suite later.
- The payload length shows the message length. Pad the message if the length is sensitive.

## Encrypt flow (sender)

```mermaid
sequenceDiagram
    participant A as Application
    participant K as Key store
    A->>K: 1. get key (by key ID)
    A->>A: 2. generate unique nonce
    A->>A: 3. build aad (context, ids, version)
    A->>A: 4. encrypt plaintext with key, nonce, aad
    A->>A: 5. assemble payload (version, nonce, ciphertext, tag)
    A->>A: 6. wipe plaintext buffer
```

- MUST use a new nonce for every message. Reuse under one key breaks confidentiality and authenticity.
- MUST wipe plaintext buffers after use.

## Decrypt flow (recipient)

```mermaid
sequenceDiagram
    participant S as Sender
    participant R as Recipient
    participant K as Key store
    S->>R: payload
    R->>R: 1. check payload length and version
    R->>K: 2. load key by key ID
    R->>R: 3. rebuild aad as the sender built it
    R->>R: 4. open: verify tag, then decrypt
    R->>R: 5. use plaintext, then wipe it
    R-->>S: result (one uniform error on any failure)
```

- MUST reject a payload shorter than nonce + tag, an unknown version, or an unknown or retired key.
- MUST NOT use plaintext before the tag is verified.

## Binding with aad

`aad` is authenticated, not encrypted. A change to it makes decryption fail.

| Bind | Why |
|------|-----|
| Flow label and version, such as `<app>/v1/<flow>` | A payload for one flow cannot be opened in another |
| Owner or record identifier | A ciphertext cannot be moved to another record |
| Key ID and suite | The reader cannot be tricked into another key or suite |

- MUST use a different label per flow.
- Both sides MUST build `aad` byte-for-byte the same way.

## Nonce rules

| Strategy | Use when | Watch for |
|----------|----------|-----------|
| Random 96-bit | Many messages, simple design | Collision risk grows after about 2^32 messages per key (NIST SP 800-38D, Section 8.3). Rotate before that. |
| Counter | One writer, durable state | A reset after restart, restore or clone repeats nonces |

- MUST generate random nonces from a cryptographically secure source.
- If the key store or the library creates the nonce, MUST read it from the encrypt output and send it in the payload. MUST NOT supply your own.
- MUST NOT share a key and a counter across devices or processes.
- MUST define a message limit per key and rotate before it.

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
- Treat a lost or invalidated key (reinstall, restore, enrollment change) as unrecoverable data. MUST define a recovery or re-provision path, and MUST NOT keep encrypted data as the only copy.
- Give every key an ID and a lifetime, and write the key ID into the payload.
- On rotation, encrypt new data with the new key, keep the old key only to decrypt, re-encrypt old data, then destroy the old key. Rotate at once if a key may be exposed.
- Wipe keys from memory after use.

## What AES does not give you

| Property | Consequence |
|----------|-------------|
| No sender identity | Anyone with the key can create a valid message. Use a key per party, or sign |
| No replay protection | Put a message ID or counter in `aad` and reject repeats |
| No ordering or completeness | Put a sequence number in `aad` to detect drops, reorder and truncation |
| No length hiding | Pad when length is sensitive |

## Large data and streams

- MUST NOT encrypt a large file as one message (GCM is limited to about 64 GiB per message).
- Split into chunks, each with its own nonce, and bind the chunk index and a final-chunk flag into `aad`.
- Use a vetted streaming construction instead of building your own.

## Errors

- Any open failure (bad length, wrong key, wrong `aad`, changed byte) MUST end in the same error and the same response. Do not say which check failed.
- A decrypt failure is a hard failure. Never return partial plaintext.
- Log the event without keys, plaintext or ciphertext.

## Checklist

- [ ] Suite, mode, payload layout and `aad` are written in the contract
- [ ] Authenticated mode, 256-bit key, 96-bit nonce, 128-bit tag
- [ ] Key from a secure random source or key derivation, never a raw password
- [ ] Nonce unique per message, and a message limit per key is defined
- [ ] `aad` binds the flow label, identifier and key ID
- [ ] Payload has a version and key ID, and its length is checked before opening
- [ ] Plaintext used only after the tag is verified
- [ ] One uniform error for all failures
- [ ] Keys in a secure store, never in source or logs
- [ ] Rotation and retirement plan exists
- [ ] Large data is chunked with index and final flag bound
- [ ] Failure-case tests exist: wrong key, wrong `aad`, changed byte, short payload, truncated tag, unknown version

## Platform implementations

- [Kotlin / Android](../platforms/kotlin.md)
- [Java / Spring Boot](../platforms/java-spring-boot.md)
- [Swift / iOS](../platforms/swift.md)
- [Flutter / Dart](../platforms/flutter.md)

## References

- [FIPS 197: Advanced Encryption Standard](https://csrc.nist.gov/pubs/fips/197/final)
- [NIST SP 800-38D: Galois/Counter Mode (GCM)](https://csrc.nist.gov/pubs/sp/800/38/d/final)
- [RFC 5116: An Interface and Algorithms for Authenticated Encryption](https://www.rfc-editor.org/rfc/rfc5116.html)
