# Dashboard

**Status:** planned, after version 1.

[Homepage](https://gethomepage.dev) runs in Proxmox and collects the numbers. The Raspberry Pi 5 only shows that page full screen on the 7.84-inch display. The display is dark red and black, with a living city, live numbers, and a red ERROR panel.

The theme has only been tested with sample numbers, not on a Raspberry Pi or real hardware.

## Setup

- [ ] Flash Raspberry Pi OS (64-bit, desktop) with Raspberry Pi Imager and turn on SSH.
- [ ] Screw the bare Pi and its cooler to the slot 6 shelf, strap drive A beside it with Velcro, and connect the Pi to the display (micro HDMI for picture, USB for touch and power) and the patch panel.
- [ ] Create a small Linux VM at `10.10.10.6` with Docker, then start Homepage with the theme files.
- [ ] Make view-only credentials for Proxmox, OPNsense, and UniFi OS Server, and add them to the dashboard's service configuration.
- [ ] Give the Raspberry Pi `10.10.10.7`. Set it to open `http://10.10.10.6:3000` full screen at startup, and turn off screen blanking ([Raspberry Pi kiosk guide](https://www.raspberrypi.com/tutorials/how-to-use-a-raspberry-pi-in-kiosk-mode/)).
- [ ] Add the VM to the nightly [backups](backups.md). Keep the dashboard service configuration out of GitHub.
- [ ] Test the red alert: shut down the UniFi OS Server VM for a minute and check that its panel turns red and shows ERROR, then start it again.
