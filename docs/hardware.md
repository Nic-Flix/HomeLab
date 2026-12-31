# Hardware

**Status:** planned. **As of 2026-12-31.** The version 1 list is decided. I have not ordered any of this.

The topology these parts support is in the [README](../README.md). How they are cabled and addressed is in [network-design.md](network-design.md) and [ip-plan.md](ip-plan.md).

Version 1 is an 8U 10-inch rack. A dedicated OPNsense firewall takes the ISP handoff. A separate Proxmox host runs the VMs. A managed PoE+ switch and a Wi-Fi 6 access point carry the VLANs. A UPS covers the firewall, the Proxmox host, and the switch. Backups land on an external SSD.

## How to read the prices

Every dollar figure on this page is an **estimate** for budgeting: a US asking price checked on 2026-12-31, before tax and shipping. Recheck the prices before ordering. When I buy a part, I will replace that row with what I paid and leave out order numbers, seller account names, serial numbers, and service tags.

## Bill of materials

| Item | Planned spec | Qty | Estimate (USD) | Status |
| --- | --- | --- | --- | --- |
| OPNsense host | Lenovo ThinkCentre M720q Tiny, Core i5-8400T, 8 GB DDR4, M.2 NVMe boot drive | 1 | 213.04 | Planned |
| PCIe riser | Lenovo Tiny PCIe riser with rear bracket / back plate, for example `01AJ940` | 1 | 16–23 | Planned |
| Quad-port NIC | Genuine Dell OEM `K9CR1`, Intel I350-T4, quad-port 1GbE | 1 | 75 | Planned |
| Proxmox host | Dell OptiPlex 7070 Micro, Core i5-9500T, 32 GB DDR4, 1 TB NVMe | 1 | 399.99 | Planned |
| Switch | NETGEAR GS308EP, 8-port Gigabit Easy Smart Managed, 62 W PoE+, 802.1Q, fanless | 1 | 71.99 | Planned |
| Access point | Ubiquiti UniFi U6+, dual-band Wi-Fi 6, 802.3af, 9 W max | 1 | 142.00 | Planned |
| Rack | GeeekPi DeskPi RackMate T1 Plus, 8U, 10-inch, 260 mm usable depth, 212 mm internal width | 1 | 139.99 | Planned |
| Patch panel | 12-port, 0.5U, loaded Cat6 | 1 | 15.99 | Planned |
| Surge protector | UL-listed Belkin 8-outlet, mounted outside the rack | 1 | 20.95 | Planned |

The firewall line is the M720q, the riser, and the `K9CR1`. With the riser at the top of that range, that group is about **$311**.

Core subtotal: **$1,095.37**, before tax and shipping.

| Item | Planned spec | Qty | Estimate (USD) | Status |
| --- | --- | --- | --- | --- |
| Rack shelves | GeeekPi RackMate T1 Plus 1U shelf | 2 | 21.83 each | Planned |
| UPS | APC Back-UPS BE600M1, 600 VA / 330 W | 1 | 83.99 | Planned |
| Backup disk | SanDisk 1 TB portable SSD | 1 | 159.99 | Planned |

With the two shelves, the UPS, and the backup SSD, the version 1 total is **$1,383.01**, before tax and shipping.

A 10-pack of 0.5 ft Cat6 patch cables, a few right-angle Cat6 cables, and Velcro ties are still extra. They are not in either total.

Two USB sticks for the OPNsense and Proxmox installers are not in the total.

Starlink is not on this bill. The kit is still TBD. Cisco Modeling Labs Free and Packet Tracer are software, so they are not on this bill either.

### Later, for CCNA practice

I evaluated a Cisco Catalyst 2960CX and a UniFi Lite 8 PoE, and I kept the GS308EP. Cisco CLI practice after version 1 comes from Cisco Modeling Labs Free (5 network nodes) and Packet Tracer. A used Catalyst is off this bill.

## Why these parts

**Two machines.** The M720q is the firewall and nothing else. The OptiPlex is the Proxmox host. Routing stays up if I reboot Proxmox. The VMs stay off the box that holds the WAN. 8 GB and an M.2 NVMe boot drive are enough for OPNsense. 32 GB and 1 TB NVMe are the memory and disk for the VMs, including UniFi OS Server.

The tradeoff is that the network depends on the M720q. If the firewall is off, the VLANs are down. That is what replacing the home router means. I accept it for version 1.

**M720q, riser, and I350-T4.** I want four Intel gigabit ports on a card OPNsense already supports. On FreeBSD that driver is `igb`. One port is the WAN, facing the ISP handoff. One port is the 802.1Q trunk to the switch. The other I350 ports stay spare. One OPNsense port, a spare I350 port or the onboard Intel NIC, stays untagged on a separate rescue subnet so a VLAN mistake cannot lock me out. The onboard NIC is available as a spare. The planned rescue port is that onboard NIC.

Lenovo lists the 2.5-inch drive bay and a PCIe card as mutually exclusive. The I350-T4 occupies that bay, so the M720q must boot from an M.2 NVMe drive. A 2.5-inch SSD is not an option on this firewall.

The riser is a Lenovo Tiny PCIe riser with the rear bracket or back plate, for example `01AJ940`. It fits this M720q and brings the card out to the rear. I want a genuine Dell OEM `K9CR1`, an Intel I350-T4 pulled from Dell equipment, because FreeBSD and OPNsense already have a stable `igb` driver for that card. I am leaving white-label firewall appliances and consumer USB NICs off this build.

**OptiPlex 7070 Micro.** One quiet host for Proxmox, a handful of test VMs, and UniFi OS Server in a VM. Ubiquiti's current self-hosting package is UniFi OS Server. It replaces the legacy UniFi Network Server, and Ubiquiti does not ship it as a standalone container, so this is a VM and not an LXC. The guideline for a small site is about 2 vCPU, 2 GB RAM, and 50 GB disk.

The onboard NIC is an Intel I219-LM. That chip uses `e1000e`, and on Proxmox it has a known hang under load when hardware offloads stay on. I will update Proxmox first. If the hang shows up, I will turn the offloads off and make that survive a reboot:

```sh
ethtool -K <nic> tso off gso off gro off
```

The planned persistent place is a `post-up` on the physical interface in `/etc/network/interfaces`, using `/usr/sbin/ethtool`, so a reboot does not turn the offloads back on. I will install the `ethtool` package if the host does not already have it. I will record the real interface name in the IP plan after install.

**GS308EP.** I want a fanless eight-port switch with 802.1Q, PoE+, and a local web UI, narrow enough for this rack. The GS308EP has a 62 W PoE+ budget. One port is the trunk from OPNsense. One port is the trunk to Proxmox. One PoE port feeds the U6+. The other ports are access ports. It is an Easy Smart switch, so during configuration I will confirm the VLAN screens on the real firmware.

I evaluated a Cisco 2960CX and a UniFi Lite 8 PoE. I kept the Netgear. I had a TP-Link TL-SG108E written down on an earlier list, and that switch is already replaced.

At install I will update the GS308EP firmware first. Firmware 2.0.0.11 adds a management VLAN setting and, until that setting is changed, restricts the admin page to VLAN 1 ports. I will move management to VLAN 10 while still connected on a VLAN 1 port, then verify. I will also watch for reports of management traffic outside the management VLAN, and I will record what this firmware actually does in the build log.

**U6+.** Dual-band Wi-Fi 6, 802.3af, 9 W maximum, powered by the GS308EP. SSIDs map to VLANs: trusted on 20, IoT on 30, guest on 50. UniFi OS Server runs in a Proxmox VM on VLAN 10. I am not using a cloud UniFi account. The AP switch port uses VLAN 10 untagged (native / PVID 10), with the Wi-Fi VLANs 20, 30, and 50 tagged, so adoption stays simple. The AP's management address is on VLAN 10, next to the controller.

**RackMate T1 Plus.** I kept an 8U 10-inch rack and moved from the RackMate T1 to the T1 Plus. The T1's 200 mm depth was too tight for mini PCs about 178–183 mm deep plus cables. The T1 Plus has 260 mm usable depth and 212 mm internal width. A 4U rack would stack the two mini PCs with no room to breathe. The extra height is airflow between them, a place for the power bricks, and about 2–3U left for a later second Proxmox node or a NAS. The GS308EP is a desktop switch, so it sits on a T1 Plus 1U shelf. The patch panel is 0.5U. Two shelves are on the bill.

**Belkin surge protector.** I chose a UL-listed 8-outlet surge protector and I will mount it outside the rack, behind it. I am leaving unlisted 10-inch rack PDUs out of this build. Mounting the strip outside frees 1U and leaves outlets for the ISP handoff equipment.

**UPS.** The APC Back-UPS BE600M1 is 600 VA / 330 W. It protects the firewall, the Proxmox host, and the switch. Those three stay up together through a short outage. The access point is powered by the switch, so it follows the switch.

**Backup SSD.** Version 1 backups are a scheduled Proxmox `vzdump` to the SanDisk 1 TB portable SSD, plus regular OPNsense configuration exports from System > Configuration > Backups. The raw OPNsense XML stays off this public repo.

**ISP handoff.** The firewall WAN port takes the ISP Ethernet handoff directly. Starlink is one such handoff. The kit is still TBD, and that path does not use a cable modem.

- Router Gen 3 and Router Mini support Bypass Mode. The OPNsense WAN port connects straight to that Starlink router.
- Router 4 has no bypass mode. I remove Router 4 and connect the OPNsense WAN port to the Starlink power supply with a Starlink Ethernet cable (StarJ45 to RJ45), sold separately.

When the handoff is Starlink, OPNsense gets a static route to `192.168.100.1` so the dish telemetry page still opens. Residential CGNAT is expected. Remote access is Tailscale, and Cloudflare Tunnel is the alternative. Version 1 has no inbound port forward.

**Cisco CLI practice, later.** CCNA practice still needs IOS commands. After version 1 I will use Cisco Modeling Labs Free, which allows 5 network nodes, and Packet Tracer. Neither one needs a port on the GS308EP.

## Checks before I pay

- The firewall listing is an M720q Tiny with an M.2 NVMe boot drive, and the riser is a Lenovo Tiny PCIe riser with the rear bracket for that chassis.
- The NIC is a Dell OEM `K9CR1` (Intel I350-T4). The riser's rear bracket is the one that fits that card.
- The Proxmox listing is an OptiPlex 7070 Micro with 32 GB and a 1 TB NVMe, and the CPU supports virtualization.
- The switch is the managed PoE+ GS308EP with 802.1Q.
- The access point is a U6+ (802.3af, 9 W max), inside the switch's 62 W PoE budget.
- The surge protector is UL-listed.
- The rack is the 8U 10-inch RackMate T1 Plus, with 260 mm usable depth.
- The UPS is the BE600M1, and the backup disk is a 1 TB portable SSD.
- Recheck every price on this page before ordering.

## Out of scope for version 1

- A second NAT behind a separate home router. This firewall is the edge.
- 10 GbE and a 19-inch rack.
- A used Catalyst switch. Cisco CLI practice is Cisco Modeling Labs Free and Packet Tracer.
- A second Proxmox node or a NAS. The rack has the room. They are not on this bill.
- A cloud UniFi account. UniFi OS Server is a local VM.
- A SIEM appliance. After version 1 the first SIEM is Wazuh as a VM on the Proxmox host. Splunk comes later.
- IPv6, until the IPv4 policy has been tested and the IPv6 firewall rules are written. Starlink prefix delegation is a `/56`.
