# Minimal FFmpeg build for Windows x64

## Pinned source

- Project: FFmpeg
- Source commit:
  `2aefd64d4840a8555016a59dd7ac826974a307fc`
- Version family: 7.1.5
- Source:
  <https://github.com/FFmpeg/FFmpeg/commit/2aefd64d4840a8555016a59dd7ac826974a307fc>

## Configuration

The workflow cross-compiles Windows x64 shared libraries on Ubuntu using the
distribution's MinGW-w64 toolchain. It deliberately uses:

- `--enable-shared`
- `--disable-static`
- `--disable-autodetect`
- no `--enable-gpl`
- no `--enable-nonfree`
- no external codec libraries

FFmpeg's built-in audio decoders, filters, resampler, PCM encoder, and WAV
muxer remain enabled. This covers the Sound Explorer Hub operations:

- WAV, MP3, FLAC and OGG decoding;
- mono PCM decoding for waveform previews;
- `aresample`, `asetrate`, `atempo`, `areverse` and `aformat` filters;
- PCM signed 16-bit little-endian WAV output.

The workflow records the compiler, source commit, effective configure arguments,
binary hashes, and PE imports. It checks the generated configuration and the
DLLs imported by `ffmpeg.exe`. Compiler and system package updates can change
binary hashes even when the FFmpeg source revision stays the same.

## Rebuilding

1. Open **Actions** in this repository.
2. Select **Build minimal FFmpeg for Sound Explorer Hub**.
3. Choose **Run workflow**.
4. Download the `seh-ffmpeg-windows-x64-lgpl-shared` artifact.

The workflow is also triggered when its build definition or this document is
updated on the default branch.

The resulting runtime folder contains only `ffmpeg.exe`, its FFmpeg shared
DLLs, license texts, and build metadata.

## Verifying a runtime

In the extracted runtime folder, run `sha256sum --check --strict SHA256SUMS.txt`.
New builds exclude the checksum list itself. The workflow also verifies the
list before uploading its artifacts.

The original minimal runtime distributed with 1.4.41, 1.4.43 and 1.5.2 through
1.5.7 included an invalid self-entry in its nested FFmpeg checksum file.
For those historical copies, run
`grep -v '  \./SHA256SUMS\.txt$' SHA256SUMS.txt | sha256sum --check --strict`
from `Sound Explorer Hub_Data/ThirdParty/FFmpeg`. The outer release checksums
and the source ZIP checksums do not contain that self-entry. Version 1.4.42
used a different FFmpeg configuration. Refer to the version-specific file map.
