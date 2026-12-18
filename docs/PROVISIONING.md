# Provisioning Guide: mlkem768p256tag Identity

This guide covers provisioning a YubiKey with a `mlkem768p256tag`
post-quantum hybrid identity using
[age-plugin-yubikey](https://github.com/str4d/age-plugin-yubikey).

---

## Prerequisites

- **YubiKey 4 or 5 series** with PIV support
- **`age-plugin-yubikey`** v0.6.0+ (download from [Releases](https://github.com/str4d/age-plugin-yubikey/releases))
- **`age`** v1.4.0+ (download from [FiloSottile/age releases](https://github.com/FiloSottile/age/releases))
- **`ykman`** CLI ([Yubico ykman](https://developers.yubico.com/yubikey-manager/)) — for verification and inspection
- **`pcscd`** service running (Linux/BSD only)

---

## Provisioning

### Generate the identity

```bash
age-plugin-yubikey --generate
```

The default type is `tagpq`, which creates an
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
| `--serial N` | YubiKey serial number | Auto-detect if only one is connected |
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

After generating, the plugin prints an identity file (abbreviated):

```
#       Serial: 12345678, Slot: 1
# ...
#    Recipient: age1tagpq1...
AGE-PLUGIN-YUBIKEY-1...
```

Save the output as `identity.txt`. It contains **both** values:
- `AGE-PLUGIN-YUBIKEY-...` — identity stub (for decryption)
- `age1tagpq1...` — recipient string (for encryption)

> The identity stub contains the YubiKey serial, slot, recipient type, recipient
> digest and P-256 tag — but **no secret key material**. It is safe to store in
> a dotfile or password manager.

### Verify the identity

```bash
# List recipients for this plugin's age identities
age-plugin-yubikey --list

# List identity stubs for this plugin's age identities
age-plugin-yubikey --identity

# List recipients for all age-compatible PIV keys
age-plugin-yubikey --list-all
```

If the plugin warns that the ML-KEM seed is missing or unusable, **do not
encrypt to that recipient**. The YubiKey cannot decrypt those files.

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

# Check for the ML-KEM public key extension
openssl x509 -in cert_export.pem -noout -text | grep -F "1.3.6.1.4.1.64829.3.1"

# Check certificate subject (expected: O=age-plugin-yubikey,OU=<VERSION>,CN=age identity <TAG_HEX>)
openssl x509 -in cert_export.pem -noout -subject
```

The unsigned certificate contains the P-256 public key and the ML-KEM-768
public key extension, but no private key material. The P-256 private key stays
in the PIV slot. The ML-KEM seed is stored separately in a slot-associated PIV
data object bound to that P-256 public key, not in the certificate. See the
[Security Model](SECURITY.md#ml-kem-seed-storage) for how it is protected.

---

## Verify Post-Quantum Encryption

After encrypting a file, verify the stanza type:

```bash
grep -am1 '^-> ' secret.txt.age | awk '{print $2}'
# Should output: mlkem768p256tagv2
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

Some Linux distributions ship older versions of `age`. For `mlkem768p256tagv2`
stanzas, check with `age --version` and install v1.4.0+ from
[FiloSottile/age releases](https://github.com/FiloSottile/age/releases) if needed.