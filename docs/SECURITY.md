# Security Model: mlkem768p256tag

> **Peer review wanted.**
> This security analysis has not been independently verified. If you find errors or inaccuracies, please open an issue.

This document explains the security properties of the `mlkem768p256tag`
post-quantum hybrid identity used by [age-plugin-yubikey](https://github.com/str4d/age-plugin-yubikey).

---

## Hybrid KEM Construction

The `mlkem768p256tag` identity combines two key encapsulation mechanisms:

| Leg | Algorithm | Stored on YubiKey | Hardware-protected |
|-----|-----------|-------------------|-------------------|
| Post-quantum | ML-KEM-768 | Yes — seed in a slot-associated PIV data object | Seed extractable; sealed unless PIN policy is `never` |
| Classical | P-256 ECDH | Yes — PIV slot | Yes — cannot be exported |

The combined shared secret is:

```
ss = SHA3-256(ss_pq || ss_t || ct_t || ek_t || "MLKEM768-P256")
```

Where:
- `ss_pq` — ML-KEM-768 shared secret (post-quantum leg)
- `ss_t` — P-256 ECDH shared secret (classical leg, computed on YubiKey)
- `ct_t` — P-256 ephemeral public key (65 bytes, uncompressed)
- `ek_t` — P-256 static public key, from the certificate's SubjectPublicKeyInfo (SPKI)
- `"MLKEM768-P256"` — 13-byte ASCII domain separation label

This `ss` is the Key Encapsulation Mechanism (KEM) shared secret. The actual encryption key is derived from `ss` via Hybrid Public Key Encryption (HPKE) with `info = "age-encryption.org/mlkem768p256tagv2"` before encrypting the file key.

**The hybrid construction is designed to remain secure as long as at least one leg remains unbroken.**
Even if ML-KEM-768 is broken, the P-256 leg protects the shared secret. Even if
P-256 is broken by a quantum computer, the ML-KEM-768 leg protects it.

---

## What Ends Up on the YubiKey

When you provision an `mlkem768p256tag` identity via `--generate --type tagpq`:

| Component | Location | Size | Access |
|-----------|----------|------|--------|
| P-256 private key | Retired PIV key slot (e.g. R1) | 32 bytes | Generated on-device; cannot be exported |
| Unsigned X.509 certificate | Certificate object for the same slot | Varies | Public P-256 key in SubjectPublicKeyInfo (SPKI); ML-KEM-768 public key in a critical extension (OID `1.3.6.1.4.1.64829.3.1`) |
| ML-KEM-768 seed | Separate slot-associated PIV data object (R1: `0x5FA182`) | 64 bytes | AES-256-GCM sealed unless PIN policy is `never` |
| Sealing key | Cardholder Iris Images PIV data object (`0x5FC121`) | 32 bytes | Token-wide; PIN-read-protected; not touch-gated |

The PIV data object containing the slot's ML-KEM seed is associated with the
slot's P-256 public key: its binding field is the SHA-256 hash of that key's
SubjectPublicKeyInfo (SPKI), and AES-GCM authenticates the entry against that
binding, the data object ID, and the entry name. This does not encrypt the seed
with the P-256 key; when sealed, the seed is encrypted with the shared Iris
sealing key. The data object is separate from the private-key slot and
certificate. Each hybrid slot has its own P-256 key and ML-KEM seed.

<details>
<summary>Example object layout for R1</summary>

```text
R1 private-key slot (0x82)
└── P-256 private key (generated on-device, non-exportable)

R1 certificate object (0x5FC10D)
└── Unsigned X.509 certificate
    ├── P-256 public key (SubjectPublicKeyInfo)
    └── ML-KEM-768 public key (critical extension)

R1 slot-data object (0x5FA182)
└── ML-KEM seed (AES-256-GCM sealed unless PIN policy is never)

Iris object (0x5FC121, shared by all hybrid identities)
└── E1/C1: 32-byte sealing key (PIN-read-protected, not touch-gated)
```

Other retired slots follow the same pattern with their own key, certificate,
and slot-data objects.

</details>

---

## ML-KEM Seed Storage

With PIN policy `once` or `always`, the plugin encrypts each slot's 64-byte
ML-KEM seed with AES-256-GCM using the token's sealing key. The key is stored
in the PIN-protected Cardholder Iris Images object (`0x5FC121`) under `E1/C1`
and can be read only after PIN verification. With `never`, the seed is stored
in plaintext.

For a hybrid decryption, the plugin verifies the PIN, performs the P-256
private-key operation, and then reads the sealing key. The resulting ML-KEM
decapsulation key is cached for the connection. With `once`, one verification
can cover the PIV session; with `always`, each P-256 operation must be
immediately preceded by verification. The PIV touch policy applies only to the
P-256 operation; it does not gate the Iris read or protect the seed.

The plugin derives the ML-KEM-768 decapsulation key on the host. Anyone who
obtains the seed can also derive that key (`dk_pq`), breaking the ML-KEM-768
leg. But they still need the P-256 ECDH shared secret — and the P-256 private
key (`dk_p`) never leaves the YubiKey hardware.

---

## Quantum Threat Analysis

| Component | Classical Security | Quantum Security | Stored Where |
|-----------|--------------------|------------------|-------------|
| P-256 private key (`dk_p`) | ECDLP assumption | **Broken by Shor's** | YubiKey hardware (never leaves device) |
| P-256 public key (`ek_t`) | Public | Shor's recovers `dk_p` from `ek_t` | Certificate SubjectPublicKeyInfo (SPKI) |
| ML-KEM-768 seed (`seed_pq`) | Secret; extractable | Must remain secret | PIV data object |
| ML-KEM-768 decapsulation key (`dk_pq`) | Module-LWE | **Post-quantum secure** | Derived in RAM from seed |
| Combined shared secret | Both legs must fail | Depends on the ML-KEM leg remaining secure | Not stored |

### Why the hybrid remains secure against a quantum adversary

Even though Shor's algorithm can break P-256 (recovering `dk_p` from the public
key `ek_t`), this requires the attacker to have the **public key** and perform
a massive quantum computation. Crucially:

1. **Breaking the P-256 leg alone is insufficient.** An attacker who recovers
   `dk_p` from `ek_t` using Shor's can compute `ss_t` (the ephemeral public key
   `ct_t` is in the encrypted file header). But they still cannot compute `ss_pq`
   if ML-KEM-768 remains secure and its seed and private key remain secret.

2. **Breaking the ML-KEM leg alone is insufficient.** An attacker who extracts
   the ML-KEM seed and derives `dk_pq` can compute `ss_pq`,
   but they cannot compute `ss_t` without the P-256 private key (`dk_p`), which
   never leaves the YubiKey hardware.

3. **Both legs must be compromised**, but not at the same time. An attacker
   who copies the seed today could decrypt recorded files if they later break P-256.