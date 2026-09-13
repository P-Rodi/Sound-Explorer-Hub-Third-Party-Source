# 1.5.4 corresponding-source validation

The locally prepared application candidate was checked against this repository's
published [v1.5.4 source companion](https://github.com/P-Rodi/Sound-Explorer-Hub-Third-Party-Source/releases/tag/v1.5.4).

| Artifact | SHA-256 |
| --- | --- |
| Sound_Explorer_Hub_v1.5.4.zip | `8887bc52ca99e78a2946eda87ca748e73fa4c82c41a9cfa24b5502bf87ff775e` |
| Sound Explorer Hub.exe | `0336815e5fbb56345e6415df17cb848d6adf1481cafc0b964b778cab3b028311` |
| Sound_Explorer_Hub_v1.5.4_Third_Party_Source.zip | `5dfbe8a7bab9b3867e308ea4724b3e44e807e25bfa108809793a9ec6a0fa56df` |
| THIRD_PARTY_BINARY_MANIFEST.json in the application data folder | `5b50f703f7430b674aefbdcd5e0ca81a399b7c59653cfbbb860c3b7a4b74fb19` |

The source archive is 142,935,997 bytes. Its downloaded bytes, ZIP CRC, complete
internal checksums and source component inventory passed verification. The ten
upstream source archives and FFmpeg build information remain unchanged from 1.5.3.
The complete application manifest passed verification, and all 66 dependency
EXE/DLL/PYD files match the verified 1.5.3 package. Only the application EXE differs.
No dependency pins, source payloads, build recipes or published assets changed in
this documentation update. No proprietary application source is included here.

The exact candidate passed extracted-EXE startup, packaged Qt multimedia plugin
playback, packaged FFmpeg WAV/MP3/FLAC/OGG decoding/export, output-limit cleanup,
portable layout and license/source checks. Application source regression suites
also passed. The maintainer confirmed a Malwarebytes scan of the final candidate
with no detections; EXE and ZIP hashes were subsequently rechecked unchanged.
This scanner result is maintainer-reported, without an attached scanner log.

Manual listening and physical audio-device acceptance remain pending. The
application EXE is unsigned. Python 3.10.0 remains a runtime maintenance gap;
these checks are not an exhaustive dependency vulnerability audit or a security
guarantee. This source companion does not by itself announce publication of the
application candidate. The acceptance note inside the unchanged source archive
reflects its earlier build-time status; this document records later validation.
