# Succubus 0.39.0 Beta

This update makes it easier to find and manage authorized resources.

## What's new

- Detect projects in nested folders up to eight levels deep, without treating every auxiliary file as a separate project.
- Double-click supported gallery items to enter Theater Mode.
- Save As, Show in folder, Information and Delete are available in Theater Mode and the gallery context menu.
- Deletion is explicitly confirmed and limited to supported local files and recovered copies through the Windows Recycle Bin. Original analyzed project files and archives cannot be deleted using these commands.
- Image zoom, audio/video navigation and all nine interface languages are retained.

## Windows x64

Download Succubus-0.39.0-Windows-x64.zip, extract it and launch Succubus-Setup-0.39.0-x64.exe. Windows 10/11 x64 and .NET Framework 4.8 are required. Optional audio/video playback needs VLC 3.0 x64 installed independently from https://www.videolan.org/vlc/.

The installer is unsigned. Verify the release digest and do not bypass operating system security warnings.

## Experimental Linux x86-64 (Wine)

The Linux ZIP contains the Windows application, a Bash launcher and README-LINUX.txt. It is not a native Linux binary. Real Wine execution has not yet been verified. Follow the included instructions for a dedicated 64-bit Wine prefix and .NET Framework 4.8. No dependencies are downloaded automatically.

Use Succubus only with your own projects or resources you are authorized to access and recover. Do not share private projects, keys or third-party proprietary assets in issue reports.

## SHA-256 checksums

- Succubus-0.39.0-Windows-x64.zip: 7d18b546da958352ff181e67bdda3b9ed24aadb2c23d4ee144af0d75591f4f24
- Succubus-0.39.0-Linux-Wine-x64-experimental.zip: 5959ac090c75a1b1465faadb461a1e0ea445e0890db61ffc0777f87840c71e85
