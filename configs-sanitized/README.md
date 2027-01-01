# Sanitized configs

**Status:** planned. This folder is empty on purpose. I have nothing to export until the lab is installed.

Configs that land here have been read by hand and stripped of secrets. The raw backup stays on the device, or in a local folder that git ignores.

## What I will commit here

- A scrubbed copy of a firewall rule list, a switch VLAN table, or a Proxmox `/etc/network/interfaces` file.
- Names that do **not** match the backup patterns in `.gitignore`. OPNsense auto-backups named `config-*.xml` are ignored on purpose. A reviewed copy can be called something like `opnsense-vlan-interfaces.xml`.

## What stays out

- Homepage service configuration files. They hold the credentials the dashboard uses to read Proxmox, OPNsense, and UniFi OS Server.
- Proxmox VM backups, switch and UniFi OS Server settings exports, and playit.gg agent credentials.
- Personal location and schedule details.
- Raw `config.xml` and `config-*.xml` backups. They contain password hashes, certificates, and shared secrets.
- Private keys (`*.key`, `*.pem`, `*.pfx`, `*.p12`), `.env` files, API tokens, wireless passphrases, RADIUS secrets, and SNMP communities.
- Password hashes, even if they look scrambled.
- Public IP addresses, dynamic DNS names, the ISP WAN address, and the ISP gateway. The lab prefixes in [docs/ip-plan.md](../docs/ip-plan.md) are fine to keep.
- Serial numbers, service tags, asset tags, and MAC addresses.
- Usernames that are email addresses.

## Before I commit a file

1. Copy the config to a scratch directory outside this repo.
2. Replace secrets and identifying values with `<redacted>`, or with a role name such as `<mgmt-host>`.
3. Search the text for `password`, `secret`, `community`, `key`, `@`, and IPv4 addresses. Lab addresses in `10.10.10.0/24`, `10.10.20.0/24`, `10.10.30.0/24`, `10.10.40.0/24`, `10.10.50.0/24`, `10.10.60.0/24`, and the rescue subnet `10.10.99.0/24` may stay. Anything else gets a second look.
4. Read the file through once more.
5. Copy it into this folder under a name that `.gitignore` will not skip, then commit that copy.

If I am unsure about a line, I leave it out.
