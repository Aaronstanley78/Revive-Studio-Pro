# VHS Revive Studio PRO

Capture and restoration for analog video and film, on Windows. Version 1.0.

VHS Revive Studio PRO records tapes from any DirectShow capture device, imports film scans, repairs the damage of age, enlarges the picture with AI models from [OpenModelDB](https://openmodeldb.info/), and exports to current formats.

![Restoration view with a before and after comparison](docs/images/restoration.png)

*The picture in this screenshot is the sample project shown at first start. It illustrates the comparison view and is not a measured result.*

![Languages: JavaScript 87.7%, CSS 9.3%, HTML 2.4%, Python 0.6%](docs/images/languages.svg)

## Contents

- [Features](#features)
- [Supported sources](#supported-sources)
- [Installation](#installation)
- [Quick start](#quick-start)
- [AI models](#ai-models)
- [Export formats](#export-formats)
- [Built with](#built-with)
- [Known limits](#known-limits)
- [License](#license)

## Features

### Capture

- Works with DirectShow capture devices: Dazzle, Pinnacle, Elgato Video Capture, EasyCap, Hauppauge, AVerMedia, Magewell, Blackmagic (WDM driver), and HDMI or SDI capture cards
- Composite, S-Video, component and tuner inputs, selected in the application when the driver exposes them
- NTSC, PAL, SECAM and PAL-M, keeping both fields and the correct picture shape
- Lossless recording in FFV1, HuffYUV or Ut Video, plus ProRes, H.264 and MPEG-2
- Live picture, sound level meter, dropped frame counter, remaining disk time, timed stop and automatic splitting
- Built-in test signal to try the workflow without a device

![Capture view](docs/images/capture.png)

### Film

- Imports numbered DPX, TIFF, PNG, JPEG and EXR frames from any film scanner
- Frame-by-frame scanning with a camera on a projector, by key press or timer
- Frame rates from 12 to 30 fps

![Film scan view](docs/images/film-scan.png)

### Restoration

- Noise reduction with three methods: balanced, non-local means and temporal
- Tape dropout repair, dot crawl and rainbow removal, color noise reduction, color shift correction, head-switching line masking
- Dust, vertical scratch and flicker repair for film, and negative inversion
- Two-pass stabilization for camera shake and film gate weave
- Motion adaptive deinterlacing at single or double rate, and inverse telecine
- Automatic levels, color cast removal, temperature, contrast, gamma, saturation and vibrance
- Detail recovery with halo reduction
- Sound cleanup: hiss, 50 or 60 Hz hum, rumble, clicks, channel repair, delay and loudness
- 25 profiles, from VHS LP to 70 mm

![Settings of a correction](docs/images/corrections.png)

### Comparison and export

- Before and after playback in sync with the sound, as a split, side by side, or alone
- Section export, export queue and project files
- Hardware encoding on NVIDIA, AMD and Intel, with automatic fallback to software

![Export view](docs/images/export.png)

## Supported sources

| Type | Formats |
| --- | --- |
| Home tape | VHS, VHS-C, S-VHS, Betamax, Video8, Hi8, Digital8, MiniDV, Video 2000, Philips VCR |
| Professional tape | U-matic, Betacam, Betacam SP, MII, DVCAM, 1-inch Type C, 2-inch Quadruplex, EIAJ |
| Disc | LaserDisc, CED, DVD, VCD |
| Film | Standard 8, Super 8, Single 8, 9.5 mm, 16 mm, Super 16, 17.5 mm, 28 mm, 35 mm, 65 / 70 mm, Kinescope |
| Files | Most video files, including MPG, VOB, AVI, DV, MOV, MP4, MKV, TS, WMV and MXF |

The software records what a player or scanner delivers. Each format still needs a matching player, or a scanner for film.

## Installation

1. Download `VHS_Revive_Studio_PRO_1.0_Portable.rar` from the Releases page.
2. Extract the whole folder to a place where you may write, such as Documents.
3. Start `VHS Revive Studio PRO.exe`.

Nothing is installed. Settings and downloaded models stay in the `data-user` folder beside the program.

**Requirements:** Windows 10 or 11, 64-bit, 8 GB of memory. A DirectX 12 graphics card is recommended for AI models. Lossless capture of standard-definition video takes roughly 30 GB per hour.

### Digital signature

`VHS Revive Studio PRO.exe` is signed by Aaron Stanley with a self-signed certificate. Windows does not know this certificate, so SmartScreen may show a warning at the first start. To check the file, open its Properties, then Digital Signatures, and compare the certificate thumbprint:

`54F0CC8CFCC3E53C79AC6EEA2571A8070F1D112D`

A changed or missing signature means the file is not the official one.

## Quick start

1. Install the Windows driver of the capture device and connect the player.
2. Open **Capture**, then choose the device, the input and the video standard.
3. Press Play on the player, then **Start Recording**.
4. Click the finished recording to open it in **Restoration**.
5. Choose the profile that matches the source and drag the divider to compare.
6. Turn on AI in **Enhancement** if wanted.
7. Choose a format and press **Start Restoration**.

| Shortcut | Action |
| --- | --- |
| Space | Play or pause, or take a film frame |
| Left, Right | Previous or next frame |
| Shift + Left, Shift + Right | Back or forward 10 seconds |
| I, O | Set the start or end of the section |
| V | Change the comparison view |
| Ctrl + O, Ctrl + S | Open a video, save the project |
| Ctrl + L | AI Model Library |

## AI models

![Enhancement view](docs/images/enhancement.png)

Models run through ONNX Runtime with DirectML, on NVIDIA, AMD and Intel graphics cards, or on the processor. One restoration model and one upscaling model can be combined.

Included:

| Model | Use | Author | License |
| --- | --- | --- | --- |
| VHS2HD | VHS restoration and 2x upscaling | asterixcool | CC BY-SA 4.0 |
| Archiver Medium, Soft, Rough | Grain and dirt on old animation film | Loganavter | MIT |
| Archiver RGB | Color noise on old animation film | Loganavter | MIT |
| Archiver AntiLines | Scratches and lines on old animation film | Loganavter | MIT |
| DeNoise RealPLKSR OTF | Photographic noise | Helaman | CC BY 4.0 |

![AI Model Library](docs/images/model-library.png)

The AI Model Library lists 657 OpenModelDB models. Of these, 37 are published as ONNX files with a direct link and install with one click, and each download is checked against the checksum published by OpenModelDB. Most of the others are PyTorch files. Convert them with the script in the `tools` folder of the portable version, then use **Import ONNX Model**:

```
pip install torch spandrel onnx
python tools/convert_to_onnx.py model.pth
```

Every model keeps its own license. Licenses marked NC do not allow commercial use.

## Export formats

| Container | Codec |
| --- | --- |
| MP4 | H.265, H.264, AV1 |
| MKV | H.265 10-bit, FFV1 lossless |
| MOV | ProRes 422 HQ, DNxHR HQ |
| AVI | HuffYUV lossless |
| WebM | VP9 |
| MPG | MPEG-2 for DVD |

## Built with

| Part | Language or technology |
| --- | --- |
| Capture, restoration and export engine | JavaScript (Node.js) |
| Interface | JavaScript, HTML and CSS |
| Desktop application | Electron |
| Video processing | FFmpeg |
| AI models | ONNX Runtime with DirectML |
| Model conversion script | Python |

The source code is not published in this repository, so GitHub does not show its own language statistics. The shares at the top of this page are measured on the size of the source files.

## Known limits

- AI models are not applied during playback. They run on paused frames and on export.
- AI export is slow without a dedicated graphics card.
- Deck control over FireWire is not included. DV tapes can be recorded through a driver that exposes them as a DirectShow device, or transferred with another tool and opened here.
- Copy-protected tapes and discs are not supported.
- No software can recover detail that the tape never held. AI models may invent texture, so keep the original capture.

## License

Copyright (c) 2026 Aaron Stanley. All rights reserved.

VHS Revive Studio PRO is proprietary software. The official version is free to use, for personal and professional work. Without written authorization from Aaron Stanley, it is prohibited to:

- copy, redistribute, mirror or sell the software
- modify it or add functions to it
- create or distribute a fork or a derivative work

The full terms are in [LICENSE](LICENSE). To request authorization, open an issue in this repository.

Third-party components and AI models keep their own licenses, listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). Device and format names belong to their respective owners. This project is not affiliated with them.
