# Succubus 0.37.0 Beta

This is a beta update to the first public Windows release.

## What's new

- Smarter project detection: legitimate game structures are distinguished from unrelated runtime files.
- A project selector appears when the selected folder contains multiple projects.
- Advanced options are shown only in context.
- Browse ordinary folders and files directly in a read-only library.
- Theater mode now provides image zoom and audio/video playback controls with navigation.
- An all-new About illustration and mascot introduction, with social and support links.
- All nine interface languages retained.

## Install on Windows

1. Download Succubus-0.37.0-Windows-x64.zip.
2. Extract the ZIP and launch Succubus-Setup-0.37.0-x64.exe.
3. For audio/video playback, install VLC 3.0 x64 independently from the official VideoLAN website: https://www.videolan.org/vlc/.

This installer is unsigned and requires Windows 10 or 11 x64 and .NET Framework 4.8. Check the download digest shown on GitHub. 

Use only your own or authorized resources. Original files are preserved, and unavailable formats are not guaranteed to work. No proprietary source code is published.

## Experimental Linux x86-64 test package

Succubus-0.37.0-Linux-Wine-x64-experimental.zip contains the portable Windows application, a Bash launcher and README-LINUX.txt. This is **not a native Linux binary**. Actual execution through Wine has not been validated; the launcher was syntax-checked and tested with a simulated Wine command. Follow the included instructions to set up Wine and Microsoft .NET Framework 4.8 in a dedicated 64-bit prefix, then run bash ./launch.sh. For audio/video, install Windows VLC 3.0 x64 inside that prefix. No dependencies are downloaded automatically.

Please report the Linux distribution and version of Wine, the step of failure, and the error message. Keep private projects and keys out of issue reports.

## SHA-256 checksums

- Succubus-0.37.0-Windows-x64.zip: 6bcae1cdc6c5c2a59f8c194f8ae8273dcdf62851702aa4dc94ac2ede3f8c66ca
- Succubus-0.37.0-Linux-Wine-x64-experimental.zip: 14ce64f6d7d8b819f408a884b6f291effd7364cc2443fd6cc018b5b70699cfa0
