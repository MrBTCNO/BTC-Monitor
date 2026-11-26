# BTC Monitor

**Bitcoin Node Monitoring Dashboard**

Developed by MrBitcoinNorway
Copyright (c) 2026 Rett IT AS
Website: https://mrbitcoin.no

**Version: 1.1.0**

## What is BTC Monitor?

BTC Monitor is a Linux terminal dashboard designed to monitor Bitcoin Core nodes.

It provides a real-time overview of blockchain synchronization, network activity, mempool statistics, system resources, storage capacity and SSD health.

The dashboard is developed by MrBitcoinNorway and is released as open-source software under the MIT License.

## Features

- Live Bitcoin Core blockchain monitoring
- Automatic network detection (Mainnet, Testnet, Testnet4, Signet and Regtest)
- Colour-coded network identification
- Automatic Bitcoin Core offline detection
- Red NO I/O indicators during outages
- Automatic recovery without restarting the dashboard
- Mempool statistics and fee estimates
- Mempool history
- CPU, RAM, temperature and system load monitoring
- Linux network traffic monitoring
- Four-SSD SMART health monitoring
- Storage pool capacity monitoring
- SSH, RDP, firewall and Bitcoin service monitoring
- Configurable refresh interval

## Offline operation and automatic recovery

BTC Monitor remains open when Bitcoin Core becomes unavailable.

During an outage:

- Overall health changes to RED.
- Bitcoin service health changes to RED.
- Blockchain and mempool information displays NO I/O in red.
- Fee estimates are unavailable and display NO I/O.
- Mempool history pauses to prevent false data.
- CPU, RAM, temperature, Linux network and storage monitoring continue normally.

When Bitcoin Core becomes available again, BTC Monitor automatically resumes live blockchain and mempool information on the next refresh cycle.

No dashboard restart is required.

BTC Monitor does not start, stop or restart Bitcoin Core. Service management remains under the control of the system administrator.

## Requirements

BTC Monitor is designed for Linux systems running Bash and Bitcoin Core.

The following tools are required or used:

- Bash
- Bitcoin Core and bitcoin-cli
- jq
- coreutils
- smartmontools
- lm-sensors
- iproute2
- curl
- systemd
- sudo
- awk
- df
- tput

On Ubuntu, install the supporting packages with:

`sudo apt update`

`sudo apt install jq coreutils smartmontools lm-sensors iproute2 curl`

Bitcoin Core must already be installed and configured.

## Installation

1. Download or clone the BTC Monitor repository.
2. Make the script executable:

   `chmod +x btc-monitor`

3. Copy the example configuration:

   `cp btc-monitor.conf.example btc-monitor.conf`

4. Edit `btc-monitor.conf` and set the correct paths and device identifiers for your system.
5. Install the configuration in the system configuration directory:

   `sudo install -o root -g root -m 600 btc-monitor.conf /etc/btc-monitor.conf`

6. Run BTC Monitor:

   `./btc-monitor`

The configuration must contain exactly four SSD names and four corresponding device paths. Replace all example device placeholders before running the dashboard.

## Configuration

BTC Monitor reads its configuration from:

`/etc/btc-monitor.conf`

If that file does not exist, it checks for `btc-monitor.conf` in the same directory as the script.

Start with `btc-monitor.conf.example` and adjust the settings for your system:

- `CLI`: path to bitcoin-cli
- `CONF`: path to bitcoin.conf
- `DATA`: Bitcoin Core data directory
- `BITCOIN_USER`: Linux account running Bitcoin Core
- `STORAGE`: storage pool mount point
- `DISK_MOUNT_BASE`: base directory for SSD mount points
- `DISKS`: four SSD display names
- `DEVICES`: four corresponding device paths
- `REFRESH`: dashboard refresh interval in seconds

All four SSD names and all four device paths must be configured.

## Security

The configuration file is sourced as Bash code by BTC Monitor. Only use configuration files you trust and protect them from unauthorized modification.

The recommended installation command sets the configuration file permissions to owner-only access:

`sudo install -o root -g root -m 600 btc-monitor.conf /etc/btc-monitor.conf`

Review the example configuration and replace all placeholders before running BTC Monitor.

## Release

**BTC Monitor v1.1.0**

This release improves Bitcoin Core offline detection and automatic recovery. The dashboard remains available during Bitcoin Core outages and resumes live monitoring when the node comes back online.

## Support and feedback

For project information, updates and support, visit:

https://mrbitcoin.no

For bug reports and feature requests, use the GitHub Issues page.

## License

BTC Monitor is released under the MIT License.

Copyright (c) 2026 Rett IT AS

Developed by MrBitcoinNorway.
