# Generate Validator Keys

This guide explains how to install Subkey and generate the six session keys required to operate a validator node on the Persian Gulf Blockchain Public Testnet.

[Documentation Home](../README.md)

## 1. Install Required Dependencies

```bash
sudo apt update
sudo apt install -y build-essential clang libclang-dev pkg-config libssl-dev protobuf-compiler git curl
```

## 2. Install Rust

If Rust and Cargo are not already installed, install them using the official Rust installer:

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs -o rustup-init.sh
sh rustup-init.sh
```

Follow the installation instructions and load the Rust environment:

```bash
source "$HOME/.cargo/env"
```

Verify the installation:

```bash
rustc --version
cargo --version
```

## 3. Install Subkey

Install Subkey from the official Polkadot SDK repository:

```bash
cargo install --git https://github.com/paritytech/polkadot-sdk.git --locked subkey
```

The compilation process may take several minutes or longer, depending on server performance.

Verify the installation:

```bash
subkey --version
```

If the command is not found, reload the Cargo environment:

```bash
source "$HOME/.cargo/env"
```

Do not continue until Subkey is available.

## 4. Required Validator Session Keys

PGB validators require six separate session keys.

| Session Key | Cryptographic Scheme |
|---|---|
| BABE | Sr25519 |
| GRANDPA | Ed25519 |
| ImOnline | Sr25519 |
| Mixnet | Sr25519 |
| Authority Discovery | Sr25519 |
| BEEFY | ECDSA |

## 5. Generate BABE Key

```bash
subkey generate --scheme Sr25519
```

Securely record the generated secret phrase and public key.

Label this key as BABE.

## 6. Generate GRANDPA Key

```bash
subkey generate --scheme Ed25519
```

Securely record the generated secret phrase and public key.

Label this key as GRANDPA.

## 7. Generate ImOnline Key

```bash
subkey generate --scheme Sr25519
```

Securely record the generated secret phrase and public key.

Label this key as ImOnline.

## 8. Generate Mixnet Key

```bash
subkey generate --scheme Sr25519
```

Securely record the generated secret phrase and public key.

Label this key as Mixnet.

## 9. Generate Authority Discovery Key

```bash
subkey generate --scheme Sr25519
```

Securely record the generated secret phrase and public key.

Label this key as Authority Discovery.

## 10. Generate BEEFY Key

```bash
subkey generate --scheme Ecdsa
```

Securely record the generated secret phrase and public key.

Label this key as BEEFY.

## 11. Verify Generated Keys

Before continuing, confirm that:

- All six session keys have been generated.
- Each key has a separate secret phrase.
- Each key uses the correct cryptographic scheme.
- All public keys are correctly recorded.
- All secret phrases are securely stored.

Do not confuse the SS58 address with the hexadecimal public key.

The hexadecimal public keys will be required during session key configuration.

## 12. Security Requirements

- Generate validator keys in a trusted environment.
- Never reuse the same secret phrase for multiple session key roles.
- Never publish private keys or secret phrases.
- Never upload private key material to GitHub.
- Never share secret phrases with PGB or any third party.
- Never store unencrypted secret phrases in public or shared files.
- Never use the same session keys on multiple running validator nodes.
- Keep validator session keys separate from account recovery phrases used for staking and bonding.

## 13. Next Step

After generating all six session keys, continue with:

[Insert Session Keys](insert-session-keys.md)

Generating session keys does not automatically insert them into the validator keystore or register the validator on-chain.

## Official Resources

- [PGB Website](https://persiangulfchain.com)
- [PGB Explorer](https://explorer.persiangulfchain.com)
- [PGB Documentation](https://github.com/PGBOfficial/PGB-Docs)
- [Official Polkadot SDK](https://github.com/paritytech/polkadot-sdk)

---

**Persian Gulf Blockchain | PGB**

**Public Testnet — Validator Key Generation Guide**
