# HPKE: Hybrid Public Key Encryption

Best practice for encrypting a message to a recipient's public key with HPKE ([RFC 9180](https://www.rfc-editor.org/rfc/rfc9180.html)). This file is independent of any language, library or platform. For platform notes, see the files in `../platforms/`.

This file holds only the cryptography. The `info` and `aad` contents (labels, challenges, identifiers), the payload layout, the challenge flow and the business check are the contract of the app that uses HPKE. They are in [the HPKE contract](../contracts/hpke.md), and a library MUST NOT impose them. A library seals and opens with the `info` and `aad` bytes it is given.

Only the holder of the recipient private key can decrypt. The sender needs only the recipient public key.

## Suite and mode

| Item | Choice | RFC 9180 identifier |
|------|--------|---------------------|
| Mode | Base | `0x00` |
| KEM | DHKEM(X25519, HKDF-SHA256) | `0x0020` |
| KDF | HKDF-SHA256 | `0x0001` |
| AEAD | AES-256-GCM | `0x0002` |

Sizes for this suite: `enc` is 32 bytes, the GCM tag is 16 bytes.

- MUST use a vetted HPKE implementation. Never build the scheme from raw primitives.
- Base mode does not authenticate the sender. Authenticate the sender separately.

## Sealed output

The cryptographic output is the encapsulated key, the ciphertext and the tag:

```text
| enc (32 bytes) | ciphertext (message length) | tag (16 bytes) |
```

A library SHOULD return and accept this form without adding a version or a label. Anything the app adds around it is its [contract](../contracts/hpke.md#payload-layout). The output length shows the message length. Pad the message if the length is sensitive.

## Seal and open

- MUST validate the recipient public key (length and encoding) before use (RFC 9180, Section 7.1.4).
- MUST use a fresh ephemeral key for every message. Never reuse `enc`, a context or a nonce.
- MUST pass `info` and `aad` exactly as the caller supplies them. A library MUST NOT add to them or build them. Both sides MUST use the same bytes.
- MUST reject an input shorter than `enc` + tag before opening.
- MUST wipe plaintext buffers after use, where the platform allows it.

`info` and `aad` are authenticated, not encrypted (RFC 9180, Section 8.1). With a single-shot API, everything can go in `info` and `aad` can be empty. What goes in them is the [contract's](../contracts/hpke.md#binding-with-info-and-aad) decision.

## What HPKE does not give you

| Property | Consequence |
|----------|-------------|
| No replay protection (Section 9.7.3) | The caller enforces it, for example with a single-use challenge and expiry |
| No sender authentication in base mode | The caller authenticates the sender separately, or uses an authenticated mode |
| Not forward secret to recipient compromise (Section 9.7.4) | Keep recipient keys short-lived and delete them after use |
| No length hiding (Section 9.7.6) | Pad when length is sensitive |

## Key handling

- MUST NOT log or send the recipient private key, or keep it longer than needed.
- Prefer a one-time key pair per exchange. A long-lived recipient key needs a rotation plan.
- For X25519, the recipient MUST abort if the Diffie-Hellman result is all zeros (RFC 9180, Section 7.1.4).
- Keep any stored key in a platform secure store when one exists.

## Errors

- Any open failure (bad length, wrong key, wrong `info` or `aad`, changed byte) MUST end in the same error and the same response.
- A decrypt failure is a hard failure. Never return partial plaintext.
- MUST NOT log keys, plaintext or ciphertext, even in debug builds you may ship.

## Checklist

- [ ] The implementation is vetted
- [ ] The library uses the caller's `info` and `aad` unchanged and adds no label or layout
- [ ] Recipient public key is validated before use
- [ ] Fresh ephemeral key for every message
- [ ] Input length is checked before opening
- [ ] An all-zero X25519 result aborts
- [ ] One uniform error for all failures
- [ ] No keys, plaintext or ciphertext in logs
- [ ] Failure-case tests exist: wrong key, wrong `info`, wrong `aad`, changed byte, short input

## Platform implementations

- [Kotlin / Android](../platforms/kotlin.md)
- [Java / Spring Boot](../platforms/java-spring-boot.md)
- [Swift / iOS](../platforms/swift.md)
- [Flutter / Dart](../platforms/flutter.md)

## References

- [RFC 9180: Hybrid Public Key Encryption](https://www.rfc-editor.org/rfc/rfc9180.html)
