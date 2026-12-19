# Contract: RSA Payloads and Signatures

What the parties that use RSA MUST agree on and write down. This file is independent of any language, library or platform.

**The contract belongs to the app, not to a crypto library.** A library wraps, unwraps, signs and verifies the bytes it is given (see [the RSA practice](../practices/rsa.md)). The app owns the payload layout, the `aad` and signed-message contents, the labels and the flows. A library MUST NOT force a label or wrap the output in its own payload. Every example below uses neutral placeholders such as `<app>/v1/<flow>`. Pick your own.

## Decisions to write down

| Decision | Example (non-normative) | Constraint from the practice |
|----------|-------------------------|------------------------------|
| Modulus size policy, and which fallback is allowed per flow | Hardware 2048 for a high-value key, software 3072 otherwise | The fallback order and the 2048-bit floor: [key size and fallback](../practices/rsa.md#key-size-and-fallback) |
| OAEP hash, MGF1 hash and PSS salt length | The pair the key stores actually use | Fixed in advance, never read from the message: [suite](../practices/rsa.md#suite) |
| Whether a legacy PKCS#1 v1.5 peer is accepted, and for which flow | Verify only, never sign | [Suite](../practices/rsa.md#suite): a separate, labelled path that never signs |
| Payload layout, `aad` bytes and signed-message layout | See below and [signed-message.md](signed-message.md#decisions-to-write-down) | The library wraps and signs the caller's bytes unchanged. See [payload.md](payload.md) |
| Size limits and freshness window | One limit, a short window | OAEP input limit: [encrypt the key, not the data](../practices/rsa.md#encrypt-the-key-not-the-data) |
| Key lifecycle | Key ID, rotation, revocation, re-provisioning | See [key-registry.md](key-registry.md#decisions-to-write-down) |

## Payload layout

Fix one layout and keep it identical on both sides. Example (non-normative):

```text
| version (1 byte) | key ID | wrapped key (modulus length) | AES payload |
```

- Bind context into the AES `aad` (flow label, key ID, identifiers), as in [AES binding](aes.md#binding-with-aad).
- The envelope rules are in [payload.md](payload.md).

## Encrypt flow (sender)

```mermaid
sequenceDiagram
    participant S as Sender
    participant R as Recipient
    S->>R: 1. get public key (by key ID)
    S->>S: 2. validate key (encoding, size range, exponent) and expiry
    S->>S: 3. generate fresh symmetric key
    S->>S: 4. encrypt data with it (AES, aad built by the app)
    S->>S: 5. wrap the symmetric key with OAEP
    S->>S: 6. assemble payload, wipe key and plaintext
    S->>R: 7. payload
```

## Decrypt flow (recipient)

```mermaid
sequenceDiagram
    participant S as Sender
    participant R as Recipient
    participant K as Key store
    S->>R: payload
    R->>R: 1. check payload length and version
    R->>K: 2. load private key by key ID
    R->>R: 3. unwrap the key with OAEP
    R->>R: 4. check the unwrapped key length (32 bytes)
    R->>R: 5. decrypt the data (AES, same aad)
    R->>R: 6. use plaintext, then wipe it
    R-->>S: result (one uniform error on any failure)
```

## Sign and verify

The signed message, its label, canonical bytes, the challenge-response flow, the signed-payload flow and key enrollment are the same as for every signature scheme. Follow [signed-message.md](signed-message.md) and [key-registry.md](key-registry.md). Only these rules are specific to RSA:

- Record the real key size and protection level (hardware or software) in the key metadata, and send both at enrollment, so the recipient can enforce its policy.
- The recipient checks the key size range from [the practice](../practices/rsa.md#key-size-and-fallback) when it registers a key.

## Key lifecycle

- On rotation, the new key encrypts and signs, and the old key only decrypts or verifies until it is retired. See [key-registry.md](key-registry.md#design-rules).
- MUST define a re-provisioning path for a lost or invalidated private key.

## Responses

Follow [the challenge contract's responses](challenge.md#responses): one response for every failure, the key ID only in logs, and rate-limiting with an alert on repeated failures per source. RSA decryption is the oracle boundary described in [the practice](../practices/rsa.md#unwrap).

## Checklist

- [ ] Suite, hashes, MGF1 pair, salt length and payload layout are written down
- [ ] The shared checklists pass: [payload](payload.md#checklist), [signed message](signed-message.md#checklist), [key registry](key-registry.md#checklist)
- [ ] Fallback policy per flow is written down, and the real size and protection level reach the recipient
- [ ] Context is bound in the AES `aad`
- [ ] Key ID, rotation, revocation and a re-provisioning path exist
- [ ] Failure-case tests exist: wrong key ID, wrong AES `aad`, replayed challenge
