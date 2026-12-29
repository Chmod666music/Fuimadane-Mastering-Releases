# Fuimadane Mastering 0.6.0 — Linux Public Alpha

Free, open source, with optional donations. Derived from oXygen 1.2.3 by
Wamphyre (BSD 3-Clause; see LICENSE-oXygen.txt in this repository or LICENSE in the archive). This is an alpha, not a production
stability guarantee. The Windows and macOS builds are separate test previews.

## Linux x86-64

Build baseline: Ubuntu 24.04 LTS (glibc 2.39), generic x86-64 CPU. The
app is not claimed to support every Linux distribution or older glibc.
A modern desktop and compatible ALSA, fontconfig and FreeType libraries
are required. The package carries the audio codec and loudness libraries.
For Debian/Ubuntu, install runtime system dependencies if missing:

```sh
sudo apt install libasound2t64 libfontconfig1 libfreetype6 libx11-6 libxext6 libxinerama1 libxrandr2 libxcursor1 libxcomposite1 libxrender1 libxfixes3 libxkbcommon0
```

On older Ubuntu versions the ALSA package is called `libasound2`; check
that your system also meets the glibc requirement before installing.

### Standalone

Extract the complete archive. Launch `Standalone/Fuimadane Mastering`;
keep its neighbouring `lib` directory intact. The binary in this folder
has execute permission in the tar archive. The AppImage variant can be
run after `chmod +x Fuimadane-Mastering-0.6.0-Linux-x86_64.AppImage`.
If the desktop disallows FUSE, use `--appimage-extract-and-run` or use the
ordinary Standalone folder instead. No root installation is necessary.

### VST3

Copy the complete `VST3/Fuimadane Mastering.vst3` directory to `~/.vst3/`
and rescan plugins in your DAW. Do not copy just the executable .so.
The VST3 bundle includes the loudness library in its Resources/lib folder.
Test audio, parameter recall and export before using the alpha on client work.

### Workflow

Open/drop a WAV, FLAC, AIFF or MP3 in the standalone. Play and seek,
use Master Assist or build a rack, analyze LUFS, then export a new file.
Never overwrite your originals. Save settings as a preset or .fmsession.
Use A/B monitoring and the mastering report; true peak is estimated.

### Feedback

Include operating system, DAW or Standalone, version, audio format and
steps to reproduce. Do not upload private audio without permission.

## Source and licences

The matching full source archive accompanies the binary release at no
additional charge, including the project, exact JUCE source, and the
source packages for bundled audio libraries. See the included notices
and `LICENSE-FUIMADANE.md`. System libraries are supplied by the OS.
The AppImage runtime is separate from the mastering application; see the
runtime notices and sources in the corresponding source archive.
