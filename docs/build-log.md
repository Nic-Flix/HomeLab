# Build log

Newest entry on top. I use two status words: **planned** (not started) and **in progress** (started, still open). A step stays open until I have done it on real hardware.

Copy the template at the bottom for the next entry.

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
