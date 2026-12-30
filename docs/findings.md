# Sony A7R VI (ILCE-7RM6) consolidated findings, hardware specifications, and research notes

Last updated: 2026-12-31  
Scope: Consolidated hardware specifications, firmware architecture, verified static measurements, external cross-verifications, and open research notes for the Sony A7R VI (`ILCE-7RM6`, firmware `1.02`), compared against the A7 V (`ILCE-7M5`, `2.00`), A7R V (`ILCE-7RM5`, `4.00`), α6700 (`ILCE-6700`, `2.00`), and FX5 (`ILME-FX5`, Linux OSS archive).

All local analysis in this repository is strictly read-only static inspection of official firmware packages, published GPL kernel trees, and public CC0 RAW files. No camera was connected, written to, or rebooted. Every conclusion is labeled per [AGENTS.md](../AGENTS.md): **Direct observation**, **External report**, **Inference**, or **Unverified**.

## Analyzed firmware inputs

**Direct observation.** Local static verification rests on unmodified official packages identified by byte length, SHA-256, internal FDAT metadata, and verified extraction commits ([firmware-manifest.json](../data/firmware-manifest.json), [2026-12-07 XR2 comparison](research/2026-12-07-bionz-xr2-and-language-comparison.md), [2026-12-30 kernel diff](research/2026-12-30-bionz-xr2-security-and-kernel-diff.md)):

| Model | Firmware | SoC family | FDAT crypter | Internal model ID | Package bytes / SHA-256 (prefix) | Linux 5.15.179 OSS archive SHA-256 (prefix) |
| --- | --- | --- | --- | --- | --- | --- |
| A7R VI (`ILCE-7RM6`) | `1.02` (`20251204`) | BIONZ XR2 (`CXD90201`) | `CXD90201_k0` | `0x50030030` | `338,327,032` B / `831fa09a2839840c...` (JP = CN byte-identical) | `5593d21039d33342...` (`151,550,557` B) |
| A7 V (`ILCE-7M5`) | `2.00` (`20260127`) | BIONZ XR2 (`CXD90201`) | `CXD90201_k0` | Verified locally | Extracted via `fwtool.py` `a7iv` (`a2f77d6e`) | `a0bfc71e8ec4c229...` (`151,536,976` B) |
| FX5 (`ILME-FX5`) | Unversioned OSS (`20260127`) | BIONZ XR2 (`CXD90201`) | — | — | Kernel OSS tarball only | `1e1cf32816e84146...` (`151,522,353` B) |
| A7R V (`ILCE-7RM5`) | `4.00` | BIONZ XR (`CXD90057`) | `CXD90057_k8` | `0x11030080` | `754,525,608` B / `51e1176a255a9a4b...` | — |
| α6700 (`ILCE-6700`) | `2.00` | BIONZ XR (`CXD90057`) | `CXD90057` | Reference body | Extracted locally for language/NPU/BK4 checks | — |

## Hardware and SoC specification matrix

The table below consolidates hardware specifications verified directly from `linux.dtb`, `cxd90057.dtb`, `kemco.txt`, `tomco.txt`, `mount.conf`, `cpapp-b.bin`, `av-cam.bin`, `nflasha3`/`nflasha5`/`nflasha8`/`nflasha15`, and `default.aa..ae` (**Direct observation**, recorded in [2026-12-31-xr2-hardware-spec.json](../data/2026-12-31-xr2-hardware-spec.json), [2026-12-30-xr2-subsystems-and-cross-verification.json](../data/2026-12-30-xr2-subsystems-and-cross-verification.json), [2026-12-30-xr2-sensor-modes.json](../data/2026-12-30-xr2-sensor-modes.json), and [2026-12-30-xr2-vpmn-models.json](../data/2026-12-30-xr2-vpmn-models.json)).

### Compute, coprocessors, and programmable logic

| Subsystem | A7R VI (`ILCE-7RM6` 1.02) | A7 V (`ILCE-7M5` 2.00) | A7R V (`ILCE-7RM5` 4.00) | Evidence |
| --- | --- | --- | --- | --- |
| Main SoC | BIONZ XR2 (`CXD90201`) | BIONZ XR2 (`CXD90201`) | BIONZ XR (`CXD90057`) | Direct observation (`fwtool`, DTB) |
| Application CPU (MP, Linux) | Quad `arm,cortex-a53` (AArch64, `MP_CA53`), Linux `5.15.179-scel-rt84` | Quad `arm,cortex-a53` (AArch64, `MP_CA53`), Linux `5.15.179-scel-rt84` | Quad `arm,cortex-a35` (AArch64) | Direct observation (`linux.dtb`, `usb_pmg1.ko`) |
| Control Processor (CP, RTOS) | **6-core** `CP_CA55` (`tomco.txt` `tmon_cpu=0x3F`; cores 4–5 migration-isolated via `*_mig_off=0x30`), 32-bit Thumb-2 `cpapp-b.bin` (base `0x0AE00000`) | **6-core** `CP_CA55` (`tmon_cpu=0x3F`; `*_mig_off=0x30`), 32-bit Thumb-2 `cpapp-b.bin` | **4-core** CP (`tomco.txt` `tmon_cpu=0x0F`), `cpapp-b.bin` | Direct observation (`tomco.txt`, `cpapp-b.bin`) |
| Imaging RTOS (`av-cam.bin`) | Bare-metal AArch64 (`ORIL`, `15,368,224` B) | Bare-metal AArch64 (`ORIL`, `15,298,360` B) | Bare-metal AArch64 (`12,956,536` B) | Direct observation (`nflasha3`) |
| AI / NPU Accelerator | Integrated Vivante VIP (`hw_target=0x10000020`, NBG `0x10016`, `HLG_NPU`), **19 VPMN slots** (`40.29 MB`) | Integrated Vivante VIP (`hw_target=0x10000020`, NBG `0x10016`, `HLG_NPU`), **18 VPMN slots** (`38.51 MB`) | Separate AI chip (`adam_app.bin` `473,988` B; Vivante `hw_target=0x000000d4`, NBG `0x1000d`/`0x1000f`), **15 slots** (`31.41 MB`) | Direct observation (`ai_dict`, `nflasha3`) |
| DSPs | **Cadence Tensilica** DSP2 (`dsp2_{dtc,itc,txt}.bin`, Hostless Framework `3.2.0.1`, `AUDIO_DSP2` + `HLG_VDSP`) + DSP1 (`dsp1_txt.bin`, `176,412` B) | Identical `dsp2_*` binaries + DSP1 (`dsp1_txt.bin`, `176,716` B) | Absent from `nflasha3`/`nflasha8` | Direct observation (`nflasha3`, `nflasha8`) |
| Video & RAW Codec Hardware | 3-core `VCD_CORE_{0,1,2}`, `MCODEC_0..3`, on-chip `HLG_LLVC` / `PBL_AIC_PORT_G7_LLVC_CP_{R0,W0}` (X-OCN / ARW 6.0) | Identical `VCD_CORE_{0,1,2}`, `MCODEC_0..3`, `HLG_LLVC` hardware ports | `MCODEC_0..3`; zero `LLVC` / `XOCN` CP hardware ports | Direct observation (`cpapp-b.bin`, `av-cam.bin`) |
| Auxiliary FPGA | **Lattice MachXO3L `LCMXO3L-1300E-5WLCSP36`** (`nflasha3/pwm_fpga.bit`, `20,331` B, design `hermes_impl1.ncd`, built 2025-09-08, 359,640 bits, CRC `0x976D`) — **R6 exclusive** | **Absent** | **Absent** | Direct observation (`nflasha3/pwm_fpga.bit`) |
| Sub-CPUs / Auxiliary MCUs | `subcpu2.bin` (`510,108` B, ARM32 vector table), `bonobo.bin` (`172,144` B), `wole_app.dec` (`38,344` B) | `subcpu2.bin` (`510,108` B), `bonobo.bin` (`172,144` B), `wole_app.dec` (`38,344` B, identical) | `bonobo.bin` (`172,144` B), `wole_app.bin` (`42,456` B); no `subcpu2.bin` | Direct observation (`nflasha3`) |
| Interrupt / DMA / Decompressor | `arm,gic-v3`, 4× `snps,axi-dma-1.01a`, hardware LZ77 DMA `cxd,ldec` | Identical (`arm,gic-v3`, 4× AXI DMA, `cxd,ldec`) | `arm,gic-400` (GICv2), 2× `arm,pl330`, no `cxd,ldec` | Direct observation (DTB) |

### Memory, flash storage, and warm boot

| Subsystem | A7R VI (`ILCE-7RM6` 1.02) | A7 V (`ILCE-7M5` 2.00) | A7R V (`ILCE-7RM5` 4.00) | Evidence |
| --- | --- | --- | --- | --- |
| Main DRAM (`linux.dtb` / `kemco.txt`) | **6 GiB** (`0x180000000` @ `0x200000000`) + 512 MiB `/memory2@640000000` | **4 GiB** (`0x100000000` @ `0x200000000`) + 512 MiB `/memory2@640000000` | **4 GiB** (`mem=4G` @ `0x400000000`) | Direct observation (DTB, `kemco.txt`) |
| Linux `memrsv` vs kernel RAM | `5,693.38 MiB` reserved (20 regions, incl. dedicated **2 GiB** uncached buffer `0x80000000@0x300000000:uc`) -> ~`450.6 MiB` Linux RAM | `3,710.38 MiB` reserved (15 regions) -> ~`385.6 MiB` Linux RAM | `3,738.38 MiB` reserved (13 regions) -> ~`357.6 MiB` Linux RAM | Direct observation (`kemco.txt`) |
| CP DRAM map (`tomco.txt`) | `2,931.26 MiB` across 11 regions (largest: `2,333 MiB` uncached @ `0x2E300000`) | `2,931.26 MiB` across 12 regions (`1,504 + 1,024 MiB` uncached) | `2,828.00 MiB` across 5 regions | Direct observation (`tomco.txt`) |
| Internal eMMC (`mount.conf`) | **3.56 GiB** (`3,818,913,792` B, 24 partitions; `/usr` 1000 MiB, `/usr/data/ai_dict/usr` 256 MiB, `/usr/data/lut` 100 MiB, `/usr/data/screen_reader_ext` 300 MiB, `/sec` 8 MiB); `f_sdh30,sdhci` + inline `crypto-emmc` | Identical **3.56 GiB** 24-partition layout (`f_sdh30,sdhci` + `crypto-emmc`) | **1.74 GiB** (`1,864,302,592` B, 17 partitions; `/usr` 715 MiB, `ai_dict/usr` 65 MiB, `lut` 22 MiB); `arasan,sdhci` | Direct observation (`mount.conf`, DTB) |
| Warm Boot Image (`nflasha5` `WBI2`) | LZ77-compressed (`flags=0x9`, `warm.lz77=1`): `102.0 MB` payload -> **`351.8 MB` DRAM (3.45×)** | LZ77-compressed (`flags=0x9`, `warm.lz77=1`): `93.1 MB` payload -> **`314.7 MB` DRAM (3.38×)** | Uncompressed (`flags=0x0`): `243.4 MB` payload -> `271.2 MB` DRAM (1.11×) | Direct observation (`nflasha5`, `kemco.txt`) |

### Image sensor, optical bus, connectivity, and peripherals

| Subsystem | A7R VI (`ILCE-7RM6` 1.02) | A7 V (`ILCE-7M5` 2.00) | A7R V (`ILCE-7RM5` 4.00) | Evidence |
| --- | --- | --- | --- | --- |
| Image sensor chip ID | **`IMX01D`** (66.45 MP active `9984×6656`, 90 readout modes in `cpapp-b.bin`; Sony spec: 66.8 MP fully-stacked Exmor RS) | **`IMX910`** (32.74 MP active `7008×4672`, 63 readout modes; partially stacked) | **`IMX451`** (61 MP BSI; α6700 = `IMX684`) | Direct observation (`cpapp-b.bin` RTTI) · External report (stacking) |
| Sensor interface PHY | `ArgoSlvsecDriver` / **`ArgoSlvsecMphy`** (MIPI M-PHY) | `ArgoSlvsecDriver` / **`ArgoSlvsecMphy`** | `CetusSlvsecDriver` / `CetusSlvsecLink` | Direct observation (`cpapp-b.bin` RTTI) |
| Dual Gain (DCG) support | `appFw.so` (70 rules) + `cpapp-b.bin` **`DualGainHcLcCorrect`** & `MCONV_HI` guard | `appFw.so` (70 rules) + `cpapp-b.bin` `DualGain adjustment value` & `InnerGetInfo: img_mode Replace DualGain` | Legacy `appFw.so` only (5 strings); zero in `cpapp-b.bin` | Direct observation (`appFw.so`, `cpapp-b.bin`) |
| E-mount dynamic lens telemetry | 8 `Mount_DividedInfo_*` modules (adds **`ColorShading2GData`**); shared `lensfile.bin` (`262,592` B) | Same 8 modules + identical `lensfile.bin` | 7 modules (no `ColorShading2GData`) + identical `lensfile.bin` | Direct observation (`cpapp-b.bin`, `lensfile.bin`) |
| PCIe & CFexpress storage | 5× `cxd,pcie-rc` (no DTB `max-link-speed`; `kemco.txt` `pcie.speed0=1` CH0 only), `PCIE4LC`/`PCIE4LF`, `libInfraMediaCommon.so` decodes `2.5/5/8/16 GT/s` (Gen1–4), VPG P4 & P5, R6-only `[TK1] MinWriteSpeed_Seq16M_ES` & `Seq4M`; 2 CFexpress Type A slots | Same 5× `cxd,pcie-rc`, Gen1–4 decode, VPG P4 & P5; 1 CFexpress Type A slot | 5× `snps,dw-pcie`; 2 CFexpress Type A slots | Direct observation (DTB, `libInfraMediaCommon.so`) |
| USB & Alternate Mode | Dual OTG: `snps,dwc3` (SuperSpeed) + `snps,dwc2` (USB 2.0 + EHCI/OHCI), Infineon EZ-PD PMG1 (`usb_pmg1.ko`), ASIX/Realtek USB Ethernet (`ax88796b`, `ax_usb_nic`, `r8152v`, `r8153_ecm`), `u_audio.ko`, Apple MFi (`libimobiledevice-1.0`), **R6-only `libInfraAltModeUsb.so`** (`KIND_TC` / `KIND_RELEASE`) | Same DTB USB + `usb_pmg1.ko` + USB Ethernet + MFi; **no `libInfraAltModeUsb.so`** | Single `snps,dwc3` + `usb_beets.ko`; no USB Ethernet / `u_audio.ko` | Direct observation (DTB, `/usr/kmod`, `/usr/lib`) |
| Battery authentication | **R6-only `libInfraBattAuth.so`** (ECC cert/challenge module; referenced in `libIMDB.so`) | Referenced in `libIMDB.so`, `.so` omitted from package | Absent | Direct observation (`/usr/lib`, `libIMDB.so`) |
| Wi-Fi & Bluetooth | **Qualcomm QCA2066 / WCN6856 (Murata 2CX)** PCIe Wi-Fi 6E (`wlan_cnss_core_pcie.ko`, `amss.bin` `WLAN.HSP.1.1-04338`, `BTFW.HSP.2.1.0`); `qcom_cfg.ini` enables 6 GHz (`oem_6g_support_disable=0`), TWT, WPA3-SAE, with `gSet{Tx,Rx}Chainmask1x1=1` | Byte-identical `amss.bin`, `BDF/*_2cx_*.e8c`, `qcom_cfg.ini`, and `hpbtfw21.tlv` | Murata Type 1VY Wi-Fi 5 (`wlanIrq.ko`, `qwlan30.bin`, `bdwlan30_1vy_*.bin`) | Direct observation (`lib/firmware`, `PackageVersion.txt`) |
| Low-speed I/O (`linux.dtb`) | 4× DW UART (96 MHz), 4× SPI (1× PL022 + 3× DW SSI), 3× DW I2C (100 kHz), 2× `cxd,sio` | Identical | 5× PL011 UART, 5× PL022 SPI, 2× DW I2C, 0× `cxd,sio` | Direct observation (DTB) |
| Security & crypto hardware | ARM TF-A `bl31`, OP-TEE OS (`tee-raw`, 8 PTAs), RSA-3072 TA (`6c7aaf8c-...ta`), `cxd,crypto_ram`, inline `crypto-emmc`, `libupdatersec.so` (RSA-3072), `pub.key` RSA-3072, SENSER v2 RSA-4096 | Identical TEE stack & payload-identical TA (only randomized RSA-PSS signature differs) | Elliptic SPACC (`elpspacc*.ko`, `elpmem.ko`), `pub.key` RSA-2048, SENSER v1, no OP-TEE | Direct observation (`nflasha3`, `/usr/kmod`, `/usr/lib`) |

## Key research findings by domain

### 1. Security, kernel lineage, and regional language lock

- **Linux 5.15.179 convergence (`ILCE-7RM6`, `ILCE-7M5`, `ILME-FX5`) — Direct observation.** Across 60,683 regular files in Sony's GPL kernel archives, only 18 files differ: 17 files enable `CONFIG_ARM64_PSEUDO_NMI=y` and `snsc_boot_time` backtrace flushing on A7 V `2.00` and FX5 (`CUSTOMVER_STR "20260127"`) while R6 `1.02` (`"20251204"`) disables it (matching R6 `kemco.txt` omitting `irqchip.gicv3_pseudo_nmi=1`), and 1 file (`usb_otgcore.c`) removes an ioctl port-select call on FX5 (`[CPSW25-13366]`). [Kernel diff record](research/2026-12-30-bionz-xr2-security-and-kernel-diff.md)
- **SENSER v2 and reply type 9 — Direct observation.** Both R6 1.02 and A7 V 2.00 compile `libsencore.so` `NinThread` (`0xc838`, 2,932 B) exclusively against SENSER v2 (`xxhop2`/`xxstep2`/`xxjump2`/`xxkick2`), with zero runtime fallback to v1. Three RSA-4096 public keys in `/usr/share/data/key_{A,B,C}_public.json` gate three command dispatch tables (`pFunc_level_C` `0x0040`; `pFunc_level_B` `0x0010/0x0020/0x0040`; `pFunc_level_A` adds `0x0030/0xff00/0xff02` and `/ramdsk/dev/mode = "AA"`). Sending a legacy v1 HOP (`0x01`) elicits a 516-byte type `9` response, explaining external R6 1.01/1.02 diagnostics (`ma1co/Sony-PMCA-RE#773`). Completing authentication requires Sony's private RSA-4096 keys. [SENSER v2 record](research/2026-12-30-r6-senser-v2-and-language-lock.md)
- **Regional BK4 language presets — Direct observation.** All 12,830 UXC-v7 menu keys exist across English, Japanese, Simplified Chinese, and Korean in the identical JP/CN R6 `1.02` update package. Language visibility is controlled by 36 1-byte BK4 flags (`0x010d008f..0x010d00b1`, `0x010d0189`; `0x01` enabled, `0x02` disabled) across 14 factory preset files (`0110_backup/SYSARGO-DSLR/SL/`): `J1` enables 1 language (JA only, `ntsc_pal_selector=0x00`); **`KR2` and `CN2` share the exact same 7-language mask excluding English** (matching a policy shift introduced between A7R V `KR2` with 12 languages incl. EN and α6700/A7 V/A7R VI `KR2` with 7 languages). `libSaveLoadSettings.so` and CAMSET omit display language; changing languages on a restricted retail R6 remains **Unverified**. [Regional language CSV](../data/2026-12-30-r6-regional-languages.csv)

### 2. Sensor readout, Dual Gain, Vivante NPU, and UI diff

- **`IMX01D` sensor modes — Direct observation.** R6 `cpapp-b.bin` (`0xc1cbac`, stride `0x328` B) defines 90 active readout modes across full-frame 66.45 MP (`9984×6656`, 16 modes), 8.2K 16:9 (`8192×4608`, 6 modes), 28.4 MP APS-C (`6528×4352`, 12 modes), 6.3K Super 35 (`6308×3548`, 6 modes), 2×2 binned full-frame 3:2 (`4992×3328` / `4980×3320`, 9 modes) and 16:9 (`4980×2800`, 10 modes), plus 4.5K and vertical-skip AF/LV modes. [Sensor modes record](research/2026-12-30-xr2-sensors-and-ui-diff.md)
- **Dual Gain hardware vs lab measurements — Direct observation + External report.** R6 `cpapp-b.bin` includes `IMG:Async init DualGainHcLcCorrect WorkAround` and `MCONV_HI is invalid in DualGain mode`. External lab testing (CineD; Photons to Photos / PetaPixel) reports 7.2 ms (Dual Gain off) vs 15.6 ms (Dual Gain on) full-frame 4K 25p rolling shutter with up to 14 stops at SNR = 2 in video, and ~12.55 stops peak PDR on mechanical-shutter stills. [Dec 26 comparison](research/2026-12-26-a7rv-a7rvi-comparison.md) · [Dec 30 audit](research/2026-12-30-external-repos-and-r6-cross-verification.md)
- **Vivante VIP NPU models (`hw_target=0x10000020`) — Direct observation + Inference.** Of 19 R6 VPMN slots, 15 are byte-identical to A7 V 2.00, including XR2-new **Slot 18** (`64×64×4` UINT8 -> 3 spatial maps, aligning with `CnnLse` Bayer deep-learning AWB). R6 differentiates itself with **R6-exclusive Slot 21** (`AAAAADA.rsc`, two `65×25×1` FP16 inputs, 527 layers, aligning with R6-only `DNN_BIG_DF` big-defocus AF in `cpapp-b.bin`), **upgraded Slots 19 & 20** (landscape/portrait `416×288×3` -> 12 output tensors, +45.2% size over A7 V's 2-output human pose), and **updated Slot 7** (54 layers vs 42 on A7 V). [NPU models record](research/2026-12-30-xr2-npu-models-and-storage.md)
- **Shared XR2 UI evolution — Direct observation + Inference.** Every one of the 89 shared text differences between R6 `1.02` (`20251204`) and A7 V `2.00` (`20260127`) turns R6 developer placeholders for **C2PA certificates** and **Color Invert** into finalized English strings. A7 V `2.00` also adds 189 newer keys (`DISP hold`, `AWB Transition Speed`, group delete, plus placeholders for `RAW Histogram`, `Focus Range Limiter`, `USB Timecode Port 2`, `Auto Capture`, and `Star AF`), indicating shared XR2 roadmap development rather than hardware exclusive to A7 V. [Sensor & UI diff record](research/2026-12-30-xr2-sensors-and-ui-diff.md)

### 3. ARW 6.0 ("Compressed RAW 2"), video pipelines, and Open Gate

- **ARW 6.0 = SMPTE RDD 34:2015 LLVC — Direct observation + External report + Inference.** Both R6 and A7 V map still compressed RAW modes to `STILL_RAW_FORMAT_XOCN` / `STILL_XOCN_HQ` (`appFw.so`), `StillMP_Sequence_RAWCODEC_XOCN` (`av-cam.bin`), and `PBL_AIC_PORT_G7_LLVC` (`cpapp-b.bin`). Independent clean-room ARW 6.0 decoders merged in December (`inexin/Egami#632`, `NarrativeApp/LibRaw#7`) implement **SMPTE RDD 34:2015 (Sony LLVC)** for TIFF Compression `32766`. Locally, DNGLab `0.9.0` decoded all 21 public R5/R6 ARW samples (including 8 R6 ARW 6.0 standard and HQ files) with exact pixel checksum preservation through lossless DNG conversion, and macOS 27.2.1 Core Image rendered all 42 files. [RAW decoding record](research/2026-12-29-raw-decoding.md) · [Dec 30 audit](research/2026-12-30-external-repos-and-r6-cross-verification.md)
- **Video X-OCN/LLVC and Open Gate status — Direct observation.** Shared XR2 `av-cam.bin` contains a 29-entry LLVC/X-OCN encoder table (`0x436b84..0x436e3c`, profiles `115..118`, ~`3.07` to `1.08` bpp) spanning `8192×4608`, `7008×3942`, `6000×3378`, **`4992×3328` (3:2)**, `4992×2808`, `4992×2632`, `4096×2160`, and `3840×2160` — aligning with multi-body XR2 silicon (including `ILME-FX5` internal X-OCN / 5K 3:2 Open Gate). However, `libmpr.so`'s 22-entry `VideoParamComb` table is byte-identical between R6 (`0x36F248`) and A7 V (`0x36E1C8`) and contains **zero 3:2 Open Gate entries**. Stock R6 records 16:9 8K up to 30p (520 Mb/s 4:2:2 10-bit) and 4K up to 120p (280 Mb/s), plus external HDMI RAW `4576×2576` up to 59.94p (Atomos). R6 3:2 Open Gate recording remains **Unverified**. [BKIDs & rasters record](research/2026-12-30-r6-r5-feature-gates-and-rasters.md)

### 4. External cross-verifications and key refutations

| Subject | Result | Verified basis |
| --- | --- | --- |
| **`BK4 0x00280030` = CFexpress PCIe Gen3 ×1** (`Yangzhihong23/a7rvi-firmware-notes/docs/04-cfexpress-gen3.md`) | **Refuted** (bytes verified; PCIe interpretation disproved) | **Direct observation**: `0x00280030` is a 12×5 `uint16_t` array (`[66,66,66,259,259]` × 12 on R6; `259 = 0x0103` -> `03 01`) loaded by `cpapp-b.bin` `0x0B92E2BE` (table `0x0BC1DD5C` -> RAM `0x0C4E23EA`) and packed into Frontcon `HWEndData` battery-end packets at `0x0B92E8E6` (`ldrh.w r3, [r5, #0x240]`, with `0x00280031` delta at `0x0B92EAA6`) alongside `0x00280037` (`"Anton"`) and `0x00280038` (`"Digital"`). The SD-only α6700 (0 CFexpress slots) shares identical `0x00280030` bytes (`[69×5]` × 12) with A7 V. `libInfraMediaCommon.so` never reads subsystem `0x0028`. [Dec 30 audit](research/2026-12-30-external-repos-and-r6-cross-verification.md#bk4-0x00280030-is-frontcon-battery-end-data-not-cfexpress-pcie) |
| **`Yangzhihong23` `cpapp-b.bin` burst / AF / AED checks** (`f2ebf447`) | **Verified** | **Direct observation**: `cpapp-b.bin` SHA-256 matches `f1dc9fc5...`; Thumb-2 disassembly confirmed burst interval switch (`0x0B776082`, `8/16/33/50/66/100/200 ms -> 120/60/30/20/15/10/5`), `AfCalc` (`0x0B579246`), and AED 64-bit wait comparison (`0x0B3B3526`/`0x0B3B3538`). |
| **`van4erbrn-ai/ILCE-7M5-CXD90201` architectural findings** (`60fe1f33`) | **Verified on R6 1.02** | **Direct observation**: Confirmed byte-identical 22-entry `VideoParamComb` (`libmpr.so`), X-OCN/LLVC hooks, 70 Dual Gain `appFw.so` rules + `cpapp-b.bin` Dual Gain code, and `PRM_FEATURE_MANAGER_shutter_type_elec_strobe_flash` on R6 1.02. |
| **`lensfile.bin` and `AdamSequencer`** as AF-C burst-cap sources | **Ruled out** | **Direct observation**: `lensfile.bin` (`262,592` B) is byte-identical across R5, A7 V, and R6; `AdamSequencer` controls Vivante NPU job cadence (`dlp_sequence_manager.cpp`), not E-mount lens AF-C caps. |

### 5. A7R V (4.00) and A7 IV comparison summary

- **BKID parity (Direct observation)**: Resolved exact `0x02cfxxxx` IDs across R6 `1.02`, A7 V `2.00`, and R5 `4.00` for Shutter Angle (`0x02cf138a`/`136e`/`0fda`), Anamorphic De-Squeeze (`0x02cf18c4`/`1a51`/`18a4`), User LUTs (`0x02cf1085`/`1057`/`1312`), and Base ISO (`0x02cf107b`/`104d`/`1308`), all sharing identical `UC2` stock defaults. `BKID_APP_SETTING_DUAL_GAIN_SHOOTING` exists only on XR2 (`0x02cf1a5b` R6 / `0x02cf1497` A7 V). [BKID record](research/2026-12-30-r6-r5-feature-gates-and-rasters.md)
- **A7R V public modifications (External report)**: Arcane Lantern reports `3840×2560` 3:2 Open Gate at 23.98p, 25p, 59.94p (via 3168×2112 binned upscaling, intermittent playback errors), and PAL 50p (Dec 28 tester footage; intermittent activation, vertical stretching, and `3840×2560` exceeding HEVC Level 5.1/5.2 picture-size limit by 10.29%). ArakiW 4.39 reports in-camera Ultra HDR, focus stacking, 240.8 MP Pixel Shift compositing, waveform, and 17³ user LUTs; Hearts-Ace 4.85 remains build-tested only (`device_acceptance_tested: false`). None of these catalogues include an `ILCE-7RM6` profile. [PAL 50p record](research/2026-12-29-pal-recording-and-settings.md) · [R5 feature status](research/2026-12-26-a7rv-public-feature-status.md) · [A7 IV reference](research/2026-12-26-a7-iv-public-feature-status.md)

## Ecosystem and tooling status (as of 2026-12-31)

| Tool / Project | Version / Pinned ref | A7R VI (`ILCE-7RM6`) status | Notes |
| --- | --- | --- | --- |
| `DavidBuchanan314/fwtool.py` (`a7iv`) | `a2f77d6e` (2026-11-29) | **Offline decrypt + unpack works** (`CXD90201_k0`) | Read-only extraction verified; repacking/flashing blocked by RSA-3072 signature (`libupdatersec.so`). |
| `masterflai/pmca-re-reloaded` | `v1.21.0` (2026-12-24) | Offline FDAT decrypt (`v1.20.0`, user key); **SENSER v2 unsupported** | Added CAMSET memory-set titles and `catalog-check`; notes hardware signature blocks modified firmware. |
| `camset-dev/camset` | `v0.7.5` (2026-12-29) | **No `ILCE-7RM6` definition** | Ships `ILCE-7RM5_fw4.00` (311 measured / 2,531 unverified) and `ILCE-7M5_fw2.00`. |
| `dnglab/dnglab` | `v0.9.0` (`1da3b50`) & PR `#1021` | **Lossless + ARW 6.0 decode verified** (21/21 local files) | Open PR `#1021` fixes MakerNote tag `0x9416` lens ID `+3` offset on ILCE-7M5 and ILCE-7RM6. |
| `LibRaw` / `darktable` | `202611` snapshot / `NarrativeApp#7` / `darktable 5.8.0` | **ARW 6.0 supported in snapshot & NarrativeApp `0.22.3` fork** | Upstream `0.22.3` release lacks ARW 6.0 (`kuolas/raw-files#392`); `darktable 5.8.0` needs LibRaw `202611`+. |
| `inexin/Egami` | PR `#632` & `#637` (merged Dec 19–20) | **Clean-room ARW 6.0 (LLVC) + distortion correction** | Matches Adobe DNG Converter within 0.74% on 12 R6 samples; 12-bit Compressed not supported. |
| `storytold/craft-libs` | PR `#7290`, `#2125`, `#1877` (open Dec 22–27) | Sparse ARW 6.0 probing (~1.5 MB) & pre-demosaic lateral CA | Confirms R6 (and α6700) camera JPEGs do not apply vignetting tables (`-0.03 EV` measured). |
| Adobe ACR / Capture One / Apple Core Image | ACR 18.3.2 / C1 16.8.1 / macOS 27.2.1 | ACR preliminary (no Camera Matching); C1 lossless only; Core Image renders all 21 pairs | `cyZhu98/a7r6-looks` provides community desktop profiles. |
| Sony Camera Remote SDK / `Saschl/alpha-gps` | SDK `2.02.00` / PR `#387` (merged Dec 20) | Official SDK support; BLE GPS/shutter/time sync confirmed on Android 17 | `alpha-gps#368` notes Wi-Fi connection did not work; BLE auto-reconnect works. |
| `naritai-pro/ARW-Preview-Tools` | `v1.0.0` (2026-12-29) | Embedded JPEG previews (`9984×6656`, `6528×4352`) | Reads IFD2 preview with IFD0 fallback; not a RAW pixel decoder. |

## Open questions and next checks

All items below remain **Unverified** on physical A7R VI (`ILCE-7RM6` 1.02) hardware or open in static analysis:

1. **Negotiated CFexpress Type A PCIe generation (`LnkSta`) and sustained throughput**: Software supports decoding 16 GT/s (Gen4) and VPG P4/P5, and neither `linux.dtb` nor `kemco.txt` caps CH1/CH2, but live `LnkSta` speed/width on each physical card slot has not been measured on hardware.
2. **Role of R6-exclusive Lattice MachXO3L FPGA (`pwm_fpga.bit`, `hermes_impl1.ncd`)**: Identified statically in `nflasha3` (`LCMXO3L-1300E-5WLCSP36`, absent from A7 V and A7R V); its physical board function (e.g., PWM shutter/IBIS/display/timing control) and loader call chain remain to be traced.
3. **808-byte `IMX01D` sensor-mode struct layout**: Exact per-mode frame rates, 12/14/16-bit ADC depths, and Dual Gain flags inside `cpapp-b.bin` (`0xc1cbac`, stride `0x328`) are not yet decoded.
4. **Wi-Fi 6E runtime chainmask and 6 GHz regulatory activation**: `qcom_cfg.ini` sets both `gEnable2x2=1` and `gSet{Tx,Rx}Chainmask1x1=1` alongside `oem_6g_support_disable=0`; runtime MIMO configuration and regional 6 GHz availability require hardware RF/association observation.
5. **12-bit ARW 6.0 and AF-C lens caps**: Public CC0 R6 samples tested locally are all single-shot 14-bit (`R6 1.01`); continuous-shooting electronic-shutter standard Compressed RAW (12-bit per Sony docs) from `R6 1.02` and the source of lens-specific AF-C caps (e.g., `SEL50F18F` listed under both 20 and 15 fps) remain open.
6. **Hardware modification, language activation, and Open Gate**: With RSA-3072 firmware signing (`libupdatersec.so`), OP-TEE + inline eMMC crypto, and RSA-4096 SENSER v2 (`libsencore.so`), there is no verified public method for code execution, Open Gate recording, or language unlocking on a region-restricted A7R VI `1.02`.
7. **Camset `ILCE-7RM6` definition**: Building a verified Camset definition requires controlled `CAMSET.DAT` diffs from a retail A7R VI `1.02` body.

## Index of structured datasets and primary records

- **Structured datasets (`data/`)**:
  - [2026-12-31-xr2-hardware-spec.json](../data/2026-12-31-xr2-hardware-spec.json) — DTB peripheral counts, `tomco.txt`/`kemco.txt` CPU & DRAM totals, R6-exclusive Lattice FPGA header, Tensilica DSP2, and `nflasha3`/`nflasha8` hashes
  - [2026-12-30-xr2-subsystems-and-cross-verification.json](../data/2026-12-30-xr2-subsystems-and-cross-verification.json) — `BK4 0x00280030` 4-model proof, `cpapp-b.bin` disassembly verification, `/usr/{kmod,lib,bin}` diffs, R6-only libs, Wi-Fi 6E, and `WBI2` headers
  - [2026-12-30-xr2-sensor-modes.json](../data/2026-12-30-xr2-sensor-modes.json) — RTTI sensor chip IDs, `IMX01D`/`IMX910` readout geometries, and UXC-v7 English UI diffs
  - [2026-12-30-xr2-vpmn-models.json](../data/2026-12-30-xr2-vpmn-models.json) — Complete Vivante VIP NPU per-slot tensor metadata and hashes across 4 cameras
  - [2026-12-30-r6-r5-bkid-comparison.json](../data/2026-12-30-r6-r5-bkid-comparison.json) — Resolved `0x02cfxxxx` BKIDs, `UC2` defaults, and `av-cam.bin` 29-entry X-OCN/LLVC table
  - [2026-12-30-r6-regional-languages.csv](../data/2026-12-30-r6-regional-languages.csv) — All 14 R6 regional BK4 presets, hashes, and enabled language lists
  - [2026-12-29-dnglab-decode.csv](../data/2026-12-29-dnglab-decode.csv) & [2026-12-26-dnglab-geometry.csv](../data/2026-12-26-dnglab-geometry.csv) — 21-sample ARW/DNG decode and Core Image rendering measurements
  - [firmware-manifest.json](../data/firmware-manifest.json) & [2026-11-16-r5-fx3-static-audit.json](../data/2026-11-16-r5-fx3-static-audit.json)
- **Key dated records (`docs/research/`)**:
  - [External XR2 repo audit & BK4 `0x00280030` cross-verification](research/2026-12-30-external-repos-and-r6-cross-verification.md)
  - [XR2 peripheral drivers, connectivity, R6-only libraries, and `WBI2`](research/2026-12-30-xr2-peripherals-connectivity-and-wbi.md)
  - [XR2 sensor chip IDs, readout modes, E-mount telemetry, and UXC UI diff](research/2026-12-30-xr2-sensors-and-ui-diff.md)
  - [XR2 Vivante NPU models, neural archives, and flash layout](research/2026-12-30-xr2-npu-models-and-storage.md)
  - [R6 SENSER v2 authentication and regional BK4 language presets](research/2026-12-30-r6-senser-v2-and-language-lock.md)
  - [XR2 Linux 5.15.179 kernel diff, DTB hardware, and TEE architecture](research/2026-12-30-bionz-xr2-security-and-kernel-diff.md)
  - [R6/R5 BKID mappings, XR2 X-OCN rasters, and `lensfile.bin`](research/2026-12-30-r6-r5-feature-gates-and-rasters.md)
  - [RAW decoding with DNGLab 0.9.0](research/2026-12-29-raw-decoding.md) · [PAL 50p and settings](research/2026-12-29-pal-recording-and-settings.md) · [External sources](sources.md)
