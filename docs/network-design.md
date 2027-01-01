# Network design

**Status:** in progress (design). Nothing in this document is configured on a device.

Version 1 is router-on-a-stick. OPNsense runs on its own M720q and routes between VLANs over one 802.1Q trunk to a NETGEAR GS308EP. Proxmox runs on a separate OptiPlex 7070 and is not the router. The first inter-VLAN policy is default deny.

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
            -> switch port 3, PoE to the U6+
               VLAN 10 untagged, VLANs 20/30/50 tagged
        -> rescue port, untagged, separate subnet
```

The ISP handoff plugs into the firewall, not into the switch. Starlink is one such handoff. That path is Ethernet from the Starlink equipment, with no cable modem. Other ISPs hand off Ethernet the same way: the WAN cable lands on I350 port 1.

- Router Gen 3 and Router Mini: enable Bypass Mode, then connect OPNsense WAN straight to that Starlink router.
- Router 4: there is no bypass mode. Remove Router 4. Connect OPNsense WAN to the Starlink power supply with a Starlink Ethernet cable (StarJ45 to RJ45), sold separately.

The switch has no cable to the ISP equipment. That keeps a patch mistake from bridging the handoff into a user VLAN.

I administer the network from a device on VLAN 20, on the trusted wired port or the trusted SSID. Inbound connections from the WAN are denied. Version 1 has no port forward. Remote access behind residential CGNAT is Tailscale on OPNsense, because Starlink does not allow normal port forwarding. It is not installed.

The firewall, server, and Raspberry Pi connect through the patch panel. The surge strip rests on the base of the rack. The U6+ is powered from the switch. VLAN 60 (GAMES), `10.10.60.0/24`, is added as the last step of the roadmap, not in version 1. See [games.md](games.md).

## Firewall interfaces

The I350-T4 stays in the M720q. FreeBSD names are assigned at install, so they are placeholders here. The bracket and riser notes are in [hardware.md](hardware.md). The PCIe card occupies the 2.5-inch bay, so this host boots from M.2 NVMe.

| Logical port | Role | Address | Connected to | Status |
| --- | --- | --- | --- | --- |
| I350 port 1 `<name pending>` | WAN | from the ISP | ISP handoff | Planned |
| I350 port 2 `<name pending>` | trunk parent | none on the parent. Each VLAN uses its `.1` | Switch port 1, trunk | Planned |
| I350 port 3 `<name pending>` | unused | none | Spare | Planned |
| I350 port 4 `<name pending>` | unused, or the rescue port | none, or the rescue `.1` | Spare, or a laptop on the rescue subnet | Planned |
| Onboard NIC `<name pending>` | rescue, unless a spare I350 port is used instead | rescue subnet `.1` | Direct cable to a laptop. Untagged | Planned |

One OPNsense port stays untagged on a separate rescue subnet, so a VLAN mistake on the trunk cannot lock me out. The planned choice is the onboard NIC. A spare I350 port is the alternative. The rescue subnet is not a switch VLAN.

VLAN interfaces on the trunk parent use the `.1` gateway for that VLAN. The OPNsense web UI listens on `10.10.10.1` and on the rescue address. The other gateway addresses answer DHCP, DNS, NTP, and ICMP for their own subnet.

## Proxmox interfaces

The OptiPlex has one NIC, an Intel I219-LM. Linux device names are assigned at install.

| Logical port | Bridge | Host address | Connected to | Status |
| --- | --- | --- | --- | --- |
| I219-LM `<name pending>` | `vmbr0`, VLAN-aware | none on the parent. `vmbr0.10` is 10.10.10.2/24 | Switch port 2, trunk tagged 10 and 40 | Planned |

That chip uses `e1000e`. I will update Proxmox first. If the NIC hangs under load, I will turn TSO off and make the change persistent. The command is in [hardware.md](hardware.md).

The Homepage dashboard VM, added after version 1, attaches to `vmbr0` with VLAN tag 10 at `10.10.10.6`. In the final phase I will add VLAN 60 to the Proxmox trunk for the Minecraft VM.

Lab VMs attach to `vmbr0` with VLAN tag 40. They do not get a NIC on VLAN 10. UniFi OS Server is a VM on `vmbr0` with VLAN tag 10, at `10.10.10.5`. Ubiquiti does not ship UniFi OS Server as a standalone container, so this is a VM and not an LXC. The planned size is about 2 vCPU, 2 GB RAM, and 50 GB disk. The version 1 policy lives on OPNsense, so there is one place to read it.

### Bring-up sequence

This sequence is planned. OPNsense has to be up before the rest of the network has a gateway.

1. Rack the gear in the order in [rack-layout.md](rack-layout.md). Rest the surge strip on the base in slot 8. Tie the cables with Velcro. Confirm the handoff is Ethernet.
2. Install OPNsense from USB on the M720q, booting from the M.2 SSD. WAN on one I350 port. Trunk on a second. Rescue on the onboard NIC or a spare I350 port, untagged, on the rescue subnet. Address VLAN 10 as `10.10.10.1/24` and the other VLANs as their `.1` gateways. Use Dnsmasq or Kea for DHCP.
3. When the handoff is Starlink, add a static route to `192.168.100.1` via the WAN gateway from that install. Leave the public address out of this repo. Use Bypass Mode on Router Gen 3 or Router Mini. On Router 4, skip the Starlink router and cable the WAN to the power supply.
4. Install Proxmox from USB on the OptiPlex, then update it. A temporary address on a direct cable is allowed until VLAN 10 answers. Then move the host to `10.10.10.2/24` on `vmbr0.10` with gateway `10.10.10.1`, and remove the temporary address. If the I219-LM drops its connection under load, update Proxmox first, then turn TSO off on that port and make the change persistent.
5. Update the GS308EP firmware before using the switch. Create the VLANs, the trunks, and PoE on the access-point port only. At this stage, switch management stays on VLAN 1.
6. Install UniFi OS Server as a VM at `10.10.10.5`, about 2 vCPU, 2 GB RAM, and 50 GB disk. Container support is unreliable. Adopt the U6+. Switch port 3 has VLAN 10 untagged (native / PVID 10) and VLANs 20, 30, and 50 tagged, so adoption can stay on VLAN 10. Map the SSIDs. Give the AP `10.10.10.4`.
7. From a laptop on VLAN 20, open OPNsense, Proxmox, and UniFi OS Server. Confirm the rescue port still reaches OPNsense with a direct cable.
8. With the rescue port working, change switch management to VLAN 10. Firmware 2.0.0.11 adds a management VLAN setting and restricts the admin page to VLAN 1 ports until that setting is changed. Stay connected on a VLAN 1 port, move management to VLAN 10, then verify. Address the switch at `10.10.10.3/24`. Watch for management traffic outside the management VLAN, and write down what this firmware does.
9. Replace any temporary management allow with the matrix below. Test what each VLAN can and cannot reach, and save the results.
10. Turn on the [backups](backups.md) and test one restore.

I will note in the build log that a temporary address existed and was removed. The temporary number stays out of this public repo.

## VLAN table

| ID | Name | Subnet | Gateway | DHCP range | Purpose | Policy |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | unused | — | — | — | The switch default on many small managed switches. I am leaving it empty for user traffic after management moves to VLAN 10 | No address, no access ports, and it is not the native VLAN on the trunks |
| 10 | MGMT | 10.10.10.0/24 | 10.10.10.1 | none (static only) | OPNsense, Proxmox, the switch, the U6+, UniFi OS Server, and later the dashboard and Raspberry Pi | Reachable from TRUSTED only. Outbound internet is limited to the Proxmox host, UniFi OS Server, and the firewall |
| 20 | TRUSTED | 10.10.20.0/24 | 10.10.20.1 | 10.10.20.100–10.10.20.199 | Devices I use myself | Internet, plus the admin ports on MGMT. No path to IOT, LAB, or GUEST |
| 30 | IOT | 10.10.30.0/24 | 10.10.30.1 | 10.10.30.100–10.10.30.199 | Appliances and sensors | Internet only. No path to any other VLAN |
| 40 | LAB | 10.10.40.0/24 | 10.10.40.1 | 10.10.40.100–10.10.40.199 | Test machines and Cisco labs | Isolated from every other VLAN. Internet allowed. VMs on VLAN 40 may talk to each other |
| 50 | GUEST | 10.10.50.0/24 | 10.10.50.1 | 10.10.50.100–10.10.50.199 | Visitors | Internet only. Client isolation is a goal; see the port plan |
| 60 | GAMES | 10.10.60.0/24 | 10.10.60.1 | to be set | Minecraft server. Added as the last phase, not in version 1 | Internet only. Blocked from every other network |

Prefix length is /24 and the mask is 255.255.255.0 on every lab VLAN. IPv6 stays off for version 1. When I add it, I will use Starlink `/56` prefix delegation and write the IPv6 firewall rules before enabling IPv6.

DHCP on OPNsense is Dnsmasq or Kea. ISC DHCP no longer gets security patches.

Lease times I plan to set: 12 hours on TRUSTED, IOT, and LAB; 2 hours on GUEST.

The rescue subnet is separate from these VLANs. It has no DHCP pool. Addresses are in [ip-plan.md](ip-plan.md).

## Trunk and native VLAN

The trunk between I350 port 2 and switch port 1 is tagged for VLANs 10, 20, 30, 40, and 50.

The Proxmox trunk on switch port 2 is tagged for VLANs 10 and 40.

When VLAN 60 is added in the final phase, both of these trunks will also carry VLAN 60 tagged. The access-point port will not.

The access-point port on switch port 3 uses VLAN 10 untagged (native / PVID 10). VLANs 20, 30, and 50 are tagged on that port. That is the finished port, including adoption.

VLAN 1 stays unused for user traffic. It is not the native VLAN of a trunk. User traffic on the trunks is tagged. During GS308EP bring-up, VLAN 1 is still the default management VLAN until I move management to VLAN 10.

The GS308EP is an Easy Smart switch. Some firmware still wants a PVID on every port, and some firmware will not delete VLAN 1. I will check both at install. If a trunk port requires a PVID, I will use VLAN 999 as a blackhole:

| ID | Name | Address | Ports | When it exists |
| --- | --- | --- | --- | --- |
| 999 | BLACKHOLE | none | Trunk PVID only | Only if the switch requires a PVID. No gateway, no DHCP, no access ports |

Untagged frames arriving on a trunk should have nowhere useful to go. They must not land in MGMT or in any other user VLAN. The AP port is the exception: untagged frames there are VLAN 10, on purpose. I will record the firmware behavior in the build log when I test it.

The firewall uplink is a single gigabit trunk. I am not planning a port channel.

## Switch port plan

Eight ports on the GS308EP. PoE is enabled on port 3 only. The U6+ draws at most 9 W, inside the 62 W budget. Status of every row: **planned**.

| Port | Name | Mode | PVID (untagged) | Tagged VLANs | Connects to |
| --- | --- | --- | --- | --- | --- |
| 1 | firewall | trunk | 999 only if a PVID is required; otherwise no user VLAN | 10, 20, 30, 40, 50 | I350 port 2 on the M720q |
| 2 | proxmox | trunk | 999 only if a PVID is required; otherwise no user VLAN | 10, 40 | Onboard NIC on the OptiPlex |
| 3 | ap | hybrid | 10 | 20, 30, 50 | U6+, PoE on. VLAN 10 untagged for adoption and management |
| 4 | mgmt-spare | access | 10 | none | Left unplugged. An emergency laptop can go here |
| 5 | trusted-1 | access | 20 | none | My laptop while I am working on the network |
| 6 | iot-1 | access | 30 | none | An IoT device, once I have one on this network |
| 7 | lab-1 | access | 40 | none | A physical test device. Virtual lab machines are tagged 40 on the host and do not need this port |
| 8 | spare | access | 40 | none | Spare |

The Raspberry Pi, added after version 1, needs a VLAN 10 access port. Which switch port it uses is still open. Port 4 is the current spare management port, and port 8 is a spare.

At install I also remove VLAN 1 from the member list of all eight ports, after management has moved to VLAN 10. If the firmware refuses, I will write down exactly what it did and keep user traffic on the VLANs above.

During the firmware 2.0.0.11 management-VLAN change, I stay on a VLAN 1 port until VLAN 10 management is verified. That VLAN 1 port is temporary.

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
| UniFi OS Server UI | 10.10.10.5 | TCP 11143 |
| Homepage dashboard (after version 1) | 10.10.10.6 | TCP 3000 |
| Dashboard VM SSH (after version 1) | 10.10.10.6 | TCP 22 |
| Raspberry Pi SSH (after version 1) | 10.10.10.7 | TCP 22 |
| Troubleshooting | 10.10.10.0/24 | ICMP echo |

The GS308EP management page is the local web UI. I will confirm whether that firmware is HTTP on TCP 80 or HTTPS, and I will update this row if the port differs. Plain HTTP stays acceptable only while VLAN 10 is reachable from TRUSTED and from nowhere else. Ubiquiti documents TCP 11143 as the UniFi OS Server web UI. I will confirm that port at install. Devices inform to the controller on TCP 8080 on VLAN 10. That traffic stays on MGMT and does not cross OPNsense.

The access point at `10.10.10.4` is managed through UniFi OS Server. Both sit on VLAN 10, so that traffic does not cross OPNsense. ICMP to the subnet covers a reachability check.

The rescue interface allows the OPNsense UI from a laptop on that subnet only. It is not a path into the other VLANs.

I will change the default passwords on Proxmox, OPNsense, the switch, and UniFi OS Server during install. Passwords stay out of this repo.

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
3. Pass IPv4 from `10.10.10.2` and from `10.10.10.5` to public destinations, for Proxmox and UniFi OS Server updates. The firewall's own update checks are allowed the same way. The access point takes its firmware from UniFi OS Server, so `10.10.10.4` has no public pass of its own.
4. Deny and log. Hosts on MGMT do not open connections to TRUSTED, IOT, LAB, GUEST, or GAMES.

**WAN (toward the ISP)**

1. Deny inbound connections. No port forwards in version 1.
2. Keep stateful replies for sessions the network started.
3. Keep blocking inbound traffic sourced from private and bogon ranges. The WAN address may be public, or a CGNAT address in `100.64.0.0/10`. Remote access is Tailscale, not an open port.
4. When the handoff is Starlink, the static route to `192.168.100.1` uses the WAN gateway from that install. That address is the dish. It is not a lab network.

Outbound NAT on WAN covers the update path from MGMT and the internet path from TRUSTED, IOT, LAB, and GUEST. It will also cover GAMES when that VLAN is added.

The dashboard VM and the Raspberry Pi will need DNS and internet access for installation and updates. I will add narrow rules for `10.10.10.6` and `10.10.10.7` when I build the dashboard, above the MGMT deny rule. Their connections within VLAN 10 to Proxmox, OPNsense, and UniFi OS Server do not cross OPNsense.

**GAMES (VLAN 60), added in the final phase**

The same rule order as IOT, LAB, and GUEST applies: the gateway's own ICMP, DNS, NTP, and DHCP, then a reject for all private networks, then the public internet, then deny. Block VLAN 60 from the rescue subnet and from every other internal network as well. Router-initiated or Tailscale administration of Crafty Controller is still to be designed; see [games.md](games.md).

I will log the inter-VLAN denies so a later SIEM has something to collect. I am not planning to log every internet flow in version 1.

### Policy matrix

Rows are the source network. "Same subnet" is switched traffic that does not cross OPNsense.

| From \ To | MGMT | TRUSTED | IOT | LAB | GUEST | GAMES (later) | WAN |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MGMT | same subnet | deny | deny | deny | deny | deny | updates from the host, UniFi OS Server, and the firewall; dashboard and Pi after version 1 |
| TRUSTED | admin ports | same subnet | deny | deny | deny | deny | allow |
| IOT | deny | deny | same subnet | deny | deny | deny | allow |
| LAB | deny | deny | deny | same subnet | deny | deny | allow |
| GUEST | deny | deny | deny | deny | same subnet (see guest isolation) | deny | allow |
| GAMES (later) | deny | deny | deny | deny | deny | same subnet | allow, including the playit.gg agent |
| WAN | deny | deny | deny | deny | deny | deny | — |

TRUSTED may also reach `192.168.100.1` when the Starlink route is installed. That pass is rule 4 on TRUSTED, above the private-range reject. The other VLANs do not get that pass.

## Backups

All Proxmox VMs and containers are backed up nightly to drive A and monthly to offline drive B. Device and application settings are saved after every change. See [backups.md](backups.md).

## Open checks

- At install, confirm the ISP handoff. If it overlaps `10.10.10.0/24` through `10.10.60.0/24`, or the rescue subnet, I will renumber the lab before I install. The WAN address stays out of this repo.
- At install, confirm which Starlink router is in the kit, and which WAN cabling that router needs.
- At install, confirm which I350 ports are the WAN and the trunk, which port is the rescue port, and write the real interface names into the IP plan.
- At install, update the GS308EP firmware first, move management from VLAN 1 to VLAN 10 last while still on a VLAN 1 port and with the rescue port ready, and confirm the firmware behavior for VLAN 1, the trunk PVID, and management traffic outside the management VLAN.
- At install, confirm the U6+ SSID-to-VLAN map, VLAN 10 untagged on switch port 3, and client isolation on the guest SSID.
- At install, update Proxmox first. If the I219-LM hangs under load and TSO is turned off, confirm that setting stays off after a reboot.
- At install, confirm the UniFi OS Server UI port.
- Before the dashboard phase, choose the switch port for the Raspberry Pi and add update access for the dashboard VM and the Pi.
- Before the GAMES phase, set the VLAN 60 addresses and decide how Tailscale reaches Crafty Controller without opening VLAN 60 to other networks.
