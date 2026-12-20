# AARTHA Realty — Desktop Releases

This public repository hosts the signed desktop installers and update metadata for **AARTHA Realty (Realty Edition)**.
The source code lives in the private `aartha-realty` repository; only release downloads are published here.

## Download

Installers are attached to [GitHub Releases](https://github.com/jaykumargori/aartha-realty-releases/releases/latest) — they are not stored in the `main` branch file tree.

| Platform | Installer |
| --- | --- |
| macOS (Apple Silicon, arm64) | [AARTHA-Realty-macOS-arm64.dmg](https://github.com/jaykumargori/aartha-realty-releases/releases/latest/download/AARTHA-Realty-macOS-arm64.dmg) |
| Windows (x64) | [AARTHA-Realty-Windows-x64.exe](https://github.com/jaykumargori/aartha-realty-releases/releases/latest/download/AARTHA-Realty-Windows-x64.exe) |

Release verification files:

- [update.json](https://github.com/jaykumargori/aartha-realty-releases/releases/latest/download/update.json) — EC P-256 signed update manifest used by the app's built-in updater
- [SHA256SUMS.txt](https://github.com/jaykumargori/aartha-realty-releases/releases/latest/download/SHA256SUMS.txt) — installer checksums

## Install notes

- **macOS:** open the DMG and drag **AARTHA Realty** into Applications. The build is ad-hoc signed, so on first launch use **System Settings → Privacy & Security → Open Anyway** if macOS blocks it.
- **Windows:** run the `.exe` installer. The build is unsigned, so SmartScreen may ask for confirmation.
- Installed desktop apps check this repository for signed updates and verify the installer checksum before opening it.

## Release version

Latest: **AARTHA Realty v1.0.2**
