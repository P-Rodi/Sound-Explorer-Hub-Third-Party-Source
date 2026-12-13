# Release source archive

## Existing releases

The original ZIP and the matching [supplement](SUPPLEMENTS.md) together
provide the upstream archives and binary map. Each ZIP has its own
`SOURCE_COMPONENTS.json` and internal `SHA256SUMS.txt`. The supplement also
records the original archive's SHA-256 so the two files can be paired.
Use the version-specific downloads on the release page.

## Building a combined archive

The current builder creates a single ZIP with all listed source components.
For the next release, update the product version and source entries in
`SOURCE_COMPONENTS.json`, the per-file hashes and paths in
`BINARY_SOURCE_MAP.json`, and the release number in `SOURCE_ARCHIVE_README.md`.
Provide the original source tarballs in `downloads/` and the matching FFmpeg
source artifact contents in `ffmpeg-info/`. Use a new output directory.

```text
python tools/build_source_archive.py --downloads downloads --ffmpeg-build-info ffmpeg-info --output-dir build/Sound_Explorer_Hub_v1.5.7_Third_Party_Source --zip artifacts/combined-1.5.7.zip
```

The example produces a local combined archive with a different checksum
from either historical download. The builder checks the source filenames,
component mappings, hashes and ZIP integrity. Compare the complete map
against the actual portable inventory before publication.

## File mapping

Each entry in `BINARY_SOURCE_MAP.json` contains the portable-relative path,
binary SHA-256, component name and source archive name. For each covered file,
look up that archive in the component manifest to find its version, licensing
basis, upstream location and SHA-256. Null source entries mark runtime support
libraries without a dedicated source archive in this collection.

The source ZIP includes the FFmpeg snapshot and build metadata, Qt Base,
Qt Image Formats, Qt Multimedia, Qt Translations, PySide6/Shiboken6, the
separate FFmpeg 7.1.3 sources for Qt Multimedia and the remaining packaging
and Python sources. Complete upstream archives can contain optional code
under different licenses. The manifest distinguishes the distributed binary
from the complete upstream tree.
