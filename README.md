# Mediarium Proxmox LXC Installer

An unofficial, Community Scripts-inspired installer for running [Mediarium](https://mediarium.app/) in an unprivileged Debian LXC on Proxmox VE. It offers a quick automatic path and a separate advanced setup.

**Status: pre-release / controlled testing only.** Static checks (Bash syntax, ShellCheck) are provided, but no live Proxmox + TrueNAS installation has been completed. A green lint run is not proof that the installer works. Test first with a disposable CT ID and keep your current services running.

## What it does

- Creates a Debian 13 unprivileged LXC (nesting and keyctl enabled for Docker).
- Waits for working network/DNS inside the CT, then installs Docker Engine and the Compose plugin from Docker's official Debian repository.
- Automatic mode first triggers NFS mounts configured in `/etc/fstab` (including `x-systemd.automount` entries), then scans active NFS/NFS4 mounts for media shares containing a downloads, movies and TV folder (matched case-insensitively; e.g. `downloads/` or `Downloads/`, `movies/` or `Films/`, `tv-shows/`, `TV Shows/`, `tv/` or `Series/`). If exactly one suitable mount is found, it selects it; if several are found, it asks you to choose the one already used by your *arr/download clients.
- Advanced mode lets you specify the existing mount and the network, storage, resource and permission settings.
- Reuses the selected NFS export on the Proxmox host and bind-mounts it into the LXC at `/data`; it does not create a second mount or edit `/etc/fstab`.
- Deploys Mediarium from `ghcr.io/rdborg/mediarium`. The image tag is asked during install and defaults to the `4.1` minor tag (bug-fix releases only). Check the [Mediarium releases](https://github.com/rdborg/Mediarium/releases) for the current version.
- Preserves the existing media directory structure (`downloads`, `completed`, `intermediate`, `movies`, `tv-shows`, etc.).
- Creates a dedicated `/data/downloads/mediarium` folder so the existing qBittorrent/NZBGet download folders are not shared during migration.
- Tests write access in existing media directories and verifies hardlinks between `/data/downloads/mediarium` and `/data/movies` before deployment.
- Detects an active Proxmox storage that supports `vztmpl` instead of assuming the template storage is named `local`.
- Checks that the chosen IP is not used by the Proxmox host and, if the iputils `arping` is installed, not by another LAN device.
- After install and after update, waits for Mediarium to answer on port 8264 and prints the container log if it does not.
- Removes only the newly created LXC if installation fails after CT creation.
- Provides a menu for status, update, backup, rollback, logs, diagnostics and uninstall. A declined prompt or a failed check returns to the menu.

## Requirements

- Proxmox VE host with root shell access and an active bridge (normally `vmbr0`).
- Internet access from the Proxmox host and the LXC.
- Active TrueNAS NFS service and an export reachable from the Proxmox host, already mounted on the host.
- NFS ACL/permissions allowing the mapped unprivileged-container UID/GID to read and write.
- An available CT ID, IP address and Proxmox storage for a root disk.

## Install

Run this as root in the Proxmox shell (node → **Shell**):

```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/PoPcornKRISs/mediarium-proxmox-installer/main/mediarium-proxmox-installer.sh)"
```

Use `bash -c "$(curl ...)"` as shown, not `curl ... | bash`: the installer asks questions and needs the keyboard on stdin.

Prefer to read the script before running it? Download, inspect, then run:

```bash
curl -fsSL -o mediarium-proxmox-installer.sh https://raw.githubusercontent.com/PoPcornKRISs/mediarium-proxmox-installer/main/mediarium-proxmox-installer.sh
less mediarium-proxmox-installer.sh
bash mediarium-proxmox-installer.sh
```

The menu header shows the installer version. GitHub can serve a cached copy for a few minutes after a change.

Choose **Automatic installation** for the normal migration path. It detects existing NFS mounts with the expected media folders, reuses the existing mount and source, and applies sensible defaults (4 CPU, 4 GB RAM, 24 GB root disk, PUID/PGID `0:0`, Europe/Oslo, image tag `4.1`). It uses the first free CT ID (as suggested by Proxmox) and DHCP, and asks no questions except a final confirmation; if multiple suitable NFS mounts exist, it asks which one your *arr/download clients already use. The installer prints the address and MAC the CT got: give it a fixed IP / DHCP reservation in your router (required if a UniFi VPN policy route targets the CT's IP).

Choose **Advanced installation** to manually set the CT ID, a static IP instead of DHCP, the network, mountpoint, UID/GID, timezone, image tag and LXC resources. Both modes require an already-mounted NFS share and refuse to create a new mount or modify `/etc/fstab`.

The CT console in the Proxmox web UI logs in as root automatically; the CT has no root password and no SSH server. From the host shell you can also use `pct enter <CTID>`.

When the install finishes, open `http://<LXC-IP>:8264`. If the setup wizard asks for a one-time setup code, the installer prints the command to find it (`docker logs mediarium | grep setup_code` inside the CT).

## Important NFS / unprivileged LXC note

This deployment reuses the existing unprivileged-LXC/NFS access pattern verified on the target host. Container root appears as `65534:65534` on the NFS mount and the existing qBittorrent container successfully writes to the media directories. The installer's default PUID/PGID is therefore `0:0` to preserve that tested behavior; the LXC itself remains unprivileged. Do not change PUID/PGID or TrueNAS ACLs without repeating the write and hardlink tests. The script does not modify TrueNAS ACLs.

All media folders are under one `/data` mount so hardlinks can work when the NFS server/export supports them. The installer tests this but cannot guarantee every download client/import workflow.

## Reboots and NFS start order

The CT is set to start on boot. If it starts before the NFS share is mounted on the Proxmox host, the bind mount shows the empty local directory underneath `/mnt/media`, and anything written to `/data` would end up on the Proxmox local disk instead of TrueNAS.

During install you are asked (default: no) whether to make that empty local directory immutable (`chattr +i`). While NFS is mounted nothing changes; if NFS is missing, writes fail instead of filling the local disk. The installer refuses to do this if the local directory is not empty. To undo it, unmount the NFS share, run `chattr -i /mnt/media`, and mount the share again. Also make sure the host mounts the share early at boot (`_netdev`, and `x-systemd.automount` or a mount unit ordered before guests start); the installer does not touch `/etc/fstab`.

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

## Updating, backups and rollback

**Update** backs up the config, then pulls the image for the tag in the Compose file and restarts. With the default `4.1` tag you only receive bug-fix releases of that series. To move to a new series, edit the `image:` line in `/opt/mediarium/docker-compose.yml` inside the CT and run Update. Use an exact tag (for example `4.1.0`) if you want a rollback to bring back exactly that version.

**Backup** stops Mediarium briefly and archives the config directory and the Compose file. It leaves out `config/backups`, where Mediarium keeps its own nightly backups. It does **not** back up media files or downloads, and the archive stays on the Proxmox host, so copy it elsewhere too. Keep independent TrueNAS snapshots/backups.

**Rollback** moves the current config to `/opt/mediarium/config.pre-rollback` inside the CT, restores the selected archive, and puts the previous config back if the restore fails. It restores the config and the Compose file (including the image tag stored in it); it does not roll back media data.

**Uninstall** removes the LXC and its local config. The NFS export and media data are intentionally left untouched. The existing Proxmox NFS mount is not created, modified or removed by this installer.

## Known limitations

- No live Proxmox/TrueNAS integration test has been completed; a human must validate the first run, Docker's runtime UID behavior and Mediarium's setup wizard.
- Docker inside an unprivileged LXC depends on the Proxmox, AppArmor and Docker/runc versions in use. If Mediarium does not start, run Diagnostics and check the container log.
- Automatic discovery requires an existing NFS mount with a downloads, movies and TV folder at its root, using one of the recognized names. For other names, use Advanced mode and type the folder names.
- NFS behavior depends on the server/export configuration. Hardlink support is tested during installation.
- The default image tag is a snapshot in time; check the upstream releases for the current version.
- The installer does not configure UniFi VPN routing or Jellyfin.
- The script uses the Debian 13 template; template availability depends on Proxmox repositories.
- Defaults (IP addresses, export path, folder names) are specific to the author's setup.

## Upstream project

Mediarium is a separate project by rdborg and is licensed under AGPL-3.0. This installer is unofficial and is not affiliated with or endorsed by the Mediarium or Proxmox projects.

- [Mediarium installation docs](https://mediarium.app/docs/install/)
- [Mediarium platform support](https://mediarium.app/docs/platforms/)
- [Mediarium source](https://github.com/rdborg/Mediarium)

## License

This installer repository is licensed under the MIT License. This does not change the license of Mediarium itself.
