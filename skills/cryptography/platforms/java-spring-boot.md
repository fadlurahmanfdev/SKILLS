# Java / Spring Boot

Platform reference for cryptography in server-side Java and Spring Boot. The rules live in the practice files; this file only says which libraries and platform features to use.

- Practice: [HPKE](../practices/hpke.md)
- Practice: [AES](../practices/aes.md)
- Practice: [Ed25519](../practices/ed25519.md) (recipient only)
- Practice: [RSA](../practices/rsa.md) (recipient only)
- Practice: [ECDSA P-256](../practices/ecdsa-p256.md) (recipient only)
- Practice: [ECDH and HKDF](../practices/ecdh-hkdf.md) (recipient only)

Shared files: [payload](../practices/payload.md), [challenge](../practices/challenge.md), [signed message](../practices/signed-message.md), [key registry](../practices/key-registry.md), and the scheme file for each section below.

The server sections below show how Spring Boot enforces the app's decisions (challenge store, replay store, key registry, message layouts). The decisions are in the Best practice part of each scheme file in `../practices/`, and the values come from them. Nothing here is part of a crypto library. Read the rows by what they name: a row that names a challenge, a replay or message-ID store, the key registry or a rebuilt message enforces the app's decisions. A row that names a JDK or library class uses the library, and follows the practice.

## Libraries and APIs

Prefer a vetted implementation. Do not build a scheme from raw primitives.

| Need | Use | Notes |
|------|-----|-------|
| HPKE (JDK) | `Cipher` with the `HPKE` algorithm name (SunJCE), tracked in [JDK-8325448](https://bugs.openjdk.org/browse/JDK-8325448) | Built on the [KEM API (JEP 452, JDK 21)](https://openjdk.org/jeps/452) and the [KDF API (JEP 510, JDK 25)](https://openjdk.org/jeps/510). TODO: confirm the JDK release that ships the HPKE cipher in the JDK release notes before recommending it. |
| HPKE (library) | [Bouncy Castle `org.bouncycastle.crypto.hpke`](https://downloads.bouncycastle.org/java/docs/bcprov-jdk18on-javadoc/org/bouncycastle/crypto/hpke/HPKE.html) | Use when the project's JDK has no HPKE cipher. Check the Javadoc that matches the version you depend on. |
| Symmetric encryption helpers | [Spring Security Crypto](https://docs.spring.io/spring-security/reference/7.0.2/features/integrations/cryptography.html) | `AesGcmBytesEncryptor` is the authenticated option. Avoid the CBC encryptor, which is not authenticated. |
| Ed25519 verify (JDK) | `Signature` and `KeyFactory` with the `Ed25519` algorithm, `EdECPublicKeySpec`, `NamedParameterSpec.ED25519` | Added by [JEP 339](https://openjdk.org/jeps/339) (JDK 15). TODO: confirm in the JDK Javadoc, and confirm whether verification rejects a scalar half not smaller than the group order and small-order points |
| Ed25519 verify (library) | [Bouncy Castle `Ed25519Signer`](https://downloads.bouncycastle.org/java/docs/bcprov-jdk18on-javadoc/org/bouncycastle/crypto/signers/Ed25519Signer.html) | Use when the project's JDK is older than 15. TODO: confirm the strictness of the version you depend on |
| RSA decrypt and verify (JDK) | `Cipher` (`RSA/ECB/OAEPPadding`) with an explicit `OAEPParameterSpec`, and `Signature` (`RSASSA-PSS`) with an explicit `PSSParameterSpec` | Always pass the spec. `OAEPWithSHA-256AndMGF1Padding` and `OAEPParameterSpec.DEFAULT` use SHA-1 for MGF1 (see [JDK-8022669](https://bugs.openjdk.org/browse/JDK-8022669) and [JDK-8284919](https://bugs.openjdk.org/browse/JDK-8284919)). TODO: confirm the `PSSParameterSpec` argument order and salt length in the JDK Javadoc |
| RSA (library) | Bouncy Castle (`RSAEngine` with `OAEPEncoding`, `PSSSigner`) | Use when the JDK path is not enough. TODO: confirm the class names and constructor arguments against the Javadoc that matches your version |
| ECDSA P-256 verify (JDK) | `Signature` with `SHA256withECDSAinP1363Format` (raw `r ‖ s`) or `SHA256withECDSA` (DER), `KeyFactory` `EC`, curve name `secp256r1` | Names are in the [standard algorithm names](https://docs.oracle.com/en/java/javase/21/docs/specs/security/standard-names.html). The page says the P1363 format is the concatenation of `r` and `s` in raw bytes. TODO: confirm the JDK release that added the P1363 names |
| ECDSA P-256 verify (library) | Bouncy Castle (`ECDSASigner` with `ECPublicKeyParameters`, or its JCA provider) | Use when the project's JDK path is not enough. TODO: confirm the class names, and whether it validates the public key, against the Javadoc that matches your version |
| X25519 and ECDH P-256 agreement (JDK) | `KeyPairGenerator` (`XDH` with `NamedParameterSpec.X25519`, or `EC` with `ECGenParameterSpec("secp256r1")`), `KeyFactory`, `KeyAgreement` (`XDH` or `ECDH`) | X25519 was added by [JEP 324](https://openjdk.org/jeps/324) (JDK 11). TODO: confirm in the JDK Javadoc whether the provider rejects an all-zero X25519 result and checks that a P-256 point is on the curve |
| X25519 and ECDH (library) | Bouncy Castle agreement classes | Use when the project's JDK path is not enough. TODO: confirm the class names, and whether they validate public keys, against the Javadoc that matches your version |
| HKDF (JDK 25 and later) | `KDF.getInstance("HKDF-SHA256")` with `HKDFParameterSpec` | [JEP 510](https://openjdk.org/jeps/510) finalizes the KDF API in JDK 25. TODO: confirm the `HKDFParameterSpec` methods for extract, salt, expand and `info` in the JDK Javadoc |
| HKDF (older JDK) | Bouncy Castle [`HKDFBytesGenerator`](https://downloads.bouncycastle.org/java/docs/bcprov-jdk18on-javadoc/org/bouncycastle/crypto/generators/HKDFBytesGenerator.html) with `HKDFParameters` | Implements RFC 5869. An absent salt means `HashLen` zero bytes: pass the agreed salt explicitly. Check the Javadoc that matches the version you depend on |
| Key custody | Secrets manager, KMS or HSM | TODO: add official links for the target environment. Do not keep private keys in `application.yml` or in source control. |

Pick the JDK API when the project's Java version allows it, otherwise the library. Record the choice in the app, not here.

## Mapping practice rules to Spring Boot

| Rule | Spring Boot / Java feature |
|------|----------------------------|
| Private keys must not be exportable or committed | Load keys from a KMS/HSM or secret store at startup; inject through a `@Configuration` bean, not a property literal |
| One unique name per key | A key identifier (alias or key ID) per purpose, kept in configuration |
| Fail hard on decrypt errors | Let the exception propagate to an error handler that returns a generic error; never return partial plaintext |
| No secrets in logs | Exclude key, plaintext and ciphertext fields from logging and from `toString()` |
| One recipient key pair per challenge (ECDH and HKDF) | Create it when the challenge is issued, and delete it when the challenge is consumed or expires. See [ECDH and HKDF on the server](#ecdh-and-hkdf-on-the-server) |

## AES-GCM on the server

Maps the rules in [the AES practice](../practices/aes.md#encrypt) to Java. The version byte, key ID, label and `aad` contents are the app's [decisions](../practices/aes.md#best-practice-the-app-follows-to-use-the-flow), not part of the library. The recipient steps are in [the decrypt flow](../practices/aes.md#decrypt-flow-recipient).

| Rule | Spring Boot / Java |
|------|--------------------|
| Transformation | `Cipher.getInstance("AES/GCM/NoPadding")`. The [`Cipher` reference](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/javax/crypto/Cipher.html) lists it as supported on every Java platform |
| Tag and nonce | `GCMParameterSpec(128, nonce)`. The first argument is the tag length in bits, the second the IV bytes ([`GCMParameterSpec`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/javax/crypto/spec/GCMParameterSpec.html)). Read the nonce from the payload on decrypt. TODO: confirm the nonce length the JDK requires |
| Unique nonce | The `Cipher` reference says GCM needs a unique IV per key, and to re-initialize with a different IV after each encryption. Generate the nonce from a secure random source for every message, or let the provider create it, and read it back |
| Bind `aad` | Call `cipher.updateAAD(...)` with the bytes the app built, before any `update` or `doFinal`, with the same bytes on both sides |
| Open | `doFinal` over `ciphertext ‖ tag`. Check the payload length (header + nonce + tag) before the call |
| Uniform error | A bad tag throws `AEADBadTagException`, a subclass of `BadPaddingException`. Catch it with `GeneralSecurityException` and `RuntimeException` and rethrow one exception type. Map it to one response in a `@ControllerAdvice` |
| Use plaintext after the tag | Use the result of `doFinal` only. TODO: confirm in the JDK docs whether plaintext from `update` can be released before the tag is verified, and avoid `update` until then |
| Wipe | `Arrays.fill` on the key bytes and plaintext in a `finally` block |
| Instances | A new `Cipher` per call (it is not thread-safe) |

## HPKE verification on the server

Maps the steps in [the verify flow](../practices/hpke.md#verify-flow-recipient) to Spring Boot and Java. The load, consume and expiry rules are in [the challenge flow](../practices/challenge.md#design-rules).

| Step | Spring Boot / Java |
|------|--------------------|
| Load challenge, check it belongs to the identifier | Repository lookup by identifier, then compare the challenge value |
| Consume atomically | A JPA `@Modifying` update (`... WHERE identifier = ? AND challenge = ?`) that returns the row count; continue only when it is `1`. Do not wrap the consume and the later decrypt in one rollback-able `@Transactional`, or a failed login would give the challenge back |
| Check expiry | Compare `Instant.now()` with the stored expiry after consuming |
| Check payload | Decode Base64 and check the length before calling HPKE |
| Open | Bouncy Castle `HPKE.open(...)`. Create a new `HPKE` instance per call; it keeps state and is not thread-safe |
| Delete the private key | Delete the challenge row on success, and delete expired rows from a `@Scheduled` job |
| One uniform error | Catch `InvalidCipherTextException` and `RuntimeException` around `open` and rethrow one exception type. Map it to one response in a `@ControllerAdvice` |
| Compare secrets | `MessageDigest.isEqual` on bytes, or a password hash verifier |

## Ed25519 verification on the server

This server is the recipient (verifier). It holds registered public keys and verifies; the sender (signer) is a client app. Maps the steps in [the verify flow](../practices/signed-message.md#verify-flow-recipient), [flow A](../practices/signed-message.md#flow-a-challenge-response-proof-of-key-possession) and [flow B](../practices/signed-message.md#flow-b-signed-payload) to Spring Boot and Java.

| Step | Spring Boot / Java |
|------|--------------------|
| Check the payload | Decode Base64, then check the signature is 64 bytes, the key is 32 bytes and the body is within the size limit, before any crypto call |
| Load the registered key | Repository lookup by identifier and key ID. Require status active. An unknown, revoked or retired key ends in the uniform error |
| Consume the challenge | Same atomic update as the HPKE row: a JPA `@Modifying` update that returns the row count, and continue only when it is `1`. Consume even if verification fails. See [HPKE verification on the server](#hpke-verification-on-the-server) |
| Check freshness and replay | Compare `Instant.now()` with the expiry after consuming. For signed payloads, insert the message ID under a unique constraint, or into a cache with a TTL, and treat a duplicate as a replay |
| Clean up | Delete expired challenge rows and message IDs in a `@Scheduled` job |
| Rebuild the signed message | Build the bytes in one shared method, with the layout from your [decisions](../practices/signed-message.md#signed-message), from server state and the request body. Never take the label, challenge or identifier from request fields that the sender chose |
| Verify | Create a new `Signature` per call (it is not thread-safe), `initVerify` with the registered key, `update` with the rebuilt bytes, then `verify` with the 64-byte signature |
| Use the content | Call the service method only after `verify` returns true, so the signed content never reaches business code earlier |
| One uniform error | Catch `SignatureException`, `InvalidKeyException`, `IllegalArgumentException` and `RuntimeException` around the checks and rethrow one exception type. Map it to one response in a `@ControllerAdvice` |

## Ed25519 public key registry

| Rule | Spring Boot / Java |
|------|--------------------|
| Store the raw public key | Keep the 32-byte key in a `byte[]` column with key ID, owner, status and created-at. TODO: confirm in the JDK docs how to convert between the raw 32 bytes and an `EdECPublicKey` before writing this code |
| Authenticated enrollment | Allow registration only on an authenticated endpoint, so the owner comes from the session and not from the request body |
| Proof of possession | Create a challenge, require a signature over it from the new key, and persist the key only after it verifies |
| Rotation and revocation | Allow several active keys per owner. Revoking sets a status, it does not delete the row, so old signatures stay explainable |
| Never overwrite a key | A new public key for an existing owner is a new row and a new enrollment |

## RSA decryption and verification on the server

This server is the recipient. It **decrypts** wrapped keys and **verifies** signatures. It never encrypts to a client, never signs client-facing data, and never creates keys for a client. The sender is the Android, iOS or Flutter app. Maps [the RSA decrypt flow](../practices/rsa.md#decrypt-flow-recipient) and [the RSA sign and verify flow](../practices/rsa.md#sign-and-verify-flow), with the rules in [the RSA practice](../practices/rsa.md#unwrap), to Spring Boot and Java.

### Decrypt

| Step | Spring Boot / Java |
|------|--------------------|
| Check the payload | Decode Base64, check the version, and check the wrapped key is exactly the modulus length before any crypto call |
| Load the private key | By key ID from a KMS, HSM or secret store, through a `@Configuration` bean. An unknown or retired key ends in the uniform error. Never `application.yml` or source |
| Unwrap | `Cipher` `RSA/ECB/OAEPPadding` in decrypt mode with an explicit `OAEPParameterSpec` set to the digest and MGF1 pair in the app's decisions. Create a new `Cipher` per call. Never `PKCS1Padding` |
| Check the unwrapped key | It MUST be exactly 32 bytes. Treat any other length as a failure with the same error |
| Decrypt the data | AES-GCM with the unwrapped key and the same `aad`, as in [the AES decrypt flow](../practices/aes.md#decrypt-flow-recipient) and [AES-GCM on the server](#aes-gcm-on-the-server) |
| One uniform error | Catch `BadPaddingException`, `IllegalBlockSizeException`, `GeneralSecurityException` and `RuntimeException` around the whole sequence, and rethrow one exception type. Map it to one response in a `@ControllerAdvice` |
| Do not leak timing | Do the same work on every failure path where you can. Do not return early on a padding error before the AES step. Do not add a log line that names the failing step |
| Rate limit | A rate limiter per source (for example in a filter) on the decrypt endpoint, and an alert on repeated failures |
| Wipe | Clear the unwrapped key `byte[]` and the plaintext after use |

### MGF1 interop (high priority)

| Rule | Spring Boot / Java |
|------|--------------------|
| App may use SHA-1 for MGF1 | The Android Keystore uses SHA-1 as the OAEP MGF1 digest by default, while the OAEP digest is SHA-256. See [the Android gotcha](kotlin.md#gotchas) |
| Match the agreed values | Build `OAEPParameterSpec("SHA-256", "MGF1", <MGF1ParameterSpec from the app's decisions>, PSource.PSpecified.DEFAULT)`. Do not guess, and do not use `OAEPParameterSpec.DEFAULT` |
| Test it | Decrypt a payload made by a real Android Keystore key and an iOS key before release. A mismatch shows as a padding failure on every message |

### Verify

| Step | Spring Boot / Java |
|------|--------------------|
| Load the registered key | Repository lookup by identifier and key ID, status active. Unknown, revoked or retired fails with the uniform error |
| Check the key | Decode with `KeyFactory` and `X509EncodedKeySpec`. Require the modulus `bitLength()` in 2048 to 4096 and the exponent 65537. Check this at enrollment and again on load |
| Check the signature | Its length MUST equal the modulus length, in bytes, before `verify` |
| Rebuild the message | From server state, as in [the Ed25519 verify table](#ed25519-verification-on-the-server). Never from fields the sender chose |
| Verify | New `Signature` per call (not thread-safe): `RSASSA-PSS`, `setParameter` with the `PSSParameterSpec` from the app's decisions, `initVerify`, `update`, `verify` |
| Challenge and replay | Atomic consume, freshness and message-ID store as in [the HPKE](#hpke-verification-on-the-server) and [Ed25519](#ed25519-verification-on-the-server) tables |
| Legacy peer | PKCS#1 v1.5 verification only when the app's decisions name that peer, behind its own method and name. It never signs |
| Use the content | Only after `verify` returns true |

### Registry and key custody

| Rule | Spring Boot / Java |
|------|--------------------|
| Store the public key | X.509 encoded bytes, with key ID, owner, status, key size, protection level (reported at enrollment) and created-at |
| Enrollment | Authenticated session, then proof of possession: the new key signs an enrollment challenge before it is stored (see [enrollment](../practices/key-registry.md#enrollment)) |
| Reject small keys | A key below 2048 bits is rejected at enrollment. Keep 2048 keys from the fallback only if the app's decisions allow them |
| Decrypt key custody | KMS or HSM. TODO: confirm that the target service supports an RSA 3072 key with OAEP SHA-256 and the MGF1 hash you need before recommending one |
| Rotation | New key ID encrypts; the old key only decrypts until retired, then is destroyed |

## ECDSA P-256 verification on the server

This server is the recipient (verifier). It holds registered public keys and verifies; the sender (signer) is a client app. Maps the steps in [the verify flow](../practices/signed-message.md#verify-flow-recipient), [flow A and flow B](../practices/signed-message.md#flow-a-challenge-response-proof-of-key-possession) and [the ECDSA P-256 notes](../practices/ecdsa-p256.md#best-practice-the-app-follows-to-use-the-flow) to Spring Boot and Java. The challenge, freshness, replay and cleanup rows are the same as in [the Ed25519 verify table](#ed25519-verification-on-the-server).

| Step | Spring Boot / Java |
|------|--------------------|
| Check the payload | Decode Base64. For raw, check the signature is exactly 64 bytes. For DER, check it is strict DER (see the encoding rows below). Check the body size, before any crypto call |
| Load the registered key | Repository lookup by identifier and key ID. Require status active, and require the stored curve to be P-256. An unknown, revoked or retired key ends in the uniform error |
| Decode the key | `KeyFactory.getInstance("EC")` with `X509EncodedKeySpec`. Then check the key is on `secp256r1`: compare the `ECParameterSpec` of the decoded `ECPublicKey` with the P-256 parameters from `AlgorithmParameters.getInstance("EC")` initialised with `ECGenParameterSpec("secp256r1")` |
| Check the point | The JDK docs for `ECPublicKeySpec` and `KeyFactory` do not state that the point is checked to be on the curve (they state only that the point at infinity is rejected). MUST check it yourself: `y² ≡ x³ + ax + b (mod p)` with the P-256 parameters, and `x`, `y` in `[0, p-1]`. Do it at enrollment and again on load. TODO: confirm the current JDK behaviour in the release notes before removing the check |
| Rebuild the signed message | Build the bytes in one shared method, with the layout from your [decisions](../practices/ecdsa-p256.md#best-practice-the-app-follows-to-use-the-flow), from server state and the request body. Never take them from fields the sender chose |
| Verify raw | New `Signature` per call (not thread-safe): `SHA256withECDSAinP1363Format`, `initVerify` with the registered key, `update` with the rebuilt bytes, `verify` with the 64-byte signature |
| Verify DER | Same with `SHA256withECDSA`. Reject a signature that is not strict DER before the call, because the JDK may accept encodings the practice rejects. TODO: confirm how the JDK treats BER and extra bytes |
| `r` and `s` range | The practice requires rejecting `r` or `s` equal to 0 or not smaller than `n`. Check it in your own code for raw (split the 64 bytes into two `BigInteger`s) and do not rely on the JDK's behaviour |
| Twin signature | Apply the app's policy. By default accept both `(r, s)` and `(r, n-s)`, and never treat the signature bytes as unique |
| Use the content | Call the service method only after `verify` returns true |
| One uniform error | Catch `SignatureException`, `InvalidKeyException`, `InvalidKeySpecException`, `IllegalArgumentException` and `RuntimeException` around the checks and rethrow one exception type. Map it to one response in a `@ControllerAdvice` |

### ECDSA P-256 public key registry

| Rule | Spring Boot / Java |
|------|--------------------|
| Store the public key | The X.509 encoded bytes in a `byte[]` column, with key ID, owner, status, curve, protection level (reported at enrollment) and created-at |
| Authenticated enrollment | Allow registration only on an authenticated endpoint, so the owner comes from the session and not from the request body |
| Validate first | Run the decode, curve and point checks above before creating the challenge for proof of possession |
| Proof of possession | Create a challenge, require a signature over it from the new key, and persist the key only after it verifies |
| Protection level policy | Reject a software key for a flow that requires hardware. When proof is required, verify the attestation chain on the server. TODO: confirm the verification steps for the Android and Apple attestation formats before writing this code |
| Rotation and revocation | Several active keys per owner. Revoking sets a status and keeps the row. A new public key for an existing owner is a new row and a new enrollment |

## ECDH and HKDF on the server

This server is the recipient. It issues the recipient key pair and challenge, and derives the key; the sender is a client app. Maps the steps in [Flow A](../practices/ecdh-hkdf.md#flow-a-one-shot-exchange) and [Flow B](../practices/ecdh-hkdf.md#flow-b-authenticated-session) to Spring Boot and Java. The load, atomic consume, expiry and cleanup rows are the same as in [the HPKE verify table](#hpke-verification-on-the-server).

| Step | Spring Boot / Java |
|------|--------------------|
| Issue the challenge | A new `KeyPairGenerator` pair (`XDH` with `NamedParameterSpec.X25519`, or `EC` with `secp256r1`) for every challenge. Store the challenge, the expiry, the public key, and the private key as PKCS#8 bytes encrypted with a key from the secrets manager (see the [AES key rules](../practices/aes.md#key-handling)). Never store it as plain text in the database, a cache or a log |
| Load and consume | As in the HPKE verify table: repository lookup, a JPA `@Modifying` update that returns the row count, expiry checked after consuming |
| Check the payload | Decode Base64 and check the length before any crypto call: 32 bytes for an X25519 key, 65 bytes starting with `0x04` for a P-256 key, plus the nonce and tag sizes |
| Validate the sender key (X25519) | Reverse the 32 little-endian bytes into a `BigInteger` and build the key with `KeyFactory` (`XDH`) and `XECPublicKeySpec(NamedParameterSpec.X25519, u)`. TODO: confirm on the `XECPublicKeySpec` Javadoc |
| Validate the sender key (P-256) | Split `x` and `y`, build an `ECPoint` and an `ECPublicKeySpec` with the P-256 parameters, then run the range and on-curve checks from [the ECDSA P-256 rows](#ecdsa-p-256-verification-on-the-server). Do not assume the JDK checks the point |
| Agree | A new `KeyAgreement` per call (`XDH` or `ECDH`): `init(recipientPrivateKey)`, `doPhase(senderPublicKey, true)`, `generateSecret()` as `byte[]`. X25519: reject an all-zero result with `MessageDigest.isEqual`. P-256: require 32 bytes, and left-pad if a `BigInteger` path trimmed leading zero bytes |
| Rebuild salt and `info` | One shared method with the layout from your [decisions](../practices/ecdh-hkdf.md#salt-and-info), from server state and the parsed keys. Encode the sender public key from the parsed key into the canonical form (X25519 raw, P-256 uncompressed), never copy the received bytes. Never take any field from what the sender chose |
| Derive | JDK 25 and later: the `KDF` API. Older JDK: Bouncy Castle `HKDFBytesGenerator`. One call per key, each with its own `info`. A new instance per call |
| Open | `Cipher` (`AES/GCM/NoPadding`) with `GCMParameterSpec(128, nonce)` and `updateAAD`, as in [AES-GCM on the server](#aes-gcm-on-the-server) |
| Delete the private key | Delete the row on success, and delete expired rows from a `@Scheduled` job |
| Wipe | `Arrays.fill` on the secret, the derived key bytes and the decrypted private key bytes in a `finally` block |
| One uniform error | Catch `GeneralSecurityException`, `IllegalArgumentException` and `RuntimeException` around the steps and rethrow one exception type. Map it to one response in a `@ControllerAdvice` |
| Flow B signatures | Verify the sender signature with the [ECDSA P-256](#ecdsa-p-256-verification-on-the-server) or [Ed25519](#ed25519-verification-on-the-server) rows, over a transcript that holds both public keys. Sign the reply with a key held as in [Server-held signing keys](#server-held-signing-keys) |

## Server-held signing keys

Use this only if the server must sign something itself, such as a signed response. It is not the client flow.

- Keep the private key in a KMS or HSM, loaded through a `@Configuration` bean. Never keep it in `application.yml` or in source control.
- TODO: confirm that the target KMS or HSM supports Ed25519 before recommending one. If it does not, say so and ask the user how to proceed.
- For ECDSA P-256, a KMS or HSM may return a DER signature. Convert to the agreed encoding with the tested converter before sending it to a client that expects raw `r ‖ s`. TODO: confirm that the target service supports P-256 signing with SHA-256 and which encoding it returns.

## Gotchas

- Bouncy Castle reports an all-zero X25519 Diffie-Hellman result as a `RuntimeException`, not a checked exception. Catch it in the same place as decrypt failures.
- Keep logs free of keys, challenges, plaintext and ciphertext. Request-logging libraries can capture the body, so exclude those fields.
- Register a security provider (such as Bouncy Castle) explicitly if you use it, and do not let it silently replace the default provider.
- Keep key material in `byte[]` or `char[]` where you can and clear it after use; `String` values linger in memory.
- Spring Security's text encryptors that rely on a fixed IV are not recommended for queryable text. Do not use them for new data.
- Rotating a key needs a key-ID stored with each ciphertext, or old data becomes undecryptable.
- Ed25519: do not log signatures, challenges or message bodies. Request-logging libraries can capture the body, so exclude those fields.
- Ed25519: never use signature bytes as a cache key or a deduplication key. Use the message ID.
- Ed25519: if Bouncy Castle is registered as a provider, keep the provider choice explicit when you create the `Signature`, so the verification behaviour does not change with provider order.
- RSA: never use `OAEPWithSHA-256AndMGF1Padding` or `OAEPParameterSpec.DEFAULT` alone. Both leave MGF1 on SHA-1 and break interop silently.
- RSA: decryption is the oracle boundary. Keep the response body, status and, where you can, the time the same for every failure.
- RSA: do not log wrapped keys, unwrapped keys, signatures or plaintext. Request-logging libraries can capture the body.
- RSA: PSS signatures are randomized. Do not use signature bytes as a cache or deduplication key.
- Ed25519: a valid signature is not authorization. Check that the signer may perform the action after `verify` succeeds.
- ECDSA P-256: a valid signature is not authorization. Check that the signer may perform the action after `verify` succeeds.
- ECDSA P-256: never use signature bytes as a cache or deduplication key. A signature has a twin that also verifies. Use the message ID.
- ECDSA P-256: `SHA256withECDSA` (DER) and `SHA256withECDSAinP1363Format` (raw) differ only in encoding. A raw signature passed to the DER algorithm fails on every message, and the reverse. Test a payload from a real Android and iOS client before release.
- ECDSA P-256: if Bouncy Castle is registered as a provider, name the provider when you create the `Signature` and the `KeyFactory`, so the behaviour does not change with provider order.
- ECDSA P-256: do not log signatures, challenges or message bodies.
- ECDH and HKDF: `KeyAgreement`, `Cipher` and `KDF` instances are not thread-safe. Create one per call.
- ECDH and HKDF: the stored recipient private key is the secret that matters most. Encrypt it at rest, and delete it with the challenge. A leaked key reads every exchange that used it.
- ECDH and HKDF: Bouncy Castle `HKDFBytesGenerator` with no salt uses `HashLen` zero bytes. The client uses the agreed salt, so pass it explicitly.
- ECDH and HKDF: `BigInteger` drops leading zero bytes. Left-pad P-256 coordinates and the shared secret to 32 bytes, and reverse X25519 bytes between the wire form and `BigInteger`.
- ECDH and HKDF: if Bouncy Castle is registered as a provider, name the provider when you create the `KeyAgreement`, so the behaviour does not change with provider order.
- ECDH and HKDF: do not log keys, shared secrets, challenges, plaintext or ciphertext.

## References

- [RFC 8017: PKCS #1 v2.2](https://www.rfc-editor.org/rfc/rfc8017.html)
- [`OAEPParameterSpec`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/javax/crypto/spec/OAEPParameterSpec.html)
- [`PSSParameterSpec`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/security/spec/PSSParameterSpec.html)
- [JEP 339: Edwards-Curve Digital Signature Algorithm (EdDSA)](https://openjdk.org/jeps/339)
- [Bouncy Castle `Ed25519Signer` Javadoc](https://downloads.bouncycastle.org/java/docs/bcprov-jdk18on-javadoc/org/bouncycastle/crypto/signers/Ed25519Signer.html)
- [RFC 8032: EdDSA](https://www.rfc-editor.org/rfc/rfc8032.html)
- [Java security standard algorithm names](https://docs.oracle.com/en/java/javase/21/docs/specs/security/standard-names.html)
- [`ECPublicKeySpec`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/security/spec/ECPublicKeySpec.html)
- [FIPS 186-5: Digital Signature Standard](https://csrc.nist.gov/pubs/fips/186-5/final)
- [JEP 452: Key Encapsulation Mechanism API](https://openjdk.org/jeps/452)
- [JEP 510: Key Derivation Function API](https://openjdk.org/jeps/510)
- [JDK-8325448: Hybrid Public Key Encryption](https://bugs.openjdk.org/browse/JDK-8325448)
- [Bouncy Castle HPKE Javadoc](https://downloads.bouncycastle.org/java/docs/bcprov-jdk18on-javadoc/org/bouncycastle/crypto/hpke/HPKE.html)
- [Spring Security: cryptography](https://docs.spring.io/spring-security/reference/7.0.2/features/integrations/cryptography.html)
- [RFC 9180: HPKE](https://www.rfc-editor.org/rfc/rfc9180)
- [JEP 324: Key Agreement with Curve25519 and Curve448](https://openjdk.org/jeps/324)
- [RFC 7748: Elliptic Curves for Security](https://www.rfc-editor.org/rfc/rfc7748)
- [RFC 5869: HKDF](https://www.rfc-editor.org/rfc/rfc5869)
- [Bouncy Castle `HKDFBytesGenerator` Javadoc](https://downloads.bouncycastle.org/java/docs/bcprov-jdk18on-javadoc/org/bouncycastle/crypto/generators/HKDFBytesGenerator.html)
