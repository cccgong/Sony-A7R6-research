# CXD90201 (BIONZ XR2) silicon internals, coprocessor topology, and board-level chips

Date: 2026-12-31  
Scope: Read-only static inspection of Sony's published Linux 5.15.179 (`ILCE-7RM6` 1.02) and Linux 4.9.337 (`ILCE-7RM5` 4.00) kernel sources (`cxd90201_set_6G.dts`, `cxd90xxx.dtsi`, `scu-clock.h`, `scu-reset.h`, `clk-lin.c`, `platform.h`, `pcie-lin.c`), alongside local extracted firmware (`cpapp-b.bin`, `av-cam.bin`, `appFw.so`, `DmmCfg.bin`, `nflasha3`/`nflasha8`/`nflasha15`).  
Structured dataset: [2026-12-31-cxd90201-chip-architecture.json](../../data/2026-12-31-cxd90201-chip-architecture.json)

## Summary

1. **Direct observation — Sony/Socionext `CXD90201` ("Argo") silicon codenames and 16 GiB DDR architecture.** Sony's Linux SCU drivers credit `Sony Corporation, SOCIONEXT INC.` (2022). Internal `DmmCfg.bin` headers identify the hardware platforms and DRAM/sensor pairings: A7R VI 1.02 = **`ilc48g67m-argocp`** (48 Gbit = 6 GiB DRAM, 67 MP, Argo CP), A7 V 2.00 = **`ilc32g32m-argocp`** (32 Gbit = 4 GiB, 32/33 MP), A7R V 4.00 = **`ilc32g32g61m-ipsxcp`**, and α6700 2.00 = **`ilc8g8g26m-ipsxcp`**. `platform.h` exposes dual-channel DRAM (`DDR0` @ `0x200000000` and `DDR1` @ `0x600000000`, each up to `8 GiB - 32 MiB`) with kernel DTS profiles for `3G`, `4G`, `6G` (added 2025 for R6), and `8G`.
2. **Direct observation — 13-lane, 5-controller PCIe fabric mapped channel by channel.** `cxd90201_set_6G.dts` and `scu-reset.h` identify all five DesignWare dual-mode RC/EP controllers: `CH0` = **`PCIE1L`** (1 lane, `pcie.speed0=1`, Wi-Fi 6E QCA2066), `CH1` = **`PCIE2LM0`** (2 lanes, CFexpress Slot 1), `CH2` = **`PCIE2LM1`** (2 lanes, CFexpress Slot 2), `CH3` = **`PCIE4LC`** (4 lanes, 16 DMA channels, G7 AIC port), and `CH4` = **`PCIE4LF`** (4 lanes, 8 DMA channels). `pcie-lin.c` includes Gen4 link training (`LIN_PCIE_GEN4_TRAININGS=3`) and loads a 16 KiB Synopsys PHY SRAM image (`pcie_phy_fw.bin`).
3. **Direct observation — AXI interconnect (`G0`–`G7`), 5 power islands, and 266 SCU clocks / 158 resets.** Relative to BIONZ XR (`CXD90057`, 253 AIC ports across 15 groups), BIONZ XR2 (`CXD90201`) consolidates into **247 AIC ports across 8 groups (`G0`–`G7`)**, adds a second `CLV1` live-view pipe and fourth `CAMTDL3` front-end pipe, places **5 major engines behind dedicated hardware power-gating domains (`PG_VBB`, `PG_NPU`, `PG_VDSP`, `PG_LLVC`, `PG_VCD`)**, and pairs **ARM TZC-400** (4 AXI TrustZone ports), `TRNG`, `OTP`, 3 crypto domains (`CRYPT_E0`, `CRYPT_E1`, `CRYPT_XTS`), hardware `FEC`, hardware LZ77 `LDEC`, 4× `COPY0..3` memory engines, 5× DMACs (`M_DMAC1..4` + Secure `M_DMACS`), and dedicated SMMUs for `UHS2_0`, `UHS2_1`, `UHS1`, and `USB20`.
4. **Direct observation — complete coprocessor and auxiliary firmware map.** Every non-Linux firmware binary in `nflasha3` and `nflasha8` maps to a specific on-die or board-level engine: `image.vbf` (4.60 MB) = **VDSP (`HLG_VDSP`)** vision DSP; `subcpu2.bin` (510 KB, ARM32) = **ZPD (Dual-PD / Metal-PD PDAF) & IBIS Sub-CPU** loaded into SRAM S1; `bonobo.bin` (172 KB) = **`CAM_BONOBO`** AF/lens front-end micro-engine; `dsp1_txt.bin` (176 KB) = **`AUDIO_DSP1`**; `dsp2_{dtc,itc,txt}.bin` (596 KB + 64 KB DTCM + 8 KB ITCM) = **Cadence Tensilica `AUDIO_DSP2`** (supporting up to 192 kHz/24-bit 2ch and 96 kHz/32-bit float 4ch over I2S and HDMI/DP); `wole_app.dec` (38 KB, AArch64) = **Wake-on-BLE** loader for Qualcomm `hpbtfw21.tlv`; `pwm_fpga.bit` (20 KB, R6-exclusive) = **Lattice MachXO3L `LCMXO3L-1300E-5WLCSP36`** FPGA (`hermes_impl1.ncd`); and **`ud_darwin_init.elf`** (`UD_COM_PIC`) = external **Darwin / Frontcon** system-management MCU connected over `cxd,sio` and coordinated with the **Infineon EZ-PD PMG1** USB-C PD controller (`usb_pmg1.ko`).

## High-level `CXD90201` (A7R VI) chip architecture

```mermaid
flowchart LR
    subgraph SENS["Sensor and Optical Front-End"]
        IMX["IMX01D 66.45 MP\nArgoSlvsecMphy"]
        LENS["E-Mount Lens Bus\n8 DividedInfo + ZPD"]
    end

    subgraph SOC["Sony / Socionext CXD90201 (BIONZ XR2 / Argo)"]
        MP["MP: Quad Cortex-A53\nLinux 5.15.179 PREEMPT_RT\nTF-A BL31 + OP-TEE (8 PTAs)"]
        CP["CP: 6-Core Cortex-A55\nThumb-2 RTOS (cpapp-b.bin)\nCores 4-5 isolated"]
        AV["Imaging RTOS\nav-cam.bin (AArch64)"]
        ISP["PG_VBB: CAM0/1 + CLV0/1\nDST0..3 + VBB0..3 (4-pipe)"]
        ACC["PG_NPU (Vivante VIP)\nPG_VDSP (image.vbf)\nPG_LLVC (X-OCN / ARW 6.0)\nPG_VCD (3-core Video)"]
        SUB["Sub-Engines:\nSubCPU2 (ARM32 ZPD/IBIS)\nCAM_BONOBO · AUDIO_DSP1\nAUDIO_DSP2 (Tensilica)"]
        SEC["Security and DMA:\nARM TZC-400 · CRYPT_E0/E1/XTS\nTRNG · OTP · FEC · LDEC\nM_DMAC1..4 + M_DMACS · COPY0..3"]
        IO["I/O Fabric (13 PCIe lanes):\nPCIE1L · PCIE2LM0/1 · PCIE4LC/F\nUSB3.2 DWC3 · USB2.0 DWC2+SMMU\neMMC+XTS · UHS2_0/1+SMMU · SIO"]
    end

    subgraph BOARD["External Board-Level Chips (A7R VI 1.02)"]
        DRAM["6 GiB DDR0 + 512 MiB DDR1\n(48 Gbit ilc48g67m)"]
        EMMC["3.56 GiB eMMC\n(24 partitions, LZ77 WBI2)"]
        CFX["2x CFexpress Type A\n(PCIE2LM0/1 + Redriver)"]
        WIFI["Qualcomm QCA2066 / 2CX\nWi-Fi 6E + BT (PCIE1L)"]
        FPGA["Lattice MachXO3L FPGA\nLCMXO3L-1300E (R6-only)"]
        PWR["Infineon EZ-PD PMG1\n+ FUSB OTG + Darwin PIC"]
    end

    IMX --> ISP
    LENS --> CP
    ISP --> ACC
    CP --> SUB
    MP --- SEC
    SOC --- DRAM
    IO --- EMMC
    IO --- CFX
    IO --- WIFI
    IO --- PWR
    SOC -. "nflasha3/pwm_fpga.bit" .-> FPGA
```

## Internal hardware codenames and physical memory map

**Direct observation.** Every inspected firmware's `nflasha8/DmmCfg.bin` embeds an ASCII hardware build label encoding DRAM density, sensor megapixel class, and processor generation (`argocp` for BIONZ XR2 vs `ipsxcp` for BIONZ XR):

| Camera (firmware) | `DmmCfg.bin` size / SHA-256 (prefix) | Embedded build string | Decoded hardware tag |
| --- | --- | --- | --- |
| A7R VI (`ILCE-7RM6` 1.02) | `49,628` B / `e02c0e4340cfd307...` | `for ilc48g67m-argocp     2025/12/05 13:38:50` | `48g` (48 Gbit = 6 GiB DRAM), `67m` (67 MP), `argocp` |
| A7 V (`ILCE-7M5` 2.00) | `43,272` B / `25495a9fe63a9a5f...` | `for ilc32g32m-argocp     2025/11/05 16:33:28` | `32g` (32 Gbit = 4 GiB DRAM), `32m` (32/33 MP), `argocp` |
| A7R V (`ILCE-7RM5` 4.00) | `43,608` B / `25fddda0e5951f84...` | `for ilc32g32g61m-ipsxcp  2024/01/20 10:38:10` | `32g32g` (dual 32 Gbit), `61m` (61 MP), `ipsxcp` |
| α6700 (`ILCE-6700` 2.00) | `43,972` B / `c1d7f0aa9032d4db...` | `for ilc8g8g26m-ipsxcp    2025/01/16 15:20:57` | `8g8g` (dual 8 Gbit = 2 GiB), `26m` (26 MP), `ipsxcp` |

From `drivers/soc/cxd/export/mach/platform.h` and `arch/arm64/boot/dts/cxd/memmap-*.dtsi` in the R6 1.02 Linux `5.15.179` kernel tree (upgraded from Linux `4.9.337` on A7R V 4.00):
- **Dual DDR channels**: `DDR0` at `0x2_0000_0000` (max `0x1FE000000`, 8 GiB − 32 MiB) and `DDR1` at `0x6_0000_0000` (max `0x1FE000000`). Published DTS presets cover `3G`, `4G`, `6G` (`cxd90201_set_6G.dts`, Copyright 2025), and `8G` (`cxd90201_set_8G.dts`).
- **MMIO & Interrupts**: `0xF000_0000..0xFD01_0000` (`208 MiB`); ARM GICv3 (`GICD` `0xF440_0000`, `GICR` `0xF448_0000`); global ARMv8 timer at **16 MHz** (8× faster than A7R V's 2 MHz timer); DesignWare UARTs at **96 MHz**.
- **Dual GPIO banks**: `GPIO_M` at `0xF1A4_0000` (channels `0..63`) and `GPIO_C` at `0xFC58_E000` (channels `64+`). This decodes `kemco.txt` card-detect/reset bindings directly: `pcie.perstR1=11,0` / `perstR2=11,1` sit on `GPIO_M` channel 11, while `pcie.prsnt1=67,6` / `prsnt2=67,5` sit on `GPIO_C` channel 3 (`67 - 64`).

## AXI interconnect (`PBL_AIC_PORT`), power domains, and SCU blocks

**Direct observation.** Comparing `PBL_AIC_PORT_G*` tables in `cpapp-b.bin` between BIONZ XR2 (R6 1.02) and BIONZ XR (R5 4.00) exposes the exact internal dataflow reorganization:

| AXI Group (`CXD90201`) | Hardware blocks on bus | Key architectural shift vs `CXD90057` (R5 4.00) |
| --- | --- | --- |
| `G0` (10 blocks) | `CAM0_L0..2`, `CAM1_L0..2`, `CAMTDL0..3` | Adds 4th `CAMTDL3` front-end transfer pipe; twin `CAM0`/`CAM1` pipes match left/right sensor stripe readout. |
| `G1` (11 blocks) | `CAM0_L0..2`, `CAM1_L0..2`, `CAMTDL0/1/3`, `FOPD`, `PRC` | Pulls `FOPD` (phase-detect/optical) and `PRC` directly onto front-end group `G1` (formerly `G9` on XR). |
| `G2` (6 blocks) | `CLV0_L0..2`, `CLV1_L1..2`, `RDMAC` | Doubles Color/Live-View pipelines (`CLV0` + `CLV1`, vs single `CLV` on XR) and adds `RDMAC`. |
| `G3` (8 blocks) | `DST0..3`, `DSTLV0..1`, `VBBTDL`, `VBBTDLLV` | Unifies still/live-view distortion correction and `VBB` TDL transfers (XR split `G3` and `G4`). |
| `G4` (4 blocks) | `VBBTOP0`, `VBBTOP1`, `VBBTOP2`, `VBBTOP3` | Consolidates 4-pipe imaging backbone (`VBB0..3`, each wrapping 10 sub-blocks: `WRP_MBL`, `WRP_LSS`, `WRP_SPC`, `WRP_VFX4B`, `WRP_SRCV0..2`, `WRP_STP`, `VBB_BUSSEL`, `VBB_BIF`; XR spread `ISP0..3` across `G5..G8`). |
| `G5` (11 blocks) | `CF`, `DCVP`, `GPE0`, `IDT`, `JPG0`, `SA1_0..3`, `SRC0..1` | Streamlines JPEG/scaling/post-processing into a single group (XR had `JPG0..4` + `SA1_0..4` + `VFXMIX0..2` across `G10..G11`). |
| `G6` (1 block) | `VPH` | Video phase / display output. |
| `G7` (12 blocks) | `MP_MAIN_CPU_CP`, `CP_MAIN_CPU`, `CP_SUB_CPU`, `MP_DMAC_CP`, `CP_DMAC_CP`, `MP_MEDIA_CP`, `DSP`, `AUDIO_CP`, **`AUDIO_DSP2`**, **`LLVC_CP`**, **`PCIE4LC0_DATA_CP`**, `EMMC_CP` | New unified system hub integrating hardware **LLVC/X-OCN**, **Tensilica Audio DSP2**, **4-lane PCIe**, and dual CP main/sub CPU ports. |

Five explicit power-gating domains (`PG_*`) are managed by `cpapp-b.bin`'s PMU (`[POWER_GATING_PD]`):
- **`PG_VBB`**: 4-pipe imaging backbone (`VBB0..VBB3`)
- **`PG_NPU`**: Integrated Vivante VIP NPU (`HLG_NPU`, `hw_target=0x10000020`)
- **`PG_VDSP`**: Vision/Vector DSP (`HLG_VDSP`)
- **`PG_LLVC`**: Hardware SMPTE RDD 34 LLVC / X-OCN / ARW 6.0 codec (`HLG_LLVC`)
- **`PG_VCD`**: 3-core Video Codec Engine (`VCD_CORE_0`, `VCD_CORE_1`, `VCD_CORE_2`, `VCD_0 HLG_VCD`)

Sony/Socionext's SCU headers (`scu-clock.h`: **266 clocks**; `scu-reset.h`: **158 resets**; `clk-lin.c`: **8 PLLs** — `pll0`, `pll2_0`, `pll2_1`, `pll3`, `pll4`, `pll5`, `pll6`, `pllsd`) additionally confirm:
- **Security & TrustZone**: `ARM TZC-400` (4 AXI ports `ACLK0..3`), `TZCMP0` / `TZCMP3`, `TRNG`, `OTP`, 3 crypto blocks (`CRYPT_E0`, `CRYPT_E1`, `CRYPT_XTS` for inline eMMC), Secure SPI (`S_SPI`), Secure SRAM (`S_SRAM`), and Secure DMAC (`M_DMACS`).
- **DMA, Copy, & Storage SMMUs**: 4× DesignWare AXI DMACs (`M_DMAC1..4`, with 12 peripheral handshake channels on `M_DMAC4`), 4× hardware memory copy engines (`COPY0..3`), 5 on-chip SRAM domains (`CM_SRAM`, `S_SRAM`, `SRAM_A0`, `SRAM_A1`, `TBL_SRAM`), hardware LZ77 decompressor (`LDEC`), hardware Forward Error Correction (`FEC` / `fechw_drv.ko`), 16 hardware timers (`M_TIMER00..15`), 6 CM TPUs (`CM_TPU0..5`), `CM_ADC`, dedicated IOMMU/SMMUs for **`UHS2_0`**, **`UHS2_1`**, **`UHS1`**, and **`USB20`**, plus a retained legacy Memory Stick reset (`E_SCU_RST_MS_HRESETN`).

## 13-lane, 5-controller PCIe subsystem

**Direct observation.** `cxd90201_set_6G.dts` and `cxd90xxx.dtsi` identify the exact DesignWare controller IP behind each PCIe channel (`0..4`):

| Channel | MMIO base | Controller IP | Lanes | DMA channels | R6 1.02 `kemco.txt` / hardware role |
| ---: | --- | --- | ---: | ---: | --- |
| `CH0` | `0xF0000000` | **`PCIE1L`** | 1 | — | `pcie.speed0=1` -> Qualcomm QCA2066 / Murata 2CX Wi-Fi 6E (`wlan_cnss_core_pcie.ko`) |
| `CH1` | `0xF0400000` | **`PCIE2LM0`** | 2 | — | `pcie.prsnt1=67,6`, `pcie.perstR1=11,0` -> CFexpress Type A Slot 1 |
| `CH2` | `0xF0800000` | **`PCIE2LM1`** | 2 | — | `pcie.prsnt2=67,5`, `pcie.perstR2=11,1` -> CFexpress Type A Slot 2 |
| `CH3` | `0xFC800000` | **`PCIE4LC`** | 4 | 16 (`8W+8R`) | Dual-mode RC/EP (`cxd90201_set_pcie3-ep.dts`), G7 AIC port `PCIE4LC0_DATA` |
| `CH4` | `0xFC000000` | **`PCIE4LF`** | 4 | 8 (`4W+4R`) | Dual-mode RC/EP (`cxd90201_set_pcie4-ep.dts`) |

`pcie-lin.c` defines `LIN_PCIE_GEN4_TRAININGS = 3`, `LIN_PCIE_GEN4_LINK_TIMEOUT = 100000`, and a 64 KiB Synopsys PHY SRAM loader (`LIN_PCIE_PHY_SRAM = 0x30000`) supplied with `nflasha8/pcie_phy_fw.bin` (`16,384` B, byte-identical across R5, A7 V, and R6). `libInfraMediaCommon.so` also invokes `mcmnd_drv_rm_resume_pciesetupredriver` (`RM_PCIEWAIT1MS_SETUPREDRIVER`), indicating an external PCIe redriver on the CFexpress signal path.

## Coprocessors, DSPs, and discrete board-level chips

**Direct observation.** Cross-referencing `nflasha3`, `nflasha8`, `nflasha15`, and `cpapp-b.bin` identifies every auxiliary processor and external controller visible in firmware:

| Component / Binary | Size (R6 1.02) | Architecture / Vendor | Verified role |
| --- | ---: | --- | --- |
| `nflasha3/image.vbf` (`/system/image.vbf`) | `4,604,928` B | On-die **`HLG_VDSP`** (`PG_VDSP`) | Loaded by `cpapp-b.bin` `VdspDriver`; runs vision/imaging preprocessing including `cc_vdsp_cnn_lse_pre()` for deep-learning AWB. |
| `nflasha3/subcpu2.bin` (`/setting/subcpu.bin`) | `510,108` B | **ARM32** (`0xEA000043` vector table) | DMA-loaded into SRAM S1 by `SubCPU2_Init` (`src/subcpu2_boot.cpp`); executes `Camera::ZPD` (`SyncSequencerDualPd` & `SyncSequencerMetal` PDAF) and `is_SubCPUIO.cpp` control I/O. |
| `nflasha3/bonobo.bin` | `172,144` B | **`CAM_BONOBO`** micro-engine | Interrupt-driven front-end micro-engine (`CAM_BONOBO_2_DL`, `CAM_BONOBO_3_DL`, `int_BONOBO_INT_REQ_Handler`) grouped with `CAM_AF` and `CAM_LENS_LC`. |
| `nflasha8/dsp1_txt.bin` | `176,412` B | **`AUDIO_DSP1`** (`lcrg7_0`) | Dedicated audio DSP 1 (`E_SCU_CLK_AUDIO_DSP1_CLK`/`BCLK`, `GetBackupDSP1BootAddress`). |
| `nflasha3/dsp2_{txt,dtc,itc}.bin` | `596,456` B + 64 KB / 8 KB | **Cadence Tensilica** (`AUDIO_DSP2`, `gcrg9_1`) | Runs `Hostless Framework 3.2.0.1`, controlled by `adsp.ko` (`345,432` B) and `av-cam.bin` (`SendAudioDSP2Dec*`); `cpapp-b.bin` supports I2S & HDMI/DP audio up to `192 kHz / 24-bit 2ch` and `96 kHz / 32-bit float 4ch` (`PRO_RB_96K_32BIT_4CH_FLOAT`). |
| `nflasha3/wole_app.dec` | `38,344` B | **AArch64** Wake-on-BLE | Low-power image referencing `hpbtfw21.tlv`, `hpnv21g.b8c`, and `bt_conf.cnf` for powered-off BLE wake-up. |
| `nflasha3/pwm_fpga.bit` | `20,331` B | **Lattice MachXO3L `LCMXO3L-1300E-5WLCSP36`** | **R6-exclusive** (absent on A7 V 2.00 and A7R V 4.00); design `hermes_impl1.ncd`, Lattice Diamond `3.14.0.75.2`, built `2025-09-08`, 359,640 bits, CRC `0x976D`. Runtime board function remains **Unverified**. |
| `usb_pmg1.ko` + `libInfraAltModeUsb.so` | `122,048` B + `22,968` B | **Infineon EZ-PD PMG1** | USB-C Power Delivery & Alternate Mode controller (`set_alt_mode`, `set_port_role`, `ConnectBusPowerICWithDarwin` / `Mira`); paired with `linux,extcon-fusb_otg` and R6-only `libInfraAltModeUsb.so`. |
| `ud_darwin_init.elf` + Frontcon | `10,136` B | External **Darwin / `UD_COM_PIC`** MCU | Communicates over `cxd,sio` (`SIO_BAUD`) + GPIO CS (`darwin_change_state`); pairs with `cpapp-b.bin` Frontcon `HWEndData` power-management packets (`BK4 0x0028xxxx`). |
| `QCA2066` / Murata Type 2CX | `amss.bin` (`5.18 MB`) | **Qualcomm QCA2066 / WCN6856** | PCIe `CH0` (`PCIE1L`) Wi-Fi 6E + Bluetooth (`QCA2066.LEA.1.0.C2`, `WLAN.HSP.1.1-04338`, `BTFW.HSP.2.1.0-00647`, 8 `BDF/bdwlan*_2cx_*.e8c`). |
| USB Ethernet adapters (host) | 7 `.ko` drivers | **ASIX** (`AX88172A/178/179/179A/279/772/796B`) & **Realtek** (`RTL8152`/`RTL8153`) | Native wired USB-C Ethernet support in `/usr/kmod`. |

Additional board-level telemetry verified in `cpapp-b.bin` and `appFw.so`:
- **Dual-pipe `IMX01D` stripe readout**: High-resolution sensor modes in `cpapp-b.bin` (`0xc1cbac`, stride `0x328`) are stored as Left/Right pairs feeding `CAM0` and `CAM1` concurrently — for example, `8192×4608` mode pair `[0]/[1]` splits into `x = 0, w = 4200` (left) and `x = 4176, w = 4136` (right), a **24-pixel horizontal overlap**.
- **Shared Sony imager roster (`appFw.so`)**: Ten sensors are registered under `TYPE_IMAGER_MODEL_*`: `IMX01D` (A7R VI), `IMX910` (A7 V), `IMX451` (A7R V), `IMX684` (α6700), plus `IMX223`, `IMX473`, `IMX510`, `IMX610`, `IMX710`, and `IMX810`.
- **IBIS & OLED EVF control loops (`cpapp-b.bin`)**: Dual-axis Hall + Gyro sensor-fusion PID servo loop (`KDGyro_AD`, `KTGyro_AD`, `Hall_AD`, `HallPIDOut`, `GyroPIDOUT`, `FusionOUT`, `PWMOUT_0/1`) and OLED EVF driver supporting `24 / 25 / 30 / 50 / 60 / 100 / 120 Hz` with `EVF_OLED_CALDAC` and thermistor calibration (`OLED_EVF_THERMISTOR_ADJ_*`).

## Limitations and next checks

- Board-level discrete ICs that do not expose vendor part numbers in Linux kernel modules or unstripped symbols (such as exact PMIC, HDMI transmitter, PCIe redriver, audio DAC/ADC, gyro/accelerometer, and VCM driver part numbers) cannot be identified from firmware strings alone and require physical PCB inspection or teardowns (**Unverified**).
- The exact physical function of the R6-exclusive Lattice MachXO3L FPGA (`pwm_fpga.bit`, `hermes_impl1.ncd`) and whether `CH3`/`CH4` (`PCIE4LC`/`PCIE4LF`) are wired on the A7R VI PCB remain **Unverified**.
