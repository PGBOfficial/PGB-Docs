# Start and Sync Validator Node

This guide explains how to configure, start and synchronize a PGB validator node with the Persian Gulf Blockchain Public Testnet.

[Documentation Home](../README.md)

Before proceeding, ensure that:

- The official PGB node binary is installed.
- The official Testnet Chain Spec is installed.
- All six required session keys have been inserted.
- The server has a stable internet connection.
- TCP port 30333 is accessible for peer-to-peer communication.

The validator will run continuously as a background service and does not require your local computer or SSH connection to remain active.

## 1. Set Your Validator Name

Choose a unique name for your validator.

Replace `YOURNAME` with your preferred validator name:

```bash
VALIDATOR_NAME="PGB-Validator-YOURNAME"
```

Example:

```bash
VALIDATOR_NAME="PGB-Validator-Alice"
```

Run only the command containing your chosen validator name.

## 2. Create the Validator Service

In the same SSH session, copy and execute the following command:

```bash
sudo tee /etc/systemd/system/pgb-validator.service > /dev/null <<EOF
[Unit]
Description=PGB Validator
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=root
ExecStart=/opt/pgb/bin/pgb-node --chain /etc/pgb/pgb-testnet.json --base-path /var/lib/pgb --validator --force-authoring --name "${VALIDATOR_NAME}" --port 30333
Restart=always
RestartSec=5
LimitNOFILE=65536

[Install]
WantedBy=multi-user.target
EOF
```

Verify the generated service configuration:

```bash
sudo cat /etc/systemd/system/pgb-validator.service
```

Ensure that your selected validator name appears in the `ExecStart` configuration.

This service configuration uses the existing PGB Testnet installation layout. Running a validator under a dedicated non-root service account is recommended for production deployments.

## 3. Check Network Connectivity

Ensure that TCP port 30333 is permitted by your server firewall and hosting provider.

If UFW is already enabled, allow the PGB peer-to-peer port:

```bash
sudo ufw allow 30333/tcp
```

Do not expose administrative RPC interfaces or unsafe RPC methods to the public internet.

## 4. Start the Validator Node

Reload systemd:

```bash
sudo systemctl daemon-reload
```

Enable and start the validator service:

```bash
sudo systemctl enable --now pgb-validator.service
```

The validator node will now run as a background service.

The service is also configured to start automatically after a server reboot.

## 5. Check Validator Status

```bash
sudo systemctl status pgb-validator.service --no-pager
```

The expected service status is:

```text
active (running)
```

This confirms that the node process is running. It does not confirm that blockchain synchronization is complete or that the validator has entered the active validator set.

If the service fails to start, inspect the recent logs:

```bash
sudo journalctl -u pgb-validator.service -n 100 --no-pager
```

Resolve any reported errors before continuing.

## 6. Monitor Blockchain Synchronization

Open the live validator logs:

```bash
sudo journalctl -u pgb-validator.service -f
```

During initial synchronization, the logs may show output similar to:

```text
Syncing, target=#490053 (3 peers), best: #1536, finalized #1024
```

`Syncing` indicates that the node is downloading and synchronizing blockchain data.

The `best` and `finalized` block numbers should generally increase as synchronization progresses.

Synchronization time depends on:

- Current blockchain height.
- Server performance.
- Storage performance.
- Internet connection speed.
- Available network peers.

After synchronization, the logs may show output similar to:

```text
Idle (3 peers), best: #490563, finalized #490561
```

The block numbers and peer counts above are examples only.

## 7. Confirm Full Synchronization

Open the official PGB Explorer:

https://explorer.persiangulfchain.com

Compare the current network block height with the block height reported in your validator logs.

Confirm that:

- The node has connected network peers.
- The best block height is close to the current network height.
- Finalized blocks continue to advance.
- The node is following newly produced blocks.
- No persistent synchronization or network errors are reported.

An `Idle` message alone does not prove that the node is fully synchronized.

Do not proceed to bonding or validator registration until synchronization has been confirmed.

## 8. Exit the Live Logs

Press:

```text
Ctrl+C
```

This only closes the live log view.

It does not stop the validator node.

## 9. Confirm the Validator Is Still Running

```bash
sudo systemctl status pgb-validator.service --no-pager
```

The service should continue to show:

```text
active (running)
```

You can now close your SSH connection or turn off your local computer.

The validator will continue running on the server.

## 10. Validator Service Management

Check service status:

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

Restart the validator:

```bash
sudo systemctl restart pgb-validator.service
```

Stop the validator:

```bash
sudo systemctl stop pgb-validator.service
```

Start the validator:

```bash
sudo systemctl start pgb-validator.service
```

Check automatic startup configuration:

```bash
sudo systemctl is-enabled pgb-validator.service
```

The expected result is:

```text
enabled
```

Avoid unnecessary service interruptions, particularly after the validator becomes active.

## 11. Next Step

After confirming that your validator node is fully synchronized, continue with the official bonding and validator registration documentation.

Starting a validator node does not automatically register it as an active validator.

Validator participation depends on successful on-chain registration, session key configuration and the network's staking and validator selection rules.

## Important Security and Operational Notes

- Keep the validator server online continuously.
- Protect all private session key material.
- Never share recovery phrases or private keys.
- Do not publicly expose administrative RPC interfaces.
- Do not run multiple validator instances using the same session keys.
- Monitor synchronization, peer connectivity and service availability.
- Closing SSH does not stop the validator.
- The enabled validator service starts automatically after a server reboot.

## Official Resources

- [PGB Website](https://persiangulfchain.com)
- [PGB Explorer](https://explorer.persiangulfchain.com)
- [PGB Documentation](https://github.com/PGBOfficial/PGB-Docs)
- [Official Network Repository](https://github.com/PGBOfficial/persian-gulf-blockchain)

---

**Persian Gulf Blockchain | PGB**

**Public Testnet — Validator Startup and Synchronization Guide**
