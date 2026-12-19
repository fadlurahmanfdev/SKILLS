# Contract: ECDSA P-256 Signatures

What the parties that use ECDSA P-256 signatures MUST agree on and write down. This file is independent of any language, library or platform.

**The contract belongs to the app, not to a crypto library.** A library signs and verifies the bytes it is given (see [the ECDSA P-256 practice](../practices/ecdsa-p256.md)). The app owns the labels, the layouts, the IDs and the flows. A library MUST NOT build the signed message, force a label, or wrap the signature in its own payload. Every example below uses neutral placeholders such as `<app>/v1/<flow>`. Pick your own.

The signed message, the sign and verify flows, the challenge, the key lifecycle and the responses are the same as for every signature scheme. Follow the shared contracts, and write down only what is specific to P-256 below.

| Topic | Read |
|-------|------|
| Signed message, sign and verify flows, challenge-response, signed payloads | [signed-message.md](signed-message.md) |
| Single-use challenge | [challenge.md](challenge.md) |
| Enrollment, key ID, rotation, revocation | [key-registry.md](key-registry.md) |
| Header, length checks, wire encoding | [payload.md](payload.md) |

## Decisions to write down

| Decision | Example (non-normative) | Constraint from the practice |
|----------|-------------------------|------------------------------|
| Curve and hash | P-256 and SHA-256 | Fixed by the [suite](../practices/ecdsa-p256.md#suite). The sender MUST NOT choose them, and the recipient MUST NOT read them from the message |
| Public key encoding | SubjectPublicKeyInfo, or SEC 1 uncompressed | One of the encodings in the [suite](../practices/ecdsa-p256.md#suite). Every party uses the same one |
| Signature encoding | Raw `r ‖ s`, 64 bytes | One agreed encoding on the wire, strict DER if DER: [signature encoding](../practices/ecdsa-p256.md#signature-encoding) |
| Twin signature `(r, n-s)` | Accept both (default), or require the lower `s` | [Verification profile](../practices/ecdsa-p256.md#verification-profile): never depend on a signature being unique |
| Signed message or precomputed digest | The message, hashed once by the signing call (default) | [Signing](../practices/ecdsa-p256.md#signing): hash once. A digest only when this contract says so, with the same rule on both sides |
| Key protection policy | Which flows accept a software key | [Key handling](../practices/ecdsa-p256.md#key-handling): report the lower protection level |
| Signed-message layout, label per flow, size limit, freshness window | See [signed-message.md](signed-message.md#decisions-to-write-down) | The library signs the caller's bytes unchanged |

## Design rules

- A key ID names one key, one curve and one purpose.

### Public key registration

Follow [the key registry](key-registry.md): authenticated enrollment, proof of possession, per-key records, several active keys, revocation and no silent overwrite. These rules are specific to P-256:

- The recipient validates the public key (see [the verification profile](../practices/ecdsa-p256.md#verification-profile)) before it asks for proof of possession.
- The sender MUST send the protection level of the key (hardware or software) with the public key. The recipient MUST store it with the key and MUST enforce its policy on it: for example, reject a software key for a high-value flow.
- When the recipient policy requires proof that a key is in hardware, SHOULD use the platform's key attestation and verify its chain on the recipient. A self-reported level is a claim, not proof.
- MUST store, per key, these fields in addition to the shared record: curve and protection level.

## Checklist

- [ ] Curve, hash, public key encoding, signature encoding, twin-signature policy and key protection policy are written down
- [ ] The shared checklists pass: [signed message](signed-message.md#checklist), [challenge](challenge.md#checklist), [key registry](key-registry.md#checklist), [payload](payload.md#checklist)
- [ ] Enrollment records the protection level, and attestation is verified where the policy needs proof
- [ ] Failure-case tests exist: wrong label, wrong key ID, expired and replayed challenge, replayed message ID
