# 02 Hashing, encryption and key management

**Step 48 of 218** · [Stage 4: APIs, identity and security](../LEARNING-PATH.md#stage-4-apis-identity-and-security) · about 3 h


> Information reflects December 2026. Azure first.

## 1. Title and learning goals
- Tell hashing, encryption and signing apart and use each correctly.
- Store passwords safely (Argon2id/bcrypt) and encrypt data (AES-GCM).
- Apply envelope encryption with a managed key service.

## 2. Level path
- **Novice:** 4–6, 15. **Practitioner:** 7–9, 13, 16. **Architect:** 10–14.

## 3. Prerequisites
[Security](../03%20System%20Design/16-Security-and-Trust-Boundaries.md).

## 4. Why
Wrong primitives cause breaches: fast hashes for passwords, home-made crypto, keys stored beside data. Most failures are key management, not algorithms.

## 5. What it is
**Plain language.** Hashing makes a one-way fingerprint; encryption locks data reversibly with a key; signing proves who made data and that it is unchanged.
**Analogy.** Hash = a wax seal impression you cannot reverse; encryption = a locked box; signature = a notary stamp.
**Technical definition.** *Password hashing* uses slow, salted, memory-hard functions (Argon2id, bcrypt, scrypt). *Symmetric encryption* (AES-256-GCM) is authenticated. *Asymmetric* (RSA, ECDSA, Ed25519) supports signatures and key exchange. *Envelope encryption*: a data key encrypts data; a key-encryption key (KEK) in a KMS/HSM encrypts the data key.

## 6. How it works
1. Passwords: hash with Argon2id (or bcrypt) plus unique salt; compare in constant time; optionally add a server-side pepper held in Key Vault. Never encrypt passwords; never use plain SHA-256/MD5.
2. Data at rest: generate a random data key per object/record; encrypt with AES-GCM using a unique nonce; store ciphertext, nonce and wrapped data key.
3. KEK lives in Key Vault/HSM; decrypt (unwrap) requires authorisation and is audited.
4. In transit: TLS 1.2+ (prefer 1.3).
5. Rotate keys; re-wrap data keys instead of re-encrypting all data.

![Animated diagram: 6. How it works](../images/04-02-1.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart LR
    D[Plaintext] --> E[AES-GCM with data key] --> C[Ciphertext]
    DK[Data key] -->|wrapped by| KEK[Key Vault KEK]
    C --- WDK[Wrapped data key stored alongside]
```

</details>

### In short: post-quantum cryptography
**Full document:** [Post-quantum readiness and crypto agility](03-Post-Quantum-Readiness-and-Crypto-Agility.md) (step 49).

A large quantum computer could break RSA and elliptic-curve cryptography, which protect key exchange and signatures today. AES-256 and SHA-256 are affected far less. The risk already exists for data that must stay secret for many years, because someone can record it now and decrypt it later.

NIST published the first standards in August 2024: **ML-KEM** (FIPS 203) for key exchange, and **ML-DSA** (FIPS 204) and **SLH-DSA** (FIPS 205) for signatures.

**What an architect does now:** list where public-key cryptography is used, mark long-lived secrets, avoid fixed algorithms in code (*crypto agility*), prefer TLS 1.3, ask suppliers for their plan, and test hybrid key exchange where the platform offers it (verify support).

## 7. Need and when to use it
Hash passwords; encrypt sensitive fields and storage; sign tokens and artefacts. **Avoid** custom algorithms, ECB mode, nonce reuse, and secrets in code.

## 8. Alternatives comparison
| Capability | Azure | AWS | GCP | Other |
|---|---|---|---|---|
| Key management | Key Vault, Managed HSM | KMS, CloudHSM | Cloud KMS, Cloud HSM | HashiCorp Vault |
| Secrets | Key Vault secrets | Secrets Manager | Secret Manager | Vault |
| Storage encryption | Storage/SQL encryption, customer-managed keys, TDE, Always Encrypted | SSE-KMS | CMEK | LUKS |
| Certificates | Key Vault certificates | ACM | Certificate Manager | cert-manager |

## 9. How to use it (hands-on, Azure first)
1. Create a vault with RBAC and purge protection:
```bash
az keyvault create -g rg-demo-weu -n kv-demo-<unique> --enable-rbac-authorization true --enable-purge-protection true
az keyvault key create --vault-name kv-demo-<unique> -n kek-app --kty RSA --size 3072
```
2. Grant the app's managed identity *Key Vault Crypto User*.
3. Wrap/unwrap using the SDK (`CryptographyClient.WrapKeyAsync`), AES-GCM locally.
4. Password hashing (.NET): use a vetted library implementing Argon2id (for example `Konscious.Security.Cryptography`, verify) or ASP.NET Identity's PBKDF2 defaults where policy requires.
5. Enable customer-managed keys on Storage if policy requires.
- AWS: KMS `GenerateDataKey`. GCP: Cloud KMS envelope encryption.

## 10. Architecture patterns and a reference scenario
![Animated diagram: 10. Architecture patterns and a reference scenario](../images/04-02-2.svg)

<details><summary>Diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    App -->|managed identity| KV[Key Vault: KEK]
    App --> Blob[(Blob: ciphertext + wrapped key)]
    KV -->|audit| LA[Log Analytics]
```

</details>

## 11. Well-Architected view
| Pillar | Effect |
|---|---|
| Reliability | Back up keys (soft delete, purge protection); key loss = data loss. |
| Security | Core. |
| Cost | KMS operations and HSM tiers. |
| Operations | Rotation automation. |
| Performance | Envelope encryption avoids KMS calls per byte. |

## 12. Security, governance and cost
Separate duties (key admins vs users); audit key use; policy to require CMK for regulated data. Check current Key Vault pricing.

## 13. Common pitfalls and anti-patterns
- Fast hashes for passwords.
- Reusing GCM nonces.
- Keys stored with the data.
- No rotation or recovery plan.
- Rolling your own crypto.

## 14. Solution Architect decision lens
**Trade-offs:** platform-managed vs customer-managed keys; HSM assurance vs cost. **Ask:** Regulation? Key ownership? Recovery? **Checklist:** [ ] password hashing [ ] envelope encryption [ ] rotation [ ] purge protection [ ] audit.

## 15. Glossary
- **Hash:** a fingerprint of data that cannot be turned back.
- **Salt:** random data added to each password before hashing, so that equal passwords look different.
- **Pepper:** a secret added to every password hash and stored somewhere else.
- **Argon2id:** a slow, memory-hungry hash made for passwords.
- **AES-GCM:** a common way to encrypt that also detects changes.
- **Nonce:** a number used only once with the same key.
- **KEK:** key-encryption key: the key that protects other keys.
- **DEK:** data-encryption key: the key that protects the data.
- **HSM:** hardware security module: a device that keeps keys and never gives them out.
- **Envelope encryption:** data is locked with one key, and that key is locked with another.

## 16. Self-check questions and an exercise
1. Why not SHA-256 for passwords?
2. What is envelope encryption?
3. What breaks if a GCM nonce repeats?
**Exercise.** Design key handling for encrypted customer documents.
**Answers.** 1) Too fast for brute force. 2) Data key encrypts data; KEK wraps data key. 3) Confidentiality and integrity guarantees fail. Exercise: per-document data key, KEK in Key Vault, rotation by re-wrapping.

## 17. Further reading
- [OWASP Password Storage](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) and Cryptographic Storage cheat sheets ([cheatsheetseries.owasp.org](https://cheatsheetseries.owasp.org)).
- Microsoft Learn: [Key Vault documentation](https://learn.microsoft.com/azure/key-vault/) (verify).

## 18. Gaps identified and filled
**Also covered:** Rotation/recovery, CMK governance, nonce rules.

---
**Previous:** [Requests, responses, pagination](01-Requests-Responses-and-Pagination.md) · **Next:** [Post-quantum readiness and crypto agility](03-Post-Quantum-Readiness-and-Crypto-Agility.md) · [Learning path](../LEARNING-PATH.md)
