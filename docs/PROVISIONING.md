# Provisioning Guide: mlkem768p256tag Identity

This guide covers provisioning a YubiKey with a `mlkem768p256tag`
post-quantum hybrid identity using the
[age-plugin-yubikey PQ build](https://github.com/warfront1/age-plugin-yubikey-pq).

---

## Prerequisites

- **YubiKey 4** series or later with PIV support
- **`age-plugin-yubikey`** PQ build (download from [Releases](https://github.com/warfront1/age-plugin-yubikey-pq/releases))
- **`age`** v1.3.0+ (download from [FiloSottile/age releases](https://github.com/FiloSottile/age/releases))
- **`ykman`** CLI ([Yubico ykman](https://developers.yubico.com/yubikey-manager/)) — for verification and inspection
- **`pcscd`** service running (Linux/BSD only)

---

## Provisioning

### Generate the identity

```bash
age-plugin-yubikey --generate
```

Since `tagpq` is the default type in the PQ build, this creates an
`mlkem768p256tag` hybrid identity. You can also be explicit:

```bash
age-plugin-yubikey --generate --type tagpq
```

### Options

| Flag | Description | Default |
|------|-------------|---------|
| `-t` / `--type tagpq` | Post-quantum hybrid (ML-KEM-768 + P-256) | `tagpq` |
| `-t` / `--type tag` | P-256-only tagged identity (non-hybrid) | — |
| `--slot N` | PIV retired slot (1–20) | First available |
| `--serial N` | YubiKey serial number | Auto-detect |
| `--pin-policy <policy>` | `once`, `always`, `never` | `once` |
| `--touch-policy <policy>` | `always`, `cached`, `never` | `always` |
| `--force` | Overwrite existing identity in slot | No |
| `--name <NAME>` | Custom identity name | `age identity <TAG_HEX>` |

### Examples

Generate on a specific slot with specific policies:

```bash
age-plugin-yubikey --generate --type tagpq --slot 1 --pin-policy once --touch-policy always
```

Generate on a specific YubiKey by serial:

```bash
age-plugin-yubikey --generate --type tagpq --serial 12345678
```

Overwrite an existing identity:

```bash
age-plugin-yubikey --generate --type tagpq --slot 1 --force
```

### Save the output

After generating, the plugin prints:

```
# age-plugin-yubikey
#    Serial: 12345678
#    Slot: 1 (R1)
#    Tag type: mlkem768p256tag
#    ...

AGE-PLUGIN-YUBIKEY-1QV2WW4X5...
age1tagpq1qpk2...
```

Save **both** values:
- `AGE-PLUGIN-YUBIKEY-...` — identity stub (for decryption)
- `age1tagpq1...` — recipient string (for encryption)

> The identity stub contains the YubiKey serial, slot, and tag — but **no
> secret key material**. It is safe to store in a dotfile or password manager.

### Verify the identity

```bash
# List all recipients
age-plugin-yubikey --list

# List all identity stubs
age-plugin-yubikey --identity

# List all PIV keys (including non-age)
age-plugin-yubikey --list-all
```

### Encrypt and decrypt

```bash
# Encrypt
age -r "age1tagpq1..." -e -o secret.txt.age secret.txt

# Decrypt (the identity stub can be used directly)
age -d -i identity.txt -o decrypted.txt secret.txt.age
```

---

## Certificate Inspection

Export and inspect the certificate from the YubiKey:

```bash
# Export certificate from slot R1 (0x82)
ykman piv certificates export 82 cert_export.pem

# View full certificate details
openssl x509 -in cert_export.pem -noout -text

# Check for ML-KEM seed extension
openssl x509 -in cert_export.pem -noout -text | grep -A2 "1.3.6.1.4.1.64829"

# Check certificate subject (expected: O=age-plugin-yubikey,OU=<VERSION>,CN=age identity <TAG_HEX>)
openssl x509 -in cert_export.pem -noout -subject
```

---

## Verify Post-Quantum Encryption

After encrypting a file, verify the stanza type:

```bash
grep -am1 '^-> ' secret.txt.age | awk '{print $2}'
# Should output: mlkem768p256tag
```

The encapped key should be **1153 bytes** (1088-byte ML-KEM-768 ciphertext +
65-byte P-256 ephemeral public key).

---

## PIV Slot Reference

| Slot | PIV ID | Common Use |
|------|--------|------------|
| R1 | 0x82 | Default first available |
| R2 | 0x83 | |
| R3 | 0x84 | |
| ... | ... | |
| R19 | 0x94 | |
| R20 | 0x95 | |

---

## Troubleshooting

### age can't find age-plugin-yubikey

Ensure the `age-plugin-yubikey` binary is on your `PATH`. age discovers plugins
via `PATH` by looking for `age-plugin-<name>`:

```bash
# Option 1: Install system-wide
sudo cp age-plugin-yubikey /usr/local/bin/

# Option 2: Add to PATH for this session
export PATH="$PATH:/path/to/age-plugin-yubikey"
```

### age version too old

Some Linux distributions ship `age` v1.2.1 or earlier, which does not support
`age1tagpq1...` recipients. Check with `age --version` and install v1.3.0+ from
[FiloSottile/age releases](https://github.com/FiloSottile/age/releases) if needed.

