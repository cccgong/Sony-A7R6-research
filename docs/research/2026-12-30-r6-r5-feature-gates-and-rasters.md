# A7R VI and A7R V BKID mappings, XR2 X-OCN rasters, and lens tables

## Question and scope

Following the [A7R V FX3 static audit](2026-11-16-r5-fx3-static-audit.md) and the [December 26 feature comparison](2026-12-26-a7rv-a7rvi-comparison.md), three static questions were checked on 2026-12-30 across A7R VI 1.02 (`ILCE-7RM6`), A7 V 2.00 (`ILCE-7M5`), and A7R V 4.00 (`ILCE-7RM5`):

1. Resolve the exact numeric `0x02cfxxxx` backup property IDs (`BKID_APP_SETTING_*`) and stock `UC2` Bank 0 default values for shared cinema and still-shooting settings across all three cameras (addressing item 2 of the November 16 audit's next checks).
2. Inspect the BIONZ XR2 imaging RTOS (`av-cam.bin`) and control-processor firmware (`cpapp-b.bin`) for codec and sensor raster tables absent on BIONZ XR (`A7R V 4.00`).
3. Check whether `0800_appli/lens/lensfile.bin` or `cpapp-b.bin`'s `AdamSequencer` carries the body-side E-mount AF-C burst-rate table discussed in [settings, bursts, and RAW](2026-12-26-settings-bursts-and-raw.md).

All observations are read-only static analyses. No camera was connected, modified, or tested at runtime. Full component hashes and structured measurements are recorded in [2026-12-30-r6-r5-bkid-comparison.json](../../data/2026-12-30-r6-r5-bkid-comparison.json).

## Inputs and environment

Analysis ran on macOS arm64 with CPython 3.14.2, `pyelftools 0.33`, and `capstone 5.0.9`.

| Camera | Component | Size in bytes | SHA-256 |
| --- | --- | ---: | --- |
| A7R VI 1.02 | `appFw.so` | 118,559,704 | `802ea07f87f1f9e00b64f151bb51a0684631e56e9499277f01f9fde1d61efdf8` |
| A7R VI 1.02 | `av-cam.bin` | 15,368,224 | `09b6f318e77ef0662902a1c2d6f0759c9c15730e913f5bf6ae62f92cf389318b` |
| A7R VI 1.02 | `cpapp-b.bin` | 19,746,528 | `f1dc9fc587584dd8c0785dddfab80941508ac992beb034465dfad86a19bd1ef0` |
| A7 V 2.00 | `appFw.so` | 118,539,240 | `23ab675f1551f19d17cbe54dff0cbf28ffeaef7e765585f4093d36cdada33472` |
| A7 V 2.00 | `av-cam.bin` | 15,298,360 | `7804dc93e67d8ff6e51391ce0a6db86a48189c760aa567ffebb7e0a7d7ed92a9` |
| A7 V 2.00 | `cpapp-b.bin` | 19,292,760 | `c9d3a351f761ca1e99f8b2262a96eec61fe2635ac9fd0bee499417f84f92ac99` |
| A7R V 4.00 | `appFw.so` | 97,368,304 | `41bd8f4cda1f44c7038912837737e1ce6a650065f2108061ada30e5c7f9ce7c7` |
| A7R V 4.00 | `av-cam.bin` | 12,956,536 | `640740f3bbd7e20cf49be3288f496415b1d045020c5b9a46ea77fb187699ab04` |
| All three | `lensfile.bin` | 262,592 | `49a08398bd47b917bc54497f247ef19fcb77df593610aea15e4ae0c466e24824` |

## Cross-model `BKID_APP_SETTING_*` catalog and stock defaults

**Direct observation.** Each `appFw.so` binary embeds a contiguous 16-byte-stride `BKID_APP_*` catalog table (`u32 sub_id`, `u32 name_len`, relocated `const char* name`) paired with a 32-byte runtime descriptor table:

- A7R VI 1.02: 6,642 entries at VA `0x6964fd0`
- A7 V 2.00: 6,642 entries at VA `0x69600b0`
- A7R V 4.00: 6,514 entries at VA `0x56d37c8`

Sub-IDs below `0x10000` belong to backup group `0x02cf`. Although the numeric sub-IDs shift across firmware builds, correlating each resolved BKID with Bank 0 of each camera's `UC2` regional preset shows identical stock default bytes and attributes for every shared feature:

| BKID name | A7R VI 1.02 | A7 V 2.00 | A7R V 4.00 | Stock `UC2` Bank 0 default (attr) |
| --- | --- | --- | --- | --- |
| `BKID_APP_SETTING_LANGUAGE` | `0x02cf0418` | `0x02cf03ff` | `0x02cf03fe` | `0x00` (`0x40`) |
| `BKID_APP_SETTING_SHUTTER_ANGLE` | `0x02cf138a` | `0x02cf136e` | `0x02cf0fda` | `0x10` (`0xc0`, 180.0°) |
| `BKID_APP_SETTING_DE_SQUEEZE_DISP` | `0x02cf18c4` | `0x02cf1a51` | `0x02cf18a4` | `0x00` (`0x60`, off) |
| `BKID_APP_SETTING_SELECT_LUT` | `0x02cf1085` | `0x02cf1057` | `0x02cf1312` | `0x01` (`0xc0`) |
| `BKID_APP_SETTING_BASE_ISO` | `0x02cf107b` | `0x02cf104d` | `0x02cf1308` | `0x02` (`0xc0`) |
| `BKID_APP_SETTING_DUAL_GAIN_SHOOTING` | `0x02cf1a5b` | `0x02cf1497` | Absent | `0x01` (`0xc0`) |

All three `appFw.so` binaries share identical catalog counts for Shutter Angle (2 BKIDs), Anamorphic De-Squeeze (3 BKIDs; `1.3x` and `2.0x` choices only), User LUTs (317 BKIDs), and Base ISO (11 BKIDs). `BKID_APP_SETTING_DUAL_GAIN_SHOOTING` and `BKID_APP_MR_SETTING_DUAL_GAIN_SHOOTING` exist only on BIONZ XR2 (`A7R VI 1.02` and `A7 V 2.00`), alongside XR2-only `STILL_RAW_FORMAT_XOCN`, `STILL_RAW_TYPE_XOCN`, `STILL_XOCN_HQ`, and `STILL_XOCN_CONT_SHOOTING` identifiers in `appFw.so` (0 hits in A7R V 4.00).

## BIONZ XR2 X-OCN / LLVC tables and 5K 3:2 rasters in `av-cam.bin`

**Direct observation.** `av-cam.bin` is a bare-metal AArch64 RTOS image (`ORIL` magic at `+0x08`, entry `0xffffff8001000058`, load base `0xffffff8001000000`). Comparing the BIONZ XR2 images (A7R VI 1.02 and A7 V 2.00) against BIONZ XR (A7R V 4.00) shows a new **X-OCN / LLVC** codec stack present on both XR2 bodies and completely absent from A7R V 4.00:

- **Still RAW X-OCN path**: Both A7R VI 1.02 and A7 V 2.00 `av-cam.bin` contain `stl_rec_param1.uc_StillRawFormat:%d (0:COMP 1:UNCOMP 2:LLC 3:XOCN)` (`0x49b019` on R6) and `StillMP_Sequence_RAWCODEC_XOCN` (`0x49c753`), matching the XR2-only `STILL_XOCN_HQ` and `STILL_XOCN_CONT_SHOOTING` strings in `appFw.so` (0 occurrences in R5 4.00).
- **Video LLVC / X-OCN encoder table (`0x436b84..0x436e3c` on R6)**: Referenced by AArch64 `ADRP+ADD` at `0x2defc0` inside `enc/llvc_enc_state.cpp` (`[LLVCENCSTAT]`), near `X-OCN_XT`, `X-OCN_ST`, `X-OCN_LT`, `X-OCN_LL1`, `X-OCN_LL2`, and `XOCN_LLVC`. The table holds **29 entries** (24 bytes each: `u32 profile_id`, `u16 width`, `u16 height`, `u32 field3=24`, `u32 frame_bytes_total`, `u32 payload_bytes`, `u32 dma_words_16b = payload_bytes // 16`) spanning four compression grades:

| Profile ID | Approx. bits/pixel | Rasters included in `av-cam.bin` (`0x436b84..0x436e3c`) |
| ---: | ---: | --- |
| `115` | ~3.07 bpp | `7008×3942`, `6000×3378`, **`4992×3328` (3:2)**, `4992×2808` (16:9), `4992×2632` (17:9), `4096×2160`, `3840×2160` |
| `116` | ~1.81 bpp | Same 7 rasters |
| `117` | ~1.35 bpp | Same 7 rasters |
| `118` | ~1.08 bpp | **`8192×4608`** plus the same 7 rasters (8 rasters total) |

- **5K stream-type labels and padded dimension pairs**: Both A7R VI 1.02 and A7 V 2.00 `av-cam.bin` append 12 5K stream labels (`4992X2632_*`, `4992X2808_*`, `4992X3328_*` at `23.98p`, `24p`, `29.97p/25p`, `59.94p/50p`; R6 offsets `0x45e070..0x45e136`) to the `sfmc_dec_input_video.cpp` pointer table (`0x35da90..0x35dc70`), and pair them with padded dimension tuples at `0x42f70c..0x42f78c` (`(4992, 3328) <-> (5016, 3344)`, `(4992, 2808) <-> (5016, 2824)`, `(4992, 2632) <-> (5016, 2648)`, `(3840, 2160) <-> (3872, 2176)`), referenced at `0x2b97e0` and `0x2b9830`. None of these 5K entries exist in A7R V 4.00 `av-cam.bin` (nor does `3840×2560` appear in R6 `av-cam.bin`).
- **Sensor readout mode in `cpapp-b.bin`**: A7R VI 1.02 `cpapp-b.bin` contains a `4992 × 3328` sensor-mode entry at `0xc25cdc` (exact 2×2 binned half of the 66.4 MP `9984 × 6656` entries starting at `0xc282bc`, paired with 3-strip `1664 × 3328` ISP tiles). A7 V 2.00 `cpapp-b.bin` has zero `4992 × 3328` entries and instead holds 13 `7008 × 4672` entries.

**Inference and limits.** The `av-cam.bin` X-OCN/LLVC tables span rasters belonging to multiple BIONZ XR2 camera sensors (`7008×3942` matching A7 V's 7008-wide sensor, `4992×3328` matching half of A7R VI's 9984×6656 sensor, plus `6000×3378` and `8192×4608`), indicating a shared BIONZ XR2 codec platform across the XR2 family (which also includes the FX5). Meanwhile, `StillMP_Sequence_RAWCODEC_XOCN` and `STILL_XOCN_HQ` indicate that BIONZ XR2 reuses the X-OCN codec engine for its new compressed still-RAW formats. Presence of video X-OCN or `4992×3328` entries in `av-cam.bin` is **not** evidence that stock A7R VI firmware supports internal X-OCN video or 5K 3:2 open-gate recording, and runtime behavior remains **unverified**.

## Lens metadata (`lensfile.bin`) and `AdamSequencer` check

**Direct observation.** `0800_appli/lens/lensfile.bin` (262,592 B, SHA-256 `49a08398bd47b917bc54497f247ef19fcb77df593610aea15e4ae0c466e24824`, containing 32 `VX89xx` codes) is **byte-for-byte identical** across A7R VI 1.02, A7 V 2.00, and A7R V 4.00. It stores shared optical lens metadata rather than the A7R VI 30/20/15 fps AF-C lens-cap table.

Checking `AdamSequencer: m_mode_info_now.fps_max = %d(L:%d)` at `0xebbfc3` in A7R VI 1.02 `cpapp-b.bin` confirms from adjacent strings (`dlp_sequence_manager.cpp`, `NPU CLK UP/DOWN`, `AmS_PreSequenceCNN`) that `AdamSequencer` manages the AI/NPU pipeline frame rate, not E-mount lens AF-C burst caps.

## Limitations and next checks

- Presence of compiled `BKID_APP_SETTING_*` entries or `av-cam.bin` codec tables establishes shared framework code only, not menu availability, hardware capability, or runtime reachability.
- Tracing per-model UI availability checks between A7R VI 1.02 (which exposes User LUTs and Dual Gain Shooting) and A7R V 4.00 remains open for future static work.
- Identifying whether E-mount AF-C burst caps (such as `SEL50F18F`) are driven by dynamic lens-firmware telemetry over the E-mount bus or a separate body table remains **unverified**.

## Reproduction

Verify the `av-cam.bin` LLVC/X-OCN table and `lensfile.bin` identity locally:

```sh
R6_DIR="/path/to/R6/firmware.tar_unpacked" R5_DIR="/path/to/R5/firmware.tar_unpacked" .venv/bin/python - <<'PY'
import hashlib, os, struct
from pathlib import Path

r6, r5 = Path(os.environ["R6_DIR"]), Path(os.environ["R5_DIR"])
assert (r6 / "0800_appli/lens/lensfile.bin").read_bytes() == (r5 / "0800_appli/lens/lensfile.bin").read_bytes()
av = (r6 / "0700_part_image/dev/nflasha3.gz_unpacked_unpacked/av-cam.bin").read_bytes()
assert hashlib.sha256(av).hexdigest() == "09b6f318e77ef0662902a1c2d6f0759c9c15730e913f5bf6ae62f92cf389318b"
for off in range(0x436b84, 0x436e3c, 24):
    typ, w, h, f3, f4, f5, f6 = struct.unpack_from("<IHHIIII", av, off)
    if w == 4992 and h == 3328:
        print(hex(off), f"profile={typ}", f"{w}x{h}", f"total={f4}", f"payload={f5}", f"dma16={f6}")
PY
```
