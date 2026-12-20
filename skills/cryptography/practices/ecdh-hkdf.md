# ECDH and HKDF: Key Agreement

Best practice for agreeing on a symmetric key with elliptic-curve Diffie-Hellman over X25519 ([RFC 7748](https://www.rfc-editor.org/rfc/rfc7748)) or NIST P-256 ([NIST SP 800-56A](https://csrc.nist.gov/pubs/sp/800/56/a/r3/final)), and deriving keys from the result with HKDF ([RFC 5869](https://www.rfc-editor.org/rfc/rfc5869)). This file is independent of any language, library or platform. For platform notes, see the files in `../platforms/`.

This file has two parts. [Flow](#flow-the-library-implements) is what a library implements. [Best practice](#best-practice-the-app-follows-to-use-the-flow) is what the app decides and does to use it. The library agrees and derives with the salt and `info` bytes it is given. What goes into them is the app's decision.

The output is a key for [AES](aes.md) or another authenticated cipher. Agreement does not hide, sign or authenticate anything on its own.

## When to use it

- Prefer [HPKE](hpke.md) when a sender encrypts one message to a recipient public key. It already combines agreement, derivation and encryption in a vetted scheme.
- Use this file when a key is needed for several messages or both directions, or when a peer that does not speak HPKE requires raw agreement and derivation.
- MUST NOT build a custom hybrid scheme from these steps when HPKE fits.

## Flow (the library implements)

The steps and checks a library implements. They are the same in every app.

### Roles

| Role | Holds | Does |
|------|-------|------|
| Sender | A fresh ephemeral key pair for each exchange, and the recipient public key | Agrees, derives, encrypts |
| Recipient | The private key that matches the public key it issued, for this exchange only | Validates the sender public key, agrees, derives, decrypts |

- MUST use ephemeral-to-recipient agreement. The sender key pair is new for every exchange.
- MUST NOT use static-to-static agreement unless a peer requires it. It gives the same key every time and no forward secrecy.
- MUST NOT use one key pair for agreement and for signing. One key, one purpose.
- MUST NOT convert a signing key into an agreement key, or the reverse.

### Suite

| Item | Choice |
|------|--------|
| Curve | X25519 (default), or NIST P-256 when the private key must live in secure hardware or a peer requires it. Never both for one key |
| Shared secret | X25519: 32 bytes. P-256: the 32-byte x-coordinate, big-endian, left-padded |
| KDF | HKDF-SHA256 |
| Derived key | 32 bytes per key, for AES-256-GCM |

- The sender MUST NOT choose the curve or the KDF, and the recipient MUST NOT read them from the message. The app writes them down in [decisions to write down](#decisions-to-write-down).
- MUST use a vetted implementation for the agreement and for HKDF. Never write the curve arithmetic. An HKDF built on a vetted HMAC is acceptable only when no vetted HKDF is available, and it MUST pass the RFC 5869 test vectors.
- MUST pass the published test vectors for the curve (RFC 7748 for X25519, NIST or Wycheproof for P-256) and for HKDF.

### Public key validation

- MUST validate the peer public key before every agreement, in every party.
- X25519: MUST check the length is exactly 32 bytes. MUST check that the shared secret is not all zero, in constant time, and MUST end the exchange when it is. This rejects small-order inputs.
- P-256: MUST apply the checks in the [ECDSA P-256 verification profile](ecdsa-p256.md#verification-profile): encoding, P-256 curve identifier, not the point at infinity, coordinates in range, point on the curve. Never assume the decoder checks them. A point off the curve enables an invalid-curve attack.
- P-256: MUST check that the shared secret is exactly 32 bytes. If a library returns fewer bytes after trimming leading zero bytes, MUST left-pad it. MUST end the exchange on the point at infinity.
- MUST reject compressed and hybrid P-256 encodings unless a peer requires them.
- MUST NOT accept a long-term peer public key from the message it protects. Take it from a registry or another authenticated source.

### Shared secret handling

- MUST NOT use the shared secret as a key, directly or after truncation.
- MUST NOT derive keys with a bare hash of the shared secret.
- MUST pass the shared secret through HKDF in the same call path that produced it, and MUST wipe it as soon as the keys are derived, where the platform allows it.
- MUST NOT log, store, send or cache the shared secret, or reuse it for a second exchange.

### HKDF profile

| Input | Rule |
|-------|------|
| Input keying material | The shared secret and nothing else. MUST NOT mix in a password or a counter |
| Salt | One fixed, non-secret value supplied by the caller. MUST NOT be chosen by the sender of the message. An empty salt only when the caller says so |
| `info` | Supplied by the caller. A different value for every derived key |
| Output length | Exactly the key size needed, at most 255 times the hash output (8,160 bytes for SHA-256) |

- MUST derive each key with its own HKDF call and its own `info`. MUST NOT cut several keys from one long output.
- MUST NOT use one derived key for two jobs, such as encryption and a MAC.
- MUST NOT use other derivation functions (for example ANSI X9.63 or Concat KDF) unless a peer requires one, and then both sides use it.
- A library MUST NOT add to or build the salt or `info`.

### Authentication

Agreement authenticates no one. A derived key proves only that both sides share it.

- The sender MUST obtain the recipient public key over an authenticated channel, or verify a signature on it with a registered or pinned recipient signing key.
- The recipient MUST authenticate the sender separately: a signature over the transcript with a registered signing key (see [the signed message](signed-message.md) and [the key registry](key-registry.md)), or an authenticated step inside the encrypted channel.
- A signed transcript MUST include the label, both public keys, the identifier and the challenge, with length-prefixed fields.
- Key confirmation comes from the first message that opens under the derived key. For the sender to know the recipient derived the same key, the recipient MUST return a message sealed under the other direction key.
- MUST NOT resume or cache a derived key across exchanges unless the app's decisions define it.

### Flow A: one-shot exchange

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

- Sender and recipient follow [the challenge flow](challenge.md#design-rules): load and bind, consume atomically, check expiry, check the payload, then agree, derive and open. Delete the recipient private key once the challenge is consumed or expired.
- MUST check the payload length and format before the agreement.

### Flow B: authenticated session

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

- Both parties use ephemeral keys and destroy the private keys once the keys are derived: see [the roles in the practice](#roles).
- Both signatures MUST cover both public keys and the challenge. Each party verifies with a registered or pinned key, never with a key from the message.
- Registration of signing keys follows [the key registry](key-registry.md).
- The session ends with the key lifetime. A new session needs a new exchange.

### Errors

- Any failure (bad length, bad encoding, wrong curve, off-curve key, all-zero secret, wrong salt or `info`, wrong key, changed byte) MUST end in the same error and the same response. Do not say which check failed.
- A failure is a hard failure. Never act on a message that is only partly verified.
- MUST NOT log keys, shared secrets, plaintext or ciphertext.

## Best practice (the app follows to use the flow)

What the app decides and does to use the flow safely. The library takes the bytes chosen here from the caller and MUST NOT choose them. Examples are non-normative: each app picks its own values.

### Decisions to write down

| Decision | Example (non-normative) | Constraint from the flow |
|----------|-------------------------|------------------------------|
| Curve, KDF and suite version | X25519, HKDF-SHA256, version 1 | The [suite](#suite). The sender MUST NOT choose them, and the recipient MUST NOT read them from the message |
| Public key encodings on the wire and inside `info` | See [Public key encodings](#public-key-encodings) | [Public key validation](#public-key-validation): the party validates what it decodes |
| Salt, `info` layout, label per flow, purpose per key | See [Salt and info](#salt-and-info) | One HKDF call and one `info` per key: [HKDF profile](#hkdf-profile) |
| The flow | One-shot exchange, or authenticated session | None. The app chooses |
| How each party is authenticated | A signed transcript with a registered key | [What ECDH and HKDF do not give](#what-ecdh-and-hkdf-do-not-give) |
| Message limit and lifetime per derived key | A count and a time | [Using the derived key](#using-the-derived-key) |
| One end-to-end test vector | Fixed test keys, `info` and the expected derived key | [Test vectors](#suite). Every implementation MUST pass it |

### Public key encodings

| Use | X25519 | P-256 |
|-----|--------|-------|
| Public key in a payload | Raw 32 bytes | SEC 1 uncompressed, 65 bytes, first byte `0x04` |
| Registered or long-lived key | Raw 32 bytes, or SubjectPublicKeyInfo ([RFC 8410](https://www.rfc-editor.org/rfc/rfc8410)) when the app names it | SubjectPublicKeyInfo DER ([RFC 5480](https://www.rfc-editor.org/rfc/rfc5480)) |
| Public key inside `info` | Raw 32 bytes | SEC 1 uncompressed, 65 bytes |

- Every party MUST use the agreed encoding on the wire. Convert at the edge of each component, once, and nowhere else. See [payload.md](payload.md#design-rules).
- MUST put public keys into `info` in the canonical form of the last row, whatever the wire encoding. Two parties that encode the same key differently derive different keys.

### Salt and info

- Salt: one fixed, non-secret value chosen by the app, such as the flow label. An empty salt only when the app's decisions say so.

`info` layout, fixed by the app and built byte-for-byte the same by both sides. Example (non-normative):

```text
| label | sender public key | recipient public key | identifier | challenge | purpose |
|-------|-------------------|----------------------|------------|-----------|---------|
```

- MUST prefix every field with its length. Bare concatenation lets two different inputs produce the same bytes.
- `label` is `<app>/v1/<flow>`. MUST use a different label per flow.
- Public keys are in role order (sender, then recipient), never sorted by value.
- `purpose` names the key: for example `encrypt sender-to-recipient` and `encrypt recipient-to-sender`. MUST use a different `purpose` for every key.
- Both sides MUST build the salt and `info` from their own state, not from fields the other side supplied.

### Using the derived key

- MUST use the derived key with an authenticated cipher. Nonce, tag and limit rules are in [AES](aes.md#nonce-rules).
- MUST use each derived key for one direction and one purpose.
- MUST define a message limit and a lifetime per derived key, and run a new exchange before either is reached.

### Key handling

- MUST generate key pairs from a cryptographically secure random source.
- MUST generate a P-256 key inside the key store, non-exportable, whenever the platform can. MUST NOT assume a key store holds X25519 keys. If it does not, the key is software and MUST be short-lived, held in memory for the one exchange and never persisted.
- If a software recipient key must be stored between the challenge and the reply, MUST wrap it using the [AES key rules](aes.md#key-handling) and delete it after use.
- Prefer a one-time recipient key pair per exchange. A long-lived recipient key needs a rotation plan, and it loses forward secrecy against its own compromise.
- MUST NOT log, print or send private keys. MUST NOT hard-code keys.
- Treat a lost or invalidated key as unrecoverable. MUST NOT keep encrypted data as the only copy.

### What ECDH and HKDF do not give

Each of these is the caller's job. The decisions and rules above say how.

| Property | Consequence |
|----------|-------------|
| No sender authentication | The caller signs the transcript or authenticates inside the channel |
| No recipient authentication | The caller gets the recipient key over an authenticated channel, or verifies a signature on it |
| No replay protection | The caller uses a single-use challenge, a message ID or a counter in `aad` |
| No forward secrecy against recipient key compromise with a static recipient key | Use a one-time recipient key |
| No confidentiality of the transcript | Public keys and identifiers travel in clear |
| No resistance to a future quantum computer | The caller keeps the suite replaceable |

### Key lifecycle

- A long-lived recipient key follows [the key registry](key-registry.md#key-lifecycle), and the suite version goes in the payload ([payload.md](payload.md#design-rules)).
- MUST define a new-exchange path for a lost or invalidated key.

## Checklist

### Library

- [ ] The agreement and HKDF are vetted and pass the published test vectors
- [ ] The library uses the caller's salt and `info` unchanged and adds no label or layout
- [ ] Sender key pair is new for every exchange and destroyed after the agreement
- [ ] No key pair is used for both agreement and signing
- [ ] The peer public key is validated before every agreement, in every party
- [ ] X25519: length is checked and an all-zero secret ends the exchange
- [ ] P-256: encoding, curve, infinity, range and on-curve are checked, and the secret is 32 bytes
- [ ] The shared secret is never used as a key, and is wiped after derivation
- [ ] Each key has its own HKDF call and its own `info`
- [ ] The derived key is used with an authenticated cipher, with a message limit and a lifetime
- [ ] Private keys are deleted after use or expiry; software keys are never persisted unwrapped
- [ ] One uniform error for all failures
- [ ] No keys, shared secrets or plaintext in logs
- [ ] Failure-case tests exist: all-zero X25519 secret, off-curve P-256 point, point on another curve, point at infinity, compressed point, wrong length, wrong salt, wrong `info`, changed byte

### App

- [ ] Curve, KDF, version, encodings, salt, `info` layout, labels and purposes are written down
- [ ] The shared checklists pass: [challenge](challenge.md#checklist), [payload](payload.md#checklist)
- [ ] One end-to-end test vector passes in every implementation
- [ ] Each key has its own `info` with length-prefixed fields, role-ordered public keys in canonical form, and a distinct `purpose`
- [ ] The recipient key is authenticated, and the sender is authenticated separately
- [ ] The derived key has a message limit and a lifetime
- [ ] Challenge is single-use, expiring, bound to the identifier, and consumed atomically before the agreement
- [ ] Both sides build salt and `info` from their own state
- [ ] Failure-case tests exist: wrong salt, wrong `info`, swapped roles, expired and replayed challenge

## Platform implementations

- [Kotlin / Android](../platforms/kotlin.md)
- [Java / Spring Boot](../platforms/java-spring-boot.md) (recipient only)
- [Swift / iOS](../platforms/swift.md)
- [Flutter / Dart](../platforms/flutter.md)

## References

- [RFC 7748: Elliptic Curves for Security](https://www.rfc-editor.org/rfc/rfc7748)
- [RFC 5869: HKDF](https://www.rfc-editor.org/rfc/rfc5869)
- [RFC 9180: HPKE](https://www.rfc-editor.org/rfc/rfc9180.html)
- [RFC 8410: Algorithm Identifiers for Ed25519, Ed448, X25519 and X448](https://www.rfc-editor.org/rfc/rfc8410)
- [RFC 5480: Elliptic Curve Cryptography Subject Public Key Information](https://www.rfc-editor.org/rfc/rfc5480)
- [NIST SP 800-56A Rev. 3: Pair-Wise Key-Establishment Schemes Using Discrete Logarithm Cryptography](https://csrc.nist.gov/pubs/sp/800/56/a/r3/final)
- [NIST SP 800-56C Rev. 2: Key-Derivation Methods in Key-Establishment Schemes](https://csrc.nist.gov/pubs/sp/800/56/c/r2/final)
- [SEC 1: Elliptic Curve Cryptography](https://www.secg.org/sec1-v2.pdf)
- [NIST SP 800-57 Part 1 Rev. 5: Key Management](https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final)
- [Project Wycheproof test vectors](https://github.com/C2SP/wycheproof)
- [An illustrated guide to elliptic curve cryptography validation (NCC Group)](https://nccgroup.com/uk/research-blog/an-illustrated-guide-to-elliptic-curve-cryptography-validation)
- [NIST SP 800-56C Rev. 2: key-derivation methods](https://csrc.nist.gov/pubs/sp/800/56/c/r2/final): final (August 2020), with a revision planned (note dated 2026-01-06). TODO: read the section on FixedInfo and add its number before citing it for the `info` layout.
- [RFC 9180](https://www.rfc-editor.org/rfc/rfc9180.html) and [RFC 5869](https://www.rfc-editor.org/rfc/rfc5869) are listed in the practice.
