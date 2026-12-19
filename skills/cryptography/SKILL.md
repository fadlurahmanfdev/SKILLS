---
name: cryptography
description: >-
  Guides applied cryptography in mobile apps: best practices for a scheme
  (currently HPKE, AES, Ed25519 signatures, ECDSA P-256 signatures, ECDH key
  agreement with HKDF, and RSA), the contract an app defines around each scheme,
  plus platform notes for Android/Kotlin, iOS/Swift, Flutter and Java/Spring Boot. Use when implementing, generating keys
  for, or reviewing encryption, signing, key storage or key exchange code.
---

# Cryptography

This file is an entry point. Pick the task and the platform, then read the files named below.

## How to use

1. Find the task in the table below and read its practice file first. It holds the cryptographic rules and do/don'ts and is not tied to any language or app.
2. Find the platform and read its platform file. It holds the libraries, docs and platform gotchas.
3. Read the contract file of the scheme, then the shared contract files it links to, only when you design the message formats and flows of an app.
4. If a task has no practice file yet, say so. Do not invent rules.

## Best practice and contract are separate

| Kind | Answers | Read |
|------|---------|------|
| Best practice | How to use the primitive and its keys safely. A library can enforce it. | `practices/` |
| Contract design rule | How an app builds the bytes and flows around the primitive. Only the caller can enforce it. | `contracts/`, "Design rules" |
| Contract value | The label, layout, sizes and windows one app chooses. It differs per app. | Not in this skill. Each contract lists it as a decision with a non-normative example. |

A library signs, seals and derives with the bytes its caller passes, unchanged. The sorting questions are in the repository `AGENTS.md`, section "Practice or contract?".

## Practices (what to do)

| Task | Read |
|------|------|
| Public-key encryption / HPKE | [practices/hpke.md](practices/hpke.md) |
| Symmetric encryption / AES | [practices/aes.md](practices/aes.md) |
| Digital signatures / Ed25519 | [practices/ed25519.md](practices/ed25519.md) |
| Digital signatures with a hardware-backed key / ECDSA P-256 | [practices/ecdsa-p256.md](practices/ecdsa-p256.md) |
| Key agreement and key derivation / ECDH (X25519, P-256) and HKDF | [practices/ecdh-hkdf.md](practices/ecdh-hkdf.md) |
| RSA key transport (OAEP) and signatures (PSS), when RSA is required | [practices/rsa.md](practices/rsa.md) |

More practices are added over time as files in `practices/`.

## Contracts (what an app defines)

| Task | Read |
|------|------|
| Public-key encryption / HPKE | [contracts/hpke.md](contracts/hpke.md) |
| Symmetric encryption / AES | [contracts/aes.md](contracts/aes.md) |
| Digital signatures / Ed25519 | [contracts/ed25519.md](contracts/ed25519.md) |
| Digital signatures with a hardware-backed key / ECDSA P-256 | [contracts/ecdsa-p256.md](contracts/ecdsa-p256.md) |
| Key agreement and key derivation / ECDH and HKDF | [contracts/ecdh-hkdf.md](contracts/ecdh-hkdf.md) |
| RSA key transport and signatures | [contracts/rsa.md](contracts/rsa.md) |

### Shared contracts

A scheme contract links to these. Read them with it.

| Topic | Read |
|-------|------|
| Payload header, length checks and encoding | [contracts/payload.md](contracts/payload.md) |
| Single-use challenge: issue, consume, expire | [contracts/challenge.md](contracts/challenge.md) |
| Signed-message layout, sign and verify flows, signed payloads | [contracts/signed-message.md](contracts/signed-message.md) |
| Public key enrollment, key ID, rotation, revocation | [contracts/key-registry.md](contracts/key-registry.md) |

## Platforms (how, on this platform)

| Platform | Read |
|----------|------|
| Android / Kotlin | [platforms/kotlin.md](platforms/kotlin.md) |
| iOS / Swift | [platforms/swift.md](platforms/swift.md) |
| Flutter / Dart | [platforms/flutter.md](platforms/flutter.md) (also read the Kotlin and Swift files it links to) |
| Java / Spring Boot | [platforms/java-spring-boot.md](platforms/java-spring-boot.md) (server side; for Ed25519, ECDSA P-256, ECDH and HKDF, and RSA it covers the recipient only: decrypt, derive and verify) |
