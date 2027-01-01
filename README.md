# Nicholas's home lab

I am building a 10-inch rack: a dedicated OPNsense firewall, a separate Proxmox host, a managed PoE+ switch, and a Wi-Fi 6 access point. I will bring it up once the hardware arrives. The lab is for building networking skill and documenting the work.

This repository is a public design log. Work is **planned** (not started) or **in progress** (started, still open). The hardware list is decided. I have not bought the hardware, and I have not installed anything.

## Goals

- Run the house network on a firewall I administer. OPNsense takes the ISP handoff directly. VLANs and a default-deny policy keep IoT, lab, and guest traffic off the devices I trust. The tradeoff is that a bad firewall change can take the network down. Proxmox can reboot without taking routing down, because it is a separate machine. A rescue port on a separate subnet stays available if a VLAN change locks me out of the trunks.
- Practice 802.1Q, router-on-a-stick inter-VLAN routing, and a default-deny policy between VLANs.
- Prepare for the CCNA 200-301 v2.0. Cisco CLI practice uses Packet Tracer.
- Publish notes that stay free of secrets. After version 1, add a rack dashboard. After the CCNA, add Wazuh as the first SIEM. Splunk comes later, if wanted. The last step is a Minecraft server for friends.

## Hardware

The bill of materials, price estimates, and the reason for each part are in [docs/hardware.md](docs/hardware.md). All prices are estimates; recheck before ordering.

| Item | Planned role | Status |
| --- | --- | --- |
| Lenovo ThinkCentre M720q Tiny, i5-8400T, 8 GB, M.2 NVMe boot drive | OPNsense firewall | Planned |
| Lenovo `01AJ940` Tiny PCIe riser with rear bracket and Dell OEM `K9CR1` Intel I350-T4 | WAN port, 802.1Q trunk, spare ports | Planned |
| Dell OptiPlex 7070 Micro, i5-9500T, 32 GB, 1 TB NVMe | Proxmox VE host | Planned |
| NETGEAR GS308EP | Managed PoE+ switch for the trunks and access ports | Planned |
| Ubiquiti UniFi U6+ | Wi-Fi 6 access point, powered by the switch | Planned |
| DeskPi RackMate T1 Plus 8U, DP-0034 pass-through patch panel, Etsy faceplates, DP-0033 SBC shelf, cabling | 10-inch rack | Planned |
| UL-listed Belkin surge strip with widely spaced outlets | Power, on the base of the rack | Planned |
| Two 2 TB USB hard drives | Nightly and monthly offline backups | Planned |
| GeeekPi 7.84-inch 2U touchscreen and Raspberry Pi 5 | Dashboard display | After version 1 |

The full build is about **$1,700–1,760** (estimate, recheck before ordering), before cables, small parts, tax, and shipping. The core hardware is about $1,102 of that. Starlink is bought separately. The [rack layout](docs/rack-layout.md) shows where each part goes.

## Topology

OPNsense runs on the M720q. One I350 port takes the ISP Ethernet handoff. A second I350 port is an 802.1Q trunk to the GS308EP. The switch carries the access ports, a trunk to the Proxmox host, and a PoE port to the U6+. That AP port has VLAN 10 untagged and Wi-Fi VLANs 20, 30, and 50 tagged. Proxmox runs VMs, including UniFi OS Server. It is not the router. One OPNsense port stays untagged on a rescue subnet, off the switch trunks.

Starlink is one supported handoff. Router Gen 3 and Router Mini can run in bypass mode straight to the OPNsense WAN. Router 4 has no bypass mode: that router comes out, and the WAN cable goes to the Starlink power supply. That path has no cable modem. Remote access behind residential CGNAT is Tailscale. There is no inbound port forward on the firewall.

```mermaid
flowchart TB
  inet[Internet] --> wan[ISP handoff]
  wan -->|WAN| opn[OPNsense on M720q<br/>10.10.10.1]
  opn -->|802.1Q trunk| sw[GS308EP<br/>10.10.10.3]
  opn -->|untagged rescue| rescue[Rescue subnet]
  sw -->|trunk| pve[Proxmox VE<br/>10.10.10.2]
  sw -->|PoE, VLAN 10 untagged| ap[UniFi U6+<br/>10.10.10.4]
  pve --> uos[UniFi OS Server VM<br/>10.10.10.5]
  pve -.-> dash[Homepage dashboard VM<br/>10.10.10.6<br/>after version 1]
  dash -.-> pi[Raspberry Pi 5<br/>10.10.10.7<br/>after version 1]
  sw --> v10[VLAN 10 MGMT<br/>10.10.10.0/24]
  sw --> v20[VLAN 20 TRUSTED<br/>10.10.20.0/24]
  sw --> v30[VLAN 30 IOT<br/>10.10.30.0/24]
  sw --> v40[VLAN 40 LAB<br/>10.10.40.0/24]
  sw --> v50[VLAN 50 GUEST<br/>10.10.50.0/24]
  pve -.-> v60[VLAN 60 GAMES<br/>10.10.60.0/24<br/>final phase]
```

Each VLAN gateway is the `.1` address on OPNsense. Proxmox uses `10.10.10.2` on VLAN 10. The switch uses `10.10.10.3`. The U6+ uses `10.10.10.4`. UniFi OS Server uses `10.10.10.5`. The dashboard VM uses `10.10.10.6`, and the Raspberry Pi uses `10.10.10.7`. VLAN 1 stays unused for user traffic. The firewall trunk carries tagged traffic for VLANs 10, 20, 30, 40, and 50, with VLAN 60 added in the final phase. The U6+ maps a trusted SSID to VLAN 20, an IoT SSID to VLAN 30, and a guest SSID to VLAN 50.

Exported drawings will go in [diagrams/](diagrams/README.md). None are exported yet. This Mermaid diagram is the picture for the lab. Dashed lines are later phases.

## VLAN summary

Full columns, the port plan, and the firewall matrix are in [docs/network-design.md](docs/network-design.md). Addresses are in [docs/ip-plan.md](docs/ip-plan.md).

| VLAN | Name | Subnet | Policy in one line |
| --- | --- | --- | --- |
| 1 | unused | — | No user traffic, and it is not the trunk native VLAN |
| 10 | MGMT | 10.10.10.0/24 | OPNsense, Proxmox, the switch, the U6+, UniFi OS Server, and later the dashboard and Raspberry Pi. Reachable from TRUSTED only |
| 20 | TRUSTED | 10.10.20.0/24 | My own devices. Internet, plus admin access to MGMT |
| 30 | IOT | 10.10.30.0/24 | Internet only |
| 40 | LAB | 10.10.40.0/24 | Test machines and Cisco labs. Isolated from the other VLANs. Internet allowed |
| 50 | GUEST | 10.10.50.0/24 | Internet only. Client isolation is a goal |
| 60 | GAMES | 10.10.60.0/24 | Minecraft. Internet only. Added in the final phase |

The starting rule between VLANs is default deny. A flow is allowed only when the matrix says so.

DHCP on OPNsense is Dnsmasq or Kea. ISC DHCP no longer gets security patches. IPv6 stays off for version 1.

## Status and roadmap

I leave a box open until I have done that step on real hardware. Writing it down does not complete it.

### Phase 1 — design and preparation — in progress

- [ ] Study for the CCNA 200-301 v2.0 with Jeremy's IT Lab and Packet Tracer. **In progress.**
- [ ] Rehearse the VLAN and router-on-a-stick design in Packet Tracer. **Planned.**
- [x] Finalize the hardware list. **Done.** The decided list is in [docs/hardware.md](docs/hardware.md).
- [ ] Clear the checks in [docs/hardware.md](docs/hardware.md#checks-before-i-pay), recheck prices, and order the hardware. **Planned.**
- [ ] Repository, topology, IP plan, and VLAN design. **In progress.**

### Phase 2 — build the rack — once the hardware arrives

- [ ] Mount the gear in the [rack layout](docs/rack-layout.md) order, then tie the cables with Velcro. **Planned.**
- [ ] Install OPNsense on the M720q and Proxmox on the OptiPlex. **Planned.**
- [ ] Update the switch, then bring up the access point. **Planned.**

### Phase 3 — finish version 1 — planned

- [ ] Build VLANs 10–50, Dnsmasq or Kea DHCP, Wi-Fi, Tailscale, and the firewall rules.
- [ ] Run UniFi OS Server in a Proxmox VM.
- [ ] Move switch management to VLAN 10 last, with the rescue port ready.
- [ ] Turn on nightly [backups](docs/backups.md) and test one restore.
- [ ] Test what each VLAN can and cannot reach, and save the results.
- [ ] Publish the version 1 write-up with secrets and public IPs removed.

### Phase 4 — dashboard — after version 1

- [ ] Run Homepage in a Proxmox VM and show it full screen from the Raspberry Pi. See [docs/dashboard.md](docs/dashboard.md). **Planned.**

### Phase 5 — CCNA 200-301 v2.0

- [ ] Continue studying now and after the lab is up. **In progress.**
- [ ] Check each lesson against [Cisco's v2.0 topics](docs/ccna-v2.md), do the labs, and use practice exams labeled v2.0.
- [ ] Map practice exercises to these VLANs and write up what I configured. **Planned.**
- [ ] Take the exam. **Planned.**

### Phase 6 — security monitoring — after the exam

- [ ] Wazuh SIEM as a VM on the Proxmox host with 4 vCPU and 8 GB RAM. Send it logs from OPNsense and Proxmox. **Planned.**
- [ ] Simulate a few attacks on the lab VLAN and document what Wazuh caught. **Planned.**
- [ ] Splunk, after Wazuh, if wanted. **Planned.**

### Phase 7 — Minecraft server — final phase

- [ ] Add VLAN 60 (GAMES) and block it from every other network.
- [ ] Run a Paper Minecraft server managed by Crafty Controller, shared through playit.gg. Keep Crafty Controller private over Tailscale.
- [ ] See [docs/games.md](docs/games.md) for the full steps.

### Other later work

- [ ] IPv6, using Starlink `/56` prefix delegation. Write the IPv6 firewall rules before enabling it. **Planned.**

### Ideas, not plans

These are suggested and not decided.

- A used Cisco Catalyst 2960-CX for real Cisco practice. It is too wide for the rack and would sit beside it.
- Cisco Modeling Labs Free in Proxmox, which runs five nodes at once.
- Ansible to back up or configure the lab.

## Repository map

| Path | What it holds |
| --- | --- |
| [README.md](README.md) | Overview, topology, roadmap |
| [docs/network-design.md](docs/network-design.md) | VLANs, switch ports, firewall matrix |
| [docs/ip-plan.md](docs/ip-plan.md) | Static addresses, DHCP, placeholders |
| [docs/hardware.md](docs/hardware.md) | Bill of materials and why each part |
| [docs/rack-layout.md](docs/rack-layout.md) | Rack slots and cabling |
| [docs/backups.md](docs/backups.md) | Backup drives, retention, restore tests |
| [docs/dashboard.md](docs/dashboard.md) | Homepage dashboard and Raspberry Pi display |
| [docs/ccna-v2.md](docs/ccna-v2.md) | CCNA 200-301 v2.0 study notes |
| [docs/games.md](docs/games.md) | Minecraft server, final phase |
| [docs/build-log.md](docs/build-log.md) | Dated log |
| [docs/lessons-learned.md](docs/lessons-learned.md) | Template, empty for now |
| [diagrams/](diagrams/README.md) | Topology exports, when I make them |
| [configs-sanitized/](configs-sanitized/README.md) | Scrubbed configs only, after review |
| [.gitignore](.gitignore) | Blocks keys, `.env` files, dashboard service configuration, and firewall backup XML |

## Repo rules

- Passwords, API keys and tokens, private keys, dashboard service configuration, and raw backups stay out of git. `.gitignore` blocks the common filenames.
- I do not publish serial numbers, service tags, MAC addresses, public IP addresses, or personal location and schedule details.
- Anything under `configs-sanitized/` is hand-reviewed first. The checklist is in that folder's README.
- Internal DNS uses `lab.home.arpa`. That name is for this lab only.
