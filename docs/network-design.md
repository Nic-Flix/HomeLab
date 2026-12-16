# Network design

**Status:** in progress (design). **As of 2026-12-16.** Nothing in this document is configured on a device.

Version 1 is router-on-a-stick. OPNsense, running as a VM on Proxmox, routes between VLANs over one 802.1Q trunk to a TP-Link TL-SG108E. The first inter-VLAN policy is default deny.

The picture is in the [README](../README.md). Addresses and DHCP pools are in [ip-plan.md](ip-plan.md).

## Physical path

```
Internet
  -> home ISP router
    -> I350 port 1 (WAN, untagged, double NAT)
      -> OPNsense VM
        -> I350 port 2 (802.1Q trunk)
          -> switch port 1
            -> access ports, and VMs tagged on the host
```

The switch uplinks only to the lab host. It has no cable to the ISP router. That keeps the house LAN and the lab from being bridged together by a patch cable.

My phone and laptop stay on the home Wi-Fi until I plug into a TRUSTED access port. The home LAN is the WAN side of OPNsense, and inbound connections from that side are denied. In version 1 I administer the lab from a device on VLAN 20.

## Host interfaces

The I350-T4 stays on the Proxmox host. Linux device names are assigned at install, so they are placeholders here.

| Logical port | Bridge | Host address | Connected to | Status |
| --- | --- | --- | --- | --- |
| I350 port 1 `<name pending>` | `vmbr0` | none | Home router LAN port | Planned |
| I350 port 2 `<name pending>` | `vmbr1`, VLAN-aware | none on the parent. `vmbr1.10` is 10.10.10.2/24 | Switch port 1, trunk | Planned |
| I350 port 3 `<name pending>` | none | none | Spare | Planned |
| I350 port 4 `<name pending>` | none | none | Spare | Planned |
| Onboard NIC `<name pending>` | none | none | Unplugged. Reserved as a recovery port | Planned |

OPNsense gets two virtio NICs:

| VM NIC | Bridge | Address | Role |
| --- | --- | --- | --- |
| `net0` | `vmbr0` | DHCP from the home router | WAN |
| `net1` | `vmbr1` | no address on the parent | Trunk parent for the VLAN interfaces |

VLAN interfaces on `net1` use the `.1` gateway for that VLAN. The OPNsense web UI listens on `10.10.10.1` only. The other gateway addresses answer DHCP, DNS, NTP, and ICMP for their own subnet.

Lab VMs attach to `vmbr1` with VLAN tag 40. They do not get a NIC on `vmbr0` or on VLAN 10. The version 1 policy lives on OPNsense, so there is one place to read it.

### Bring-up sequence

This sequence is planned for early February. Proxmox has to be reachable before OPNsense exists, so the first address is temporary.

1. Install Proxmox from USB. Give it a temporary address on a link I can reach from a laptop (a direct cable, or the home LAN).
2. Create `vmbr0` and `vmbr1`. Install the OPNsense VM. Address VLAN 10 as `10.10.10.1/24` and the other VLANs as their `.1` gateways.
3. Move Proxmox to `10.10.10.2/24` on `vmbr1.10` with gateway `10.10.10.1`. Remove the temporary address so the host is not left on the home LAN.
4. From a laptop on a VLAN 20 access port, open OPNsense and Proxmox.
5. From 2027-02-07 to 2027-02-14, replace any temporary management allow with the matrix below.

I will note in the build log that a temporary address existed and was removed. The temporary number stays out of this public repo.

## VLAN table

| ID | Name | Subnet | Gateway | DHCP range | Purpose | Policy |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | unused | — | — | — | The switch default on many small managed switches. I am leaving it empty | No address, no access ports, and it is not the native VLAN on the trunk |
| 10 | MGMT | 10.10.10.0/24 | 10.10.10.1 | none (static only) | Proxmox, the switch management page, and the OPNsense admin UI | Reachable from TRUSTED only. Outbound internet is limited to host and firewall updates |
| 20 | TRUSTED | 10.10.20.0/24 | 10.10.20.1 | 10.10.20.100–10.10.20.199 | Devices I use myself | Internet, plus the admin ports on MGMT. No path to IOT, LAB, GUEST, or the home LAN |
| 30 | IOT | 10.10.30.0/24 | 10.10.30.1 | 10.10.30.100–10.10.30.199 | Appliances and sensors | Internet only. No path to any other VLAN or to the home LAN |
| 40 | LAB | 10.10.40.0/24 | 10.10.40.1 | 10.10.40.100–10.10.40.199 | Test VMs I own, including offense and defense practice aimed at machines on this VLAN | Isolated from every other VLAN and from the home LAN. Internet allowed. VMs on VLAN 40 may talk to each other |
| 50 | GUEST | 10.10.50.0/24 | 10.10.50.1 | 10.10.50.100–10.10.50.199 | Visitors | Internet only. Client isolation is a goal; see the port plan |

Prefix length is /24 and the mask is 255.255.255.0 on every lab VLAN. Version 1 is IPv4. IPv6 waits until this policy has been tested.

Lease times I plan to set from 2027-02-07 to 2027-02-14: 12 hours on TRUSTED, IOT, and LAB; 2 hours on GUEST.

## Trunk and native VLAN

The trunk between I350 port 2 and switch port 1 is tagged for VLANs 10, 20, 30, 40, and 50.

VLAN 1 stays unused. It is not the native VLAN of the trunk. User traffic on the trunk is tagged.

The TL-SG108E is an Easy Smart switch. Some firmware still wants a PVID on every port, and some firmware will not delete VLAN 1. I will check both from 2027-02-07 to 2027-02-14. If the trunk port requires a PVID, I will use VLAN 999 as a blackhole:

| ID | Name | Address | Ports | When it exists |
| --- | --- | --- | --- | --- |
| 999 | BLACKHOLE | none | Trunk PVID only | Only if the switch requires a PVID. No gateway, no DHCP, no access ports |

Untagged frames arriving on the trunk should have nowhere useful to go. They must not land in MGMT or in any other user VLAN. I will record the firmware behavior in the build log when I test it.

Version 1 uses a single gigabit trunk. I am not planning a port channel.

## Switch port plan

Eight ports on the TL-SG108E. Status of every row: **planned**.

| Port | Name | Mode | PVID (untagged) | Tagged VLANs | Connects to |
| --- | --- | --- | --- | --- | --- |
| 1 | uplink | trunk | 999 only if a PVID is required; otherwise no user VLAN | 10, 20, 30, 40, 50 | I350 port 2 on the lab host |
| 2 | mgmt-spare | access | 10 | none | Left unplugged. An emergency laptop can go here |
| 3 | trusted-1 | access | 20 | none | My laptop while I am working on the lab |
| 4 | trusted-2 | access | 20 | none | Spare device I trust |
| 5 | iot-1 | access | 30 | none | An IoT device, once I have one on this lab |
| 6 | lab-1 | access | 40 | none | A physical test device. Virtual lab machines are tagged 40 on the host and do not need this port |
| 7 | guest-1 | access | 50 | none | One guest device |
| 8 | spare | access | 40 | none | Spare. After version 1 I can turn this into a trunk toward a Catalyst 2960 |

From 2027-02-07 to 2027-02-14 I also remove VLAN 1 from the member list of all eight ports. If the firmware refuses, I will write down exactly what it did and keep user traffic on the VLANs above.

### Guest isolation

Two devices on the same VLAN talk through the switch. OPNsense never sees that traffic, so a firewall rule cannot separate two guests. I have not confirmed that the TL-SG108E can isolate ports from each other. Until I have confirmed it, VLAN 50 has a single access port. One guest device has no second guest to talk to. A second guest port waits on a switch or access point that can keep client ports apart.

## Firewall policy

These rules are the version 1 policy. They are not entered on a firewall yet.

OPNsense matches rules on the interface where the packet arrives, top to bottom, first match. The order below is the order I will use. Allowed flows are stateful, so the reply does not need its own rule.

DNS and NTP to a VLAN's own gateway, and DHCP on that same VLAN, are local services. They are not paths into another VLAN.

### Admin destinations on MGMT

TRUSTED may use these, and nothing else may.

| Service | Address | Protocol and port |
| --- | --- | --- |
| OPNsense UI | 10.10.10.1 | TCP 443 |
| Proxmox UI | 10.10.10.2 | TCP 8006 |
| Proxmox SSH | 10.10.10.2 | TCP 22 |
| Switch web UI | 10.10.10.3 | TCP 80 |
| Troubleshooting | 10.10.10.0/24 | ICMP echo |

The TL-SG108E management page is usually plain HTTP. That stays acceptable only while VLAN 10 is reachable from TRUSTED and from nowhere else. I will confirm what the firmware offers from 2027-02-07 to 2027-02-14.

I will change the default passwords on Proxmox, OPNsense, and the switch during install. Passwords stay out of this repo.

### Planned rule order

**TRUSTED (VLAN 20), in order**

1. Pass ICMP echo to `10.10.20.1` and to `10.10.10.0/24`.
2. Pass the admin ports in the table above, source `10.10.20.0/24`.
3. Pass DNS (TCP/UDP 53) and NTP (UDP 123) to `10.10.20.1`. Pass DHCP (UDP 67/68) on this VLAN, including client broadcasts to `255.255.255.255`.
4. Reject destinations in `10.0.0.0/8`, `172.16.0.0/12`, and `192.168.0.0/16`. This covers the other lab VLANs and the home LAN. Rules 1–3 sit above this reject so the gateway and MGMT admin ports still work.
5. Pass any other IPv4 destination (the public internet).
6. Deny and log.

**IOT (VLAN 30), LAB (VLAN 40), and GUEST (VLAN 50), in order**

1. Pass ICMP echo to that VLAN's own `.1` only.
2. Pass DNS (TCP/UDP 53) and NTP (UDP 123) to that VLAN's own `.1` only. Pass DHCP (UDP 67/68) on that VLAN, including client broadcasts to `255.255.255.255`.
3. Reject `10.0.0.0/8`, `172.16.0.0/12`, and `192.168.0.0/16`.
4. Pass any other IPv4 destination (the public internet).
5. Deny and log.

**MGMT (VLAN 10), in order**

1. Pass ICMP echo to `10.10.10.1`.
2. Pass DNS to `10.10.10.1` from `10.10.10.2`.
3. Pass IPv4 from `10.10.10.2` to public destinations, for Proxmox updates. The firewall's own update checks are allowed the same way.
4. Deny and log. Hosts on MGMT do not open connections to TRUSTED, IOT, LAB, or GUEST.

**WAN (toward the home router)**

1. Deny inbound connections. No port forwards in version 1.
2. Keep stateful replies for sessions the lab started.
3. Keep blocking inbound traffic sourced from private and bogon ranges. The WAN interface itself will still hold a private DHCP address from the home router. That checkbox is about inbound sources.

Outbound NAT on WAN covers the update path from MGMT and the internet path from TRUSTED, IOT, LAB, and GUEST.

I will log the inter-VLAN denies so a later SIEM has something to collect. I am not planning to log every internet flow in version 1.

### Policy matrix

Rows are the source network. "Same subnet" is switched traffic that does not cross OPNsense.

| From \ To | MGMT | TRUSTED | IOT | LAB | GUEST | Home LAN | Internet |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MGMT | same subnet | deny | deny | deny | deny | deny | updates from the host and the firewall only |
| TRUSTED | admin ports | same subnet | deny | deny | deny | deny | allow |
| IOT | deny | deny | same subnet | deny | deny | deny | allow |
| LAB | deny | deny | deny | same subnet | deny | deny | allow |
| GUEST | deny | deny | deny | deny | same subnet (see guest isolation) | deny | allow |
| Home LAN | deny | deny | deny | deny | deny | — | — |

## Open checks

- Before the early-February installation, confirm the home LAN subnet. If it overlaps `10.10.10.0/24` through `10.10.50.0/24`, I will renumber the lab before I install. The value is a placeholder in the IP plan.
- During the early-February installation, confirm which I350 ports enumerate as WAN and trunk, and write the real interface names into the IP plan.
- From 2027-02-07 to 2027-02-14, confirm the TL-SG108E firmware behavior for VLAN 1 and for the trunk PVID.
- In that same window, confirm whether that firmware can isolate switch ports. Until it can, guest uses one access port.
