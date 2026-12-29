# BlockframeAI — downloads

BlockframeAI is a desktop app that turns a topic into a short, blocky-style animated video
(Minecraft-style, Roblox-style, Low-Poly, Neon and Toy Clay looks) with offline voice-over and captions.
Scripts are written by **your own Claude Code** on your computer; the app never reads or stores your Claude login.

Website: https://blockframeai.com

This repository only hosts the installers. Get them from **[Releases](../../releases/latest)**.

## Requirements

- Claude Code, signed in with your own Claude account (paid plan). The app can install it and start the sign-in for you.
- About 500 MB free disk space; a voice pack (21 MB or 103 MB) is downloaded from inside the app on first use.
  Story mode has its own expressive voice pack (about 495 MB more, needs about 1 GB of free memory).

## Install

**Linux (x86_64, AppImage)**
```bash
chmod +x BlockframeAI-0.2.1-linux-x86_64.AppImage
./BlockframeAI-0.2.1-linux-x86_64.AppImage
```
If it complains about FUSE: `sudo apt install libfuse2`, or run it with `--appimage-extract-and-run`.

**Windows (x64)** — run `BlockframeAI-0.2.1-win-x64.exe`.
The installer is **not code-signed yet**, so Windows SmartScreen shows a warning: click *More info → Run anyway*.

**macOS**: not available yet. The Mac version is being tested, so please don't buy the app for a Mac for now.

> The Windows build is early, unsigned and not tested on a real PC yet. The Linux AppImage is the tested build.

## Free video and licence

The first video export is free. After that the app needs a licence (one-time purchase, one computer at a time).
Buy it at [blockframeai.com](https://blockframeai.com/en#pricing). Help: support@blockframeai.com

## Verify downloads

Each release includes `SHA256SUMS.txt`. Check with `sha256sum -c SHA256SUMS.txt` (Linux) or
`shasum -a 256 <file>` (macOS).

## Open-source parts

The app ships with FFmpeg and espeak-ng (GPL-3.0), sherpa-onnx (Apache-2.0), ONNX Runtime, Electron and other open-source software.
The full list, licence texts and links to the source code are in `resources/licenses` inside the app and in `THIRD-PARTY-NOTICES.txt` of each release.
