# HPKE: Hybrid Public Key Encryption

Best practice for encrypting a message to a recipient's public key with HPKE ([RFC 9180](https://www.rfc-editor.org/rfc/rfc9180.html)). This file is independent of any language, library or platform. For platform notes, see the files in `../platforms/`.

This file has two parts. [Flow](#flow-the-library-implements) is what a library implements. [Best practice](#best-practice-the-app-follows-to-use-the-flow) is what the app decides and does to use it. The library seals and opens with the `info` and `aad` bytes it is given. What goes into them is the app's decision.

Only the holder of the recipient private key can decrypt. The sender needs only the recipient public key.

## Flow (the library implements)

The steps and checks a library implements. They are the same in every app.

### Suite and mode

| Item | Choice | RFC 9180 identifier |
|------|--------|---------------------|
| Mode | Base | `0x00` |
| KEM | DHKEM(X25519, HKDF-SHA256) | `0x0020` |
| KDF | HKDF-SHA256 | `0x0001` |
| AEAD | AES-256-GCM | `0x0002` |

Sizes for this suite: `enc` is 32 bytes, the GCM tag is 16 bytes.

- MUST use a vetted HPKE implementation. Never build the scheme from raw primitives.
- Base mode does not authenticate the sender. Authenticate the sender separately.

### Sealed output

The cryptographic output is the encapsulated key, the ciphertext and the tag:

```text
| enc (32 bytes) | ciphertext (message length) | tag (16 bytes) |
```

A library SHOULD return and accept this form without adding a version or a label. Anything the app adds around it is part of the [payload layout](#payload-layout). The output length shows the message length. Pad the message if the length is sensitive.

### Seal and open

- MUST validate the recipient public key (length and encoding) before use (RFC 9180, Section 7.1.4).
- MUST use a fresh ephemeral key for every message. Never reuse `enc`, a context or a nonce.
- MUST pass `info` and `aad` exactly as the caller supplies them. A library MUST NOT add to them or build them. Both sides MUST use the same bytes.
- MUST reject an input shorter than `enc` + tag before opening.
- MUST wipe plaintext buffers after use, where the platform allows it.

`info` and `aad` are authenticated, not encrypted (RFC 9180, Section 8.1). What goes in them is the app's decision: see [binding with info and aad](#binding-with-info-and-aad).

### Request flow (sender)

The recipient issues a short-lived, single-use challenge together with a public key. The sender encrypts to that key.

```mermaid
sequenceDiagram
    participant S as Sender
    participant R as Recipient
    S->>R: 1. request (identifier)
    Note over R: create key pair for this request<br/>store private key, challenge, expiry
    R->>S: 2. challenge, recipient public key, expires_at
    Note over S: check key length and expiry<br/>build info and aad<br/>encrypt with a fresh ephemeral key
    S->>R: 3. challenge, identifier, payload
```

The sender rules (check `expires_at`, do not reuse the public key) are in [the challenge flow](challenge.md#design-rules).

### Verify flow (recipient)

Do the cheap, state-changing checks first, and consume the challenge before decrypting.

```mermaid
sequenceDiagram
    participant S as Sender
    participant R as Recipient
    S->>R: payload + challenge + identifier
    R->>R: 1. load challenge, check it belongs to the identifier
    R->>R: 2. consume the challenge atomically (single use)
    R->>R: 3. check expiry
    R->>R: 4. check payload length and format
    R->>R: 5. open with private key, info and aad
    R->>R: 6. delete the private key
    R->>R: 7. apply the business check
    R-->>S: result (one uniform error on any failure)
```

- Steps 1 to 3, 6 and 7 follow [the challenge flow](challenge.md#design-rules). Consume the challenge even if a later step fails.
- Step 4: reject a payload shorter than `enc` + tag.
- Step 5: open with the recipient private key and the same `info` and `aad` the sender used.

### Errors

- Any open failure (bad length, wrong key, wrong `info` or `aad`, changed byte) MUST end in the same error and the same response.
- A decrypt failure is a hard failure. Never return partial plaintext.
- MUST NOT log keys, plaintext or ciphertext, even in debug builds you may ship.

## Best practice (the app follows to use the flow)

What the app decides and does to use the flow safely. The library takes the bytes chosen here from the caller and MUST NOT choose them. Examples are non-normative: each app picks its own values.

### Decisions to write down

| Decision | Example (non-normative) | Constraint from the flow |
|----------|-------------------------|------------------------------|
| Suite and mode | Base mode, X25519, HKDF-SHA256, AES-256-GCM | The [suite](#suite-and-mode) |
| Payload layout | `enc \| ciphertext \| tag`, with a version and key ID in front for a long-lived key | The library output is the [sealed output](#sealed-output), nested unchanged. See [payload.md](payload.md) |
| Exact `info` and `aad` bytes, and the label per flow | `info` = `<app>/v1/<flow>`, `aad` = challenge and identifier | Both sides pass the same bytes, unchanged: [seal and open](#seal-and-open) |
| Challenge lifetime and storage | See [challenge.md](challenge.md#decisions-to-write-down) | Replay protection is the caller's job: [what HPKE does not give](#what-hpke-does-not-give-you) |
| Business check after decryption | The app's own check | None. It is outside HPKE |

### Payload layout

Fix one layout and keep it identical on both sides. Example (non-normative):

```text
| enc (32 bytes) | ciphertext (message length) | tag (16 bytes) |
```

Add a version byte and a key ID in front when the recipient key is long-lived or the suite may change. The envelope rules are in [payload.md](payload.md).

### Binding with info and aad

| Parameter | Use for | Example (non-normative) |
|-----------|---------|-------------------------|
| `info` | Context fixed for the exchange: protocol label, version, flow | `<app>/v1/<flow>` |
| `aad` | Values that vary per message: challenge, identifier | `challenge \|\| identifier` |

- MUST use a different `info` per flow.
- SHOULD bind the challenge and identifier into `info` or `aad`.
- With a single-shot API, put everything in `info` and leave `aad` empty.
- Both sides MUST build `info` and `aad` byte-for-byte the same way, with length-prefixed fields.

### What HPKE does not give you

| Property | Consequence |
|----------|-------------|
| No replay protection (Section 9.7.3) | The caller enforces it, for example with a single-use challenge and expiry |
| No sender authentication in base mode | The caller authenticates the sender separately, or uses an authenticated mode |
| Not forward secret to recipient compromise (Section 9.7.4) | Keep recipient keys short-lived and delete them after use |
| No length hiding (Section 9.7.6) | Pad when length is sensitive |

### Key handling

- MUST NOT log or send the recipient private key, or keep it longer than needed.
- Prefer a one-time key pair per exchange. A long-lived recipient key needs a rotation plan.
- For X25519, the recipient MUST abort if the Diffie-Hellman result is all zeros (RFC 9180, Section 7.1.4).
- Keep any stored key in a platform secure store when one exists.

## Checklist

### Library

- [ ] The implementation is vetted
- [ ] The library uses the caller's `info` and `aad` unchanged and adds no label or layout
- [ ] Recipient public key is validated before use
- [ ] Fresh ephemeral key for every message
- [ ] Input length is checked before opening
- [ ] An all-zero X25519 result aborts
- [ ] One uniform error for all failures
- [ ] No keys, plaintext or ciphertext in logs
- [ ] Failure-case tests exist: wrong key, wrong `info`, wrong `aad`, changed byte, short input

### App

- [ ] Payload layout, `info`, `aad` and labels are written down
- [ ] The shared checklists pass: [challenge](challenge.md#checklist), [payload](payload.md#checklist)
- [ ] `info` differs per flow, and the challenge and identifier are bound in
- [ ] The business check runs after the challenge is consumed and the message is opened
- [ ] Failure-case tests exist: wrong `info`, expired and replayed challenge, challenge of another identifier

## Platform implementations

- [Kotlin / Android](../platforms/kotlin.md)
- [Java / Spring Boot](../platforms/java-spring-boot.md)
- [Swift / iOS](../platforms/swift.md)
- [Flutter / Dart](../platforms/flutter.md)

## References

- [RFC 9180: Hybrid Public Key Encryption](https://www.rfc-editor.org/rfc/rfc9180.html)
- [RFC 9180, Section 8.1: auxiliary authenticated application information](https://www.rfc-editor.org/rfc/rfc9180.html): `info` and `aad` carry application context. TODO: read the body of Section 8.1 before quoting it.
- [RFC 9180, Section 9.7.3: replay protection](https://www.rfc-editor.org/rfc/rfc9180.html)
