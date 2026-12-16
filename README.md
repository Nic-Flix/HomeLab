# Nicholas's home lab

Version 1 of my home lab. I am designing a small segmented network on one used mini PC, a firewall VM, and an eight-port managed switch. I want it running by about 14 February 2027.

This repository is a public design log. Work is **planned** (not started) or **in progress** (started, still open). I have not bought the hardware, and I have not installed anything.

## Goals

- Keep lab mistakes inside the lab. The lab sits behind my existing home router on a second NAT, so the house network stays up if I break a trunk or a firewall rule.
- Practice 802.1Q, router-on-a-stick inter-VLAN routing, and a default-deny policy between VLANs.
- Prepare for the CCNA 200-301 v2.0. I plan to sit the exam around June 2027. A used Cisco Catalyst comes after version 1, for IOS practice.
- Publish notes that stay free of secrets. After 14 February 2027, a later phase adds a SIEM (Wazuh or Splunk). I have not chosen which one.

## Hardware

The bill of materials, price estimates, and the reason for each part are in [docs/hardware.md](docs/hardware.md).

| Item | Planned role | Status |
| --- | --- | --- |
| Used Lenovo ThinkCentre M720q or M920q Tiny, 32 GB RAM | Proxmox VE host | Planned |
| Intel I350-T4 on a PCIe riser | WAN port, 802.1Q trunk, two spare ports | Planned |
| TP-Link TL-SG108E | Managed switch for the trunk and access ports | Planned |
| Existing home ISP router | Upstream router. The lab is a second NAT behind it | Already in the house, outside this build |
| Used Cisco Catalyst 2960 or 2960-X | IOS practice after version 1 | Planned, later |

## Topology

One physical trunk carries every lab VLAN. Proxmox and the OPNsense VM share that trunk through a VLAN-aware bridge on the host. A second NIC faces the home router and is the lab WAN. The switch uplinks only to the lab host.

```mermaid
flowchart TB
  inet[Internet] --> isp[Home ISP router]
  isp -->|double NAT, WAN| opn[OPNsense VM]
  opn -->|one 802.1Q trunk| sw[TL-SG108E]
  sw --> v10[VLAN 10 MGMT<br/>10.10.10.0/24]
  sw --> v20[VLAN 20 TRUSTED<br/>10.10.20.0/24]
  sw --> v30[VLAN 30 IOT<br/>10.10.30.0/24]
  sw --> v40[VLAN 40 LAB<br/>10.10.40.0/24]
  sw --> v50[VLAN 50 GUEST<br/>10.10.50.0/24]
  pve[Proxmox VE<br/>10.10.10.2] --- opn
```

OPNsense is a virtual machine on the ThinkCentre. Its WAN address will come from the home router. Each VLAN gateway is the `.1` address on OPNsense. Proxmox uses `10.10.10.2` on VLAN 10. VLAN 1 stays unused, and the trunk carries tagged traffic for VLANs 10, 20, 30, 40, and 50.

Exported drawings will go in [diagrams/](diagrams/README.md). None are exported yet. This Mermaid diagram is the picture for version 1.

## VLAN summary

Full columns, the port plan, and the firewall matrix are in [docs/network-design.md](docs/network-design.md). Addresses are in [docs/ip-plan.md](docs/ip-plan.md).

| VLAN | Name | Subnet | Policy in one line |
| --- | --- | --- | --- |
| 1 | unused | — | No user traffic, and it is not the trunk native VLAN |
| 10 | MGMT | 10.10.10.0/24 | Proxmox, the switch, and the OPNsense UI. Reachable from TRUSTED only |
| 20 | TRUSTED | 10.10.20.0/24 | My own devices. Internet, plus admin access to MGMT |
| 30 | IOT | 10.10.30.0/24 | Internet only |
| 40 | LAB | 10.10.40.0/24 | Test VMs I own. Isolated from the other VLANs. Internet allowed |
| 50 | GUEST | 10.10.50.0/24 | Internet only. Client isolation is a goal |

The starting rule between VLANs is default deny. A flow is allowed only when the matrix says so.

## Status and roadmap

I leave a box open until I have done that step on real hardware. Writing it down does not complete it.

### Version 1 lab — finish by about 2027-02-14

- [ ] **Phase 1, now through late January — in progress.** Design, CCNA study, and a Packet Tracer or GNS3 rehearsal.
  - [ ] Study for the CCNA 200-301 v2.0. **In progress.**
  - [ ] Rehearse the VLAN and router-on-a-stick design in Packet Tracer or GNS3. **Planned.**
  - [ ] Finalize the hardware list. **In progress.**
  - [ ] Order the Tiny, memory and SSD if the listing needs them, the I350-T4, the riser, the switch, and patch cables in late January. **Planned.**
  - [ ] Repository, topology, IP plan, and VLAN design. **In progress.**
- [ ] **Early February — planned.** Install Proxmox VE and the OPNsense VM.
- [ ] **2027-02-07 to 2027-02-14 — planned.** Configure VLANs, the trunk, DHCP, and the firewall rules. Test segmentation, harden, and finish the write-up.

### CCNA 200-301 v2.0 — exam around June 2027

- [ ] Study through late January, and keep going after the lab is up. **In progress.**
- [ ] Add a used Catalyst 2960 or 2960-X for IOS practice after version 1. **Planned.**
- [ ] Map practice exercises to these VLANs and write up what I configured. **Planned.**

### Phase 2 — SIEM, after 2027-02-14

- [ ] Choose Wazuh or Splunk. **Planned.** The choice is still open.
- [ ] Run the SIEM as a VM on this host and send it logs from OPNsense and Proxmox. **Planned.**

## Repository map

| Path | What it holds |
| --- | --- |
| [README.md](README.md) | Overview, topology, roadmap |
| [docs/network-design.md](docs/network-design.md) | VLANs, switch ports, firewall matrix |
| [docs/ip-plan.md](docs/ip-plan.md) | Static addresses, DHCP, placeholders |
| [docs/hardware.md](docs/hardware.md) | Bill of materials and why each part |
| [docs/build-log.md](docs/build-log.md) | Dated log |
| [docs/lessons-learned.md](docs/lessons-learned.md) | Template, empty for now |
| [diagrams/](diagrams/README.md) | Topology exports, when I make them |
| [configs-sanitized/](configs-sanitized/README.md) | Scrubbed configs only, after review |
| [.gitignore](.gitignore) | Blocks keys, `.env` files, and firewall backup XML |

## Repo rules

- Passwords, API tokens, private keys, and raw firewall backups stay out of git. `.gitignore` blocks the common filenames.
- I do not publish serial numbers, service tags, MAC addresses, or the public address of the home connection.
- Anything under `configs-sanitized/` is hand-reviewed first. The checklist is in that folder's README.
- Internal DNS uses `lab.home.arpa`. That name is for this lab only.
