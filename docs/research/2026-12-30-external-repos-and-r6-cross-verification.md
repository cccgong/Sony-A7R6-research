# External BIONZ XR2 research audit and A7R VI binary cross-verification

Date: 2026-12-30  
Scope: Public GitHub repositories, pull requests, and issues covering Sony A7R VI (`ILCE-7RM6`, 1.02), A7 V (`ILCE-7M5`, 2.00), BIONZ XR2 (`CXD90201`), and ARW 6.0, cross-verified offline against unmodified local firmware extractions.  
Structured dataset: [2026-12-30-xr2-subsystems-and-cross-verification.json](../../data/2026-12-30-xr2-subsystems-and-cross-verification.json)

## Summary

1. **Direct observation — `BK4 0x00280030` is a Frontcon battery-end calibration table, not a CFexpress PCIe Gen3 ×1 preset.** Independent cross-verification of [Yangzhihong23/a7rvi-firmware-notes](https://github.com/Yangzhihong23/a7rvi-firmware-notes) (`f2ebf447`, 2026-12-09) confirmed all three `cpapp-b.bin` Thumb-2 checks (SHA-256, burst interval selection at `0x0B776082`, `AfCalc` at `0x0B579246`, and AED wait comparison at `0x0B3B3538`) and the raw bytes `03 01 03 01` at `0x00280030 + 0x06` across all 28 R6 BK4 banks. However, tracing the actual consumer in R6 `cpapp-b.bin` disproves the working CFexpress PCIe interpretation: `0x00280030` is a 12×5 `uint16_t` array loaded by `0x0B92E2BE` (table `0x0BC1DD5C` entry 6 -> RAM `0x0C4E23EA`) and indexed at `0x0B92E8E6` (`ldrh.w r3, [r5, #0x240]`) to assemble Frontcon `HWEndData` power-management packets. All 12 rows repeat `[66, 66, 66, 259, 259]` (`259 = 0x0103`, little-endian `03 01`), and the SD-only α6700 (zero CFexpress slots) shares the exact same `0x00280030` bytes (`[69, 69, 69, 69, 69]` × 12) as the A7 V.
2. **Direct observation — actual R6 PCIe/CFexpress telemetry sits in `libInfraMediaCommon.so`, `linux.dtb`, and `kemco.txt`.** `libInfraMediaCommon.so` never references BK4 subsystem `0x0028`; it uses subsystems `0x00D5` and `0x00FA`, queries host PCIe state via ioctl `0xC00C630B`, decodes link speeds `1..4` to `2.5 / 5.0 / 8.0 / 16.0 GT/s` (Gen1 through Gen4) from a table at `0x50700`, compiles both CFexpress VPG P4 and VPG P5 modules, and adds R6-only `[TK1] MinWriteSpeed_Seq16M_ES` and `MinWriteSpeed_Seq4M` diagnostics. Physical slot link negotiation (`LnkSta`) on hardware remains **Unverified**.
3. **Direct observation — cross-verification of `van4erbrn-ai/ILCE-7M5-CXD90201` architectural findings on R6 1.02.** Reviewing only hardware/codec/sensor architecture sections of [van4erbrn-ai/ILCE-7M5-CXD90201](https://github.com/van4erbrn-ai/ILCE-7M5-CXD90201) (`60fe1f33`, 2026-12-23), we verified that `libmpr.so`'s 22-entry `VideoParamComb` table is byte-for-byte identical between R6 (`0x36F248`) and A7 V (`0x36E1C8`) with no 3:2 Open Gate entries; both R6 and A7 V `cpapp-b.bin` images contain `DualGain` handling (`DualGainHcLcCorrect` on R6, `DualGain adjustment value` on A7 V, absent on R5) and G7 hardware LLVC/X-OCN interconnect ports (`PBL_AIC_PORT_G7_LLVC_CP_R0/W0`, `PG_LLVC`, `HLG_LLVC`, `FW: XOCN_TYPE[%d]`, absent on R5).
4. **External report + Direct observation — open-source ARW 6.0 ("Compressed RAW 2") decoders converge on SMPTE RDD 34:2015 LLVC.** Between 2026-12-13 and 2026-12-28, `NarrativeApp/LibRaw#7` (merged Dec 20) ported A7 V and A7R VI ARW 6.0 support onto LibRaw 0.22.3, `inexin/Egami#632` (merged Dec 19) shipped a clean-room ARW 6.0 decoder (`TIFF Compression 32766`) explicitly implementing SMPTE RDD 34:2015 LLVC (corroborating our earlier direct observation of `STILL_RAW_FORMAT_XOCN` / `STILL_XOCN_HQ` and `LLVC` tables in XR2 firmware), `kuolas/raw-files#392` (merged Dec 23) documented LibRaw's `202611` snapshot vs `0.22.3` split, `storytold/craft-libs` advanced sparse ARW 6.0 header probing (`#7290`) and pre-demosaic ILCE-7RM6 lateral CA correction (`#1877`), and `Saschl/alpha-gps#387` (merged Dec 20) listed community-confirmed BLE GPS tagging on the A7R VI.

## Cross-verification of Yangzhihong23 A7R VI notes

We audited [Yangzhihong23/a7rvi-firmware-notes](https://github.com/Yangzhihong23/a7rvi-firmware-notes) at commit `f2ebf447e1a7725b6d40b4e0d594a7b811711d0d` (2026-12-09), covering `docs/01-lens-and-burst.md` through `docs/05-link-and-write-throughput.md`, `tools/reproduce_cpapp_checks.py`, and `tools/verify_bk4.py`.

**Direct observation**: Our unmodified R6 1.02 `cpapp-b.bin` (`19,746,528` bytes, extracted from `nflasha8.gz`) has SHA-256 `f1dc9fc587584dd8c0785dddfab80941508ac992beb034465dfad86a19bd1ef0`, matching `Yangzhihong23`'s recorded `IMAGE_SHA256` exactly. Disassembling the target virtual addresses (base `0x0AE00000`, ARMv7 Thumb-2) independently verified all three `cpapp-b.bin` findings:

| Claimed check (`Yangzhihong23`) | Verified VA (base `0x0AE00000`) | Direct observation in local R6 1.02 `cpapp-b.bin` | Status |
| --- | --- | --- | --- |
| Exposure marker interval selection (`01-lens-and-burst.md`) | `0x0B776082`..`0x0B776158` | Loads primary interval `[r5, #0xc94]` and optional associated interval `[r1, #0x4478]`, picks the larger via `cmp r0, r2; it hi; movhi r2, r0`, requires `[r6] == 4`, then maps interval in ms to speed code (`8 -> 120`, `16 -> 60`, `33 -> 30`, `50 -> 20`, `66 -> 15`, `100 -> 10`, `200`/fallback `-> 5`, `0`/other state `-> 0`). | Verified |
| `AfCalc` string reference (`02-autofocus.md`) | `0x0B579246`..`0x0B57924E` | `movw r2, #0x8218; movt r2, #0xbd8` loads `0x0BD88218` (`"AfCalc"`); the adjacent branch at `0x0B579260` loads `0x0BDEBFCB` (`"EbcCalc"`). | Verified |
| AED latched-request wait threshold (`03-ae-and-aed.md`) | `0x0B3B3526`..`0x0B3B356A` | 64-bit subtraction `subs.w r1, r8, r1; sbc.w r2, r6, r2; subs r0, r1, r0; sbcs r0, r2, #0; bhs #0xb3b356a`. Fall-through at `0x0B3B353A` references `0x0BD5A47B` (`">>> [AED] Send StartDetection"`); branch target `0x0B3B356A` references `0x0BD5A499` (`"Skip latched StartDetection "`), both logging source file `0x0BD3084F` (`"sequence_monitoring.cpp"`). | Verified |
| BK4 `0x00280030` bytes `+0x06..+0x09` = `03 01 03 01` (`04-cfexpress-gen3.md`) | All 28 BK4 banks (14 files) | All 28 checksum-valid banks contain `03 01 03 01` at `+0x06..+0x09`, **but the working "two Gen3 ×1 CFexpress slots" interpretation is refuted below**. | Bytes verified; PCIe interpretation refuted |

## BK4 0x00280030 is Frontcon battery-end data, not CFexpress PCIe

`Yangzhihong23/a7rvi-firmware-notes/docs/04-cfexpress-gen3.md` explicitly labeled its interpretation of `BK4 0x00280030` bytes `+0x06..+0x09` (`03 01 03 01` as two CFexpress Gen3 ×1 slots) as a provisional working hypothesis pending identification of the firmware consumer. Two independent lines of **Direct observation** refute that interpretation.

### Cross-model BK4 0x00280030 comparison

Every inspected camera stores a 128-byte record at `0x00280030` structured as **12 rows × 5 little-endian `uint16_t` entries** (120 bytes) followed by 8 zero bytes:

| Model (firmware) | CFexpress Type A slots | Backup files / valid BK4 banks | Bytes `+0x06..+0x09` | Row 0 (`uint16_t[5]`) | Distinct rows across 12 rows | Adjacent strings `0x00280037` / `0x00280038` |
| --- | ---: | --- | --- | --- | --- | --- |
| A7R VI (`1.02`) | 2 | 14 / 28 | `03 01 03 01` | `[66, 66, 66, 259, 259]` | 1 (all 12 rows identical) | `"Anton"` / `"Digital"` |
| A7 V (`2.00`) | 1 | 17 / 34 | `45 00 45 00` | `[69, 69, 69, 69, 69]` | 1 (all 12 rows identical) | `"Anton"` / `"Digital"` |
| α6700 (local ref) | **0 (SD only)** | 12 / 24 | `45 00 45 00` | `[69, 69, 69, 69, 69]` | 1 (all 12 rows identical) | `"Anton"` / `"Digital"` |
| A7R V (`4.00`) | 2 | 12 / 24 | `62 00 62 00` | `[95, 95, 98, 98, 98]` | 3 (`[95,95,98,98,98]`, `[69×5]`, `[75,75,77,77,77]`) | empty / empty |

Three facts stand out immediately:
- On R6 1.02, `03 01 03 01` is not unique to offset `+0x06..+0x09`: the 10-byte row `42 00 42 00 42 00 03 01 03 01` (`[66, 66, 66, 259, 259]`) repeats **12 times** across bytes `0x00..0x77`. Each `03 01` pair is the little-endian 16-bit integer `0x0103` (`259`).
- The SD-only **α6700**, which has no CFexpress slot or PCIe card interface, carries the exact same 128-byte `0x00280030` payload (`[69, 69, 69, 69, 69]` × 12) as the single-CFexpress **A7 V**.
- Adjacent records in subsystem `0x0028` store battery/power metadata, including `0x00280037` (`"Anton"`, Anton/Bauer battery profile label) and `0x00280038` (`"Digital"`, InfoLITHIUM / digital battery label), voltage-like 12×5 `uint16_t` tables (`0x00280023`, `0x00280025`), and temperature/percentage thresholds (`0x00280028`, `0x00280029`).

### Traced binary consumer in R6 1.02 `cpapp-b.bin`

**Direct observation**: Disassembly of R6 1.02 `cpapp-b.bin` locates the exact loader and consumer of `BK4 0x00280030`:

1. **Table loader (`0x0B92E2BE`, called from `0x0B92CC70`)**: Iterates over a 39-entry descriptor table at `0x0BC1DD5C` (`{uint32_t bkid, uint32_t ram_dst, uint32_t size}`) covering `0x00280020..0x00280052`, copying all 39 records into a contiguous RAM structure anchored at `0x0C4E20B0` (array block base `0x0C4E20B0 + 0xFA = 0x0C4E21AA`). Entry `[06]` at `0x0BC1DDA4` is `{0x00280030, 0x0C4E23EA, 0x80}` (`0x0C4E21AA + 0x240`, 128 bytes).
2. **Packet builder (`0x0B92E862`..`0x0B92EAC4`)**: Bounds the row index `fp` to `< 12` (`cmp r1, #0xc`), computes `row * 5 + col` for both 8-bit (`r4`) and 16-bit (`r5 = 0x0C4E21AA + (fp * 5 + col) * 2`) subsystem `0x0028` tables, and packs the selected cells into a Frontcon power-management message buffer (`r6`, adjacent to strings `HOSTtoHWEndData2`, `SendHWEndData`, `SendHWEndData2`, and `initFrontconInitData` at `0x0BE458AF..0x0BE4591D`):
   - `0x0B92E8B0`: `ldrh.w r8, [r5, #0x80]` (`0x00280025` -> `r6[0x39..0x3A]`)
   - `0x0B92E8C8`: `ldrh.w ip, [r5, #0x100]` (`0x00280023` -> `r6[0x3B..0x3C]`)
   - `0x0B92E8D8`: `ldrh.w r0, [r5, #0x180]` (`0x00280027` -> `r6[0x3D..0x3E]`)
   - `0x0B92E8E6`: **`ldrh.w r3, [r5, #0x240]` (`0x00280030` -> `r6[0x3F..0x40]`)**
   - `0x0B92E8F4`: `ldrh.w r8, [r5, #0x2c0]` (`0x00280032` -> `r6[0x41..0x42]`)
   - `0x0B92EAA6`: when modifier flag `[sb, #0x2d4] == 1`, `ldrh.w r0, [r5, #0x640]; add r3, r0` adds the matching `uint16_t` offset from **`0x00280031`** (`0x0C4E27EA`) to the `0x00280030` value before rewriting `r6[0x3F..0x40]`.

This closes the open question in `Yangzhihong23/a7rvi-firmware-notes/docs/04-cfexpress-gen3.md`: there is no handoff from `BK4 0x00280030` to `pcie-lin.c` because `0x00280030` is a 12×5 `uint16_t` Frontcon battery-end parameter table.

## Actual R6 CFexpress and PCIe telemetry paths

**Direct observation**: Inspecting the media and boot layers in R6 1.02 clarifies where PCIe and CFexpress control actually reside:

- **`libInfraMediaCommon.so`** (`439,536` bytes, SHA-256 `8ec4eda3fe8bd5539b500989dbc8671c74f2fff5dbe09bfaa892252b5b86216d`) contains **zero references** to BK4 subsystem `0x0028`. Its `Backup_read*` calls access BK4 subsystem `0x00D5` (165 media-parameter records, via `mcmn_param_init`/`mcmn_param_reset`) and four 8-byte buffer addresses in subsystem `0x00FA` (`0x00FA002A`, `0x00FA005F`, `0x00FA021B`, `0x00FA021C`, via `mcmn_buf_init`).
- **`mcmn_rmcmnd_get_hostpcilink_info`** (`0x48EF8`) queries host PCIe link speed and width via ioctl `0xC00C630B`, and **`mcmn_drv_nvme_decodelinkspeed`** (`0x32B20`) indexes a 4-entry `uint64_t` bitrate table at VA `0x50700`:
  - code `1` -> `2,500,000,000` (2.5 GT/s, PCIe Gen1)
  - code `2` -> `5,000,000,000` (5.0 GT/s, PCIe Gen2)
  - code `3` -> `8,000,000,000` (8.0 GT/s, PCIe Gen3)
  - code `4` -> `16,000,000,000` (16.0 GT/s, PCIe Gen4)
- **VPG and write-speed checks**: Both R6 1.02 and A7 V 2.00 compile `MediaCommon_Drv_Nvme_VPG_P4.c` (VPG 4.0 / VPG400) and `MediaCommon_Drv_Nvme_VPG_P5.c` (VPG 5.0, introduced with CFexpress 4.0). R6 1.02 additionally includes two `[TK1]` media diagnostics absent from A7 V 2.00: `[TK1] MinWriteSpeed_Seq4M` and `[TK1] MinWriteSpeed_Seq16M_ES`.
- **DTB, kernel boot parameters, and CP firmware**: `linux.dtb` enables 5 `cxd,pcie-rc` nodes (`lin-pcie-ch` `0..4`) with **no `max-link-speed` property**. `kemco.txt` sets `pcie.speed0=1` (CH0 only) and configures card-detect/reset GPIOs for CH1 (`pcie.prsnt1=67,6`, `pcie.perstR1=11,0`) and CH2 (`pcie.prsnt2=67,5`, `pcie.perstR2=11,1`) with no `pcie.speed1` or `pcie.speed2` override. `cpapp-b.bin` also carries PCIe 4.0 controller diagnostics (`PCIE4LC`, `PCIE4LF`, `pcie_com_api_speed_change`, `PCIE_CAP_LINK_SPEED`).
- **Unverified**: Because the kernel driver, `libInfraMediaCommon.so`, and `cpapp-b.bin` all support decoding 16 GT/s (Gen4), static analysis alone cannot establish whether the physical R6 CFexpress Type A slots negotiate Gen3 ×1 or Gen4 ×1 on hardware; on-camera `LnkSta` measurements remain necessary.

## Cross-verification of van4erbrn-ai CXD90201 architectural findings

We reviewed [van4erbrn-ai/ILCE-7M5-CXD90201](https://github.com/van4erbrn-ai/ILCE-7M5-CXD90201) at commit `60fe1f33c9ca728f24369a769c4c047f8a09d1cd` (2026-12-23), strictly limiting scope to its hardware, codec, sensor-mode, and imaging architecture claims (excluding unrelated security-audit sections).

**Direct observation** comparing R6 1.02 (`ILCE-7RM6`) against A7 V 2.00 (`ILCE-7M5`) and R5 4.00 (`ILCE-7RM5`):

| Architectural area (`van4erbrn-ai` A7 V report) | Local A7 V 2.00 verification | Local R6 1.02 comparison | Local R5 4.00 comparison |
| --- | --- | --- | --- |
| `libmpr.so` `VideoParamComb` table (22 entries × 24 bytes, no 3:2 Open Gate) | Verified at VA `0x36E1C8` (`22 × 24` bytes; includes 8K 4:2:0/4:2:2, DCI 4K, 16-bit external RAW, no 3:2). | **Byte-for-byte identical** 22-entry table at VA `0x36F248`. | Different earlier BIONZ XR table. |
| Native LLVC / X-OCN hardware codec hooks | `appFw.so` has `STILL_RAW_FORMAT_XOCN`, `STILL_XOCN_HQ`, `STILL_XOCN_CONT_SHOOTING`, `SELECT_CODEC_X_OCN_{LT,LL1,LL2}`, `MCODEC_0..3`; `cpapp-b.bin` has `PBL_AIC_PORT_G7_LLVC_CP_R0/W0`, `PG_LLVC`, `HLG_LLVC`, `FW: XOCN_TYPE[%d]`, `bwlimit_raw(XOCN)`. | Identical `appFw.so` X-OCN/still-XOCN enums and `cpapp-b.bin` `PBL_AIC_PORT_G7_LLVC_CP_R0/W0`, `PG_LLVC`, `HLG_LLVC`, `FW: XOCN_TYPE[%d]`. | `appFw.so` has only `SELECT_CODEC_X_OCN_{LT,LL1,LL2}` and `MCODEC_0..3`; **no `STILL_RAW_FORMAT_XOCN`** and **zero `LLVC`/`XOCN` strings in `cpapp-b.bin`**. |
| Dual Gain (`DUAL_GAIN_SHOOTING` / DCG) | `appFw.so` has 70 `DualGain` UI/ISO-cap rules; `cpapp-b.bin` contains `IMG:DualGain adjustment value NG/OK sensor`, `IMG:MCONV_HI is invalid in DualGain mode`, `InnerGetInfo: img_mode Replace DualGain`. | Identical 70 `appFw.so` `DualGain` rules; `cpapp-b.bin` contains R6-specific **`IMG:Async init DualGainHcLcCorrect WorkAround`** alongside `IMG:MCONV_HI is invalid in DualGain mode`. | Only 5 legacy `appFw.so` strings; **zero `DualGain` strings in `cpapp-b.bin`**. |
| Electronic shutter flash sync flag (`PRM_FEATURE_MANAGER_shutter_type_elec_strobe_flash`) | Present in `appFw.so` (31 matching identifiers covering `FIXED_OFF` and `NO_RESTRICTION`). | Identical 31 identifiers present in `appFw.so`. | Not audited in this pass. |

**External report**: Lab dynamic-range measurements published by Photons to Photos and covered by PetaPixel report a peak Photographic Dynamic Range (PDR) of ~12.55 stops at base ISO on the A7R VI mechanical shutter, attributed to Dual Gain readout behavior, while Sony's Cinema Line `ILME-FX5` specifications list internal 16-bit X-OCN (`LT`, `C1`, `C2`), 5K 3:2 Open Gate, and Dual Gain shooting on BIONZ XR2. Our **Direct observation** of `DualGainHcLcCorrect` (High-Conversion / Low-Conversion correction) and `PBL_AIC_PORT_G7_LLVC_CP_R0/W0` in R6 `cpapp-b.bin` aligns with BIONZ XR2 integrating both Dual Gain sensor handling and hardware LLVC/X-OCN pipelines at the SoC level.

## Open-source ARW 6.0, lens correction, and tooling ecosystem

The table summarizes public repository changes reviewed on 2026-12-30 (**External report** unless marked as cross-checked against our local firmware):

| Project / Item | Status (as of 2026-12-30) | Key technical findings relevant to A7R VI (`ILCE-7RM6`) |
| --- | --- | --- |
| [inexin/Egami#632](https://github.com/inexin/Egami/pull/632) (`37e28f5b`) | Merged 2026-12-19 | Clean-room C# decoder (`SonyArw6.cs`, `SonyLlvc.cs`) for Sony **ARW 6.0 ("Compressed RAW 2", TIFF Compression `32766`)** covering ILCE-7RM6 and ILCE-7M5 Compressed and Compressed (HQ) modes (12-bit Compressed throws `NotSupportedException`). Explicitly implements **SMPTE RDD 34:2015 (Sony LLVC)**, matching our **Direct observation** that XR2 maps still compressed RAW modes to `STILL_RAW_FORMAT_XOCN` / `STILL_XOCN_HQ` and hardware `LLVC` ports. Validated on 12 ILCE-7RM6 and 6 ILCE-7M5 CC0 samples within 0.74% of Adobe DNG Converter. |
| [inexin/Egami#637](https://github.com/inexin/Egami/pull/637) (`95df097a`) | Merged 2026-12-20 | Applies Sony in-camera distortion correction tables recorded in ARW metadata during develop and DNG conversion. |
| [NarrativeApp/LibRaw#7](https://github.com/NarrativeApp/LibRaw/pull/7) (`2aaffaae`) | Merged 2026-12-20 | Ports 6 Sony patches (ILCE-7M5, ILCE-7RM6, `src/decoders/sony_arw6.cpp`, vertical canvas geometry fix, no bogus `InternalBodySerial`) onto upstream LibRaw `0.22.3`; checked bit-for-bit against Adobe DNG Converter on 12 A7R VI samples. |
| [kuolas/raw-files#367](https://github.com/kuolas/raw-files/issues/367) & [#392](https://github.com/kuolas/raw-files/pull/392) (`764b109f`) | Merged 2026-12-23 | Clarifies upstream ARW 6.0 release status: LibRaw's public `202611` snapshot includes the ARW 6.0 decoder and lists ILCE-7M5/ILCE-7RM6, whereas release `0.22.3` omits it; DNGLab merged its port on 2026-10-26 after its latest prior tag. |
| [storytold/craft-libs#7290](https://github.com/storytold/craft-libs/pull/7290) | Open (updated 2026-12-22) | Sparse byte-range probing for ARW 6.0 (`TIFF Compression 32766`), reducing metadata probe reads from whole-file downloads (~21 MB) to ~1.5 MB. |
| [storytold/craft-libs#1877](https://github.com/storytold/craft-libs/pull/1877), [#2125](https://github.com/storytold/craft-libs/pull/2125), [lightcraft#2801](https://github.com/storytold/lightcraft/issues/2801) | Open (updated 2026-12-27) | Measures ILCE-7RM6 (and APS-C ILCE-6700) in-camera lens correction tables: vignetting tables are read but not applied because camera JPEGs do not apply the predicted gain (`-0.03 EV` measured vs `+0.62 EV` predicted), while lateral CA must be warped on the raw CFA before demosaic (`OpcodeLists::lateral_ca`, supporting 16-knot FF and 11-knot APS-C tables). |
| [dnglab/dnglab#793](https://github.com/dnglab/dnglab/issues/793) & [#1021](https://github.com/dnglab/dnglab/pull/1021) | Open (updated 2026-12-15) | `#793` notes ILCE-7RM6 support is already implemented on `main` (and reporter could not trigger 12-bit compressed RAW on R6); `#1021` fixes Sony MakerNote tag `0x9416` lens ID offset (`+3` shift on ILCE-7M5 and ILCE-7RM6 vs legacy `0x4b`, avoiding bogus lens ID `514`). |
| [Saschl/alpha-gps#368](https://github.com/Saschl/alpha-gps/issues/368) & [#387](https://github.com/Saschl/alpha-gps/pull/387) (`b052d558`) | Merged 2026-12-20 | Adds community-confirmed **A7R VI (`ILCE-7RM6`)** support to Alpha GPS: Bluetooth reconnection, GPS geotagging, remote shutter trigger, and time/DST/timezone sync all confirmed on Android 17 (GrapheneOS); Wi-Fi features did not connect. |
| [masterflai/pmca-re-reloaded](https://github.com/masterflai/pmca-re-reloaded) (`v1.21.0`) | Released 2026-12-24 | `v1.20.0` (Dec 18) added post-CXD90014 FDAT AES-128/ECB + AES-256/CBC decryption (with user-supplied key; notes hardware signature prevents re-encrypted flashing) plus `catalog-check`; `v1.21.0` (Dec 24) added CAMSET memory-set titles and `--within-table`. Does not resolve XR2 SENSER v2 service-shell access. |
| [camset-dev/camset](https://github.com/camset-dev/camset) (`v0.7.5`) | Released 2026-12-29 | Still has no `ILCE-7RM6` definition (retains `ILCE-7M5_fw2.00` and `ILCE-7RM5_fw4.00`). |
| [ma1co/Sony-PMCA-RE#677](https://github.com/ma1co/Sony-PMCA-RE/issues/677) & [#773](https://github.com/ma1co/Sony-PMCA-RE/issues/773) | Open (updated 2026-12-09) | `#677` documents Japanese A7 V restarts / auth failure when running `serviceshell` (differing across upper vs lower USB-C port); `#773` tracks R6 1.02 SENSER reply type `9` (analyzed statically in [SENSER v2 and BK4 presets](2026-12-30-r6-senser-v2-and-language-lock.md)). |

Note: [jamieli1201/a7rvi-setup](https://github.com/jamieli1201/a7rvi-setup) (`ada1ef77`, 2026-12-21) was also inspected and confirmed to be a personal camera button/dial configuration guide rather than firmware analysis.

## Reproducibility and evidence classification

All local binary checks were executed read-only against unmodified firmware extractions (CPython 3.14.2, `capstone 5.0.9`, `pyelftools 0.33`, `dtc`) and recorded in [2026-12-30-xr2-subsystems-and-cross-verification.json](../../data/2026-12-30-xr2-subsystems-and-cross-verification.json).

- **Direct observation**: SHA-256 hashes, Thumb-2 and AArch64 disassemblies in `cpapp-b.bin` and `libInfraMediaCommon.so`, `BK4 0x00280030` bytes across all four camera firmware sets, `VideoParamComb` byte equality in `libmpr.so`, `DualGain`/`LLVC` strings in `cpapp-b.bin`, and `linux.dtb`/`kemco.txt` PCIe properties.
- **External report**: All GitHub repository, PR, issue, and release statements cited with exact commits, dates, and URLs, plus lab PDR / FX5 product-sheet summaries.
- **Inference**: Mapping `STILL_RAW_FORMAT_XOCN` / `PBL_AIC_PORT_G7_LLVC` hardware blocks to the SMPTE RDD 34:2015 LLVC bitstream decoded by open-source ARW 6.0 readers.
- **Unverified**: Physical CFexpress slot negotiated PCIe generation (`LnkSta`) on A7R VI hardware, runtime Dual Gain mode switching, and 12-bit ARW 6.0 trigger conditions on A7R VI.
