# ECDSA P-256: Digital Signatures

Rules for signing and verifying messages with ECDSA over NIST P-256 and SHA-256 ([FIPS 186-5](https://csrc.nist.gov/pubs/fips/186-5/final), [SEC 1](https://www.secg.org/sec1-v2.pdf)). This file is independent of any language, library or platform. For platform notes, see the files in `../platforms/`.

A signature proves that the holder of a private key approved exact bytes. It does not hide the bytes. To hide them, encrypt with [AES](aes.md) or [HPKE](hpke.md).

## When to use it

- Use ECDSA P-256 when the private key MUST live in secure hardware, or when the contract or an existing peer requires it. Secure hardware key stores on mobile devices hold this curve.
- Otherwise prefer [Ed25519](ed25519.md) when both sides support it. Prefer P-256 over [RSA](rsa.md) for new signing designs.
- MUST NOT switch a flow from one scheme to another without a new version in the payload.

## Roles

| Role | Holds | Does |
|------|-------|------|
| Sender (signer) | Private key | Builds the signed message and signs it |
| Recipient (verifier) | Registered public key only | Rebuilds the signed message and verifies the signature |

The recipient MUST NOT hold, request or accept a private key.

## Suite

Use one suite and write it, the encodings and the verification profile below into the API contract between the parties.

| Item | Choice |
|------|--------|
| Curve | NIST P-256 (also named secp256r1 and prime256v1). No other curve |
| Hash | SHA-256 |
| Private key | 32-byte scalar, in `[1, n-1]` |
| Public key on the wire | X.509 SubjectPublicKeyInfo (DER), with the P-256 curve identifier. SEC 1 uncompressed (65 bytes, first byte `0x04`) only when the contract names it |
| Signature on the wire | Raw `r ‖ s`: 64 bytes, each integer big-endian and left-padded to 32 bytes. DER only when a peer requires it, and then the contract says so |

- MUST fix the hash, the public key encoding and the signature encoding in the contract. The sender MUST NOT choose them, and the recipient MUST NOT read them from the message.
- MUST NOT use SHA-1 or any hash shorter than SHA-256.
- MUST use a vetted implementation, as defined in [the Ed25519 suite rules](ed25519.md#suite). Add this test: it passes the published ECDSA P-256 test vectors, including the edge cases in the Wycheproof set. Never build the scheme from raw curve arithmetic.
- MUST use one key for one purpose. MUST NOT use a signing key for key agreement, and MUST NOT use a key-agreement key to sign.
- MUST NOT mix schemes on one key ID. A key ID names one key, one curve and one purpose.

## Signature encoding

Platforms return different encodings by default, and a wrong guess fails silently on one side only.

- Every party MUST use the contract encoding on the wire. Convert at the edge of each component, once, and nowhere else.
- When the contract is raw `r ‖ s`: the signature MUST be exactly 64 bytes. Reject any other length before calling the library.
- When the contract is DER: MUST accept only strict DER (a sequence of two minimal positive integers, no trailing bytes, no indefinite lengths). MUST reject BER variants, negative integers, and integers with extra leading zero bytes.
- MUST convert with one tested converter, never with ad hoc string or index slicing. It MUST pad `r` and `s` to 32 bytes, handle a DER integer that gains a leading zero byte for its sign, and handle one that has lost leading zero bytes.
- The converter and the library MUST agree on a round trip for these inputs: `r` or `s` with a leading zero byte, `r` or `s` with the top bit set, and `r` or `s` shorter than 32 bytes.

## Sign flow (sender)

```mermaid
sequenceDiagram
    participant A as Sender
    participant K as Key store
    A->>K: 1. get signing key (by key ID)
    A->>A: 2. build the signed message (label, key ID, identifiers, content)
    A->>K: 3. sign the message bytes (SHA-256 inside the signing call)
    A->>A: 4. convert the signature to the contract encoding
    A->>A: 5. verify own signature (high-value keys)
    A->>A: 6. assemble payload (version, key ID, signature)
```

- MUST sign the exact bytes the recipient will rebuild. The layout, the label and the field rules are in [the Ed25519 signed message](ed25519.md#signed-message), and apply unchanged.
- MUST let the signing call hash the message once. MUST NOT hash first and then sign with a call that hashes again. MUST sign a precomputed digest only when the contract says so, and then both sides use the same digest rule.
- MUST NOT supply your own nonce or randomness. A repeated or biased nonce reveals the private key. The key store or the library generates it. A deterministic nonce ([RFC 6979](https://www.rfc-editor.org/rfc/rfc6979)) or a hedged one is acceptable. SHOULD prefer hedged when the library offers it and the device is exposed to fault injection.
- MUST NOT implement the nonce yourself, and MUST NOT sign with a key from a source whose random generator you cannot vouch for.
- MUST derive the public key from the private key, never from a separate input.
- SHOULD verify the signature right after signing when the key is high-value.
- MUST NOT sign unbounded data in one call. Set a size limit in the contract, or sign a digest of the data inside the signed message.
- MUST wipe any software private key bytes and message buffers after use.

## Verify flow (recipient)

The steps match [the Ed25519 verify flow](ed25519.md#verify-flow-recipient): check the payload, load the registered key, check freshness and replay, rebuild the message from own state, verify, then use the content. The same ordering rules hold: consume single-use state before verifying, and read nothing from the content before verification succeeds. Only these rules are specific to P-256.

### Verification profile

- MUST check the signature length (raw) or strict DER (DER) before calling the library.
- MUST reject a signature where `r` or `s` is `0` or not smaller than the group order `n`.
- MUST validate every public key before use, at enrollment and again when loading it:
  - it decodes in the contract encoding, with the P-256 curve identifier and no other;
  - the point is not the point at infinity;
  - the coordinates are in range and the point is on the curve.
  Never assume the decoder checks this. A point off the curve enables an invalid-curve attack on some implementations.
- MUST NOT accept a public key from the message it is meant to verify. Use the registered key only.
- All parties MUST use the same verification rules, including the same encoding checks. One party accepting what another rejects is a vulnerability.
- A signature `(r, s)` has a twin `(r, n-s)` that also verifies. The contract MUST say whether the recipient accepts both (default) or requires the lower `s` only. MUST NOT depend on a signature being unique.
- MUST NOT use the signature bytes as a message ID or as a deduplication key. Use the challenge or message ID.
- MUST NOT use batch verification where a single acceptance decision is security-relevant.

## Flow A and flow B

Challenge-response, signed payloads, freshness, replay and sequence rules are identical to Ed25519. Follow [flow A](ed25519.md#flow-a-challenge-response-proof-of-key-possession) and [flow B](ed25519.md#flow-b-signed-payload). A valid signature is not authorization on its own: check that the signer may do this action.

## Public key registration

Follow [public key registration](ed25519.md#public-key-registration): authenticated enrollment, proof of possession, per-key records, several active keys, revocation, and no silent overwrite. These rules are specific to P-256:

- The recipient MUST validate the public key (see the verification profile) before it asks for proof of possession.
- The sender MUST send the protection level of the key (hardware or software) with the public key. The recipient MUST store it with the key and MUST enforce its policy on it: for example, reject a software key for a high-value flow.
- When the recipient policy requires proof that a key is in hardware, SHOULD use the platform's key attestation and verify its chain on the recipient. A self-reported level is a claim, not proof.
- MUST store, per key: key ID, public key, curve, owner, status, protection level, creation time.

## Key handling

- MUST generate the key inside the key store, so the private key is non-exportable, whenever the platform can do it. This is the main reason to choose P-256. No wrapping step is needed.
- If a hardware key is not available, a software key MUST be kept wrapped by a non-exportable key, with only the wrapped form stored, using the key rules in [AES](aes.md#key-handling). Limit its accessibility to this device and the unlocked state, and do not sync it to other devices. Record the lower protection level at enrollment.
- MUST NOT generate a software key from a weak or seeded random source. MUST NOT derive a private key from a password without a slow password-based key derivation function and a unique salt.
- SHOULD require user authentication to use a high-value key, when the store supports it.
- MUST NOT hard-code keys or ship them in source, config or the app package.
- MUST NOT log, print or send the private key.
- Give every key an ID and a lifetime, and write the key ID into the signed message.
- On rotation, sign with the new key, keep the old public key active only to verify until it is retired, then revoke it. Revoke at once if a private key may be exposed.
- Treat a lost or invalidated private key as unrecoverable. This happens on reinstall, restore, device change, or a change in enrolled biometrics. MUST define a re-registration path, and MUST NOT make a signature the only proof of an irreplaceable identity.
- Version the suite in the payload so it can be replaced later.

## What ECDSA P-256 does not give

| Property | Consequence |
|----------|-------------|
| No confidentiality | Encrypt separately when the content is secret |
| No replay protection | Use a single-use challenge, or a message ID and freshness window |
| No context binding | Bind the label, key ID and identifiers in the signed message |
| No identity binding | Register keys through an authenticated enrollment with proof of possession |
| No authorization | Check what the signer is allowed to do after verification |
| No unique signature | The twin `(r, n-s)` verifies too. Never use signature bytes as an ID |
| Nonce failure is fatal | One repeated or biased nonce leaks the key. Never supply one |
| No resistance to a future quantum computer | Keep the suite versioned |

## Errors

- Any verification failure (bad length, bad encoding, wrong curve, off-curve key, unknown or revoked key, wrong key, changed byte, wrong label, expired or replayed challenge, replayed message ID) MUST end in the same error and the same response. Do not say which check failed.
- A failure is a hard failure. Never act on a message that is only partly verified.
- Use one response for unknown identifier and bad signature, so callers cannot enumerate accounts.
- MUST NOT log private keys, challenges or message content. Log the event with the key ID only.

## Checklist

- [ ] Curve, hash, public key encoding, signature encoding, verification profile, signed-message layout and labels are written in the contract
- [ ] The implementation is vetted and passes the published P-256 test vectors
- [ ] The message is hashed once, inside the signing call
- [ ] No caller-supplied nonce anywhere, and the key store or library generates it
- [ ] The public key is derived from the private key, never passed to the signing call
- [ ] The signed message binds label, key ID, identifier, challenge or message ID, timestamp and content, with length-prefixed fields
- [ ] The recipient rebuilds the signed message from its own state
- [ ] Signature length (raw) or strict DER is checked before verifying, and the converter is tested on leading-zero and top-bit inputs
- [ ] `r` and `s` outside `[1, n-1]` are rejected
- [ ] Every public key is checked for curve, encoding, range and on-curve, at enrollment and on load
- [ ] The twin-signature policy is written in the contract, and signature bytes are never used as an ID
- [ ] Content is used only after verification succeeds
- [ ] Challenge is single-use, expiring, bound to the identifier, and consumed atomically before verifying
- [ ] Message ID and freshness window enforced for signed payloads
- [ ] Enrollment is authenticated, requires proof of possession, and records the protection level
- [ ] The private key is non-exportable in hardware, or wrapped, and never logged
- [ ] Key ID, rotation, revocation and a re-registration path exist
- [ ] One uniform error for all failures
- [ ] Failure-case tests exist: wrong key, wrong label, changed byte, wrong key ID, short and long signature, `r` or `s` equal to 0 or not smaller than `n`, twin signature, BER where DER is required, off-curve public key, public key on another curve, point at infinity, expired and replayed challenge, replayed message ID

## Platform implementations

- [Kotlin / Android](../platforms/kotlin.md)
- [Java / Spring Boot](../platforms/java-spring-boot.md) (recipient only)
- [Swift / iOS](../platforms/swift.md)
- [Flutter / Dart](../platforms/flutter.md)

## References

- [FIPS 186-5: Digital Signature Standard](https://csrc.nist.gov/pubs/fips/186-5/final)
- [NIST SP 800-186: Elliptic Curve Domain Parameters](https://csrc.nist.gov/pubs/sp/800/186/final)
- [SEC 1: Elliptic Curve Cryptography](https://www.secg.org/sec1-v2.pdf)
- [RFC 5480: Elliptic Curve Cryptography Subject Public Key Information](https://www.rfc-editor.org/rfc/rfc5480)
- [RFC 6979: Deterministic Usage of DSA and ECDSA](https://www.rfc-editor.org/rfc/rfc6979)
- [RFC 7518, Section 3.4: ECDSA in JSON Web Algorithms](https://www.rfc-editor.org/rfc/rfc7518#section-3.4)
- [Hedged ECDSA and EdDSA Signatures (IRTF draft)](https://datatracker.ietf.org/doc/draft-irtf-cfrg-det-sigs-with-noise/)
- [NIST SP 800-57 Part 1 Rev. 5: Key Management](https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final)
- [Project Wycheproof test vectors](https://github.com/C2SP/wycheproof)
- [An illustrated guide to elliptic curve cryptography validation (NCC Group)](https://nccgroup.com/uk/research-blog/an-illustrated-guide-to-elliptic-curve-cryptography-validation)
