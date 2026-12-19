# Contract: HPKE Encrypted Requests

What the parties that exchange HPKE-encrypted messages MUST agree on and write down. This file is independent of any language, library or platform.

**The contract belongs to the app, not to a crypto library.** A library seals and opens with the `info` and `aad` bytes it is given (see [the HPKE practice](../practices/hpke.md)). The app owns the labels, the layout and the challenge flow. A library MUST NOT force a label or build `info` itself. Every example below uses neutral placeholders such as `<app>/v1/<flow>`. Pick your own.

## Decisions to write down

- The suite and mode (see [the practice](../practices/hpke.md#suite-and-mode)).
- The payload layout.
- The exact `info` and `aad` bytes, and the label per flow.
- The challenge lifetime and how it is stored.
- The business check that follows decryption.

## Payload layout

Fix one layout and keep it identical on both sides, for example:

```text
| enc (32 bytes) | ciphertext (message length) | tag (16 bytes) |
```

Add a version byte and a key ID in front when the recipient key is long-lived or the suite may change.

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

- MUST check `expires_at` locally and fail early.
- MUST NOT reuse a recipient public key beyond the challenge it came with.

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
    R->>R: 7. apply the business check (constant-time compare / hash verify)
    R-->>S: result (one uniform error on any failure)
```

1. **Load and bind:** the challenge MUST exist and belong to the claimed identifier.
2. **Consume atomically:** proceed only if exactly one record changed, so concurrent requests cannot both pass. Consume even if a later step fails.
3. **Check expiry** after consuming, so an expired challenge is also gone.
4. **Check the payload:** reject it if shorter than `enc` + tag.
5. **Open** with the recipient private key and the same `info` and `aad` the sender used.
6. **Delete the private key** once the challenge is consumed or expired. Delete expired ones on a schedule.
7. **Business check last:** compare secrets in constant time, or verify against a password hash. MUST NOT store a received password in plain text.

## Binding with info and aad

| Parameter | Use for | Example |
|-----------|---------|---------|
| `info` | Context fixed for the exchange: protocol label, version, flow | `<app>/v1/<flow>` |
| `aad` | Values that vary per message: challenge, identifier | `challenge || identifier` |

- MUST use a different `info` per flow.
- SHOULD bind the challenge and identifier into `info` or `aad`.
- With a single-shot API, put everything in `info` and leave `aad` empty.
- Both sides MUST build `info` and `aad` byte-for-byte the same way, with length-prefixed fields.

## Responses

- Use one response for unknown identifier and wrong secret, so callers cannot enumerate accounts.
- MUST NOT log the challenge value.

## Checklist

- [ ] Payload layout, `info`, `aad` and labels are written down
- [ ] Challenge is single-use, expiring, bound to the identifier, and consumed atomically before decrypting
- [ ] `info` differs per flow, and the challenge and identifier are bound in
- [ ] Private key deleted after use or expiry; expired ones cleaned on a schedule
- [ ] One response for unknown identifier and wrong secret
- [ ] Failure-case tests exist: wrong `info`, expired and replayed challenge, challenge of another identifier
