# Troubleshooting Log

Documenting real issues encountered during the build and how they were resolved.

---

### 1. False "Write-Protected" / Format Prompt After Flashing Proxmox USB
- **Symptom:** After flashing the Proxmox VE ISO to the USB drive with balenaEtcher on Windows, Windows prompted to format the drive or flagged it as unreadable/write-protected.
- **Root Cause:** Proxmox uses a Linux/EFI raw block-level partition layout that Windows File Explorer cannot natively mount.
- **Resolution:** Inspected the drive in **Windows Disk Management** to confirm the EFI and Linux partitions were intact rather than formatting the drive. Booted the Mini PC from the USB without issue.

### 2. Mini PC Bypassing USB Installer on Boot
- **Symptom:** The Beelink Mini PC booted directly into its pre-installed OS instead of the Proxmox USB installer.
- **Root Cause:** Secure Boot was enabled and the internal SSD had higher boot priority in UEFI.
- **Resolution:** Entered BIOS/UEFI, disabled Secure Boot, and overrode the boot menu to select the USB flash drive.

### 3. Reaching Proxmox Web UI Without a Router or DHCP Server
- **Symptom:** Because the lab was built offline at a desk without a downstairs ISP router connection, neither the Mini PC nor the laptop could pull an automatic IP address.
- **Root Cause:** No active DHCP server on the managed switch.
- **Resolution:** Assigned static IPv4 addresses on the same `/24` subnet—`192.168.100.2/24` on `psalm` and `192.168.100.10/24` on the laptop's Ethernet adapter—establishing a direct Layer 2/3 management link over the managed switch while keeping laptop Wi-Fi active for downloads.

### 4. OPNsense Image Rejected / Unbootable Format
- **Symptom:** The official OPNsense DVD download ends in `.iso.bz2`, which Proxmox cannot mount directly as a virtual optical disc.
- **Root Cause:** `.bz2` is a compressed archive wrapper around the raw ISO image.
- **Resolution:** Extracted the archive locally to obtain the uncompressed `OPNsense-26.7-dvd-amd64.iso` (~2.1 GB) before uploading to `local (psalm)` ISO storage.

### 5. Ubuntu Installer Waiting on Offline Network & Post-Install Media Prompt
- **Symptom:** During VM `100 (ubuntu-lab)` installation, the installer attempted to configure DHCP on the offline bridge, and upon reboot prompted to remove the installation medium.
- **Resolution:** Selected **Continue without network** during setup to complete the offline install. Post-install, navigated to **Hardware → CD/DVD Drive (ide2)** in Proxmox, set media to **Do not use any media**, and rebooted cleanly into Ubuntu.
