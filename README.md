# Nicholas's home lab

Version 1 of my home lab. I am building a 10-inch rack: a dedicated OPNsense firewall, a separate Proxmox host, a managed PoE+ switch, and a Wi-Fi 6 access point. I will bring it up once the hardware arrives.

This repository is a public design log. Work is **planned** (not started) or **in progress** (started, still open). The hardware list is decided. I have not bought the hardware, and I have not installed anything.

## Goals

- Run the house network on a firewall I administer. OPNsense takes the ISP handoff directly. VLANs and a default-deny policy keep IoT, lab, and guest traffic off the devices I trust. The tradeoff is that a bad firewall change can take the network down. Proxmox can reboot without taking routing down, because it is a separate machine. A rescue port on a separate subnet stays available if a VLAN change locks me out of the trunks.
- Practice 802.1Q, router-on-a-stick inter-VLAN routing, and a default-deny policy between VLANs.
- Prepare for the CCNA 200-301 v2.0. Cisco CLI practice uses Cisco Modeling Labs Free and Packet Tracer.
- Publish notes that stay free of secrets. After the version 1 lab is up, a later phase adds Wazuh as the first SIEM. Splunk comes later.

## Hardware

The bill of materials, price estimates, and the reason for each part are in [docs/hardware.md](docs/hardware.md). Prices were checked on 2026-12-31. Recheck them before ordering.

| Item | Planned role | Status |
| --- | --- | --- |
| Lenovo ThinkCentre M720q Tiny, i5-8400T, 8 GB, M.2 NVMe boot drive | OPNsense firewall | Planned |
| Lenovo Tiny PCIe riser with rear bracket and Dell OEM `K9CR1` Intel I350-T4 | WAN port, 802.1Q trunk, spare ports | Planned |
| Dell OptiPlex 7070 Micro, i5-9500T, 32 GB, 1 TB NVMe | Proxmox VE host | Planned |
| NETGEAR GS308EP | Managed PoE+ switch for the trunks and access ports | Planned |
| Ubiquiti UniFi U6+ | Wi-Fi 6 access point, powered by the switch | Planned |
| GeeekPi RackMate T1 Plus 8U, two 1U shelves, patch panel, cabling | 10-inch rack | Planned |
| UL-listed Belkin 8-outlet surge protector | Power, mounted outside the rack | Planned |
| APC Back-UPS BE600M1 | UPS for the firewall, the Proxmox host, and the switch | Planned |
| SanDisk 1 TB portable SSD | Proxmox `vzdump` backups | Planned |

The core list is about **$1,095.37**. With the shelves, the UPS, and the backup SSD, version 1 is about **$1,383.01**, before tax and shipping.

## Topology

OPNsense runs on the M720q. One I350 port takes the ISP Ethernet handoff. A second I350 port is an 802.1Q trunk to the GS308EP. The switch carries the access ports, a trunk to the Proxmox host, and a PoE port to the U6+. That AP port has VLAN 10 untagged and Wi-Fi VLANs 20, 30, and 50 tagged. Proxmox runs VMs, including UniFi OS Server. It is not the router. One OPNsense port stays untagged on a rescue subnet, off the switch trunks.

Starlink is one supported handoff. Router Gen 3 and Router Mini can run in bypass mode straight to the OPNsense WAN. Router 4 has no bypass mode: that router comes out, and the WAN cable goes to the Starlink power supply. That path has no cable modem. Remote access behind residential CGNAT is Tailscale, with Cloudflare Tunnel as the alternative. Version 1 has no inbound port forward.

```mermaid
flowchart TB
  inet[Internet] --> wan[ISP handoff]
  wan -->|WAN| opn[OPNsense on M720q<br/>10.10.10.1]
  opn -->|802.1Q trunk| sw[GS308EP<br/>10.10.10.3]
  opn -->|untagged rescue| rescue[Rescue subnet]
  sw -->|trunk| pve[Proxmox VE<br/>10.10.10.2]
  sw -->|PoE, VLAN 10 untagged| ap[UniFi U6+]
  pve --> uos[UniFi OS Server VM<br/>10.10.10.5]
  sw --> v10[VLAN 10 MGMT<br/>10.10.10.0/24]
  sw --> v20[VLAN 20 TRUSTED<br/>10.10.20.0/24]
  sw --> v30[VLAN 30 IOT<br/>10.10.30.0/24]
  sw --> v40[VLAN 40 LAB<br/>10.10.40.0/24]
  sw --> v50[VLAN 50 GUEST<br/>10.10.50.0/24]
```

Each VLAN gateway is the `.1` address on OPNsense. Proxmox uses `10.10.10.2` on VLAN 10. The switch uses `10.10.10.3`. The U6+ uses `10.10.10.4`. UniFi OS Server uses `10.10.10.5`. VLAN 1 stays unused for user traffic. The firewall trunk carries tagged traffic for VLANs 10, 20, 30, 40, and 50. The U6+ maps a trusted SSID to VLAN 20, an IoT SSID to VLAN 30, and a guest SSID to VLAN 50.

Exported drawings will go in [diagrams/](diagrams/README.md). None are exported yet. This Mermaid diagram is the picture for version 1.

## VLAN summary

Full columns, the port plan, and the firewall matrix are in [docs/network-design.md](docs/network-design.md). Addresses are in [docs/ip-plan.md](docs/ip-plan.md).

| VLAN | Name | Subnet | Policy in one line |
| --- | --- | --- | --- |
| 1 | unused | — | No user traffic, and it is not the trunk native VLAN |
| 10 | MGMT | 10.10.10.0/24 | OPNsense, Proxmox, the switch, the U6+, and UniFi OS Server. Reachable from TRUSTED only |
| 20 | TRUSTED | 10.10.20.0/24 | My own devices. Internet, plus admin access to MGMT |
| 30 | IOT | 10.10.30.0/24 | Internet only |
| 40 | LAB | 10.10.40.0/24 | Test VMs I own. Isolated from the other VLANs. Internet allowed |
| 50 | GUEST | 10.10.50.0/24 | Internet only. Client isolation is a goal |

The starting rule between VLANs is default deny. A flow is allowed only when the matrix says so.

DHCP on OPNsense is Dnsmasq, the current default. ISC DHCP is end-of-life. Kea is the alternative.

## Status and roadmap

I leave a box open until I have done that step on real hardware. Writing it down does not complete it.

### Version 1 lab — once the hardware arrives

- [ ] **Phase 1 — in progress.** Design, CCNA study, and a Packet Tracer or Cisco Modeling Labs rehearsal.
  - [ ] Study for the CCNA 200-301 v2.0. **In progress.**
  - [ ] Rehearse the VLAN and router-on-a-stick design in Packet Tracer or Cisco Modeling Labs Free. **Planned.**
  - [x] Finalize the hardware list. **Done.** The decided list is in [docs/hardware.md](docs/hardware.md).
  - [ ] Order the M720q, the riser, the I350-T4, the OptiPlex 7070, the GS308EP, the U6+, the RackMate T1 Plus, the shelves, the UPS, the backup SSD, and the cabling. **Planned.** Recheck prices first.
  - [ ] Repository, topology, IP plan, and VLAN design. **In progress.**
- [ ] **Install — planned.** Update firmware on the switch and Proxmox first. Install OPNsense on the M720q and Proxmox VE on the OptiPlex. Put the firewall, the Proxmox host, and the switch on the UPS.
- [ ] **Configuration — planned.** Configure VLANs, the trunks, Dnsmasq DHCP, Wi-Fi, and the firewall rules. Test segmentation, harden, set up `vzdump` and OPNsense config exports, and finish the write-up.

### CCNA 200-301 v2.0

- [ ] Study, and keep going after the lab is up. **In progress.**
- [ ] Practice Cisco CLI in Cisco Modeling Labs Free (5 network nodes) and Packet Tracer. **Planned.**
- [ ] Map practice exercises to these VLANs and write up what I configured. **Planned.**

### After version 1

- [ ] Ansible for configuration backups and automation. **Planned.**
- [ ] IPv6, using Starlink `/56` prefix delegation. Write the IPv6 firewall rules before enabling it. **Planned.**
- [ ] Wazuh SIEM as a VM on the Proxmox host. Quickstart minimum for 1–25 agents is 4 vCPU and 8 GB RAM. Send it logs from OPNsense and Proxmox. **Planned.**
- [ ] Splunk, after Wazuh. **Planned.**
- [ ] Simulate attacks on the lab VLAN and document the detections. **Planned.**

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
