# Java / Spring Boot

Platform reference for cryptography in server-side Java and Spring Boot. The rules live in the practice files; this file only says which libraries and platform features to use.

- Practice: [HPKE](../practices/hpke.md)

## Libraries and APIs

Prefer a vetted implementation. Do not build a scheme from raw primitives.

| Need | Use | Notes |
|------|-----|-------|
| HPKE (JDK) | `Cipher` with the `HPKE` algorithm name (SunJCE), tracked in [JDK-8325448](https://bugs.openjdk.org/browse/JDK-8325448) | Built on the [KEM API (JEP 452, JDK 21)](https://openjdk.org/jeps/452) and the [KDF API (JEP 510, JDK 25)](https://openjdk.org/jeps/510). TODO: confirm the JDK release that ships the HPKE cipher in the JDK release notes before recommending it. |
| HPKE (library) | [Bouncy Castle `org.bouncycastle.crypto.hpke`](https://downloads.bouncycastle.org/java/docs/bcprov-jdk18on-javadoc/org/bouncycastle/crypto/hpke/HPKE.html) | Use when the project's JDK has no HPKE cipher. Check the Javadoc that matches the version you depend on. |
| Symmetric encryption helpers | [Spring Security Crypto](https://docs.spring.io/spring-security/reference/7.0.2/features/integrations/cryptography.html) | `AesGcmBytesEncryptor` is the authenticated option. Avoid the CBC encryptor, which is not authenticated. |
| Key custody | Secrets manager, KMS or HSM | TODO: add official links for the target environment. Do not keep private keys in `application.yml` or in source control. |

Pick the JDK API when the project's Java version allows it, otherwise the library. Record the choice in the app, not here.

## Mapping practice rules to Spring Boot

| Rule | Spring Boot / Java feature |
|------|----------------------------|
| Private keys must not be exportable or committed | Load keys from a KMS/HSM or secret store at startup; inject through a `@Configuration` bean, not a property literal |
| One unique name per key | A key identifier (alias or key ID) per purpose, kept in configuration |
| Fail hard on decrypt errors | Let the exception propagate to an error handler that returns a generic error; never return partial plaintext |
| No secrets in logs | Exclude key, plaintext and ciphertext fields from logging and from `toString()` |

## HPKE verification on the server

Maps the steps in [the verify flow](../practices/hpke.md#verify-flow-recipient) to Spring Boot and Java.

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

## Gotchas

- Bouncy Castle reports an all-zero X25519 Diffie-Hellman result as a `RuntimeException`, not a checked exception. Catch it in the same place as decrypt failures.
- Keep logs free of keys, challenges, plaintext and ciphertext. Request-logging libraries can capture the body, so exclude those fields.
- Register a security provider (such as Bouncy Castle) explicitly if you use it, and do not let it silently replace the default provider.
- Keep key material in `byte[]` or `char[]` where you can and clear it after use; `String` values linger in memory.
- Spring Security's text encryptors that rely on a fixed IV are not recommended for queryable text. Do not use them for new data.
- Rotating a key needs a key-ID stored with each ciphertext, or old data becomes undecryptable.

## References

- [JEP 452: Key Encapsulation Mechanism API](https://openjdk.org/jeps/452)
- [JEP 510: Key Derivation Function API](https://openjdk.org/jeps/510)
- [JDK-8325448: Hybrid Public Key Encryption](https://bugs.openjdk.org/browse/JDK-8325448)
- [Bouncy Castle HPKE Javadoc](https://downloads.bouncycastle.org/java/docs/bcprov-jdk18on-javadoc/org/bouncycastle/crypto/hpke/HPKE.html)
- [Spring Security: cryptography](https://docs.spring.io/spring-security/reference/7.0.2/features/integrations/cryptography.html)
- [RFC 9180: HPKE](https://www.rfc-editor.org/rfc/rfc9180)
