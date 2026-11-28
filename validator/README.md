# PGB Validator Documentation

Official documentation for setting up and operating a validator node on the Persian Gulf Blockchain (PGB) Public Testnet.

[Documentation Home](../README.md)

This documentation covers the validator onboarding process, from server preparation and node installation to session key configuration, network synchronization, staking, validator registration, and ongoing operations.

## Validator Setup Guide

1. [Server Requirements](server-requirements.md)
2. [Install PGB Node](install-pgb-node.md)
3. [Generate Validator Keys](generate-validator-keys.md)
4. [Insert Session Keys](insert-session-keys.md)
5. [Start and Sync Validator Node](start-and-sync.md)
6. [Bond and Submit Validator Request](bond-and-register.md)
7. [Validator Operations and Security](operations-and-security.md)

Follow the documentation in the specified order.

## Network Information

| Parameter | Value |
|---|---|
| Network | Persian Gulf Blockchain Public Testnet |
| Native Token | PGC |
| Token Decimals | 18 |
| SS58 Prefix | 42 |
| Block Production | BABE |
| Finality | GRANDPA |
| Target Block Time | Approximately 3 seconds |
| P2P Port | 30333/TCP |
| RPC Endpoint | wss://rpc.persiangulfchain.com |
| Network Status | Public Testnet |

## Official Downloads

- [PGB Node Binary](https://github.com/PGBOfficial/persian-gulf-blockchain/releases/download/testnet-v1.0.0/pgb-node)
- [PGB Testnet Chain Spec](https://github.com/PGBOfficial/persian-gulf-blockchain/releases/download/testnet-v1.0.0/pgb-testnet.json)
- [PGB Signer for Chrome](https://github.com/PGBOfficial/pgb-signer/releases/download/v0.64.1-pgb-testnet.2/pgb-signer-release-chrome.zip)

Download software and network files only from official PGB sources.

## Current Testnet Validator Parameters

| Parameter | Value |
|---|---:|
| Required Validator Bond | 100,000 PGC |
| Additional Operational Balance | 100 PGC |
| Total Approved Allocation | 100,100 PGC |
| Required Session Keys | 6 |

Testnet PGC has no monetary value.

The allocation is provided to approved external validator applicants for testing and network participation.

## Validator Policy

Detailed operational requirements, security practices, staking conditions, rewards, and economic policies are described in:

[Validator Operations and Security](operations-and-security.md)

Public Testnet parameters are experimental and may be adjusted based on network performance, security requirements, test results, and validator feedback.

Successful validator registration does not guarantee immediate activation in the active validator set.

Mainnet validator requirements and economic parameters will be published separately before the PGB Mainnet launch.

## Validator Responsibilities

Validators are responsible for:

- Maintaining a secure and stable validator server.
- Protecting account credentials and validator session keys.
- Maintaining reliable network connectivity and uptime.
- Keeping the node synchronized with the network.
- Following official software and Runtime upgrade instructions.
- Monitoring validator operations.
- Reporting significant technical and security issues.
- Following applicable network and validator policies.

Never share recovery phrases, private keys, keystore files, passwords, or server credentials.

Never operate multiple validator instances simultaneously using the same session keys.

## Official Resources

- [PGB Website](https://persiangulfchain.com)
- [PGB Explorer](https://explorer.persiangulfchain.com)
- [PGB Signer](https://github.com/PGBOfficial/pgb-signer)
- [PGB Documentation](https://github.com/PGBOfficial/PGB-Docs)
- [Official Network Repository](https://github.com/PGBOfficial/persian-gulf-blockchain)
- [Official Network Releases](https://github.com/PGBOfficial/persian-gulf-blockchain/releases)
- [PGB Whitepaper](https://github.com/PGBOfficial/pgb-whitepaper)

---

**Persian Gulf Blockchain | PGB**

**Public Testnet — Official Validator Documentation**
