# Build log

Newest entry on top. I use two status words: **planned** (not started) and **in progress** (started, still open). A step stays open until I have done it on real hardware.

Copy the template at the bottom for the next entry.

## 2027-01-01 — Revised the hardware, backups, and roadmap

**Status:** in progress

Revised the design to match the current plan. Nothing has been ordered, and nothing is installed.

- Kept the DeskPi RackMate T1 Plus 8U for its 260 mm depth. Replaced the two earlier shelves with Etsy faceplates for the switch and both mini PCs and one DeskPi DP-0033 SBC shelf. Changed the patch panel to the DeskPi DP-0034 pass-through panel. Recorded the [rack layout](rack-layout.md) and the cable list.
- Backups now use two 2 TB USB hard drives: drive A nightly, drive B monthly and offline. Retention is 7 daily and 4 weekly backups. See [backups.md](backups.md).
- Added a Homepage dashboard after version 1, shown on a 2U display by a Raspberry Pi 5. Assigned `10.10.10.6` to the dashboard and `10.10.10.7` to the Raspberry Pi.
- Set the roadmap order: version 1, dashboard, CCNA 200-301 v2.0, Wazuh, and finally a Minecraft server on VLAN 60 (GAMES), shared through playit.gg with Crafty Controller private over Tailscale.
- Listed the Cisco Catalyst 2960-CX, Cisco Modeling Labs Free, and Ansible as ideas only.
- What is still open: the checks in [hardware.md](hardware.md), ordering, installation, and the firmware checks in the network design.

## 2026-12-31 — Revised the version 1 hardware and setup

**Status:** in progress

This entry is historical and is superseded by the newer entry above.

The version 1 list is revised. The parts list is in [hardware.md](hardware.md). Nothing has been ordered. Prices on that page were checked on 2026-12-31 and need a recheck before ordering.

- Moved the rack from the RackMate T1 to the RackMate T1 Plus. The T1's 200 mm depth was too tight for mini PCs about 178–183 mm deep plus cables. The T1 Plus has 260 mm usable depth and 212 mm internal width. Two T1 Plus 1U shelves are on the bill.
- Planned scheduled Proxmox `vzdump` backups to external storage, plus OPNsense configuration exports. The backup hardware was replaced in the next entry.
- Kept the NETGEAR GS308EP. A Cisco 2960CX and a UniFi Lite 8 PoE were evaluated. Cisco CLI practice comes from Cisco Modeling Labs Free and Packet Tracer.
- The M720q boots from M.2 NVMe, because the PCIe card occupies the 2.5-inch bay. The onboard Intel NIC stays available as a spare. One OPNsense port stays untagged on a rescue subnet.
- UniFi OS Server runs in a Proxmox VM, not an LXC. The AP switch port uses VLAN 10 untagged, with Wi-Fi VLANs 20, 30, and 50 tagged.
- OPNsense DHCP is Dnsmasq. ISC DHCP is end-of-life. Kea is the alternative.
- Switch firmware is updated first. Firmware 2.0.0.11 restricts the admin page to VLAN 1 ports until management moves to VLAN 10. Proxmox is updated first; I219-LM offloads come off only if that NIC hangs under load.
- Starlink remains one WAN handoff. Router Gen 3 and Router Mini can use Bypass Mode. Router 4 has no bypass mode, so the WAN cable goes to the Starlink power supply. The dish route to `192.168.100.1` and Tailscale for CGNAT remote access stay in the design.
- After version 1: Ansible, IPv6 with Starlink `/56` prefix delegation after the IPv6 firewall rules are written, Wazuh first, then Splunk, plus attack simulation and detection notes.
- What is still open: ordering, installation, and the firmware checks in the network design.

## 2026-12-21 — Finalized the version 1 hardware list

**Status:** in progress

The version 1 build is now a 10-inch rack. The parts list is in [hardware.md](hardware.md). Nothing has been ordered.

- Split the single host into two machines. OPNsense runs on an M720q with an I350-T4. Proxmox runs on an OptiPlex 7070 Micro.
- Replaced the TL-SG108E with a Netgear GS308EP. Added a UniFi U6+ on PoE. The UniFi controller is an LXC on Proxmox.
- The firewall takes the ISP handoff directly. A Starlink in bypass mode is one supported handoff. Remote access is Tailscale or Cloudflare Tunnel.
- Kept the VLANs and the original infrastructure addresses: OPNsense `10.10.10.1`, Proxmox `10.10.10.2`, switch `10.10.10.3`. Added `10.10.10.4` for the access point and `10.10.10.5` for the controller.
- What is still open: ordering, installation, and the firmware checks in the network design.

## 2026-12-16 — Adjusted the version 1 target

**Status:** in progress

Adjusted the version 1 target. Bring-up waits until the hardware arrives.

## 2026-12-16 — Design drafted, repository created

**Status:** in progress

I drafted the version 1 design and put it in this repository. Hardware was not ordered. The roadmap is in the README.

- Wrote the network design, the IP plan, the hardware list, and the topology in the README.
- Chose the addressing: gateways at `.1`, Proxmox at `10.10.10.2`, switch at `10.10.10.3`, DHCP on VLANs 20, 30, 40, and 50 only.
- Chose default deny between VLANs, with TRUSTED allowed to the MGMT admin ports, and internet access for TRUSTED, IOT, LAB, and GUEST.
- Left device-specific values as placeholders. Serial numbers, MAC addresses, and the home WAN address are not in the repo.
- No hardware has been ordered. Proxmox is not installed. OPNsense is not installed. The switch is not configured. No firewall rule is in place.

## Template

```markdown
## YYYY-MM-DD — Title

**Status:** planned

- What I changed:
- What I checked:
- What is still open:
```
