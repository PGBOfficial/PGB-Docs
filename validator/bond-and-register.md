# Bond and Submit Validator Request

This guide explains how to create a validator account, receive Testnet PGC, bond the required amount, register session keys on-chain, and submit a validator request on the Persian Gulf Blockchain Public Testnet.

[Documentation Home](../README.md)

## 1. Prerequisites

Before proceeding, ensure that:

- Your PGB validator node is running.
- Your node is fully synchronized with the PGB Public Testnet.
- All six required session keys have been generated and inserted into the validator keystore.
- You have securely recorded the corresponding public keys.
- Your validator server has a stable internet connection.

## 2. Install PGB Signer

PGB Signer is the official browser extension for account management and transaction signing on the PGB Public Testnet.

Download the official Chrome extension:

[Download PGB Signer](https://github.com/PGBOfficial/pgb-signer/releases/download/v0.64.1-pgb-testnet.2/pgb-signer-release-chrome.zip)

Installation instructions:

1. Download and extract the ZIP file.
2. Open Google Chrome.
3. Navigate to `chrome://extensions`.
4. Enable Developer mode.
5. Select **Load unpacked**.
6. Select the extracted directory containing `manifest.json`.
7. Open PGB Signer.

For additional information:

[PGB Signer Documentation](https://github.com/PGBOfficial/pgb-signer)

## 3. Create Your Validator Account

Open PGB Signer and create a new account dedicated to your PGB validator.

During account creation:

1. Save your recovery phrase securely and offline.
2. Choose a name for your validator account.
3. Set a strong password.
4. Complete account creation.

Use a dedicated Testnet account.

Never import recovery phrases associated with real financial assets.

Never share your recovery phrase, private key, password, or validator secret phrases with PGB or any third party.

## 4. Connect Your Account to PGB Explorer

Open the official PGB Explorer:

https://explorer.persiangulfchain.com

Ensure that PGB Signer is enabled.

Confirm that the Explorer is connected to the Persian Gulf Blockchain Public Testnet.

Official RPC endpoint:

```text
wss://rpc.persiangulfchain.com
```

Navigate to:

**Accounts → My Accounts**

Allow the Explorer to access your PGB Signer accounts when requested.

Your validator account should now appear under **My Accounts**.

## 5. Submit Your Public Account Address to PGB

Copy the public address of your validator account from **My Accounts**.

Submit this public address to PGB through an official communication channel for validator approval.

Only your public account address is required at this stage.

Never submit:

- Recovery phrases.
- Private keys.
- Passwords.
- Validator secret phrases.
- Keystore files.

## 6. Receive Testnet PGC

After your validator funding request is approved, PGB will transfer:

**100,100 PGC**

to your approved validator account.

Current Testnet allocation:

| Purpose | Amount |
|---|---:|
| Validator Bond | 100,000 PGC |
| Transaction Fees and Validator Operations | 100 PGC |
| Total Allocation | 100,100 PGC |

Testnet PGC has no monetary value.

The required Testnet Bond and allocation may be adjusted in the future based on Public Testnet results and validator feedback.

## 7. Verify Your Balance

Navigate to:

**Accounts → My Accounts**

Confirm that the Testnet PGC has arrived before continuing.

Ensure that the correct validator account has received the allocation.

## 8. Bond Your PGC

Navigate to:

**Network → Staking → Accounts**

Select:

**+ Stash**

Select the validator account that received the Testnet PGC.

Enter the following Bond amount:

**100,000 PGC**

For **Reward Destination**, select:

**Staked**

Keep the remaining PGC available for transaction fees and validator operations.

Review the transaction information.

Sign the transaction using PGB Signer and submit it.

Wait until the transaction is finalized and confirm that it was executed successfully.

## 9. Verify Your Bond

Return to:

**Network → Staking → Accounts**

Confirm that your validator account displays the correct bonded amount.

Expected bonded amount:

**100,000 PGC**

Do not continue if the Bond transaction failed.

## 10. Prepare Your Session Keys Hex

The six session keys required by the PGB validator are:

- BABE
- GRANDPA
- ImOnline
- Mixnet
- Authority Discovery
- BEEFY

The combined Session Keys Hex must correspond exactly to the public keys stored in your validator node keystore.

The combined value must follow the SessionKeys encoding and field order defined by the current PGB Runtime.

The complete hexadecimal value begins with:

```text
0x...
```

Do not concatenate public keys based only on their order in the key generation or insertion documentation.

The runtime-defined field order must be confirmed before constructing the combined Session Keys Hex.

If you have not obtained a verified Session Keys Hex corresponding to your existing validator keystore, contact PGB through an official communication channel before continuing.

Only public session key information may be shared.

Never share private session keys, secret phrases, or keystore files.

## 11. Register Your Session Keys On-Chain

In PGB Explorer, navigate to:

**Developer → Extrinsics**

Complete the following steps:

1. Select your bonded validator account.
2. Select the `session` pallet.
3. Select `setKeys(keys, proof)`.
4. Paste your complete verified Session Keys Hex into the **keys** field.
5. Enter `0x` in the **proof** field.
6. Carefully review the account and Session Keys Hex.
7. Select **Submit Transaction**.
8. Review and sign the transaction using PGB Signer.
9. Wait until the transaction is finalized.
10. Confirm successful execution.

Expected extrinsic:

```text
session.setKeys(keys, proof)
```

Do not modify, shorten, or separate the verified Session Keys Hex.

## 12. Submit Your Validator Request

After successful session key registration, navigate to:

**Developer → Extrinsics**

Using the same bonded validator account:

1. Select the `staking` pallet.
2. Select `validate(prefs)`.
3. Set your validator preferences according to the current PGB Testnet validator policy.
4. Review the transaction.
5. Select **Submit Transaction**.
6. Sign the transaction using PGB Signer.
7. Wait until the transaction is finalized.
8. Confirm successful execution.

Expected extrinsic:

```text
staking.validate(prefs)
```

Successful execution registers your intention to participate as a validator.

It does not guarantee immediate inclusion in the active validator set.

## 13. Verify Transaction Results

Review the finalized transactions and their associated events in PGB Explorer.

Confirm that the Bond, Session Key registration, and Validator registration transactions were executed successfully.

A finalized transaction may still contain an execution failure.

Check the transaction events for:

```text
system.ExtrinsicSuccess
```

If the transaction contains:

```text
system.ExtrinsicFailed
```

Review the reported error before submitting another transaction.

## 14. Final Verification

Confirm that:

- Your validator node is online.
- Your node is fully synchronized.
- Your validator account is connected through PGB Signer.
- 100,000 PGC is bonded.
- Your Session Keys Hex has been registered successfully.
- Your `staking.validate` transaction has been executed successfully.
- Your validator account appears in the PGB Staking interface.
- Your validator node remains connected to the network.

Your PGB Testnet validator registration request is now complete.

PGB will review your validator status.

Activation remains subject to the current runtime staking rules, validator selection process, and applicable Testnet validator policy.

## 15. Next Step

Continue with:

[Validator Operations and Security](operations-and-security.md)

Keep your validator node online and monitor its synchronization, connectivity, and operational status.

## Official Resources

- [PGB Website](https://persiangulfchain.com)
- [PGB Explorer](https://explorer.persiangulfchain.com)
- [PGB Signer](https://github.com/PGBOfficial/pgb-signer)
- [PGB Signer Releases](https://github.com/PGBOfficial/pgb-signer/releases)
- [PGB Documentation](https://github.com/PGBOfficial/PGB-Docs)
- [Official Network Repository](https://github.com/PGBOfficial/persian-gulf-blockchain)

---

**Persian Gulf Blockchain | PGB**

**Public Testnet — Validator Bonding and Registration Guide**
