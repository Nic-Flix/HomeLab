# Rack layout

**Status:** planned. The layout fills the 8U DeskPi RackMate T1 Plus. Parts are in [hardware.md](hardware.md).

| Slot, top to bottom | What goes there | How it mounts |
| --- | --- | --- |
| 1–2 | 7.84-inch display, showing the dashboard | Built-in 2U faceplate |
| 3 | 12-port patch panel, 0.5U blank below | Rack screws |
| 4 | NETGEAR GS308EP switch | Etsy faceplate |
| 5 | Lenovo M720q firewall | Etsy faceplate |
| 6 | Raspberry Pi and backup drive A, with open space for airflow | DeskPi DP-0033 SBC shelf: Pi on its standoffs, drive held with Velcro |
| 7 | Dell OptiPlex 7070 server | Etsy faceplate |
| 8 | Surge strip | Rests on the base |

The T1 Plus is 260 mm deep (about 212 mm wide inside), so the roughly 180 mm mini PCs and their rear plugs fit inside. Leave a little space behind the rack for airflow. The access point mounts on the wall or ceiling, not in the rack.

## Cabling

The firewall, the server, and the Raspberry Pi connect to the DP-0034 pass-through patch panel with 3 ft Cat6 cables. Short 6–12 in Cat6 patch cables connect the patch panel to the switch. Starlink connects directly to the firewall WAN port. The rescue port connects directly to a laptop when needed.

The Raspberry Pi connects to the display with micro HDMI for the picture and USB for touch and power. Before installing, I connect the OptiPlex to the small display with a DisplayPort to HDMI adapter for setup only.

Drive A plugs into the OptiPlex and stays there. Drive B stays unplugged and away from the rack except during the monthly backup.

Mount the gear in the layout order, then tie the cables with Velcro. Use #10-32 rack screws.
