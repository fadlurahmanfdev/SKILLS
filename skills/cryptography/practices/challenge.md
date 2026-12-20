# Single-Use Challenge

How a recipient issues a challenge and the sender answers it: an encrypted request, a signature or a key agreement. This file is independent of any language, library or platform. The HPKE, ECDH and HKDF, and signature schemes share it.

The Flow part is the order of steps a library runs: issue, bind, consume atomically, expire. Lifetime, storage and the response policy are the app's decisions in the Best practice part. Examples use neutral placeholders such as `<app>/v1/<flow>` and are non-normative.

## Flow (the library implements)

The steps and checks a library implements. They are the same in every app.

### Challenge flow

```mermaid
sequenceDiagram
    participant S as Sender
    participant R as Recipient
    S->>R: 1. request (identifier)
    Note over R: create challenge<br/>store it with identifier and expiry
    R->>S: 2. challenge, expires_at (plus a public key when the flow needs one)
    Note over S: check expiry<br/>build the answer bound to the challenge
    S->>R: 3. identifier, challenge, answer
    Note over R: load, bind, consume atomically<br/>check expiry, then the scheme's checks
```

The answer and the recipient's scheme checks are in the scheme file: [HPKE](hpke.md), [ECDH and HKDF](ecdh-hkdf.md), [signed message](signed-message.md#flow-a-challenge-response-proof-of-key-possession).

### Design rules

The recipient does the cheap, state-changing steps first, in this order:

1. **Load and bind:** the challenge MUST exist and belong to the claimed identifier.
2. **Consume atomically:** proceed only if exactly one record changed, so concurrent requests cannot both pass. Consume even if a later step fails.
3. **Check expiry** after consuming, so an expired challenge is also gone.
4. **Check the payload:** length and format, before any library call. See [the payload envelope](payload.md).
5. **Run the scheme's checks** (open, derive or verify).
6. **Clean up** the state the challenge owned, such as a private key made for this request, once it is consumed or expired. Delete expired ones on a schedule.
7. **Business check last** (the app's own check, for example a secret compare). It is not part of the scheme.

Sender rules:

- MUST check `expires_at` locally and fail early.
- MUST NOT reuse a recipient public key beyond the challenge it came with.

Challenge rules:

- MUST bind the challenge to the identifier, and make it single-use and short-lived.
- MUST NOT reuse a challenge for another identifier or flow.

## Best practice (the app follows to use the flow)

What the app decides and does to use the flow safely. The library takes the bytes chosen here from the caller and MUST NOT choose them. Examples are non-normative: each app picks its own values.

### Decisions to write down

| Decision | Example (non-normative) | Constraint from the flow |
|----------|-------------------------|------------------------------|
| Challenge value and where it comes from | A random value from the platform's secure random source | None in the practices |
| Lifetime (`expires_at`) | A short window, for example two minutes | None. The app chooses |
| Where the state is stored | A record keyed by identifier and challenge, with an expiry | None. The app chooses |
| Cleanup of expired state | A scheduled job | Private keys that belong to a challenge are deleted after use or expiry: [HPKE](hpke.md#key-handling), [ECDH and HKDF](ecdh-hkdf.md#key-handling) |
| What the answer is bound to | The identifier and the flow | Practices say replay protection is the caller's job: [HPKE](hpke.md#what-hpke-does-not-give-you), [Ed25519](ed25519.md#what-ed25519-does-not-give) |

### Responses

- Use one response for unknown identifier and wrong secret or bad signature, so callers cannot enumerate accounts.
- MUST NOT log challenges or message content. Log the event with the key ID only.
- Rate-limit and alert on repeated failures per source.

## Checklist

- [ ] Challenge lifetime, storage and cleanup are written down
- [ ] Challenge is single-use, expiring, bound to the identifier, and consumed atomically before the scheme's checks
- [ ] Per-challenge private keys are deleted after use or expiry, and expired ones are cleaned on a schedule
- [ ] One response for unknown identifier and failed check, and no challenge in logs
- [ ] Failure-case tests exist: expired challenge, replayed challenge, challenge of another identifier

## References

- [W3C Web Authentication Level 3, Sections 7.1 and 7.2](https://www.w3.org/TR/webauthn-3/): the relying party issues a challenge for a registration or authentication ceremony. TODO: read Section 13.4.3 (cryptographic challenges) and add the minimum challenge length and the single-use rule before stating them as rules.
- [RFC 9449, Sections 4.2 and 4.3: DPoP](https://www.rfc-editor.org/rfc/rfc9449.html): a server-provided nonce that the proof must repeat, and a creation-time window.
- [RFC 9180, Section 9.7.3: replay protection](https://www.rfc-editor.org/rfc/rfc9180.html): HPKE gives no replay protection of its own, so the app adds it.
