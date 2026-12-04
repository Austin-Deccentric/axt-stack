# pqc-migration

A Claude Code skill that audits a repository's cryptography and migrates it to NIST post-quantum standards without breaking existing clients.

## Why

Public-key cryptography (RSA and elliptic curves such as X25519, P-256 and Ed25519) is what future quantum computers are expected to break. Data copied today can be stored and decrypted later ("harvest now, decrypt later"), and the US NSA has advised organisations to accelerate the move to post-quantum cryptography. Most teams don't know where public-key crypto sits in their own stack. This skill finds it, ranks it, and fixes it in a safe order.

## How it works

The skill works in two gates. It never edits code before you approve a plan.

1. **Inventory.** It searches code, dependencies, configs, infrastructure files and CI for cryptography: TLS settings, token signing, webhook and code signing, data-at-rest encryption, key management, pinned keys, and size limits that post-quantum keys and signatures would break.
2. **Classify.** Each finding gets a tier:
   - **FIX NOW**: broken classical crypto (MD5, SHA-1, RSA under 2048, TLS under 1.2, hand-rolled crypto, hard-coded secrets)
   - **P0**: harvest-now-decrypt-later exposure and long-lived signatures
   - **P1**: agility blockers (hard-coded algorithms, pinned keys, old runtimes, size limits)
   - **P2**: short-lived asymmetric auth (JWTs, leaf certificates, passkeys)
   - **OK**: symmetric crypto with symmetric key management
3. **Report and plan, then stop.** You get a cryptographic bill of materials (component, file and line, algorithm, tier, fix), a phased migration plan and a checklist of questions for your vendors. You choose which phases to run.
4. **Migrate, in phases.** Immediate wins first (hybrid `X25519MLKEM768` TLS with classical fallback, hybrid SSH key exchange), then crypto agility (algorithm and key IDs, wider columns, re-wrapping stored data, dual-signing long-lived signatures), then short-lived auth as vendors ship support.

## Targets

| Use | Target |
| --- | --- |
| Key exchange (TLS, SSH) | Hybrid `X25519MLKEM768`, `mlkem768x25519-sha256`; `ML-KEM-1024` for high assurance |
| Signatures | `ML-DSA-65` by default, `ML-DSA-87` for high assurance, `SLH-DSA` for long-lived roots |
| Symmetric and hashing | AES-256-GCM, ChaCha20-Poly1305, SHA-256/SHA-3, HMAC-SHA256: already fine |

## Guardrails

- Only NIST-standardised algorithms through maintained libraries. No custom crypto.
- Hybrid with graceful fallback, so legacy clients keep working.
- Never downgrades existing security.
- Reports empty tiers plainly and never invents findings.
- Says when a library version or config flag is unverified, and checks current docs before pinning one.

## Limits

The skill can only see what is in the repository. Your CDN, cloud provider, database host, identity provider and other vendors decide much of your real exposure, so the report lists them as questions to ask rather than as verified findings. A post-quantum migration also takes time: treat the plan as a roadmap, not a one-day task.

## Install

```bash
cp -r pqc-migration ~/.claude/skills/
```

Then ask Claude Code something like "audit this repo for post-quantum readiness".
