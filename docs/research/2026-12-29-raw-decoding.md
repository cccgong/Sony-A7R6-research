# Decoding Sony A7R V and VI files with DNGLab 0.9.0

December 29, 2026. **Direct observation.** The [December 26 geometry comparison](2026-12-26-settings-bursts-and-raw.md#raw-decoder-coverage-and-dimensions) inspected published metadata. This run decoded public ARW files, checked their pixels against the project's test results, converted them to lossless DNG, then reopened both formats. All work ran on local files.

| Sample set | Files | DNGLab 0.8.0 decoded | DNGLab 0.9.0 decoded | Matching DNG round trips |
| --- | ---: | ---: | ---: | ---: |
| R5 lossless, compressed and uncompressed | 9 | 9 | 9 | 9 |
| R6 lossless | 4 | 4 | 4 | 4 |
| R6 Compressed | 4 | 0 | 4 | 4 |
| R6 Compressed (HQ) | 4 | 0 | 4 | 4 |

The [0.9.0 release](https://github.com/dnglab/dnglab/releases/tag/v0.9.0) shipped the [ARW6 decoder](https://github.com/dnglab/dnglab/pull/825) on December 26 at 20:21 KST. Version 0.8.0 exited 7 on all eight compressed R6 files, reporting an unknown ILCE-7RM6 camera in mode `arw6`. Its other 13 checks exited 0 and matched the 0.9.0 reference values. All 21 version 0.9.0 decodes, conversions, and DNG reads exited 0. Each input and its DNG matched the same upstream pixel checksum and the earlier geometry table. Core Image rendered all 42 files with the expected oriented dimensions.

**Scope.** The EXIF software strings identify R5 v1.00 and R6 v1.01. All samples report `SequenceNumber = Single`. The results establish decoder behavior for these files. The [current firmware and continuous-shooting bit-depth conditions](2026-12-29-pal-recording-and-settings.md#raw-bit-depth-and-af-c) need separate samples from R5 4.00 and R6 1.02. No camera was connected for these checks.

## Why the distinction between RAW modes matters

**Direct observation.** The two R5 lossless M photos have identical decoded array dimensions (6656 × 4608) and identical default crop sizes (6240 × 4160). They differ in both the source pixel layout and the type of DNG that results.

| R5 M-size fixture | ARW SubIFD interpretation | ARW BitsPerSample | DNG interpretation | Crop origin |
| --- | --- | --- | --- | --- |
| Full frame | YCbCr | 15, 15, 15 | Linear Raw | 20, 12 |
| Super 35 | Color Filter Array | 14 | Color Filter Array | 16, 10 |

The two R5 lossless S inputs also use YCbCr and produce Linear Raw DNGs. For these samples a reader that supports only mosaic data needs a separate path for three-channel images. The R6 standard and HQ samples both report `Sony Compressed RAW 2` under `SonyRawFileType`. The Sony Quality field distinguishes the two. Those distinctions are useful when diagnosing why one file opens and another file from the same model fails.

## Reproduction

The [measurement CSV](../../data/2026-12-29-dnglab-decode.csv) records the public sample paths, input sizes and SHA-256, the EXIF software labels, process exit codes, and decoded pixel checksums. Files are identified relative to the [RawDB](https://rawdb.dnglab.org/) Sony directory. RawDB returned HTTP 429 on four downloads. All four completed after the requested retry interval. The input files total 1,223,114,752 bytes. The cameras' sales regions are unknown.

| Unmodified macOS arm64 release | ZIP SHA-256 | Executable SHA-256 |
| --- | --- | --- |
| [0.8.0](https://github.com/dnglab/dnglab/releases/tag/v0.8.0) at [ae01bcb](https://github.com/dnglab/dnglab/tree/ae01bcb2d0f8a74f9dfbb9f7b5c7e315c8e668b7) | `ee70805cb60f18d5ed62548c4e595f6cee0a33407e15358eb1766a46afc1c16e` | `b75d19965db19eae66d50ed97b10512208379b48a6006949a7266f1515b0e683` |
| [0.9.0](https://github.com/dnglab/dnglab/releases/tag/v0.9.0) at [1da3b50](https://github.com/dnglab/dnglab/tree/1da3b50034e37aa57b6d15a16d9567ae15234d50) | `dee565082f0404308ab4bf896f2d68d5ea9f2ece53cadb92939f9fdda3ef8a78` | `80aa0495e88bd0e5a0ddc41fa58806e93522cd219a2109bb45d9ffb56599e397` |

Both archive digests matched the corresponding GitHub release metadata. The host ran macOS 27.2.1 on arm64 with ExifTool 13.68, GitHub CLI 2.108.0, Node.js 26.15.1 and Apple Swift 6.4.4. To reproduce a row in an empty working directory with 0.8.0 under `old/` and 0.9.0 in the working directory, set `sample` to the CSV's relative path.

```sh
file=${sample##*/}
ref=1da3b50034e37aa57b6d15a16d9567ae15234d50
curl -fsSL "https://rawdb.dnglab.org/api/download/Sony/$sample" -o "$file"
shasum -a 256 "$file"
exiftool -T -Model -Software -Quality -SubIFD:SonyRawFileType \
  -SubIFD:PhotometricInterpretation -SubIFD:BitsPerSample -Sony:SequenceNumber "$file"
./old/dnglab analyze --raw-checksum "$file"
./dnglab analyze --raw-checksum "$file"
gh api -H 'Accept: application/vnd.github.raw+json' \
  "repos/dnglab/dnglab/contents/rawler/data/testdata/rawdb/Sony/$sample.digest.txt?ref=$ref"
./dnglab convert --compression lossless --dng-preview false --dng-thumbnail false \
  --embed-raw false "$file" "$file.dng"
./dnglab analyze --raw-checksum "$file.dng"
./dnglab analyze --meta --json "$file"
./dnglab analyze --meta --json "$file.dng"
```

DNGLab's `--raw-checksum` uses MD5 for the decoded pixel data. SHA-256 identifies the original file bytes. Compare `data.metadata.rawParams` for array dimensions and crop coordinates. R5 metadata analysis logged a lens lookup warning and fell back to EXIF lens data. The conversion settings omit the original ARW, the preview and the thumbnail. The checksum and crop checks say nothing about color accuracy or complete metadata preservation.

## Independent rendering check

Apple's December 4 [system RAW support list](https://support.apple.com/en-us/127493) includes both camera models. On this host we rendered each source ARW and each DNG with Core Image at scale 1, using the default decoder and orientation. The check required a valid image, access to rendered bytes, more than one first-byte value on a 64-pixel grid, and dimensions matching the expected crop after orientation. The two Core Image columns give width × height for successful renders. This checks rendering and orientation. It does not compare rendered colors or identify the underlying decoder Apple uses for each file.

The following Swift probe takes an ARW and its DNG as arguments. The last column counts distinct sampled byte values.

```swift
import Foundation
import CoreImage

let context = CIContext(options: [.cacheIntermediates: false])
for name in CommandLine.arguments.dropFirst() {
    autoreleasepool {
        guard let filter = CIRAWFilter(imageURL: URL(fileURLWithPath: name)) else {
            print(name, "no-filter", separator: ",")
            return
        }
        filter.scaleFactor = 1
        guard let image = filter.outputImage else {
            print(name, "no-output", separator: ",")
            return
        }
        guard let frame = context.createCGImage(image, from: image.extent),
              let data = frame.dataProvider?.data,
              let bytes = CFDataGetBytePtr(data) else {
            print(name, "render-failed", separator: ",")
            return
        }
        var levels = Set<UInt8>()
        for y in stride(from: 0, to: frame.height, by: 64) {
            for x in stride(from: 0, to: frame.width, by: 64) {
                levels.insert(bytes[y * frame.bytesPerRow + x * frame.bitsPerPixel / 8])
            }
        }
        print(name, levels.count > 1 ? "rendered" : "flat", frame.width, frame.height, levels.count, separator: ",")
    }
}
```
