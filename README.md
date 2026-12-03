![Alluno](.github/social-preview.jpg)

<p align="center">
  Hardware-accelerated remote desktop built with Rust.
</p>

<p align="center">
  <a href="https://discord.gg/uaNRed3UWM"><img src="https://img.shields.io/badge/Discord-5865F2?logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://youtube.com/@alluno-io"><img src="https://img.shields.io/badge/YouTube-FF0000?logo=youtube&logoColor=white" alt="YouTube" /></a>
  <a href="https://x.com/alluno_io"><img src="https://img.shields.io/badge/X-000000?logo=x&logoColor=white" alt="X" /></a>
  <a href="https://instagram.com/alluno.io"><img src="https://img.shields.io/badge/Instagram-E4405F?logo=instagram&logoColor=white" alt="Instagram" /></a>
  <a href="https://tiktok.com/@alluno.io"><img src="https://img.shields.io/badge/TikTok-000000?logo=tiktok&logoColor=white" alt="TikTok" /></a>
  <a href="https://twitch.tv/alluno_io"><img src="https://img.shields.io/badge/Twitch-9146FF?logo=twitch&logoColor=white" alt="Twitch" /></a>
  <a href="https://github.com/alluno-io/alluno/releases"><img src="https://img.shields.io/github/v/release/alluno-io/alluno?label=Download&color=brightgreen" alt="Latest Release" /></a>
</p>

<p align="center">
  <a href="https://github.com/alluno-io/alluno/releases">Download</a> &middot;
  <a href="https://alluno.io/docs">Docs</a>
</p>

---

## What is Alluno?

Alluno lets you access and control any of your devices from a browser with the performance of a native app. Built from the ground up in Rust, it uses hardware-accelerated capture and encoding to deliver ultra-low-latency streaming across Windows, macOS, and Linux.

No port forwarding. No complicated setup. Just install on host and connect from anywhere.

## See It in Action

### Productivity
> 3D modeling, video editing, design work, interact as if you're sitting in front of the machine.



https://github.com/user-attachments/assets/02ca6be6-1de7-459b-80f2-d2b333d756a7








### FPS Gaming
> Low-latency input and smooth, high frame rates tuned for fast-paced action.



https://github.com/user-attachments/assets/3f76c12d-6eae-42ec-81ee-fd2eefe3ec9e








### Watch Party
> Invite friends and enjoy synced video playback together.



https://github.com/user-attachments/assets/68005f94-1c25-476f-975b-615cf0393da7







### RTS Games
> Crisp visuals and precise cursor control for careful micro.



https://github.com/user-attachments/assets/9b9fbb76-e59f-4057-a292-0c4f95b6e2a5






### Handheld Gaming
> Play your games from your phone, portable gaming anywhere.



https://github.com/user-attachments/assets/559c48ce-65d9-4e56-9fdb-6ad1922d9274








### Cross-Platform
> Windows, macOS, and Linux, access any host from any device.



https://github.com/user-attachments/assets/cb8914b0-2d48-44fb-94a8-06eedab97570





### Couch Gaming
> Invite friends and enjoy games together from the couch.



https://github.com/user-attachments/assets/716f9a08-2ebb-4dd1-8d91-c93b190db0c9








## Features

- **Hardware-Accelerated Encoding**: NVENC, Quick Sync, AMF, VAAPI, VideoToolbox
- **Zero-Copy Pipelines**: Windows Graphics Capture, ScreenCaptureKit, KMS/DRM + DMA-BUF
- **Ultra Low Latency**: WebRTC and Media over QUIC (MoQ)
- **Cross-Platform**: Windows, macOS, and Linux host support
- **Browser Access**: Connect from any device with a modern browser
- **Full Input**: Keyboard, mouse, gamepad, and pen/tablet passthrough (pressure & tilt)
- **Multi-Codec**: H.264, H.265, AV1 with automatic negotiation
- **HDR & High Bit Depth**: 10-bit (P010) capture and encoding, YUV 4:4:4 for crisp text
- **Virtual Display** (Windows): Bundled IddCx driver for headless hosts and custom resolutions
- **Encrypted**: All connections secured with DTLS/SRTP and QUIC
- **Auto Updates**: Built-in updater keeps your host app current

## Platform Support

| Platform | Capture | Hardware Encoding | Input |
|----------|---------|-------------------|-------|
| **Windows** | Windows Graphics Capture | NVENC, Quick Sync, AMF | Keyboard, Mouse, Gamepad, Pen |
| **Linux** | KMS/DRM + DMA-BUF (Wayland/X11) | VAAPI, NVENC | Keyboard, Mouse, Gamepad, Pen |
| **macOS** | ScreenCaptureKit | VideoToolbox | Keyboard, Mouse, Pen |

## Download

Get the latest version from [Releases](https://github.com/alluno-io/alluno/releases), or visit **[alluno.io](https://alluno.io/download)** to get started.

### Windows

| OS | Architecture | Download |
|---|---|---|
| Windows 10 (1809+) / Windows 11 | x86_64 | `.exe` (NSIS installer) |

- Tested up to 4K 120FPS
- Gamepads use Alluno's own controller driver: add the input drivers from **Features** in the app

### macOS

| OS | Architecture | Download |
|---|---|---|
| macOS 12.3 (Monterey) or later | Apple Silicon (arm64) | `.dmg` (macos-arm) |
| macOS 12.3 (Monterey) or later | Intel (x86_64) | `.dmg` (macos-intel) |

- Screen Recording permission required on first launch, and Accessibility to take keyboard and mouse input

### Linux

Requires glibc ≥ 2.35. Pick the package for your distro:

| Distro | Recommended | Install |
|---|---|---|
| Ubuntu 22.04+ / Mint / Pop!_OS / Zorin | `.deb` | `sudo apt install ./Alluno_*.deb` |
| Debian 12+ | `.deb` | `sudo apt install ./Alluno_*.deb` |
| Fedora 38+ / Nobara / Ultramarine | `.rpm` | `sudo dnf install ./Alluno-*.rpm` |
| RHEL 10 / Rocky 10 / AlmaLinux 10 | `.rpm` | `sudo dnf install ./Alluno-*.rpm` (CRB repo enabled by default) |
| Arch / Manjaro / EndeavourOS / CachyOS | AppImage | `chmod +x *.AppImage && ./Alluno_*.AppImage` |
| openSUSE Tumbleweed / Leap 15.5+ | AppImage | `chmod +x *.AppImage && ./Alluno_*.AppImage` |
| Bazzite / Fedora Atomic / other immutable | AppImage | `chmod +x *.AppImage && ./Alluno_*.AppImage` |

- FFmpeg libraries are bundled with all package formats
- PulseAudio or PipeWire required for audio
- X11 or Wayland session required

## Questions

For bugs, feature requests, or questions, open an [issue](https://github.com/alluno-io/alluno/issues) or ask in [Discord](https://discord.gg/uaNRed3UWM).

## Credits

The clips in [See It in Action](#see-it-in-action) are recordings of Alluno sessions. What plays in them:

- [Blender](https://www.blender.org/).
- [Charge](https://studio.blender.org/films/charge/), an open movie by Blender Studio, (CC) Blender Foundation, under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- Counter-Strike 2, Dota 2, Deadlock and Portal 2, by [Valve](https://www.valvesoftware.com/).

## FFmpeg License

This application uses [FFmpeg](https://ffmpeg.org/) 9.0, licensed under LGPLv3. FFmpeg libraries are dynamically linked and may be replaced by the end user with a compatible version. See the [FFmpeg website](https://www.ffmpeg.org/) for source code and details.

## License

Copyright (c) 2025-2026 Alluno. All Rights Reserved. See [LICENSE](LICENSE.md) for details.
