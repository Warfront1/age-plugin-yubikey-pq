# Security Model: mlkem768p256tag

> **Peer review wanted.**
> This security analysis has not been independently verified. If you find errors or inaccuracies, please open an issue.

This document explains the security properties of the `mlkem768p256tag`
post-quantum hybrid identity used by [age-plugin-yubikey](https://github.com/str4d/age-plugin-yubikey)
([PR #215](https://github.com/str4d/age-plugin-yubikey/pull/215)).

---

## Hybrid KEM Construction

The `mlkem768p256tag` identity combines two key encapsulation mechanisms:

| Leg | Algorithm | Stored on YubiKey | Hardware-protected |
|-----|-----------|-------------------|-------------------|
| Post-quantum | ML-KEM-768 | Yes — seed in certificate extension | No — extractable without authentication |
| Classical | P-256 ECDH | Yes — PIV slot | Yes — cannot be exported |

The combined shared secret is:

```
ss = SHA3-256(ss_pq || ss_t || ct_t || ek_t || "MLKEM768-P256")
```

Where:
- `ss_pq` — ML-KEM-768 shared secret (post-quantum leg)
- `ss_t` — P-256 ECDH shared secret (classical leg, computed on YubiKey)
- `ct_t` — P-256 ephemeral public key (65 bytes, uncompressed)
- `ek_t` — P-256 static public key (from certificate SPKI)
- `"MLKEM768-P256"` — 13-byte ASCII domain separation label

This `ss` is the Key Encapsulation Mechanism (KEM) shared secret. The actual encryption key is derived from `ss` via Hybrid Public Key Encryption (HPKE) with `info = "age-encryption.org/mlkem768p256tag"` before encrypting the file key.

**The hybrid construction is secure as long as at least one leg remains unbroken.**
Even if ML-KEM-768 is broken, the P-256 leg protects the shared secret. Even if
P-256 is broken by a quantum computer, the ML-KEM-768 leg protects it.

---

## What Ends Up on the YubiKey

When you provision an `mlkem768p256tag` identity via `--generate --type tagpq`:

| Component | Location | Size | Access |
|-----------|----------|------|--------|
| P-256 private key | PIV slot (e.g. R1) | 32 bytes | Hardware-protected, cannot be exported |
| X.509 certificate | PIV slot (same) | ~1.3 KB | Accessible without authentication via `ykman piv certificates export` |
| ML-KEM-768 seed (64 bytes) | Certificate critical extension (OID `1.3.6.1.4.1.64829.1.1`) | 64 bytes | Accessible without authentication (embedded in certificate) |

---

## ML-KEM Seed is Accessible Without Authentication — By Design

The 64-byte ML-KEM seed is stored inside the X.509 certificate as a critical
extension. Anyone with physical access to the YubiKey can extract it:

```bash
ykman piv certificates export 82 cert.pem
openssl x509 -in cert.pem -noout -text | grep -A2 "1.3.6.1.4.1.64829"
```

**This is intentional.** The ML-KEM seed is a derivation input, not a decryption
key by itself. With the seed, an attacker can derive the ML-KEM-768
decapsulation key (`dk_pq`), breaking the ML-KEM-768 leg. But they still need
the P-256 private key (`dk_p`) to compute the P-256 ECDH shared secret — and
that key never leaves the YubiKey hardware.

---

## Quantum Threat Analysis

| Component | Classical Security | Quantum Security | Stored Where |
|-----------|--------------------|------------------|-------------|
| P-256 private key (`dk_p`) | ECDLP assumption | **Broken by Shor's** | YubiKey hardware (never leaves device) |
| P-256 public key (`ek_t`) | Public | Shor's recovers `dk_p` from `ek_t` | Certificate SPKI |
| ML-KEM-768 seed (`seed_pq`) | One-way derivation | — | Certificate extension (public) |
| ML-KEM-768 decapsulation key (`dk_pq`) | Module-LWE | **Post-quantum secure** | Derived in RAM from seed |
| Combined shared secret | Both legs must fail | **Secure**: ML-KEM leg is PQ-secure | Not stored |

### Why the hybrid remains secure against a quantum adversary

Even though Shor's algorithm can break P-256 (recovering `dk_p` from the public
key `ek_t`), this requires the attacker to have the **public key** and perform
a massive quantum computation. Crucially:

1. **Breaking the P-256 leg alone is insufficient.** An attacker who recovers
   `dk_p` from `ek_t` using Shor's can compute `ss_t` (the ephemeral public key
   `ct_t` is in the encrypted file header). But they still cannot compute `ss_pq`,
   which requires breaking ML-KEM-768 — a post-quantum secure construction.

2. **Breaking the ML-KEM leg alone is insufficient.** An attacker who extracts
   the ML-KEM seed from the certificate and derives `dk_pq` can compute `ss_pq`,
   but they cannot compute `ss_t` without the P-256 private key (`dk_p`), which
   never leaves the YubiKey hardware.

3. **Both legs must be broken simultaneously** to recover the combined shared
   secret. The ML-KEM-768 leg is post-quantum secure by design (Module-LWE).

