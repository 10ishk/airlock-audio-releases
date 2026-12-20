# AirLock Audio — Releases & Download Site

Official public releases and static download page for **AirLock Audio**, a native Windows app for synchronized multi-speaker playback and seat-calibrated stereo/spatial audio.

- **Latest Release:** [v1.0.0](https://github.com/10ishk/airlock-audio-releases/releases/tag/v1.0.0)
- **Direct Download (Windows x64):** [AirLock-Audio-1.0.0-x64-setup.exe](https://github.com/10ishk/airlock-audio-releases/releases/latest/download/AirLock-Audio-1.0.0-x64-setup.exe)
- **Installer Size:** 2.44 MB (`2,557,782` bytes)
- **SHA-256:** `febdf00f13452c8fc04e0d854cc26387ae102ee6f7f6667d9ef5156d15327e4c`

> This repository hosts only the public download page, release docs, and GitHub Release installers. Application source code is kept in a private repository.

## Features

- **Normal Sync** — Play the same audio across 2 to 4 Windows outputs (Bluetooth, HDMI, USB, wired) using Windows Process Loopback and shared WASAPI. Zero virtual audio drivers or Python runtime required.
- **Cinema Auto** — Assign two speakers as a dedicated left/right stereo pair, run two short calibration sweeps from your seat, and match level, tone, and timing automatically.
- **AirLock Spatial** — Expand stereo into a wider soundstage using your measured pair with **Beside me** (±90°) and **In front of me** (±30°) layouts, adjustable strength, and a built-in orbit demo.
- **Health telemetry** — Live queue, drift, buffer, and rebuffer readings with a scrolling 60 fps spline history.
- **Saved setups & EQ** — Preset buffer stability modes (*Responsive*, *Balanced*, *Rock-solid*), automatic retry for disconnected outputs, and a 10-band per-speaker equalizer with Equalizer APO import.

## Requirements

- **OS:** Windows x64 build **20348 or newer** (Windows 11 recommended)
- **Runtime:** Microsoft Edge WebView2 Runtime (pre-installed on Windows 11)
- **Drivers:** None required (native Rust WASAPI + Windows Process Loopback)

## Windows SmartScreen Note

Because v1.0.0 is not yet signed with an EV code-signing certificate, Windows SmartScreen may display *"Windows protected your PC"* on first launch. Click **More info → Run anyway** to continue installing. You can verify the installer integrity using the SHA-256 checksum above.

## Hosting the Download Page

This repository is a zero-build static site ready to deploy directly to **Vercel** (or linked from [tanishk.net](https://tanishk.net)). Every download button points directly to GitHub Releases' `/releases/latest/download/` endpoint so future releases update automatically without re-uploading binaries.

## Attribution

- **AirLock Audio builds on Unisono 1.0 (MIT).**
- **Spatial filter data:** See [SPATIAL-ATTRIBUTION.md](./SPATIAL-ATTRIBUTION.md) for MIT Media Laboratory KEMAR HRTF credits (Bill Gardner and Keith Martin, 1994).
- Made by [tanishk.net](https://tanishk.net).
