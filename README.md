# BTC Monitor

**Bitcoin Node Monitoring Dashboard**

Developed by MrBitcoinNorway  
Copyright (c) 2026 Rett IT AS  
Website: https://mrbitcoin.no

**Version: 1.1.2**

BTC Monitor is a Linux terminal dashboard for monitoring a Bitcoin Core node and its host system. It provides live blockchain and mempool information, network activity, system resources, storage capacity and SSD health in a colour-coded terminal interface.

## Features

- Live Bitcoin Core blockchain and network monitoring
- Automatic detection of Mainnet, Testnet, Testnet4, Signet and Regtest
- Bitcoin Core version and archival/pruned-node status
- Peer counts, inbound/outbound connections, downloaded and uploaded data
- Mempool statistics, fee estimates and recent mempool history
- Automatic Bitcoin Core outage detection and recovery
- Red `NO I/O` indicators when Bitcoin Core data is unavailable
- CPU usage, load and temperature monitoring
- RAM usage and storage-pool capacity monitoring
- Approximate received and transmitted network traffic over a rolling one-hour window
- Four-drive SMART health monitoring
- SSH, RDP, firewall and Bitcoin service status
- Adaptive terminal layout for wide and narrow terminals
- Configurable refresh interval (20 seconds by default)

BTC Monitor does not start, stop or restart Bitcoin Core. Bitcoin Core service management remains under the control of the system administrator.

## Requirements

BTC Monitor is designed for Linux systems running Bash and Bitcoin Core.

It uses the following system tools:

- Bitcoin Core (`bitcoind` and `bitcoin-cli`)
- Bash
- `jq`
- `smartmontools`
- `lm-sensors`
- `iproute2`
- `curl`
- `systemd`
- `sudo`
- Standard utilities including `awk`, `df`, `tput` and coreutils

On Ubuntu or Debian, install the supporting packages with:

```bash
sudo apt update
sudo apt install jq smartmontools lm-sensors iproute2 curl
```

Install Bitcoin Core separately and make sure `bitcoin-cli` can access your node using the configuration you intend to use.

## Installation

### 1. Download the source

Clone the repository:

```bash
git clone https://github.com/MrBTCNO/BTC-Monitor.git
cd BTC-Monitor
```

Alternatively, download the source archive from the [v1.1.2 GitHub release](https://github.com/MrBTCNO/BTC-Monitor/releases/tag/v1.1.2).

### 2. Install the dashboard command

```bash
sudo install -o root -g root -m 755 btc-monitor /usr/local/bin/btc-monitor
```

This installs the command system-wide, so you can launch it by typing `btc-monitor` from any working directory.

### 3. Create your configuration

Start with the example configuration:

```bash
cp btc-monitor.conf.example btc-monitor.conf
nano btc-monitor.conf
```

Edit the Bitcoin Core paths, Linux account, storage-pool mount point, four SSD display names and four corresponding device paths to match your system.

The example contains placeholder SSD device paths. Replace all four before running BTC Monitor.

### 4. Install the configuration securely

Install the configuration for the account that will run the dashboard:

```bash
sudo install -o "$(id -un)" -g "$(id -gn)" -m 600 btc-monitor.conf /etc/btc-monitor.conf
```

The configuration is sourced as Bash code, so only use a configuration file you trust. Owner-only permissions protect it from other local users while allowing your account to read it.

### 5. Launch BTC Monitor

```bash
btc-monitor
```

BTC Monitor reads `/etc/btc-monitor.conf` by default. If that file is not present, it checks for `btc-monitor.conf` alongside the running script. You can also specify a configuration file explicitly with the `BTC_MONITOR_CONFIG` environment variable:

```bash
BTC_MONITOR_CONFIG="$HOME/path/to/btc-monitor.conf" btc-monitor
```

Exit the dashboard with `Ctrl+C`.

## Configuration

Edit `btc-monitor.conf.example` before installing it. The main settings are:

| Setting | Purpose |
|---|---|
| `CLI` | Path to `bitcoin-cli` |
| `CONF` | Path to `bitcoin.conf` |
| `DATA` | Bitcoin Core data directory |
| `BITCOIN_USER` | Linux account running Bitcoin Core |
| `STORAGE` | Storage-pool mount point |
| `DISK_MOUNT_BASE` | Base directory for SSD mount points |
| `DISKS` | Four SSD display names |
| `DEVICES` | Four corresponding SSD device paths |
| `REFRESH` | Dashboard refresh interval in seconds (optional; default 20) |

The configuration must define exactly four SSD names and four corresponding device paths.

## Offline operation and automatic recovery

BTC Monitor remains open when Bitcoin Core becomes unavailable.

During an outage, the dashboard reports the node as unavailable and displays `NO I/O` in red for affected blockchain and mempool data. Mempool history pauses rather than recording false values. Host-level monitoring, including CPU, RAM, temperature, Linux network and storage, continues.

When Bitcoin Core becomes available again, live blockchain and mempool information resumes on the next refresh cycle. No dashboard restart is required.

## Support and feedback

For project information and updates, visit:

https://mrbitcoin.no

For bug reports and feature requests, use [GitHub Issues](https://github.com/MrBTCNO/BTC-Monitor/issues).

## License

BTC Monitor is released under the MIT License. See [LICENSE](LICENSE).

Copyright (c) 2026 Rett IT AS  
Developed by MrBitcoinNorway.
