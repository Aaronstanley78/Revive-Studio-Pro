# VHS Revive Studio PRO 1.0

First release. Capture analog video, import film scans, restore them with filters and AI models, and export to current formats.

![VHS Revive Studio PRO](docs/images/restoration.png)

## Download

| File | Size |
| --- | --- |
| `VHS_Revive_Studio_PRO_1.0_Portable.rar` | 250 MB |

SHA-256: `55e73ce243912b73027fe284e1d5636fe2abbd23bfeb74be7e6a2d53d445b2ad`

Extract the folder with WinRAR or 7-Zip, then start `VHS Revive Studio PRO.exe`. Nothing is installed.

## What is included

- Capture from DirectShow devices such as Dazzle, Elgato, EasyCap, Hauppauge and Blackmagic, in FFV1, HuffYUV, Ut Video, ProRes, H.264 or MPEG-2
- Film scan import (DPX, TIFF, PNG, JPEG, EXR) and frame-by-frame scanning
- 25 restoration profiles for tape, disc and film, from VHS LP to 70 mm
- Repair of dropouts, rainbows, color noise, dust, scratches, flicker, shake, faded color and sound
- Seven AI models, and a library of 657 OpenModelDB models, 37 of which install with one click
- Before and after playback, export queue and project files
- Ten export formats, with NVIDIA, AMD and Intel hardware encoding

## Requirements

- Windows 10 or 11, 64-bit
- 8 GB of memory
- A DirectX 12 graphics card is recommended for AI models
- The Windows driver of your capture device

## Good to know

- The program is signed by Aaron Stanley with a self-signed certificate. Windows SmartScreen may still show a warning at the first start. Certificate thumbprint: `54F0CC8CFCC3E53C79AC6EEA2571A8070F1D112D`
- Close other video software before capturing: a device can only be used by one program at a time.
- AI models run on paused frames and on export, not during playback.
- FireWire deck control is not included.

## Reporting a problem

Open an issue with your Windows version, graphics card, capture device and the message shown by the program.

## License

Copyright (c) 2026 Aaron Stanley. All rights reserved. Free to use in its official form. Copying, modifying, forking or redistributing the software without written authorization is prohibited. See `LICENSE`.

Third-party components and models keep their own licenses, listed in `THIRD_PARTY_NOTICES.md`.
