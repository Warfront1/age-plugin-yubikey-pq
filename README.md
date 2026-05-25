# age-plugin-yubikey-pq

Pre-built binaries and documentation for the post-quantum `mlkem768p256tag`
(ML-KEM-768 + P-256) build of
[age-plugin-yubikey](https://github.com/str4d/age-plugin-yubikey), based on
[str4d's PR #215](https://github.com/str4d/age-plugin-yubikey/pull/215).

This is **not** an official str4d project. It provides release automation and
documentation while PR #215 is pending merge.

## Why this exists

The `mlkem768p256tag` identity type adds post-quantum hybrid encryption to
age-plugin-yubikey by combining:

- **ML-KEM-768** — the NIST post-quantum key encapsulation mechanism (formerly Kyber)
- **P-256 (secp256r1)** — classical ECDH on a widely supported curve

The hybrid construction means security holds if **either** leg remains unbroken.
Files encrypted with `age1tagpq1...` recipients are protected against both
classical and quantum attacks.

This approach (PR #215) is C2SP-standardized and natively supported by
[`age` v1.3.0+](https://github.com/FiloSottile/age) — no custom `age` binary
required for encryption.

## Compatibility

| Component | Requirement |
|-----------|-------------|
| `age` client | **v1.3.0+** (natively supports `age1tagpq1...`) |
| `age-plugin-yubikey` | Build from [PR #215 branch](https://github.com/str4d/age-plugin-yubikey/tree/mlkem768p256tag) or download from this repo's Releases |
| YubiKey | YubiKey 4 series or later (P-256 PIV support required) |
| OS | Linux, macOS, or Windows with `pcscd` running |

### Installing age

Download `age` v1.3.0+ from [FiloSottile/age releases](https://github.com/FiloSottile/age/releases).
Note: the `age` package in some Linux distributions (e.g. Debian/Ubuntu apt) may
ship an older version that does **not** support `age1tagpq1...` recipients. Verify
with `age --version`.

## Install

Download the latest binary for your platform from the
[Releases page](https://github.com/warfront1/age-plugin-yubikey-pq/releases),
then:

```bash
# Linux / macOS
tar xzf age-plugin-yubikey-pq-*.tar.gz
sudo cp age-plugin-yubikey-pq/age-plugin-yubikey /usr/local/bin/

# Or add to PATH for the current session
export PATH="$PATH:/path/to/age-plugin-yubikey"
```

Make sure `age` v1.3.0+ is also installed and on your `PATH`.

## Quick Start

### Generate a post-quantum identity

```bash
age-plugin-yubikey --generate --type tagpq
```

This generates an `mlkem768p256tag` hybrid identity on your YubiKey. Save the
output — the `AGE-PLUGIN-YUBIKEY-...` stub is for decryption, and the
`age1tagpq1...` string is for encryption.

### Encrypt

```bash
age -r "age1tagpq1..." -e -o secret.txt.age secret.txt
```

### Decrypt

```bash
age -d -i identity.txt -o secret.txt secret.txt.age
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
at the `mlkem768p256tag` branch at a pinned commit SHA, then builds release
binaries for Linux, macOS, and Windows.

To build a new release against a different commit, update the `SOURCE_SHA`
variable in `.github/workflows/release.yml` and push a new tag.

## CLI Reference

| Command | Description |
|---------|-------------|
| `age-plugin-yubikey --generate` | Generate PQ hybrid identity (default: `tagpq`) |
| `age-plugin-yubikey --generate --type tagpq` | Generate PQ hybrid identity (explicit) |
| `age-plugin-yubikey --generate --type tag` | Generate P-256-only identity (non-hybrid) |
| `age-plugin-yubikey --generate --type tagpq --slot N` | Generate on specific PIV slot (1–20) |
| `age-plugin-yubikey --generate --type tagpq --serial N` | Generate on specific YubiKey |
| `age-plugin-yubikey --list` | List all age recipients on connected YubiKeys |
| `age-plugin-yubikey --identity` | List all age identity stubs |
| `age-plugin-yubikey --list-all` | List all PIV keys (including non-age) |

## Background

This repo tracks the `mlkem768p256tag` approach from
[PR #215](https://github.com/str4d/age-plugin-yubikey/pull/215), which uses:

- **ML-KEM-768 + P-256** hybrid KEM (KEM ID `0x0050`, label `"MLKEM768-P256"`)
- **Certificate-extension seed storage** — the 64-byte ML-KEM seed is embedded
  in the X.509 certificate as a critical extension (OID `1.3.6.1.4.1.64829.1.1`)
- **P-256 key generated on-device** — the private key never leaves the YubiKey
- **C2SP-standardized** — `age1tagpq1...` recipient prefix is natively supported
  in age v1.3.0+

## License

Licensed under either of [Apache License, Version 2.0](LICENSE-APACHE) or
[MIT License](LICENSE-MIT) at your option.

The `age-plugin-yubikey` software built by this repo's release workflow is
copyright Jack Grigg and licensed under the same terms.