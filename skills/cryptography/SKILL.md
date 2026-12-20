---
name: cryptography
description: >-
  Guides applied cryptography in mobile apps. For each scheme (currently HPKE,
  AES, Ed25519 signatures, ECDSA P-256 signatures, ECDH key agreement with HKDF,
  and RSA) it gives the flow a library implements and the best practice an app
  follows to use it, plus platform notes for Android/Kotlin, iOS/Swift, Flutter
  and Java/Spring Boot. Use when implementing, generating keys for, or reviewing
  encryption, signing, key storage or key exchange code, or when building a
  crypto library.
---

# Cryptography

This file is an entry point. Pick the task and the platform, then read the files named below.

## How to use

Read only what the task needs. Most tasks need this file, one practice file and one platform file.

1. Find the task in the table below and read its practice file. Each one has two parts: Flow and Best practice. Read Flow when you build or review a library or a single primitive call. Read Best practice when you write app code, design message formats, or store keys.
2. Find the platform and read its platform file. It holds the libraries, docs and platform gotchas. Read the sections for your scheme, "Libraries and APIs" and "Gotchas", not the notes of the other schemes.
3. Read a shared file only when the practice file links to it and the task needs that flow.
4. If a task has no practice file yet, say so. Do not invent rules.

## Flow and best practice

| Part | Answers | Owner |
|------|---------|-------|
| Flow | The steps and checks that are the same in every app: suite, nonce, validation, the order of verify and open, challenge consume, envelope checks. | The library implements it |
| Best practice | What the app decides and does to use the flow: what goes into `aad`, `info` and the signed bytes, labels, limits, key storage, rotation, logging. | The app follows it |

The content of `aad`, `info` and the signed bytes is the app's decision, because standards and libraries take those bytes from the caller. The sorting questions are in the repository `AGENTS.md`, section "Flow or best practice?".

## Practices

| Task | Read |
|------|------|
| Public-key encryption / HPKE | [practices/hpke.md](practices/hpke.md) |
| Symmetric encryption / AES | [practices/aes.md](practices/aes.md) |
| Digital signatures / Ed25519 | [practices/ed25519.md](practices/ed25519.md) |
| Digital signatures with a hardware-backed key / ECDSA P-256 | [practices/ecdsa-p256.md](practices/ecdsa-p256.md) |
| Key agreement and key derivation / ECDH (X25519, P-256) and HKDF | [practices/ecdh-hkdf.md](practices/ecdh-hkdf.md) |
| RSA key transport (OAEP) and signatures (PSS), when RSA is required | [practices/rsa.md](practices/rsa.md) |

More practices are added over time as files in `practices/`.

### Shared files

A scheme file links to these. They have the same two parts.

| Topic | Read |
|-------|------|
| Payload header, length checks and encoding | [practices/payload.md](practices/payload.md) |
| Single-use challenge: issue, consume, expire | [practices/challenge.md](practices/challenge.md) |
| Signed-message layout, sign and verify flows, signed payloads | [practices/signed-message.md](practices/signed-message.md) |
| Public key enrollment, key ID, rotation, revocation | [practices/key-registry.md](practices/key-registry.md) |

## Platforms

| Platform | Read |
|----------|------|
| Android / Kotlin | [platforms/kotlin.md](platforms/kotlin.md) |
| iOS / Swift | [platforms/swift.md](platforms/swift.md) |
| Flutter / Dart | [platforms/flutter.md](platforms/flutter.md) (it links to the Kotlin and Swift sections for each scheme; read only those sections) |
| Java / Spring Boot | [platforms/java-spring-boot.md](platforms/java-spring-boot.md) (server side; for Ed25519, ECDSA P-256, ECDH and HKDF, and RSA it covers the recipient only: decrypt, derive and verify) |
