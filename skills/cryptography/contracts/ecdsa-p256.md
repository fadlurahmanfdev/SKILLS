# Contract: ECDSA P-256 Signatures

What the parties that use ECDSA P-256 signatures MUST agree on and write down. This file is independent of any language, library or platform.

**The contract belongs to the app, not to a crypto library.** A library signs and verifies the bytes it is given (see [the ECDSA P-256 practice](../practices/ecdsa-p256.md)). The app owns the labels, the layouts, the IDs and the flows. A library MUST NOT build the signed message, force a label, or wrap the signature in its own payload. Every example below uses neutral placeholders such as `<app>/v1/<flow>`. Pick your own.

The signed message, the sign and verify flows, flows A and B, the key lifecycle and the responses are the same as for Ed25519. Follow [the Ed25519 contract](ed25519.md): [signed message](ed25519.md#signed-message), [sign flow](ed25519.md#sign-flow-sender), [verify flow](ed25519.md#verify-flow-recipient), [flow A](ed25519.md#flow-a-challenge-response-proof-of-key-possession), [flow B](ed25519.md#flow-b-signed-payload), [key lifecycle](ed25519.md#key-lifecycle) and [responses](ed25519.md#responses). Only the rules below are specific to P-256.

## Decisions to write down

- The curve, the hash, the public key encoding and the signature encoding (see [the practice](../practices/ecdsa-p256.md#suite)). The sender MUST NOT choose them, and the recipient MUST NOT read them from the message.
- Whether the recipient accepts both a signature `(r, s)` and its twin `(r, n-s)` (default), or requires the lower `s` only.
- Whether a precomputed digest is signed instead of the message. Default: no, the signing call hashes once.
- The signed-message layout, labels, payload layout, size limit and freshness window, as in the Ed25519 contract.
- The policy on key protection: which flows accept a software key.
- Never switch a flow from one scheme to another without a new version in the payload. A key ID names one key, one curve and one purpose.

## Public key registration

Follow [public key registration](ed25519.md#public-key-registration): authenticated enrollment, proof of possession, per-key records, several active keys, revocation, and no silent overwrite. These rules are specific to P-256:

- The recipient MUST validate the public key (see [the verification profile](../practices/ecdsa-p256.md#verification-profile)) before it asks for proof of possession.
- The sender MUST send the protection level of the key (hardware or software) with the public key. The recipient MUST store it with the key and MUST enforce its policy on it: for example, reject a software key for a high-value flow.
- When the recipient policy requires proof that a key is in hardware, SHOULD use the platform's key attestation and verify its chain on the recipient. A self-reported level is a claim, not proof.
- MUST store, per key: key ID, public key, curve, owner, status, protection level, creation time.

## Checklist

- [ ] Curve, hash, public key encoding, signature encoding, twin-signature policy, signed-message layout and labels are written down
- [ ] The signed message binds label, key ID, identifier, challenge or message ID, timestamp and content, with length-prefixed fields
- [ ] The recipient rebuilds the signed message from its own state
- [ ] Challenge is single-use, expiring, bound to the identifier, and consumed atomically before verifying
- [ ] Message ID and freshness window enforced for signed payloads
- [ ] Enrollment is authenticated, requires proof of possession, and records the protection level
- [ ] Key ID, rotation, revocation and a re-registration path exist
- [ ] Failure-case tests exist: wrong label, wrong key ID, expired and replayed challenge, replayed message ID
