# Build log

Newest entry on top. I use two status words: **planned** (not started) and **in progress** (started, still open). A step stays open until I have done it on real hardware.

Copy the template at the bottom for the next entry.

## 2026-12-21 — Finalized the version 1 hardware list

**Status:** in progress

The version 1 build is now a 10-inch rack. The parts list is in [hardware.md](hardware.md). Nothing has been ordered.

- Split the single host into two machines. OPNsense runs on an M720q with an I350-T4. Proxmox runs on an OptiPlex 7070 Micro.
- Replaced the TL-SG108E with a Netgear GS308EP. Added a UniFi U6+ on PoE. The UniFi controller is an LXC on Proxmox.
- The firewall takes the ISP handoff directly. A Starlink in bypass mode is one supported handoff. Remote access is Tailscale or Cloudflare Tunnel.
- Kept the VLANs and the original infrastructure addresses: OPNsense `10.10.10.1`, Proxmox `10.10.10.2`, switch `10.10.10.3`. Added `10.10.10.4` for the access point and `10.10.10.5` for the controller.
- What is still open: ordering, installation, and the firmware checks in the network design.

## 2026-12-16 — Adjusted the v1 target to mid-February 2027

**Status:** in progress

Adjusted the v1 target to mid-February 2027.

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
