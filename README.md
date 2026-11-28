# Jani's Arch Linux — COSMIC Edition

Minimal, fast, cool-and-quiet **Arch Linux + COSMIC** setup.
Same tuned base as the KDE edition — **only the desktop is swapped to COSMIC.**
No KDE Plasma, no SDDM, no Breeze. Everything else (Chrome, TTS audio fix,
auto-cpufreq thermals, DNS, swap, terminals, OpenCode) is identical.

## Philosophy
- **Only what I use.** No bloat, no leftover packages.
- **Cool & quiet:** auto-cpufreq (powersave + turbo never) keeps the i7 cold.
- **Fast:** COSMIC (Rust, Wayland) + zen-friendly base + hardware video encode.
- **Reproducible:** one script rebuilds the whole machine on any laptop.

## Hardware target
- Intel Core i7-8665U (8 threads), Intel UHD 620 (Gen9)
- 16 GB RAM + 16 GB swapfile, NVMe SSD
- Dell laptop (dell-pc platform profile)

## What's inside
| Area | Choice |
|---|---|
| Desktop | COSMIC (cosmic group) + cosmic-greeter |
| Portal | xdg-desktop-portal-cosmic |
| Files / Edit / Term | cosmic-files / cosmic-edit / cosmic-term |
| Terminal (alt) | Alacritty + Kitty (Shift+C/V, 160x45, font 12) |
| Browser | Google Chrome (AUR) + Gemini flags + system titlebar |
| Screenshot | cosmic-screenshot |
| System monitor | btop (TUI) + gnome-system-monitor (GUI) |
| Archive | file-roller |
| Image viewer | gThumb |
| GTK theme/icons | nwg-look + dark + Papirus (Adwaita fallback) |
| Secrets / polkit | gnome-keyring + libsecret + polkit-gnome |
| Audio | PipeWire + ALSA 100% + Auto-Mute OFF (permanent) |
| Firewall | UFW (deny in / allow out) + GUFW gui |
| Thermals | auto-cpufreq (powersave, turbo never) |
| Video | mesa + intel-media-driver + VAAPI (mpv hwdec, Shotcut h264_vaapi) |
| Network | NetworkManager + wifi powersave OFF + Cloudflare/Google DNS |
| AUR helper | yay |
| CLI agent | OpenCode |

## Install (fresh machine)
1. Install Arch base (archinstall, minimal profile) + create user `huzidua`.
2. Boot, connect Wi-Fi.
3. Run:
   ```bash
   curl -fsSL https://raw.githubusercontent.com/Dua1432/arch-minimal-cosmic/refs/heads/main/arch-minimal-cosmic.sh -o setup.sh && sudo bash setup.sh


4. Script reboots into cosmic-greeter → COSMIC.
   
Post-install
. Log in via cosmic-greeter; COSMIC session starts.
. Chrome: Gemini side panel + native titlebar already configured.
. Audio: 100% + Auto-Mute disabled persists across reboots.
. Shotcut: use h264_vaapi (hardware encode) for cool, fast renders.
. Thermals: auto-cpufreq --stats to verify (~40°C idle, fan 0 RPM).


Notes
. No KDE / SDDM / Breeze anywhere; greeter is cosmic-greeter.
. Secrets use gnome-keyring (auto-unlocks via PAM at login).
. polkit-gnome provides GUI auth prompts (gufw etc.).
. GUI monitor (gnome-system-monitor) is optional; remove it and keep btop
. for an even lighter, terminal-only setup.
. Icons default to Papirus; switch to Adwaita in nwg-look if preferred.
. Swap is filesystem-aware (ext4 fallocate / btrfs mkswapfile), idempotent.


License
Personal setup script — use / adapt freely.
