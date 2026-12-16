# IP plan

**Status:** in progress (design). **As of 2026-12-16.** These are the addresses I will type in from early February through 2027-02-14. Nothing is assigned on a device yet.

Policy and port roles are in [network-design.md](network-design.md).

## Conventions

- Lab summary: `10.10.0.0/16`, with one /24 per VLAN. Mask on every VLAN: `255.255.255.0`.
- The gateway on each VLAN is `.1` on OPNsense.
- `.0` is the network address and `.255` is the broadcast. I do not assign either.
- `.2` through `.20` are infrastructure static addresses, configured on the device.
- `.21` through `.99` are reserved for later DHCP reservations. None are assigned.
- `.100` through `.199` is the DHCP pool, except on MGMT, which has no pool.
- `.200` through `.254` is spare.
- Internal DNS suffix: `lab.home.arpa`.
- Infrastructure addresses are static on the device. MGMT runs no DHCP server, so a DHCP reservation cannot create them.
- MAC addresses, serial numbers, and service tags stay out of this repo. When a future reservation needs a MAC, I keep that MAC in a local note.

## Static infrastructure

| Device | Interface | Address | Gateway | DNS | Hostname | Status |
| --- | --- | --- | --- | --- | --- | --- |
| OPNsense | VLAN 10 | 10.10.10.1/24 | — (this is the gateway) | local resolver | `opnsense.lab.home.arpa` | Planned |
| OPNsense | VLAN 20 | 10.10.20.1/24 | — | local resolver | same host | Planned |
| OPNsense | VLAN 30 | 10.10.30.1/24 | — | local resolver | same host | Planned |
| OPNsense | VLAN 40 | 10.10.40.1/24 | — | local resolver | same host | Planned |
| OPNsense | VLAN 50 | 10.10.50.1/24 | — | local resolver | same host | Planned |
| OPNsense | WAN (`net0` on `vmbr0`) | `<DHCP from the home router>` | `<home router LAN address>` | — | — | Planned |
| OPNsense | trunk parent (`net1`) | none | — | — | — | Planned |
| Proxmox VE | `vmbr1.10` | 10.10.10.2/24 | 10.10.10.1 | 10.10.10.1 | `pve.lab.home.arpa` | Planned |
| TL-SG108E | management | 10.10.10.3/24 | 10.10.10.1 | 10.10.10.1 | `sw1.lab.home.arpa` | Planned |

`10.10.10.4` through `10.10.10.20` are reserved for later infrastructure and are unassigned.

## Per-VLAN ranges

| VLAN | Network | Broadcast | Gateway | Infrastructure | Later reservations | DHCP pool | Spare |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 10 MGMT | 10.10.10.0 | 10.10.10.255 | 10.10.10.1 | .2 Proxmox, .3 switch, .4–.20 reserved | none (no DHCP) | none | .200–.254 |
| 20 TRUSTED | 10.10.20.0 | 10.10.20.255 | 10.10.20.1 | .2–.20 reserved | .21–.99 | .100–.199 | .200–.254 |
| 30 IOT | 10.10.30.0 | 10.10.30.255 | 10.10.30.1 | .2–.20 reserved | .21–.99 | .100–.199 | .200–.254 |
| 40 LAB | 10.10.40.0 | 10.10.40.255 | 10.10.40.1 | .2–.20 reserved | .21–.99 | .100–.199 | .200–.254 |
| 50 GUEST | 10.10.50.0 | 10.10.50.255 | 10.10.50.1 | .2–.20 reserved | .21–.99 | .100–.199 | .200–.254 |

Planned lease times: 12 hours on VLANs 20, 30, and 40; 2 hours on VLAN 50.

My laptop uses DHCP on VLAN 20 when it is plugged into switch port 3. It has no reserved address yet.

## DHCP reservations

No client reservations yet. I will add a row here when a device needs a stable address.

| Hostname | VLAN | Address | Purpose | Status |
| --- | --- | --- | --- | --- |
| — | — | — | — | — |

## DNS and NTP

- OPNsense will recurse or forward for the lab. Clients use their own gateway (`.1`) as the resolver.
- Planned forwarders: Quad9 `9.9.9.9` and Cloudflare `1.1.1.1`. I can change the forwarders at install time. They are public resolvers, not addresses of mine.
- The internal zone is `lab.home.arpa`. Planned records are the three names in the static table: `opnsense`, `pve`, and `sw1`.
- Clients will use the gateway for NTP. OPNsense will sync upstream from the NTP pool.

## Placeholders

These values depend on hardware I do not have yet, or on the home router, which I am not copying into a public file.

| Item | Value |
| --- | --- |
| Home LAN subnet | `<confirm on the ISP router before the early-February installation>` |
| Home LAN gateway | `<confirm on the ISP router>` |
| OPNsense WAN address | `<DHCP from the home router>` |
| OPNsense WAN gateway | `<home router LAN address>` |
| I350 port 1 Linux name (WAN) | `<after Proxmox install>` |
| I350 port 2 Linux name (trunk) | `<after Proxmox install>` |
| I350 ports 3 and 4 Linux names | `<after Proxmox install>` |
| Onboard NIC Linux name | `<after Proxmox install>` |
| Switch firmware version | `<after purchase>` |
| Proxmox VE version | current stable release at install time |
| OPNsense version | current stable release at install time |
| Host serial / service tag | not stored in this repo |
| MAC addresses | not stored in this repo |

## Overlap check

Before the early-February installation I will read the home router's LAN subnet. The lab uses `10.10.10.0/24`, `10.10.20.0/24`, `10.10.30.0/24`, `10.10.40.0/24`, and `10.10.50.0/24`. If the home LAN overlaps any of those, I will pick a new lab prefix and update this page and the network design before I install.

A temporary address used only during the Proxmox install is described in the network design. I will not record that number here.
