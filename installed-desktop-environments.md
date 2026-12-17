# Installed Desktop Environments

_Generated 2026-12-17 on `cachyos` (CachyOS). All sessions are Wayland-only;
no X11 sessions are installed. SDDM autologins into Plasma._

Source of truth: `/usr/share/wayland-sessions/*.desktop`.

## Full desktop environments

| Session (SDDM name) | Session file | Package(s) | Version | Notes |
|---|---|---|---|---|
| Plasma (Wayland) | `plasma.desktop` | `plasma-desktop`, `plasma-workspace` | 6.8.4-1.1 | Current session; SDDM autologin target |
| Plasma Bigscreen | `plasma-bigscreen-wayland.desktop` | `plasma-bigscreen` | 6.8.4-1.1 | KDE TV / 10-foot variant |
| COSMIC | `cosmic.desktop` | `cosmic-session`, `cosmic-comp` | 1.12.0-1.1 | System76 DE (Rust/Smithay) |
| Cutefish (Wayland) | `cutefish-wayland.desktop` | — (manual install) | — | Session scripts in `/usr/bin` not owned by any pacman package |
| Vela | `vela.desktop` | `vela` | 0.1.1-1 | "A modern, fluid and sharp desktop" |

## Compositor / WM sessions (not full DEs)

| Session (SDDM name) | Session file | Package(s) | Version | Notes |
|---|---|---|---|---|
| Hyprland | `hyprland.desktop` | `hyprland` | 0.57.2-5 | Tiling Wayland compositor |
| Hyprland (uwsm-managed) | `hyprland-uwsm.desktop` | `hyprland`, `uwsm` | 0.57.2-5 | uwsm systemd-managed variant |
| RediWM | `rediwm-release-safe.desktop` | — (manual install) | — | `/usr/local/bin/rediwm-session`, custom build |
| Quickintosh | `quickintosh.desktop` | — (per-user install) | — | Wrapper execs `~/.local/bin/start-quickintosh` |

## Verdict (2026-12-17, GTX 1650 Mobile / 16 GB RAM)

- **Best daily driver: KDE Plasma** — most mature Wayland + NVIDIA support, complete settings/widgets/portal integration.
- **Best alternative: COSMIC** — modern, optional tiling; younger ecosystem.
- **Hyprland** — only if you want a tiling workflow and are willing to DIY panel/launcher/settings.
- **Cutefish** — not recommended as daily (manual install, session/compositor reliability issues).
- **Plasma Bigscreen** — TV only. **Vela / Quickintosh / RediWM** — experimental/custom, not daily-ready.
