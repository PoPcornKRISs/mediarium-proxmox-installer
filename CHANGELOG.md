# Changelog

## 0.5.0 - 2026-11-29

- Use a dedicated `downloads/mediarium` folder to avoid conflicts with existing qBittorrent/NZBGet downloads during migration.
- Detect an active Proxmox storage supporting `vztmpl` rather than hardcoding template storage `local`.
- Add duplicate-IP checks (local interface plus optional LAN ARP probe).
- Add best-effort cleanup of a newly created LXC if provisioning fails; existing NFS mounts and media are never removed.
- Add Docker JSON log rotation and clarify that the installer remains pre-release pending live testing.


## 0.4.0 - 2026-11-29

- Reuse the existing `/mnt/media` NFS mount from TrueNAS instead of creating a second mount.
- Correct the default export to `/mnt/Vault/Media` and validate the exact NFS source and existing media directories.
- Avoid modifying `/etc/fstab` or creating mount dependency overrides.
- Preserve the existing `downloads`, `completed`, `intermediate`, `movies` and `tv-shows` layout.
- Default Mediarium PUID/PGID to `0:0`, matching the tested unprivileged-LXC NFS identity behavior.
- Run write tests across existing media directories and verify hardlinks between downloads and movies with reliable cleanup.


## 0.3.0 - 2026-11-29

- Tightened validation for IPv4 CIDR, filesystem paths, UID/GID, timezone and LXC resources.
- Improved backup failure handling so the app is restarted when archive creation fails.
- Removed an unused diagnostics assignment.
- Added documentation for NFS ID mapping, UniFi VPN routing, backup scope and known limitations.
- Added ShellCheck / Bash syntax CI.

## 0.2.0

- Initial menu-driven Proxmox LXC installer draft.
