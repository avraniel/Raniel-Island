# Installation (Arch Linux / Fish)

## Requirements

Install Quickshell and Python 3, and run a Wayland desktop. For integrations you may need PipeWire/PulseAudio compatibility (`pactl`), `wpctl`, `brightnessctl`, `bluetoothctl`, `nmcli`, `notify-send`, `pavucontrol`, `spectacle`, and KDE System Settings. Some optional features require other utilities. Python `tkinter` is used by the local note editor. The shell imports Quickshell's MPRIS, Notifications, SystemTray, UPower and Wayland modules.

Check: `quickshell --version`, `python3 --version`, `command -v pactl`. Install any missing components using your distro package manager; package availability varies.

## Install from extracted repository (Fish shell)

Run these commands **from the repository root**:

```fish
set target ~/.config/quickshell/dynamic-island
mkdir -p ~/.config/quickshell
if test -d $target
    set backup "$target.backup."(date +%Y%m%d-%H%M%S)
    cp -a $target $backup
    echo "Backup: $backup"
end
cp -a dynamic-island $target
quickshell -p $target
```

Do not run a second copy while the old island is running; close the existing Quickshell instance first. Avoid `pkill -f quickshell`, which may kill unrelated processes. If your Quickshell CLI requires a QML file rather than directory, use `quickshell -p $target/shell.qml`.

## Restore

Stop the newly launched instance. Move the installed `dynamic-island` folder aside and restore the backup folder printed during installation. Your calendar data under `~/.local/share/raniel-island/` is separate; do not delete it during rollback.

## Known limitations

This is a KDE/Arch-oriented configuration, not a tested universal installer. HDMI TV audio must be configured at the OS level. Theme visuals and all hardware integrations require testing on your own desktop.
