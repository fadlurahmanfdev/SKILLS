# Contract: Signed Message

What the parties that sign and verify messages MUST agree on and write down: which bytes are signed, how they are built, and the flows that use the signature. This file is independent of any language, library or platform. It is shared by the Ed25519, ECDSA P-256 and RSA signature contracts, and by the transcript signatures of the ECDH and HKDF session flow.

**The contract belongs to the app, not to a crypto library.** A library signs and verifies the bytes it is given (see the practices for [Ed25519](../practices/ed25519.md), [ECDSA P-256](../practices/ecdsa-p256.md) and [RSA](../practices/rsa.md)). The app that signs and the app or server that verifies own everything below: the labels, the layout, the IDs and the flows. A library MUST NOT build the signed message, force a label, or wrap the signature in its own payload. Every example below uses neutral placeholders such as `<app>/v1/<flow>`. Pick your own.

## Roles

| Role | Holds | Does |
|------|-------|------|
| Sender (signer) | Private key | Builds the signed message and signs it |
| Recipient (verifier) | Registered public key only | Rebuilds the signed message and verifies the signature |

The recipient MUST NOT hold, request or accept a private key.

## Decisions to write down

| Decision | Example (non-normative) | Constraint from the practice |
|----------|-------------------------|------------------------------|
| Signed-message layout: fields and their order | `label`, `key ID`, `identifier`, `challenge or message ID`, `timestamp`, `content` | The library signs exactly the bytes it is given: [Ed25519](../practices/ed25519.md#signing), [ECDSA P-256](../practices/ecdsa-p256.md#signing), [RSA](../practices/rsa.md#sign-and-verify) |
| Label per flow | `<app>/v1/<flow>` | None. The app chooses |
| Size limit of a signed message, or the digest rule for large data | One limit for the app, a digest above it | A signing call MUST NOT take unbounded data: [Ed25519](../practices/ed25519.md#signing) |
| Freshness window and the replay-store limit | A short window, and a store kept at least that long | None. The app chooses |
| Sequence numbers, when order or completeness matters | A counter per signer | None. The app chooses |
| Which flows exist | Challenge-response, signed payload | None |
| How the signature travels | A header and the signature | See [the payload envelope](payload.md) |

## Signed message

A signature binds no context. Build the signed message so that a signature for one purpose is useless in another.

| Bind | Why |
|------|-----|
| Flow label and version, such as `<app>/v1/<flow>` | A signature for one flow cannot be replayed in another |
| Key ID | The recipient cannot be tricked into another key |
| Identifier of the signer or the record | A signature cannot be moved to another account or record |
| Challenge or message ID | One signature, one use |
| Timestamp or expiry | Old signatures expire |
| Content, or a digest of it | The signature covers what is acted on |

Fix one layout and keep it identical on both sides. Example (non-normative):

```text
| label | key ID | identifier | challenge or message ID | timestamp | content |
```

- MUST encode every field in a fixed order, and prefix each variable-length field with its length. Concatenating bare fields lets two different messages produce the same bytes.
- MUST use a different label per flow.
- The recipient MUST rebuild the message from its own state, not copy it from the sender.
- MUST sign the exact bytes the recipient will rebuild. Never sign a parsed or re-encoded form.
- Write the size limit down. For data above it, put a digest of the data in the signed message.

## Sign flow (sender)

```mermaid
sequenceDiagram
    participant A as Sender
    participant K as Signer
    A->>A: 1. build the signed message (label, key ID, identifiers, content)
    A->>K: 2. sign the message bytes with the key
    K-->>A: signature
    A->>A: 3. assemble payload (version, key ID, signature)
```

- The payload layout is the app's choice. See [the payload envelope](payload.md). The recipient checks the length and the version before it loads the key by key ID.

## Verify flow (recipient)

```mermaid
sequenceDiagram
    participant S as Sender
    participant R as Recipient
    participant D as Key registry
    S->>R: payload (+ identifier, challenge or message ID)
    R->>R: 1. check payload size, version, signature length
    R->>D: 2. load public key by identifier and key ID
    R->>R: 3. check freshness and replay state
    R->>R: 4. rebuild the signed message from own state
    R->>R: 5. verify the signature (verification profile of the scheme)
    R->>R: 6. use the content
    R-->>S: result (one uniform error on any failure)
```

1. **Check the payload:** reject a wrong version, a wrong length or an oversized message, before calling the library.
2. **Load the key:** the key MUST be registered to this identifier and be active. An unknown, revoked or retired key fails here. See [the key registry](key-registry.md).
3. **Check freshness and replay:** apply the flow's rules (flows A and B below). Consume single-use state before verifying, so concurrent requests cannot both pass.
4. **Rebuild the message** exactly as the sender built it.
5. **Verify** with the verification profile in the practice: [Ed25519](../practices/ed25519.md#verification-profile), [ECDSA P-256](../practices/ecdsa-p256.md#verification-profile), [RSA](../practices/rsa.md#sign-and-verify).
6. **Use the content only now.**

## Flow A: challenge-response (proof of key possession)

The recipient issues a short-lived, single-use challenge. The sender signs it to prove it holds the private key. Issue, consume and expiry follow [the challenge contract](challenge.md).

```mermaid
sequenceDiagram
    participant S as Sender
    participant R as Recipient
    S->>R: 1. request (identifier)
    Note over R: create challenge<br/>store it with identifier and expiry
    R->>S: 2. challenge, expires_at
    Note over S: check expiry<br/>sign label, key ID, identifier, challenge
    S->>R: 3. identifier, key ID, challenge, signature
    Note over R: load challenge, consume it atomically<br/>check expiry, load key, rebuild, verify
```

- The signed message MUST contain the challenge, the identifier and the key ID.
- Consume the challenge even if verification fails.

## Flow B: signed payload

The sender signs data that the recipient acts on later or elsewhere.

- Put a message ID and a timestamp in the signed message.
- The recipient MUST reject a timestamp outside the freshness window, and MUST reject a message ID it has already accepted.
- MUST keep accepted message IDs for at least the freshness window, and write the window and the store's size limit into the contract.
- If the order or completeness of messages matters, put a sequence number in the signed message and reject gaps and repeats.
- MUST NOT treat a valid signature as authorization on its own. Check that the signer is allowed to do this action.
- Responses and logging follow [the challenge contract](challenge.md#responses).

## Checklist

- [ ] Signed-message layout, labels, size limit and freshness window are written down
- [ ] The signed message binds label, key ID, identifier, challenge or message ID, timestamp and content, with length-prefixed fields
- [ ] A different label per flow
- [ ] The recipient rebuilds the signed message from its own state
- [ ] Challenge is single-use, expiring, bound to the identifier, and consumed atomically before verifying
- [ ] Message ID and freshness window enforced for signed payloads
- [ ] The signer is checked for authorization after verification
- [ ] Failure-case tests exist: wrong label, wrong key ID, expired and replayed challenge, replayed message ID

## References

- [RFC 9052, Section 4.4: COSE signing and verification](https://www.rfc-editor.org/rfc/rfc9052.html): the signed bytes are a structure with a context string, the protected headers, application-supplied external data and the payload.
- [RFC 9052, Section 4.3: externally supplied data](https://www.rfc-editor.org/rfc/rfc9052.html): application data must be built so that different inputs never give the same bytes, in a defined order, and identically on both sides. This is the basis of the length-prefix and fixed-order rules above.
- [RFC 8446, Section 4.4.3: TLS 1.3 CertificateVerify](https://www.rfc-editor.org/rfc/rfc8446): the signed content is padding, a context string, a separator byte and the transcript hash. The context string separates signatures made in different contexts.
- [RFC 9449, Sections 4.2 and 4.3: DPoP proofs](https://www.rfc-editor.org/rfc/rfc9449.html): a unique proof ID, a creation time checked against an acceptable window, and a server nonce. The same ideas as the message ID and freshness window of flow B. TODO: read Section 11.1 (proof replay) before citing it.
- [W3C Web Authentication Level 3, Sections 7.1 and 7.2](https://www.w3.org/TR/webauthn-3/): registration and authentication ceremonies, a challenge-response model with proof of key possession.
