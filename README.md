# 🌌 Jani's Arch Linux — COSMIC Edition

> **Minimal. Fast. Cool-and-quiet.** A fully reproducible Arch Linux + COSMIC desktop setup, built for daily creative work (video editing, TTS, YouTube) on modest hardware.

---

## ✨ Overview

This is the **COSMIC-flavoured sibling** of the [KDE edition](https://github.com/Dua1432/arch-minimal-setup).  
Same tuned base, same workflow, same scripts — **only the desktop environment is swapped to COSMIC.**

- ❌ No KDE Plasma
- ❌ No SDDM
- ❌ No Breeze
- ✅ Pure COSMIC (Rust + Wayland)
- ✅ Everything else identical (Chrome, TTS audio fix, auto-cpufreq thermals, DNS, swap, terminals, OpenCode)

---

## 🎯 Philosophy

| Principle | Meaning |
|-----------|---------|
| **Only what I use** | No bloat, no leftover packages, no "just in case" installs |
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
| **Desktop** | COSMIC (`cosmic` group) + `cosmic-greeter` |
| **Portal** | `xdg-desktop-portal` + `xdg-desktop-portal-cosmic` |
| **Files / Editor / Terminal** | `cosmic-files` / `cosmic-edit` / `cosmic-term` (via group) |
| **Alternate Terminals** | Alacritty + Kitty (Shift+C/V, 160×45, font 12) |
| **Browser** | Google Chrome (AUR) + Gemini flags + system titlebar |
| **Screenshot** | `cosmic-screenshot` (via group) |
| **System Monitor** | `btop` (TUI) |
| **Archive** | `file-roller` |
| **Image Viewer** | `gThumb` |
| **File Manager Backends** | `gvfs`, `gvfs-mtp`, `tumbler`, `ffmpegthumbnailer` |
| **GTK Theme / Icons** | `nwg-look` + dark + Papirus (Adwaita fallback) |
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

---

> **⚠️ Important:** Run `bash setup.sh` (NOT `sudo bash setup.sh`). The script uses `sudo` internally where needed. Running it as root will break `makepkg` (yay install) and user-level configs.

---

## 📝 The script will:

. Update the system
. Install COSMIC + all utilities
. Configure thermals, audio, firewall, DNS, swap, Chrome, terminals
. Reboot automatically into cosmic-greeter

---

## 📝 Customization Notes
* **Username:** The script targets the user `huzidua` for group permissions and config paths (`~/.config/`). If you use a different username, replace `huzidua` in `setup.sh` before running.
* **Terminal Copy/Paste Shortcuts:** Both **Alacritty** (`~/.config/alacritty/alacritty.toml`) and **Kitty** (`~/.config/kitty/kitty.conf`) are configured to use `Shift + C` for Copy and `Shift + V` for Paste. If you prefer standard `Ctrl + Shift + C/V` shortcuts, simply edit those two config files after installation.
* **CPU Turbo:** `auto-cpufreq` sets `turbo = never` on both battery and charger to keep temperatures low. You can change `turbo = auto` under `[charger]` in `/etc/auto-cpufreq.conf` if you want maximum boost clocks while plugged in.

---

## 📝 Post-Install

1. Log in via cosmic-greeter → COSMIC session starts.
2. Chrome: Gemini side panel + native titlebar already configured.
3. Audio: 100% volume + Auto-Mute disabled — persists across reboots.
4. Shotcut: Use h264_vaapi (hardware encode) for cool, fast renders.
5. Thermals: Verify with auto-cpufreq --stats (expect ~40 °C idle, fan 0 RPM).

---

## 📝 Notes

. No KDE / SDDM / Breeze anywhere — greeter is cosmic-greeter.
. Secrets use gnome-keyring (auto-unlocks via PAM at login).
. polkit-gnome provides GUI auth prompts (GUFW, etc.).
. Icons default to Papirus; switch to Adwaita in nwg-look if preferred.
. Swap is filesystem-aware (ext4 fallocate / btrfs mkswapfile) and idempotent.
. turbo = never in auto-cpufreq.conf — intentional choice for cool, quiet operation. Accept slightly longer render times in exchange for silence and thermals.


📄 License

Personal setup script — use / adapt freely.
