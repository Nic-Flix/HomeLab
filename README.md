# Nicholas's home lab

Version 1 of my home lab. I am building a 10-inch rack: a dedicated OPNsense firewall, a separate Proxmox host, a managed PoE+ switch, and a Wi-Fi 6 access point. I want it running by about 14 February 2027.

This repository is a public design log. Work is **planned** (not started) or **in progress** (started, still open). The hardware list is decided. I have not bought the hardware, and I have not installed anything.

## Goals

- Run the house network on a firewall I administer. OPNsense takes the ISP handoff directly. VLANs and a default-deny policy keep IoT, lab, and guest traffic off the devices I trust. The tradeoff is that a bad firewall change can take the network down. Proxmox can reboot without taking routing down, because it is a separate machine.
- Practice 802.1Q, router-on-a-stick inter-VLAN routing, and a default-deny policy between VLANs.
- Prepare for the CCNA 200-301 v2.0. I plan to sit the exam around June 2027. A used Cisco Catalyst comes after version 1, for IOS practice.
- Publish notes that stay free of secrets. After the version 1 lab is up, a later phase adds a SIEM (Wazuh or Splunk). I have not chosen which one.

## Hardware

The bill of materials, price estimates, and the reason for each part are in [docs/hardware.md](docs/hardware.md).

| Item | Planned role | Status |
| --- | --- | --- |
| Lenovo ThinkCentre M720q Tiny, i5-8400T, 8 GB, 256 GB SSD | OPNsense firewall | Planned |
| Lenovo `01AJ940` riser and Dell OEM `K9CR1` Intel I350-T4 | WAN port, 802.1Q trunk, two spare ports | Planned |
| Dell OptiPlex 7070 Micro, i5-9500T, 32 GB, 1 TB NVMe | Proxmox VE host | Planned |
| Netgear GS308EP | Managed PoE+ switch for the trunks and access ports | Planned |
| Ubiquiti UniFi U6+ | Wi-Fi 6 access point, powered by the switch | Planned |
| GeeekPi RackMate T1 8U, patch panel, cabling | 10-inch rack | Planned |
| UL-listed Belkin 8-outlet surge protector | Power, mounted outside the rack | Planned |
| Used Cisco Catalyst 2960 or 2960-X | IOS practice after version 1 | Planned, later |

## Topology

OPNsense runs on the M720q. One I350 port takes the ISP Ethernet handoff. A second I350 port is an 802.1Q trunk to the GS308EP. The switch carries the access ports, a trunk to the Proxmox host, and a PoE trunk to the U6+. Proxmox runs VMs and the UniFi controller. It is not the router.

A Starlink in bypass mode is one supported handoff. That path has no cable modem. Remote access behind residential CGNAT is Tailscale, with Cloudflare Tunnel as the alternative. Version 1 has no inbound port forward.

```mermaid
flowchart TB
  inet[Internet] --> wan[ISP handoff]
  wan -->|WAN| opn[OPNsense on M720q<br/>10.10.10.1]
  opn -->|802.1Q trunk| sw[GS308EP<br/>10.10.10.3]
  sw -->|trunk| pve[Proxmox VE<br/>10.10.10.2]
  sw -->|PoE trunk| ap[UniFi U6+]
  sw --> v10[VLAN 10 MGMT<br/>10.10.10.0/24]
  sw --> v20[VLAN 20 TRUSTED<br/>10.10.20.0/24]
  sw --> v30[VLAN 30 IOT<br/>10.10.30.0/24]
  sw --> v40[VLAN 40 LAB<br/>10.10.40.0/24]
  sw --> v50[VLAN 50 GUEST<br/>10.10.50.0/24]
```

Each VLAN gateway is the `.1` address on OPNsense. Proxmox uses `10.10.10.2` on VLAN 10. The switch uses `10.10.10.3`. VLAN 1 stays unused. The firewall trunk carries tagged traffic for VLANs 10, 20, 30, 40, and 50. The U6+ maps a trusted SSID to VLAN 20, an IoT SSID to VLAN 30, and a guest SSID to VLAN 50.

Exported drawings will go in [diagrams/](diagrams/README.md). None are exported yet. This Mermaid diagram is the picture for version 1.

## VLAN summary

Full columns, the port plan, and the firewall matrix are in [docs/network-design.md](docs/network-design.md). Addresses are in [docs/ip-plan.md](docs/ip-plan.md).

| VLAN | Name | Subnet | Policy in one line |
| --- | --- | --- | --- |
| 1 | unused | — | No user traffic, and it is not the trunk native VLAN |
| 10 | MGMT | 10.10.10.0/24 | OPNsense, Proxmox, the switch, the U6+, and the UniFi controller. Reachable from TRUSTED only |
| 20 | TRUSTED | 10.10.20.0/24 | My own devices. Internet, plus admin access to MGMT |
| 30 | IOT | 10.10.30.0/24 | Internet only |
| 40 | LAB | 10.10.40.0/24 | Test VMs I own. Isolated from the other VLANs. Internet allowed |
| 50 | GUEST | 10.10.50.0/24 | Internet only. Client isolation is a goal |

The starting rule between VLANs is default deny. A flow is allowed only when the matrix says so.

## Status and roadmap

I leave a box open until I have done that step on real hardware. Writing it down does not complete it.

### Version 1 lab — finish by about 2027-02-14

- [ ] **Phase 1 — in progress.** Design, CCNA study, and a Packet Tracer or GNS3 rehearsal.
  - [ ] Study for the CCNA 200-301 v2.0. **In progress.**
  - [ ] Rehearse the VLAN and router-on-a-stick design in Packet Tracer or GNS3. **Planned.**
  - [x] Finalize the hardware list. **Done.** The decided list is in [docs/hardware.md](docs/hardware.md).
  - [ ] Order the M720q, the `01AJ940`, the I350-T4, the OptiPlex 7070, the GS308EP, the U6+, the rack, and the cabling. **Planned.**
  - [ ] Repository, topology, IP plan, and VLAN design. **In progress.**
- [ ] **Install — planned.** Install OPNsense on the M720q and Proxmox VE on the OptiPlex.
- [ ] **Configuration — planned.** Configure VLANs, the trunks, DHCP, Wi-Fi, and the firewall rules. Test segmentation, harden, and finish the write-up.

### CCNA 200-301 v2.0 — exam around June 2027

- [ ] Study, and keep going after the lab is up. **In progress.**
- [ ] Add a used Catalyst 2960 or 2960-X for IOS practice after version 1. **Planned.**
- [ ] Map practice exercises to these VLANs and write up what I configured. **Planned.**

### Phase 2 — SIEM, after version 1

- [ ] Choose Wazuh or Splunk. **Planned.** The choice is still open.
- [ ] Run the SIEM as a VM on the Proxmox host and send it logs from OPNsense and Proxmox. **Planned.**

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
- I do not publish serial numbers, service tags, MAC addresses, or the public address of the ISP connection.
- Anything under `configs-sanitized/` is hand-reviewed first. The checklist is in that folder's README.
- Internal DNS uses `lab.home.arpa`. That name is for this lab only.
