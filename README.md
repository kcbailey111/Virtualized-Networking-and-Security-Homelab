# Virtualized Networking & Security Homelab

A bare-metal virtualization and network security homelab built to practice Type-1 hypervisor administration, 802.1Q VLAN segmentation, firewall policy enforcement, and network traffic analysis.

## Architecture Overview

![Lab Topology](diagrams/lab-topology.png)

```text
[Admin Laptop: 192.168.100.10/24]
              │
         (Switch Port 2)
              ▼
      [Managed Switch]
              ▲
         (Switch Port 1 — 802.1Q Trunk Ready)
              │
[Beelink Mini PC — Proxmox VE 9.3.1]
  Host: psalm.home.arpa (192.168.100.2/24)
  Bridge: vmbr0 (VLAN-aware)
   ├── VM 100: ubuntu-lab (Ubuntu Linux | 2 vCPU | 4 GB RAM | 32 GB Disk)
   └── VM 101: OPNsense   (Staged Firewall | 2 vCPU [host] | 2 GB RAM | 32 GB Disk)
```

![Proxmox VE node summary for psalm](docs/screenshots/proxmox/01-psalm-node-summary.png)

## Hardware & Software Stack

| Component | Specification / Role |
| :--- | :--- |
| **Compute Host** | Beelink Mini PC (Single Gigabit NIC, running headless) |
| **Hypervisor** | Proxmox VE 9.3.1 (`psalm.home.arpa`) |
| **Network Switch** | Managed Gigabit Switch (802.1Q VLAN capable) |
| **Management Network** | Isolated offline subnet (`192.168.100.0/24`) with static IPv4 addressing |
| **Workstation / Lab VM** | `100 (ubuntu-lab)` — Ubuntu Linux with `fresh-install` baseline snapshot |
| **Virtual Firewall** | `101 (OPNsense)` — `OPNsense-26.7-dvd-amd64.iso` staged on `vmbr0` |

## Project Roadmap

- [x] **Phase 1: Bare-Metal & Virtualization Baseline**
  - Flash and install Proxmox VE on bare-metal hardware; transition to headless management.
  - Build isolated management subnet (`192.168.100.0/24`) with RFC 8375-compliant naming (`psalm.home.arpa`).
  - Enable 802.1Q VLAN awareness on `vmbr0` for single-cable trunking.
  - Deploy `ubuntu-lab` VM, detach install media, and capture `fresh-install` snapshot.
  - Stage `OPNsense` firewall VM (`101`) with `host` CPU passthrough for future VPN acceleration.
- [ ] **Phase 2: Multi-VLAN Segmentation & Firewalling**
  - Install OPNsense and configure Router-on-a-Stick VLANs (Management, User LAN, Isolated Lab/DMZ).
  - Configure matching 802.1Q trunk and access ports on the managed switch.
  - Enforce least-privilege inter-VLAN firewall rules and local DHCP/DNS.
- [ ] **Phase 3: Network Traffic Analysis & Detection**
  - Deploy Wireshark, `tcpdump`, and Zeek on `ubuntu-lab` for packet and protocol log analysis.
  - Build Python-based Network Anomaly and DNS Exfiltration detection scripts.

## Repository Structure

- [`docs/01-proxmox-setup.md`](docs/01-proxmox-setup.md) — Step-by-step hypervisor install, static IPv4 setup, and VM provisioning.
- [`docs/troubleshooting-log.md`](docs/troubleshooting-log.md) — Real-world hardware, BIOS, and networking issues resolved during the build.
- `docs/screenshots/` — Proxmox and lab screenshots referenced by the docs.
- `diagrams/` — Network topology diagrams.
- `configs/` — *(Planned)* Sanitized OPNsense firewall rules and switch VLAN port tables.
- `projects/` — *(Planned)* Traffic analysis investigations and Python security tools.
