# Minecraft server

**Status:** planned. This is the last step of the roadmap.

## Setup

- [ ] Add VLAN 60 (GAMES), `10.10.60.0/24`, to OPNsense and to the firewall and Proxmox trunks. Block it from every other network.
- [ ] Create a Linux VM on VLAN 60 with 6 GB of RAM, enough for about 5–10 players.
- [ ] Install [Crafty Controller](https://craftycontrol.com) and create a Paper server.
- [ ] Turn on the whitelist, so only friends I add can join.
- [ ] Make a free [playit.gg](https://playit.gg) account and install its agent in the same VM.
- [ ] Add a Minecraft Java tunnel pointing to `127.0.0.1`, port 25565.
- [ ] Join from a phone hotspot to test it, then share the playit.gg address with friends.
- [ ] Add the VM to the nightly [backups](backups.md).

## Access

Only the game port goes through playit.gg. The playit.gg agent connects outbound, so the firewall still needs no inbound port forward. Keep the Crafty Controller web page private and reach it over Tailscale.

VLAN 60 is blocked from every other network. Before this phase I will decide how Tailscale reaches Crafty Controller while keeping that isolation. The tunnel address and credentials stay out of this repo.
