# IP plan

**Status:** in progress (design). These are the addresses I will type in at install. Nothing is assigned on a device yet.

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
- DHCP on OPNsense is Dnsmasq or Kea. ISC DHCP no longer gets security patches.

## Static infrastructure

| Device | Interface | Address | Gateway | DNS | Hostname | Status |
| --- | --- | --- | --- | --- | --- | --- |
| OPNsense | VLAN 10 | 10.10.10.1/24 | — (this is the gateway) | local resolver | `opnsense.lab.home.arpa` | Planned |
| OPNsense | VLAN 20 | 10.10.20.1/24 | — | local resolver | same host | Planned |
| OPNsense | VLAN 30 | 10.10.30.1/24 | — | local resolver | same host | Planned |
| OPNsense | VLAN 40 | 10.10.40.1/24 | — | local resolver | same host | Planned |
| OPNsense | VLAN 50 | 10.10.50.1/24 | — | local resolver | same host | Planned |
| OPNsense | VLAN 60 | 10.10.60.1/24 | — | local resolver | same host | Final phase |
| OPNsense | WAN | `<from the ISP>` | `<ISP gateway>` | — | — | Planned |
| OPNsense | trunk parent | none | — | — | — | Planned |
| OPNsense | rescue | 10.10.99.1/24 | — | local resolver | same host | Planned |
| Proxmox VE | `vmbr0.10` | 10.10.10.2/24 | 10.10.10.1 | 10.10.10.1 | `pve.lab.home.arpa` | Planned |
| GS308EP | management | 10.10.10.3/24 | 10.10.10.1 | 10.10.10.1 | `sw1.lab.home.arpa` | Planned |
| U6+ | VLAN 10 | 10.10.10.4/24 | 10.10.10.1 | 10.10.10.1 | `ap1.lab.home.arpa` | Planned |
| UniFi OS Server VM | VLAN 10 | 10.10.10.5/24 | 10.10.10.1 | 10.10.10.1 | `unifi.lab.home.arpa` | Planned |
| Homepage dashboard VM | VLAN 10 | 10.10.10.6/24 | 10.10.10.1 | 10.10.10.1 | `<to be set>` | After version 1 |
| Raspberry Pi 5 | VLAN 10 | 10.10.10.7/24 | 10.10.10.1 | 10.10.10.1 | `<to be set>` | After version 1 |

`10.10.10.8` through `10.10.10.20` are reserved for later infrastructure and are unassigned.

The Minecraft VM on VLAN 60 does not have an address yet.

The rescue subnet is `10.10.99.0/24`. It is untagged on one OPNsense port, a spare I350 port or the onboard NIC. It is not a switch VLAN. A laptop on that cable uses a static address in `10.10.99.0/24`. There is no DHCP pool on rescue. The OPNsense UI is reachable at `10.10.99.1` from that laptop only.

`192.168.100.1` is not a lab address. When the handoff is Starlink, it is the dish, reached by a static route on OPNsense. The route is omitted for any other handoff.

## Per-VLAN ranges

| VLAN | Network | Broadcast | Gateway | Infrastructure | Later reservations | DHCP pool | Spare |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 10 MGMT | 10.10.10.0 | 10.10.10.255 | 10.10.10.1 | .2 Proxmox, .3 switch, .4 access point, .5 UniFi OS Server, .6 dashboard, .7 Raspberry Pi, .8–.20 reserved | none (no DHCP) | none | .200–.254 |
| 20 TRUSTED | 10.10.20.0 | 10.10.20.255 | 10.10.20.1 | .2–.20 reserved | .21–.99 | .100–.199 | .200–.254 |
| 30 IOT | 10.10.30.0 | 10.10.30.255 | 10.10.30.1 | .2–.20 reserved | .21–.99 | .100–.199 | .200–.254 |
| 40 LAB | 10.10.40.0 | 10.10.40.255 | 10.10.40.1 | .2–.20 reserved | .21–.99 | .100–.199 | .200–.254 |
| 50 GUEST | 10.10.50.0 | 10.10.50.255 | 10.10.50.1 | .2–.20 reserved | .21–.99 | .100–.199 | .200–.254 |
| 60 GAMES (final phase) | 10.10.60.0 | 10.10.60.255 | 10.10.60.1 | to be set | to be set | to be set | to be set |
| rescue | 10.10.99.0 | 10.10.99.255 | 10.10.99.1 | .1 OPNsense | none (no DHCP) | none | .2–.254, laptop uses a static |

Planned lease times: 12 hours on VLANs 20, 30, and 40; 2 hours on VLAN 50.

My laptop uses DHCP on VLAN 20 when it is on switch port 5 or on the trusted SSID. It has no reserved address yet. On the rescue cable it uses a static address.

## DHCP reservations

No client reservations yet. I will add a row here when a device needs a stable address.

| Hostname | VLAN | Address | Purpose | Status |
| --- | --- | --- | --- | --- |
| — | — | — | — | — |

## DNS and NTP

- OPNsense will recurse or forward for the lab. Clients use their own gateway (`.1`) as the resolver.
- Planned forwarders: Quad9 `9.9.9.9` and Cloudflare `1.1.1.1`. I can change the forwarders at install time. They are public resolvers, not addresses of mine.
- The internal zone is `lab.home.arpa`. Planned records are the names in the static table: `opnsense`, `pve`, `sw1`, `ap1`, and `unifi`. After version 1, add records for the dashboard and the Raspberry Pi.
- Clients will use the gateway for NTP. OPNsense will sync upstream from the NTP pool.

## Placeholders

These values depend on hardware I do not have yet, or on the ISP handoff, which I am not copying into a public file.

| Item | Value |
| --- | --- |
| ISP handoff | `<Ethernet from the ISP. Starlink is one case. Confirm the router model and cabling at install>` |
| OPNsense WAN address | `<from the ISP>` |
| OPNsense WAN gateway | `<from the ISP>` |
| Starlink dish | `192.168.100.1` when the handoff is Starlink. Otherwise the route is not installed |
| I350 WAN interface | `<after OPNsense install>` |
| I350 trunk interface | `<after OPNsense install>` |
| I350 spare interfaces | `<after OPNsense install>` |
| M720q onboard NIC | `<after OPNsense install>` |
| Rescue interface | `<onboard NIC, or a spare I350 port>` |
| OptiPlex I219-LM interface | `<after Proxmox install>` |
| Switch firmware version | `<after purchase. Update first. 2.0.0.11 is the release that adds the management VLAN setting>` |
| U6+ firmware version | `<after purchase>` |
| Proxmox VE version | current stable release at install time. Update first |
| OPNsense version | current stable release at install time |
| UniFi OS Server | current stable release at install time |
| Host serial / service tag | not stored in this repo |
| MAC addresses | not stored in this repo |

## Overlap check

At install I will check the ISP handoff against the lab prefixes. The lab uses `10.10.10.0/24`, `10.10.20.0/24`, `10.10.30.0/24`, `10.10.40.0/24`, `10.10.50.0/24`, `10.10.60.0/24`, and the rescue subnet `10.10.99.0/24`. If the handoff overlaps any of those, I will pick a new lab prefix and update this page and the network design before I install.

`192.168.100.1` stays reserved for Starlink dish telemetry. I will not record the ISP WAN address or gateway here.

A temporary address used only during the Proxmox install is described in the network design. I will not record that number here.
