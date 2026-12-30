# BIONZ XR2 (`CXD90201`) core architecture, live WBI2 clock measurements, DFS, and subsystem throughput

Date: 2026-12-31  
Scope: Read-only static inspection of official firmware packages for A7R VI (`ILCE-7RM6` 1.02), A7 V (`ILCE-7M5` 2.00), A7R V (`ILCE-7RM5` 4.00), and α6700 (`ILCE-6700` 2.00) — including bit-exact LZ77 decompression of factory-booted Linux RAM snapshots (`nflasha5` `WBI2`), Thumb-2 disassembly of `cpapp-b.bin`, Vivante `VPMN` NBG header parsing, `codec/vcd_firmware_*.bin`, `kemco.txt`/`tomco.txt`/`MIS.bin`, `av-cam.bin`, `appFw.so`, and published Sony GPL Linux `5.15.179` / `4.9.337` kernel trees. No camera was connected, written to, or rebooted.  
Structured dataset: [2026-12-31-xr2-core-performance-and-clocks.json](../../data/2026-12-31-xr2-core-performance-and-clocks.json)

## Summary

1. **Direct observation — Live factory-booted CPU silicon revisions (`WBI2` `boot_cpu_data`).** Reconstructing Sony's kernel LZ77 decompressor (`lib/lz77/lz77_inflate.c`, `kernel/power/wbi_lz77.c`) recovers bit-exact live kernel RAM from `nflasha5` (`WBI2`) across all four cameras. Both BIONZ XR2 cameras (`ILCE-7RM6` 1.02 and `ILCE-7M5` 2.00) boot on **quad ARM Cortex-A53 `r0p4`** (`MIDR_EL1 = 0x410fd034`, `REVIDR_EL1 = 0x00000380`) with **GICv3 system-register CPU interface** (`ID_AA64PFR0_EL1 = 0x01002222`), **16 MHz** global timer (`32.00 BogoMIPS`, `lpj = 16000`), **`SMP PREEMPT_RT`**, and **OP-TEE `4.7.7`**. Both BIONZ XR cameras (`ILCE-7RM5` 4.00 and `ILCE-6700` 2.00) boot on **quad ARM Cortex-A35 `r0p2`** (`MIDR_EL1 = 0x410fd042`, `REVIDR_EL1 = 0x00000000`) with GICv2 MMIO, **2 MHz** global timer (`4.00 BogoMIPS`, `lpj = 20000`), and non-RT `SMP PREEMPT`. All four models expose hardware AES+PMULL, SHA1, SHA256, CRC32, 64-byte L1I/L1D lines (`CTR_EL0 = 0x84448004`), and 7 PMUv3 performance counters.
2. **Direct observation — 328 live hardware-measured PLL and engine clocks (`struct clk_core`).** Scanning factory-booted `struct clk_core` tables in `WBI2` RAM extracts **328 live clock rates spanning 34 distinct frequencies**, matching **100% identically** between A7R VI `1.02` and A7 V `2.00`: `pll0` **`2,592 MHz`**, `pll4` **`2,040 MHz`** (`lm_v_ctrl_m` **`1,020 MHz`**, `lm_v_ctrl` **`680 MHz`**), `pll6` **`1,776 MHz`** (**`audio_dsp1_clk = 888 MHz`**, Cadence Tensilica **`audio_dsp2_clk = 592 MHz`**), `pll3` **`1,584 MHz`** (**`396 MHz`** AXI across PCIe/USB3.2/eMMC/DMAC/COPY/FEC/LDEC/TZC-400/SRAM, **`528 MHz`** `lm_v_v`, **`198 MHz`** AHB, **`99 MHz`** APB), `pllsd` **`1,536 MHz`** (**`768 MHz`** UHS-I SD4, **`51.2 MHz`** UHS-II SD4, `96 MHz` UARTs), `pll2_0`/`pll2_1` (`1,536`/`1,474.56 MHz` audio), and `pll5` **`1,188 MHz`** (**`594 MHz`** `crypto_e0/e1`, `lm_v_core`, `emmc_sd4clk`).
3. **Direct observation — Fine-grained 3-axis DFS, dynamic SCU scaling, and R6-exclusive bandwidth arbitration.** Whereas `CXD90057` (`cpapp-b.bin`) scales clocks coarsely, `CXD90201` introduces **16 fractional CPU clock gears (`DFS_CPU_1_16` to `DFS_CPU_1_1`, 6.25%–100%)**, **8 AVB imaging pipeline gears (`DFS_AVB_1_8` to `DFS_AVB_1_1`, 12.5%–100%)**, **DDR P-state scaling (`MBSBAM_PSTATE` + `DFS_STATE_DDR_SLEEP`)**, dynamic `GCRG8` switching (`396 MHz` / `297 MHz`) and `LCRG2` stepping down to `49.5 MHz`, plus `npu_clk` (`0–100%`). A7R VI uniquely adds `AVB::SetBwLimit`, `SetBWLimitCamHead`, `SetBWLimitDevelop`, and `bwlimit_head` to arbitrate DRAM contention between its 66.45 MP `IMX01D` front-end and the Vivante NPU.
4. **Direct observation — 2× eMMC speed & capacity, 2× on-die eSRAM, zero-AXI-SRAM NPU integration, and 2.5× larger Imola3 VCD firmware.** Live `WBI2` kernel probe logs confirm **SkyHigh `S40008` (`3,728 MiB`, rev `0x10`) in `HS400` mode** (up to 400 MB/s) on both R6 and A7 V — doubling both capacity and bus speed over **Samsung `4FTE4R` (`1,864 MiB`, rev `0x01`) in `HS200` mode** (up to 200 MB/s) on R5 and α6700. On-die eSRAM doubles from **16 MiB** (`CXD90057`) to **32 MiB** (`sram2` + `sram3`, plus 64 KiB `sram1` on `CXD90201`). Integrating Vivante VIP (`hw_target = 0x10000020`) on-die eliminates the external 1 MiB AXI staging SRAM (`axi_sram = 0 B` vs `1,048,576 B` on XR) and cuts summed NPU pool memory by **44.4%** (`807,936 B` vs `1,452,288 B`) while running **19 models / 2,077 layers** on R6 (including FP16 Slot 21 and INT8 models). Video encoding moves from Imola2 (`10.4 MiB`, `SW_VER_46_21_02_0`) to 3-core Imola3 (`26.0 MiB`, `SW_VER_53_22_01_0`).
5. **Unverified — What static firmware does not expose.** Exact peak CPU operating frequencies (MHz) for `MP_CA53` and `CP_CA55`, exact L1/L2/L3 cache capacities in KiB (`struct cacheinfo` is unpopulated in Sony camera kernels), exact `CXD90201` LPDDR transfer rate in MT/s (`MIS.bin` is omitted from XR2 updater packages), and live NPU/VDSP TOPS throughput are **Unverified** and explicitly separated below.

## Live factory-booted CPU architecture and silicon revisions

**Direct observation.** Sony's `WBI2` warm-boot partition (`nflasha5`) captures a live snapshot of factory-booted Linux DRAM. On BIONZ XR2, each 4 KiB page is compressed with Sony's custom LZ77 scheme (`flags = 0x9`, `WBI_COMPRESS | WBI_LZ77_COMPRESS`, method byte `0xF0` compressed / `0x0F` raw, explicit `bd = 0` page terminator). Inflating `nflasha5` recovers `boot_cpu_data` (`struct cpuinfo_arm64`) and kernel boot logs directly from physical RAM across all four bodies:

| Metric (`boot_cpu_data` / live `dmesg`) | A7R VI (`ILCE-7RM6` 1.02) | A7 V (`ILCE-7M5` 2.00) | A7R V (`ILCE-7RM5` 4.00) | α6700 (`ILCE-6700` 2.00) |
| --- | --- | --- | --- | --- |
| **MP CPU Core (`MIDR_EL1`)** | **Quad ARM Cortex-A53 `r0p4`** (`0x410fd034`) | **Quad ARM Cortex-A53 `r0p4`** (`0x410fd034`) | **Quad ARM Cortex-A35 `r0p2`** (`0x410fd042`) | **Quad ARM Cortex-A35 `r0p2`** (`0x410fd042`) |
| **`REVIDR_EL1`** | `0x00000380` | `0x00000380` | `0x00000000` | `0x00000000` |
| **`CTR_EL0` (Cache Geometry)** | `0x84448004` (64 B L1I VIPT, 64 B L1D, 64 B CWG/ERG) | `0x84448004` (identical) | `0x84448004` (identical) | `0x84448004` (identical) |
| **`DCZID_EL0`** | `0x00000004` (`DC ZVA` 64 B) | `0x00000004` | `0x00000004` | `0x00000004` |
| **`ID_AA64ISAR0_EL1`** | `0x00011120` (**AES, PMULL, SHA1, SHA256, CRC32**) | `0x00011120` (identical) | `0x00011120` (identical) | `0x00011120` (identical) |
| **`ID_AA64PFR0_EL1`** | `0x01002222` (EL0–EL3 64/32-bit, FP+NEON, **GICv3 sysreg**) | `0x01002222` (identical) | `0x00002222` (EL0–EL3 64/32-bit, FP+NEON, GICv2 MMIO) | `0x00002222` (identical) |
| **`ID_AA64MMFR0_EL1`** | `0x00001122` (40-bit PA, 16-bit ASID, 4K/64K pages) | `0x00001122` | `0x00101122` (40-bit PA, 16-bit ASID, 4K/64K pages) | `0x00101122` |
| **`ID_AA64DFR0_EL1` & PMU** | `0x10305106` (6 BRP, 4 WRP, **PMUv3 7 counters**) | `0x10305106` (**PMUv3 7 counters**) | `0x10305106` (**PMUv3 7 counters**) | `0x10305106` (**PMUv3 7 counters**) |
| **Global Timer (`CNTFRQ_EL0`)** | **`16.00 MHz`** (62.5 ns tick, `32.00 BogoMIPS`, `lpj=16000`) | **`16.00 MHz`** (`32.00 BogoMIPS`, `lpj=16000`) | **`2.00 MHz`** (500 ns tick, `4.00 BogoMIPS`, `lpj=20000`) | **`2.00 MHz`** (`4.00 BogoMIPS`, `lpj=20000`) |
| **Linux RT & TEE** | `5.15.179-scel-rt84` (`PREEMPT_RT`), **OP-TEE `4.7.7`**, Pseudo-NMI **off** | `5.15.179-scel-rt84` (`PREEMPT_RT`), **OP-TEE `4.7.7`**, **GICv3 Pseudo-NMI on** | `4.9.337-scel` (`PREEMPT`), no OP-TEE | `4.9.337-scel` (`PREEMPT`), no OP-TEE |
| **CP RTOS Cluster (`tomco.txt`)** | **6-core `CP_CA55`** (`tmon_cpu=0x3F`), cores 4–5 migration-isolated (`*_mig_off=0x30`) | **6-core `CP_CA55`** (`tmon_cpu=0x3F`), cores 4–5 isolated (`*_mig_off=0x30`) | **4-core CP** (`tmon_cpu=0x0F`), no migration isolation | **4-core CP** (`tmon_cpu=0x0F`), no migration isolation |

> **Important methodological note (Direct observation + External report).** On AArch64 Linux, `BogoMIPS` is calculated directly from `2 × CNTFRQ_EL0` (`32.00` for 16 MHz on XR2; `4.00` for 2 MHz on XR) and **does not represent CPU core clock speed**. Likewise, `struct cacheinfo` is not populated in Sony's kernel builds across any of the four `WBI2` RAM dumps, so exact L1/L2 cache capacities in KiB remain **Unverified**.

**External report (ARM official architecture specifications) + Inference.** Comparing the directly verified core types:
- **MP cluster (Linux UI, media I/O, networking, TEE)**: Moving from **ARM Cortex-A35** (partial dual-issue efficiency pipeline) to **ARM Cortex-A53** (symmetric dual-issue 8-stage in-order pipeline) alongside **`SMP PREEMPT_RT`**, an **8× higher-resolution 16 MHz timer**, and **GICv3 system-register interrupt delivery** improves worst-case interrupt latency and multi-threaded OS throughput for concurrent menu UI, USB/PCIe/Wi-Fi 6E I/O, and OP-TEE security workloads.
- **CP cluster (real-time camera control, AF, shutter, IBIS, DFS)**: Expanding from a **4-core CP** to a **6-core ARM Cortex-A55 (`CP_CA55`)** adds **+50% core count** on an ARMv8.2-A DynamIQ microarchitecture (10-stage pipeline with private per-core L2 caches; ARM specifies ~18% higher IPC and up to 2× memory efficiency versus Cortex-A53). Pinning cores 4–5 out of Automatic Task Migration (`auto_mig_off=0x30`, `ext_tsk_mig_off=0x30`, `init_fin_off=0x30`) reserves two deterministic real-time cores on XR2 alongside four dynamically balanced cores.

## Live hardware-measured `CXD90201` PLLs and engine clocks

**Direct observation.** Resolving `kimage_vbase` from `lin_clk_cxd_data_pll` in factory-booted `WBI2` kernel RAM and reading every registered `struct clk_core` (`rate` at offset `+0x58`) yields **328 live clock rates** on A7R VI `1.02` and **328 live clock rates** on A7 V `2.00`, with **zero differences between the two cameras**. Every PLL matches `clk-lin.c`'s `g_fpga_env_gcrg_freq1` (`prm_init_pll_N`) multiplier against the 24 MHz reference crystal (`c_clk_in` / `m_clk_in`):

```mermaid
flowchart LR
    XTAL["24.000 MHz Crystal\nc_clk_in / m_clk_in"]

    XTAL --> PLL0["PLL0 (G0): 2,592 MHz"]
    XTAL --> PLL4["PLL4 (G7): 2,040 MHz"]
    XTAL --> PLL6["PLL6 (G9): 1,776 MHz"]
    XTAL --> PLL3["PLL3 (G6): 1,584 MHz"]
    XTAL --> PLLSD["PLLSD (G14): 1,536 MHz"]
    XTAL --> PLL20["PLL2_0 (G4): 1,536 MHz"]
    XTAL --> PLL5["PLL5 (G8): 1,188 MHz"]

    PLL0 --> G0["gcrg0_0: 216 MHz\nlm_54: 54 MHz"]
    PLL4 --> G7["lm_v_ctrl_m: 1,020 MHz\nlm_v_ctrl: 680 MHz\nlcrg3_0/1: 340 MHz"]
    PLL6 --> G9["audio_dsp1_clk: 888 MHz\naudio_dsp2_clk: 592 MHz"]
    PLL3 --> G6["gcrg6_0: 792 MHz -> 396 MHz AXI\n(PCIe / USB3.2 / eMMC / DMAC / COPY / TZC)\nlm_v_v: 528 MHz · AHB: 198 MHz · APB: 99 MHz"]
    PLLSD --> G14["uhs1_sd_sd4clk: 768 MHz\nUART / TPU: 96 MHz · UHS-II: 51.2 MHz\nUSB2 OHCI: 48 MHz · Timers: 4 MHz"]
    PLL20 --> PLL21["gcrg4_0: 30.72 MHz -> PLL2_1 (G5): 1,474.56 MHz\naudio_if_pwmclk: 36.864 MHz · mclk: 24.576 MHz"]
    PLL5 --> G8["594 MHz: crypto_e0/e1, emmc_sd4clk, lm_v_core\n396 / 297 MHz dynamic (GCRG8 /3 vs /4)"]
```

| PLL / Source (GCRG ID) | Live VCO Rate (MHz) | Key Derived Engine & Bus Clocks (Live `struct clk_core`, R6 = A7 V) |
| --- | --- | --- |
| `c_clk_in`, `m_clk_in` | `24.000` (`12.000` `/2`) | Reference oscillator inputs |
| `pll0` (`G0`, `N=108`) | **`2,592.000`** | `gcrg0_0` = `216.000 MHz`; `lm_54` = `54.000 MHz` |
| `pll4` (`G7`, `N=85`) | **`2,040.000`** | **`lm_v_ctrl_m` = `1,020.000 MHz`** (`gcrg7_0`); **`lm_v_ctrl` = `680.000 MHz`** (`gcrg7_1`/`lcrg3_2`); `lcrg3_0/1` = `340.000 MHz` |
| `pll6` (`G9`, `N=74`) | **`1,776.000`** | **`audio_dsp1_clk` = `888.000 MHz`** (`gcrg9_0`/`lcrg7_0`); **Tensilica `audio_dsp2_clk` = `592.000 MHz`** (`gcrg9_1`) |
| `pll3` (`G6`, `N=66`) | **`1,584.000`** | `gcrg6_0` = `792.000 MHz`; **`396.000 MHz` AXI** (96 clocks: `pcie4lc/4lf/2lm0/2lm1/1l`, `usb32`, `emmc_aclk`, `m_dmac1..4/s`, `copy0..3`, `fec`, `ldec`, `tzc400`, `sram_a0/a1`, `audio_dsp1/2_bclk`, `lm_dsp_396`); **`lm_v_v` = `528.000 MHz`** (`gcrg6_1`); **`198.000 MHz` AHB** (21 clocks); **`99.000 MHz` APB** (94 clocks); `9.9 MHz` PCIe aux; `0.99 MHz` USB32 suspend |
| `pllsd` (`G14`, `N=64`) | **`1,536.000`** | **`uhs1_sd_sd4clk` = `768.000 MHz`** (`gcrg14_0`); `m_uart1..3` / `cm_tpu0..5` = `96.000 MHz`; **`uhs2_0/1_sd4clk` = `51.200 MHz`** (`gcrg14_1/2`); `usb20_ohci` = `48.000 MHz`; `m_timer00..15` = `4.000 MHz` |
| `pll2_0` (`G4`) -> `pll2_1` (`G5`) | **`1,536.000`** -> **`1,474.560`** | `gcrg4_0` = `30.720 MHz`; `audio_if_pwmclk` = `36.864 MHz`; `audio_if_mclk` = `24.576 MHz` |
| `pll5` (`G8`, `N=99` × `12 MHz`) | **`1,188.000`** | **`594.000 MHz`** (`crypto_e0_clk`, `crypto_e1_clk`, `emmc_sd4clk`, `lm_v_core`, `lm_v_core_v`); `396.000 MHz` (`gcrg8_0/1`); `297.000 MHz` (`lcrg6_3`, `m_peri_nic_u3clk`) |

**Non-Linux GCRGs (Direct observation from `clk-lin.h`/`clk-lin.c` and `cpapp-b.bin`).** `clk-lin.h` defines `NUMBER_OF_GCRG_INSTANCE = 21`, meaning **13 additional PLL/GCRG blocks** are owned by bare-metal CP/imaging firmware rather than Linux. Thumb-2 inspection of `cpapp-b.bin` confirms `G12`/`G13` (`0xFC5BD000`/`0xFC5BE000`, `2,592 MHz / 2 = 1,296 MHz`) drive `lvds`/`mipidsi` display/EVF interfaces, while `G15`, `G16`, `G17`, `G19`, and `G20` carry reset defaults of `N = 66` (`1,584 MHz / 2 = 792 MHz`). By contrast, `CXD90057`'s Linux driver (`clk-cxd-900xx.c`) exposes only fixed synthetic clock stubs (`1536`, `396`, `198`, `192`, `108`, `99`, `96`, `48`, `24`, `12`, `4`, `2`, `1 MHz`, `400 kHz`, `33 kHz`).

## Dynamic Frequency Scaling (DFS) and DRAM bandwidth arbitration

**Direct observation.** Thumb-2 disassembly and string/register auditing of `cpapp-b.bin` reveal a major power-performance management redesign between `CXD90057` and `CXD90201`:

| Control Domain | A7R VI (`ILCE-7RM6` 1.02) | A7 V (`ILCE-7M5` 2.00) | A7R V (`ILCE-7RM5` 4.00) & α6700 (`2.00`) |
| --- | --- | --- | --- |
| **CPU DFS gears (`C:`)** | **16 fractional gears** (`DFS_CPU_1_16` .. `DFS_CPU_1_1`, 6.25%–100%), regs `0xFC5E5010/5130/5210/5330` | Same **16 fractional gears** | Coarse step model (`DFS_FULL` etc.; 0 `DFS_CPU_*` fractional gears) |
| **Imaging pipeline DFS (`P:`)** | **8 fractional gears** (`DFS_AVB_1_8` .. `DFS_AVB_1_1`, 12.5%–100%) | Same **8 fractional gears** | 0 `DFS_AVB_*` fractional gears |
| **DDR / Bus DFS (`D:`)** | **8 gears (`D:1/8`..`1/1`)** + `DFS_STATE_DDR_SLEEP` + 4-ch `MBSBAM_PSTATE` (`DDR0..3` `dfi_freq_fsp`/`ratio`) | Same `MBSBAM_PSTATE` + `DFS_STATE_DDR_SLEEP` | Absent (`MBSBAM_PSTATE` absent) |
| **Dynamic SCU fabric scaling** | `GCRG8` (`PLL5` `1,188 MHz`) switches `/3` (**396 MHz**) ↔ `/4` (**297 MHz**); `LCRG4` (`0xFC5D400C`) & `LCRG2` (`0xFC5D200C`, 6 ch) step down to `/32` (**49.5 MHz**) | Same `CXD90201` SCU | Legacy fixed-divider fabric |
| **Vivante NPU clock scaling** | `npu_clk [ratio]` (`0x0b088f88`), clamped `0..100%` (`0x64`), paired with `DaS_NpuClockUp`/`Down` | Same `npu_clk` control | External Adam AI chip |
| **DRAM bandwidth arbitration** | **`AdamSequencer` DFS-coupled limiter + R6-only `AVB::SetBwLimit`, `SetBWLimitCamHead`, `SetBWLimitDevelop`, `bwlimit_head`** (+ shared `bwlimit_{dev,jpg,raw,vcd}`) | `AdamSequencer` DFS-coupled limiter + `bwlimit_{dev,jpg,raw,vcd}` (no `AVB::SetBwLimit` / `SetBWLimitCamHead` / `bwlimit_head`) | Absent (0 `AdamSequencer` bwlimit or `bwlimit_{dev,jpg,raw,vcd}` controls) |

**Inference.** The R6-exclusive `AVB::SetBwLimit`, `SetBWLimitCamHead`, `SetBWLimitDevelop`, and `bwlimit_head` hooks allow `BestEffortRateController.cpp` and `AdamSequencer` to throttle read/write DRAM bandwidth (`bwlmt_trgt(r/w) R:0x%08X, W:0x%08X`) dynamically during DFS gear transitions, preventing 66.45 MP `IMX01D` sensor capture (`CAM0/1`) from starving or being starved by on-die Vivante NPU inference.

## Accelerator, codec, memory, and storage throughput comparison

**Direct observation.** Consolidating Vivante `VPMN` NBG headers, `codec/vcd_firmware_*.bin`, `cxd90xxx.dtsi`/`cxd90057.dtsi`, `kemco.txt`, `tomco.txt`, `MIS.bin`, `WBI2` live `dmesg`, and `appFw.so`:

| Subsystem & Metric | A7R VI (`ILCE-7RM6` 1.02) | A7 V (`ILCE-7M5` 2.00) | A7R V (`ILCE-7RM5` 4.00) | α6700 (`ILCE-6700` 2.00) |
| --- | --- | --- | --- | --- |
| **NPU Hardware & NBG Version** | On-die `PG_NPU`, `0x10000020`, NBG `0x10016` | On-die `PG_NPU`, `0x10000020`, NBG `0x10016` | External Adam chip (`adam_app.bin`), `0x000000d4`, NBG `0x1000d`/`0x1000f` | External Adam chip, `0x000000d4`, NBG `0x1000d`/`0x1000f` |
| **NPU Models / Layers / Ops** | **19 models / 2,077 layers / 2,642 ops** (`40.29 MB`) | **18 models / 1,670 layers / 2,284 ops** (`38.51 MB`) | 15 models / 1,428 layers / 2,510 ops (`31.41 MB`) | 15 models / 1,428 layers / 2,510 ops (`31.33 MB`) |
| **NPU SRAM & Pool Footprint** | `max_vip_sram = 2,027,520 B`, **`axi_sram = 0 B`**, **`sum_pool = 807,936 B`** (−44.4% vs XR) | `max_vip_sram = 2,055,680 B`, **`axi_sram = 0 B`**, **`sum_pool = 807,936 B`** | `vip_sram = 2,097,152 B` (2 MiB) + **`axi_sram = 1,048,576 B` (1 MiB)**, `sum_pool = 1,452,288 B` | Same as A7R V (`2 MiB` + `1 MiB` AXI, `1,452,288 B` pool) |
| **NPU Mixed Precision (`VPMN`)** | **FP16** (`new_conv_stride2_v4_f16_class3_w25_acity_NHWC`, 527 layers, R6-only Slot 21) + **INT8** (`out_q_d35_250313_i8_convert_NHWC`, 234 layers) | **INT8** (`out_q_d35_250313_i8_convert_NHWC`, 234 layers); no FP16 Slot 21 | Quantized UINT8/INT8 only | Quantized UINT8/INT8 only |
| **Video Codec (`PG_VCD`)** | **Imola3** (`vcd_firmware_imola3.bin`, **`27,262,976 B`** = 26.0 MiB, `SW_VER_53_22_01_0`), **`VCD_CORE_0/1/2`** | Identical **Imola3** (`26.0 MiB`, `SW_VER_53_22_01_0`), **`VCD_CORE_0/1/2`** | **Imola2** (`vcd_firmware_imola2.bin`, `10,934,476 B` = 10.4 MiB, `SW_VER_46_21_02_0`) + `vcd_firmware.bin` (`5.2 MiB`) | Identical **Imola2** + `vcd_firmware.bin` |
| **On-Die eSRAM (DTB)** | **`32.06 MiB`** (`sram2` 16 MiB @ `0x3fe000000` + `sram3` 16 MiB @ `0x7fe000000` + `sram1` 64 KiB @ `0xfd000000`) | Same **`32.06 MiB`** | `16.00 MiB` (`esram@0xfe000000`) | `16.00 MiB` |
| **Total DRAM (`WBI2` / `kemco.txt`)** | **6.5 GiB** (`6,815,744 KiB`: 6 GiB DDR0 + 512 MiB DDR1); **`4,892 MiB`** primary uncached capture buffers (`2,844 + 2,048 MiB`); `262.7 MiB` Linux free + `40 MiB` CMA | **4.5 GiB** (`4,718,592 KiB`: 4 GiB DDR0 + 512 MiB DDR1); **`3,082 MiB`** primary uncached buffer; `229.7 MiB` Linux free + `40 MiB` CMA | **4.0 GiB** (`4,194,304 KiB`, `mem=4G`); `3,306 MiB` uncached buffer; `272.4 MiB` Linux free | `mem=4G` address space (`212.4 MiB` Linux free, `3,883.6 MiB` reserved; `DmmCfg.bin` `ilc8g8g26m` 2 GiB physical) |
| **CP `tomco.txt` `memcfg` Map** | **`493.02 MiB` cached** (+195 MiB vs A7 V) / `2,488.94 MiB` uncached (`2,981.95 MiB`, 15 regions) | `298.02 MiB` cached / `2,683.94 MiB` uncached (`2,981.95 MiB`, 16 regions) | `192.00 MiB` cached / `2,636.00 MiB` uncached (`2,828.00 MiB`, 5 regions) | `192.00 MiB` cached / `1,724.00 MiB` uncached (`1,916.00 MiB`, 5 regions) |
| **DRAM PHY Training (`MIS.bin`)** | **Unverified** (`MIS.bin` omitted from XR2 updater) | **Unverified** (`MIS.bin` omitted) | **LPDDR4/4X `800 / 1600 / 3200 Mbps`**, Nanya DRAM (`MIS.bin` `119,296 B`) | Identical `MIS.bin` (`800 / 1600 / 3200 Mbps`, Nanya) |
| **Internal eMMC (`WBI2` live probe)** | **SkyHigh `S40008`** (`3,728 MiB`, rev `0x10`), **`HS400` mode** (up to 400 MB/s) | **SkyHigh `S40008`** (`3,728 MiB`, rev `0x10`), **`HS400` mode** | **Samsung `4FTE4R`** (`1,864 MiB`, rev `0x01`), **`HS200` mode** (up to 200 MB/s) | **Samsung `4FTE4R`** (`1,864 MiB`, rev `0x01`), **`HS200` mode** |
| **Thermal Shutdown Domains (`appFw.so`)** | **9 domains** (`IM`, `EVF`, `ANTI_SHAKE`, `BATT`, `BOX`, `CHARGE_MOTOR`, `MEDIA`, general `THERMAL`, `THERMAL_TIME_OUT`) | Same **9 domains** | Same **9 domains** | 8 domains |

Additional shared and differential notes (**Direct observation**):
- **Shared Imola bitrate ladder (`av-cam.bin`)**: All four cameras share the compiled `QT1M`..`QT600M` (`520M`, `600M`) and `2CORE_ESRAM_QUALITY`/`2CORE_ESRAM_SPEED` codec abstraction tokens in `av-cam.bin`, while XR2 moves the underlying hardware codec binary to **3-core Imola3 (`26.0 MiB`)** and pairs it with **2× on-die eSRAM (`32 MiB`)** and dedicated **`PG_LLVC`** hardware for X-OCN / ARW 6.0.
- **USB SuperSpeed ceiling (`WBI2` live probe)**: On BIONZ XR, live `dwc3` probe logs distinguish A7R V (`maximum_speed = 6`, USB 3.2 Gen 2 / 10 Gbps) from α6700 (`maximum_speed = 5`, 5 Gbps). On XR2, `linux.dtb` adds dual OTG (`snps,dwc3` + `snps,dwc2`) paired with the Infineon EZ-PD PMG1 PD controller (`usb_pmg1.ko`).

## Explicitly unverified metrics

To prevent speculation from entering hardware baselines, the following quantities remain **Unverified** from static firmware alone:

1. **Exact peak CPU frequencies (MHz)** of the quad `MP_CA53` and 6-core `CP_CA55` clusters: neither cluster exposes its CPU PLL rate in Linux `struct clk_core` or `boot_cpu_data`.
2. **Exact L1I, L1D, L2, and DSU L3 cache sizes (KiB)**: `struct cacheinfo` is absent across all four `WBI2` RAM snapshots; only the 64-byte cache line geometry and VIPT L1I policy (`CTR_EL0 = 0x84448004`) are directly verified.
3. **Exact `CXD90201` LPDDR generation and MT/s ceiling**: because `MIS.bin` is not bundled in XR2 updater packages, whether `CXD90201` runs LPDDR4X above 3200 Mbps or LPDDR5 cannot be stated from firmware alone.
4. **Live NPU (`PG_NPU`) and VDSP (`PG_VDSP`) TOPS throughput and sustained thermal throttling curves**: measuring actual frame inference latency, CFexpress Gen4 `LnkSta`, and sustained 8K/4K thermal runtimes requires physical hardware testing.
