# 01 — Proxmox VE Setup & Baseline Provisioning

## 1. Bare-Metal Hypervisor Installation
- **Boot Media:** Flashed the Proxmox VE ISO onto a USB drive using balenaEtcher.
- **BIOS/UEFI Configuration:** Disabled Secure Boot and adjusted boot priority to boot from the USB installer.
- **Network Configuration (Offline):** Assigned static management parameters during installation so the host could be administered without an upstream DHCP server:
  - **FQDN:** `psalm.home.arpa` (RFC 8375 compliant)
  - **IPv4 / CIDR:** `192.168.100.2/24`
  - **Gateway / DNS:** `192.168.100.1`
- **Headless Transition:** Verified local console login (`root@psalm`) and web UI availability (`[https://192.168.100.2:8006/](https://192.168.100.2:8006/)`), then disconnected the temporary HDMI monitor, keyboard, and mouse.

![Proxmox VE 9.3.1 node summary for psalm, showing VM 100 (ubuntu-lab) and VM 101 (OPNsense)](screenshots/proxmox/01-psalm-node-summary.png)

## 2. Isolated Management Network
To keep lab traffic completely separate from the home Wi-Fi network:
- **Switch Port 1:** Connected to the Beelink Mini PC (`192.168.100.2/24`).
- **Switch Port 2:** Connected to the Windows admin laptop, configured with a static IPv4 address of `192.168.100.10` (Subnet Mask `255.255.255.0`).
- **VLAN Trunk Preparation:** In Proxmox (`psalm` → **System** → **Network**), edited the Linux Bridge `vmbr0` and enabled **VLAN aware** (`bridge-vlan-aware yes`) so the single physical NIC can carry tagged 802.1Q frames.

## 3. Virtual Machine Provisioning

### VM 100: `ubuntu-lab`
- **Resources:** 2 vCPUs, 4096 MiB RAM, 32 GiB virtual disk (`local-lvm`), `vmbr0` (VirtIO).

![VM 100 (ubuntu-lab) running with 2 vCPUs, 4 GiB RAM, and a 32 GiB boot disk](screenshots/proxmox/02-vm100-ubuntu-lab-summary.png)

- **Post-Install Hardening & Housekeeping:**
  - Detached the Ubuntu `.iso` from `CD/DVD Drive (ide2)` (`none`) to prevent accidental installer reboots.
  - Created a clean baseline snapshot named `fresh-install` for rapid rollback during future testing.

![VM 100 baseline snapshot in the Proxmox Snapshots view](screenshots/proxmox/03-vm100-baseline-snapshot.png)

### VM 101: `OPNsense` (Staged)
- **Media:** Downloaded `OPNsense-26.7-dvd-amd64.iso.bz2`, decompressed to raw `.iso`, and uploaded to `local (psalm)`.
- **Resources:** 2 vCPUs (Type: `host` to expose physical CPU crypto instructions), 2048 MiB RAM, 32 GiB virtual disk (`local-lvm`).
- **Networking:** Attached to `vmbr0` (VirtIO) with **VLAN Tag** left blank (allowing OPNsense to manage 802.1Q tags directly) and the Proxmox virtual **Firewall** checkbox unchecked.
