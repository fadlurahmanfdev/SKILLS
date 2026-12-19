# ECDH and HKDF: Key Agreement

Rules for agreeing on a symmetric key with elliptic-curve Diffie-Hellman over X25519 ([RFC 7748](https://www.rfc-editor.org/rfc/rfc7748)) or NIST P-256 ([NIST SP 800-56A](https://csrc.nist.gov/pubs/sp/800/56/a/r3/final)), and deriving keys from the result with HKDF ([RFC 5869](https://www.rfc-editor.org/rfc/rfc5869)). This file is independent of any language, library or platform. For platform notes, see the files in `../platforms/`.

The output is a key for [AES](aes.md) or another authenticated cipher. Agreement does not hide, sign or authenticate anything on its own.

## When to use it

- Prefer [HPKE](hpke.md) when a sender encrypts one message to a recipient public key. It already combines agreement, derivation and encryption in a vetted scheme.
- Use this file when the contract needs a key for several messages or both directions, or when a peer that does not speak HPKE requires raw agreement and derivation.
- MUST NOT build a custom hybrid scheme from these steps when HPKE fits.

## Roles

| Role | Holds | Does |
|------|-------|------|
| Sender | A fresh ephemeral key pair for each exchange, and the recipient public key | Agrees, derives, encrypts |
| Recipient | The private key that matches the public key it issued, for this exchange only | Validates the sender public key, agrees, derives, decrypts |

- MUST use ephemeral-to-recipient agreement. The sender key pair is new for every exchange.
- MUST NOT use static-to-static agreement unless the contract names it. It gives the same key every time and no forward secrecy.
- MUST NOT use one key pair for agreement and for signing. One key, one purpose.
- MUST NOT convert a signing key into an agreement key, or the reverse.

## Suite

Use one suite and write it, the encodings and the derivation profile below into the API contract between the parties.

| Item | Choice |
|------|--------|
| Curve | X25519 (default), or NIST P-256 when the private key must live in secure hardware or a peer requires it. Never both for one key ID |
| Shared secret | X25519: 32 bytes. P-256: the 32-byte x-coordinate, big-endian, left-padded |
| KDF | HKDF-SHA256 |
| Derived key | 32 bytes per key, for AES-256-GCM |
| Version | One byte in the payload that names the suite |

- MUST fix the curve, the KDF and the encodings in the contract. The sender MUST NOT choose them, and the recipient MUST NOT read them from the message.
- MUST NOT switch curve or KDF for a flow without a new version in the payload.
- MUST use a vetted implementation for the agreement and for HKDF. Never write the curve arithmetic. An HKDF built on a vetted HMAC is acceptable only when no vetted HKDF is available, and it MUST pass the RFC 5869 test vectors.
- MUST pass the published test vectors for the curve (RFC 7748 for X25519, NIST or Wycheproof for P-256) and for HKDF.

## Public key encodings

| Use | X25519 | P-256 |
|-----|--------|-------|
| Public key in a payload | Raw 32 bytes | SEC 1 uncompressed, 65 bytes, first byte `0x04` |
| Registered or long-lived key | Raw 32 bytes, or SubjectPublicKeyInfo ([RFC 8410](https://www.rfc-editor.org/rfc/rfc8410)) when the contract names it | SubjectPublicKeyInfo DER ([RFC 5480](https://www.rfc-editor.org/rfc/rfc5480)) |
| Public key inside `info` | Raw 32 bytes | SEC 1 uncompressed, 65 bytes |

- Every party MUST use the contract encoding on the wire. Convert at the edge of each component, once, and nowhere else.
- MUST put public keys into `info` in the canonical form of the last row, whatever the wire encoding. Two parties that encode the same key differently derive different keys.
- MUST reject compressed and hybrid P-256 encodings unless the contract names them.

## Public key validation

- MUST validate the peer public key before every agreement, in every party.
- X25519: MUST check the length is exactly 32 bytes. MUST check that the shared secret is not all zero, in constant time, and MUST end the exchange when it is. This rejects small-order inputs.
- P-256: MUST apply the checks in the [ECDSA P-256 verification profile](ecdsa-p256.md#verification-profile): contract encoding, P-256 curve identifier, not the point at infinity, coordinates in range, point on the curve. Never assume the decoder checks them. A point off the curve enables an invalid-curve attack.
- P-256: MUST check that the shared secret is exactly 32 bytes. If a library returns fewer bytes after trimming leading zero bytes, MUST left-pad it. MUST end the exchange on the point at infinity.
- MUST NOT accept a long-term peer public key from the message. Take it from the registry, or from an authenticated source named in the contract. Only the sender ephemeral key travels in the payload, and it is validated like any other.

## Shared secret handling

- MUST NOT use the shared secret as a key, directly or after truncation.
- MUST NOT derive keys with a bare hash of the shared secret.
- MUST pass the shared secret through HKDF in the same call path that produced it, and MUST wipe it as soon as the keys are derived.
- MUST NOT log, store, send or cache the shared secret, or reuse it for a second exchange.

## HKDF profile

| Input | Rule |
|-------|------|
| Input keying material | The shared secret and nothing else. MUST NOT mix in a password or a counter |
| Salt | One fixed, non-secret value from the contract, such as the flow label. MUST NOT be chosen by the sender. An empty salt only when the contract says so |
| `info` | The layout below. A different value for every derived key |
| Output length | Exactly the key size needed, at most 255 times the hash output (8,160 bytes for SHA-256) |

`info` layout, fixed in the contract and built byte-for-byte the same by both sides:

```text
| label | sender public key | recipient public key | identifier | challenge | purpose |
```

- MUST prefix every field with its length. Bare concatenation lets two different inputs produce the same bytes.
- `label` is `<app>/v1/<flow>`. MUST use a different label per flow.
- Public keys are in role order (sender, then recipient), never sorted by value.
- `purpose` names the key: for example `encrypt sender-to-recipient` and `encrypt recipient-to-sender`. MUST use a different `purpose` for every key.
- MUST derive each key with its own HKDF call and its own `info`. MUST NOT cut several keys from one long output.
- MUST NOT use one derived key for two jobs, such as encryption and a MAC.
- MUST NOT use the platform's other derivation functions (for example ANSI X9.63 or Concat KDF) unless the contract names one, and then both sides use it.

## Authentication

Agreement authenticates no one. A derived key proves only that both sides share it.

- The sender MUST obtain the recipient public key over an authenticated channel, or verify a signature on it with a registered or pinned recipient signing key.
- The recipient MUST authenticate the sender separately: a signature over the transcript with a registered signing key ([Ed25519](ed25519.md#signed-message) or [ECDSA P-256](ecdsa-p256.md)), or an authenticated step inside the encrypted channel.
- A signed transcript MUST include the label, both public keys, the identifier and the challenge, with length-prefixed fields. See the [signed message rules](ed25519.md#signed-message).
- Key confirmation comes from the first message that opens under the derived key. For the sender to know the recipient derived the same key, the recipient MUST return a message sealed under the other direction key.

## Using the derived key

- MUST use the derived key with an authenticated cipher. Nonce, tag, `aad` and limit rules are in [AES](aes.md#nonce-rules).
- MUST use each derived key for one direction and one purpose.
- MUST define a message limit and a lifetime per derived key, and run a new exchange before either is reached.
- MUST NOT resume or cache a derived key across exchanges unless the contract defines it.

## Flow A: one-shot exchange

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

- Sender: MUST validate the recipient public key and `expires_at` before use. MUST create a new ephemeral key pair for every exchange. MUST NOT reuse a recipient public key beyond the challenge it came with. MUST destroy the ephemeral private key right after the agreement.
- Recipient: MUST follow the order of the [HPKE verify flow](hpke.md#verify-flow-recipient): load and bind the challenge to the identifier, consume it atomically, check expiry, check the payload, then agree, derive and open. MUST delete the recipient private key once the challenge is consumed or expired.
- MUST check the payload length and format before the agreement.
- Both sides MUST build the salt and `info` from their own state, not from fields the other side supplied.

## Flow B: authenticated session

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

- Both parties MUST use ephemeral keys, and both MUST destroy the private keys once the keys are derived.
- Both signatures MUST cover both public keys and the challenge. Each party verifies with a registered or pinned key, never with a key from the message.
- Registration of signing keys follows [public key registration](ed25519.md#public-key-registration).
- The session ends with the key lifetime. A new session needs a new exchange.

## Key handling

- MUST generate key pairs from a cryptographically secure random source.
- MUST generate a P-256 key inside the key store, non-exportable, whenever the platform can. MUST NOT assume a key store holds X25519 keys. If it does not, the key is software and MUST be short-lived, held in memory for the one exchange and never persisted.
- If a software recipient key must be stored between the challenge and the reply, MUST wrap it using the [AES key rules](aes.md#key-handling) and delete it after use.
- Prefer a one-time recipient key pair per challenge. A long-lived recipient key needs a key ID in the payload and a rotation plan, and it loses forward secrecy against its own compromise.
- MUST NOT log, print or send private keys. MUST NOT hard-code keys.
- Treat a lost or invalidated key as unrecoverable. MUST define a new-exchange path, and MUST NOT keep encrypted data as the only copy.
- Version the suite in the payload so it can be replaced later.

## What ECDH and HKDF do not give

| Property | Consequence |
|----------|-------------|
| No sender authentication | Sign the transcript or authenticate inside the channel |
| No recipient authentication | Get the recipient key over an authenticated channel, or verify a signature on it |
| No replay protection | Use a single-use challenge, a message ID or a counter in `aad` |
| No forward secrecy against recipient key compromise with a static recipient key | Use a one-time recipient key, or Flow B |
| No confidentiality of the transcript | Public keys and identifiers travel in clear |
| No resistance to a future quantum computer | Keep the suite versioned |

## Errors

- Any failure (bad length, bad encoding, wrong curve, off-curve key, all-zero secret, wrong salt or `info`, wrong key, changed byte, expired or replayed challenge) MUST end in the same error and the same response. Do not say which check failed.
- A failure is a hard failure. Never act on a message that is only partly verified.
- Use one response for unknown identifier and wrong key, so callers cannot enumerate accounts.
- MUST NOT log keys, shared secrets, plaintext, ciphertext or challenges. Log the event with the key ID only.

## Checklist

- [ ] Curve, KDF, version, encodings, salt, `info` layout, labels and purposes are written in the contract
- [ ] The agreement and HKDF are vetted and pass the published test vectors
- [ ] One end-to-end test vector in the contract (fixed test keys, `info`, expected derived key) passes in every implementation
- [ ] Sender key pair is new for every exchange and destroyed after the agreement
- [ ] No key pair is used for both agreement and signing
- [ ] The peer public key is validated before every agreement, in every party
- [ ] X25519: length is checked and an all-zero secret ends the exchange
- [ ] P-256: encoding, curve, infinity, range and on-curve are checked, and the secret is 32 bytes
- [ ] The shared secret is never used as a key, and is wiped after derivation
- [ ] Each key has its own HKDF call and its own `info` with length-prefixed fields, role-ordered public keys in canonical form, and a distinct `purpose`
- [ ] The recipient key is authenticated, and the sender is authenticated separately
- [ ] The derived key is used with an authenticated cipher, with a message limit and a lifetime
- [ ] Challenge is single-use, expiring, bound to the identifier, and consumed atomically before the agreement
- [ ] Private keys are deleted after use or expiry; software keys are never persisted unwrapped
- [ ] One uniform error for all failures
- [ ] No keys, shared secrets, plaintext or challenges in logs
- [ ] Failure-case tests exist: all-zero X25519 secret, off-curve P-256 point, point on another curve, point at infinity, compressed point, wrong length, wrong salt, wrong `info`, swapped roles, changed byte, expired and replayed challenge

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
