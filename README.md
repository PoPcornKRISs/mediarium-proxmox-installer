# Mediarium Proxmox LXC Installer

An unofficial, Community Scripts-inspired installer for running [Mediarium](https://mediarium.app/) in an unprivileged Debian LXC on Proxmox VE. It offers a quick automatic path and a separate advanced setup.

**Status: early release.** The installer has only been tried on a single Proxmox VE + NFS setup. Keep your current services running the first time, and check the result before you rely on it.

## What it does

- Creates a Debian 13 unprivileged LXC (nesting and keyctl enabled for Docker).
- Waits for working network/DNS inside the CT, then installs Docker Engine and the Compose plugin from Docker's official Debian repository.
- Automatic mode first triggers NFS mounts configured in `/etc/fstab` (including `x-systemd.automount` entries), then scans active NFS/NFS4 mounts for media shares containing a downloads, movies and TV folder (matched case-insensitively; e.g. `downloads/` or `Downloads/`, `movies/` or `Films/`, `tv-shows/`, `TV Shows/`, `tv/` or `Series/`). If exactly one suitable mount is found, it selects it; if several are found, it asks you to choose the one already used by your *arr/download clients.
- Advanced mode lets you choose the existing NFS mount, the media folder names, and the network, storage, resource and permission settings. The NFS server and export are always read from the mount itself.
- Reuses the selected NFS export on the Proxmox host and bind-mounts it into the LXC at `/data`; it does not create a second mount or edit `/etc/fstab`.
- Deploys Mediarium from `ghcr.io/rdborg/mediarium`. The image tag is asked during install and defaults to the `4.1` minor tag (bug-fix releases only). Check the [Mediarium releases](https://github.com/rdborg/Mediarium/releases) for the current version.
- Leaves the existing media folders as they are; nothing is moved, renamed or deleted.
- Creates a dedicated `mediarium` folder inside the downloads folder, so Mediarium does not share download folders with other download clients.
- Tests write access in existing media directories and verifies hardlinks between the downloads and movies folders before deployment.
- Detects an active Proxmox storage that supports `vztmpl` instead of assuming the template storage is named `local`.
- Uses DHCP by default. For a static IP (Advanced mode), checks that the address is not used by the Proxmox host and, if the iputils `arping` is installed, not by another LAN device.
- Enables root autologin on the CT console in the Proxmox web UI.
- After install and after update, waits for Mediarium to answer on port 8264 and prints the container log if it does not.
- Removes only the newly created LXC if installation fails after CT creation.
- Provides a menu for status, update, backup, rollback, logs, diagnostics and uninstall. A declined prompt or a failed check returns to the menu.

## Requirements

- Proxmox VE 9 (or Proxmox VE 8 with up-to-date `lxc-pve`; older LXC packages cannot start current Docker containers in an unprivileged LXC), root shell access and an active bridge (normally `vmbr0`).
- Internet access from the Proxmox host and the LXC.
- An NFS export (TrueNAS, Synology, Unraid, a Linux server, ...) already mounted on the Proxmox host, for example through `/etc/fstab`.
- NFS export permissions that let the unprivileged CT write (see the note below).
- A Proxmox storage for the CT's root disk.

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

Choose **Automatic installation** for the normal migration path. It detects existing NFS mounts with the expected media folders, reuses the existing mount and source, and applies sensible defaults (4 CPU, 4 GB RAM, 24 GB root disk, PUID/PGID `0:0`, the Proxmox host's timezone, image tag `4.1`). It uses the first free CT ID (as suggested by Proxmox) and DHCP, and asks no questions except a final confirmation; if multiple suitable NFS mounts exist, it asks which one your *arr/download clients already use. The installer prints the address and MAC the CT got: give it a fixed IP / DHCP reservation in your router so the address does not change.

Choose **Advanced installation** to manually set the CT ID, a static IP instead of DHCP, the network, mountpoint, media folder names, UID/GID, timezone, image tag and LXC resources. Both modes require an already-mounted NFS share and refuse to create a new mount or modify `/etc/fstab`.

The CT console in the Proxmox web UI logs in as root automatically; the CT has no root password and no SSH server. From the host shell you can also use `pct enter <CTID>`.

When the install finishes, open `http://<LXC-IP>:8264`. If the setup wizard asks for a one-time setup code, the installer prints the command to find it (`docker logs mediarium | grep setup_code` inside the CT).

## Important NFS / unprivileged LXC note

The LXC is unprivileged: root inside it (UID 0) is UID 100000 on the Proxmox host, and the NFS server then maps that user according to the export's settings (for example root squash to `nobody`, or a maproot/mapall user). Mediarium runs with PUID/PGID `0:0` by default, which works when your other unprivileged containers already write to the same share as root. Before deploying, the installer tests write access and hardlinks with exactly this identity and stops if they fail. If you change PUID/PGID or the export's permissions, run the installer's checks again. The installer never changes NFS server permissions.

All media folders are under one `/data` mount so hardlinks can work when the NFS server/export supports them. The installer tests this but cannot guarantee every download client/import workflow.

## Reboots and NFS start order

The CT is set to start on boot. If it starts before the NFS share is mounted on the Proxmox host, the bind mount shows the empty local directory underneath the mountpoint (for example `/mnt/media`), and anything written to `/data` would end up on the Proxmox local disk instead of the NFS server.

During install you are asked (default: no) whether to make that empty local directory immutable (`chattr +i`). While NFS is mounted nothing changes; if NFS is missing, writes fail instead of filling the local disk. The installer refuses to do this if the local directory is not empty. To undo it, unmount the NFS share, run `chattr -i` on the mountpoint, and mount the share again. Also make sure the host mounts the share early at boot (`_netdev`, and `x-systemd.automount` or a mount unit ordered before guests start); the installer does not touch `/etc/fstab`.

## Networking

The installer does **not** change router settings, firewall rules or port forwarding. The web UI is HTTP on TCP 8264; do not expose it directly to the public internet.

Torrent peer port: TCP/UDP 58264 (optional, see the upstream documentation).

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

**Backup** stops Mediarium briefly and archives the config directory and the Compose file. It leaves out `config/backups`, where Mediarium keeps its own nightly backups. It does **not** back up media files or downloads, and the archive stays on the Proxmox host, so copy it elsewhere too. Keep independent snapshots/backups of the media on your NFS server.

**Rollback** moves the current config to `/opt/mediarium/config.pre-rollback` inside the CT, restores the selected archive, and puts the previous config back if the restore fails. It restores the config and the Compose file (including the image tag stored in it); it does not roll back media data.

**Uninstall** removes the LXC and its local config. The NFS export and media data are intentionally left untouched. The existing Proxmox NFS mount is not created, modified or removed by this installer.

## Known limitations

- Only tested on a few setups; check the first run and Mediarium's setup wizard yourself.
- Docker inside an unprivileged LXC depends on the Proxmox, AppArmor and Docker/runc versions in use. The error `open sysctl net.ipv4.ip_unprivileged_port_start file: ... permission denied` means the host's LXC packages are too old: update the Proxmox host (Proxmox VE 9 works). For other start problems, run Diagnostics and check the container log.
- Automatic discovery requires an existing NFS mount with a downloads, movies and TV folder at its root, using one of the recognized names. For other names, use Advanced mode and type the folder names.
- NFS behavior depends on the server/export configuration. Hardlink support is tested during installation.
- The default image tag is a snapshot in time; check the upstream releases for the current version.
- The installer does not configure router/firewall settings or media servers such as Jellyfin.
- The script uses the Debian 13 template; template availability depends on Proxmox repositories.

## Upstream project

Mediarium is a separate project by rdborg and is licensed under AGPL-3.0. This installer is unofficial and is not affiliated with or endorsed by the Mediarium or Proxmox projects.

- [Mediarium installation docs](https://mediarium.app/docs/install/)
- [Mediarium platform support](https://mediarium.app/docs/platforms/)
- [Mediarium source](https://github.com/rdborg/Mediarium)

## License

This installer repository is licensed under the MIT License. This does not change the license of Mediarium itself.
