# Snapcast Pi firmware releases

This public repository distributes checksum-verified firmware for the
read-only Snapclient and Sendspin appliances built from the private source
repository.

Download a compressed `*.sdcard.img.xz` for a fresh card, or let an existing
appliance run `fw-download`. Each GitHub Release has stable board-specific
asset names so the appliance can follow the latest release automatically.

Never install an update bundle for one board on the other board.

| Asset target | Hardware |
|---|---|
| `raspberry-pi-zero-2-w` | Raspberry Pi Zero 2 W |
| `orange-pi-zero-2-w` | Orange Pi Zero 2W |

Every release includes SHA-256 files and a small `.env` metadata file. The
firmware verifies the update bundle before writing it to the inactive A/B slot.
