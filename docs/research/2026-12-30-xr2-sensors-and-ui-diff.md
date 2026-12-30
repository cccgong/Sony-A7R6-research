# BIONZ XR2 sensor chip identifiers, readout modes, E-mount telemetry, and UXC UI diff

## Question and scope

On 2026-12-30, we inspected `cpapp-b.bin` and the UXC-v7 English UI string banks (`string_english*.uxc`) across A7R VI 1.02 (`ILCE-7RM6`), A7 V 2.00 (`ILCE-7M5`), A7R V 4.00 (`ILCE-7RM5`), and α6700 2.00 (`ILCE-6700`) to answer three architectural questions:

1. What internal Sony sensor chip designations and SLVS-EC PHY drivers are compiled into each camera's control-processor binary (`cpapp-b.bin`)?
2. What exact sensor readout geometries exist in the A7R VI and A7 V `0x328`-byte-stride sensor mode tables, and how do they relate to the shared BIONZ XR2 X-OCN/LLVC raster tables documented in [BKIDs and XR2 rasters](2026-12-30-r6-r5-feature-gates-and-rasters.md)?
3. What exact UI strings explain the 89 text differences and 189 extra keys observed in A7 V 2.00 (`CUSTOMVER_STR "20260127"`) compared with A7R VI 1.02 (`CUSTOMVER_STR "20251204"`), and the 154 extra keys in A7R VI 1.02 over A7R V 4.00?

All observations are read-only static inspections. No camera was connected or modified. Structured JSON output is stored in [2026-12-30-xr2-sensor-modes.json](../../data/2026-12-30-xr2-sensor-modes.json).

## Sensor chip identifiers and SLVS-EC PHY generations (`cpapp-b.bin`)

**Direct observation.** C++ RTTI symbols inside `cpapp-b.bin` identify the exact internal Sony imager controller class, drive-parameter class, and SLVS-EC physical-layer driver for all four cameras:

| Camera | `cpapp-b.bin` bytes | `cpapp-b.bin` SHA-256 | Sensor chip ID (`C_ImagerCtrl_*`) | SLVS-EC driver / PHY |
| --- | ---: | --- | --- | --- |
| A7R V 4.00 (`ILCE-7RM5`) | 17,617,008 | `3269bf62426339791fcfbe8529698cd4accbe6c3d2ea61cd7c368a90ab7ee7c8` | **`IMX451`** (`C_ImagerCtrl_IMX451`) | `CetusSlvsecDriver` / `CetusSlvsecLink` |
| α6700 2.00 (`ILCE-6700`) | 17,892,024 | `61b7fe5c0ce227ea865d799b81fe77ae359b7c5dcd39d13c9c2241d9cad23559` | **`IMX684`** (`C_ImagerCtrl_IMX684`) | `CetusSlvsecDriver` / `CetusSlvsecLink` |
| A7 V 2.00 (`ILCE-7M5`) | 19,292,760 | `c9d3a351f761ca1e99f8b2262a96eec61fe2635ac9fd0bee499417f84f92ac99` | **`IMX910`** (`C_ImagerCtrl_IMX910`) | `ArgoSlvsecDriver` / `ArgoSlvsecLink` / **`ArgoSlvsecMphy`** |
| A7R VI 1.02 (`ILCE-7RM6`) | 19,746,528 | `f1dc9fc587584dd8c0785dddfab80941508ac992beb034465dfad86a19bd1ef0` | **`IMX01D`** (`C_ImagerCtrl_IMX01D`) | `ArgoSlvsecDriver` / `ArgoSlvsecLink` / **`ArgoSlvsecMphy`** |

A7R VI 1.02 `cpapp-b.bin` also contains matching `IMX01D` symbols across the capture, clamp, and image-quality layers (`CaptureSequence_Emount_IMX01D`, `ModeInfoIMX01D`, `ClpInfoIMX01D`, `VopbGapAdjustDataIMX01D`). Both BIONZ XR2 cameras transition from BIONZ XR's `CetusSlvsec` link to `ArgoSlvsec` with an explicit `ArgoSlvsecMphy` (MIPI M-PHY) layer.

## Decoded sensor readout mode tables (`IMX01D` vs `IMX910`)

**Direct observation.** Both BIONZ XR2 `cpapp-b.bin` binaries store a contiguous `0x328`-byte (808-byte) stride sensor readout geometry table (`0xc1cbac` across 104 slots on A7R VI 1.02: 90 populated modes + 14 zero-dimension slots; `0xc0aa98` across 63 slots on A7 V 2.00: 63 populated modes). Key readout geometries extracted directly from those tables:

### A7R VI 1.02 (`IMX01D`, 90 active readout modes)

| Active readout (W × H) | Aspect | Sensor frame (W × H) | Modes | Role / relationship to full 66.4 MP array |
| --- | ---: | --- | ---: | --- |
| `9984 × 6656` | 1.50:1 | `10092 × 6672` / `10088 × 6672` | 13 / 3 | Full-frame 66.45 MP 3:2 stills / bursts |
| `8192 × 4608` | 1.78:1 | `8728 × 4624` | 6 | 8.2K 16:9 readout (~1.22× horizontal crop); matches `av-cam.bin` X-OCN profile `118` |
| `6528 × 4352` | 1.50:1 | `6624 × 4372` | 12 | 28.4 MP APS-C 3:2 crop |
| `6308 × 3548` | 1.78:1 | `6624 × 3564` | 6 | 6.3K 16:9 APS-C / Super 35 video readout |
| `4992 × 3328` / `4980 × 3320` | 1.50:1 | `5046 × 3336` | 1 / 8 | 2×2 binned full-frame 3:2 (`9984/2 × 6656/2`); matches `av-cam.bin` `4992×3328` |
| `4980 × 2800` | 1.78:1 | `5046 × 2816` | 10 | 2×2 binned full-frame 16:9 (5K oversampled 4K readout) |
| `4552 × 2560` | 1.78:1 | `5046 × 2576` / `6624 × 2576` | 4 / 4 | Cropped 16:9 high-speed / active-stabilization readout (FF binned & APS-C unbinned) |
| `3328 × 2216` / `3312 × 1860` / `3144 × 1768` | 1.50 / 1.78 | `3364` / `3316` | 1 / 4 / 4 | 3×3 full-frame & 2×2 APS-C subsampled live-view / FHD modes |
| Subsampled AF / LV (`3328×1108`, `3328×738`, `2176×1448`, `2176×724`, `2176×482`, `3264×2176`, `2048×1364`) | 1.50–4.51 | Various | 14 | Vertical-skip high-rate AF / live-view readout modes |

### A7 V 2.00 (`IMX910`, 63 active readout modes)

| Active readout (W × H) | Aspect | Sensor frame (W × H) | Modes | Role / relationship to full 33 MP array |
| --- | ---: | --- | ---: | --- |
| `7008 × 4672` | 1.50:1 | `7066 × 4688` / `7040 × 4688` | 10 / 3 | Full-frame 32.7 MP 3:2 stills / bursts |
| `7008 × 3942` | 1.78:1 | `7066 × 3958` | 8 | Full-width 7K 16:9 readout; matches `av-cam.bin` X-OCN `7008×3942` |
| `6000 × 3378` | 1.78:1 | `7066 × 3394` | 2 | 1.17× cropped 6K 16:9 readout; matches `av-cam.bin` X-OCN `6000×3378` |
| `4608 × 3072` | 1.50:1 | `4656 × 3088` | 10 | 14.2 MP APS-C 3:2 crop |
| `4608 × 2590` / `3916 × 2204` | 1.78:1 | `4656 × 2610` / `4656 × 2220` | 8 / 2 | APS-C 16:9 and cropped 4K high-frame-rate modes |
| Subsampled AF / LV (`3536×780`, `2334×1554`, `2334×1314`, `2334×778`, `1532×1022`, `1532×862`, `1532×510`, `1280×854`) | 1.50–4.53 | Various | 20 | 3× / 4.5× subsampled live-view / AF readout modes |

**Inference.** The high-resolution rasters inside the shared BIONZ XR2 `av-cam.bin` LLVC/X-OCN table (`8192×4608`, `7008×3942`, `6000×3378`, `4992×3328`) map directly onto the native hardware readout geometries of `IMX01D` (A7R VI) and `IMX910` (A7 V). Exact per-mode frame rates, ADC bit depths, and Dual Gain flags inside each 808-byte `cpapp-b.bin` struct remain **unverified**.

## E-mount dynamic lens telemetry (`Mount_DividedInfo_*`)

**Direct observation.** All four `cpapp-b.bin` binaries implement segmented lens-to-body transfer modules (`Mount_DividedInfo_*.cpp`) that fetch optical calibration tables directly from the attached E-mount lens during attach/VSYNC and cache them in flash (`CacheFlashBreathingCorrectionData`):

- Shared across all four cameras (7 modules): `BreathingCorrectionData`, `CamCurveData`, `EclipseData`, `FnoCorrectAbility`, `FnoCorrectAbilityInfo`, `IrisDrivabilityData`, and `SteadyShotInfo`.
- Added on BIONZ XR2 (`A7R VI 1.02` and `A7 V 2.00`, 8th module): **`Mount_DividedInfo_ColorShading2GData.cpp`** (dual-green lens color-shading correction telemetry).

## UXC-v7 English UI string diff across A7R VI 1.02, A7 V 2.00, and A7R V 4.00

**Direct observation.** Parsing all six `string_english*.uxc` banks per camera with the pinned `uxc_readonly.py` parser reproduces the exact totals from [regional coverage](2026-12-07-regional-menu-resource-coverage.md#menu-resource-coverage) (`A7R VI 1.02`: 12,830 keys; `A7 V 2.00`: 13,018 keys; `A7R V 4.00`: 12,763 keys) and isolates the exact content of every difference:

1. **All 89 shared keys with different text between A7R VI 1.02 (`20251204`) and A7 V 2.00 (`20260127`)**: Every single one is an unlocalized developer placeholder in A7R VI 1.02 that became finalized English copy in A7 V 2.00, covering exactly two feature areas:
   - **C2PA Device Certificate & User Certificate management** (e.g., `_MANAGE_C2PA` -> `"Certificate for C2PA"`, `_DEVICE_CERTIFICATE1/2` -> `"Device Certificate (Assurance Level 1/2)"`, `_AUTO_UPDATE_DEVICE_CERTIFICATE` -> `"Device Cert. Auto Update"`).
   - **Accessibility Color Invert** (`COLOR_INVERSION` -> `"Color Invert"`, `TOGGLE_COLOR_INVERSION` -> `"Color Invert Switch"`).
2. **189 keys present in A7 V 2.00 (`20260127`) and absent in A7R VI 1.02 (`20251204`)**:
   - **Finalized UI additions (60+ keys)**: `DISP hold` / `DISP hold settings` with `Custom 1/2/3` screens (25 keys), `AWB Transition Speed` (within 30 WB keys), `Delete All Images in This Group` (7 keys), `Control Dial L/R`, and A7 V megapixel size labels (`2.8M`–`15M`).
   - **Symbolic developer placeholders for upcoming shared-platform features**: `White Balance Limitation` (`_FUNC_WHITE_BARANCE_LIMITATION`), `Accessibility Color Correction` (`DEUTERANOMALY`, `PROTANOMALY`, `TRITANOMALY`, `GRAYSCALE`) & `High Contrast` (24 keys), `Focus Range Limiter` (`_STRID_FUNC_FRL*`, 22 keys), `USB Timecode` & dual-port USB (`USB_TIMECODE_SET_ON_PORT2`, `STRID_OTHER_CONNECTING_USBETHER_2PORT_PORT2`, 13 keys — matching the dual `dwc3`+`dwc2` controllers in `linux.dtb`), `Auto Capture` (`_FUNC_AUTOCAPTURE_*`, 12 keys), `RAW Histogram` (`_FUNC_RAWHIST*`, 7 keys), and `Star AF` (`_FUNC_BRIGHTFOCUS_OTHER_STARAF`, 1 key).
3. **1 key present in A7R VI 1.02 and absent in A7 V 2.00**: `('_g', 33580219): "Playing back movie\nwith external device…"` (relocated in A7 V 2.00 to `_horizontal`/`_vertical` key `33598463`).
4. **154 keys present in A7R VI 1.02 and absent in A7R V 4.00**: Adds `"Star Shooting Mode"`, `"Ext. Flash AF Illuminator"`, `"D-Range Optimizer: Lv6"` / `"Lv7"` / `"Lv8"` (confirming UI text for `_DRO_D_RANGE_OPTIMIZER_OPTION_LV6..LV8` in `appFw.so`), expanded shooting-mode icons, and the C2PA/Color Invert placeholders above.

**Inference.** Because A7 V 2.00 (`CUSTOMVER_STR "20260127"`) was built 54 days after A7R VI 1.02 (`"20251204"`) on the same BIONZ XR2 application branch, its finalized C2PA/Color Invert/DISP hold strings and new placeholder keys (`RAW Histogram`, `Focus Range Limiter`, `USB Timecode Port 2`, `Auto Capture`) reflect shared XR2 UI development rather than hardware exclusive to the A7 V. Whether Sony will expose any of those features in a future A7R VI firmware release remains **unverified**.

## Limitations and next checks

- Presence of symbolic UXC placeholders (`_FUNC_RAWHIST`, `_STRID_FUNC_FRL`, `USB_TIMECODE_SET_ON_PORT2`, etc.) indicates shared UI resource development, not active runtime features in either A7 V 2.00 or A7R VI 1.02.
- Decoding the per-entry frame rate, ADC bit depth, and Dual Gain fields inside the 808-byte `ImagerDrvParam_IMX01D` entries remains open for future static work.

## Reproduction

Verify the RTTI sensor identifiers, `IMX01D` readout table, and `Mount_DividedInfo` modules locally:

```sh
R6_CP="/path/to/R6/cpapp-b.bin" A7V_CP="/path/to/A7V/cpapp-b.bin" .venv/bin/python - <<'PY'
import hashlib, os, re, struct
from collections import Counter
from pathlib import Path

for name, env in [("R6", "R6_CP"), ("A7V", "A7V_CP")]:
    b = Path(os.environ[env]).read_bytes()
    print(name, len(b), hashlib.sha256(b).hexdigest())
    print("  RTTI:", sorted({m.group().decode() for m in re.finditer(rb"N6Camera6Imager[0-9A-Za-z_]+", b)}))
    print("  Mount:", sorted({m.group().decode() for m in re.finditer(rb"Mount_DividedInfo_[A-Za-z0-9_]+\.cpp", b)}))

b = Path(os.environ["R6_CP"]).read_bytes()
cnt = Counter()
for k in range(-58, 46):
    w, h = struct.unpack_from("<HH", b, 0xc282bc + k * 0x328)
    if w and h:
        cnt[(w, h)] += 1
print("R6 IMX01D active modes:", sum(cnt.values()), "top geometries:", cnt.most_common(6))
PY
```
