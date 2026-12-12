# rustyfiles-git (PKGBUILD)

Arch Linux package for [rustyfiles](https://github.com/gelenmedya/rustyfiles): an **experimental** Linux build, tested on Hyprland (Wayland).

The AUR is not accepting new accounts at the moment, so this package lives here until it can be published there.

## Install

```sh
git clone https://github.com/sammyyakk/rustyfiles-aur
cd rustyfiles-aur
makepkg -si
```

## What it builds

rustyfiles' upstream `main` does not build a Linux app yet. Until it does, this package builds the Linux port branch from [gelenmedya/rustyfiles#1910](https://github.com/gelenmedya/rustyfiles/pull/1910), plus two temporary patches:

- `0001-unix-clean-path.patch`: without it, every folder opens as "not found". Upstream PR: [#2096](https://github.com/gelenmedya/rustyfiles/pull/2096).
- `0002-wayland-app-id.patch`: sets the Wayland app_id `com.rustyfiles.linux`, so Hyprland window rules and bar icons can match the window. Suggested upstream on #1910.

Each patch is removed once its fix is merged upstream.

## Hyprland

```ini
windowrule = match:class com\.rustyfiles\.linux, float on
bind = SUPER, E, exec, rustyfiles
```
