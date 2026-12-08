# Linux workstations

## T14 Gen 5
Maintainer verified Ubuntu and Manjaro KDE Plasma independently boot from internal storage without USB. Plasma 6.8.2 was reported. Preserve both OS installations. Exact partition sizes and bootloader configuration are not yet recorded; do not infer them.

## Other nodes
Ubuntu installed on T14 Gen 1 and Surface Pro; Surface Pro requires external power. Tails and Kali portable media remain planned.

## Validation checklist
- Record `cat /etc/os-release` and `uname -r` on each OS.
- Record sanitized `lsblk` output and boot mode.
- Reboot into each OS without removable media.
- Verify network, storage and peripheral functionality.
- Document recovery media and backups before partition changes.
