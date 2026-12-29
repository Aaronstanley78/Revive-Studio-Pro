# VHS Revive Studio PRO 1.0.1

RF tape decoding, colorization, more AI models and better import of old video files.

![VHS Revive Studio PRO](https://raw.githubusercontent.com/Aaronstanley78/Revive-Studio-Pro/main/docs/images/restoration.png)

## Download

| File | Size |
| --- | --- |
| `VHS_Revive_Studio_PRO_1.0.1_Portable.rar` | 250 MB |

SHA-256: `f2e638af7cb079d121b9fc502ce3de335c66e4a77d5f50bc9010e60fa2ac02ec`

Extract the folder with WinRAR or 7-Zip, then start `VHS Revive Studio PRO.exe`. Nothing is installed. To keep your settings and models from version 1.0, copy its `data-user` folder into the new folder.

## New in this version

- **RF decoding.** Opens the raw FM signal of a tape and turns it into a lossless video, with vhs-decode and tbc-tools. PAL and NTSC in color, SECAM and MESECAM in black and white. The decoder is a separate free download of 731 MB, started from the application.
- **Signal sampling.** Shows the bandwidth and disk space of each sample rate, and makes smaller FLAC copies of RF captures.
- **Colorization.** Adds plausible color to black-and-white film and video with DDColor, a separate download of 221 MB.
- **More AI models.** The library now also lists restoration models found outside OpenModelDB, with their licenses and project pages.
- **AVI, VOB, MPEG and WMV.** Each has its own filter in the open window. DVD titles in several VOB parts open as one video, and MPEG and Windows Media files now seek to the exact frame.
- **Exact sections.** Exported sections start on the chosen frame.

## Good to know

- RF captures need special hardware connected inside the player. USB grabbers such as Dazzle cannot record them.
- RF decoding is slow: expect many hours for a full tape.
- The program is signed by Aaron Stanley with a self-signed certificate. Windows SmartScreen may still show a warning at the first start. Certificate thumbprint: `54F0CC8CFCC3E53C79AC6EEA2571A8070F1D112D`

## Requirements

- Windows 10 or 11, 64-bit
- 8 GB of memory
- A DirectX 12 graphics card is recommended for AI models
- The Windows driver of your capture device

## License

Copyright (c) 2026 Aaron Stanley. All rights reserved. Free to use in its official form. Copying, modifying, forking or redistributing the software without written authorization is prohibited. See `LICENSE`.

Third-party components and models keep their own licenses, listed in `THIRD_PARTY_NOTICES.md`.
