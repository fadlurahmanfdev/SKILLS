# AES: Symmetric Encryption

Best practice for encrypting data with AES in an authenticated mode ([NIST SP 800-38D](https://csrc.nist.gov/pubs/sp/800/38/d/final), [RFC 5116](https://www.rfc-editor.org/rfc/rfc5116.html)). This file is independent of any language, library or platform. For platform notes, see the files in `../platforms/`.

This file has two parts. [Flow](#flow-the-library-implements) is what a library implements. [Best practice](#best-practice-the-app-follows-to-use-the-flow) is what the app decides and does to use it. The library encrypts and decrypts with the `aad` bytes it is given. What goes into them is the app's decision.

Both sides hold the same key. AES does not distribute keys: agree on one with a key-exchange scheme (for example [HPKE](hpke.md)) or provision it securely.

## Flow (the library implements)

The steps and checks a library implements. They are the same in every app.

### Suite and mode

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

### Sealed output

The cryptographic output is the nonce, the ciphertext and the tag:

```text
| nonce (12 bytes) | ciphertext (message length) | tag (16 bytes) |
```

- The nonce is not secret. Send it with the ciphertext.
- A library SHOULD return this form and accept it back, without a version byte, key ID or label. Anything the app adds around it is part of the [payload layout](#payload-layout).
- The output length shows the message length. Pad the message if the length is sensitive.

### Encrypt

- MUST use a new nonce for every message. Reuse under one key breaks confidentiality and authenticity.
- MUST authenticate the `aad` bytes the caller passes, unchanged. A library MUST NOT add to them or build them.
- MUST reject a key that is not 256 bits.
- MUST wipe plaintext buffers after use, where the platform allows it.

### Decrypt

- MUST reject an input shorter than nonce + tag before calling the library.
- MUST NOT use plaintext before the tag is verified.
- MUST open with the same `aad` bytes that were used to seal.

### Nonce rules

| Strategy | Use when | Watch for |
|----------|----------|-----------|
| Random 96-bit | Many messages, simple design | Collision risk grows after about 2^32 messages per key (NIST SP 800-38D, Section 8.3). Rotate before that. |
| Counter | One writer, durable state | A reset after restart, restore or clone repeats nonces |

- MUST generate random nonces from a cryptographically secure source.
- If the key store or the library creates the nonce, MUST read it from the encrypt output and send it with the ciphertext. MUST NOT supply your own.
- MUST NOT share a key and a counter across devices or processes.
- MUST define a message limit per key and rotate before it. A library cannot count messages for the caller: say so in its documentation.

### Large data and streams

- MUST NOT encrypt a large file as one message (GCM is limited to about 64 GiB per message).
- Split into chunks, each with its own nonce.
- Use a vetted streaming construction instead of building your own.
- How chunks are ordered and how the last chunk is marked is the app's choice: see [large data and chunking](#large-data-and-chunking).

### Encrypt flow (sender)

```mermaid
sequenceDiagram
    participant A as App
    participant K as Key store
    participant L as Cipher
    A->>K: 1. get key (by key ID)
    A->>A: 2. build aad (label, key ID, identifiers, version)
    A->>L: 3. seal plaintext with key and aad
    L-->>A: nonce, ciphertext, tag
    A->>A: 4. assemble payload (version, key ID, nonce, ciphertext, tag)
```

### Decrypt flow (recipient)

```mermaid
sequenceDiagram
    participant S as Sender
    participant R as App
    participant K as Key store
    participant L as Cipher
    S->>R: payload
    R->>R: 1. check payload length and version
    R->>K: 2. load key by key ID
    R->>R: 3. rebuild aad from own state
    R->>L: 4. open with key and aad
    R->>R: 5. use plaintext, then wipe it
    R-->>S: result (one uniform error on any failure)
```

### Errors

- Any open failure (bad length, wrong key, wrong `aad`, changed byte) MUST end in the same error and the same response. Do not say which check failed.
- A decrypt failure is a hard failure. Never return partial plaintext.
- Log the event without keys, plaintext or ciphertext.

## Best practice (the app follows to use the flow)

What the app decides and does to use the flow safely. The library takes the bytes chosen here from the caller and MUST NOT choose them. Examples are non-normative: each app picks its own values.

### Decisions to write down

| Decision | Example (non-normative) | Constraint from the flow |
|----------|-------------------------|------------------------------|
| Suite: key size, mode, nonce size, tag size | 256-bit key, GCM, 12-byte nonce, 16-byte tag | The [suite](#suite-and-mode) |
| Payload layout | `version \| key ID \| nonce \| ciphertext \| tag` | The library output is the [sealed output](#sealed-output), nested unchanged. See [payload.md](payload.md) |
| Exact `aad` bytes, and the label per flow | Label, key ID, identifier, message ID | Both sides pass the same bytes: [encrypt](#encrypt) and [decrypt](#decrypt) |
| Message limit per key, and the rotation plan | A fixed count, rotate before it | [Nonce rules](#nonce-rules): define a limit and rotate before it |
| Size limit of one message, and the chunking rule | One limit, chunks above it | [Large data and streams](#large-data-and-streams) |
| Replay rule | Accepted message IDs kept for a window, or an increasing sequence number | [What AES does not give](#what-aes-does-not-give-you) |
| How the key reaches both sides | A key-exchange scheme or secure provisioning | [Key handling](#key-handling) |

### Payload layout

Fix one layout and keep it identical on both sides. Example (non-normative):

```text
| version (1 byte) | key ID (4 bytes) | nonce (12 bytes) | ciphertext (message length) | tag (16 bytes) |
```

- The version lets you change the suite later. The key ID lets you rotate keys.
- Header, length and key checks before the library call, and the rule that the key ID is also bound into `aad`, are in [payload.md](payload.md#design-rules).

### Binding with aad

`aad` is authenticated, not encrypted. A change to it makes decryption fail. The app builds the bytes and hands them to the library.

| Bind | Why |
|------|-----|
| Flow label and version, such as `<app>/v1/<flow>` | A payload for one flow cannot be opened in another |
| Owner or record identifier | A ciphertext cannot be moved to another record |
| Key ID and suite | The reader cannot be tricked into another key or suite |
| Message ID, counter or sequence number | Repeats, drops and reorder are detected |

- MUST use a different label per flow.
- Both sides MUST build `aad` byte-for-byte the same way. Prefix each variable-length field with its length.
- MUST define a replay rule when replay matters (see the decisions table).

### Large data and chunking

The practice forbids one message for large data and asks for chunks. The app decides how chunks are told apart:

- MUST bind the chunk index and a final-chunk flag into `aad` for every chunk, so a chunk cannot be moved, dropped or repeated, and a truncated stream is detected.
- Write the chunk size and the maximum number of chunks down.

### Key handling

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

### What AES does not give you

Each of these is the caller's job. The decisions and rules above say how.

| Property | Consequence |
|----------|-------------|
| No sender identity | Anyone with the key can create a valid message. Use a key per party, or sign |
| No replay protection | The caller defines a replay rule and rejects repeats |
| No ordering or completeness | The caller defines an ordering rule and rejects gaps and repeats |
| No length hiding | Pad when length is sensitive |

### Key lifecycle

- Give every key an ID and a lifetime, and write the key ID into the payload.
- MUST define a recovery or re-provision path for a lost key. The message limit, rotation plan and key distribution are decisions in the table above.

## Checklist

### Library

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

### App

- [ ] Payload layout, `aad` bytes, labels and suite are written down
- [ ] The shared checklist passes: [payload](payload.md#checklist)
- [ ] `aad` binds the flow label, identifier and key ID, with length-prefixed fields
- [ ] A replay rule exists when replay matters
- [ ] A message limit per key and a rotation plan exist
- [ ] Large data is chunked, with the index and a final flag bound into `aad`
- [ ] Failure-case tests exist: wrong label, wrong key ID, wrong version, replayed message

## Platform implementations

- [Kotlin / Android](../platforms/kotlin.md)
- [Java / Spring Boot](../platforms/java-spring-boot.md)
- [Swift / iOS](../platforms/swift.md)
- [Flutter / Dart](../platforms/flutter.md)

## References

- [FIPS 197: Advanced Encryption Standard](https://csrc.nist.gov/pubs/fips/197/final)
- [NIST SP 800-38D: Galois/Counter Mode (GCM)](https://csrc.nist.gov/pubs/sp/800/38/d/final)
- [RFC 5116: An Interface and Algorithms for Authenticated Encryption](https://www.rfc-editor.org/rfc/rfc5116.html)
- [RFC 9052, Section 4.3: externally supplied data](https://www.rfc-editor.org/rfc/rfc9052.html): application data authenticated but not carried in the message, built in a defined order and identically on both sides. The same idea as the `aad` bytes above.
