# fcitx5-chewing-fuzzy

A [fcitx5-chewing](https://github.com/fcitx/fcitx5-chewing) variant that exposes extra
[libchewing](https://github.com/chewing/libchewing) options in the fcitx5 settings page that
are not enabled upstream.

This repository only holds the Arch packaging files (`PKGBUILD` + `.SRCINFO`); the patched
source lives in [copy0401/fcitx5-chewing-fuzzy](https://github.com/copy0401/fcitx5-chewing-fuzzy).

## What's different from upstream

The settings page additionally exposes (and by default turns on) the **fuzzy conversion
engine**:

| Option | Default |
|--------|---------|
| **Conversion Engine** | **Fuzzy** (fuzzy prefix-search intelligent phrasing) |
| Disable automatic phrase learning | off |
| Auto-commit preedit threshold | 39 |
| Sort candidates by usage frequency | off |
| Auto-snapshot selected words | off |

Three read-only options are hidden from the settings page because they are pinned to a
fixed value that the user cannot change (fullwidth conversion is owned by the fcitx5
`chttrans` addon, and Esc clearing the whole buffer is the established behavior):
Esc clear all buffers, character form, and fullwidth toggle key.

## Requirements

- A configured fcitx5 with the chewing input method
- `libchewing` (>= 0.13.1; a few upstream options exist only in newer libchewing and are
  skipped because `chewing_config_has_option` does not recognize them in 0.13.1)

## Build & install

From this directory (requires `base-devel`):

```bash
makepkg -si
```

`makepkg` clones the source from `copy0401/fcitx5-chewing-fuzzy` on GitHub, builds it, and
installs the package via `pacman`.

The package is named `fcitx5-chewing-fuzzy` so it does not collide with the stock
`fcitx5-chewing` from the `extra` repo or the AUR `fcitx5-chewing-git`. It depends on
`fcitx5` and `libchewing`, which must be installed.

> `options=('!strip')` is required: makepkg's default `strip` removes the option-name
> string literals that fcitx5 needs to persist the addon configuration.

## Usage

Restart or reload fcitx5, then open the input method settings and select **Chewing**. The
extra options are under the new entries in the Chewing configuration page.

**Ctrl + .** toggles fullwidth / halfwidth (the stock libchewing shift+space toggle is
disabled to avoid conflicting with the fcitx5 `chttrans` addon). This key is
**configurable** in the Chewing settings page (`Fullwidth/Halfwidth toggle key`).

## Files

- `PKGBUILD` – Arch build recipe
- `.SRCINFO` – generated source info required by the AUR

## License

Derived from [fcitx/fcitx5-chewing](https://github.com/fcitx/fcitx5-chewing), licensed
under LGPL-2.1-or-later.
