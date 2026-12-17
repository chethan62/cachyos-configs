# Installed Desktop Environments

_Generated 2026-12-17 on `cachyos` (CachyOS), updated after removal of
Vela, Quickintosh, RediWM, and Cutefish. All sessions are Wayland-only;
no X11 sessions are installed. SDDM autologins into Plasma._

Source of truth: `/usr/share/wayland-sessions/*.desktop`.

## Full desktop environments

| Session (SDDM name) | Session file | Package(s) | Version | Notes |
|---|---|---|---|---|
| Plasma (Wayland) | `plasma.desktop` | `plasma-desktop`, `plasma-workspace` | 6.8.4-1.1 | Current session; SDDM autologin target |
| Plasma Bigscreen | `plasma-bigscreen-wayland.desktop` | `plasma-bigscreen` | 6.8.4-1.1 | KDE TV / 10-foot variant |
| COSMIC | `cosmic.desktop` | `cosmic-session`, `cosmic-comp` | 1.12.0-1.1 | System76 DE (Rust/Smithay) |

## Compositor / WM sessions (not full DEs)

| Session (SDDM name) | Session file | Package(s) | Version | Notes |
|---|---|---|---|---|
| Hyprland | `hyprland.desktop` | `hyprland` | 0.57.2-5 | Tiling Wayland compositor |
| Hyprland (uwsm-managed) | `hyprland-uwsm.desktop` | `hyprland`, `uwsm` | 0.57.2-5 | uwsm systemd-managed variant |

## Verdict (2026-12-17, GTX 1650 Mobile / 16 GB RAM)

- **Best daily driver: KDE Plasma** — most mature Wayland + NVIDIA support, complete settings/widgets/portal integration.
- **Best alternative: COSMIC** — modern, optional tiling; younger ecosystem.
- **Hyprland** — only if you want a tiling workflow and are willing to DIY panel/launcher/settings.
- **Plasma Bigscreen** — TV only.

## Removed 2026-12-17

- **Vela** — `pacman -Rns vela` (0.1.1-1)
- **Cutefish** — manual install, all system files removed (`/usr/bin/cutefish-*`, `/usr/lib/libcutefish-*`, `/usr/libexec/*cutefish*`, `/usr/share/cutefish`, icons, systemd units, PAM files, `/etc/sudoers.d/opencode-cutefish`)
- **RediWM** — manual install in `/usr/local` (binaries, `/usr/local/share/rediwm`, portals, polkit actions)
- **Quickintosh** — system wrapper/session/PAM files and per-user install in `~/.local` (config backed up to `/tmp/opencode/removed-de-configs-backup-20261217/user-configs.tar.gz`)
