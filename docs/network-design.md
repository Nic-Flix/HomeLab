# Network design

**Status:** in progress (design). **As of 2026-12-21.** Nothing in this document is configured on a device.

Version 1 is router-on-a-stick. OPNsense runs on its own M720q and routes between VLANs over one 802.1Q trunk to a Netgear GS308EP. Proxmox runs on a separate OptiPlex 7070 and is not the router. The first inter-VLAN policy is default deny.

The picture is in the [README](../README.md). Addresses and DHCP pools are in [ip-plan.md](ip-plan.md). The parts list is in [hardware.md](hardware.md).

## Physical path

```
Internet
  -> ISP Ethernet handoff
    -> I350 port 1 (WAN)
      -> OPNsense on the M720q
        -> I350 port 2 (802.1Q trunk)
          -> switch port 1
            -> access ports
            -> switch port 2, trunk to Proxmox
            -> switch port 3, PoE trunk to the U6+
```

The ISP handoff plugs into the firewall, not into the switch. A Starlink in bypass mode is one such handoff. That path is Ethernet from the Starlink equipment, with no cable modem. Other ISPs hand off Ethernet the same way: the WAN cable lands on I350 port 1.

The switch has no cable to the ISP equipment. That keeps a patch mistake from bridging the handoff into a user VLAN.

I administer the network from a device on VLAN 20, on the trusted wired port or the trusted SSID. Inbound connections from the WAN are denied. Version 1 has no port forward. Remote access behind residential CGNAT is Tailscale on OPNsense. Cloudflare Tunnel is the alternative. Neither one is installed.

## Firewall interfaces

The I350-T4 stays in the M720q. FreeBSD names are assigned at install, so they are placeholders here. The bracket and riser notes are in [hardware.md](hardware.md).

| Logical port | Role | Address | Connected to | Status |
| --- | --- | --- | --- | --- |
| I350 port 1 `<name pending>` | WAN | from the ISP | ISP handoff | Planned |
| I350 port 2 `<name pending>` | trunk parent | none on the parent. Each VLAN uses its `.1` | Switch port 1, trunk | Planned |
| I350 port 3 `<name pending>` | unused | none | Spare | Planned |
| I350 port 4 `<name pending>` | unused | none | Spare | Planned |
| Onboard NIC `<name pending>` | unused | none | Unplugged. Reserved as a recovery port | Planned |

VLAN interfaces on the trunk parent use the `.1` gateway for that VLAN. The OPNsense web UI listens on `10.10.10.1` only. The other gateway addresses answer DHCP, DNS, NTP, and ICMP for their own subnet.

## Proxmox interfaces

The OptiPlex has one NIC, an Intel I219-LM. Linux device names are assigned at install.

| Logical port | Bridge | Host address | Connected to | Status |
| --- | --- | --- | --- | --- |
| I219-LM `<name pending>` | `vmbr0`, VLAN-aware | none on the parent. `vmbr0.10` is 10.10.10.2/24 | Switch port 2, trunk tagged 10 and 40 | Planned |

That chip uses `e1000e`. At install I will turn hardware offloads off to avoid the known hang, and I will make the change persistent. The command is in [hardware.md](hardware.md).

Lab VMs attach to `vmbr0` with VLAN tag 40. They do not get a NIC on VLAN 10. The UniFi Network controller is an LXC on `vmbr0` with VLAN tag 10, at `10.10.10.5`. The version 1 policy lives on OPNsense, so there is one place to read it.

### Bring-up sequence

This sequence is planned. OPNsense has to be up before the rest of the network has a gateway.

1. Rack the gear. Mount the surge strip outside the rack. Confirm the handoff is Ethernet.
2. Install OPNsense from USB on the M720q. WAN on one I350 port. Trunk on a second. Address VLAN 10 as `10.10.10.1/24` and the other VLANs as their `.1` gateways.
3. When the handoff is a Starlink in bypass mode, add a static route to `192.168.100.1` via the WAN gateway from that install. Leave the public address out of this repo.
4. Configure the GS308EP. Address it at `10.10.10.3/24`. Create the VLANs, the trunks, and PoE on the access-point port only.
5. Install Proxmox from USB on the OptiPlex. A temporary address on a direct cable is allowed until VLAN 10 answers. Then move the host to `10.10.10.2/24` on `vmbr0.10` with gateway `10.10.10.1`, and remove the temporary address. Turn the I219-LM offloads off and make that persistent.
6. Install the UniFi controller LXC at `10.10.10.5`. Adopt the U6+. The AP expects untagged management until the controller sets a management VLAN, so the first adoption can use VLAN 10 untagged on switch port 3. Then set management to VLAN 10, map the SSIDs, and change port 3 to the trunk in the port plan. Give the AP `10.10.10.4`.
7. From a laptop on VLAN 20, open OPNsense, Proxmox, and the controller.
8. Replace any temporary management allow with the matrix below.

I will note in the build log that a temporary address existed and was removed. The temporary number stays out of this public repo.

## VLAN table

| ID | Name | Subnet | Gateway | DHCP range | Purpose | Policy |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | unused | — | — | — | The switch default on many small managed switches. I am leaving it empty | No address, no access ports, and it is not the native VLAN on the trunks |
| 10 | MGMT | 10.10.10.0/24 | 10.10.10.1 | none (static only) | OPNsense, Proxmox, the switch, the U6+, and the UniFi controller | Reachable from TRUSTED only. Outbound internet is limited to the Proxmox host, the controller, and the firewall |
| 20 | TRUSTED | 10.10.20.0/24 | 10.10.20.1 | 10.10.20.100–10.10.20.199 | Devices I use myself | Internet, plus the admin ports on MGMT. No path to IOT, LAB, or GUEST |
| 30 | IOT | 10.10.30.0/24 | 10.10.30.1 | 10.10.30.100–10.10.30.199 | Appliances and sensors | Internet only. No path to any other VLAN |
| 40 | LAB | 10.10.40.0/24 | 10.10.40.1 | 10.10.40.100–10.10.40.199 | Test VMs I own, including offense and defense practice aimed at machines on this VLAN | Isolated from every other VLAN. Internet allowed. VMs on VLAN 40 may talk to each other |
| 50 | GUEST | 10.10.50.0/24 | 10.10.50.1 | 10.10.50.100–10.10.50.199 | Visitors | Internet only. Client isolation is a goal; see the port plan |

Prefix length is /24 and the mask is 255.255.255.0 on every lab VLAN. Version 1 is IPv4. IPv6 waits until this policy has been tested.

Lease times I plan to set: 12 hours on TRUSTED, IOT, and LAB; 2 hours on GUEST.

## Trunk and native VLAN

The trunk between I350 port 2 and switch port 1 is tagged for VLANs 10, 20, 30, 40, and 50.

The Proxmox trunk on switch port 2 is tagged for VLANs 10 and 40. The finished access-point trunk on switch port 3 is tagged for VLANs 10, 20, 30, and 50.

VLAN 1 stays unused. It is not the native VLAN of a trunk. User traffic on the trunks is tagged.

The GS308EP is an Easy Smart switch. Some firmware still wants a PVID on every port, and some firmware will not delete VLAN 1. I will check both at install. If a trunk port requires a PVID, I will use VLAN 999 as a blackhole:

| ID | Name | Address | Ports | When it exists |
| --- | --- | --- | --- | --- |
| 999 | BLACKHOLE | none | Trunk PVID only | Only if the switch requires a PVID. No gateway, no DHCP, no access ports |

Untagged frames arriving on a trunk should have nowhere useful to go. They must not land in MGMT or in any other user VLAN. I will record the firmware behavior in the build log when I test it.

The firewall uplink is a single gigabit trunk. I am not planning a port channel.

## Switch port plan

Eight ports on the GS308EP. PoE is enabled on port 3 only. The U6+ draws at most 9 W, inside the 62 W budget. Status of every row: **planned**.

| Port | Name | Mode | PVID (untagged) | Tagged VLANs | Connects to |
| --- | --- | --- | --- | --- | --- |
| 1 | firewall | trunk | 999 only if a PVID is required; otherwise no user VLAN | 10, 20, 30, 40, 50 | I350 port 2 on the M720q |
| 2 | proxmox | trunk | 999 only if a PVID is required; otherwise no user VLAN | 10, 40 | Onboard NIC on the OptiPlex |
| 3 | ap | trunk | 999 only if a PVID is required; otherwise no user VLAN | 10, 20, 30, 50 | U6+, PoE on. Adoption may use VLAN 10 untagged first; see bring-up |
| 4 | mgmt-spare | access | 10 | none | Left unplugged. An emergency laptop can go here |
| 5 | trusted-1 | access | 20 | none | My laptop while I am working on the network |
| 6 | iot-1 | access | 30 | none | An IoT device, once I have one on this network |
| 7 | lab-1 | access | 40 | none | A physical test device. Virtual lab machines are tagged 40 on the host and do not need this port |
| 8 | spare | access | 40 | none | Spare. After version 1 I can turn this into a trunk toward a Catalyst 2960 |

At install I also remove VLAN 1 from the member list of all eight ports. If the firmware refuses, I will write down exactly what it did and keep user traffic on the VLANs above.

Wired trusted devices that are not the laptop use the trusted SSID. The spare port can become a second trusted access port later. Version 1 has no wired guest port. Guests use the guest SSID.

### Wi-Fi

| SSID role | VLAN | Client isolation |
| --- | --- | --- |
| Trusted | 20 | off |
| IoT | 30 | off |
| Guest | 50 | on |

There is no lab SSID in version 1. Lab machines stay on VLAN 40, on the host or on switch port 7.

### Guest isolation

Two devices on the same VLAN talk through the switch or the access point. OPNsense never sees that traffic, so a firewall rule cannot separate two guests. On the U6+ I will enable client isolation on the guest SSID. I have not confirmed that the GS308EP can isolate wired ports from each other. Until I have confirmed it, VLAN 50 has no second device on a wired port, because version 1 does not assign one.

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
| UniFi Network UI | 10.10.10.5 | TCP 8443 |
| Troubleshooting | 10.10.10.0/24 | ICMP echo |

The GS308EP management page is the local web UI. I will confirm whether that firmware is HTTP on TCP 80 or HTTPS, and I will update this row if the port differs. Plain HTTP stays acceptable only while VLAN 10 is reachable from TRUSTED and from nowhere else. I will confirm the UniFi controller port the same way. TCP 8443 is the planned port.

The access point at `10.10.10.4` is managed through the controller. Both sit on VLAN 10, so that traffic does not cross OPNsense. ICMP to the subnet covers a reachability check.

I will change the default passwords on Proxmox, OPNsense, the switch, and the controller during install. Passwords stay out of this repo.

### Planned rule order

**TRUSTED (VLAN 20), in order**

1. Pass ICMP echo to `10.10.20.1` and to `10.10.10.0/24`.
2. Pass the admin ports in the table above, source `10.10.20.0/24`.
3. Pass DNS (TCP/UDP 53) and NTP (UDP 123) to `10.10.20.1`. Pass DHCP (UDP 67/68) on this VLAN, including client broadcasts to `255.255.255.255`.
4. Pass traffic to `192.168.100.1` when the Starlink telemetry route is installed.
5. Reject destinations in `10.0.0.0/8`, `172.16.0.0/12`, and `192.168.0.0/16`. This covers the other lab VLANs and other private networks reached through the WAN. Rules 1–4 sit above this reject so the gateway, the MGMT admin ports, and dish telemetry still work.
6. Pass any other IPv4 destination (the public internet).
7. Deny and log.

**IOT (VLAN 30), LAB (VLAN 40), and GUEST (VLAN 50), in order**

1. Pass ICMP echo to that VLAN's own `.1` only.
2. Pass DNS (TCP/UDP 53) and NTP (UDP 123) to that VLAN's own `.1` only. Pass DHCP (UDP 67/68) on that VLAN, including client broadcasts to `255.255.255.255`.
3. Reject `10.0.0.0/8`, `172.16.0.0/12`, and `192.168.0.0/16`.
4. Pass any other IPv4 destination (the public internet).
5. Deny and log.

**MGMT (VLAN 10), in order**

1. Pass ICMP echo to `10.10.10.1`.
2. Pass DNS to `10.10.10.1` from `10.10.10.2`, `10.10.10.4`, and `10.10.10.5`.
3. Pass IPv4 from `10.10.10.2` and from `10.10.10.5` to public destinations, for Proxmox and controller updates. The firewall's own update checks are allowed the same way. The access point takes its firmware from the controller, so `10.10.10.4` has no public pass of its own.
4. Deny and log. Hosts on MGMT do not open connections to TRUSTED, IOT, LAB, or GUEST.

**WAN (toward the ISP)**

1. Deny inbound connections. No port forwards in version 1.
2. Keep stateful replies for sessions the network started.
3. Keep blocking inbound traffic sourced from private and bogon ranges. The WAN address may be public, or a CGNAT address in `100.64.0.0/10`. Remote access is Tailscale or Cloudflare Tunnel, not an open port.
4. When the handoff is a Starlink in bypass mode, the static route to `192.168.100.1` uses the WAN gateway from that install. That address is the dish. It is not a lab network.

Outbound NAT on WAN covers the update path from MGMT and the internet path from TRUSTED, IOT, LAB, and GUEST.

I will log the inter-VLAN denies so a later SIEM has something to collect. I am not planning to log every internet flow in version 1.

### Policy matrix

Rows are the source network. "Same subnet" is switched traffic that does not cross OPNsense.

| From \ To | MGMT | TRUSTED | IOT | LAB | GUEST | WAN |
| --- | --- | --- | --- | --- | --- | --- |
| MGMT | same subnet | deny | deny | deny | deny | updates from the host, the controller, and the firewall only |
| TRUSTED | admin ports | same subnet | deny | deny | deny | allow |
| IOT | deny | deny | same subnet | deny | deny | allow |
| LAB | deny | deny | deny | same subnet | deny | allow |
| GUEST | deny | deny | deny | deny | same subnet (see guest isolation) | allow |
| WAN | deny | deny | deny | deny | deny | — |

TRUSTED may also reach `192.168.100.1` when the Starlink route is installed. That pass is rule 4 on TRUSTED, above the private-range reject. The other VLANs do not get that pass.

## Open checks

- At install, confirm the ISP handoff. If it overlaps `10.10.10.0/24` through `10.10.50.0/24`, I will renumber the lab before I install. The WAN address stays out of this repo.
- At install, confirm which I350 ports are the WAN and the trunk, and write the real interface names into the IP plan.
- At install, confirm the GS308EP firmware behavior for VLAN 1 and for the trunk PVID.
- At install, confirm the U6+ SSID-to-VLAN map and client isolation on the guest SSID.
- At install, confirm the I219-LM offloads stay off after a Proxmox reboot.
