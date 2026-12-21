# AirLock Audio — Releases & Download Site

Official public releases and static download page for **AirLock Audio**, a native Windows app for synchronized multi-speaker playback and seat-calibrated stereo/spatial audio.

- **Website:** [airlock-audio.vercel.app](https://airlock-audio.vercel.app/)
- **Latest Release:** [v1.0.0](https://github.com/10ishk/airlock-audio-releases/releases/tag/v1.0.0)
- **Direct Download (Windows x64):** [AirLock-Audio-1.0.0-x64-setup.exe](https://github.com/10ishk/airlock-audio-releases/releases/latest/download/AirLock-Audio-1.0.0-x64-setup.exe)
- **Installer Size:** 2.51 MB (`2,627,342` bytes)
- **SHA-256:** `e4131faa7678884b570d0ef80646fcf11c3f89784116ba3e6af83d76d4d21a79`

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

- Open-source acknowledgements: Unisono (MIT)
- **Spatial filter data:** See [SPATIAL-ATTRIBUTION.md](./SPATIAL-ATTRIBUTION.md) for MIT Media Laboratory KEMAR HRTF credits (Bill Gardner and Keith Martin, 1994).
- Made by [tanishk.net](https://tanishk.net).
