# ECDSA P-256: Digital Signatures

Best practice for signing and verifying bytes with ECDSA over NIST P-256 and SHA-256 ([FIPS 186-5](https://csrc.nist.gov/pubs/fips/186-5/final), [SEC 1](https://www.secg.org/sec1-v2.pdf)). This file is independent of any language, library or platform. For platform notes, see the files in `../platforms/`.

This file has two parts. [Flow](#flow-the-library-implements) is what a library implements. [Best practice](#best-practice-the-app-follows-to-use-the-flow) is what the app decides and does to use it. The library signs the bytes it is given. What goes into them is the app's decision.

A signature proves that the holder of a private key approved exact bytes. It does not hide the bytes. To hide them, encrypt with [AES](aes.md) or [HPKE](hpke.md).

## When to use it

- Use ECDSA P-256 when the private key MUST live in secure hardware, or when an existing peer requires it. Secure hardware key stores on mobile devices hold this curve.
- Otherwise prefer [Ed25519](ed25519.md) when both sides support it. Prefer P-256 over [RSA](rsa.md) for new signing designs.

## Flow (the library implements)

The steps and checks a library implements. They are the same in every app.

### Suite

| Item | Choice |
|------|--------|
| Curve | NIST P-256 (also named secp256r1 and prime256v1). No other curve |
| Hash | SHA-256 |
| Private key | 32-byte scalar, in `[1, n-1]` |
| Public key | X.509 SubjectPublicKeyInfo (DER) with the P-256 curve identifier, or SEC 1 uncompressed (65 bytes, first byte `0x04`) |
| Signature | Raw `r ‖ s`: 64 bytes, each integer big-endian and left-padded to 32 bytes, or strict DER |

- The sender MUST NOT choose the hash or the encodings, and the recipient MUST NOT read them from the message. The app writes them down in [decisions to write down](#decisions-to-write-down).
- MUST NOT use SHA-1 or any hash shorter than SHA-256.
- MUST use a vetted implementation, as defined in [the Ed25519 suite rules](ed25519.md#suite). Add this test: it passes the published ECDSA P-256 test vectors, including the edge cases in the Wycheproof set. Never build the scheme from raw curve arithmetic.
- MUST use one key for one purpose. MUST NOT use a signing key for key agreement, and MUST NOT use a key-agreement key to sign.

### Signature encoding

Platforms return different encodings by default, and a wrong guess fails silently on one side only.

- Every party MUST use the one agreed encoding on the wire. Convert at the edge of each component, once, and nowhere else.
- Raw `r ‖ s`: the signature MUST be exactly 64 bytes. Reject any other length before calling the library.
- DER: MUST accept only strict DER (a sequence of two minimal positive integers, no trailing bytes, no indefinite lengths). MUST reject BER variants, negative integers, and integers with extra leading zero bytes.
- MUST convert with one tested converter, never with ad hoc string or index slicing. It MUST pad `r` and `s` to 32 bytes, handle a DER integer that gains a leading zero byte for its sign, and handle one that has lost leading zero bytes.
- The converter and the library MUST agree on a round trip for these inputs: `r` or `s` with a leading zero byte, `r` or `s` with the top bit set, and `r` or `s` shorter than 32 bytes.

### Signing

- MUST sign exactly the bytes the caller passes. A library MUST NOT prepend, append, wrap or re-encode them.
- MUST let the signing call hash the message once. MUST NOT hash first and then sign with a call that hashes again. MUST sign a precomputed digest only when the app's decisions say so, and then both sides use the same digest rule.
- MUST NOT supply your own nonce or randomness. A repeated or biased nonce reveals the private key. The key store or the library generates it. A deterministic nonce ([RFC 6979](https://www.rfc-editor.org/rfc/rfc6979)) or a hedged one is acceptable. SHOULD prefer hedged when the library offers it and the device is exposed to fault injection.
- MUST NOT implement the nonce yourself, and MUST NOT sign with a key from a source whose random generator you cannot vouch for.
- MUST derive the public key from the private key, never from a separate input.
- SHOULD verify the signature right after signing when the key is high-value.
- MUST NOT sign unbounded data in one call. Set a size limit, or sign a digest of the data.
- MUST wipe any software private key bytes and message buffers after use, where the platform allows it.

### Verification profile

Whoever verifies a signature MUST apply these rules before trusting it.

- MUST check the signature length (raw) or strict DER (DER) before calling the library.
- MUST reject a signature where `r` or `s` is `0` or not smaller than the group order `n`.
- MUST validate every public key before use, at registration and again when loading it:
  - it decodes in the agreed encoding, with the P-256 curve identifier and no other;
  - the point is not the point at infinity;
  - the coordinates are in range and the point is on the curve.
  Never assume the decoder checks this. A point off the curve enables an invalid-curve attack on some implementations.
- MUST NOT accept a public key from the message it is meant to verify. Use the registered key only.
- All parties MUST use the same verification rules, including the same encoding checks. One party accepting what another rejects is a vulnerability.
- A signature `(r, s)` has a twin `(r, n-s)` that also verifies. The app's [decisions](#decisions-to-write-down) say whether the recipient accepts both (default) or requires the lower `s` only. MUST NOT depend on a signature being unique.
- MUST NOT use the signature bytes as a message ID or as a deduplication key.
- MUST NOT use batch verification where a single acceptance decision is security-relevant.
- MUST NOT read, parse or act on the signed content before verification succeeds.

### Errors

- Any verification failure (bad length, bad encoding, wrong curve, off-curve key, wrong key, changed byte) MUST end in the same error. Do not say which check failed.
- A failure is a hard failure. Never act on a message that is only partly verified.
- MUST NOT log private keys or signed content.

## Best practice (the app follows to use the flow)

What the app decides and does to use the flow safely. The library takes the bytes chosen here from the caller and MUST NOT choose them. Examples are non-normative: each app picks its own values.

The signed message, the sign and verify flows, the challenge, the key lifecycle and the responses are the same as for every signature scheme. Follow the shared files, and write down only what is specific to P-256 below.

| Topic | Read |
|-------|------|
| Signed message, sign and verify flows, challenge-response, signed payloads | [signed-message.md](signed-message.md) |
| Single-use challenge | [challenge.md](challenge.md) |
| Enrollment, key ID, rotation, revocation | [key-registry.md](key-registry.md) |
| Header, length checks, wire encoding | [payload.md](payload.md) |

### Decisions to write down

| Decision | Example (non-normative) | Constraint from the flow |
|----------|-------------------------|------------------------------|
| Curve and hash | P-256 and SHA-256 | Fixed by the [suite](#suite). The sender MUST NOT choose them, and the recipient MUST NOT read them from the message |
| Public key encoding | SubjectPublicKeyInfo, or SEC 1 uncompressed | One of the encodings in the [suite](#suite). Every party uses the same one |
| Signature encoding | Raw `r ‖ s`, 64 bytes | One agreed encoding on the wire, strict DER if DER: [signature encoding](#signature-encoding) |
| Twin signature `(r, n-s)` | Accept both (default), or require the lower `s` | [Verification profile](#verification-profile): never depend on a signature being unique |
| Signed message or precomputed digest | The message, hashed once by the signing call (default) | [Signing](#signing): hash once. A digest only when the app's decisions say so, with the same rule on both sides |
| Key protection policy | Which flows accept a software key | [Key handling](#key-handling): report the lower protection level |
| Signed-message layout, label per flow, size limit, freshness window | See [signed-message.md](signed-message.md#decisions-to-write-down) | The library signs the caller's bytes unchanged |

### Design rules

- A key ID names one key, one curve and one purpose.

#### Public key registration

Follow [the key registry](key-registry.md): authenticated enrollment, proof of possession, per-key records, several active keys, revocation and no silent overwrite. These rules are specific to P-256:

- The recipient validates the public key (see [the verification profile](#verification-profile)) before it asks for proof of possession.
- The sender MUST send the protection level of the key (hardware or software) with the public key. The recipient MUST store it with the key and MUST enforce its policy on it: for example, reject a software key for a high-value flow.
- When the recipient policy requires proof that a key is in hardware, SHOULD use the platform's key attestation and verify its chain on the recipient. A self-reported level is a claim, not proof.
- MUST store, per key, these fields in addition to the shared record: curve and protection level.

### Key handling

- MUST generate the key inside the key store, so the private key is non-exportable, whenever the platform can do it. This is the main reason to choose P-256. No wrapping step is needed.
- If a hardware key is not available, a software key MUST be kept wrapped by a non-exportable key, with only the wrapped form stored, using the key rules in [AES](aes.md#key-handling). Limit its accessibility to this device and the unlocked state, and do not sync it to other devices. Report the lower protection level to the caller.
- MUST NOT generate a software key from a weak or seeded random source. MUST NOT derive a private key from a password without a slow password-based key derivation function and a unique salt.
- SHOULD require user authentication to use a high-value key, when the store supports it.
- MUST NOT hard-code keys or ship them in source, config or the app package.
- MUST NOT log, print or send the private key.
- MUST NOT overwrite an existing key silently.
- Treat a lost or invalidated private key as unrecoverable. This happens on reinstall, restore, device change, or a change in enrolled biometrics. Report it as a distinct error so the caller can create a new key.

### What ECDSA P-256 does not give

Each of these is the caller's job. The decisions and rules above say how.

| Property | Consequence |
|----------|-------------|
| No confidentiality | Encrypt separately when the content is secret |
| No replay protection | The caller adds a challenge or message ID and a freshness rule |
| No context binding | The caller puts context inside the signed bytes |
| No identity binding | The caller registers keys through an authenticated enrollment |
| No authorization | The caller checks what the signer is allowed to do |
| No unique signature | The twin `(r, n-s)` verifies too. Never use signature bytes as an ID |
| Nonce failure is fatal | One repeated or biased nonce leaks the key. Never supply one |
| No resistance to a future quantum computer | The caller keeps the suite replaceable |

## Checklist

### Library

- [ ] The implementation is vetted and passes the published P-256 test vectors
- [ ] The library signs the caller's bytes unchanged and adds no label, ID or layout
- [ ] The message is hashed once, inside the signing call
- [ ] No caller-supplied nonce anywhere, and the key store or library generates it
- [ ] The public key is derived from the private key, never passed to the signing call
- [ ] Signature length (raw) or strict DER is checked before verifying, and the converter is tested on leading-zero and top-bit inputs
- [ ] `r` and `s` outside `[1, n-1]` are rejected
- [ ] Every public key is checked for curve, encoding, range and on-curve, at registration and on load
- [ ] Signature bytes are never used as an ID
- [ ] Content is used only after verification succeeds
- [ ] The private key is non-exportable in hardware, or wrapped, and never logged
- [ ] A key is never overwritten silently
- [ ] One uniform error for all verification failures
- [ ] Failure-case tests exist: wrong key, changed byte, short and long signature, `r` or `s` equal to 0 or not smaller than `n`, twin signature, BER where DER is required, off-curve public key, public key on another curve, point at infinity

### App

- [ ] Curve, hash, public key encoding, signature encoding, twin-signature policy and key protection policy are written down
- [ ] The shared checklists pass: [signed message](signed-message.md#checklist), [challenge](challenge.md#checklist), [key registry](key-registry.md#checklist), [payload](payload.md#checklist)
- [ ] Enrollment records the protection level, and attestation is verified where the policy needs proof
- [ ] Failure-case tests exist: wrong label, wrong key ID, expired and replayed challenge, replayed message ID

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
