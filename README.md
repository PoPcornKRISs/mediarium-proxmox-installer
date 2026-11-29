# Mediarium Proxmox LXC Installer

An unofficial, Community Scripts-inspired installer for running [Mediarium](https://mediarium.app/) in an unprivileged Debian LXC on Proxmox VE.

**Status: pre-release / controlled testing only.** Static CI checks are provided, but no live Proxmox + TrueNAS installation has been completed. Do not treat a green lint run as proof that the installer is production-ready. Test first with a disposable CT ID and retain current services.

## What it does

- Creates a Debian 13 unprivileged LXC.
- Installs Docker Engine and the Compose plugin from Docker's official Debian repository.
- Reuses an already-mounted TrueNAS NFS export on the Proxmox host (default `/mnt/media`) and bind-mounts it into the LXC at `/data`; it does not create a second mount or edit `/etc/fstab`.
- Deploys Mediarium using the upstream `ghcr.io/rdborg/mediarium:latest` image.
- Preserves the existing media directory structure (`downloads`, `completed`, `intermediate`, `movies`, `tv-shows`, etc.) without creating replacement library folders.
- Creates a dedicated `/data/downloads/mediarium` folder so the existing qBittorrent/NZBGet download folders are not shared during migration.
- Tests write access in existing media directories and verifies hardlinks between `/data/downloads/mediarium` and `/data/movies` before deployment.
- Detects an active Proxmox storage that supports `vztmpl` instead of assuming the template storage is named `local`.
- Attempts duplicate-IP detection and removes only the newly created LXC if installation fails after CT creation.
- Provides a menu for status, update, backup, rollback, logs, diagnostics and uninstall.

## Requirements

- Proxmox VE host with root shell access and an active bridge (normally `vmbr0`).
- Internet access from the Proxmox host and the LXC.
- Active TrueNAS NFS service and an export reachable from the Proxmox host.
- NFS ACL/permissions allowing the mapped unprivileged-container UID/GID to read and write.
- An available CT ID, IP address and Proxmox storage for a root disk.

## Install

Download first, inspect the script, then run it as root on the Proxmox node:

```bash
curl -fL -o mediarium-proxmox-installer.sh https://raw.githubusercontent.com/PoPcornKRISs/mediarium-proxmox-installer/main/mediarium-proxmox-installer.sh
less mediarium-proxmox-installer.sh
bash mediarium-proxmox-installer.sh
```

The menu asks for the CT ID, network, NFS export, UID/GID, timezone and LXC resources. Mediarium gets its own download subfolder at `/data/downloads/mediarium`; this avoids sharing the active download-client folder while you migrate. For the tested TrueNAS setup, defaults are `192.168.1.186:/mnt/Vault/Media` mounted at `/mnt/media`. The installer refuses to proceed unless that exact NFS source is already mounted. It does not add an NFS entry to `/etc/fstab`.

## Important NFS / unprivileged LXC note

This deployment reuses the existing unprivileged-LXC/NFS access pattern verified on the target host. Container root appears as `65534:65534` on the NFS mount and the existing qBittorrent container successfully writes to the media directories. The installer's default PUID/PGID is therefore `0:0` to preserve that tested behavior; the LXC itself remains unprivileged. Do not change PUID/PGID or TrueNAS ACLs without repeating the write and hardlink tests. The script does not modify TrueNAS ACLs.

All media folders are under one `/data` mount so hardlinks can work when the NFS server/export supports them. The installer tests this but cannot guarantee every download client/import workflow.

## Networking / VPN

The installer does **not** change UniFi routing, VPN policies, firewall rules or port forwarding. Configure your UniFi policy route for the LXC IP separately. Keep a direct LAN route to TrueNAS so NFS traffic does not get sent into the VPN. The web UI is HTTP on TCP 8264; do not expose it directly to the public internet.

Torrent peer port: TCP/UDP 58264. The upstream documentation notes that it is optional and is not used while Mediarium's built-in VPN is connected.

## Paths and ports

| Purpose | Location |
|---|---|
| Web UI | `http://<LXC-IP>:8264` |
| Mediarium config | `/opt/mediarium/config` inside LXC |
| Compose file | `/opt/mediarium/docker-compose.yml` inside LXC |
| NFS media root | `/data` inside LXC |
| Downloads | `/data/downloads/mediarium` |
| Movies | `/data/movies` |
| TV | `/data/tv-shows` |
| Torrent peers | TCP/UDP 58264 |

## Backups and rollback

The menu's backup covers Mediarium's config directory and Compose file. It does **not** back up media files or downloads. Keep independent TrueNAS snapshots/backups. Rollback restores the saved config and Compose file; it does not roll back media data.

Uninstall removes the LXC and its local config. The NFS export and media data are intentionally left untouched. The existing Proxmox NFS mount is not created, modified or removed by this installer.

## Known limitations

- No live Proxmox/TrueNAS integration test has been completed; a human must validate the first run, Docker's runtime UID behavior and Mediarium's setup wizard.
- The installer expects the existing `/mnt/media` NFS mount and the current directory names; it will stop if the mount source differs.
- NFS behavior depends on the server/export configuration. Hardlink support is tested during installation.
- The installer does not configure UniFi VPN routing or Jellyfin.
- The script currently uses the Debian 13 template when available; template availability depends on Proxmox repositories.
- Updating the `:latest` image follows upstream Mediarium releases. Consider pinning a version tag for stricter change control.

## Upstream project

Mediarium is a separate project by rdborg and is licensed under AGPL-3.0. This installer is unofficial and is not affiliated with or endorsed by the Mediarium or Proxmox projects.

- [Mediarium installation docs](https://mediarium.app/docs/install/)
- [Mediarium platform support](https://mediarium.app/docs/platforms/)
- [Mediarium source](https://github.com/rdborg/Mediarium)

## License

This installer repository is licensed under the MIT License. This does not change the license of Mediarium itself.
