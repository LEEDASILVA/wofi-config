# wofi-config

My [Wofi](https://hg.sr.ht/~scoopta/wofi) setup for [Hyprland](https://hyprland.org): a small, dark, centered launcher with app icons and fuzzy search.

## Keys

| Keys                | Action    |
| ------------------- | --------- |
| `Down` / `Ctrl + J` | Move down |
| `Up` / `Ctrl + K`   | Move up   |
| `Return`            | Select    |
| `Escape`            | Close     |

## Requirements

On Arch:

```sh
sudo pacman -S wofi ttf-jetbrains-mono-nerd kitty
```

`kitty` is used to open terminal apps. To use another terminal, change `term` in `config`.

## Install

Back up any existing `~/.config/wofi` first, then:

```sh
git clone https://github.com/LEEDASILVA/wofi-config.git ~/.config/wofi
wofi --show drun
```

My Hyprland config, [hypr-config](https://github.com/LEEDASILVA/hypr-config), opens it with `SUPER + D`. It also uses Wofi for the clipboard history, keybind list and power menu.

## Files

- `config`: size, position, search and keys
- `style.css`: font and colors

Changes to either file apply the next time Wofi opens.
