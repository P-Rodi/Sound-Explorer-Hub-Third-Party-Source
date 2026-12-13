# Sound Explorer Hub - Third-Party Source

This repository provides upstream sources, build information and checksums
for third-party components in the Sound Explorer Hub Windows distribution.
The proprietary application source stays separate.

## Download the sources

For **Sound Explorer Hub 1.5.7**, download both files from the
[matching release](https://github.com/P-Rodi/Sound-Explorer-Hub-Third-Party-Source/releases/tag/v1.5.7).

1. [Original third-party sources](https://github.com/P-Rodi/Sound-Explorer-Hub-Third-Party-Source/releases/download/v1.5.7/Sound_Explorer_Hub_v1.5.7_Third_Party_Source.zip)
2. [Qt Image Formats supplement and binary map](https://github.com/P-Rodi/Sound-Explorer-Hub-Third-Party-Source/releases/download/v1.5.7/Sound_Explorer_Hub_v1.5.7_Qt_Image_Formats_Supplement.zip)

For other versions, see [downloads and SHA-256 checksums by version](SUPPLEMENTS.md).
The supplements add the missing Qt Image Formats 6.11.1 sources for five
plugins. All original archives and their checksums remain unchanged.

## Identify the source of a library

Find its exact relative path in [BINARY_SOURCE_MAP.json](BINARY_SOURCE_MAP.json).
Use `source_file` to find the matching entry in [SOURCE_COMPONENTS.json](SOURCE_COMPONENTS.json).
It includes the upstream version, source URL, archive checksum and licensing
information. These two files on `main` describe the combined 1.5.7 downloads.
For older versions use the map inside that version's supplement.

The relative path distinguishes the FFmpeg libraries supplied with Qt
Multimedia from the standalone command-line runtime. Entries with a null
`source_file` identify separately supplied support libraries.
See [archive structure](RELEASE_ARCHIVE.md) and the
[1.5.7 verification record](VALIDATION_1.5.7.md).

## Minimal FFmpeg build

Sound Explorer Hub 1.5.7 uses a dedicated minimal FFmpeg build for decoding audio,
generating waveforms, and exporting modified audio as PCM WAV. The public
GitHub Actions workflow builds shared DLLs from a pinned FFmpeg commit with
automatic library detection disabled. It uses no external codec libraries
and leaves optional GPL and non-free components disabled.

See [FFMPEG_BUILD.md](FFMPEG_BUILD.md) and
[`.github/workflows/build-minimal-ffmpeg.yml`](.github/workflows/build-minimal-ffmpeg.yml).

## Licenses

The scripts and original documentation in this repository are licensed under
the MIT License. Third-party source code and binaries retain their respective
upstream licenses. The applicable license texts and notices are included in
each corresponding-source release archive.

This repository is maintained to satisfy open-source distribution obligations
without publishing the proprietary Sound Explorer Hub application code.
