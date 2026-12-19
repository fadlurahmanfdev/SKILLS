# Contract: AES Encrypted Payloads

What the parties that exchange AES-encrypted data MUST agree on and write down. This file is independent of any language, library or platform.

**The contract belongs to the app, not to a crypto library.** A library seals and opens with the key and the `aad` bytes it is given (see [the AES practice](../practices/aes.md)). The app owns the layout around the sealed bytes, what goes into `aad`, and the key IDs. A library MUST NOT force a label, a version byte or a key ID. Every example below uses neutral placeholders such as `<app>/v1/<flow>`. Pick your own.

## Decisions to write down

- The suite: key size, mode, nonce size, tag size (see [the practice](../practices/aes.md#suite-and-mode)).
- The payload layout.
- The exact `aad` bytes.
- The message limit per key, and the rotation plan.
- The size limit of one message, and the chunking rule for larger data.
- How the key reaches both sides.

## Payload layout

Fix one layout and keep it identical on both sides, for example:

```text
| version (1 byte) | key ID (4 bytes) | nonce (12 bytes) | ciphertext (message length) | tag (16 bytes) |
```

- The version lets you change the suite later. The key ID lets you rotate keys.
- MUST reject a payload shorter than the header + nonce + tag, an unknown version, or an unknown or retired key, before calling the library.
- Both sides MUST read the key ID from the payload only to find the key, and MUST also bind it into `aad` so it cannot be swapped.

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
- MUST define a message limit per key and rotate before it.
- MUST define a recovery or re-provision path for a lost key.
- MUST define how a new key is distributed: a key-exchange scheme or secure provisioning.

## Checklist

- [ ] Payload layout, `aad` bytes, labels and suite are written down
- [ ] `aad` binds the flow label, identifier and key ID, with length-prefixed fields
- [ ] Payload has a version and key ID, and its length is checked before opening
- [ ] A replay rule exists when replay matters
- [ ] A message limit per key and a rotation plan exist
- [ ] Large data is chunked with index and final flag bound
- [ ] Failure-case tests exist: wrong label, wrong key ID, wrong version, replayed message
