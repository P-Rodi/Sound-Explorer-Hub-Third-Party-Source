# Sound Explorer Hub - Third-Party Source

This public repository provides corresponding source, reproducible build
information, notices, and checksums for LGPL/GPL components distributed with
the proprietary **Sound Explorer Hub** Windows application.

It does **not** contain the Sound Explorer Hub application source code.

## Release mapping

Each application release has a matching release here with the same version
tag. For example:

- application: `Sound_Explorer_Hub_v1.5.4.zip`
- corresponding source: release tag `v1.5.4`
- source archive:
  `Sound_Explorer_Hub_v1.5.4_Third_Party_Source.zip`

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
versions, URLs and checksums for release 1.5.4.

The 1.5.4 companion retains the same dependency versions and upstream source
payloads as 1.5.3; its release metadata and internal checksums are updated.
Archive SHA-256: `5dfbe8a7bab9b3867e308ea4724b3e44e807e25bfa108809793a9ec6a0fa56df`.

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

## Validation status for 1.5.4

The source payloads and FFmpeg build information match the verified 1.5.3
companion byte for byte. Application dependency pins are unchanged.
The final 1.5.4 portable candidate has been built and its complete binary inventory
verified. All 66 dependency EXE/DLL/PYD files match 1.5.3 byte for byte; only the
application EXE changed. Packaged multimedia/FFmpeg runtime checks and the
license/source audit passed. The maintainer reported no Malwarebytes detections
for the final candidate. Manual audio/hardware acceptance remains pending.

See [the exact artifact hashes and validation scope](VALIDATION_1.5.4.md).
The published source archive is unchanged; its build-time acceptance note predates
this validation update. This record applies only to the identified candidate and
does not certify future builds or the absence of dependency vulnerabilities.
