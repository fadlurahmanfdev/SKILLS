# HPKE: Hybrid Public Key Encryption

Best practice for encrypting a message to a recipient's public key with HPKE ([RFC 9180](https://www.rfc-editor.org/rfc/rfc9180.html)). This file is independent of any language, library or platform. For platform notes, see the files in `../platforms/`.

## What HPKE is

HPKE combines three parts:

| Part | Job |
|------|-----|
| KEM (Key Encapsulation Mechanism) | Sender and recipient agree on a shared secret. The sender outputs a public value `enc`. |
| KDF (Key Derivation Function) | Turns the shared secret and context into an encryption key and a base nonce. |
| AEAD (Authenticated Encryption with Associated Data) | Encrypts the message and detects any change to it. |

Only the holder of the recipient private key can decrypt. The sender needs only the recipient public key.

## Suite and mode

Use one suite and mode, and write them into the API contract between sender and recipient.

| Item | Choice | RFC 9180 identifier |
|------|--------|---------------------|
| Mode | Base | `0x00` |
| KEM | DHKEM(X25519, HKDF-SHA256) | `0x0020` |
| KDF | HKDF-SHA256 | `0x0001` |
| AEAD | AES-256-GCM | `0x0002` |

Sizes for this suite: `enc` is 32 bytes, the GCM tag is 16 bytes.

Base mode does not authenticate the sender: anyone with the recipient public key can produce a valid message. Any client authentication is a separate concern and outside this file.

## Payload layout

Fix one layout in the contract and keep it identical on both sides, for example:

```text
| enc (32 bytes) | ciphertext (message length) | tag (16 bytes) |
```

The payload length shows the message length. HPKE does not hide it (RFC 9180, Section 9.7.6). Pad the message if the length is sensitive.

## Request flow (sender)

The recipient issues a short-lived, single-use challenge together with a public key. The sender encrypts to that key.

```mermaid
sequenceDiagram
    participant S as Sender
    participant R as Recipient
    S->>R: 1. request (identifier)
    Note over R: create key pair for this request<br/>store private key, challenge, expiry
    R->>S: 2. challenge, recipient public key, expires_at
    Note over S: check key length and expiry<br/>create fresh ephemeral key<br/>encrypt with info and aad
    S->>R: 3. challenge, identifier, payload (enc + ciphertext + tag)
```

Sender rules:
- MUST validate the recipient public key (correct length and encoding) before use (RFC 9180, Section 7.1.4).
- MUST use a fresh ephemeral key for every message. Never reuse `enc`, a context or a nonce.
- MUST check `expires_at` locally and fail early instead of sending a stale request.
- MUST NOT reuse a recipient public key beyond the challenge it came with.
- MUST wipe plaintext buffers after use.

## Verify flow (recipient)

Do the cheap, state-changing checks before the expensive and sensitive ones, and consume the challenge before decrypting.

```mermaid
sequenceDiagram
    participant S as Sender
    participant R as Recipient
    S->>R: payload + challenge + identifier
    R->>R: 1. load challenge, check it belongs to the identifier
    R->>R: 2. consume the challenge atomically (single use)
    R->>R: 3. check expiry
    R->>R: 4. check payload length and format
    R->>R: 5. open with private key, info and aad
    R->>R: 6. delete the private key
    R->>R: 7. apply the business check (constant-time compare / hash verify)
    R-->>S: result (one uniform error on any failure)
```

Steps:
1. **Load and bind:** the challenge MUST exist and MUST belong to the claimed identifier.
2. **Consume atomically:** mark it used with one atomic operation and proceed only if exactly one record changed. Two concurrent requests must not both pass. Consume even if a later step fails, so a challenge works once.
3. **Check expiry** after consuming, so an expired challenge is also gone.
4. **Check the payload:** decode it, and reject it if it is shorter than `enc` + tag for the suite.
5. **Open** with the recipient private key, and the same `info` and `aad` the sender used.
6. **Delete the private key** once the challenge is consumed or expired. Also delete expired ones on a schedule, because abandoned challenges still hold a private key.
7. **Business check last:** compare secrets in constant time, or verify against a password hash. Never store a received password in plain text.

## Binding with info and aad

`info` and `aad` are authenticated, not encrypted (RFC 9180, Section 8.1). A change to either makes decryption fail.

| Parameter | Use for | Example |
|-----------|---------|---------|
| `info` | Context fixed for the whole exchange: protocol label, version, flow | `<app>/v1/<flow>` |
| `aad` | Values that vary per message: challenge, identifier | `challenge || identifier` |

- MUST use a different `info` per flow, so a payload for one flow cannot be opened in another.
- SHOULD bind the challenge and identifier into `info` or `aad`. A fixed `info` alone does not tie a payload to one request or user.
- With a single-shot API, put everything in `info` and leave `aad` empty (RFC 9180, Section 8.1).
- Both sides MUST build `info` and `aad` byte-for-byte the same way.

## What HPKE does not give you

| Property | Consequence |
|----------|-------------|
| No replay protection (Section 9.7.3) | Enforce it yourself with the single-use challenge and expiry |
| No sender authentication in base mode | Authenticate the sender separately, or use an authenticated mode |
| Not forward secret to recipient compromise (Section 9.7.4) | Keep recipient private keys short-lived or rotate them, and delete them after use |
| Does not hide message length (Section 9.7.6) | Pad when length is sensitive |

## Key handling

- The recipient private key is secret. Never log it, send it or keep it longer than needed.
- A one-time key pair per challenge gives the shortest key lifetime. A long-lived recipient key needs a key ID in the payload and a rotation plan.
- Reject invalid public keys. For X25519, the recipient MUST abort if the Diffie-Hellman result is all zeros (RFC 9180, Section 7.1.4).
- Use a platform secure store for any key you keep, when one exists.

## Errors

- Any open failure (bad length, wrong key, wrong `info` or `aad`, changed byte) MUST end in the same error and the same response. Do not say which check failed.
- A decrypt failure is a hard failure. Never return partial plaintext.
- Use one response for unknown identifier and wrong secret, so callers cannot enumerate accounts.
- Log the event without keys, plaintext, ciphertext or the challenge value.

## Do and don't

Do:
- Use one fixed suite, written in the contract.
- Make the challenge single-use, short-lived and bound to the identifier.
- Create a new HPKE context for every message.
- Test the failure cases: wrong key, wrong `info`, changed byte, short payload, expired and replayed challenge.

Don't:
- Reuse an ephemeral key, nonce, context or challenge.
- Decrypt before checking and consuming the challenge.
- Return different errors for different failures.
- Log keys, plaintext or ciphertext, even in debug builds you may ship.
- Build the scheme from raw primitives. Use a vetted HPKE implementation.
- Store received secrets in plain text.

## Checklist

- [ ] Suite, mode, payload layout, `info` and `aad` are written in the contract
- [ ] Recipient public key is validated before use
- [ ] Fresh ephemeral key for every message
- [ ] Challenge is single-use, expiring, and bound to the identifier
- [ ] Challenge is consumed atomically before decrypting
- [ ] Payload length is checked before opening
- [ ] `info` differs per flow, and the challenge and identifier are bound in
- [ ] One uniform error for all failures
- [ ] Private key deleted after use or expiry; expired ones cleaned on a schedule
- [ ] No keys, plaintext or ciphertext in logs
- [ ] Failure-case tests exist

## Platform implementations

- [Kotlin / Android](../platforms/kotlin.md)
- [Java / Spring Boot](../platforms/java-spring-boot.md)
- [Swift / iOS](../platforms/swift.md)
- [Flutter / Dart](../platforms/flutter.md)

## References

- [RFC 9180: Hybrid Public Key Encryption](https://www.rfc-editor.org/rfc/rfc9180.html)
