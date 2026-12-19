# Contract: Public Key Registry

What the parties MUST agree on and write down when a recipient registers the public keys of senders: enrollment, key IDs, rotation and revocation. This file is independent of any language, library or platform. It is shared by the signature contracts and by the contracts that need a long-lived recipient key.

**The contract belongs to the app, not to a crypto library.** A valid signature only proves that the holder of some key signed. Registration ties a key to an identity, and only the app can do that. A library never stores, enrolls or revokes a key. Every example below uses neutral placeholders such as `<app>/v1/<flow>`. Pick your own.

## Decisions to write down

| Decision | Example (non-normative) | Constraint from the practice |
|----------|-------------------------|------------------------------|
| How the enrollment request is authenticated | An already authenticated session | None. The app chooses |
| Fields stored per key | `key ID`, `public key`, `owner`, `status`, `created at` | A scheme contract adds the fields it needs, such as curve, key size or protection level |
| Key ID format and width | 4 bytes, unique per owner | None. The app chooses |
| Number of active keys per owner | More than one, so rotation does not lock the owner out | None |
| Key lifetime and rotation rule | A fixed lifetime, the old key verifies until retired | One key, one purpose: [Ed25519](../practices/ed25519.md#suite) |
| Revocation and re-registration path | Status change, new enrollment | A lost key is unrecoverable: [Ed25519](../practices/ed25519.md#key-handling) |
| How a sender gets the recipient public key | An authenticated channel, or pinned in the app | A key must not come from the message it protects: [Ed25519](../practices/ed25519.md#verification-profile), [RSA](../practices/rsa.md#wrap) |

## Design rules

### Enrollment

- The sender sends only the public key. The private key never leaves the device.
- MUST authenticate the enrollment request itself.
- MUST require proof of possession: the new key signs an enrollment challenge ([flow A](signed-message.md#flow-a-challenge-response-proof-of-key-possession)) before the recipient stores it.
- MUST validate the public key with the practice's rules before asking for proof of possession.
- MUST support revocation and more than one active key per owner.
- MUST treat a re-registered public key as a new enrollment. Never overwrite a key silently.

### Key lifecycle

- Give every key an ID and a lifetime, and write the key ID into the signed message or the payload.
- On rotation, the new key signs or encrypts, and the old key stays active only to verify or decrypt until it is retired, then is revoked. Revoke at once if a private key may be exposed.
- MUST define a re-registration or re-provisioning path for a lost or invalidated private key, and MUST NOT make a signature the only proof of an irreplaceable identity.
- A long-lived recipient key needs a key ID in the payload and a rotation plan. See [the payload envelope](payload.md).

### Responses

Use [the challenge contract's responses](challenge.md#responses): one response for an unknown identifier and a bad signature, and the key ID only in logs.

## Checklist

- [ ] Enrollment is authenticated and requires proof of possession
- [ ] The stored record, key ID format, lifetime and number of active keys are written down
- [ ] A key is validated before proof of possession and never overwritten silently
- [ ] Rotation, revocation and a re-registration path exist
- [ ] The recipient public key reaches the sender over an authenticated channel, or is pinned
- [ ] Failure-case tests exist: unknown key ID, revoked key, retired key, re-registered key

## References

- [OWASP Key Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Key_Management_Cheat_Sheet.html): "Key Usage" (one key, one purpose) and "Cryptoperiods and Rotation" (a documented rotation schedule). TODO: read "Key Compromise and Recovery" before citing it.
- [NIST SP 800-57 Part 1 Rev. 5: Key Management](https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final): key lifecycle and cryptoperiods. TODO: add the section numbers.
- [W3C Web Authentication Level 3, Section 7.1](https://www.w3.org/TR/webauthn-3/): registering a new credential (a public key tied to an account).
