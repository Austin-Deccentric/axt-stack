---
name: "pqc-migration"
description: "Use when auditing or migrating a codebase's cryptography to post-quantum (NIST ML-KEM, ML-DSA, SLH-DSA): inventories crypto, ranks risk, then applies hybrid PQC fixes safely."
---

# Post-Quantum Cryptography Migration

Act as a principal cryptography engineer. Goal: move every cryptographic feature in the repo and its infra onto NIST post-quantum standards (or confirm it is already safe), without breaking clients or weakening anything.

Work in two gates: **audit (read-only) → approved plan → migrate**. Never edit code before the user approves the plan.

## Target algorithms

| Use | Target |
|---|---|
| Key exchange / TLS / SSH | Hybrid `X25519MLKEM768` (TLS), `mlkem768x25519-sha256` (SSH). `ML-KEM-1024` for high-assurance / CNSA 2.0 |
| Encrypting data to a public key / key wrapping | Hybrid KEM (X25519 + ML-KEM-768/1024) → AES-256-GCM (HPKE-style), or a symmetric KMS key instead |
| Signatures | `ML-DSA-65` (default), `ML-DSA-87` (high-assurance), `SLH-DSA` (hash-based, for long-lived roots / non-lattice diversity) |
| Symmetric / hashing | `AES-256-GCM`, `ChaCha20-Poly1305`, `SHA-256`/`SHA-3`, `HMAC-SHA256`, `Argon2id`/`bcrypt` — already fine |

Quantum-vulnerable: RSA, ECC (P-256, X25519, Ed25519, secp256k1), DH, DSA, pairing curves. Symmetric crypto is only exposed when its keys are exchanged, wrapped or derived via RSA/ECC.

## Step 1 — Inventory (CBOM)

Search code, dependencies, configs, IaC, CI/CD, Dockerfiles. Useful patterns:
`RSA|rsa\.|ECDSA|ecdsa|Ed25519|X25519|secp256|P-256|prime256v1|DiffieHellman|createSign|createCipheriv|publicEncrypt|RS256|ES256|EdDSA|HS256|jwt|jose|MD5|md5|SHA1|sha1|TLSv1|minVersion|ssl_protocols|ssl_ecdh_curve|CurvePreferences|KexAlgorithms|kms|KeySpec|BEGIN .*PRIVATE KEY|BEGIN CERTIFICATE|pinn`

Cover:
- **Transport:** edge/LB/CDN, edge-to-origin, internal mTLS, DB TLS, outbound HTTP/gRPC clients, VPN/SSH. Record TLS versions, key-exchange groups, crypto runtime and its version (OpenSSL, BoringSSL, Go `crypto/tls`, Rustls, Node, JDK).
- **Auth & signing:** JWTs (`RS*`/`ES*`/`EdDSA` vs `HS*`), OAuth/OIDC/IdP SDKs, passkeys/WebAuthn, API/webhook signing, firmware/code/update signing, container signing, license keys.
- **Data at rest:** encryption libs, KMS/HSM (symmetric vs asymmetric key specs), envelope encryption, hardcoded keys/secrets, pinned certs/public keys.
- **Broken classical:** hand-rolled crypto, hardcoded secrets, RSA < 2048, SHA-1, MD5, TLS < 1.2, legacy DH.
- **Size limits:** DB columns, headers, cookies, JWT/token fields, fixed buffers that hold keys, signatures or ciphertexts.

## Step 2 — Classify every finding

| Tier | Meaning |
|---|---|
| **FIX NOW** | Broken classical crypto: MD5, SHA-1, RSA<2048, TLS<1.2, hand-rolled crypto, hardcoded keys/secrets |
| **P0** | Harvest-now-decrypt-later and long-lived trust: sensitive traffic without hybrid PQ key exchange, data wrapped with RSA/ECC, long-validity signatures (firmware, code-signing/update roots, multi-year certs) |
| **P1** | Agility blockers: hardcoded algorithms (no `alg`/`kid`), pinned keys blocking rotation, runtimes without PQC support, size limits that break with PQ sizes |
| **P2** | Short-lived asymmetric auth: JWTs, WebPKI leaf certs, passkeys/FIDO2, IdP flows — make agile, migrate as vendors ship ML-DSA/SLH-DSA |
| **OK** | Pure symmetric with symmetric key management — verify no hidden asymmetric wrapping |

State plainly when a tier is empty. Never invent findings.

Size reference: P-256 signature 64 B → ML-DSA-65 ~3,309 B; ML-DSA-65 public key ~1,952 B; X25519 share 32 B → X25519MLKEM768 ~1,216 B. `VARCHAR(255)` → `TEXT`/`BYTEA`.

## Step 3 — Report and plan (stop here for approval)

1. **Summary:** what was verified in the repo, what is exposed, what is unknown (external infra, vendors).
2. **CBOM table:** `Component | File:Line | Algorithm/Lib | Tier | Fix`.
3. **Migration plan** in the phase order below, with the files each phase touches.
4. **Vendor checklist:** questions/settings to verify with cloud, CDN, KMS, DB host, IdP.

Ask the user which phases to execute.

## Step 4 — Migrate (in this order)

**Phase 1 — Immediate wins**
- Fix every FIX NOW item (SHA-256+, RSA≥3072 or move off RSA, remove hardcoded secrets to a secret store, replace hand-rolled crypto with a maintained library).
- TLS: minimum 1.2, prefer 1.3, and **enable + prefer** (never hard-require) `X25519MLKEM768` with classical fallback, on servers, internal hops and outbound clients. Usually a runtime/library upgrade plus a group-preference setting.
- SSH: upgrade OpenSSH and prefer `mlkem768x25519-sha256`.
- Hybrid only protects a hop when both ends negotiate it — list hops you can't control.

**Phase 2 — Agility and long-lived data/roots**
- Add algorithm versioning: `alg`/`kid` on tokens, a version byte/prefix on stored ciphertexts and signatures, config-driven algorithm selection, so future swaps are config changes.
- Widen columns, headers, cookies and buffers to PQ sizes; add migrations.
- Re-wrap data protected by RSA/ECC with a hybrid KEM or symmetric KMS key (lazy re-encrypt on read, or batch job).
- Long-lived signatures (code/firmware/update roots): dual-sign classical + ML-DSA or SLH-DSA; verifiers accept either during transition, then require PQ.

**Phase 3 — Short-lived auth and vendors**
- Keep P2 items agile; switch to ML-DSA when the IdP/library/browser supports it. Keep `HS256` where it is already used correctly.
- Turn on PQ settings offered by cloud, CDN, KMS and DB providers.

## Verification

- Unit tests: encrypt/decrypt and sign/verify round-trips for new and legacy formats; old data still readable.
- Negotiation check, e.g. `openssl s_client -connect host:443 -groups X25519MLKEM768` (OpenSSL 3.5+); confirm legacy clients still connect.
- Re-run the Step 1 search and report what remains, per tier.

## Guardrails

- Never roll custom crypto — only NIST-standardized algorithms through maintained libraries.
- Check current library/vendor docs before pinning a version or config flag; say so when something is unverified.
- Never break legacy clients — prefer hybrid with graceful fallback.
- Never downgrade existing security (keep phishing-resistant MFA/passkeys, strong TLS).
- Never call the system "quantum-safe" or "quantum-proof"; separate what was verified in the repo from what depends on external parties.