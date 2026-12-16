What to install on an Arch machine so that everything in the `arch` and
`host-thinkpad` packages works. `install.sh` only links config, so the programs are
up to you.

Do the [README](https://github.com/vchadha/dotfiles#requirements)'s requirements
first.

## Desktop (`arch`)

```sh
sudo pacman -S sway swaybg swayidle swaylock foot waybar mako rofi \
    grim slurp wl-clipboard playerctl python-gobject brightnessctl libpulse \
    pipewire-pulse wireplumber imv pacman-contrib ttf-nerd-fonts-symbols
```

| Package | Needed for |
|---|---|
| `swaybg` | wallpaper |
| `swayidle`, `swaylock` | locking, and turning the screen off when idle |
| `foot` | the default terminal (the ThinkPad uses kitty instead) |
| `grim`, `slurp` | screenshots |
| `wl-clipboard` | copying from tmux |
| `playerctl`, `python-gobject` | Waybar's now-playing text; `playerctl` also runs the play and skip keys |
| `brightnessctl`, `libpulse` | brightness and volume keys |
| `pipewire-pulse`, `wireplumber` | sound |
| `imv` | `slideshow.sh` |
| `pacman-contrib` | `update_mirrors` |
| `ttf-nerd-fonts-symbols` | icons in Waybar and rofi |

## ThinkPad (`host-thinkpad`)

```sh
sudo pacman -S kitty ttf-ibm-plex mpd ncmpcpp zathura zathura-pdf-mupdf upower
```

`ttf-ibm-plex` is kitty's font, `zathura-pdf-mupdf` lets zathura open PDFs, and
`upower` is for `battery_status`.

## From the AUR

The AUR holds community packages that `pacman` can't install.
[The Arch wiki](https://wiki.archlinux.org/title/Arch_User_Repository) explains how
to build them.

| Package | Needed for |
|---|---|
| `powerline-fonts-git` | Inconsolata for Powerline, the text font in Waybar, rofi and mako |
| `qogir-gtk-theme`, `paper-icon-theme`, `vimix-cursors-git` | GTK theme, icons and cursor |
| `candy-icons-git` | rofi's app icons |
| `gotop` | gotop |
| `steam-native-runtime` | `rsteam` |

Steam needs two more things: `xorg-xwayland` from `pacman`, because it's an X11 app,
and the [multilib](https://wiki.archlinux.org/title/Official_repositories#multilib)
repo turned on.

## After installing

- Put some images in `~/Pictures/background`. `slideshow.sh` and `bg_changer.sh`
  need them.
- On the ThinkPad, start mpd now and at every login, or ncmpcpp can't connect:
  `systemctl --user enable --now mpd`
- On any other machine, create `host-<name>/.config/sway/host.conf` in the repo. It
  sets up monitors and input devices.
