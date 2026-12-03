# OPNsense 26.7 — VLANs, DHCP, and Firewall Policy

Sanitized configuration summary for VM `101 (OPNsense)` running on Proxmox VE (`psalm.home.arpa`) over a single VLAN-aware VirtIO trunk (`vtnet0` → `vmbr0`).

## 1. Interface & 802.1Q VLAN Assignments

| Interface Name | Device | 802.1Q Tag | IPv4 Gateway | Dnsmasq DHCP Pool | Purpose |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **LAN** | `vtnet0` | Untagged (Native VLAN 1) | `192.168.100.1/24` | Disabled (Static) | Isolated management plane |
| **USER_LAN** | `vlan01` (`vtnet0`) | `20` | `192.168.20.1/24` | `192.168.20.100` – `.200` | Standard client / user test VLAN |
| **LAB_DMZ** | `vlan02` (`vtnet0`) | `30` | `192.168.30.1/24` | `192.168.30.100` – `.200` | Isolated security testing / DMZ VLAN |

## 2. Firewall Aliases

| Alias Name | Type | Members | Description |
| :--- | :--- | :--- | :--- |
| `Internal_Networks` | Network(s) | `192.168.100.0/24`, `192.168.20.0/24`, `192.168.30.0/24` | Groups all private lab VLANs for scalable inter-VLAN isolation |

## 3. Firewall Rules (Evaluated Top-to-Bottom, Inbound)

### `LAN` (Management — VLAN 1)
| Order | Action | Protocol | Source | Destination | Port | Log | Description |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Auto | Pass | TCP | Any | LAN address | 443 | No | Built-in Anti-Lockout Rule |
| 1 | Pass | Any | `LAN net` | Any | Any | No | Default allow LAN to any rule (one-way admin access to all VLANs) |

### `USER_LAN` (VLAN 20)
| Order | Action | Protocol | Source | Destination | Port | Log | Description |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Auto | Pass | UDP | Any | `USER_LAN address` | 67/68 | No | Dnsmasq automatic DHCP rule |
| 1 | Pass | TCP/UDP | `USER_LAN net` | `USER_LAN address` | 53 (DNS) | No | Allow DNS to OPNsense |
| 2 | **Block** | Any | `USER_LAN net` | `Internal_Networks` | Any | **Yes** | Block USER_LAN to Internal Networks |
| 3 | Pass | Any | `USER_LAN net` | Any | Any | No | Allow USER_LAN Outbound (future WAN) |

### `LAB_DMZ` (VLAN 30)
| Order | Action | Protocol | Source | Destination | Port | Log | Description |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Auto | Pass | UDP | Any | `LAB_DMZ address` | 67/68 | No | Dnsmasq automatic DHCP rule |
| 1 | Pass | TCP/UDP | `LAB_DMZ net` | `LAB_DMZ address` | 53 (DNS) | No | Allow DNS to OPNsense |
| 2 | **Block** | Any | `LAB_DMZ net` | `Internal_Networks` | Any | **Yes** | Block LAB_DMZ to Internal Networks |
| 3 | Pass | Any | `LAB_DMZ net` | Any | Any | No | Allow LAB_DMZ Outbound (future WAN) |

## 4. Verification Summary
- **DHCP & 802.1Q Tagging:** Confirmed physical client on Switch Port 3 pulled `192.168.20.121/24` (Gateway `192.168.20.1`, DNS suffix `internal`) and Port 4 pulled `192.168.30.x/24`.
- **Least-Privilege Isolation:** Confirmed ICMP (`ping`) and HTTPS (`:8006`) from `LAB_DMZ` to Management (`192.168.100.1–.3`) timed out and generated logged block entries in **Firewall → Log Files → Live View**, while local DNS (`nslookup` to `192.168.30.1`) succeeded.

## 5. Verification Screenshots

![OPNsense Firewall Rules overview showing LAN, LAB_DMZ, and USER_LAN interface rules](<../docs/screenshots/OPNsense-Screenshots/Screenshot 2026-12-03 080746.png>)

![OPNsense Firewall Live View log showing LAB_DMZ block entries and LAN pass entries](<../docs/screenshots/OPNsense-Screenshots/Screenshot 2026-12-03 072225.png>)

![Verificaton of VLAN Port Tags and Configurations](<../docs/screenshots/OPNsense-Screenshots/Screenshot 2026-12-03 080844.png>)
