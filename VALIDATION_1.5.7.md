# Sound Explorer Hub 1.5.7 source verification

All 66 dependency binaries in the 1.5.7 Windows x64 portable package match 1.5.6 byte for byte. Packaged Qt Multimedia playback and standalone FFmpeg decoding and export passed.

The upstream source archives and FFmpeg build payload match the 1.5.6 companion. The versioned manifest, README, and internal checksums were verified.

Archive SHA-256 `79abac77a6c5a91dd31e4178ae6be7567b6b7e17e6af0d740d075593c602172e`

## Qt Image Formats supplement

The original archive omitted the Qt Image Formats module. Download the
[matching supplement](https://github.com/P-Rodi/Sound-Explorer-Hub-Third-Party-Source/releases/download/v1.5.7/Sound_Explorer_Hub_v1.5.7_Qt_Image_Formats_Supplement.zip) along with that ZIP. It adds five plugins'
sources, codec and license notices and a map covering all 66 dependency
binaries. The source set passes the portable inventory check when the two
archives are checked together. An audit with only the original 1.5.7 ZIP
fails the missing-module check.

Supplement SHA-256 `9229dbbcf4773d9018cd036870b91301a86349a30fbe6a8a913018f9f4ba8c75`
