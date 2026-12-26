# Alba · Niri Desktop Dotfiles

A clean, lightweight Wayland desktop setup built around **Niri**, **Noctalia Shell** and the **Alba Aero** colour scheme — an icy, glassy light palette inspired by early-2010s console UIs.

> **Stack:** CachyOS · Niri · Noctalia Shell · Foot · Fastfetch · Cava

---

## Stack

| Component | Role |
| --- | --- |
| **CachyOS** | Arch-based Linux distribution with performance-optimised packages |
| **Niri** | Scrollable-tiling Wayland compositor |
| **Noctalia Shell** | Desktop shell: bar, launcher, lock screen, notifications, wallpapers and theming |
| **Foot** | Fast, lightweight Wayland terminal with sixel and blur support |
| **Fastfetch** | System information fetch with a sixel Wii logo |
| **Cava** | Console audio visualiser with custom shaders and colour themes |

### Alba Aero palette

| Token | Light | Dark |
| --- | --- | --- |
| Surface | `#eef4f8` | `#101a26` |
| Primary / Ice | `#38bdf8` | `#7dd3fc` |
| Text | `#2c3a4b` | `#dfe8f2` |
| Error | `#d94a64` | `#fb7185` |

The active Noctalia palette is `AlbaAero`, with window focus rings blending from white to ice blue (`#ffffff → #38bdf8`).

---

## Repository layout

```text
dotfiles-alba/
├── README.md
├── .gitignore
├── config/                         # → ~/.config/
│   ├── niri/
│   │   ├── config.kdl              # Main entry point (includes cfg/*)
│   │   ├── noctalia-borders.kdl    # Generated from Noctalia template
│   │   └── cfg/
│   │       ├── animation.kdl
│   │       ├── autostart.kdl
│   │       ├── display.kdl
│   │       ├── input.kdl
│   │       ├── keybinds.kdl
│   │       ├── layout.kdl
│   │       ├── misc.kdl
│   │       └── rules.kdl
│   ├── foot/
│   │   └── foot.ini                # Alba Aero palette, blur, IBM Plex Mono
│   ├── fastfetch/
│   │   ├── config.jsonc            # Sixel config
│   │   ├── wii.png                 # Sixel logo image
│   │   └── logo.txt
│   ├── cava/
│   │   ├── config
│   │   ├── shaders/                # GLSL visualiser shaders
│   │   └── themes/                 # solarized_dark, tricolor
│   └── noctalia/
│       ├── config.toml
│       ├── templates.toml          # Syncs Niri borders with palette
│       ├── templates/
│       │   └── niri-borders.kdl
│       └── palettes/
│           ├── AlbaAero.json       # Active palette
│           ├── RetroAmber.json
│           └── SoftPinkGrey.json
└── local/                          # → ~/.local/
    └── state/
        └── noctalia/
            └── settings.toml       # Noctalia shell settings
```

---

## Installation

Copy the folders into your home directory manually:

```bash
cp -r config/* ~/.config/
mkdir -p ~/.local/state/noctalia
cp local/state/noctalia/settings.toml ~/.local/state/noctalia/
```

Or, if you use [GNU Stow](https://www.gnu.org/software/stow/):

```bash
git clone <your-repo-url> ~/dotfiles-alba
cd ~/dotfiles-alba
stow -t ~ config local
```

### Requirements

- `niri`, `noctalia`, `foot`, `fastfetch`, `cava`
- Fonts: **IBM Plex Mono**, **Open Sans**
- Cursor theme: **Breeze_Snow**
- Qt style: **Kvantum**
- Noctalia plugins used in settings:
  - `h465855hgg/lyrics`
  - `cleboost/asus-fans-controller-ec`
  - `ishan0121/wallpaper-deck`
  - `ashur-d/wallpaper-widget`
  - `ventura/nvidia-gpu` (local plugin)

---

## Notes

- Paths inside `settings.toml`, `keybinds.kdl` and `fastfetch/config.jsonc` reference `/home/ventura`; adjust them to your username and folder layout after cloning.
- Only active configuration files are tracked. Backup files (`*.bak*`), clipboard data, notification history, plugin repositories/caches, usage statistics and runtime state are intentionally excluded.
- No tokens, passwords, credentials, command history or large caches are included in this repository.
