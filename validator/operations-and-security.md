# Validator Operations and Security

This document defines the operational, technical, security, and economic requirements for validators participating in the **Persian Gulf Blockchain (PGB) Public Testnet**.

[Documentation Home](../README.md)

The purpose of the Public Testnet is to evaluate network stability, decentralization, validator participation, staking behavior, rewards, security, and economic parameters under real network conditions.

These policies apply specifically to the Public Testnet and may be updated as testing progresses.

## 1. Validator Responsibilities

PGB Public Testnet validators are expected to:

- Keep their validator nodes online and synchronized.
- Maintain stable internet connectivity.
- Maintain sufficient server resources.
- Monitor node performance and validator status.
- Follow official PGB network and Runtime upgrade announcements.
- Maintain the security of their validator infrastructure.
- Report significant technical and security issues.
- Avoid behavior that may negatively affect network stability.

## 2. Validator Bond

The current required Bond for an approved external validator on the PGB Public Testnet is:

**100,000 PGC**

The current approved Testnet allocation is:

| Purpose | Amount |
|---|---:|
| Validator Bond | 100,000 PGC |
| Transaction Fees and Operations | 100 PGC |
| Total Allocation | 100,100 PGC |

Testnet PGC has no monetary value and is provided solely for testing and network participation.

The Testnet Bond requirement may be adjusted based on network conditions, testing results, and validator feedback.

## 3. Validator Account and Key Security

Validators are responsible for protecting their account credentials and validator session keys.

Validators must never share:

- Recovery phrases.
- Private keys.
- Account passwords.
- Validator session key secret phrases.
- Keystore files.
- SSH private keys.
- Server credentials.

PGB will never request these private credentials.

Only public account addresses and public session key information may be shared when required.

Use PGB Signer for account management and transaction signing through the official PGB Explorer.

Never use recovery phrases associated with real financial assets on the Public Testnet.

## 4. Validator Server Security

Validators should maintain appropriate security practices for their server and node infrastructure.

Recommended security measures include:

- Restricting unnecessary server access.
- Using SSH key-based authentication.
- Disabling unnecessary services.
- Restricting access through a properly configured firewall.
- Keeping the operating system and required software updated.
- Protecting administrative credentials.
- Restricting access to validator keystore files.
- Monitoring server resources and node logs.
- Maintaining sufficient disk space, memory, CPU, and network connectivity.

A dedicated non-root service account is recommended for hardened validator deployments.

## 5. Network and RPC Security

The default PGB peer-to-peer port is:

```text
30333/TCP
```

Validators should maintain appropriate peer-to-peer connectivity.

Administrative RPC interfaces and unsafe RPC methods must not be exposed to the public internet.

Restrict administrative RPC access to trusted local interfaces or appropriately secured private connections.

Do not expose validator keystore management functions to unauthorized users.

## 6. Session Keys and Validator Operation

The same active validator session keys must not be used simultaneously on multiple running validator instances.

Running the same validator identity or session keys on multiple active instances may cause conflicting consensus behavior, including equivocation.

When migrating to a new server:

1. Prepare and synchronize the replacement server.
2. Securely prepare the required session keys.
3. Stop the previous validator instance before activating the replacement with the same keys.
4. Confirm that only one validator instance is operating with those keys.
5. Verify synchronization and validator status.

If key compromise is suspected, follow a secure key rotation procedure and update the registered session keys on-chain.

## 7. Monitoring and Maintenance

Validators should regularly monitor:

- Node service status.
- Best and finalized block heights.
- Network peer connectivity.
- Blockchain synchronization.
- CPU and memory usage.
- Available disk space.
- Validator participation.
- Network and consensus errors.

Check validator service status:

```bash
sudo systemctl status pgb-validator.service --no-pager
```

View recent logs:

```bash
sudo journalctl -u pgb-validator.service -n 100 --no-pager
```

Monitor live logs:

```bash
sudo journalctl -u pgb-validator.service -f
```

Investigate persistent errors before performing unnecessary service restarts.

## 8. Software and Runtime Upgrades

Validators should follow official PGB announcements regarding:

- Node binary releases.
- Runtime upgrades.
- Security updates.
- Network configuration changes.
- Scheduled maintenance.

Download node software only from official PGB repositories.

Verify published file checksums before installing new node binaries.

Follow the instructions associated with each official release.

Do not replace the Chain Spec, delete the blockchain database, or modify validator configuration unless required by verified upgrade or recovery instructions.

Runtime upgrades and node binary upgrades are separate processes. A Runtime upgrade does not necessarily require replacing the node binary.

## 9. Backup and Recovery

Validators should maintain secure backups of essential recovery information and configuration.

Backup procedures should include:

- Secure storage of account recovery phrases.
- Encrypted backups of required validator key material.
- Secure copies of node configuration.
- Documentation of the server recovery process.

Never upload private key material or unencrypted keystore backups to public repositories or shared storage.

After a server failure or recovery, verify that the node is synchronized and that no duplicate validator instance is operating with the same session keys.

## 10. Availability and Network Participation

Validators should maintain reliable uptime and remain synchronized with the PGB network.

Temporary downtime caused by maintenance or technical issues may occur.

Extended downtime, repeated instability, serious misconfiguration, consensus offences, or behavior affecting network stability may result in consequences under the current Runtime rules or applicable Public Testnet policies.

Administrative Testnet participation policies and on-chain validator selection mechanisms are separate processes.

On-chain activation, deactivation, rewards, and penalties remain subject to the applicable Runtime configuration.

## 11. Rewards, Slashing and Economic Parameters

Validator rewards, staking behavior, offences, and slashing mechanisms operate according to the current PGB Testnet Runtime configuration.

During the Public Testnet, these mechanisms will be monitored and evaluated under real validator participation.

Current Testnet parameters are not defined as the final economic policy of the network.

Parameters subject to evaluation include:

- Validator rewards.
- Staking rewards.
- Validator commission policy.
- Bond requirements.
- Inflation.
- Transaction fees.
- Treasury economics.
- Uptime requirements.
- Slashing policy.
- Staking parameters.
- Validator participation requirements.

These parameters may be adjusted during or after the Public Testnet through applicable network procedures.

Public Testnet participation does not guarantee future financial rewards or Mainnet validator eligibility.

## 12. Security Incident Reporting

Validators should report significant security or operational incidents through official PGB communication channels.

Reportable incidents include:

- Suspected private key compromise.
- Persistent synchronization failures.
- Unexpected consensus behavior.
- Network instability.
- Software vulnerabilities.
- Unexpected staking or reward behavior.

Reports should include relevant technical information, software versions, and sanitized logs where appropriate.

Never include recovery phrases, private keys, passwords, server credentials, or other confidential information in reports.

Potentially exploitable vulnerabilities should be reported privately rather than disclosed through public GitHub issues.

## 13. Public Testnet Policy

The PGB Public Testnet is an evaluation and testing environment before the final network policies are established.

Participating validators contribute directly to evaluating network stability, decentralization, security, staking, validator operations, and economic behavior.

After completion of the PGB Public Testnet, the following information will be reviewed:

- Network performance and stability.
- Validator performance.
- Security test results.
- Staking behavior.
- Reward distribution.
- Economic test results.
- Network participation.
- Validator and community feedback.

Based on these results, PGB will establish and publish the final validator rules, reward policies, staking parameters, security requirements, and network economic policies applicable to the next stages of the network.

Public Testnet participation does not automatically establish or guarantee the same validator conditions, rewards, Bond requirements, or economic parameters for Mainnet.

## 14. Official Resources

- [PGB Website](https://persiangulfchain.com)
- [PGB Explorer](https://explorer.persiangulfchain.com)
- [PGB Signer](https://github.com/PGBOfficial/pgb-signer)
- [PGB Documentation](https://github.com/PGBOfficial/PGB-Docs)
- [Official Network Repository](https://github.com/PGBOfficial/persian-gulf-blockchain)
- [Official Network Releases](https://github.com/PGBOfficial/persian-gulf-blockchain/releases)
- [PGB Whitepaper](https://github.com/PGBOfficial/pgb-whitepaper)

---

**Persian Gulf Blockchain | PGB**

**Public Testnet — Validator Operations and Security Policy**
