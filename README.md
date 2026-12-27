# Succubus

A desktop resource browser, previewer and recovery utility for Windows, developed by DadoCWB.

![Succubus desktop interface](images/succubus.png)

Explore images, sprites, audio, video and other resources from local projects you own or are authorized to access. Browse ordinary files directly, or recover supported project resources to a separate location. Project originals are protected. Local file management actions are explicit and confirmed where required.

## Download

**[Download Succubus 0.39.0 Beta for Windows x64 (ZIP)](https://github.com/cwbdado/Succubus/releases/download/v0.39.0/Succubus-0.39.0-Windows-x64.zip)**

Extract the ZIP and run the installer. See [all releases](https://github.com/cwbdado/Succubus/releases).

**[Linux x86-64 experimental test package (Wine)](https://github.com/cwbdado/Succubus/releases/download/v0.39.0/Succubus-0.39.0-Linux-Wine-x64-experimental.zip)**

This is the Windows application plus a Wine launcher, not a native Linux edition. Actual Wine execution has not been verified. Read README-LINUX.txt inside the ZIP to prepare 64-bit Wine and .NET Framework 4.8 in a dedicated prefix before launching. For testers only.

- Windows 10 or 11, 64-bit, with .NET Framework 4.8.
- Python, Node.js and the Unreal worker are bundled.
- Optional audio and video playback requires [VLC 3.0 x64](https://www.videolan.org/vlc/), installed separately. Succubus does not bundle or automatically download VLC.
- A native Linux edition is not available. Wine compatibility is experimental and has not been verified; Windows is the supported platform for this beta.

The installer is unsigned. Check the SHA-256 digest on the release page and do not bypass security warnings. Installation is per user, with optional desktop shortcut and uninstall registration. Uninstall may leave third-party notices and runtime files; personal data and projects remain intact.

## Features

- Context-aware categories, search, filters and thumbnails.
- Project detection through up to eight levels of nested folders, with a project selector when more than one project is found and bounded scanning.
- Browse ordinary files directly without an unnecessary extraction step. Double-click supported media to open Theater Mode.
- Image previews, zoom and theater mode with filmstrip navigation. Audio and video have dedicated controls when the optional media engine is available.
- Save As, Show in folder, Information and confirmed Recycle Bin deletion for supported local files and recovered copies. Original analyzed project files and archives cannot be deleted through these commands.
- Local project library and folder shortcuts.
- Selected or batch recovery to a separate destination for supported resources.
- Multiple archive and resource types including standard Maker, Ren'Py RPA, WOLF/DXA, RGSS, Godot PCK, Unity asset bundles and Unreal PAK/IoStore. Compatibility varies by file format and version.
- English, Brazilian Portuguese, Japanese, Simplified Chinese, German, Spanish, French, Italian and Russian.

## Privacy and responsible use

Succubus works locally with no built-in telemetry or account requirement. Use it only with your own projects or resources you are authorized or otherwise legally entitled to access and recover. Protected files require the original authorized key where supported. No tool grants ownership or redistribution rights to third-party resources.

## Feedback and support

Please report reproducible bugs and request improvements in [Issues](https://github.com/cwbdado/Succubus/issues). Include the app version, operating system, format and error message. Use an authorized or synthetic sample; never upload private information, keys or third-party proprietary assets.

[Bluesky](https://bsky.app/profile/cwbdado.bsky.social) | [Support DadoCWB on Ko-fi](https://ko-fi.com/cwbdado)

This repository is exclusively for public distribution and documentation. The proprietary Succubus application source is not published here. Third-party components retain their respective licenses, which are included in the installer.
