# age-plugin-yubikey-pq

Documentation for the post-quantum `mlkem768p256tag` (ML-KEM-768 + P-256)
identity in [age-plugin-yubikey](https://github.com/str4d/age-plugin-yubikey).

This is **not** an official str4d project.

## Why this exists

The `mlkem768p256tag` identity type adds post-quantum hybrid encryption to
age-plugin-yubikey by combining:

- **ML-KEM-768** — the NIST post-quantum key encapsulation mechanism (formerly Kyber)
- **P-256 (secp256r1)** — classical ECDH on a widely supported curve

The hybrid construction is designed to protect files encrypted to
`age1tagpq1...` recipients if **either** leg remains unbroken.

This recipient type is natively supported by
[`age` v1.4.0+](https://github.com/FiloSottile/age) — no custom `age` binary
required for encryption.

## Compatibility

| Component | Requirement |
|-----------|-------------|
| `age` client | **v1.4.0+** (writes `mlkem768p256tagv2` stanzas for `age1tagpq1...`) |
| `age-plugin-yubikey` | **v0.6.0+** from the [upstream releases](https://github.com/str4d/age-plugin-yubikey/releases) |
| YubiKey | YubiKey 4 or 5 series (P-256 PIV support required) |
| OS | Linux, macOS, or Windows (`pcscd` required on Linux) |

### Installing age

Download `age` v1.4.0+ from [FiloSottile/age releases](https://github.com/FiloSottile/age/releases).
Note: the `age` package in some Linux distributions (e.g. Debian/Ubuntu apt) may
ship an older version. Verify with `age --version`.

## Install

Download the latest binary for your platform from the
[upstream Releases page](https://github.com/str4d/age-plugin-yubikey/releases),
then:

```bash
# Linux / macOS
tar xzf age-plugin-yubikey-v*.tar.gz
sudo cp age-plugin-yubikey/age-plugin-yubikey /usr/local/bin/

# Or add to PATH for the current session
export PATH="$PATH:/path/to/age-plugin-yubikey"
```

Make sure `age` v1.4.0+ is also installed and on your `PATH`.

## Quick Start

### Generate a post-quantum identity

```bash
age-plugin-yubikey --generate --type tagpq > identity.txt
```

This generates an `mlkem768p256tag` hybrid identity on your YubiKey. In
`identity.txt`, the `AGE-PLUGIN-YUBIKEY-...` stub is for decryption, and the
`age1tagpq1...` string is for encryption.

### Encrypt

```bash
age -r "age1tagpq1..." -e -o secret.txt.age secret.txt
```

### Decrypt

```bash
age -d -i identity.txt -o decrypted.txt secret.txt.age
```

### List identities

```bash
age-plugin-yubikey --list
```

## Documentation

- [Provisioning Guide](docs/PROVISIONING.md) — `--generate` provisioning workflow
- [Security Model](docs/SECURITY.md) — hybrid construction, seed storage,
  quantum threat analysis

## How Releases are Built

This repo does **not** contain the `age-plugin-yubikey` source code. Instead, the
release workflow clones [str4d/age-plugin-yubikey](https://github.com/str4d/age-plugin-yubikey)
at a pinned commit SHA, then builds release binaries for Linux, macOS, and Windows.

## CLI Reference

| Command | Description |
|---------|-------------|
| `age-plugin-yubikey --generate` | Generate PQ hybrid identity (default: `tagpq`) |
| `age-plugin-yubikey --generate --type tagpq` | Generate PQ hybrid identity (explicit) |
| `age-plugin-yubikey --generate --type tag` | Generate P-256-only identity (non-hybrid) |
| `age-plugin-yubikey --generate --type tagpq --slot N` | Generate on specific PIV slot (1–20) |
| `age-plugin-yubikey --generate --type tagpq --serial N` | Generate on specific YubiKey |
| `age-plugin-yubikey --list` | List recipients for this plugin's age identities |
| `age-plugin-yubikey --identity` | List identity stubs for this plugin's age identities |
| `age-plugin-yubikey --list-all` | List recipients for all age-compatible PIV keys |

## Background

The `mlkem768p256tag` identity uses:

- **ML-KEM-768 + P-256** hybrid KEM (KEM ID `0x0050`, label `"MLKEM768-P256"`)
- **PIV data object** — the 64-byte ML-KEM seed is stored separately from the
  certificate and encrypted unless the PIN policy is `never`
- **P-256 key generated on-device** — the private key never leaves the YubiKey
- **C2SP-standardized** — `age1tagpq1...` recipient prefix is natively supported
  in age v1.4.0+

## License

Licensed under either of [Apache License, Version 2.0](LICENSE-APACHE) or
[MIT License](LICENSE-MIT) at your option.

The `age-plugin-yubikey` software built by this repo's release workflow is
copyright Jack Grigg and licensed under the same terms.