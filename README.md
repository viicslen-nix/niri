<div align="center">

# niri

**The niri desktop as one NixOS module: compositor, portals, settings, rules and keybinds.**

[![niri](https://img.shields.io/badge/WM-niri--unstable-E0A458?style=flat-square)](https://github.com/YaLTeR/niri)
[![niri-flake](https://img.shields.io/badge/built_on-niri--flake-7EBAE4?style=flat-square&logo=nixos&logoColor=white)](https://github.com/sodiboo/niri-flake)
[![Home Manager](https://img.shields.io/badge/Home_Manager-sharedModules-41439A?style=flat-square)](https://github.com/nix-community/home-manager)

</div>

Enable one option and you get the [niri](https://github.com/YaLTeR/niri)
compositor, its portals, and a home-manager config with settings, window rules
and keybinds for every user. The desktop shell (DMS, Noctalia, …) is not part
of it: niri only starts `desktop-shell.target`, and the shell binds itself to
that.

## Use it

```nix
# flake.nix
inputs.niri = {
  url = "github:viicslen-nix/niri";
  inputs.nixpkgs.follows = "nixpkgs";
};
```

```nix
# a NixOS module
{inputs, pkgs, ...}: {
  imports = [inputs.niri.nixosModules.default];

  modules.desktop.niri = {
    enable = true;
    terminal = pkgs.ghostty;  # all optional, see below
    browser = pkgs.firefox;
  };
}
```

The app options (`terminal`, `browser`, `editor`, `fileManager`,
`passwordManager`) take a package or `null`. When `null`, the binds fall back to
home-manager's `modules.functionality.defaults.<name>`, and the bind is skipped
if that is unset too.

## What it sets up

| | |
| --- | --- |
| **Compositor** | `niri-unstable` from niri-flake's overlay |
| **Portals** | Screenshot via wlr, everything else gnome then gtk |
| **Packages** | Adwaita icons, fonts, Qt themes |
| **Settings** | 16px gaps, 4px borders, columns at 30/48/65/95% (default 95%), focus-follows-mouse, screenshots in `~/Pictures/Screenshots/` |
| **Autostart** | gnome-keyring (secrets), `desktop-shell.target` |
| **Rules** | Rounded corners; Ferdium floats right and hides from screencasts; Flameshot and Satty open floating fullscreen |
| **Binds** | Vim-style navigation, wlr-which-key menus for apps, screenshots and recording |

The home-manager half is added through `home-manager.sharedModules`, only when
home-manager is loaded.

## Keybinds

`Mod` is Super; directions are H/J/K/L. On DMS hosts DMS's own binds load
after these and win any key both define, so check
`~/.config/niri/dms/binds.kdl` before picking a new one.

<details>
<summary><b>All keybinds</b></summary>

| Keys | Action |
| --- | --- |
| `Mod+Q` | Close window |
| `Mod+T` | Toggle floating |
| `Mod+F` / `Mod+Shift+F` | Maximize column / fullscreen |
| `Mod+Ctrl+F` / `Mod+Alt+F` | Windowed fullscreen / maximize to edges |
| `Mod+Ctrl+Space` | Toggle tabbed column |
| `Mod+H/J/K/L`, arrows | Focus column / window |
| `Mod+Tab` / `Mod+Shift+Tab` | Focus next / previous |
| `Mod+W` | Menu: focus, column width presets |
| `Mod+Shift+W` | Menu: move column or window |
| `Mod+Z` | Menu: resize |
| `Mod+O` | Hotkey overlay |
| `Mod+1`…`0` / `Mod+Shift+1`…`0` | Focus / move column to workspace |
| `Mod+Ctrl+H/L`, `Mod+Up/Down` | Focus workspace up / down |
| `Mod+Shift+H/J/K/L` | Focus monitor |
| `Mod+Shift+Alt+H/J/K/L` | Move workspace to monitor |
| `Mod+Return` / `Mod+B` / `Mod+E` | Terminal / browser / file manager |
| `Ctrl+Shift+Space` | Password manager quick access |
| `Mod+A` | Menu: app launcher |
| `Mod+Shift+S` | Menu: screenshot (save or clipboard; all, monitor, window, region), Flameshot, Satty |
| `Mod+Ctrl+S` / `Mod+Ctrl+Shift+S` | niri screenshot: window / screen |
| `Mod+Shift+R` | Menu: record monitor or region to `~/Videos/Recordings/`, `q` stops |
| `Mod+Insert` / `Mod+Shift+Insert` / `Mod+Delete` | Dynamic cast: window / monitor / clear |
| `XF86Audio{Play,Prev,Next}` | playerctl |

</details>

## Working on it

```bash
nix fmt            # deadnix, statix, alejandra
nix flake check    # formatting, statix, and an eval of the module (never builds it)
```

Settings live in `config/settings.nix`, rules in `config/rules.nix`, binds in
`config/binds/`. [`docs/context/`](docs/context/README.md) explains why things
are built the way they are.
