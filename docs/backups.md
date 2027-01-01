# Backups

**Status:** planned. Backups are part of version 1. The design uses two 2 TB USB hard drives and a monthly routine. There is no RAID and no NAS.

| What | Where it goes | How often |
| --- | --- | --- |
| All Proxmox VMs and containers | Drive A, always plugged into the OptiPlex | Nightly, scheduled in Proxmox as a `vzdump` job |
| The same backups | Drive B, kept unplugged and away from the rack | Monthly, by swapping it in |
| OPNsense, switch, and UniFi OS Server settings | Laptop and drive B | After every change |

OPNsense configuration exports come from System > Configuration > Backups.

## Retention

Proxmox keeps 7 daily and 4 weekly backups, so old backups delete themselves.

## Monthly offline copy

Once a month I swap in drive B, copy the same backups to it, unplug it, and put it away from the rack. Drive A then goes back to the OptiPlex for the nightly job.

## Restore tests

I will restore one VM before calling version 1 finished, and restore one VM from backup every few months after that. An untested backup may not work. I will record the result in the [build log](build-log.md).

New VMs, including the dashboard and Minecraft VMs, are added to the nightly backups when they are created.

## Privacy

Settings files contain secrets. Raw backups, configuration exports, and the dashboard service configuration stay out of this public repo. See [configs-sanitized](../configs-sanitized/README.md).
