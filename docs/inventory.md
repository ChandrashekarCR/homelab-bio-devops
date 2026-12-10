# Inventory: nilayam

## Hardware and OS
| | |
|---|---|
| OS / kernel | Ubuntu 22.04.x / 5.15.0-… |
| CPU | 2 cores, 4 threads |
| RAM / swap | 3.6 GiB / 3.6 GiB |
| Disk | 465 GB, one partition, 54% used |

## Listening ports
| Port/proto | Bind address | Process | Started by | Service | Who should reach it |
|---|---|---|---|---|---|
| 22/tcp | 0.0.0.0, [::] | sshd | systemd | SSH | LAN + tailnet (admins) |
| 139,445/tcp | 0.0.0.0 | smbd | systemd | Samba | LAN + tailnet (family) |
| 80/tcp | * | httpd | snap (nextcloud) | Nextcloud | via tailscale serve only? |
| 443/tcp | 100.x tailnet only | tailscaled | systemd | tailscale serve → :80 | tailnet |
| 8096/tcp | 0.0.0.0 | jellyfin | docker (host network) | Jellyfin | LAN + tailnet (family) |
| 53 | 127.0.0.53 | systemd-resolved | systemd | local DNS stub | this machine |
| 41641/udp | 0.0.0.0 | tailscaled | systemd | WireGuard (Tailscale) | internet (encrypted) |
| … | | | | | |

## Memory: top users
| Process | RSS |
|---|---|


