# Contract: Payload Envelope

What the parties that exchange cryptographic payloads MUST agree on and write down: the bytes an app puts around the output of a library. This file is independent of any language, library or platform. It is shared by every scheme contract.

**The contract belongs to the app, not to a crypto library.** A library returns and accepts its own output (a sealed message, a signature, a wrapped key) with no version, key ID or label. The app builds the envelope around that output. A library MUST NOT add it. Every example below uses neutral placeholders such as `<app>/v1/<flow>`. Pick your own.

## Decisions to write down

| Decision | Example (non-normative) | Constraint from the practice |
|----------|-------------------------|------------------------------|
| Header fields and their order | `version`, then `key ID`, then the library output | The library output is nested unchanged: see the sealed output of [HPKE](../practices/hpke.md#sealed-output) and [AES](../practices/aes.md#sealed-output) |
| Width of the version and the key ID | 1 byte and 4 bytes | None. The app chooses |
| Which fields have a fixed width and which have a length prefix | Fixed width for the header, a length prefix for every variable-length field | None. The app chooses |
| Maximum payload size | One limit for the whole app | Practices ask for a size limit instead of unbounded input: [Ed25519](../practices/ed25519.md#signing), [AES](../practices/aes.md#large-data-and-streams) |
| Wire text encoding | Base64 | None. The app chooses |

## Design rules

- MUST fix one layout and keep it identical on both sides.
- MUST nest the library output unchanged. Never re-encode or reorder it.
- MUST put a version in the header, so the suite can be replaced later. MUST NOT switch a flow from one scheme to another without a new version.
- The key ID is for finding the key. MUST also bind it into the authenticated context of the scheme (the `aad` or the signed message), so it cannot be swapped.
- MUST check these before calling the library, and fail with the one uniform error: the total length (at least the header plus the smallest library output), a known version, and a known, active key.
- MUST name one wire text encoding for every binary field. Convert at the edge of each component, once, and nowhere else.

For example, an encrypted payload and a signature payload can share one header:

```text
| version (1 byte) | key ID (4 bytes) | library output |
```

The library output differs per scheme. See each scheme contract for its example.

## Checklist

- [ ] Header fields, widths, order, size limit and wire encoding are written down
- [ ] The library output is nested unchanged
- [ ] The header holds a version and a key ID, and the key ID is also bound into the authenticated context
- [ ] Length, version and key are checked before the library is called
- [ ] Failure-case tests exist: unknown version, unknown or retired key, short payload, key ID swapped inside the payload

## References

- [RFC 9052, Section 4.3: externally supplied data](https://www.rfc-editor.org/rfc/rfc9052.html): fixed widths or length prefixes, a defined order, identical bytes on both sides.
