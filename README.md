# Pewter Light theme for ARGVUS

ARGVUS Light theme, `pewter-light`, with its Sticky and Float layouts.

## Theme identity

| Field | Value |
| --- | --- |
| Theme ID | `pewter-light` |
| Display name | Pewter Light |
| Mode | `light` |
| Package | `argvus-theme-pewter-light` |
| Wallpaper | `/usr/share/backgrounds/argvus/abstract/light/pewter-light-abstract-light.jxl` |

The theme directory is `src/usr/share/argvus/themes/pewter-light/`:

- `theme.toml`: its name, category, wallpaper and palette.
- `overrides/`: component files for notifications, removable devices, taskbar
  calendar, terminal, TUI, window controls and window mode.
- `appearance.json`: applied when the theme is switched on. It sets square
  corners, a 2px window border and the taskbar at the bottom, and turns off
  blur, transparency and animations. It resets the user's layout and effects
  settings.

## Look

The theme uses the classic Windows 95 look: grey `#C0C0C0` surfaces with navy
`#000080` accents. It is inspired by the Raleigh GTK theme
(https://github.com/thesquash/gtk-theme-raleigh). Only its colour values are used
as a reference; no asset is copied.

## Limits

- The taskbar, launcher, Control Panel and notifications have no 3D bevel.
- Third-party GTK applications stay on Adwaita.

## Working on the theme

```sh
make check     # render every component in both layouts and report errors
make try       # install it as your own theme, then: argvus theme apply pewter-light
make untry     # remove that copy
make validate  # repository and packaging checks
make build     # build the package into build/dist/
make install   # install the package (sudo pacman -U)
```

Git installation reads the theme files from `src/`; `packaging/` is optional and only used to build Arch Linux packages. Publish this repository with its wallpaper. Users can install it with
`argvus theme install https://HOST/USER/argvus-theme-pewter-light.git`,
apply it with `argvus theme apply pewter-light`, and remove it with
`argvus theme uninstall pewter-light`. Installed themes appear in Custom themes.

See [DEVELOPMENT.md](DEVELOPMENT.md) for the build and release details.

## License

GPL-3.0-only. See [LICENSE](LICENSE).
