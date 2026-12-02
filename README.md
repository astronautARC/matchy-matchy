<p align="center"><img src="docs/logo.svg" width="72" alt=""></p>

<h1 align="center">Matchy-Matchy</h1>

<p align="center"><b>Match the colour of any reference: photos and whole films, scene by scene.</b><br>
Free · MIT licence · runs on your own computer · v1.0 Beta</p>

<p align="center">
  <a href="https://astronautarc.github.io/matchy-matchy/"><b>Website</b></a> ·
  <a href="https://github.com/astronautARC/matchy-matchy/releases/latest"><b>Download</b></a> ·
  <a href="#install">Install</a> ·
  <a href="#features">Features</a>
</p>

![Matchy-Matchy in a grading suite](docs/photo_suite.jpg)

## What it does

Drop a shot, drop a reference frame, and Matchy-Matchy carries the reference's colour over. Strength, luminance and the palette stay editable. A video is split into scenes for you, and each scene can have its own look.

| Original | Matched |
|---|---|
| ![Flat night street frame](docs/before_street.jpg) | ![Matched to a teal and amber neon reference](docs/after_street.jpg) |
| ![Flat night driving frame](docs/before_driver.jpg) | ![Matched to a warm golden-hour reference](docs/after_driver.jpg) |

## Features

- **Match any reference:** 7 algorithms (Natural, MKL, Precise, Histogram, Reinhard, full transfer and more) and 72 preset looks.
- **Whole films, scene by scene:** cuts are detected for you. Every scene keeps its own look and effects, or one switch sends them to all of them. A playhead picks the frame you work on, and you can move cuts and copy or paste looks.
- **Lens and film effects:** vignette, chromatic aberration, fisheye, analog lens, tilt-shift, prism, halation, dirty lens and noise. They look the same in the preview, the still and the film.
- **Depth of field and Relight** (NVIDIA GPU): an AI depth map gives every frame real space, steady from frame to frame on video.
- **Export for the edit:** MP4 (H.264), ProRes 422 10-bit, a 3D LUT (.cube), JPEG / PNG, or only the scenes you select.
- **Private:** nothing is uploaded. Your footage never leaves your computer.

![Matchy-Matchy on a monitor](docs/photo_shoulder.jpg)

## Install

Downloads are on the [Releases page](https://github.com/astronautARC/matchy-matchy/releases/latest).

**Windows 10 / 11 (64-bit):** run `Matchy-Matchy-Setup-1.0-beta.exe`. Windows SmartScreen may warn about a new, unsigned program: choose *More info*, then *Run anyway*. Tick *Depth of field* in the setup if you have an NVIDIA card.

**Linux (x86_64):** needs Python 3.10+ with `venv`.

```sh
tar xzf matchy-matchy-1.0-beta-linux-x86_64.tar.gz
cd matchy-matchy-1.0-beta
./install.sh          # add --gpu for Depth of field and Relight (NVIDIA)
matchy
```

**Python package (any OS with Python 3.10+):**

```sh
pip install https://github.com/astronautARC/matchy-matchy/releases/download/v1.0-beta/matchy_matchy-1.0b1-py3-none-any.whl
matchy                 # opens the app
matchy --install-gpu   # NVIDIA only: Depth of field and Relight (~2.5 GB)
```

## Licence

Matchy-Matchy is released under the [MIT licence](LICENSE). It uses open-source components under their own licences: FFmpeg (GPL), Video Depth Anything, BokehMe and SAM 2.1 (Apache-2.0), MoGe-2 and YuNet (MIT), Archivo (SIL OFL) and others. The full texts ship with the program in its `licenses` folder.

Note: the optional Base and Large depth models are **CC BY-NC 4.0, non-commercial only**. The default Small model has no such limit.

© 2026 astronaut
