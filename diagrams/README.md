# Diagrams

**Status:** planned. The topology drawing is the Mermaid diagram in the [README](../README.md). The rack layout is a table in [docs/rack-layout.md](../docs/rack-layout.md). A rack diagram export goes in this folder too. I have not exported a separate file yet.

When I export a topology, it goes in this folder as SVG or PNG.

- Name files by subject and version, for example `v1-topology.svg` or `v1-rack-layout.svg`.
- Update the README link if an export becomes the picture I want people to see. Until then, the Mermaid diagram stays the source.
- Crop or redact before committing. An export should not show a public IP, the ISP WAN address, a serial number, a service tag, a MAC address, a password, an API key, an account name, or personal location or schedule details.

Screenshots of the OPNsense, Proxmox, switch, Homepage, or Crafty Controller UI belong here only after that same check. Raw configuration backups do not belong here. Those rules are in [configs-sanitized/README.md](../configs-sanitized/README.md).
