# Changelog

## 0.8.2 - 2026-11-30

- No setup-specific defaults left: the NFS server and export are always read from the existing mount (Advanced mode no longer asks for them), the timezone defaults to the Proxmox host's, and Advanced mode pre-selects the first detected media mount.
- Installer messages and README no longer assume TrueNAS; any NFS server works. The README's NFS note now explains the unprivileged UID mapping in general terms, lists Proxmox VE 9 (or 8 with current `lxc-pve`) as a requirement, and documents the runc `ip_unprivileged_port_start` error.

## 0.8.1 - 2026-11-30

- README and installer messages are now general: removed setup-specific UniFi/VPN instructions.

## 0.8.0 - 2026-11-29

- Automatic mode asks no questions besides the final confirmation: it uses the first free CT ID from Proxmox (`pvesh get /cluster/nextid`) and DHCP.
- Advanced mode suggests the first free CT ID and `dhcp`; type an IP/CIDR to use a static address (the gateway is then asked as before).
- With DHCP, the installer reads the address the CT got and shows it with the MAC address, and reminds you to make a DHCP reservation (needed for a UniFi VPN policy route on the CT's IP). The duplicate-IP check only runs for static addresses.

## 0.7.7 - 2026-11-29

- Enable root autologin on the CT's Proxmox console (`container-getty@1` override), as Community Scripts do. The CT has no root password and no SSH server; use the console or `pct enter <CTID>` from the host.

## 0.7.6 - 2026-11-29

- Recognize the Docker start failure `open sysctl net.ipv4.ip_unprivileged_port_start file: reopen fd 8: permission denied` (newer runc/containerd with the CVE-2025-52881 fix on a Proxmox host with older LXC/AppArmor packages) and tell the user to update the Proxmox host instead of only printing the raw Docker error. Host `pveversion` and `lxc-pve` versions are printed for diagnostics.

## 0.7.5 - 2026-11-29

- Fix `pct create` failing with `tar: /var/lib/lxc/<CTID>/rootfs: Cannot open: Permission denied`. The installer ran with `umask 077`, so the CT rootfs directory was not accessible to the unprivileged ID map. The installer now uses the normal `umask 022`; its own log, state and backup directories are set to `700` explicitly and the state file is still written as `600`.

## 0.7.4 - 2026-11-29

- README: one-line install command (`bash -c "$(curl -fsSL ...)"`), with the download-and-inspect route kept as an alternative.
- Fix the pre-install mount check failing with "not an NFS mount (found autofs nfs)" on shares mounted with `x-systemd.automount`. The autofs and NFS entries are stacked on the same path; the check now triggers the automount and reads only the NFS/NFS4 entry.

## 0.7.3 - 2026-11-29

- Fix automatic discovery never finding any NFS mount: the script sets `IFS=$'\n\t'`, so reading the space-separated `findmnt` output put the whole line into one field and every mount was skipped. The mount-scanning loops now split on spaces.

## 0.7.2 - 2026-11-29

- Automatic discovery now matches media folders case-insensitively and accepts common names: `Downloads`/`download`/`torrents`, `Movies`/`films`, `TV Shows`/`tv`/`series`. Folder names may contain spaces.
- The detected folder names are used everywhere (checks, write/hardlink test, `docker-compose.yml`) and saved in the state file. Nothing on the share is renamed.
- Advanced mode asks for the downloads, movies and TV folder names, pre-filled from what it finds on the mount.
- When no share matches, the diagnostics list the top-level folders of each NFS mount and say if root on the Proxmox host cannot read it (NFS root squash).

## 0.7.1 - 2026-11-29

- Fix automatic discovery for NFS shares configured with `x-systemd.automount`: read NFS targets from `/etc/fstab`, trigger them safely with a timeout, then scan active NFS/NFS4 mounts.
- Correct the diagnostic output formatting and bump the installer version so downloaded builds can be distinguished.

## 0.7.0 - 2026-11-29

- Rework the installer menu into a clearer Community Scripts-inspired layout with separate Automatic and Advanced installation paths.
- Automatic mode scans active NFS/NFS4 mounts and recognizes existing media roots containing `downloads/`, `movies/` and `tv-shows/`.
- Automatically reuses the only matching mount; asks the user to choose when multiple existing media mounts are found.
- Keeps existing *arr apps, downloads and media untouched; Mediarium continues to use its own `downloads/mediarium` folder.
- Automatic mode uses sensible resource and permission defaults, detects the host's default bridge and gateway, and only asks for the CT ID and static LXC IP; Advanced mode retains manual configuration.
- `completed/` and `intermediate/` are now optional for broader *arr migration compatibility; the required media roots are `downloads/`, `movies/` and `tv-shows/`.
- Update README with the migration flow and mount-detection behavior.

## 0.6.0 - 2026-11-29

Fixes from an independent review of 0.5.0. Still pre-release: no live Proxmox + TrueNAS run has been completed.

- Remove `setpriv` from the apt install line. It is part of util-linux and, as far as can be told, not a separate package on Debian 13, so apt would have stopped the first install step. The script never used it.
- Wait for working DNS inside the new CT (up to 60 s) instead of a fixed `sleep 3`.
- Default image is now pinned to the `4.1` minor tag (bug-fix releases only) instead of `latest`; the tag is asked for during install. Use an exact tag such as `4.1.0` for exact rollbacks.
- After install and after update, wait for Mediarium to answer on `/api/version`. A slow start only warns; the CT is kept.
- Duplicate-IP check: only the iputils `arping` is used, exit code 1 means "in use", any other arping error skips the check with a warning instead of blocking the install.
- Optional (asked during install, default no): make the empty local directory under the NFS mountpoint immutable, so nothing can be written to the Proxmox disk if the CT starts before NFS is mounted.
- Menu actions run in their own subshell: declining a prompt or a failed check returns to the menu instead of ending the script, and a failed install still removes only the newly created CT. Ctrl+C stops the running action, not the menu.
- Backup leaves out `config/backups` (Mediarium's own nightly zips) so archives no longer contain each other.
- Rollback moves the current config to `config.pre-rollback` before restoring, restores it if the extract fails, and keeps Mediarium's own nightly backups.
- `DEBIAN_FRONTEND=noninteractive` for apt; Docker log options are quoted in the generated Compose file.
- The installer prints how to find the one-time setup code for the setup wizard.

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
