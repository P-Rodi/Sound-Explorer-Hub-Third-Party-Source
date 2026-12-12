# Sound Explorer Hub - Third-Party Source

This public repository provides corresponding source, reproducible build
information, notices, and checksums for LGPL/GPL components distributed with
the proprietary **Sound Explorer Hub** Windows application.

It does **not** contain the Sound Explorer Hub application source code.

## Release mapping

Each application release has a matching release here with the same version
tag. For example:

- application: `Sound_Explorer_Hub_v1.5.7.zip`
- corresponding source: release tag `v1.5.7`
- source archive:
  `Sound_Explorer_Hub_v1.5.7_Third_Party_Source.zip`

Open
[Releases](https://github.com/P-Rodi/Sound-Explorer-Hub-Third-Party-Source/releases)
and download the archive matching the application version.

The source archive maps every covered binary to its source archive, version,
distributed-binary licensing basis, complete-source licensing summary,
original URL, and SHA-256 checksum. Complete upstream source archives may
contain optional files under licenses that were not enabled in the distributed
binary; the manifest distinguishes those cases explicitly. Its structure is described in
[RELEASE_ARCHIVE.md](RELEASE_ARCHIVE.md), while
[SOURCE_COMPONENTS.json](SOURCE_COMPONENTS.json) records the exact upstream
versions, URLs and checksums for release 1.5.7.

The 1.5.7 companion retains the same dependency versions and upstream source
payloads as 1.5.6. The release metadata and internal checksums have been updated.
Archive SHA-256: `79abac77a6c5a91dd31e4178ae6be7567b6b7e17e6af0d740d075593c602172e`.

## Minimal FFmpeg build

Sound Explorer Hub uses a dedicated minimal FFmpeg build for decoding audio,
generating waveforms, and exporting modified audio as PCM WAV. The build:

- is based on an exact FFmpeg commit;
- uses dynamic/shared FFmpeg DLLs;
- enables no optional GPL or non-free components in the distributed binary;
- uses no external codec libraries;
- is built by the public GitHub Actions workflow in this repository.

See [FFMPEG_BUILD.md](FFMPEG_BUILD.md) and
[`.github/workflows/build-minimal-ffmpeg.yml`](.github/workflows/build-minimal-ffmpeg.yml).

## Licenses

The scripts and original documentation in this repository are licensed under
the MIT License. Third-party source code and binaries retain their respective
upstream licenses. The applicable license texts and notices are included in
each corresponding-source release archive.

This repository is maintained to satisfy open-source distribution obligations
without publishing the proprietary Sound Explorer Hub application code.

The portable dependency inventory was verified against 1.5.6. See [the 1.5.7 verification record](VALIDATION_1.5.7.md).
