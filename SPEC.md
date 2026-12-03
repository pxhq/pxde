# pxDE specification

pxDE is the desktop of [pxOS](https://github.com/pxhq/pxos).

**On hold since 2026-12-03.** Other approaches than Quickshell, KDE and Qt are
being explored. Every point below, "Fixed" included, is suspended until this is
settled; nothing here should be built on in the meantime.

## Principle

KISS, for the method and the product: the simplest option is the default, with as
few files, rules, tools and dependencies as possible, and nothing "just in case".

## Fixed

- Displayed as `pxDE`, written `pxde` in code. Never a binary or package named `px`.
- GitHub organization `pxhq`. CI runs there for now, later on a self-hosted Forgejo.
- Nothing is forked. License: AGPL-3.0-or-later.
- Built with Quickshell.
- Design is the central part of pxDE, and will be iterated on:
  - inspired by Adwaita (color roles, accents, contrast);
  - square corners;
  - Qt only (no GTK, no libadwaita);
  - named design tokens, never hardcoded values.

## Decisions

- 2026-11-29: this spec is `SPEC.md` in its own repository, `pxhq/pxde`.
- 2026-11-29: convergence is the long-term goal (computer, tablet, phone). v1
  ships for computers only and makes no choice that blocks touch. Not settled:
  convergence may be dropped altogether.
- 2026-11-29: windows are arranged in scrolling columns, as in Niri. To be
  confirmed by actual use.
- 2026-11-29: the compositor is Niri.
- 2026-12-03: Niri is the compositor for v1, whatever happens to convergence. The
  question is reopened only if scrolling columns do not work out in actual use.
- 2026-11-29: the first page of the settings changes the password: account
  password and LUKS passphrase at once (see the pxOS specification).
- 2026-11-29: the settings window sits in Niri's scrolling strip like any other
  window, never floating, no exception.
- 2026-11-29: the settings are a single application, one file per page, with a
  fixed list of pages and no plugin system.
- 2026-11-29: pxDE keeps its own settings in a single JSON file in
  `~/.config/pxde/`. A setting that another component already stores is never
  copied there.
- 2026-11-29: settings pages are written by hand in QML with a few shared
  components, not generated from a description.
- 2026-11-29: development happens in public: the `pxde` repository is public
  (replacing the private one).
- 2026-11-29: when a system update is waiting for a reboot, pxDE shows a discreet
  "update ready" indicator. It never interrupts the user or forces a reboot.
- 2026-11-30: pxOS offers at least a terminal, a web browser, a file manager and
  VLC; the full list and the other choices are still open.
- 2026-11-30: the web browser is Firefox, the official Flathub Flatpak (no fork),
  with pxOS settings and custom CSS (to be tested). It uses GTK, so it is an
  exception to "Qt only". Waterfox was considered and dropped the same day: its
  Flatpak has no place for system-provided settings.
- 2026-11-30: applications are KDE/Qt ones, themed with Union, provided that a VM
  test confirms it (Niri, square corners, Dolphin, Konsole and a
  Flatpak application).
- 2026-11-30: the video player is VLC. Its Flathub version cannot use Union, so it
  gets a theme of its own (method to be found).
- 2026-11-30: the file manager is Dolphin, the terminal is Konsole, disk usage is
  Filelight and partitioning is KDE Partition Manager, all native packages.
- 2026-11-30: GNOME applications were considered again and dropped without a test;
  pxDE stays with KDE applications.
- 2026-11-30: application customization (Firefox, VLC) follows these rules:
  - the install script only drops files (settings, CSS) and never modifies the
    application;
  - the theme has as few rules as possible: colors and corners;
  - an automated test checks every new version of Firefox and VLC, with
    screenshots.
- 2026-12-03: Gwenview (images), KWrite (text) and Ark (archives) are native
  packages. PDFs open in Firefox; there is no separate PDF reader. The screenshot
  tool is not decided (Spectacle is in doubt).
