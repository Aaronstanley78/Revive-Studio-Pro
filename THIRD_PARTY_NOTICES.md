# Third-party notices

VHS Revive Studio PRO is copyright (c) 2026 Aaron Stanley, all rights reserved. It is distributed with the separate components below. They belong to their authors and stay under their own licenses, which the license of VHS Revive Studio PRO does not limit.

| Component | License | Source |
| --- | --- | --- |
| FFmpeg n9.1-68-g08fe207199, GPL shared build by BtbN | GPL-3.0-or-later | https://github.com/FFmpeg/FFmpeg/tree/08fe207199, build scripts and library sources: https://github.com/BtbN/FFmpeg-Builds |
| OpenModelDB catalog data (`resources/app/data/catalog.json`) | GPL-3.0 | https://github.com/OpenModelDB/open-model-database |
| Electron 45.8.2 | MIT (Chromium: see LICENSES.chromium.html) | https://github.com/electron/electron |
| ONNX Runtime 1.31.1 | MIT | https://github.com/microsoft/onnxruntime |
| DirectML and DirectX Shader Compiler | Microsoft Software License Terms / NCSA | https://github.com/microsoft/DirectML, https://github.com/microsoft/DirectXShaderCompiler |

FFmpeg is a separate, unmodified program that VHS Revive Studio PRO starts. You may replace it with your own build in `resources/app/bin/ffmpeg`. The catalog was adapted from the OpenModelDB database on 2026-12-28: selected fields, shortened descriptions and usage labels.

## Optional downloads

These are not part of the package. The application downloads them from their publishers when you ask for them.

| Component | License | Source |
| --- | --- | --- |
| vhs-decode 0.4.0 | GPL-3.0 | https://github.com/oyvindln/vhs-decode |
| tbc-tools 3.3.4 | GPL-3.0, with libraries under their own licenses (see the LICENSES folder it installs) | https://github.com/harrypm/tbc-tools |
| DDColor Tiny, ONNX file published by the VapourBox project | Apache-2.0 | https://github.com/piddnad/DDColor, https://github.com/StuartCameronCode/VapourBox |

License texts are in the `licenses` folder.

## Included AI models

| Model | Author | License | Changes |
| --- | --- | --- | --- |
| VHS2HD (2xVHS2HD-RealPLKSR) | asterixcool | CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/) | Converted to ONNX, half precision |
| Archivist Medium, Soft, Rough, RGB and AntiLines | Loganavter | MIT | Converted to ONNX |
| 1xDeNoise_realplksr_otf | Helaman (Philip Hofmann) | CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/) | Converted to half precision |

The converted VHS2HD file stays under CC BY-SA 4.0. Sources: https://github.com/starinspace/StarinspaceUpscale, https://github.com/Loganavter/Archivist-Project-Denoiser, https://github.com/Phhofm/models

Models installed from the AI Model Library keep the license shown on their card. Licenses marked NC do not allow commercial use.

Names of capture devices and formats belong to their respective owners. This project is not affiliated with them.
