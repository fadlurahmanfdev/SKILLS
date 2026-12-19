# Contract: ECDH and HKDF Key Agreement

What the parties that agree on a key with ECDH and HKDF MUST agree on and write down. This file is independent of any language, library or platform.

**The contract belongs to the app, not to a crypto library.** A library agrees and derives with the salt and `info` bytes it is given (see [the ECDH and HKDF practice](../practices/ecdh-hkdf.md)). The app owns the labels, the `info` layout, the wire encodings and the exchange flows. A library MUST NOT force a label or build `info` itself. Every example below uses neutral placeholders such as `<app>/v1/<flow>`. Pick your own.

## Decisions to write down

- The curve, the KDF and the suite version (see [the practice](../practices/ecdh-hkdf.md#suite)). The sender MUST NOT choose them, and the recipient MUST NOT read them from the message.
- The public key encodings on the wire and inside `info`.
- The salt, the `info` layout, the label per flow and the purpose per key.
- The flow: one-shot exchange or authenticated session.
- How each party is authenticated.
- The message limit and the lifetime per derived key.
- One end-to-end test vector: fixed test keys, `info` and the expected derived key. Every implementation MUST pass it.

## Public key encodings

| Use | X25519 | P-256 |
|-----|--------|-------|
| Public key in a payload | Raw 32 bytes | SEC 1 uncompressed, 65 bytes, first byte `0x04` |
| Registered or long-lived key | Raw 32 bytes, or SubjectPublicKeyInfo ([RFC 8410](https://www.rfc-editor.org/rfc/rfc8410)) when the contract names it | SubjectPublicKeyInfo DER ([RFC 5480](https://www.rfc-editor.org/rfc/rfc5480)) |
| Public key inside `info` | Raw 32 bytes | SEC 1 uncompressed, 65 bytes |

- Every party MUST use the contract encoding on the wire. Convert at the edge of each component, once, and nowhere else.
- MUST put public keys into `info` in the canonical form of the last row, whatever the wire encoding. Two parties that encode the same key differently derive different keys.

## Salt and info

- Salt: one fixed, non-secret value from the contract, such as the flow label. An empty salt only when the contract says so.

`info` layout, fixed in the contract and built byte-for-byte the same by both sides:

```text
| label | sender public key | recipient public key | identifier | challenge | purpose |
|-------|-------------------|----------------------|------------|-----------|---------|
```

- MUST prefix every field with its length. Bare concatenation lets two different inputs produce the same bytes.
- `label` is `<app>/v1/<flow>`. MUST use a different label per flow.
- Public keys are in role order (sender, then recipient), never sorted by value.
- `purpose` names the key: for example `encrypt sender-to-recipient` and `encrypt recipient-to-sender`. MUST use a different `purpose` for every key.
- Both sides MUST build the salt and `info` from their own state, not from fields the other side supplied.

## Authentication

Agreement authenticates no one. A derived key proves only that both sides share it.

- The sender MUST obtain the recipient public key over an authenticated channel, or verify a signature on it with a registered or pinned recipient signing key.
- The recipient MUST authenticate the sender separately: a signature over the transcript with a registered signing key (see [the Ed25519 contract](ed25519.md#signed-message) or [the ECDSA P-256 contract](ecdsa-p256.md)), or an authenticated step inside the encrypted channel.
- A signed transcript MUST include the label, both public keys, the identifier and the challenge, with length-prefixed fields.
- Key confirmation comes from the first message that opens under the derived key. For the sender to know the recipient derived the same key, the recipient MUST return a message sealed under the other direction key.
- MUST NOT resume or cache a derived key across exchanges unless the contract defines it.

## Flow A: one-shot exchange

The recipient issues a short-lived, single-use challenge with a public key. The sender agrees against it with a fresh ephemeral key.

```mermaid
sequenceDiagram
    participant S as Sender
    participant R as Recipient
    S->>R: 1. request (identifier)
    Note over R: create key pair for this request<br/>store private key, challenge, expiry
    R->>S: 2. challenge, recipient public key, expires_at
    Note over S: validate key and expiry<br/>create ephemeral key pair<br/>agree, derive, encrypt with info
    S->>R: 3. challenge, identifier, sender public key, payload
    Note over R: consume challenge, validate key<br/>agree, derive, open, delete private key
```

- Sender: MUST check `expires_at` before use. MUST NOT reuse a recipient public key beyond the challenge it came with.
- Recipient: MUST follow the order of the [HPKE verify flow](hpke.md#verify-flow-recipient): load and bind the challenge to the identifier, consume it atomically, check expiry, check the payload, then agree, derive and open. MUST delete the recipient private key once the challenge is consumed or expired.
- MUST check the payload length and format before the agreement.

## Flow B: authenticated session

Use it when both directions need keys and the exchange must be forward secret and authenticated.

```mermaid
sequenceDiagram
    participant S as Sender
    participant R as Recipient
    R->>S: 1. challenge, expires_at
    Note over S: create ephemeral key pair
    S->>R: 2. identifier, challenge, sender public key, signature over transcript
    Note over R: consume challenge, verify signature<br/>validate key, create ephemeral key pair<br/>agree, derive both direction keys
    R->>S: 3. recipient public key, signature over transcript, confirmation sealed under recipient-to-sender key
    Note over S: verify signature, validate key<br/>agree, derive, open confirmation
```

- Both parties MUST use ephemeral keys, and both MUST destroy the private keys once the keys are derived.
- Both signatures MUST cover both public keys and the challenge. Each party verifies with a registered or pinned key, never with a key from the message.
- Registration of signing keys follows [public key registration](ed25519.md#public-key-registration).
- The session ends with the key lifetime. A new session needs a new exchange.

## Key lifecycle

- A long-lived recipient key needs a key ID in the payload and a rotation plan.
- Version the suite in the payload so it can be replaced later.
- MUST define a new-exchange path for a lost or invalidated key.

## Responses

- Use one response for unknown identifier and wrong key, so callers cannot enumerate accounts.
- MUST NOT log challenges. Log the event with the key ID only.

## Checklist

- [ ] Curve, KDF, version, encodings, salt, `info` layout, labels and purposes are written down
- [ ] One end-to-end test vector passes in every implementation
- [ ] Each key has its own `info` with length-prefixed fields, role-ordered public keys in canonical form, and a distinct `purpose`
- [ ] The recipient key is authenticated, and the sender is authenticated separately
- [ ] The derived key has a message limit and a lifetime
- [ ] Challenge is single-use, expiring, bound to the identifier, and consumed atomically before the agreement
- [ ] Both sides build salt and `info` from their own state
- [ ] Failure-case tests exist: wrong salt, wrong `info`, swapped roles, expired and replayed challenge
