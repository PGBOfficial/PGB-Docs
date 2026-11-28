# Insert Session Keys

This guide explains how to securely insert the six validator session keys generated in the previous step into the PGB validator node keystore.

[Documentation Home](../README.md)

## 1. Prerequisites

Before proceeding, ensure that:

- The official PGB node binary is installed.
- The official Testnet Chain Spec is installed.
- All six validator session keys have been generated.
- Each session key has a separate secret phrase.
- You have authorized access to the validator server.

## 2. Required Session Key Types

| Session Key | Key Type | Cryptographic Scheme |
|---|---|---|
| GRANDPA | gran | Ed25519 |
| BABE | babe | Sr25519 |
| ImOnline | imon | Sr25519 |
| Authority Discovery | audi | Sr25519 |
| Mixnet | mixn | Sr25519 |
| BEEFY | beef | ECDSA |

## 3. Check Key Insertion Options

```bash
/opt/pgb/bin/pgb-node key insert --help
```

The following commands use interactive secret phrase entry to avoid placing secret phrases directly in shell history or command-line arguments.

If the installed PGB node does not support interactive secret phrase entry, stop and consult the official PGB documentation before proceeding.

## 4. Insert GRANDPA Key

```bash
sudo /opt/pgb/bin/pgb-node key insert \
  --base-path /var/lib/pgb \
  --chain /etc/pgb/pgb-testnet.json \
  --scheme Ed25519 \
  --key-type gran
```

Enter the GRANDPA secret phrase when prompted.

## 5. Insert BABE Key

```bash
sudo /opt/pgb/bin/pgb-node key insert \
  --base-path /var/lib/pgb \
  --chain /etc/pgb/pgb-testnet.json \
  --scheme Sr25519 \
  --key-type babe
```

Enter the BABE secret phrase when prompted.

## 6. Insert ImOnline Key

```bash
sudo /opt/pgb/bin/pgb-node key insert \
  --base-path /var/lib/pgb \
  --chain /etc/pgb/pgb-testnet.json \
  --scheme Sr25519 \
  --key-type imon
```

Enter the ImOnline secret phrase when prompted.

## 7. Insert Authority Discovery Key

```bash
sudo /opt/pgb/bin/pgb-node key insert \
  --base-path /var/lib/pgb \
  --chain /etc/pgb/pgb-testnet.json \
  --scheme Sr25519 \
  --key-type audi
```

Enter the Authority Discovery secret phrase when prompted.

## 8. Insert Mixnet Key

```bash
sudo /opt/pgb/bin/pgb-node key insert \
  --base-path /var/lib/pgb \
  --chain /etc/pgb/pgb-testnet.json \
  --scheme Sr25519 \
  --key-type mixn
```

Enter the Mixnet secret phrase when prompted.

## 9. Insert BEEFY Key

```bash
sudo /opt/pgb/bin/pgb-node key insert \
  --base-path /var/lib/pgb \
  --chain /etc/pgb/pgb-testnet.json \
  --scheme Ecdsa \
  --key-type beef
```

Enter the BEEFY secret phrase when prompted.

## 10. Verify the Validator Keystore

Locate the validator keystore:

```bash
sudo find /var/lib/pgb/chains -type d -name keystore
```

List the keystore files without displaying their contents:

```bash
sudo find /var/lib/pgb/chains -type f -path '*/keystore/*'
```

Confirm that:

- All six key insertion commands completed without errors.
- The validator keystore exists.
- Files corresponding to all six required key types are present.
- The correct base path and Chain Spec were used.

The expected hexadecimal key type prefixes are:

| Session Key | Hexadecimal Prefix |
|---|---|
| GRANDPA | 6772616e |
| BABE | 62616265 |
| ImOnline | 696d6f6e |
| Authority Discovery | 61756469 |
| Mixnet | 6d69786e |
| BEEFY | 62656566 |

The presence of keystore files is a preliminary verification only. It does not independently confirm successful on-chain session key registration.

Never display or share the contents of keystore files.

## 11. Security Requirements

- Use the correct secret phrase for each session key.
- Never reuse a secret phrase for multiple session key roles.
- Never share private keys or secret phrases with PGB or any third party.
- Never upload keystore files to GitHub.
- Restrict access to the validator keystore.
- Store recovery material securely.
- Never use identical session keys on multiple running validator nodes.
- Keep validator session keys separate from staking account recovery phrases.
- Do not expose administrative RPC interfaces to the public internet.

## 12. Next Step

After successfully inserting all six session keys, continue with:

[Start and Sync Validator Node](start-and-sync.md)

Session key insertion prepares the local validator keystore.

It does not automatically register the validator on-chain, bond PGC, or activate validator participation.

On-chain session key registration and staking configuration must be completed separately.

## Official Resources

- [PGB Website](https://persiangulfchain.com)
- [PGB Explorer](https://explorer.persiangulfchain.com)
- [PGB Documentation](https://github.com/PGBOfficial/PGB-Docs)
- [Official Network Repository](https://github.com/PGBOfficial/persian-gulf-blockchain)

---

**Persian Gulf Blockchain | PGB**

**Public Testnet — Session Key Insertion Guide**
