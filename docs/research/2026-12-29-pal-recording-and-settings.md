# A7R V PAL recording and A7R VI settings

Reviewed December 29, 2026 KST. Sony Korea still lists 4.00 for ILCE-7RM5 and Sony Japan lists 1.02 for ILCE-7RM6. Dates below use KST. This review used public camera reports, screenshots and source files. [Sony Korea R5](https://www.sony.co.kr/electronics/support/e-mount-body-ilce-7-series/ilce-7rm5/downloads) · [Sony Japan R6](https://support.sony.jp/electronics/support/e-mount-body-ilce-7-series/ilce-7rm6/downloads)

## PAL 50p on the A7R V

**External report.** On December 28, alexdknv recorded a 12.48-second 3840 × 2560 file at 50p on an A7R V 4.00. The first take with the same menu selection was 3840 × 2160. The tester saw vertical stretching on the LCD and in the recorded material. Activation was intermittent after mode changes and power cycling. This updates the [December 26 emulator status](2026-12-26-a7rv-public-feature-status.md#arcane-lantern-recording-tests). [Test report and screenshots](https://github.com/ArcaneLantern/arcane-lantern-patch-kit/issues/16#issuecomment-8151832552)

The report identifies the PAL v6 menu in Patch Kit development build 52261411991, which GitHub associates with `next-0.3.2` at `d57da420be6a379f78f475210565cb90a2d23209`. The tester used XAVC HS 4K, a Sony FE PZ 28–135mm F4 G OSS, Super 35 off, lens OSS off, and breathing compensation on for the second take. The session also included Big 6 and HEVC 25p. [Build record](https://github.com/ArcaneLantern/arcane-lantern-patch-kit/actions/runs/52261411991)

**Direct observation of the published screenshots.** Both MediaInfo panels show constant 50.000 fps, HEVC Main 4:2:2 10 at Level 5.1 High tier, 201 Mb/s average and 204 Mb/s maximum. Both have one collapsed conformance error. The original MP4 tracks were unavailable in this report.

| MediaInfo screenshot | Duration | Picture | PNG bytes | PNG SHA-256 |
| --- | --- | --- | ---: | --- |
| [First take](https://github.com/user-attachments/assets/dbf5bead-d280-49d4-9ec1-74d120033cf9) | 13.44 s | 3840 × 2160, 16:9 | 53,941 | `a39ab32734d153b3b2a44a80e3b1af81e0b4d9ccb9d3815fa2933f74cbfad23b` |
| [Second take](https://github.com/user-attachments/assets/8293833d-95d0-465a-b629-db1b7311aeed) | 12.48 s | 3840 × 2560, 3:2 | 51,247 | `9489fc3f549e4db12754308762ef5f17d3cafe086fdef0c8b3e480f3ca1dd002` |

**HEVC calculation.** FFmpeg's H.265 table gives Level 5.1 limits of 8,912,896 luma samples per picture and 534,773,760 per second. Multiplying each displayed width by its height gives a lower bound for coded picture size. Multiplying by 50 gives the corresponding nominal sample rate. [FFmpeg level table](https://github.com/FFmpeg/FFmpeg/blob/455d3a768477bf1578ae85d8e6322bec898590f5/libavcodec/h265_profile_level.c#L22-L39) · [Picture-size check](https://github.com/FFmpeg/FFmpeg/blob/455d3a768477bf1578ae85d8e6322bec898590f5/libavcodec/h265_profile_level.c#L209-L214) · [ITU-T H.265](https://www.itu.int/rec/T-REC-H.265-202601-I/en)

| Displayed picture | Samples per picture | Samples per second | Level 5.1 comparison |
| --- | ---: | ---: | --- |
| 3840 × 2160 | 8,294,400 | 414,720,000 | Both displayed values fit |
| 3840 × 2560 | 9,830,400 | 491,520,000 | Picture exceeds limit by 917,504 samples (10.29%). Rate fits. |

**Inference and limits.** The second picture also exceeds Level 5.2's identical picture-size limit. The size discrepancy alone cannot explain both error counters. The expanded diagnostics, coded dimensions, parameter sets and frame timestamps would establish what each file actually signals. A fixed-camera grid comparison with identical focal length and breathing compensation would distinguish additional vertical scene coverage from stretching. Neither the amount of added field of view nor the cause of the distortion has been measured.

**Other modes.** On December 28 KST, alexdknv reported a separate 25p 3840 × 2560 recording with the lens OSS switch on. Stabilization effectiveness and the HEVC 25p module state in that earlier session remain uncertain. The 50p result covers OSS off. The separate NTSC 59.94p PR still reports occasional in-camera playback errors. [25p report](https://github.com/ArcaneLantern/arcane-lantern-patch-kit/issues/16#issuecomment-8126957220) · [Tester clarification](https://github.com/ArcaneLantern/arcane-lantern-patch-kit/issues/16#issuecomment-8151832552) · [NTSC PR #10](https://github.com/ArcaneLantern/a7rv-open-gate-test/pull/10)

## Camera support and language

**Direct source observation.** The Patch Kit master and December 28 development revision each contain 18 model directories including ILCE-7RM5. Both omit ILCE-7RM6. R6 Open Gate remains unverified. The R6 1.02 diagnostic issue remains open with zero replies, and the [earlier regional evidence](2026-12-26-settings-bursts-and-raw.md#language-evidence-by-market) still leaves English activation on a restricted body unverified. [Master catalogue](https://github.com/ArcaneLantern/arcane-lantern-patch-kit/tree/28a9de3e0e5e2881ea6fe4d46fb0d2bce82c0cff/catalogue/cameras) · [Development catalogue](https://github.com/ArcaneLantern/arcane-lantern-patch-kit/tree/d57da420be6a379f78f475210565cb90a2d23209/catalogue/cameras) · [R6 issue #773](https://github.com/ma1co/Sony-PMCA-RE/issues/773)

Camset 0.7.4 appeared on December 29 at 12:39 KST, after the daily 09:00 check recorded 0.7.3. The release and main have the same R5 4.00 definition, 3,292,245 bytes with SHA-256 `a896c89aea444f5e086db51e62e001cc3445643422c1cdfdf0e2140fcf037066`. Both omit R6. Repeating the [sorted proof comparison](2026-12-26-settings-bursts-and-raw.md#reproduction) with the two commits below produced the previous digest `c5babba4cff7b714d161804452d7fb519e529d0ad08b20df71dce3775b07e831` twice. The 311 R5 records with validation evidence include the same seven Recognition Target values. [Release notes](https://github.com/camset-dev/camset/releases/tag/v0.7.4) · [Release 5b11545](https://github.com/camset-dev/camset/tree/5b1154526864c39e2102a6ffe926897100b41db0/editor/definitions) · [Main 7a25db3](https://github.com/camset-dev/camset/tree/7a25db32385c694191aec1eda3fba0020df677fb/editor/definitions)

## RAW bit depth and AF-C

**Sony documentation.** Sony describes 14-bit still RAW with the following 12-bit exceptions. These are specifications for recorded images. A decoder's output buffer width is a separate measurement.

| Body | Sony's documented 12-bit condition |
| --- | --- |
| A7R V | Continuous shooting with standard Compressed RAW. The note gives no shutter-type qualifier. [R5 File Format](https://helpguide.sony.net/ilc/2230/v1/en/contents/TP0003057048.html) |
| A7R VI | Continuous shooting with standard Compressed RAW and electronic shutter together. Sony lists Compressed (HQ) separately. [R6 File Format](https://helpguide.sony.net/ilc/2620/v1/en/contents/201h_file_format.html) · [Japanese guide](https://helpguide.sony.net/ilc/2620/v1/ja/contents/201h_file_format.html) |

On R6, all four electronic burst positions can be assigned 30, 20, 15, 10 or 5 fps. At the **20 fps setting** Sony caps Lossless Comp and Compressed (HQ) at 15 fps. Any report of burst cadence needs the selected numerical rate, RAW variant and lens. The Japanese AF-C table also lists SEL50F18F in both the 20 and 15 fps groups, reproducing the [US and Canadian ambiguity](2026-12-26-settings-bursts-and-raw.md#burst-speed-and-af-tracking). The exact maximum for that lens remains open. [Sony burst speed settings](https://helpguide.sony.net/ilc/2620/v1/en/contents/201h_drivemode_dial_setting.html) · [Sony Japan lens table](https://support.sony.jp/electronics/support/articles/con/DITU26200501)

## December 30 follow-up

**Direct observations, 11:03 KST.** The 09:00 daily review completed. Sony lists R5 4.00 and R6 1.02. Both Patch Kit branches still point to the [catalogue revisions above](#camera-support-and-language). Issue #16 has 21 comments. Its latest reply is static analysis, so intermittent R5 50p activation and vertical stretching remain unresolved. R6 issue #773 has zero replies. English menu activation on a restricted R6 and R6 open gate remain unverified. [Sony R5](https://www.sony.com/electronics/support/product/ilce-7rm5/downloads) · [Sony R6](https://www.sony.co.kr/electronics/support/e-mount-body-ilce-7-series/ilce-7rm6) · [50p follow-up](https://github.com/ArcaneLantern/arcane-lantern-patch-kit/issues/16#issuecomment-8163690146) · [R6 diagnostics](https://github.com/ma1co/Sony-PMCA-RE/issues/773)

**Settings and AF.** Camset 0.7.5, released at 08:13 KST, improves editor navigation. Repeating the R5 checks at release commit `d219b61b61610c0b619b9923a18b6dad51aab671` returned the same file and proof digests as 0.7.4, with 311 measured and 2,531 unverified entries. The definition directory still lacks ILCE-7RM6. The December 30 Hearts-Ace update changes licensing and documentation. Its R5 4.85 receipt still reports `device_acceptance_tested: false`. [Camset release](https://github.com/camset-dev/camset/releases/tag/v0.7.5) · [Definitions](https://github.com/camset-dev/camset/tree/d219b61b61610c0b619b9923a18b6dad51aab671/editor/definitions) · [Hearts-Ace update](https://github.com/Hearts-Ace/sony-a7r5-custom-firmware/commit/bdfb59a63892ff8e2161f4c803341492336e9216) · [Receipt](https://github.com/Hearts-Ace/sony-a7r5-custom-firmware/blob/bdfb59a63892ff8e2161f4c803341492336e9216/publication/4.85/validation.json)

**External report.** On December 29, naritai-pro released ARW Preview Tools 1.0.0 for Windows 11 x64. The author reports R6 embedded JPEG previews at 9984 × 6656 and 6528 × 4352. The viewer reads the full preview from IFD2 with an IFD0 fallback. Even a full-resolution preview can come from the embedded JPEG. For decoded RAW pixel checks, see the [DNGLab experiment](2026-12-29-raw-decoding.md). The Windows tools were reviewed from source only. [Release](https://github.com/naritai-pro/ARW-Preview-Tools/releases/tag/v1.0.0) · [Tested camera](https://github.com/naritai-pro/ARW-Preview-Tools/blob/9d7f35c9d99aead74b7d38b0b2c4f89c99a676b3/README.md#image-quality-and-compatibility) · [Viewer source](https://github.com/naritai-pro/ARW-Preview-Tools/blob/9d7f35c9d99aead74b7d38b0b2c4f89c99a676b3/viewer/Extract.cpp#L161-L165)
