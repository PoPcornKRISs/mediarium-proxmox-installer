# Mediarium Proxmox LXC Installer

An unofficial, Community Scripts-inspired installer for running [Mediarium](https://mediarium.app/) in an unprivileged Debian LXC on Proxmox VE.

**Status: early release / needs real-world testing.** The installer has passed a Bash syntax check, but has not yet been exercised against a live Proxmox + TrueNAS system. Review the script before running it and test on a non-production node first.

## What it does

- Creates a Debian 13 unprivileged LXC.
- Installs Docker Engine and the Compose plugin from Docker's official Debian repository.
- Mounts a TrueNAS NFS export on the Proxmox host and bind-mounts it into the LXC at `/data`.
- Deploys Mediarium using the upstream `ghcr.io/rdborg/mediarium:latest` image.
- Creates `/data/downloads`, `/data/movies` and `/data/tv` when permissions allow.
- Checks write access and hardlink support.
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

The menu asks for the CT ID, network, NFS export, UID/GID, timezone and LXC resources. Defaults are suggestions, not assumptions about your network.

## Important NFS / unprivileged LXC note

With the usual Proxmox UID mapping, container UID 1000 maps to host UID 101000 (and GID 1000 to host GID 101000). Your TrueNAS dataset ACL must allow that mapped identity, or you must configure matching custom ID mapping on Proxmox. Do not solve this by making the dataset world-writable. The script does not modify TrueNAS ACLs.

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
| Downloads | `/data/downloads` |
| Movies | `/data/movies` |
| TV | `/data/tv` |
| Torrent peers | TCP/UDP 58264 |

## Backups and rollback

The menu's backup covers Mediarium's config directory and Compose file. It does **not** back up media files or downloads. Keep independent TrueNAS snapshots/backups. Rollback restores the saved config and Compose file; it does not roll back media data.

Uninstall removes the LXC and its local config. The NFS export and media data are intentionally left untouched. The Proxmox NFS mount and systemd dependency are retained for manual review; remove them yourself only after confirming no other workload uses the mount.

## Known limitations

- No live Proxmox/TrueNAS integration test has been completed.
- The default UID/GID mapping may require TrueNAS ACL changes.
- NFS behavior depends on the server/export configuration.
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
