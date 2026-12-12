[README (2).md](https://github.com/user-attachments/files/36264961/README.2.md)
<div align="center">

# ✨ MacShell · All of One

### One shell for Hyprland with **14 themes**. Switch between them in a second.

Liquid Glass · living skies · song lyrics on your desktop · macOS, Windows and Android looks · Game Mode and Console Mode

![Hyprland](https://img.shields.io/badge/Hyprland-0.55%2B-58E1FF?style=for-the-badge)
![Quickshell](https://img.shields.io/badge/Quickshell-0.3.x-8A7CFF?style=for-the-badge)
![Qt](https://img.shields.io/badge/Qt-6.5%2B-41CD52?style=for-the-badge)
![Themes](https://img.shields.io/badge/Themes-14-FF6AA2?style=for-the-badge)

<!-- Add a screenshot or GIF here: ![Preview](screenshots/preview.png) -->

</div>

---

## 📖 Contents

- [What is MacShell?](#-what-is-macshell)
- [Themes at a glance](#-themes-at-a-glance)
- [Installation](#-installation)
- [Switching themes and keybinds](#-switching-themes-and-keybinds)
- [Every theme explained](#-every-theme-explained)
- [Features shared by all themes](#-features-shared-by-all-themes)
- [Troubleshooting](#-troubleshooting)
- [Credits and license](#-credits-and-license)

---

## 💡 What is MacShell?

A complete shell that replaces your bar, dock and notification daemon in Hyprland, all inside **one Quickshell process**. It is not a single theme: it ships **14 different looks** (from macOS to Windows XP to Android 17), each with its own settings, and you switch between them with one keypress.

The core is Liquid Glass: glass that refracts and blurs whatever is behind it in real time, and takes its colours from your wallpaper.

---

## 🎨 Themes at a glance

| # | Theme | The idea |
|---|---|---|
| 1 | 🍎 **Classic** | macOS Tahoe style: menu bar and Dock |
| 2 | 🔲 **Omar Glass** | A thin glass frame around the screen |
| 3 | 🎈 **Float Bar** | A small floating bar at the bottom |
| 4 | ⛩️ **Audo Shell** | A long taskbar with a Japanese word |
| 5 | 🎵 **Omar Fizer** | A clock bar on top and song lyrics on the screen |
| 6 | ⬛ **Tacit** | A single notch at the top of the screen |
| 7 | 🌶️ **Cute Chili** | Light, glassy, pastel |
| 8 | 🟦 **Windows XP** | Classic Luna |
| 9 | 🪟 **Y2K wind os** | Windows 7 style |
| 10 | 🪟 **Windows 11** | Centred taskbar and Start menu |
| 11 | 🪨 **Kaijoe** | A floating island coloured by your wallpaper |
| 12 | 🚀 **Apollo** | A glass pill with system stats |
| 13 | 🤖 **Android 17 (Andronium)** | A light bar made of vector shapes |
| 14 | 🌅 **Morning & Evening** | A dock with sky, sea, fire and sakura |

---

## 🚀 Installation

### Requirements

| Needed | Notes |
|---|---|
| **Hyprland 0.55+** | With a **Lua** config (`~/.config/hypr/hyprland.lua`) |
| **Quickshell 0.3.x** | Built with Wayland, Hyprland, Screencopy, Pipewire, UPower and Mpris |
| **Qt 6.5+** | With `qt6-declarative`, `qt6-wayland`, `qt6-shadertools` and `qt6-svg` |
| An icon theme | Papirus or any Qt icon theme |

Optional (if missing, only that feature is disabled): `grim` and `slurp` for screenshots, `wf-recorder` for screen recording, `cliphist` and `wl-clipboard` for the clipboard, `brightnessctl` for brightness, `NetworkManager` and `bluez` for Wi-Fi and Bluetooth, `hyprpicker` for the colour picker, `awww`/`swww` for changing wallpapers, `cava` for audio bars.

### Steps

```bash
# 1) Unpack
cd ~/Downloads
unzip apollo_shell_v5_155.zip
cd MacShell-0.0.5-omar

# 2) First time: installs packages and keybinds, then starts the shell
bash setup.sh

# If the packages are already installed
bash setup.sh --no-deps
```

**Updating to a newer release:**

```bash
cd ~/Downloads && rm -rf apollo_155 && unzip -q apollo_shell_v5_155.zip -d apollo_155 && bash apollo_155/MacShell-0.0.5-omar/install-v5_155.sh
```

**`setup.sh` options:**

| Option | What it does |
|---|---|
| `--no-deps` | Skip installing packages |
| `--no-hypr` | Do not touch your Hyprland config |
| `--no-start` | Do not start the shell at the end |
| `--hypr-file yours.lua` | Use your own Hyprland file and add the MacShell block to it |
| `--light-blur` | Light Hyprland blur for a weak GPU |
| `--opacity` | Make windows opaque except terminals and file managers |

Safety: it backs up `hyprland.lua` before editing, restores the original if the result has an error, and can be run again without duplicating its block.

> ⚠️ The shell **replaces** any other bar, dock or notification daemon. Stop waybar, dunst, mako and swaync before starting it.

---

## ⌨️ Switching themes and keybinds

**Switch theme:** `Settings → Appearance → Shell theme`, or press `Super + P` to cycle through the themes.

| Keybind | Action |
|---|---|
| `Alt + Space` | Launcher of the active theme (or Spotlight) |
| `Super + P` | Next theme |
| `Super + W` | Wallpaper changer |
| `Super + Alt + C` | Clipboard history |
| `Super + .` | Emoji picker |
| `Alt + Tab` | Window switcher |
| `Print` | Screenshot of an area |
| `Shift + Print` | Screenshot of the whole screen |
| `Ctrl + Print` | Screenshot of the active window |
| `Super + O` | Game Mode by hand |
| `Super + G` | Console Mode |
| `Super + Shift + B` | Hyprland blur on / off |
| `Super + Tab` | Audo launcher |
| `Super + ↑` | Control center (Cute Chili) |

If a key clashes with one of yours, `setup.sh` comments out your old line instead of deleting it and tells you its line number.

---

## 🧩 Every theme explained

### 🍎 Classic

The full macOS Tahoe look.

- **Menu bar and Dock** in Liquid Glass that refracts the background in real time.
- **Window previews** when you hover a Dock icon.
- **Spotlight** search, **Control Center**, **Alt+Tab**.
- **Clipboard and emoji** with search.
- **Screenshots and screen recording**, colour picker, Night Shift.
- The Omar-Icons icon theme can be applied to Classic only.

---

### 🔲 Omar Glass

A thin glass frame around the screen, with a **bump** at the bottom centre.

- The bump holds the icons of your open apps and the clock.
- `Alt + Space` grows the bump upwards into a **launcher** (search and app grid).
- Right click an icon → "Keep in Omar dock" to keep it there.
- ⚙️ Needs the `omarglass` layer rule for blur (in `hyprland-omar.lua.txt`, installed by `setup.sh`).

---

### 🎈 Float Bar

A small floating bar at the bottom of the screen.

- Logo, Search pill, open and pinned apps, clock, volume and Wi-Fi.
- Launcher: search plus an app grid. A word that is not an app is **searched on the web**.
- **Power button:** Restart, Shut down, Lock, Caffeine (keep awake) and system search.
- **Wallpaper button:** its icon turns black on a bright wallpaper and glows with the wallpaper's colour.
- **Normal Blur** or **Apple Liquid Glass**, with controls for translucency, corner radius, size and distance.
- Every popup closes with a click anywhere else, or `Esc`.

---

### ⛩️ Audo Shell

A **long** bottom taskbar like Windows 10, but in Liquid Glass.

- The launcher button is a **Japanese word** drawn from shapes (no font to install). It lights up with the wallpaper's colours while the launcher is open.
- A glowing line around the bar in the wallpaper's colour.
- Windows 10 style launcher: a slim rail (menu, Settings, Lock, Power), an alphabetical list, and your pinned apps as tiles.
- The arrow opens the tray and every open window. Volume: click for the sound panel, wheel to change level.
- 12-hour clock, with icon size in the Audo card.
- `Super + Tab` or `qs -c MacShell ipc call audo toggle`.

---

### 🎵 Omar Fizer

A slim glass bar on top with just the clock. The magic is the **song lyrics**.

- **Lyrics of the song that is playing** show big in the middle of the screen, the part already sung lights up, and dots walk along the words.
- Works with any player: Spotify, Firefox, Chrome, mpv, VLC.
- Lyrics come from LRCLIB, NetEase and lyrics.ovh and are cached in `~/.cache/macshell/lyrics`. Arabic songs show in Arabic, English songs in English. Needs internet.
- Hover the bar and it becomes a **control center**: device and microphone volume, Lock, Restart, Log out, Do Not Disturb and Coffee mode. (Restart and Log out ask for a second click.)
- A glowing line in the wallpaper's colour. Bar look: Liquid Glass, Clear glass or wallpaper colour.
- Drag the two ends of the bar to change its length (double-click resets it).
- The launcher drops down out of the bar with `Alt + Space`.

---

### ⬛ Tacit

A **single notch** at the top of the screen, inspired by the Tacit desktop. No heavy icons: just words and thin lines.

- At rest: just the time. While music plays, the album art and a small spectrum appear. A new notification is announced in one line, then goes quiet.
- Hover the notch to open it: the player (art, title, progress, previous / next), a volume line and buttons: Search, Lock, Silent, Coffee, Settings.
- `Alt + Space`: **search** that finds apps, settings and files, **does maths** (type `12*7+3`), and hands anything else to the web.
- **Optional Dock** at the bottom, with its own look separate from the notch: Frost, Liquid Glass or Glass + boxes. Icons grow under the pointer like macOS.
- Open on hover or on click, 12-hour clock, file search.

---

### 🌶️ Cute Chili

A **light, glassy** theme with a thin bar and pastel colours.

- One thin top bar: Wi-Fi and volume, workspace dots and the name in the middle, clock, date and battery.
- **Control center** (click the bar or `Super + ↑`): Wi-Fi and Bluetooth lists, volume and brightness, Focus, quick toggles (Do Not Disturb, night light, keep awake), battery and power profile.
- A dock at the bottom that can hide itself.
- **Its own settings** (right click the desktop, or `Super + right click`): Light / Dark navy / Dark black / Auto, accent colour, wallpaper, glass, dock and bar.
- Settings live in `~/.config/navashell/settings.json`.

---

### 🟦 Windows XP

The classic Luna look in blue and green.

- A full-width blue taskbar and the green **start** button with the flag.
- Quick Launch for pinned apps, and one button per open window (clicking the active one minimises it).
- **Two-column Start menu:** your name on top, apps on the white side, places (My Documents, My Pictures, My Computer, Control Panel…) on the light-blue side, plus All Programs, Log Off and Turn Off Computer.
- **Turn Off Computer** with the dark XP dialog: Stand By, Turn Off, Restart, Cancel.
- Tray, speaker, network and clock, with a Quick Settings panel.
- XP icons and an XP mouse cursor are bundled.

---

### 🪟 Y2K wind os (Windows 7 style)

A **glossy glass** taskbar at the bottom, blurred by Hyprland.

- A round Start orb (use your own picture with `~/.config/macdock/y2k-orb.png`).
- One square glass button per pinned or open app, with **window previews** on hover.
- Click an app to start it, bring it to the front or minimise it. Several windows of one app share a button.
- Drag icons to reorder; right click for windows, pin and close.
- A thin strip at the far right shows the desktop.
- Notifications as **Windows 7 balloons** above the tray, a Windows 7 mouse cursor, a calendar and its own settings.

---

### 🪟 Windows 11

A **centred** taskbar and the Windows 11 Start menu.

- Start button and menu with search, pinned, recommended, all apps and power.
- Click the clock for the **notification centre** (history, Do not disturb, Clear all), with Windows 11 toasts.
- Click an app to start, raise or minimise it; middle click starts a new one.
- **Its own settings window** (right click the bar): dark / light mode, accent colour from the wallpaper, transparency and blur, bar size and position (bottom or top), search box, running dots, grain.
- Windows 11 style right-click menus. Windows 11 icons and an AOSP mouse are bundled.
- Blur comes from Qt itself, so Hyprland blur is not needed.
- "No space around windows" makes windows touch the taskbar.

---

### 🪨 Kaijoe (Pebble)

A single **floating island** (bottom or top): power-button logo, search, clock, network, volume and battery.

- Every colour comes from the wallpaper: dark bar, light power button and containers, icons in the same shade. Or pick a fixed palette (Brown / Blue / Green / Pink / Purple / Orange).
- A **running light** round the edge, a light under the mouse, and a glow under the bar.
- It shrinks to the clock after 2 seconds and opens when the mouse arrives. The clock turns into the workspace dots when you switch workspace.
- Logo menu: your name and picture, favourite apps, wallpapers, lock.
- Launcher, clipboard, wallpaper picker and notifications in the same look.
- Settings pages: Shell, Theme, Bar & Dock, Wallpapers, Wi-Fi, Apps, Account, Notifications, About.
- **Light mode** turns every effect off for a weak PC.
- Settings live in `~/.config/kaijoeshell/settings.json`.

---

### 🚀 Apollo

A floating **glass pill**, by OmarZendy.

- Logo and your name, **GPU / CPU / RAM** usage (numbers animate smoothly and the fill turns orange under heavy load), and the clock.
- The bar **tilts toward your mouse** like a photo brought close, and a soft light follows the pointer.
- Its colour comes from the wallpaper, one of its tones, or your own colour.
- **5 vector logos:** Flower, Pinwheel, Petals, Sparkles, Clover, or your own PNG/SVG icon.
- **Workspaces as a drop of water:** the lit pill drags the dots it passes, knocks away the ones next to it, shakes when it lands, and the whole row sways like a thick liquid.
- Notifications in the same glass, falling leaves, and a launcher (`Alt + Space`) and wallpaper picker (`Super + W`) in the same look.
- Click the logo: it glows and the theme's settings open. The bar can be placed at the bottom.
- Settings live in `~/.config/apolloshell/settings.json`.

---

### 🤖 Android 17 (Andronium)

A **very light** theme with no blur: everything is vector shapes, so nothing is pixelated.

- A bar on top or a dock at the bottom, in **9 shapes** and **6 fills** taken from the wallpaper, with a soft light in a colour you choose.
- **Edit mode:** drag any item along the bar, out onto the desktop, or into the "hidden" tray.
- A four-petal flower logo that blooms on hover (Bloom / Spin / Pulse). Click it for the theme's settings.
- A big desktop clock with tall, stretched digits, with its own place, size and colours.
- **Equalizer** (thin lines or capsules) while music plays.
- **Up to 20 workspaces** in ten styles, and **10 switch animations:** Glide, Bloom, Shutters, Petals, Ripples, Aurora, Equalizer, Iris, Dots and Light split.
- **20 ready-made looks** to choose from.
- **Song lyrics on the desktop** (off by default): rows of 3 or 4 words arrive as they are sung, with animations, Arabic fonts and wallpaper colours, and letters can be written with the song.
- Settings live in `~/.config/androidshell/settings.json`.

---

### 🌅 Morning & Evening

A **glass dock with a living sky.**

- **Nine looks:** Summer and sea, Autumn (falling leaves), Winter (snow), Clouds, Embers (coals and sparks), Fire (logs and flames), Sakura, Yellow flowers and Forest.
- Inside the dock: a sky that follows the time (morning / sunset / night), the sun or moon, clouds and fog, twinkling stars, and a sea with two waves.
- Dock icons: Start, Files, Browser, Terminal, Music, Code and Settings. Open apps sit in a box beside them, plus a box for the song or the weather.
- **A clock in the middle of the desktop:**
  - *Card*: a glass card.
  - *Better clock*: hollow glass digits with the scene (fire, sakura, forest…) showing through them, with Scene size, Blur and Number weight.
- **Clear buttons:** see-through buttons with no colour, in a *Glass* style (curved, blurred) or a *Flat* style (thin edge only).
- Falling leaves, petals and snow show behind buttons and containers.
- **Power screen:** Lock, Shut down, Restart and Log out in glass, sliding in on the side one above the other. The last three need a second click. Open it from the apps menu, or put it on the bar (Settings → Bar → Power button on the bar).
- **Apps menu** in 6×3 pages that slide left and right, with a glass search.
- **Wallpaper picker** with 3D cards, favourites and animated change.
- **Arrange the dock by dragging** (Settings → Layout → Arrange the dock).
- **10 slots** for saving your look (Saved themes). Reset does not erase them.
- Settings window in Dark or Light, bar hiding (Auto / Smart), and the Sunset mouse is bundled.
- Settings live in `~/.config/dayshell/settings.json`.

---

## 🎮 Features shared by all themes

- **Game Mode:** the moment any window goes fullscreen (Minecraft, Steam, Wine…), the shell **switches itself off** completely to save resources and shows a small notice. It comes back a while after the game closes. By hand: `Super + O`.
- **Console Mode (`Super + G`):** a PS4-style home over the desktop: Library (games on this PC), Cloud, Apps and Settings. Opens with a long press of the PS / Xbox button on a pad, and works with a gamepad or the keyboard.
- **Clipboard and emoji**, **screenshots**, **screen recording**, **Alt+Tab** and **Control Center**.
- **Dark / Light** switching for the whole desktop (GTK, Qt and Chrome).

---

## 🛠️ Troubleshooting

| Problem | Fix |
|---|---|
| Glass is flat, no refraction | `qsb` is missing. Install `qt6-shadertools`, then check: `qs -c MacShell log \| grep -i -E "liquid glass\|shader"` |
| Glass does not blur | Enable blur in Hyprland's `decoration` section, and make sure the layer rules are installed: `bash setup.sh --no-deps` |
| No wallpaper in the glass | The wallpaper was not detected. Pick one in the wallpaper picker (`Super + W`) |
| Blank icons | No Qt icon theme. Install Papirus and set it with `qt6ct` |
| No notifications | Another daemon owns them. `systemctl --user disable --now dunst` (or mako / swaync) |
| Keybinds do nothing | Run `bash setup.sh --no-deps` and check the comments in `hyprland.lua` |
| Alt+Tab or Log Out do nothing | Not on Hyprland 0.55+ with a Lua config |
| Shell crashes with `invalid object` | Many windows opening quickly while window capture runs. Turn off **Live window capture** and **Real-time glass** in Settings |
| Shell is slow on a weak machine | `bash setup.sh --light-blur`, use Game Mode, or use the Android 17 theme (no blur) |
| A theme will not open | Themes load at run time: if one has an error, the shell falls back to Classic. The log shows why |
| Lyrics do not appear (Fizer / Android) | They need internet. Play a song and wait a few seconds. They are cached in `~/.cache/macshell/lyrics` |
| Missing Arabic fonts in lyrics | `sudo pacman -S ttf-cairo ttf-tajawal noto-fonts-extra` (names may differ) |
| Morning & Evening settings went back to default | Open Saved themes and Load. Slots are kept in `~/.config/dayshell/slots.json` |

### Logs per theme

```bash
qs -c MacShell log | grep xp        # Windows XP
qs -c MacShell log | grep y2k       # Y2K / Windows 7
qs -c MacShell log | grep win11     # Windows 11
qs -c MacShell log | grep pebble    # Kaijoe
qs -c MacShell log | grep apollo    # Apollo
qs -c MacShell log | grep android   # Android 17
qs -c MacShell log | grep nava      # Cute Chili
qs -c MacShell log | grep day       # Morning & Evening
qs -c MacShell log | grep audo      # Audo
```

When reporting a problem, include the log output and your Hyprland and Quickshell versions: `hyprctl version` and `qs --version`.

---

## ⚠️ Attribution notice

This shell and its themes are the work of **OmarZendy**. Please:

- **Do not present this shell as your own work**, or credit it to anyone else.
- **Do not rename it** or republish it under another name.
- Keep this README, the credits below and the developer name in every copy or fork.

If you want to share it, link to the original repository. If you want to change or reuse parts of it, ask the developer first.

---

## 🙏 Credits and license
- Themes, Apollo, Android 17 and Morning & Evening: **OmarZendy**.
- Windows 11 icons (GPL-3.0), AOSP mouse (Apache-2.0), Smooch Sans font (OFL), and emoji data from [gemoji](https://github.com/github/gemoji) (MIT).
> Check the original project's license before publishing, and add a `LICENSE` file to the repo.

<div align="center">

**If you like the project, leave a star ⭐**

</div>
