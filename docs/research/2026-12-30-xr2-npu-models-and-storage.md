# BIONZ XR2 Vivante NPU models, neural archives, and flash storage layout

## Question and scope

Sony's BIONZ XR2 (`CXD90201`) integrates the AI processing unit into the main SoC, whereas BIONZ XR (`CXD90057`) cameras such as the A7R V and α6700 pair the main processor with a separate AI chip. On 2026-12-30, we inspected the neural network archives under `data/ai_dict/default/`, the NPU task references in `cpapp-b.bin`, and the internal flash partition definitions (`mount.conf`) across A7R VI 1.02 (`ILCE-7RM6`), A7 V 2.00 (`ILCE-7M5`), A7R V 4.00 (`ILCE-7RM5`), and α6700 2.00 (`ILCE-6700`).

All observations are read-only static analyses of previously decrypted local firmware files. No camera was connected or tested at runtime. Complete per-slot metadata, tensor shapes, and SHA-256 hashes are stored in [2026-12-30-xr2-vpmn-models.json](../../data/2026-12-30-xr2-vpmn-models.json).

## Inputs and environment

Analysis ran on macOS arm64 with CPython 3.14.2. Firmware extraction provenance is recorded in [firmware-manifest.json](../../data/firmware-manifest.json) and the [regional coverage record](2026-12-07-regional-menu-resource-coverage.md).

| Camera | Processor | Archive format | Combined bytes | Combined SHA-256 | `.rsc` files | Slots |
| --- | --- | --- | ---: | --- | ---: | ---: |
| A7R V 4.00 | BIONZ XR | Single `default.nab` (`NA` v1, rev 73) | 31,406,992 | `bd8572abe9c045da46d5eefe01fa2c250822496d78a4ae111a128e048b5432ee` | 9 | 15 |
| α6700 2.00 | BIONZ XR | Single `default.nab` (`NA` v1, rev 75) | 31,331,088 | `1c3d9c7a21c7b80d57397daa53cd6f223a16e1bc9c4332235f4fac6486538271` | 10 | 15 |
| A7 V 2.00 | BIONZ XR2 | Split `default.aa..ae` + `NALS` (`NA` v2, rev 14) | 38,510,384 | `cc75c9d4c045177f7565e64851c0ec13cda4ef494cccecc89f114a1d536b6ce5` | 11 | 18 |
| A7R VI 1.02 | BIONZ XR2 | Split `default.aa..ae` + `NALS` (`NA` v2, rev 17) | 40,290,512 | `bd6d4bbf30dd32eabe455392ac1a88e1d199e939701c67134a68f2b3800fa048` | 12 | 19 |

## `NA` archive format and Vivante VIP NPU generation upgrade

**Direct observation.** Both `default.nab` and concatenated `default.aa..ae` share the magic `NA\0\0` (referenced in `cpapp-b.bin` as `Network Archive (adam_na.bin)`). A 48-byte header specifies `rev`, `ver`, `n_slots`, a model-ID list at `0x30`, two 32-byte-stride slot metadata tables, and a sequential payload region starting at `off4` (`0x470` for 15 slots, `0x530` for 18 slots, `0x570` for 19 slots). Each slot in the payload region consists of a 32-byte header followed immediately by a Vivante/VeriSilicon Network Binary Graph (`VPMN`) binary of exact length `t2[3]`.

Comparing the `VPMN` headers at offsets `+0x04` (NBG version) and `+0x08` (`hw_target`) shows a clean NPU hardware split between processor generations:

- **BIONZ XR (`A7R V 4.00` and `α6700 2.00`)**: `vpmn_version` = `0x1000d` / `0x1000f`, **`hw_target = 0x000000d4`**.
- **BIONZ XR2 (`A7 V 2.00` and `A7R VI 1.02`)**: `vpmn_version` = **`0x10016`**, **`hw_target = 0x10000020`**.

BIONZ XR2 models also use newly fused Vivante layer primitives (`ConvolutionReluPoolingAddLayer`, `ConvolutionReluPoolingMultiplyLayer`, `ReorgLayer2`) absent from A7R V 4.00's `NA` v1 graphs, and split the >32 MiB archive into 8 MiB slices listed in `default_dic_list.bin` (`NALS`).

## Slot-by-slot comparison across A7R V, A7 V, and A7R VI

**Direct observation.** Across all 19 slots in A7R VI 1.02 and 18 slots in A7 V 2.00, **15 slots are byte-for-byte identical** (`slots 1, 2, 3, 4, 5, 6, 8, 9, 10, 11, 14, 15, 16, 17, 18`). Parsing the Vivante NBG `0x10016` input/output tensor tables (`0x178..0x188`) and matching them with the JSON `.rsc` descriptors gives the complete A7R VI 1.02 NPU model map:

| Slot | `.rsc` model ID (cat) | R6 bytes | Layers | Input tensor(s) | Output tensor(s) | R6 vs A7 V |
| ---: | --- | ---: | ---: | --- | --- | --- |
| 1 | Base (`id=1`, cat 0) | 1,420,096 | 131 | `512×336×3` UINT8 | `64×42×40`, `64×42×19` UINT8 | Identical (`sony_net_NHWC`) |
| 2 | Base (`id=1`, cat 0) | 122,880 | 12 | `64×128×3` UINT8 | `64` UINT8 | Identical (`reid_NHWC`) |
| 3 | Base (`id=1`, cat 0) | 419,008 | 272 | 16 × `64` UINT16 | 64 × `1` UINT8 | Identical (`reid_similarity_64_NHWC`) |
| 4 | Base (`id=1`, cat 0) | 2,216,384 | 54 | `224×224×3` UINT8 | `13×1` UINT8 | Identical (`tfl107_..._0830_NHWC`) |
| 5, 6 | `AAAAAAQ` (`id=2`, cat 0) | 2,525,120 / 2,550,464 | 70 | `320×180×3` + `320×180×1` UINT8 | `320×180×1` UINT8 | Identical (`model_NCHW` segmentation pair) |
| **7** | `AAAAABI/ABQ/ABY` (`id=5,6,7`, cat 2,3,4) | **1,584,960** | **54** | `128×128×3` UINT8 | `3×1`, `32×32×3`, `3×1`, `3×1` UINT8 | **R6 updated** (A7 V: 1,740,864 B, 42 L) |
| 8 | `AAAAABI/ABQ/ABY` (`id=5,6,7`, cat 2,3,4) | 3,716,608 | 68 | `320×320×3` UINT8 | 21 multi-scale FPN tensors | Identical |
| 9 | `AAAAACA` (`id=8`, cat 6) | 3,883,200 | 75 | `320×320×3` UINT8 | 21 multi-scale FPN tensors | Identical |
| 10, 16 | `AAAAACI` (`id=9`, cat 7) | 3,756,224 / 3,717,568 | 75 | `320×320×3` UINT8 | 21 multi-scale FPN tensors | Identical (slot 16 new on XR2) |
| 11, 17 | `AAAAACQ` (`id=10`, cat 5) | 3,808,768 / 3,777,024 | 75 | `320×320×3` UINT8 | 21 multi-scale FPN tensors | Identical (slot 17 new on XR2) |
| 14 | `AAAAABA` (`id=4`, cat 0) | 115,200 | 11 | `32×64×3` UINT8 | `64` UINT8 | Identical (R5: ResNet-7) |
| 15 | `AAAAABA` (`id=4`, cat 0) | 1,320,256 | 61 | `64×64×3` UINT8 | `512×1` UINT16 | Identical (R5: `sfr_tf_resnet` 512-D L2 face embedding) |
| **18** | `AAAAACY` (`id=11`, cat 0) | **989,376** | **234** | **`64×64×4` UINT8** | **`32×32×1`, `16×16×1`, `8×8×1` UINT8** | Identical XR2-new (`out_q_d35_250313_i8_convert_NHWC`) |
| **19, 20** | `AAAAAAY` (`id=3`, cat 1) | **1,763,392 × 2** | **69** | **`416×288×3` & `288×416×3` UINT8** | **12 outputs** (`52×36×18`, `52×36×36`, …) | **R6 exclusive** (replaces A7 V slots 12/13: 1,214,720 B, 135 L, 2 outputs) |
| **21** | `AAAAADA` (`id=12`, cat 0) | **838,592** | **527** | **`65×25×1` FP16 × 2** | **`25×1` FP16, `75×1` UINT16** | **R6 exclusive** (`new_conv_stride2_v4_f16_class3_w25_acity_NHWC`) |

### Correlation with `cpapp-b.bin` NPU execution pipelines

**Direct observation.** Searching `cpapp-b.bin`'s `AdamSequencer` (DLP/NPU job dispatcher) across A7R V 4.00, A7 V 2.00, and A7R VI 1.02 yields exact model-level presence matching the new NPU slots:

| `cpapp-b.bin` task reference | A7R V 4.00 | A7 V 2.00 | A7R VI 1.02 | Representative strings |
| --- | ---: | ---: | ---: | --- |
| `CnnLse` (CNN Light Source Estimation) | 0 | 15 | 15 | `GetAdamCmdIDCnnLSE`, `SetRecogCmdCnnLseParam`, `CnnLseProc`, `AdjLM_miniRAW_data_get` |
| `DnnBigDf` (DNN Big Defocus) | 0 | 0 | 9 | `AmS_DnnBigDfCmdExecute`, `GetAdamCmdIDDnnBigDf`, `SetRecogCmdDnnBigDfParam`, `AdamSequencer: DLP DNN BIG DF CMD` |
| `CalcBigDf` (classical big-defocus AF) | 1 | 1 | 1 | `CalcBigDfDriveRawTarget` |
| `SemaSeg` / `ScnRecog` / `PoseReid` | 13 / 4 / 6 | 8 / 5 / 3 | 8 / 5 / 3 | `AmS_SemaSegCmdExecute`, `AmS_ScnRecogCmdExecute`, `SetRecogCmdPoseReidReidsimParamForDLP` |

**Inference.** The exact presence pattern and tensor geometry align cleanly:
- **Slot 18** (`64×64×4` UINT8 Bayer/4-channel input -> `32×32`, `16×16`, `8×8` spatial maps, present on both A7 V and A7R VI and absent on A7R V) aligns with the XR2-only `CnnLse` / `miniRAW` Deep Learning Auto White Balance (Light Source Estimation) pipeline.
- **Slots 19 and 20** (landscape `416×288×3` and portrait `288×416×3` UINT8 -> 12 output tensors, +45.2% weight size over A7 V's 2-output slots 12 and 13) represent an A7R VI-specific upgrade of the `AAAAAAY` (category 1) human pose/keypoint network.
- **Slot 21** (`AAAAADA.rsc`, two `65×25×1` FP16 inputs -> `25×1` FP16 + `75×1` (`25×3`) UINT16 outputs, 527 layers, exclusive to A7R VI 1.02) aligns with the A7R VI-exclusive `DNN_BIG_DF` (Deep Neural Network Big-Defocus phase-detect AF) pipeline in `cpapp-b.bin`. Direct runtime tracing of slot-number dispatch inside `cpapp-b.bin` remains **unverified**.

## Internal eMMC partition expansion (`mount.conf`)

**Direct observation.** `mount.conf` on A7R VI 1.02 and A7 V 2.00 defines an identical 24-active-partition layout totaling **3,818,913,792 B (3.56 GiB)**, more than double A7R V 4.00's 17-partition **1,864,302,592 B (1.74 GiB)** layout (`SHA-256` `0ca833d35b80949f...`):

| Mountpoint | Device (R5 -> XR2) | A7R V 4.00 | A7R VI 1.02 / A7 V 2.00 | Notable change |
| --- | --- | ---: | ---: | --- |
| `/usr` | `/dev/nflasha15` | 715.0 MiB | 1,000.0 MiB | +285 MiB |
| `/system` | `/dev/nflasha3` | 75.0 MiB | 150.0 MiB | 2× (accommodates BL31, OP-TEE, larger `av-cam.bin`) |
| `/usr/data/ai_dict/usr` | `/dev/nflasha22` | 65.0 MiB | 256.0 MiB | ~4× user AI dictionary capacity |
| `/usr/data/lut` | `nflasha30` -> `nflasha20` | 22.0 MiB | 100.0 MiB | 4.5× User LUT storage |
| `/usr/data/screen_reader_ext` | `/dev/nflasha17` | Absent | 300.0 MiB | New extended screen-reader voice partition |
| `/sec` | `/dev/nflasha9` | Absent | 8.0 MiB | New security partition |
| `/tmp` | `/dev/nflasha10` | 12.0 MiB | 100.0 MiB | 8.3× scratch space |
| Unmounted (`nflasha16/21/24/28/29`) | Various | Absent | 780.0 MiB | Additional unmounted staging/raw partitions |

## Limitations and next checks

- `VPMN` layer graphs and tensor shapes are parsed statically from `NA` v2 headers; on-chip NPU execution latency, quantization scale calibration, and exact `ai_model_category` `2..7` UI mappings remain **unverified** without hardware execution or tracing `libAiDictionary.so`.
- Partition sizes reflect `mount.conf` declarations in the firmware package, not live `df` measurements from a retail body.

## Reproduction

Verify the `NA` v2 archive header, Vivante `hw_target`, and Slot 21 tensor descriptors locally:

```sh
R6_DIR="/path/to/R6/firmware.tar_unpacked" .venv/bin/python - <<'PY'
import hashlib, os, struct
from pathlib import Path

aidir = Path(os.environ["R6_DIR"]) / "0700_part_image/dev/nflasha15.gz_unpacked_unpacked/data/ai_dict/default"
raw = b"".join((aidir / f"default.a{c}").read_bytes() for c in "abcde")
assert hashlib.sha256(raw).hexdigest() == "bd6d4bbf30dd32eabe455392ac1a88e1d199e939701c67134a68f2b3800fa048"
magic, rev, ver, n_slots, off1, sz1, off2, ent2_sz, off3, ent3_sz, off4, _ = struct.unpack_from("<4s11I", raw, 0)
print(magic, f"rev={rev} ver={ver} slots={n_slots}")
cur = off4
for i in range(n_slots):
    sid, in_b, out_b, sz = struct.unpack_from("<4I", raw, off2 + i * ent2_sz)
    p = raw[cur + 32 : cur + 32 + sz]
    vpmn_ver, hw_tgt = struct.unpack_from("<II", p, 4)
    name = p[0x0c:0x4c].split(b"\x00")[0].decode()
    if sid in (18, 19, 20, 21):
        print(f"slot {sid}: {sz} B vpmn={hex(vpmn_ver)} hw={hex(hw_tgt)} name={name}")
    cur += 32 + sz
PY
```
