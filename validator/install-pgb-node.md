# Install PGB Node

This guide explains how to prepare a Linux server, install the official PGB node binary and download the official Persian Gulf Blockchain Public Testnet Chain Specification.

[Documentation Home](../README.md)

## 1. Server Requirements

Recommended environment:

- Ubuntu Server 24.04 LTS
- x86_64 (64-bit) architecture
- SSH access
- Stable internet connection
- Sufficient storage for blockchain synchronization

## 2. Connect to the Server

Connect to your Ubuntu server using SSH:

```bash
ssh root@YOUR_SERVER_IP
```

Replace `YOUR_SERVER_IP` with the public IP address of your server.

## 3. Update the Server and Install Dependencies

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install -y wget ca-certificates coreutils
```

## 4. Create PGB Directories

```bash
sudo mkdir -p /opt/pgb/bin
sudo mkdir -p /etc/pgb
sudo mkdir -p /var/lib/pgb
```

| Directory | Purpose |
|---|---|
| `/opt/pgb/bin` | PGB node binary |
| `/etc/pgb` | Network configuration and Chain Spec |
| `/var/lib/pgb` | Blockchain database and node data |

## 5. Download the Official PGB Node Binary

Download the official binary from the PGB GitHub Release:

```bash
sudo wget https://github.com/PGBOfficial/persian-gulf-blockchain/releases/download/testnet-v1.0.0/pgb-node -O /opt/pgb/bin/pgb-node
```

## 6. Download the Official Testnet Chain Spec

```bash
sudo wget https://github.com/PGBOfficial/persian-gulf-blockchain/releases/download/testnet-v1.0.0/pgb-testnet.json -O /etc/pgb/pgb-testnet.json
```

Only download network files from official PGB repositories.

## 7. Verify File Integrity

Verify the SHA256 checksum of the PGB node binary:

```bash
sha256sum /opt/pgb/bin/pgb-node
```

Expected SHA256:

```text
5ec66aa60ff4df56be96126f0b191bb5b1306d345286fc16b8421fd24595dd4d
```

Verify the SHA256 checksum of the Testnet Chain Spec:

```bash
sha256sum /etc/pgb/pgb-testnet.json
```

Expected SHA256:

```text
b7ee39a857d80874d2e0ea86f172fe7edf0fc5c112a4dd9bb023a93dbc80362c
```

Alternatively, verify both files automatically:

```bash
echo "5ec66aa60ff4df56be96126f0b191bb5b1306d345286fc16b8421fd24595dd4d  /opt/pgb/bin/pgb-node" | sha256sum -c -

echo "b7ee39a857d80874d2e0ea86f172fe7edf0fc5c112a4dd9bb023a93dbc80362c  /etc/pgb/pgb-testnet.json" | sha256sum -c -
```

Both verification commands must return `OK`.

If either checksum does not match, stop the installation and download the affected file again from the official release.

Matching checksums confirm that the downloaded files match the published reference checksums. They do not independently certify software security.

## 8. Make the Node Binary Executable

After successfully verifying both files, run:

```bash
sudo chmod +x /opt/pgb/bin/pgb-node
```

## 9. Verify the PGB Node Installation

```bash
/opt/pgb/bin/pgb-node --version
```

If the installation is successful, the installed PGB node version will be displayed without errors.

## 10. Installation Completed

The following files and directories should now be available:

```text
/opt/pgb/bin/pgb-node
/etc/pgb/pgb-testnet.json
/var/lib/pgb/
```

The PGB node binary and official Testnet Chain Spec are now installed.

Continue with the node configuration and startup documentation.

Installing the node does not automatically start blockchain synchronization or register the node as a validator.

## Official Resources

- [PGB Website](https://persiangulfchain.com)
- [PGB Explorer](https://explorer.persiangulfchain.com)
- [Official Network Releases](https://github.com/PGBOfficial/persian-gulf-blockchain/releases)
- [PGB Documentation](https://github.com/PGBOfficial/PGB-Docs)

---

**Persian Gulf Blockchain | PGB**

**Public Testnet — Node Installation Guide**
