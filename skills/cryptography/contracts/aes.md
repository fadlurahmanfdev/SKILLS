# Contract: AES Encrypted Payloads

What the parties that exchange AES-encrypted data MUST agree on and write down. This file is independent of any language, library or platform.

**The contract belongs to the app, not to a crypto library.** A library seals and opens with the key and the `aad` bytes it is given (see [the AES practice](../practices/aes.md)). The app owns the layout around the sealed bytes, what goes into `aad`, and the key IDs. A library MUST NOT force a label, a version byte or a key ID. Every example below uses neutral placeholders such as `<app>/v1/<flow>`. Pick your own.

## Decisions to write down

| Decision | Example (non-normative) | Constraint from the practice |
|----------|-------------------------|------------------------------|
| Suite: key size, mode, nonce size, tag size | 256-bit key, GCM, 12-byte nonce, 16-byte tag | The [suite](../practices/aes.md#suite-and-mode) |
| Payload layout | `version \| key ID \| nonce \| ciphertext \| tag` | The library output is the [sealed output](../practices/aes.md#sealed-output), nested unchanged. See [payload.md](payload.md) |
| Exact `aad` bytes, and the label per flow | Label, key ID, identifier, message ID | Both sides pass the same bytes: [encrypt](../practices/aes.md#encrypt) and [decrypt](../practices/aes.md#decrypt) |
| Message limit per key, and the rotation plan | A fixed count, rotate before it | [Nonce rules](../practices/aes.md#nonce-rules): define a limit and rotate before it |
| Size limit of one message, and the chunking rule | One limit, chunks above it | [Large data and streams](../practices/aes.md#large-data-and-streams) |
| Replay rule | Accepted message IDs kept for a window, or an increasing sequence number | [What AES does not give](../practices/aes.md#what-aes-does-not-give-you) |
| How the key reaches both sides | A key-exchange scheme or secure provisioning | [Key handling](../practices/aes.md#key-handling) |

## Payload layout

Fix one layout and keep it identical on both sides. Example (non-normative):

```text
| version (1 byte) | key ID (4 bytes) | nonce (12 bytes) | ciphertext (message length) | tag (16 bytes) |
```

- The version lets you change the suite later. The key ID lets you rotate keys.
- Header, length and key checks before the library call, and the rule that the key ID is also bound into `aad`, are in [payload.md](payload.md#design-rules).

## Binding with aad

`aad` is authenticated, not encrypted. A change to it makes decryption fail. The app builds the bytes and hands them to the library.

| Bind | Why |
|------|-----|
| Flow label and version, such as `<app>/v1/<flow>` | A payload for one flow cannot be opened in another |
| Owner or record identifier | A ciphertext cannot be moved to another record |
| Key ID and suite | The reader cannot be tricked into another key or suite |
| Message ID, counter or sequence number | Repeats, drops and reorder are detected |

- MUST use a different label per flow.
- Both sides MUST build `aad` byte-for-byte the same way. Prefix each variable-length field with its length.
- MUST define a replay rule when replay matters: store accepted message IDs for a window, or require an increasing sequence number.

## Large data and chunking

The practice forbids one message for large data and asks for chunks. The app decides how chunks are told apart:

- MUST bind the chunk index and a final-chunk flag into `aad` for every chunk, so a chunk cannot be moved, dropped or repeated, and a truncated stream is detected.
- Write the chunk size and the maximum number of chunks down.

## Encrypt flow (sender)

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

## Decrypt flow (recipient)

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

## Key lifecycle

- Give every key an ID and a lifetime, and write the key ID into the payload.
- Write down the message limit per key and the rotation plan (the rule is in the practice).
- MUST define a recovery or re-provision path for a lost key.
- MUST define how a new key is distributed: a key-exchange scheme or secure provisioning.

## Checklist

- [ ] Payload layout, `aad` bytes, labels and suite are written down
- [ ] The shared checklist passes: [payload](payload.md#checklist)
- [ ] `aad` binds the flow label, identifier and key ID, with length-prefixed fields
- [ ] A replay rule exists when replay matters
- [ ] A message limit per key and a rotation plan exist
- [ ] Large data is chunked, with the index and a final flag bound into `aad`
- [ ] Failure-case tests exist: wrong label, wrong key ID, wrong version, replayed message

## References

- [RFC 9052, Section 4.3: externally supplied data](https://www.rfc-editor.org/rfc/rfc9052.html): application data authenticated but not carried in the message, built in a defined order and identically on both sides. The same idea as the `aad` bytes above.
