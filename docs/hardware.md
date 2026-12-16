# Hardware

**Status:** planned. **As of 2026-12-16.** I have not ordered any of this. The order is planned for late January, and installation is planned for early February.

The topology these parts support is in the [README](../README.md). How they are cabled and addressed is in [network-design.md](network-design.md) and [ip-plan.md](ip-plan.md).

## How to read the prices

Every dollar figure on this page is an **estimate** for budgeting: a December 2026 US used-market range, before tax and shipping. When I buy a part, I will replace that row with what I paid and leave out order numbers, seller account names, serial numbers, and service tags.

RAM and SSD show a low end of $0 because a lucky listing already includes them.

## Bill of materials

| Item | Planned spec | Qty | Estimate (USD) | Status |
| --- | --- | --- | --- | --- |
| Lab host | Used ThinkCentre M720q or M920q Tiny, brought to 32 GB RAM, with an SSD of at least 500 GB | 1 | 140–280 | Planned |
| Extra RAM, only if the listing is short of 32 GB | DDR4 SODIMM matched to that chassis | 1 kit | 0–80 | Planned |
| SSD, only if the listing has no suitable drive | 500 GB–1 TB, NVMe or SATA, whichever bay the chassis has | 1 | 0–70 | Planned |
| Quad-port NIC | Used Intel I350-T4 with a low-profile bracket | 1 | 25–60 | Planned |
| PCIe riser | Riser that fits the exact Tiny and a low-profile x4 card | 1 | 10–30 | Planned |
| Switch | TP-Link TL-SG108E (the managed Easy Smart model) | 1 | 25–40 | Planned |
| Patch cables | Short Cat6 for WAN, the trunk, and a few access ports | 1 pack | 10–20 | Planned |
| USB install drives | Two small sticks, one for Proxmox and one for OPNsense | 2 | 10–20 | Planned |

Rough version 1 total:

- About **$220–450** if the Tiny already has 32 GB and an SSD.
- About **$220–600** if I also buy RAM and a drive.

Add tax and shipping on top. The Cisco switch below is not part of this total.

### Later, for CCNA practice

| Item | Planned spec | Qty | Estimate (USD) | Status |
| --- | --- | --- | --- | --- |
| Lab switch | Used Cisco Catalyst 2960 or 2960-X | 1 | 40–130 | Planned, after 2027-02-14 |

I will buy a 2960-X if the price is close to a plain 2960. Either one is enough to start IOS practice. Version 1 does not need it, because inter-VLAN routing is on OPNsense and the 2960 family is Layer 2.

## Why these parts

**ThinkCentre Tiny.** I want one quiet, low-power box that can run Proxmox, an OPNsense VM, and a handful of test VMs. 32 GB is the memory target for that. The M720q and the M920q are both used Tinys with a PCIe slot on a riser. I will take whichever listing reaches 32 GB at a sensible price. I do not need a rack server for five VLANs and one firewall.

The tradeoff is that the lab network depends on this one host. If the host is off, the VLANs are down. The house network stays up, because the ISP router is a separate device. That tradeoff is acceptable for version 1.

**Intel I350-T4.** I want four Intel gigabit ports on a card Proxmox and FreeBSD both know (`igb` if a port is ever passed through; virtio while the card stays on the host). One port is the WAN to the home router. One port is the trunk to the switch. Two ports stay spare. The Tiny's single onboard port would have to carry both jobs, and I want the WAN and the trunk on separate NICs.

**PCIe riser.** The Tiny does not take a full-height card directly. The riser has to match the exact chassis, and the I350-T4 needs a low-profile bracket. An M720q riser does not always fit an M920q, so I will match the riser to the unit I actually buy.

**TL-SG108E.** I want a fanless eight-port switch with 802.1Q, at a price that fits a first lab. One port is the trunk. The other seven are access ports for MGMT recovery, my devices, IoT, the lab, and a guest. It is an Easy Smart switch, so between 2027-02-07 and 2027-02-14 I will confirm the VLAN screens on the real firmware and its own feature set.

**Home router, already in the house.** The lab WAN plugs into it. A second NAT means a bad lab change does not take the house offline. Version 1 has no service that needs an inbound port forward, so the extra NAT is a feature at this stage.

**Catalyst 2960 or 2960-X, later.** CCNA practice needs real IOS. I will add one after version 1 and give it a port on the TL-SG108E, then update the port plan. It is not on the critical path for 14 February 2027.

## Checks before I pay

- The listing is an M720q or an M920q, and the riser is the one for that model.
- The CPU supports virtualization.
- I know how much RAM is already installed, and whether I need a 32 GB kit (two SODIMM slots).
- The I350-T4 includes a low-profile bracket and has a credible chance of fitting the Tiny chassis.
- The switch is the managed TL-SG108E with 802.1Q, not the unmanaged TL-SG108.

## Out of scope for version 1

- A separate physical router. OPNsense on this host is the lab router.
- 10 GbE, a rack, a UPS, and a wireless access point. Version 1 is wired.
- The Catalyst switch, until after the 14 February 2027 target.
- A SIEM appliance. Phase 2 is a VM, and I have not chosen between Wazuh and Splunk.
