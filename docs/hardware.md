# Hardware

**Status:** planned. **As of 2026-12-21.** The version 1 list is decided. I have not ordered any of this.

The topology these parts support is in the [README](../README.md). How they are cabled and addressed is in [network-design.md](network-design.md) and [ip-plan.md](ip-plan.md).

Version 1 is an 8U 10-inch rack. A dedicated OPNsense firewall takes the ISP handoff. A separate Proxmox host runs the VMs. A managed PoE+ switch and a Wi-Fi 6 access point carry the VLANs.

## How to read the prices

Every dollar figure on this page is an **estimate** for budgeting: a December 2026 US asking price, before tax and shipping. When I buy a part, I will replace that row with what I paid and leave out order numbers, seller account names, serial numbers, and service tags.

## Bill of materials

| Item | Planned spec | Qty | Estimate (USD) | Status |
| --- | --- | --- | --- | --- |
| OPNsense host | Lenovo ThinkCentre M720q Tiny, Core i5-8400T, 8 GB DDR4, 256 GB SSD | 1 | 213 | Planned |
| PCIe riser | Lenovo `01AJ940`, PCIe x16, for this M720q | 1 | 23 | Planned |
| Quad-port NIC | Genuine Dell OEM `K9CR1`, Intel I350-T4, quad-port 1GbE | 1 | 75 | Planned |
| Proxmox host | Dell OptiPlex 7070 Micro Renewed, Core i5-9500T, 32 GB DDR4, 1 TB NVMe | 1 | 400 | Planned |
| Switch | Netgear GS308EP, 8-port Gigabit Easy Smart Managed, 62 W PoE+, 802.1Q, fanless, 6.2 in wide | 1 | 72 | Planned |
| Access point | Ubiquiti UniFi U6+, dual-band Wi-Fi 6, 802.3af, 9 W max | 1 | 142 | Planned |
| Rack | GeeekPi DeskPi RackMate T1, 8U, 10-inch | 1 | 120 | Planned |
| Patch panel | GeeekPi 12-port, 0.5U, loaded Cat6 | 1 | 16 | Planned |
| Surge protector | UL-listed Belkin 8-outlet, mounted outside the rack | 1 | 21 | Planned |

The firewall line is the M720q, the `01AJ940`, and the `K9CR1`. That group is about **$311**.

Core subtotal: about **$1,082**, before tax and shipping.

About **$40–55** more, as one band, for the rest of the rack:

- 1–2 extra 10-inch shelves, about $16–23 each
- A 10-pack of 0.5 ft Cat6 patch cables, about $8
- A few right-angle Cat6 cables
- Velcro ties

The shelf and cable prices sit inside that $40–55. They are not added again on top of it.

Two USB sticks for the OPNsense and Proxmox installers are not in the total.

The Cisco switch below is not part of this total.

### Later, for CCNA practice

| Item | Planned spec | Qty | Estimate (USD) | Status |
| --- | --- | --- | --- | --- |
| Lab switch | Used Cisco Catalyst 2960 or 2960-X | 1 | 40–130 | Planned, after version 1 |

I will buy a 2960-X if the price is close to a plain 2960. Either one is enough to start IOS practice. Version 1 does not need it, because inter-VLAN routing is on OPNsense and the 2960 family is Layer 2. It is not part of this 10-inch rack bill. When I add it, it gets a port on the GS308EP, and I will update the port plan.

## Why these parts

**Two machines.** The M720q is the firewall and nothing else. The OptiPlex is the Proxmox host. Routing stays up if I reboot Proxmox. The VMs stay off the box that holds the WAN. 8 GB and a 256 GB SSD are enough for OPNsense. 32 GB and 1 TB NVMe are the memory and disk for the VMs, including the UniFi controller.

The tradeoff is that the network depends on the M720q. If the firewall is off, the VLANs are down. That is what replacing the home router means. I accept it for version 1.

**M720q, `01AJ940`, and I350-T4.** I want four Intel gigabit ports on a card OPNsense already supports. On FreeBSD that driver is `igb`. One port is the WAN, facing the ISP handoff. One port is the 802.1Q trunk to the switch. Two ports stay spare. The Tiny's onboard port stays unplugged as a recovery port.

The `01AJ940` is the Lenovo riser that fits this M720q and brings a card out to the rear. The I350-T4 ships with a standard bracket. I will unscrew that bracket and mount the card to the M720q's rear 4-port baffle.

I want a genuine Dell OEM `K9CR1`, an Intel I350-T4 pulled from Dell equipment, because FreeBSD and OPNsense already have a stable `igb` driver for that card. I am leaving white-label firewall appliances and consumer USB NICs off this build.

**OptiPlex 7070 Micro.** One quiet host for Proxmox, a handful of test VMs, and a UniFi Network controller LXC. The onboard NIC is an Intel I219-LM. That chip uses `e1000e`, and on Proxmox it has a known hang when hardware offloads stay on. At install I will turn them off and make that survive a reboot:

```sh
ethtool -K <nic> tso off gso off gro off
```

The planned persistent place is a `post-up` on the physical interface in `/etc/network/interfaces`, using `/usr/sbin/ethtool`, so a reboot does not turn the offloads back on. I will install the `ethtool` package if the host does not already have it. I will record the real interface name in the IP plan after install.

**GS308EP.** I want a fanless eight-port switch with 802.1Q, PoE+, and a local web UI, narrow enough for this rack. The GS308EP is 6.2 inches wide and has a 62 W PoE+ budget. One port is the trunk from OPNsense. One port is the trunk to Proxmox. One PoE port feeds the U6+. The other ports are access ports. It is an Easy Smart switch, so during configuration I will confirm the VLAN screens on the real firmware.

I had a TP-Link TL-SG108E written down on the earlier list. I replaced that switch, and the access point is a Ubiquiti U6+. I want the firmware stability and the supply-chain record of Netgear for the switch and Ubiquiti for the access point.

**U6+.** Dual-band Wi-Fi 6, 802.3af, 9 W maximum, powered by the GS308EP. SSIDs map to VLANs: trusted on 20, IoT on 30, guest on 50. The UniFi Network controller is an LXC on the Proxmox host, on VLAN 10. I am not using a cloud UniFi account. The AP's management address is on VLAN 10, next to the controller, so adoption stays on that subnet.

**RackMate T1.** I kept the 8U rack. A 4U rack would stack the two mini PCs with no room to breathe. The extra height is airflow between them, a place for the power bricks, and about 2–3U left for a later second Proxmox node or a NAS. The GS308EP is a desktop switch, so it sits on a shelf. The patch panel is 0.5U. The mini PCs are about 7.0–7.2 inches deep, so the rear ports need right-angle Cat6 cables to clear the rack.

**Belkin surge protector.** I chose a UL-listed 8-outlet surge protector and I will mount it outside the rack, behind it. I am leaving unlisted 10-inch rack PDUs out of this build. Mounting the strip outside frees 1U and leaves outlets for the ISP handoff equipment.

**ISP handoff.** The firewall WAN port takes the ISP Ethernet handoff directly. A Starlink in bypass mode is one such handoff. That path does not use a cable modem. When the handoff is Starlink, OPNsense gets a static route to `192.168.100.1` so the dish telemetry page still opens. Residential CGNAT is expected. Remote access is Tailscale, and Cloudflare Tunnel is the alternative. Version 1 has no inbound port forward.

**Catalyst 2960 or 2960-X, later.** CCNA practice needs real IOS. I will add one after version 1. It is not on the critical path for the version 1 target.

## Checks before I pay

- The firewall listing is an M720q Tiny, and the riser is the `01AJ940` for that chassis.
- The NIC is a Dell OEM `K9CR1` (Intel I350-T4). The standard bracket comes off for the rear 4-port baffle.
- The Proxmox listing is an OptiPlex 7070 Micro with 32 GB and a 1 TB NVMe, and the CPU supports virtualization.
- The switch is the managed PoE+ GS308EP with 802.1Q, and it is the 6.2-inch model.
- The access point is a U6+ (802.3af, 9 W max), inside the switch's 62 W PoE budget.
- The surge protector is UL-listed.
- The rack is the 8U 10-inch RackMate T1.

## Out of scope for version 1

- A second NAT behind a separate home router. This firewall is the edge.
- 10 GbE, a UPS, and a 19-inch rack.
- The Catalyst switch, until after version 1.
- A second Proxmox node or a NAS. The rack has the room. They are not on this bill.
- A cloud UniFi account. The controller is a local LXC.
- A SIEM appliance. Phase 2 is a VM on the Proxmox host, and I have not chosen between Wazuh and Splunk.
