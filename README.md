# 🌌 Jani's Arch Linux — FULL COSMIC Edition

> **Complete. Fast. Cool-and-quiet.** A fully reproducible Arch Linux + COSMIC desktop setup, built for daily creative work (video editing, TTS, YouTube) on modest hardware. Installs the **complete COSMIC desktop** (all 30 group components) so nothing is missing after install — no half-desktop surprises, no missing backends.

---

## ✨ Overview

This is the **COSMIC-flavoured sibling** of the [KDE edition](https://github.com/Dua1432/arch-minimal-setup).  
Same tuned base, same workflow, same scripts — **only the desktop environment is swapped to FULL COSMIC.**

- ❌ No KDE Plasma
- ❌ No SDDM
- ❌ No Breeze
- ❌ No GNOME Shell
- ✅ Full COSMIC (Rust + Wayland): compositor, session, settings, files, terminal, text editor, monitor, viewer, player, store, panel, applets, app library, launcher, notifications, OSD, on-screen keyboard, randr, screenshot, workspaces, wallpapers, theme bundles, sound theme, initial setup, greeter, popsicle, portal
- ✅ Everything else identical (Chrome, TTS audio fix, auto-cpufreq thermals, DNS, swap, terminals, OpenCode)

---

## 🎯 Philosophy

| Principle | Meaning |
|-----------|---------|
| **Full COSMIC, zero foreign bloat** | Complete `cosmic` group so no component is missing — but no KDE/GNOME desktop packages anywhere |
| **Cool & quiet** | `auto-cpufreq` (powersave + turbo never) keeps the i7 cold and fan silent |
| **Fast** | COSMIC (Rust, Wayland) + zen kernel + hardware video encode |
| **Reproducible** | One script rebuilds the whole machine on any laptop |

---

## 💻 Hardware Target

- **CPU:** Intel Core i7-8665U (8 threads)
- **GPU:** Intel UHD Graphics 620 (Gen9 / Whiskey Lake GT2)
- **RAM:** 16 GB + 16 GB swapfile
- **Storage:** NVMe SSD
- **Platform:** Dell laptop (`dell-pc` platform profile)

---

## 🧰 What's Inside

| Area | Choice |
|------|--------|
| **Desktop** | FULL `cosmic` group (30 packages) + `cosmic-greeter` |
| **Native Apps (via group)** | `cosmic-files`, `cosmic-text-editor`, `cosmic-terminal`, `cosmic-monitor`, `cosmic-viewer`, `cosmic-player`, `cosmic-store`, `cosmic-app-library`, `cosmic-screenshot`, `cosmic-osk`, `cosmic-initial-setup`, `popsicle` |
| **Native Theming (via group)** | `cosmic-theme-bundles` + `cosmic-sound-theme` + `cosmic-wallpapers` (controlled from COSMIC Settings → Appearance) |
| **Portals** | `xdg-desktop-portal` + `xdg-desktop-portal-cosmic` + `xdg-desktop-portal-gtk` (GTK fallback) |
| **GTK Settings Sync** | `dconf` — lets COSMIC Settings apply appearance to third-party GTK apps |
| **Fonts** | `noto-fonts` (dependency) + `noto-fonts-emoji` (full emoji coverage, no boxes) |
| **Alternate Terminals** | Alacritty + Kitty (Shift+C/V, 160×45, font 12) |
| **Browser** | Google Chrome (AUR) + Gemini flags + system titlebar |
| **Extra Utilities** | `btop` (TUI monitor), `file-roller`, `gThumb`, `gvfs`, `gvfs-mtp`, `tumbler`, `ffmpegthumbnailer` |
| **GTK Polish (GTK apps only)** | `nwg-look` + dark scheme + Papirus icons (Adwaita fallback). Does NOT touch native COSMIC apps |
| **Media Production** | Shotcut (`h264_vaapi` hardware encode) + Audacity (macros workflow) |
| **Secrets / Polkit** | `gnome-keyring` + `libsecret` + `polkit-gnome` |
| **Audio** | PipeWire + ALSA 100% + Auto-Mute OFF (permanent) |
| **Firewall** | UFW (deny in / allow out) + GUFW GUI |
| **Thermals** | `auto-cpufreq` (powersave, turbo never) |
| **Video** | Mesa + `intel-media-driver` + VAAPI (`mpv` hwdec, Shotcut `h264_vaapi`) |
| **Network** | NetworkManager + Wi-Fi powersave OFF + Cloudflare / Google DNS |
| **AUR Helper** | `yay` |
| **CLI Agent** | OpenCode |

---

## 🚀 Installation

### Prerequisites

1. Install Arch Linux base using `archinstall` — choose **Minimal (No DE)** profile.
2. Create user `huzidua` (or edit the script for your username).
3. Boot, connect to Wi-Fi.

### One-Command Setup

```bash
curl -fsSL https://raw.githubusercontent.com/Dua1432/arch-minimal-cosmic/refs/heads/main/arch-minimal-cosmic.sh -o setup.sh && bash setup.sh
```

> **⚠️ Important:** Run `bash setup.sh` (NOT `sudo bash setup.sh`). The script uses `sudo` internally where needed. Running it as root will break `makepkg` (yay install) and user-level configs.

---

## 📝 The Script Will

1. Update the system.
2. Install FULL COSMIC (complete group) + all utilities + Audacity.
3. Configure thermals, audio, firewall, DNS, swap, Chrome, terminals.
4. Set GTK-app defaults (dark + Papirus) via dconf-backed gsettings.
5. Reboot automatically into cosmic-greeter.

---

## 📝 Customization Notes

- **Username:** The script targets the user `huzidua` for group permissions and config paths (`~/.config/`). If you use a different username, replace `huzidua` in `setup.sh` before running.
- **Terminal Copy/Paste Shortcuts:** Both **Alacritty** (`~/.config/alacritty/alacritty.toml`) and **Kitty** (`~/.config/kitty/kitty.conf`) are configured to use `Shift + C` for Copy and `Shift + V` for Paste. If you prefer standard `Ctrl + Shift + C/V` shortcuts, simply edit those two config files after installation.
- **CPU Turbo:** `auto-cpufreq` sets `turbo = never` on both battery and charger to keep temperatures low. You can change `turbo = auto` under `[charger]` in `/etc/auto-cpufreq.conf` if you want maximum boost clocks while plugged in.
- **COSMIC Look:** Native COSMIC apps/panel are themed from **COSMIC Settings → Appearance** (theme bundles included). The gsettings/Papirus step only styles third-party GTK apps and is completely harmless to the native desktop.

---

## 📝 Post-Install

1. Log in via cosmic-greeter → first-boot `cosmic-initial-setup` wizard → COSMIC session starts.
2. Chrome: Gemini side panel + native titlebar already configured.
3. Audio: 100% volume + Auto-Mute disabled — persists across reboots.
4. Shotcut: use `h264_vaapi` (hardware encode) for cool, fast renders. Audacity ready for macro-based audio cleanup.
5. Thermals: verify with `auto-cpufreq --stats` (expect ~40 °C idle, fan 0 RPM).
6. Apps & themes: use **COSMIC Store** for apps and **Settings → Appearance** for native themes.

---

## 📝 Notes

- No KDE / SDDM / Breeze / GNOME Shell anywhere — greeter is `cosmic-greeter`.
- Secrets use `gnome-keyring` (auto-unlocks via PAM at login).
- `polkit-gnome` provides GUI auth prompts (GUFW, etc.).
- `dconf` is what makes GTK settings persist and lets COSMIC Settings sync appearance to GTK apps.
- Icons for GTK apps default to Papirus; switch in `nwg-look` if preferred. Native COSMIC icons come from the group.
- `noto-fonts-emoji` prevents empty boxes for emojis across apps.
- Swap is filesystem-aware (ext4 fallocate / btrfs mkswapfile) and idempotent.
- `turbo = never` in auto-cpufreq.conf — intentional choice for cool, quiet operation. Accept slightly longer render times in exchange for silence and thermals.

---

## 📄 License

Personal setup script — use / adapt freely.
