# RSA: Key Transport and Signatures

Best practice for RSA encryption with OAEP and RSA signatures with PSS ([RFC 8017](https://www.rfc-editor.org/rfc/rfc8017.html), [FIPS 186-5](https://csrc.nist.gov/pubs/fips/186-5/final)). This file is independent of any language, library or platform. For platform notes, see the files in `../platforms/`.

This file has two parts. [Flow](#flow-the-library-implements) is what a library implements. [Best practice](#best-practice-the-app-follows-to-use-the-flow) is what the app decides and does to use it. The library wraps, unwraps, signs and verifies the bytes it is given. What goes into them is the app's decision.

Here RSA does two jobs only: wrap a symmetric key, and sign. New designs SHOULD prefer [HPKE](hpke.md) for encryption, and [Ed25519](ed25519.md) or [ECDSA P-256](ecdsa-p256.md) for signatures, when both sides support them. Use RSA when an existing peer requires it.

## Flow (the library implements)

The steps and checks a library implements. They are the same in every app.

### Suite

| Item | Choice |
|------|--------|
| Modulus | 3072 bits by default, 2048 bits minimum, 4096 bits only when a peer asks |
| Public exponent | 65537 |
| Encryption | RSA-OAEP, SHA-256, MGF1 with SHA-256, empty label |
| Signature | RSA-PSS, SHA-256, MGF1 with SHA-256, salt length 32 bytes (the hash length) |

- MUST NOT use PKCS#1 v1.5 padding for encryption.
- MUST NOT use PKCS#1 v1.5 to sign new data. Verifying a v1.5 signature is allowed only for a named legacy peer, and then it is a separate, labelled path that never signs.
- MUST use a vetted implementation, as defined in [the Ed25519 suite rules](ed25519.md#suite). Never build the scheme from raw modular arithmetic.
- The hash, the MGF1 hash and the salt length MUST be fixed in advance by the parties ([decisions to write down](#decisions-to-write-down)). The sender MUST NOT choose them, and the recipient MUST NOT read them from the message.
- Some key stores fix the MGF1 hash separately from the OAEP hash. Record the pair actually in use, and both sides MUST use that pair.

### Key size and fallback

- MUST try 3072 bits first on every device.
- MUST fall back to 2048 bits only when creating a 3072-bit key fails or the key store cannot make one. MUST NOT go below 2048 bits.
- Fall back in this order, and report what you got:
  1. Hardware-backed 3072.
  2. Hardware-backed 2048, or software 3072. The app chooses in [decisions to write down](#decisions-to-write-down).
  3. Software 2048.
- MUST report the real key size and protection level (hardware or software) to the caller, so the recipient can enforce its policy.
- The recipient MUST enforce a size range of 2048 to 4096 bits on every public key it accepts.
- Key generation is slow on a phone. Generate once, before the first use, and never on the thread that draws the interface.

### Encrypt the key, not the data

- MUST NOT encrypt user data with RSA. Encrypt a fresh random 256-bit symmetric key with OAEP, and encrypt the data under that key with [AES](aes.md).
- OAEP input is limited to the modulus length minus twice the hash length minus 2 bytes (RFC 8017, Section 7.1.1). With SHA-256 this is 190 bytes for 2048 bits and 318 bytes for 3072 bits. MUST fail before calling the library when the input is longer.
- The wrapped key is always exactly the modulus length.
- MUST NOT rely on the OAEP label: many key stores accept only an empty label. Bind context through the AES `aad` ([payload layout](#payload-layout) says what goes in).

### Wrap

- MUST validate the recipient public key before use: decoding, size range, exponent 65537.
- MUST NOT trust a public key only because it arrived in a response. Fetch it over an authenticated channel, or pin it.
- MUST use a fresh symmetric key and a fresh wrap for every message. Never reuse a wrapped key.
- MUST wipe the symmetric key and plaintext buffers after use, where the platform allows it.

### Unwrap

This is the oracle boundary. A recipient that tells a caller why a decryption failed lets the caller recover the plaintext ([ROBOT](https://robotattack.org/), [Marvin](https://people.redhat.com/~hkario/marvin/)).

- MUST end every failure in the same error and the same response: bad length, unknown key, bad padding, wrong unwrapped length, failed AES tag. Do not vary the message, the status or, where you can help it, the timing.
- MUST use an implementation with blinding and constant-time padding checks.
- MUST NOT add a check that runs only on the failure path and leaks which step failed.
- Throttling repeated failures per source is the app's response policy: see [responses](#responses).
- MUST check the unwrapped key length (32 bytes) before using it.
- MUST NOT use plaintext before the AES tag is verified.
- MUST NOT log the symmetric key, the plaintext or the wrapped key.

### Sign and verify

The signature rules that do not depend on RSA are the same as for Ed25519: [signing](ed25519.md#signing), [verification](ed25519.md#verification-profile). Only these rules are specific to RSA:

- MUST sign exactly the bytes the caller passes. A library MUST NOT add a label or build the message.
- MUST sign with the PSS parameters fixed in advance.
- PSS is randomized, so two signatures of the same message differ. MUST NOT use signature bytes as a message ID or deduplication key.
- Before verifying, the recipient MUST check that the public key is within the size range with exponent 65537, and that the signature is exactly the modulus length.
- MUST reject on any mismatch. MUST NOT fall back from PSS to v1.5 for anything but a named legacy peer.
- MUST use the content only after verification succeeds.
- MUST NOT accept a public key from the message it is meant to verify.

### Encrypt flow (sender)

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

### Decrypt flow (recipient)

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

### Sign and verify flow

The signed message, its label, canonical bytes, the challenge-response flow, the signed-payload flow and key enrollment are the same as for every signature scheme. Follow [signed-message.md](signed-message.md) and [key-registry.md](key-registry.md). Only these rules are specific to RSA:

- Record the real key size and protection level (hardware or software) in the key metadata, and send both at enrollment, so the recipient can enforce its policy.
- The recipient checks the key size range from [the practice](#key-size-and-fallback) when it registers a key.

### Errors

- Any failure MUST end in the same error and the same response. Do not say which check failed.
- A failure is a hard failure. Never return partial plaintext, and never act on a partly verified message.
- MUST NOT log keys, plaintext or wrapped keys.

## Best practice (the app follows to use the flow)

What the app decides and does to use the flow safely. The library takes the bytes chosen here from the caller and MUST NOT choose them. Examples are non-normative: each app picks its own values.

### Decisions to write down

| Decision | Example (non-normative) | Constraint from the flow |
|----------|-------------------------|------------------------------|
| Modulus size policy, and which fallback is allowed per flow | Hardware 2048 for a high-value key, software 3072 otherwise | The fallback order and the 2048-bit floor: [key size and fallback](#key-size-and-fallback) |
| OAEP hash, MGF1 hash and PSS salt length | The pair the key stores actually use | Fixed in advance, never read from the message: [suite](#suite) |
| Whether a legacy PKCS#1 v1.5 peer is accepted, and for which flow | Verify only, never sign | [Suite](#suite): a separate, labelled path that never signs |
| Payload layout, `aad` bytes and signed-message layout | See below and [signed-message.md](signed-message.md#decisions-to-write-down) | The library wraps and signs the caller's bytes unchanged. See [payload.md](payload.md) |
| Size limits and freshness window | One limit, a short window | OAEP input limit: [encrypt the key, not the data](#encrypt-the-key-not-the-data) |
| Key lifecycle | Key ID, rotation, revocation, re-provisioning | See [key-registry.md](key-registry.md#decisions-to-write-down) |

### Payload layout

Fix one layout and keep it identical on both sides. Example (non-normative):

```text
| version (1 byte) | key ID | wrapped key (modulus length) | AES payload |
```

- Bind context into the AES `aad` (flow label, key ID, identifiers), as in [AES binding](aes.md#binding-with-aad).
- The envelope rules are in [payload.md](payload.md).

### Key handling

- MUST use one key per purpose. MUST NOT use one RSA key for both encryption and signing.
- Prefer a non-exportable key created in hardware.
- If the key store cannot hold this size or scheme, keep a software key wrapped by a non-exportable key, and store only the wrapped form. Limit its accessibility to this device and the unlocked state, and do not sync it to other devices.
- If the key store cannot hold RSA at all, wrap the exported private key with a key the store can hold, using the key rules in [AES](aes.md#key-handling).
- SHOULD require user authentication to use a high-value key, when the store supports it.
- MUST NOT hard-code, log, print or send a private key. The private key stays with the recipient for decryption, and with the sender for signing.
- MUST NOT overwrite an existing key silently.
- Treat a lost or invalidated private key as unrecoverable. MUST NOT keep data encrypted to one device key as the only copy.
- Wipe software private key bytes after use, where the platform allows it.

### What RSA does not give

| Property | Consequence |
|----------|-------------|
| No forward secrecy | A later private key compromise opens every recorded wrapped key. Rotate, or prefer [HPKE](hpke.md) |
| No sender authentication for encryption | Anyone with the public key can encrypt. The caller authenticates the sender separately, or signs |
| No replay protection | The caller uses a single-use challenge, or a message ID and freshness window |
| No length hiding | Pad when length is sensitive |
| Slow generation, large keys | Generate ahead of time, and size the payload for the wrapped key |
| No resistance to a future quantum computer | The caller keeps the suite replaceable |

### Key lifecycle

- On rotation, the new key encrypts and signs, and the old key only decrypts or verifies until it is retired. See [key-registry.md](key-registry.md#key-lifecycle).
- MUST define a re-provisioning path for a lost or invalidated private key.

### Responses

Follow [the challenge responses](challenge.md#responses): one response for every failure, the key ID only in logs, and rate-limiting with an alert on repeated failures per source. RSA decryption is the oracle boundary described in [the practice](#unwrap).

## Checklist

### Library

- [ ] 3072-bit key tried first, fallback to 2048 reported, never below 2048
- [ ] No PKCS#1 v1.5 for encryption, none for new signatures
- [ ] The implementation is vetted
- [ ] The library wraps and signs the caller's bytes unchanged and adds no label, ID or layout
- [ ] RSA wraps a fresh symmetric key only, and the data is encrypted with AES
- [ ] Input longer than the OAEP limit is rejected before the library call
- [ ] Recipient public key is validated (encoding, size range, exponent) and obtained over an authenticated channel or pinned
- [ ] Unwrap failures all end in one error and one response
- [ ] Unwrapped key length is checked, and plaintext is used only after the AES tag is verified
- [ ] Signature length, key size range and exponent are checked before verifying
- [ ] Separate keys for encryption and signing, kept in hardware or wrapped, never in source or logs
- [ ] A key is never overwritten silently
- [ ] Failure-case tests exist: wrong key, truncated and extended wrapped key, changed byte in the wrapped key, wrong AES `aad`, wrong length after unwrap, key below 2048 bits, key above the range, wrong exponent, signature of wrong length, signature over changed bytes, a PSS signature checked as v1.5 and the reverse

### App

- [ ] Suite, hashes, MGF1 pair, salt length and payload layout are written down
- [ ] The shared checklists pass: [payload](payload.md#checklist), [signed message](signed-message.md#checklist), [key registry](key-registry.md#checklist)
- [ ] Fallback policy per flow is written down, and the real size and protection level reach the recipient
- [ ] Context is bound in the AES `aad`
- [ ] Key ID, rotation, revocation and a re-provisioning path exist
- [ ] Failure-case tests exist: wrong key ID, wrong AES `aad`, replayed challenge

## Platform implementations

- [Kotlin / Android](../platforms/kotlin.md)
- [Java / Spring Boot](../platforms/java-spring-boot.md) (recipient only)
- [Swift / iOS](../platforms/swift.md)
- [Flutter / Dart](../platforms/flutter.md)

## References

- [RFC 8017: PKCS #1 v2.2](https://www.rfc-editor.org/rfc/rfc8017.html)
- [FIPS 186-5: Digital Signature Standard](https://csrc.nist.gov/pubs/fips/186-5/final)
- [NIST SP 800-131A Rev. 2: Transitioning the Use of Cryptographic Algorithms and Key Lengths](https://csrc.nist.gov/pubs/sp/800/131/a/r2/final)
- [NIST SP 800-57 Part 1 Rev. 5: Key Management](https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final)
- [IRTF CFRG: RSA Implementation Guidance (draft)](https://datatracker.ietf.org/doc/draft-irtf-cfrg-rsa-guidance/)
- [ROBOT attack](https://robotattack.org/)
- [Marvin attack](https://people.redhat.com/~hkario/marvin/)
