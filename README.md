# wezterm-config

Cross-platform WezTerm config for Windows, macOS, and Linux.

## File
- `.wezterm.lua`: auto-detects platform and applies platform-specific defaults.

## Notes
- On Windows it defaults to launching `wsl.exe`.
- On macOS/Linux it starts a login shell.
- Optional wallpaper is loaded from `~/Pictures/wallpaper.png` if present.
