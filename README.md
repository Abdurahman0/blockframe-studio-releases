# Blockframe Studio — downloads

Blockframe Studio is a desktop app that turns a topic into a short, blocky-style animated video
(Minecraft-style, Roblox-style, Low-Poly, Neon and Toy Clay looks) with offline voice-over and captions.
Scripts are written by **your own Claude Code** on your computer; the app never reads or stores your Claude login.

Website: https://blockframe-studio-nine.vercel.app

This repository only hosts the installers. Get them from **[Releases](../../releases/latest)**.

## Requirements

- Claude Code CLI installed and signed in: run `claude` once in a terminal and sign in.
- About 500 MB free disk space; a voice pack (21 MB or 103 MB) is downloaded from inside the app on first use.

## Install

**Linux (x86_64, AppImage)**
```bash
chmod +x Blockframe-Studio-0.1.0-linux-x86_64.AppImage
./Blockframe-Studio-0.1.0-linux-x86_64.AppImage
```
If it complains about FUSE: `sudo apt install libfuse2`, or run it with `--appimage-extract-and-run`.

**Windows (x64)** — run `Blockframe-Studio-0.1.0-win-x64.exe`.
The installer is **not code-signed yet**, so Windows SmartScreen shows a warning: click *More info → Run anyway*.

**macOS (Apple Silicon)** — open `Blockframe-Studio-0.1.0-mac-arm64.dmg` and drag the app to Applications.
The app is **not signed or notarized yet**, so macOS blocks the first launch. Right-click the app → *Open*,
or run `xattr -cr "/Applications/Blockframe Studio.app"` once.

> The Windows and macOS builds of v0.1.0 are early, untested and unsigned. The Linux AppImage is the tested build.

## Verify downloads

Each release includes `SHA256SUMS.txt`. Check with `sha256sum -c SHA256SUMS.txt` (Linux) or
`shasum -a 256 <file>` (macOS).
