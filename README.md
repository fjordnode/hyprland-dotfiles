# Hyprland Dotfiles

Minimal Hyprland desktop setup for CachyOS / Arch Linux with a theme system, app launcher, clipboard manager, and system menu.

![hackerman](themes/hackerman/preview.png)

## Features

- **Hyprland** — split config (env, input, bindings, looknfeel, windows, autostart)
- **17 themes** — one command to switch everything: borders, waybar, kitty, dunst, fuzzel, swayosd, wallpaper
- **Walker + Elephant** — GTK4 app launcher with theme picker (image previews)
- **Yoink** — TUI clipboard manager with image preview via Kitty graphics protocol
- **System menu** — fuzzel-based nested menus for capture, style, setup, install, system actions
- **Screenshot** — grim + slurp → clipboard + file, satty for editing

## Quick Start

```bash
git clone https://github.com/fjordnode/hyprland-dotfiles.git /tmp/hyprland-dotfiles
cd /tmp/hyprland-dotfiles
bash install.sh    # install packages via paru
bash deploy.sh     # deploy configs, scripts, themes, hooks
# Log out → select Hyprland session
```

## Key Bindings

| Key | Action |
|-----|--------|
| Super+Enter | Terminal (kitty) |
| Super+Space | App launcher (walker) |
| Super+W | Close window |
| Super+F | Fullscreen |
| Super+T | Toggle floating |
| Super+C / V / X | Universal copy / paste / cut |
| Super+Shift+V | Clipboard manager (yoink) |
| Super+Alt+Space | System menu |
| Super+Escape | Power menu |
| Print | Screenshot (area → clipboard + file) |
| Super+E | Edit last screenshot (satty) |
| Super+Tab | Next workspace |

## Theme System

```bash
theme-set hackerman       # apply a theme
theme-pick                # interactive picker with previews
theme-bg-next             # cycle wallpapers
theme-current             # show current theme
```

Themes live in `themes/` with `colors.toml` + optional `preview.png` + `backgrounds/`. Templates in `templates/` get rendered into `~/.config/themes/current/` and auto-applied to all apps.

### Available Themes

catppuccin, catppuccin-latte, ethereal, everforest, flexoki-light, gruvbox, hackerman, kanagawa, matte-black, miasma, nord, osaka-jade, ristretto, rose-pine, tokyo-night, vantablack, white

## Structure

```
bin/                  # scripts → ~/.local/bin/
config/
  hypr/               # hyprland split config
  waybar/             # bar config + style
  walker/             # app launcher + themes
  elephant/menus/     # walker data providers (theme picker)
  kitty/              # terminal config
  dunst/              # notification daemon
  fuzzel/             # dmenu launcher
  satty/              # screenshot editor
  yoink/              # clipboard TUI theme
  xremap/             # key remapping
  systemd/user/       # elephant service
  themes/hooks/       # post-theme-set hook
templates/            # theme template files (*.tpl)
themes/               # 17 themes with colors, wallpapers, previews
deploy.sh             # deploy configs to ~/.config/
install.sh            # install packages via paru
```

## Requirements

- CachyOS or Arch Linux with Hyprland
- `paru` AUR helper
- JetBrainsMono Nerd Font

## Credits

Inspired by [Omarchy](https://github.com/basecamp/omarchy) by Basecamp.
