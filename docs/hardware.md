# Hardware

**Status:** planned. The hardware list is decided. I have not ordered any of this.

The topology these parts support is in the [README](../README.md). How they are mounted and cabled is in [rack-layout.md](rack-layout.md). Addressing is in [network-design.md](network-design.md) and [ip-plan.md](ip-plan.md).

The rack is an 8U 10-inch DeskPi RackMate T1 Plus. A dedicated OPNsense firewall takes the ISP handoff. A separate Proxmox host runs the VMs. A managed PoE+ switch and a Wi-Fi 6 access point carry the VLANs. Two USB hard drives hold the backups. A Raspberry Pi 5 shows a dashboard on a 2U display after version 1.

## How to read the prices

Every dollar figure on this page is an **estimate, recheck before ordering**. Prices are before tax and shipping. When I buy a part, I will replace that row with what I paid and leave out order numbers, seller account names, serial numbers, and service tags.

The full build is about **$1,700–1,760**, before cables, small parts, tax, and shipping. That is about $1,102 for core hardware plus the faceplates, display, Raspberry Pi, SBC shelf, and backup drives.

## Core hardware

| Item | Planned spec | Qty | Status |
| --- | --- | --- | --- |
| OPNsense host | Lenovo ThinkCentre M720q Tiny, Core i5-8400T, 8 GB DDR4, M.2 NVMe boot drive | 1 | Planned |
| PCIe riser | Lenovo `01AJ940` riser with rear bracket | 1 | Planned |
| Quad-port NIC | Genuine Dell OEM `K9CR1`, Intel I350-T4, quad-port 1GbE | 1 | Planned |
| Proxmox host | Dell OptiPlex 7070 Micro, Core i5-9500T, 32 GB DDR4, 1 TB NVMe | 1 | Planned |
| Switch | NETGEAR GS308EP, 8-port Gigabit Easy Smart Managed, 62 W PoE+, 802.1Q, fanless | 1 | Planned |
| Access point | Ubiquiti UniFi U6+, dual-band Wi-Fi 6, 802.3af, 9 W max | 1 | Planned |
| Rack | DeskPi RackMate T1 Plus, 8U, 10-inch, 260 mm deep, about 212 mm internal width | 1 | Planned |
| Patch panel | DeskPi DP-0034, 12-port, 0.5U, pass-through | 1 | Planned |
| Surge protector | UL-listed Belkin surge strip with widely spaced outlets | 1 | Planned |

Core subtotal: about **$1,102** (estimate, recheck before ordering).

## Rack mounts, display, and backups

### Etsy rack mounts

Screws are not included. The rack takes #10-32 screws, not the common M6 size.

| Mount | Estimate (USD) | Status |
| --- | --- | --- |
| [Lenovo M720q, 1U](https://www.etsy.com/listing/4458526330/1u-10-rack-mount-for-lenovo-thinkcentre) | 19.99 | Planned |
| [Dell OptiPlex Micro, 1U](https://www.etsy.com/listing/4458527357/1u-10-rack-mount-for-dell-optiplex-micro) | 19.99 | Planned |
| [NETGEAR GS308EP, 1U](https://www.etsy.com/listing/4384519638/10-rack-mount-for-netgear-gs308-netgear) | 18.99 | Planned |

### Display, Raspberry Pi, shelf, and backup drives

| Item | Qty | Estimate (USD) | Notes |
| --- | --- | --- | --- |
| [GeeekPi 7.84-inch touchscreen, 2U](https://www.amazon.com/dp/B0F3C5R2BZ) | 1 | About 100 | 1280 x 400. Made for the RackMate T1; confirm it fits the T1 Plus. HDMI and USB cables included |
| [Raspberry Pi 5 2 GB, CanaKit Essentials Kit](https://www.canakit.com/raspberry-pi-5-2gb.html) | 1 | 134.95 | Shows the dashboard. Includes case, cooler, power supply, 32 GB card, and micro HDMI cable |
| [DeskPi SBC shelf, 1U (DP-0033)](https://deskpi.com/products/deskpi-accessories-sbc-shell) | 1 | 15.99 | Open-front tray for the Pi and backup drive A. Some RackMate listings include one, so check first |
| [Two 2 TB USB hard drives, such as WD Elements](https://www.bhphotovideo.com/c/product/1322074-REG/wd_wdbu6y0020bbk_wesn_2tb_elements_portable_hard.html) | 2 | About 145–170 each | Drives A and B in the [backup plan](backups.md) |

## Cables and small parts

Buy Cat6 in pure copper, not CCA (copper-clad aluminum). These items are not in the totals above.

| Item | Qty | Length | For |
| --- | --- | --- | --- |
| Cat6 patch cable | 6 | 6–12 in | Patch panel to switch |
| Cat6 cable | 4 | 3 ft | Firewall, server, and Pi to patch panel, plus one spare |
| Cat6 cable | 1 | 10 ft | Starlink to firewall. Router 4 needs Starlink's own Ethernet cable instead |
| Cat6 cable | 1 | 25–50 ft | Access point, after measuring |
| Cat6 cable | 1 | 10 ft | Laptop to rescue port |
| DisplayPort to HDMI adapter | 1 | — | OptiPlex to the small display, for setup only |
| Velcro cable ties | 1 roll | — | Bundling cables |
| [DeskPi #10-32 rack screws](https://deskpi.com/products/deskpi-rackmate-accessories-10-32-5-16-screws) | 1 pack of 30 | — | Extras. The rack should come with about 24, and this build could use all of them |
| USB keyboard | 1 | — | Setup and troubleshooting |
| USB stick, 8 GB or larger | 1 | — | OPNsense and Proxmox installers |
| USB-to-Ethernet adapter | 1 | — | Only if the laptop has no Ethernet port |

Starlink is bought separately and is not on this bill. The kit is still TBD. Packet Tracer is software, so it is not on this bill either.

## Why these parts

**Two machines.** The M720q is the firewall and nothing else. The OptiPlex is the Proxmox host. Routing stays up if I reboot Proxmox. The VMs stay off the box that holds the WAN. 8 GB and an M.2 NVMe boot drive are enough for OPNsense. 32 GB and 1 TB NVMe are the memory and disk for the VMs, including UniFi OS Server.

The tradeoff is that the network depends on the M720q. If the firewall is off, the VLANs are down. That is what replacing the home router means. I accept it for version 1.

**M720q, riser, and I350-T4.** I want four Intel gigabit ports on a card OPNsense already supports. On FreeBSD that driver is `igb`. One port is the WAN, facing the ISP handoff. One port is the 802.1Q trunk to the switch. The other I350 ports stay spare. One OPNsense port, a spare I350 port or the onboard Intel NIC, stays untagged on a separate rescue subnet so a VLAN mistake cannot lock me out. The onboard NIC is available as a spare. The planned rescue port is that onboard NIC.

Lenovo lists the 2.5-inch drive bay and a PCIe card as mutually exclusive. The I350-T4 occupies that bay, so the M720q must boot from an M.2 NVMe drive. A 2.5-inch SSD is not an option on this firewall.

The riser is a Lenovo Tiny PCIe riser with the rear bracket or back plate, for example `01AJ940`. It fits this M720q and brings the card out to the rear. I want a genuine Dell OEM `K9CR1`, an Intel I350-T4 pulled from Dell equipment, because FreeBSD and OPNsense already have a stable `igb` driver for that card. I am leaving white-label firewall appliances and consumer USB NICs off this build.

**OptiPlex 7070 Micro.** One quiet host for Proxmox, a handful of test VMs, and UniFi OS Server in a VM. Ubiquiti's current self-hosting package is UniFi OS Server. It replaces the legacy UniFi Network Server, and Ubiquiti does not ship it as a standalone container, so this is a VM and not an LXC. The guideline for a small site is about 2 vCPU, 2 GB RAM, and 50 GB disk.

The onboard NIC is an Intel I219-LM. That chip uses `e1000e`, and on Proxmox it has a known hang under load when hardware offloads stay on. I will update Proxmox first. If the hang shows up, I will turn TSO off and make that survive a reboot:

```sh
ethtool -K <nic> tso off
```

The planned persistent place is a `post-up` on the physical interface in `/etc/network/interfaces`, using `/usr/sbin/ethtool`, so a reboot does not turn the offloads back on. I will install the `ethtool` package if the host does not already have it. I will record the real interface name in the IP plan after install.

**GS308EP.** I want a fanless eight-port switch with 802.1Q, PoE+, and a local web UI, narrow enough for this rack. The GS308EP has a 62 W PoE+ budget. One port is the trunk from OPNsense. One port is the trunk to Proxmox. One PoE port feeds the U6+. The other ports are access ports. It is an Easy Smart switch, so during configuration I will confirm the VLAN screens on the real firmware.

I chose the Netgear for its local web UI and small size.

At install I will update the GS308EP firmware first. Firmware 2.0.0.11 adds a management VLAN setting and, until that setting is changed, restricts the admin page to VLAN 1 ports. I will move management to VLAN 10 last, with the rescue port ready, while still connected on a VLAN 1 port, then verify. I will also watch for reports of management traffic outside the management VLAN, and I will record what this firmware actually does in the build log.

**U6+.** Dual-band Wi-Fi 6, 802.3af, 9 W maximum, powered by the GS308EP. SSIDs map to VLANs: trusted on 20, IoT on 30, guest on 50. UniFi OS Server runs in a Proxmox VM on VLAN 10. I am not using a cloud UniFi account. The AP switch port uses VLAN 10 untagged (native / PVID 10), with the Wi-Fi VLANs 20, 30, and 50 tagged, so adoption stays simple. The AP's management address is on VLAN 10, next to the controller. The AP mounts on the wall or ceiling, not in the rack.

**RackMate T1 Plus.** The 8U 10-inch RackMate T1 Plus has 260 mm of depth and about 212 mm of internal width. The shorter RackMate T1 (200 mm) was too tight for mini PCs about 180 mm deep plus cables. Etsy faceplates mount the two mini PCs and the switch. The DeskPi SBC shelf holds the Raspberry Pi and backup drive A. The patch panel is a DeskPi DP-0034, 0.5U, pass-through, so it needs no punch-down tool. The [rack layout](rack-layout.md) fills all 8U.

**Belkin surge protector.** I chose a UL-listed Belkin surge strip with widely spaced outlets. It rests on the base of the rack in slot 8. I am leaving unlisted 10-inch rack PDUs out of this build.

**Backup drives.** Version 1 backups use two 2 TB USB hard drives. There is no RAID and no NAS. Drive A stays plugged into the OptiPlex for nightly Proxmox `vzdump` backups. Drive B is the monthly offline copy. Details are in [backups.md](backups.md).

**Display and Raspberry Pi.** After version 1, the Raspberry Pi 5 shows the Homepage dashboard full screen. Homepage itself runs in a Proxmox VM. See [dashboard.md](dashboard.md).

**ISP handoff.** The firewall WAN port takes the ISP Ethernet handoff directly. Starlink is one such handoff. The kit is still TBD, and that path does not use a cable modem.

- Router Gen 3 and Router Mini support Bypass Mode. The OPNsense WAN port connects straight to that Starlink router.
- Router 4 has no bypass mode. I remove Router 4 and connect the OPNsense WAN port to the Starlink power supply with a Starlink Ethernet cable (StarJ45 to RJ45), sold separately.

When the handoff is Starlink, OPNsense gets a static route to `192.168.100.1` so the dish telemetry page still opens. Residential CGNAT is expected. Remote access is Tailscale. Version 1 has no inbound port forward.

**Cisco CLI practice.** Packet Tracer is the planned tool. The suggestions below are ideas only.

## Checks before I pay

- The firewall listing is an M720q Tiny with an M.2 NVMe boot drive, and the riser is a Lenovo `01AJ940` Tiny PCIe riser with the rear bracket for that chassis. Ask the Lenovo mount seller whether the mount clears the I350-T4 card. The listing does not say.
- The NIC is a Dell OEM `K9CR1` (Intel I350-T4). The riser's rear bracket is the one that fits that card.
- The Proxmox listing is an OptiPlex 7070 Micro with 32 GB and a 1 TB NVMe, and the CPU supports virtualization.
- Both used PCs include their power bricks.
- The switch is the managed PoE+ GS308EP with 802.1Q. Check the switch mount's delivery time, which may be longer than the other mounts'.
- The access point is a U6+ (802.3af, 9 W max), inside the switch's 62 W PoE budget.
- The surge protector is a UL-listed Belkin with widely spaced outlets, and it fits on the rack base.
- The rack is the 8U 10-inch RackMate T1 Plus, 260 mm deep. Confirm the Etsy mounts, the 2U display, and the SBC shelf fit the T1 Plus rails, and that it uses the same #10-32 screws.
- The rack's screws are 5/16 in long. Ask the Etsy sellers whether their mounts need longer #10-32 screws.
- The patch panel is the DeskPi DP-0034 pass-through panel.
- Check the intended Starlink dish location with the Starlink app's obstruction checker.
- Confirm the Starlink kit. Router 4 has no bypass mode and needs [Starlink's own Ethernet cable](https://starlink.com/support/article/a0fe8d51-32f7-d2b9-d74a-801e31ad9f6a) in place of the 10 ft Cat6.
- Recheck every price on this page before ordering.

## Out of scope for version 1

- A second NAT behind a separate home router. This firewall is the edge.
- 10 GbE and a 19-inch rack.
- A Cisco switch. The GS308EP is the decided switch.
- RAID, a NAS, or a second Proxmox node.
- A cloud UniFi account. UniFi OS Server is a local VM.
- The dashboard, which comes after version 1.
- A SIEM appliance. After the CCNA the first SIEM is Wazuh as a VM on the Proxmox host. Splunk comes later, if wanted.
- IPv6, until the IPv4 policy has been tested and the IPv6 firewall rules are written. Starlink prefix delegation is a `/56`.

## Ideas, not plans

These are suggested and not decided. None of them is on the buy list.

- A used Cisco Catalyst 2960-CX for real Cisco practice. It is too wide for the rack and would sit beside it.
- Cisco Modeling Labs Free in Proxmox, which runs five nodes at once.
- Ansible to back up or configure the lab. It is on the CCNA 200-301 v2.0 exam.
