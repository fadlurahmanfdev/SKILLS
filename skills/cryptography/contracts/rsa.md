# Contract: RSA Payloads and Signatures

What the parties that use RSA MUST agree on and write down. This file is independent of any language, library or platform.

**The contract belongs to the app, not to a crypto library.** A library wraps, unwraps, signs and verifies the bytes it is given (see [the RSA practice](../practices/rsa.md)). The app owns the payload layout, the `aad` and signed-message contents, the labels and the flows. A library MUST NOT force a label or wrap the output in its own payload. Every example below uses neutral placeholders such as `<app>/v1/<flow>`. Pick your own.

## Decisions to write down

- The modulus size policy, and which fallback is allowed per flow (default: hardware 2048 for a high-value key, software 3072 otherwise).
- The OAEP hash, the MGF1 hash and the PSS salt length. Record the pair the key stores actually use.
- Whether a legacy PKCS#1 v1.5 peer is accepted, and for which flow (verify only, never sign).
- The payload layout, the `aad` bytes and the signed-message layout.
- The size limits and the freshness window.
- The key lifecycle: key ID, rotation, revocation, re-provisioning.

## Payload layout

Fix one layout and keep it identical on both sides, for example:

```text
| version (1 byte) | key ID | wrapped key (modulus length) | AES payload |
```

- Bind context into the AES `aad` (flow label, key ID, identifiers), as in [AES binding](aes.md#binding-with-aad).
- Version the suite in the payload so it can be replaced later.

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

The signed message, its label, canonical bytes, the challenge-response flow, the signed-payload flow and key enrollment are the same as for Ed25519. Follow [the signed message](ed25519.md#signed-message), [flow A](ed25519.md#flow-a-challenge-response-proof-of-key-possession), [flow B](ed25519.md#flow-b-signed-payload) and [public key registration](ed25519.md#public-key-registration). Only these rules are specific to RSA:

- Record the real key size and protection level (hardware or software) in the key metadata, and send both at enrollment, so the recipient can enforce its policy.
- The recipient MUST enforce a size range of 2048 to 4096 bits when it registers a key.
- Register a signing key through an authenticated enrollment with proof of possession.

## Public keys

- Give every public key a key ID. Send the key ID in every payload.
- Fetch the recipient public key over an authenticated channel, or pin it.

## Key lifecycle

- Give every key an ID and a lifetime. On rotation, the new key encrypts and signs, and the old key only decrypts or verifies until it is retired. Revoke at once if a key may be exposed.
- MUST define a re-provisioning path for a lost or invalidated private key.

## Responses

- Rate-limit and alert on repeated failures per source.
- Log the event with the key ID only.

## Checklist

- [ ] Suite, hashes, MGF1 pair, salt length and payload layout are written down
- [ ] Fallback policy per flow is written down, and the real size and protection level reach the recipient
- [ ] Context is bound in the AES `aad`
- [ ] Key ID, rotation, revocation and a re-provisioning path exist
- [ ] Enrollment is authenticated and requires proof of possession
- [ ] Failure-case tests exist: wrong key ID, wrong AES `aad`, replayed challenge
