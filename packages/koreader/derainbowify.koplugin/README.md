# derainbowify.koplugin

[![License: GPL v3](https://r.m-l.cc/https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE)
[![GitHub Release](https://r.m-l.cc/https://img.shields.io/github/v/release/Euphoriyy/derainbowify.koplugin)](https://r.m-l.cc/https://github.com/Euphoriyy/derainbowify.koplugin/releases)
[![Lua](https://r.m-l.cc/https://img.shields.io/badge/Lua-%232C2D72.svg?logo=lua&logoColor=white)](#)
[![C](https://r.m-l.cc/https://img.shields.io/badge/C-00599C?logo=c&logoColor=white)](#)
[![C++](https://r.m-l.cc/https://img.shields.io/badge/C%2B%2B-00599C?style=flat&logo=c%2B%2B&logoColor=white)](#)
[![GitHub Downloads](https://r.m-l.cc/https://img.shields.io/github/downloads/Euphoriyy/derainbowify.koplugin/total.svg)](https://r.m-l.cc/https://github.com/Euphoriyy/derainbowify.koplugin/releases)

<img src="img/derainbowify.png" style="width:100%; height:auto;">

A plugin for [<img src="img/koreader.png" width="24" /> KOReader](https://r.m-l.cc/https://koreader.rocks) that adds an option to remove the rainbow artifacts produced on Kaleido 3 color e-ink screens. It is primarily useful for black and white comics/manga that use image patterns which produce these artifacts.

It uses fourier transforms on-the-fly to directly target the moiré patterns responsible for the rainbow effect.
Compared to the method used for reducing the rainbow effect that is found in the official Kobo software, this method does *not* negatively affect the image by introducing noticeable blur, instead it stays sharp.

> The methodology for this is explained in detail in [this video](https://r.m-l.cc/https://www.youtube.com/watch?v=Dw2HTJCGMhw) by [@axu2](https://r.m-l.cc/https://github.com/axu2), the maintainer of [Kindle Comic Converter](https://r.m-l.cc/https://github.com/ciromattia/kcc).

The filtering does make rendering each page for the first time slower, but performance should be improved with future updates. The time taken to read a page should make it feel seamless as rendering is automatically done in the background.

Made for koreader/koreader#11877.

## Installation
1. Download the latest release [here](https://r.m-l.cc/https://github.com/Euphoriyy/derainbowify.koplugin/releases/latest).
2. Extract the `derainbowify.koplugin` directory from the archive.
3. Move the `derainbowify.koplugin` directory to the `koreader/plugins` folder on your device.
4. Restart KOReader.
5. You should see a new option called "Derainbow" on the <sub><img src="img/appbar.contrast.svg" style="width:2%; height:auto;"></sub> **Contrast** menu when opening a document.

## Compatibility
By design, this plugin is designed for e-readers that use color e-ink such as the Kobo Libra Color, Kobo Clara Color, Kindle Colorsoft, PocketBook Inkpad Color 3, and relevant Bigme, Boox, and Meebook devices.

## Building
In order to compile and test the plugin yourself, you may run the `package.sh` script found at the root of this repository. It will produce a ZIP file containing the plugin located at `/tmp/derainbowify.koplugin.zip`.

The dependencies for compilation are `make`, `gcc`, and each of the following toolchains found from KOReader's [koxtoolchain](https://r.m-l.cc/https://github.com/koreader/koxtoolchain/releases):
- Kobo
- Kindle5
- KindleHF
- Pocketbook

Please ensure you have the necessary toolchains added to your path. The Android NDK is also required for compilation for Android devices (ARM & ARM64). The `ANDROID_NDK_HOME` environment variable must be set.

## Acknowledgements
- Adapted from the original amazing work done by [@Its-my-right](https://r.m-l.cc/https://github.com/Its-my-right) for the Pocketbook Inkpad Color 3 [here](https://r.m-l.cc/https://github.com/Its-my-right/pocketbook_cfa_interference_breaker).
- Based on the technique used in [Kindle Comic Converter](https://r.m-l.cc/https://github.com/ciromattia/kcc) and the great video presentation by [@axu2](https://r.m-l.cc/https://github.com/axu2).
- Inspired by the idea from [@Blendman974](https://r.m-l.cc/https://github.com/Blendman974) to use fast fourier transforms to solve this issue.
- This plugin uses the following libraries for fast fourier transform implementations: [kissfft](https://r.m-l.cc/https://github.com/mborgerding/kissfft), [pffft](https://r.m-l.cc/https://bitbucket.org/jpommier/pffft), and [pocketfft](https://r.m-l.cc/https://github.com/hayguen/pocketfft).
- The packaging system in use is based on work from [ComicReader](https://r.m-l.cc/https://github.com/KORComic/comicreader.koplugin) by [@OGKevin](https://r.m-l.cc/https://github.com/OGKevin).
- The image with the rainbow artifacts shown here is from the blog, [*Midnight Reading* by Renkon](https://r.m-l.cc/https://renkotsuban.com/index.html), and [this post by them](https://r.m-l.cc/https://renkotsuban.com/posts/2025-10-05-Ruminating-on-eReaders-part-2-The-Kobo-Libra-Colour.html#the-screen).
- The process for staging Android libraries was inspired by [imageprocessing.koplugin](https://r.m-l.cc/https://github.com/anezih/imageprocessing.koplugin) by [@anezih](https://r.m-l.cc/https://github.com/anezih).

## Support
If you want to support me, you can star this repository or buy me a coffee. :)

[![ko-fi](https://r.m-l.cc/https://ko-fi.com/img/githubbutton_sm.svg)](https://r.m-l.cc/https://ko-fi.com/X8X21UH4E1)

## License
This project is licensed under the **GNU General Public License v3.0**.
See the [LICENSE](./LICENSE) file for full details.
