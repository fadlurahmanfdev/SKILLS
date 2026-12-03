# Public Key & Certificate Pinning

- Prefer first option using Public Key Pinning embedded into apps & second option using Certificate Pinning embedded into apps.
- Avoid public key & certificate through remote configuration.

## Secret / Env Files

- Avoid .env that contain secrets to put into flutter assets pubspec.yaml
- Always gitignore file contain secret.
- Prefer avoid static key inside embedded mobile unless it necessary, always recommend key pair.