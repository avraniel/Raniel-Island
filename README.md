<div align="center">

# Raniel Island

**A customizable desktop island and Control Center for KDE Plasma.**

![Platform](https://img.shields.io/badge/Platform-Wayland-2563EB?style=for-the-badge) ![Technology](https://img.shields.io/badge/Technology-QML-E63946?style=for-the-badge)

[Releases](https://github.com/avraniel/Raniel-Island/releases) · [Issues](https://github.com/avraniel/Raniel-Island/issues)

</div>

---

A customizable desktop island and Control Center for **Arch Linux / KDE Plasma on Wayland**, built with [Quickshell](https://quickshell.org/) and QML. **Version 1.6.11** (release candidate).

## Features

- Collapsed and expanded island with clock (red seconds), media and workspace display.
- Control Center with Wi-Fi, Bluetooth, volume, audio-output selection and shortcuts.
- Appearance & Themes: Blue, Green, Red and Orange in Glass or Solid Black; Pywal16, Dark Smoked and Clear Frosted.
- Media controls, notifications, calendar notes/reminders and system monitoring.
- Optional application dock and volume on-screen display.

Some integrations depend on local hardware, desktop services and optional utilities. TV/HDMI audio is not fixed by this release; audio routing depends on the host PipeWire configuration. Night Light functionality is not guaranteed.

## Install

See [INSTALL.md](INSTALL.md) for prerequisites, Fish-compatible installation and safe rollback. This is an unpackaged Quickshell configuration, not a pacman package.

## Run

```sh
quickshell -p "$HOME/.config/quickshell/dynamic-island"
```

If your Quickshell version expects a file, use `quickshell -p "$HOME/.config/quickshell/dynamic-island/shell.qml"`. Verify with `quickshell --help`.

## Privacy

Calendar notes are stored locally under `~/.local/share/raniel-island/`. The weather/network integration in `shell.qml` calls `http://ip-api.com/json`; this sends your IP address to a third-party service. Review optional integrations before enabling them. No user notes or credentials are included in this source archive.

## Status

Source and archive checks have been performed, but runtime rendering and full functional testing on another machine are **not yet verified**. Please report issues with OS, Quickshell version and relevant logs (remove personal data).

## License

MIT — see [LICENSE](LICENSE).
