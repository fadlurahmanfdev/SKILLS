# ECDH and HKDF: Key Agreement

Best practice for agreeing on a symmetric key with elliptic-curve Diffie-Hellman over X25519 ([RFC 7748](https://www.rfc-editor.org/rfc/rfc7748)) or NIST P-256 ([NIST SP 800-56A](https://csrc.nist.gov/pubs/sp/800/56/a/r3/final)), and deriving keys from the result with HKDF ([RFC 5869](https://www.rfc-editor.org/rfc/rfc5869)). This file is independent of any language, library or platform. For platform notes, see the files in `../platforms/`.

This file holds only the cryptography. The salt and `info` contents (labels, public keys, identifiers, challenges, purposes), the wire encodings, the exchange flows and the authentication of the parties are the contract of the app that uses the agreement. They are in [the ECDH and HKDF contract](../contracts/ecdh-hkdf.md), and a library MUST NOT impose them. A library agrees and derives with the salt and `info` bytes it is given.

The output is a key for [AES](aes.md) or another authenticated cipher. Agreement does not hide, sign or authenticate anything on its own.

## When to use it

- Prefer [HPKE](hpke.md) when a sender encrypts one message to a recipient public key. It already combines agreement, derivation and encryption in a vetted scheme.
- Use this file when a key is needed for several messages or both directions, or when a peer that does not speak HPKE requires raw agreement and derivation.
- MUST NOT build a custom hybrid scheme from these steps when HPKE fits.

## Roles

| Role | Holds | Does |
|------|-------|------|
| Sender | A fresh ephemeral key pair for each exchange, and the recipient public key | Agrees, derives, encrypts |
| Recipient | The private key that matches the public key it issued, for this exchange only | Validates the sender public key, agrees, derives, decrypts |

- MUST use ephemeral-to-recipient agreement. The sender key pair is new for every exchange.
- MUST NOT use static-to-static agreement unless a peer requires it. It gives the same key every time and no forward secrecy.
- MUST NOT use one key pair for agreement and for signing. One key, one purpose.
- MUST NOT convert a signing key into an agreement key, or the reverse.

## Suite

| Item | Choice |
|------|--------|
| Curve | X25519 (default), or NIST P-256 when the private key must live in secure hardware or a peer requires it. Never both for one key |
| Shared secret | X25519: 32 bytes. P-256: the 32-byte x-coordinate, big-endian, left-padded |
| KDF | HKDF-SHA256 |
| Derived key | 32 bytes per key, for AES-256-GCM |

- The sender MUST NOT choose the curve or the KDF, and the recipient MUST NOT read them from the message. The [contract](../contracts/ecdh-hkdf.md#decisions-to-write-down) fixes them.
- MUST use a vetted implementation for the agreement and for HKDF. Never write the curve arithmetic. An HKDF built on a vetted HMAC is acceptable only when no vetted HKDF is available, and it MUST pass the RFC 5869 test vectors.
- MUST pass the published test vectors for the curve (RFC 7748 for X25519, NIST or Wycheproof for P-256) and for HKDF.

## Public key validation

- MUST validate the peer public key before every agreement, in every party.
- X25519: MUST check the length is exactly 32 bytes. MUST check that the shared secret is not all zero, in constant time, and MUST end the exchange when it is. This rejects small-order inputs.
- P-256: MUST apply the checks in the [ECDSA P-256 verification profile](ecdsa-p256.md#verification-profile): encoding, P-256 curve identifier, not the point at infinity, coordinates in range, point on the curve. Never assume the decoder checks them. A point off the curve enables an invalid-curve attack.
- P-256: MUST check that the shared secret is exactly 32 bytes. If a library returns fewer bytes after trimming leading zero bytes, MUST left-pad it. MUST end the exchange on the point at infinity.
- MUST reject compressed and hybrid P-256 encodings unless a peer requires them.
- MUST NOT accept a long-term peer public key from the message it protects. Take it from a registry or another authenticated source.

## Shared secret handling

- MUST NOT use the shared secret as a key, directly or after truncation.
- MUST NOT derive keys with a bare hash of the shared secret.
- MUST pass the shared secret through HKDF in the same call path that produced it, and MUST wipe it as soon as the keys are derived, where the platform allows it.
- MUST NOT log, store, send or cache the shared secret, or reuse it for a second exchange.

## HKDF profile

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

## Using the derived key

- MUST use the derived key with an authenticated cipher. Nonce, tag and limit rules are in [AES](aes.md#nonce-rules).
- MUST use each derived key for one direction and one purpose.
- MUST define a message limit and a lifetime per derived key, and run a new exchange before either is reached.

## Key handling

- MUST generate key pairs from a cryptographically secure random source.
- MUST generate a P-256 key inside the key store, non-exportable, whenever the platform can. MUST NOT assume a key store holds X25519 keys. If it does not, the key is software and MUST be short-lived, held in memory for the one exchange and never persisted.
- If a software recipient key must be stored between the challenge and the reply, MUST wrap it using the [AES key rules](aes.md#key-handling) and delete it after use.
- Prefer a one-time recipient key pair per exchange. A long-lived recipient key needs a rotation plan, and it loses forward secrecy against its own compromise.
- MUST NOT log, print or send private keys. MUST NOT hard-code keys.
- Treat a lost or invalidated key as unrecoverable. MUST NOT keep encrypted data as the only copy.

## What ECDH and HKDF do not give

Each of these is the caller's job. The [contract](../contracts/ecdh-hkdf.md) says how.

| Property | Consequence |
|----------|-------------|
| No sender authentication | The caller signs the transcript or authenticates inside the channel |
| No recipient authentication | The caller gets the recipient key over an authenticated channel, or verifies a signature on it |
| No replay protection | The caller uses a single-use challenge, a message ID or a counter in `aad` |
| No forward secrecy against recipient key compromise with a static recipient key | Use a one-time recipient key |
| No confidentiality of the transcript | Public keys and identifiers travel in clear |
| No resistance to a future quantum computer | The caller keeps the suite replaceable |

## Errors

- Any failure (bad length, bad encoding, wrong curve, off-curve key, all-zero secret, wrong salt or `info`, wrong key, changed byte) MUST end in the same error and the same response. Do not say which check failed.
- A failure is a hard failure. Never act on a message that is only partly verified.
- MUST NOT log keys, shared secrets, plaintext or ciphertext.

## Checklist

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
