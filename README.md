# Succubus

A desktop resource browser and recovery utility for Windows.

![Succubus desktop interface](images/succubus.png)

Succubus helps you inspect, preview and organize resources from local projects you own or are authorized to access. Everything runs locally; no built-in telemetry, account or internet connection is required.

## Download

The first public beta is distributed through [GitHub Releases](https://github.com/cwbdado/Succubus/releases).

- Windows 10 or 11, 64-bit
- .NET Framework 4.8 (included with supported Windows installations or available from Microsoft)
- Python, Node.js and the Unreal worker are bundled
- Per-user installation, optional desktop shortcut and uninstaller

The installer is not code-signed. Verify its SHA-256 against the release checksum and do not bypass a security warning. This is a beta: compatibility varies by file format and version. The uninstaller removes the app and its shortcuts and registration, but may leave license files and runtime data in the installation folder. Personal files are preserved.

## Features

- Context-aware resource categories, filters, search and thumbnails
- Image previews, zoom and theater mode with an image strip
- Local project library and source/destination folder shortcuts
- Selected or batch recovery to a separate destination
- Multiple archive and resource types, including standard Ren'Py RPA, WOLF/DXA, RGSS, Godot PCK, Unity asset bundles and Unreal PAK/IoStore (compatibility varies)
- English, Brazilian Portuguese, Japanese, Simplified Chinese, German, Spanish, French, Italian and Russian

Succubus does not overwrite original project files. Protected files require the original authorized key where supported. Not every resource can be converted or previewed.

## Use responsibly

Use Succubus only for material you own, have permission to access, or are otherwise legally entitled to recover. Do not upload third-party proprietary assets, credentials, keys, private projects or personal information when filing an issue.

## Feedback

Please report reproducible bugs and suggest improvements in [Issues](https://github.com/cwbdado/Succubus/issues). Include the Succubus version, Windows version, format and error message; use a synthetic or authorized sample if needed.

This repository is for distribution and documentation. Succubus is not an open-source project. Third-party components retain their respective licenses, which are included with the installer. The proprietary application source is not hosted here.

Developed by Dado.

