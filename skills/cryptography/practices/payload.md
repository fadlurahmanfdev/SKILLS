# Payload Envelope

The bytes an app puts around the output of a library: header, version, key ID and wire encoding. This file is independent of any language, library or platform. Every scheme file links here.

The library returns and accepts its own output (a sealed message, a signature, a wrapped key) with no version, key ID or label, and runs the envelope checks in the Flow part. The header fields and widths are the app's decisions in the Best practice part. Examples use neutral placeholders such as `<app>/v1/<flow>` and are non-normative.

## Flow (the library implements)

The steps and checks a library implements. They are the same in every app.

### Design rules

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

The library output differs per scheme. See each scheme file for its example.

## Best practice (the app follows to use the flow)

What the app decides and does to use the flow safely. The library takes the bytes chosen here from the caller and MUST NOT choose them. Examples are non-normative: each app picks its own values.

### Decisions to write down

| Decision | Example (non-normative) | Constraint from the flow |
|----------|-------------------------|------------------------------|
| Header fields and their order | `version`, then `key ID`, then the library output | The library output is nested unchanged: see the sealed output of [HPKE](hpke.md#sealed-output) and [AES](aes.md#sealed-output) |
| Width of the version and the key ID | 1 byte and 4 bytes | None. The app chooses |
| Which fields have a fixed width and which have a length prefix | Fixed width for the header, a length prefix for every variable-length field | None. The app chooses |
| Maximum payload size | One limit for the whole app | Practices ask for a size limit instead of unbounded input: [Ed25519](ed25519.md#signing), [AES](aes.md#large-data-and-streams) |
| Wire text encoding | Base64 | None. The app chooses |

## Checklist

- [ ] Header fields, widths, order, size limit and wire encoding are written down
- [ ] The library output is nested unchanged
- [ ] The header holds a version and a key ID, and the key ID is also bound into the authenticated context
- [ ] Length, version and key are checked before the library is called
- [ ] Failure-case tests exist: unknown version, unknown or retired key, short payload, key ID swapped inside the payload

## References

- [RFC 9052, Section 4.3: externally supplied data](https://www.rfc-editor.org/rfc/rfc9052.html): fixed widths or length prefixes, a defined order, identical bytes on both sides.
