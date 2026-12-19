# Contract: HPKE Encrypted Requests

What the parties that exchange HPKE-encrypted messages MUST agree on and write down. This file is independent of any language, library or platform.

**The contract belongs to the app, not to a crypto library.** A library seals and opens with the `info` and `aad` bytes it is given (see [the HPKE practice](../practices/hpke.md)). The app owns the labels, the layout and the challenge flow. A library MUST NOT force a label or build `info` itself. Every example below uses neutral placeholders such as `<app>/v1/<flow>`. Pick your own.

## Decisions to write down

| Decision | Example (non-normative) | Constraint from the practice |
|----------|-------------------------|------------------------------|
| Suite and mode | Base mode, X25519, HKDF-SHA256, AES-256-GCM | The [suite](../practices/hpke.md#suite-and-mode) |
| Payload layout | `enc \| ciphertext \| tag`, with a version and key ID in front for a long-lived key | The library output is the [sealed output](../practices/hpke.md#sealed-output), nested unchanged. See [payload.md](payload.md) |
| Exact `info` and `aad` bytes, and the label per flow | `info` = `<app>/v1/<flow>`, `aad` = challenge and identifier | Both sides pass the same bytes, unchanged: [seal and open](../practices/hpke.md#seal-and-open) |
| Challenge lifetime and storage | See [challenge.md](challenge.md#decisions-to-write-down) | Replay protection is the caller's job: [what HPKE does not give](../practices/hpke.md#what-hpke-does-not-give-you) |
| Business check after decryption | The app's own check | None. It is outside HPKE |

## Payload layout

Fix one layout and keep it identical on both sides. Example (non-normative):

```text
| enc (32 bytes) | ciphertext (message length) | tag (16 bytes) |
```

Add a version byte and a key ID in front when the recipient key is long-lived or the suite may change. The envelope rules are in [payload.md](payload.md).

## Request flow (sender)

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

The sender rules (check `expires_at`, do not reuse the public key) are in [the challenge contract](challenge.md#design-rules).

## Verify flow (recipient)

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

- Steps 1 to 3, 6 and 7 follow [the challenge contract](challenge.md#design-rules). Consume the challenge even if a later step fails.
- Step 4: reject a payload shorter than `enc` + tag.
- Step 5: open with the recipient private key and the same `info` and `aad` the sender used.

## Binding with info and aad

| Parameter | Use for | Example (non-normative) |
|-----------|---------|-------------------------|
| `info` | Context fixed for the exchange: protocol label, version, flow | `<app>/v1/<flow>` |
| `aad` | Values that vary per message: challenge, identifier | `challenge \|\| identifier` |

- MUST use a different `info` per flow.
- SHOULD bind the challenge and identifier into `info` or `aad`.
- With a single-shot API, put everything in `info` and leave `aad` empty.
- Both sides MUST build `info` and `aad` byte-for-byte the same way, with length-prefixed fields.

## Responses

Follow [the challenge contract's responses](challenge.md#responses).

## Checklist

- [ ] Payload layout, `info`, `aad` and labels are written down
- [ ] The shared checklists pass: [challenge](challenge.md#checklist), [payload](payload.md#checklist)
- [ ] `info` differs per flow, and the challenge and identifier are bound in
- [ ] The business check runs after the challenge is consumed and the message is opened
- [ ] Failure-case tests exist: wrong `info`, expired and replayed challenge, challenge of another identifier

## References

- [RFC 9180, Section 8.1: auxiliary authenticated application information](https://www.rfc-editor.org/rfc/rfc9180.html): `info` and `aad` carry application context. TODO: read the body of Section 8.1 before quoting it.
- [RFC 9180, Section 9.7.3: replay protection](https://www.rfc-editor.org/rfc/rfc9180.html)
