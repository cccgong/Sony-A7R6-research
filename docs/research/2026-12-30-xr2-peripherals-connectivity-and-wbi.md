# BIONZ XR2 peripheral drivers, connectivity, R6-only libraries, and WBI2 layout

Date: 2026-12-30  
Scope: Read-only static comparison of Linux kernel modules (`/usr/kmod`), shared libraries (`/usr/lib`), utilities (`/usr/bin`), Wi-Fi 6E firmware/configuration, Device Tree (`linux.dtb`), kernel boot parameters (`kemco.txt`), and warm-boot images (`nflasha5` `WBI2`) across Sony A7R VI (`ILCE-7RM6`, 1.02), A7 V (`ILCE-7M5`, 2.00), and A7R V (`ILCE-7RM5`, 4.00).  
Structured dataset: [2026-12-30-xr2-subsystems-and-cross-verification.json](../../data/2026-12-30-xr2-subsystems-and-cross-verification.json)

## Summary

1. **Direct observation — identical kernel modules across R6 and A7 V, major generational jump over R5.** Both BIONZ XR2 bodies ship identical sets of 127 kernel modules (`/usr/kmod`), 65 utilities (`/usr/bin`), and 26 scenario plugins (`/usr/scenario`). Relative to BIONZ XR (A7R V 4.00), XR2 adds 25 modules — notably an Infineon EZ-PD PMG1 USB-C PD controller (`usb_pmg1.ko`), ASIX and Realtek USB-C Ethernet NIC drivers (`ax88796b.ko`, `ax_usb_nic.ko`, `r8152v.ko`, `r8153_ecm.ko`), USB Audio Class gadget (`u_audio.ko`) and audio DSP (`adsp.ko`), PCIe Qualcomm Wi-Fi 6E (`wlan_cnss_core_pcie.ko`, `cfg80211.ko`), and OP-TEE/DMA crypto drivers (`crypto_drv.ko`, `crypto_ram.ko`) replacing R5's Elliptic SPACC hardware crypto stack (`elpspacc*.ko`, `elpmem.ko`, `elppdu.ko`).
2. **Direct observation — only four files in `/usr/lib` are exclusive to R6 1.02 vs A7 V 2.00.** R6 ships `libInfraAltModeUsb.so` (USB-C Alternate Mode manager for Timecode In / Release across dual USB-C ports), `libInfraBattAuth.so` (ECC-based battery authentication module), and newer minor versions `libsrt.so.1.5` and `libwebsockets.so.19` (vs `1.4` and `18` on A7 V, which also ships `libul_xml.so`).
3. **Direct observation — Qualcomm QCA2066/WCN6856 (Murata Type 2CX) Wi-Fi 6E stack with 6 GHz enabled and 1×1 chainmask override.** Both R6 1.02 and A7 V 2.00 ship byte-identical `amss.bin` (`5,181,440` B, `WLAN.HSP.1.1-04338-QCAHSPSWPL_V2_SILICONZ_CE-1`), eight `BDF/bdwlan*_2cx_*.e8c` board data files, and a byte-identical `3,330`-byte `qcom_cfg.ini` enabling 6 GHz (`oem_6g_support_disable=0`), Wi-Fi 6 TWT, and WPA3-SAE while setting `gSetTxChainmask1x1=1` and `gSetRxChainmask1x1=1`.
4. **Direct observation — R6's extra 2 GiB of DRAM goes to a single uncached imaging buffer, and R6 disables GICv3 pseudo-NMI at boot.** Diffing `kemco.txt` between R6 1.02 and A7 V 2.00 shows two non-layout differences: R6 omits `irqchip.gicv3_pseudo_nmi=1` (matching our earlier 17-file kernel source diff) and adds `memrsv=0x80000000@0x300000000:uc` (2 GiB uncached capture RAM at `0x3_0000_0000`).
5. **Direct observation — XR2 compresses the `WBI2` warm-boot image ~3.4× using hardware LZ77.** While R5 stores an uncompressed `243.4 MB` `WBI2` payload (`flags=0x0`, raw FDT at `+0x200`, DRAM base `0x4_0000_0000`), XR2 enables `warm.lz77=1` (`flags=0x9`, DRAM base `0x2_0000_0000`), compressing `351.8 MB` of R6 DRAM to `102.0 MB` (3.45×) and `314.7 MB` of A7 V DRAM to `93.1 MB` (3.38×).

## Userland and kernel module architecture diff

**Direct observation**: All three bodies run AArch64 ELF 64-bit Linux userland (`appFw.so` is `ARM aarch64` on R5, A7 V, and R6), while XR2 migrates the system library layout to multiarch `usr/lib/aarch64-linux-gnu/`, glibc 2.31, OP-TEE client/TA libraries (`libteec`, `libckteec`, `libseteec`, `libteeacl`, `ta/`), and dual companion DSPs (`dsp1_{dtc,itc,txt}.bin` in `nflasha8` and `dsp2_{dtc,itc}.bin` plus ARM Trusted Firmware `bl31.{bin,dec,drf}` in `nflasha3`).

| Directory (`nflasha15`) | R6 `1.02` | A7 V `2.00` | R5 `4.00` | R6 vs A7 V difference | XR2 additions vs R5 (highlights) |
| --- | ---: | ---: | ---: | --- | --- |
| `/usr/kmod` | 127 | 127 | 121 | Identical | +25 (`usb_pmg1.ko`, `ax88796b.ko`, `ax_usb_nic.ko`, `r8152v.ko`, `r8153_ecm.ko`, `u_audio.ko`, `adsp.ko`, `wlan_cnss_core_pcie.ko`, `cfg80211.ko`, `crypto_drv.ko`, `crypto_ram.ko`, `sio.ko`, `fechw_drv.ko`, `pwrseq_emmc.ko`, `uipcpub-if.ko`); -19 (`elpspacc*.ko`, `elpmem.ko`, `elppdu.ko`, `wlanIrq.ko`, `usb_beets.ko`, `pci_ep_cp.ko`, `pcie-if.ko`, `pcieatu.ko`) |
| `/usr/lib` | 244 | 243 | 219 | +4 on R6, +3 on A7 V | +86 entries (`libInfraAltModeUsb.so`, `libInfraBattAuth.so`, `libInfraMFi*.so`, `libimobiledevice-1.0.so.6.0.0`, `libusbmuxd-2.0.so.6.0.0`, `libplist*-2.0.so`, `libbluetoothdefault_qca.so`, `libaudioa2dpdefault_qca.so`, `libbt-vendor_qca.so`, `libcryptsetup.so.12.5.0`, `libdevmapper.so.1.02.1`, `libupdatersec.so`, `libInfraUpdaterServer.so`, `libDiffManageLogger.so`, `libMpApp.so`, `libbam_uipc.so`, OP-TEE `lib*teec*`) |
| `/usr/bin` | 65 | 65 | 54 | Identical | +11 (`ud_darwin_init.elf`, `WlTestCommandExe.sh`, `exec_plugin.sh`, `us_error.sh`, `chattr`, `lsattr`, `du`, `mkfifo`, `mktemp`, `top`, `vmstat`) |
| `/usr/scenario` | 26 | 26 | 26 | Identical | Identical filename set |

Notable generational transitions visible in `/usr/kmod` and `/usr/lib`:
- **USB-C PD, Ethernet, and Apple MFi**: XR2 replaces R5's `usb_beets.ko` with `usb_pmg1.ko` (Infineon EZ-PD PMG1 USB-C Power Delivery controller; exports `PMG1Cmd`, `PMG1Ctrl`, `PMG1Event`, `PMG1_BCS_RESULT`, `PMG1_CONFIG_TABLE_VERSION`, `PMG1_FIRMWARE_MODE`, `vermagic=5.15.179-scel-rt84 SMP preempt_rt mod_unload aarch64`), adds native ASIX (`ax88796b.ko`, `ax_usb_nic.ko`) and Realtek (`r8152v.ko`, `r8153_ecm.ko`) USB Ethernet drivers for wired LAN/tethering, and updates the iOS/MFi USB stack (`libInfraMFi*.so`, `libimobiledevice-1.0.so.6.0.0`, `libusbmuxd-2.0.so.6.0.0`).
- **Crypto engine migration**: R5's Elliptic SPACC drivers (`elpspacc.ko`, `elpspaccusr.ko`, `elpmem.ko`, `elppdu.ko`, `libspaccdev.so`) are completely removed on XR2, replaced by `crypto_drv.ko`, `crypto_ram.ko`, `crypto_if.so`, `libcryptsetup.so.12.5.0`, `libdevmapper.so.1.02.1`, and OP-TEE client libraries.

## R6-only libraries and USB-C Alternate Mode

**Direct observation**: Out of 244 entries in R6 1.02 `/usr/lib`, only four are absent from A7 V 2.00 (while A7 V ships `libsrt.so.1.4`, `libwebsockets.so.18`, and `libul_xml.so`):

| R6-only file | Size (bytes) | SHA-256 | Role and loader linkage |
| --- | ---: | --- | --- |
| `libInfraAltModeUsb.so` | 22,968 | `0103227f69053c80771bbea41b8afbe1d3552bc0b33f55e23aaec0eeb0cd43de` | Exports `UsbInfraAltMode` (34 defined dynamic symbols: `UsbInfraAltMode_Init`/`Exit`, `SetAlternateMode(USBINFRAALTMODE_PORT, bool)`, `SetPortRole`, `SendAltModeDeviceEvt`, `AttachBusPower`, `SendStartHost`/`SendStopHost`). Referenced by R6 `libIMDB.so`; **absent** from A7 V `libIMDB.so`. |
| `libInfraBattAuth.so` | 18,720 | `92620b2c9c63ca23b784bc06112bf73ebb27b185937021e8b2c5d3d2158a3198` | Exports 27 defined dynamic symbols (`InfraBatteryAuth_init`/`exit`/`sus`/`res`, `InfraBatteryAuthCreateThread`, ECC public-key/certificate/challenge structures). Referenced by **both** R6 and A7 V `libIMDB.so`, though the `.so` file is only packaged in R6 1.02. |
| `libsrt.so.1.5` | — | — | Secure Reliable Transport streaming library (A7 V 2.00 ships `libsrt.so.1.4`). |
| `libwebsockets.so.19` | — | — | WebSockets library (A7 V 2.00 ships `libwebsockets.so.18`). |

Inspecting `appFw.so` clarifies the functional purpose of `libInfraAltModeUsb.so`: both R6 and A7 V `appFw.so` define 14 `USB_ALTERNATE_MODE_*` / `USB_TC_IN_ALT_MODE_*` states (`USB_ALTERNATE_MODE_ACTIVE_PORT_PORT0`/`PORT1`, `USB_ALTERNATE_MODE_KIND_NONE`/`RELEASE`/`TC`, `USB_TC_IN_ALT_MODE_SETTING_ON`/`OFF`, and `USB_ALTERNATE_MODE_DEVICE_STATE_ERR_UNSUPPORTED_USB_DEVICE_CONNECTED`). There are zero `DisplayPort` strings in `appFw.so` or `libInfraAltModeUsb.so`. **Inference**: `libInfraAltModeUsb.so` implements Sony's dual-port USB-C Alternate Mode switching for Timecode In (`KIND_TC`) and wired shutter release (`KIND_RELEASE`) accessories coordinated with `usb_pmg1.ko`, and R6 1.02 actively packages and wires the module in `libIMDB.so`.

## Qualcomm Wi-Fi 6E and Bluetooth stack

**Direct observation**: XR2 transitions from BIONZ XR's Murata Type 1VY Wi-Fi 5 module (`bdwlan30_1vy_rc_s{HH,HL,LH,LL}.bin` + `qwlan30.bin`, `620,093` B) to a PCIe Qualcomm Hastings Prime v2 (`QCA2066` / `WCN6856`) Murata Type 2CX Wi-Fi 6E + Bluetooth module (`wlan_cnss_core_pcie.ko`, `libbluetoothdefault_qca.so`, `libaudioa2dpdefault_qca.so`, `libbt-vendor_qca.so`):

- **Firmware blob identity**: R6 1.02 and A7 V 2.00 ship byte-identical `lib/firmware/amss.bin` (`5,181,440` bytes, SHA-256 `6da3aee4d5100693cef4fc1a77968b62d37111bdf959d114dc71df3c4b3a6534`), reporting version string `WLAN.HSP.1.1-04338-QCAHSPSWPL_V2_SILICONZ_CE-1`, accompanied by `m3.bin`, `regdb.bin`, `Data.msc`, and eight board-data files (`BDF/bdwlan_2cx_{HH,HS,SH,SS}.e8c` and `BDF/bdwlang_2cx_{HH,HS,SH,SS}.e8c`).
- **`qcom_cfg.ini` identity and settings**: R6 1.02 and A7 V 2.00 ship a byte-identical `3,330`-byte `lib/firmware/wlan/qcom_cfg.ini` (down from `10,148` bytes on R5 4.00):

| `qcom_cfg.ini` key | XR2 value (R6 & A7 V) | Meaning |
| --- | --- | --- |
| `oem_6g_support_disable` | `0` | 6 GHz band (Wi-Fi 6E) enabled in driver configuration |
| `active_max_channel_time_6g` / `passive_max_channel_time_6g` | `60` / `60` | 6 GHz active/passive scan dwell times (ms) |
| `he_mcs_12_13_support` | `0` | 802.11ax HE MCS 0–11 (up to 1024-QAM; 4096-QAM disabled) |
| `enable_twt` / `bcast_twt` | `1` / `1` | Wi-Fi 6 Target Wake Time (individual and broadcast) enabled |
| `sae_single_pmk_feature_enabled` | `1` | WPA3-SAE single-PMK roaming enabled |
| `gChannelBondingMode24GHz` / `gChannelBondingMode5GHz` | `0` / `1` | 20 MHz on 2.4 GHz; channel bonding enabled on 5 GHz |
| `gEnable2x2` | `1` | 2×2 datapath capability flag set in datapath block |
| `gSetTxChainmask1x1` / `gSetRxChainmask1x1` | `1` / `1` | Explicit 1×1 TX/RX chainmask override set earlier in the same INI |

**Unverified**: Whether runtime wireless operation on R6 1.02 operates in 1×1 or 2×2 MIMO (and which regional regulatory domains permit 6 GHz operation) depends on driver precedence between `gSet*Chainmask1x1` and `gEnable2x2` plus `regdb.bin` country-code selection at runtime.

## PCIe, dual USB OTG, and 6 GiB DRAM boot layout

**Direct observation**: Decompiling `0800_appli/setting/linux.dtb` (`24,489` bytes) and diffing `0800_appli/setting/kemco.txt` across R6 1.02 and A7 V 2.00 shows:

- **Five PCIe Root Complexes**: Both DTBs enable all five `cxd,pcie-rc` nodes (`pcie@f0000000` CH0, `pcie@f0400000` CH1, `pcie@f0800000` CH2, `pcie@fc800000` CH3, `pcie@fc000000` CH4), each with `skip-auto-probe`, paired with disabled `cxd,pcie-ep` nodes, and no `max-link-speed` property.
- **Dual USB OTG controllers**: One SuperSpeed Synopsys DWC3 controller (`usb3@f0d00000/dwc3@f0d80000`, `dr_mode="otg"`, `usb-role-switch`, `cxd,dwc3_extcon`, U1/U2 entry quirks disabled) and one USB 2.0 Synopsys DWC2 controller (`usb2@f0dc0000/dwc2@f0dc0000`, `dr_mode="otg"`, `usb-role-switch`, `cxd,dwc2_extcon`, plus `generic-ehci` and `generic-ohci`), alongside `linux,extcon-fusb_otg` and `cxd,crypt_emmc_init`.
- **Exact `kemco.txt` differences (R6 1.02 vs A7 V 2.00)**:
  1. **Pseudo-NMI**: A7 V sets `irqchip.gicv3_pseudo_nmi=1`; R6 omits it, explaining the 17 pseudo-NMI backtrace files observed in our [Linux 5.15.179 kernel diff](2026-12-30-bionz-xr2-security-and-kernel-diff.md).
  2. **PCIe AXI timeouts**: A7 V appends `pcie.axitmo0=100000 pcie.axitmo3=100000` (both bodies carry `pcie.axitmo1=100000 pcie.axitmo2=100000` and `pcie.speed0=1`).
  3. **6 GiB DRAM allocation**: While both bodies reserve `memrsv` regions below `0x3_0000_0000` (the 4 GiB boundary starting at `0x2_0000_0000`), R6 splits the `0x214200000..0x223A00000` region into five uncached slices and adds a single **`2 GiB` (`0x80000000`) uncached imaging reservation at `0x3_0000_0000`**: `memrsv=0x80000000@0x300000000:uc`. Thus the full 2 GiB RAM expansion over the A7 V is dedicated to uncached capture/imaging buffers rather than Linux kernel heap.

## WBI2 warm-boot image format and hardware LZ77 compression

**Direct observation**: Partition `nflasha5` stores Sony's `WBI2` (Warm Boot Image v2) snapshot restored on power-on. Comparing the 96-byte `WBI2` header across R6 1.02, A7 V 2.00, and R5 4.00 explains why XR2's `nflasha5` shrinks by more than 58% despite holding a larger uncompressed DRAM image:

| Field (offset) | R6 `1.02` (`nflasha5.gz_unpacked`) | A7 V `2.00` (`nflasha5.gz_unpacked`) | R5 `4.00` (`nflasha5`) | Interpretation |
| --- | --- | --- | --- | --- |
| Magic (`+0x00`) | `WBI2` | `WBI2` | `WBI2` | Warm Boot Image v2 container |
| Header word (`+0x08`) | `0x57f` (`1,407`) | `0x4c9` (`1,225`) | `0x536` (`1,334`) | Block/section count |
| Flags (`+0x10`) | `0x9` | `0x9` | `0x0` | Bit 0/3 = LZ77 compressed (`warm.lz77=1` in XR2 `kemco.txt`, vs `warm.zerolen=64` on R5) |
| Resume physical addr (`+0x18`, u64) | `0x2007e4b68` | `0x2007e8b68` | `0x4004a87f0` | DRAM base shifted from `0x4_0000_0000` (XR) to `0x2_0000_0000` (XR2) |
| Format version (`+0x20`) | `0x20060224` | `0x20060224` | `0x20060224` | Constant format stamp (`2006-02-24`) |
| Payload offset (`+0x28`) | `0x200` | `0x200` | `0x200` | Payload starts at byte 512 (R5 `+0x200` begins with uncompressed `0xd00dfeed` FDT for `cxd,cxd90057`; XR2 `+0x200` is LZ77-compressed) |
| Stored payload size (`+0x30`) | `101,965,312` B (`97.2 MiB`) | `93,060,608` B (`88.7 MiB`) | `243,441,664` B (`232.2 MiB`) | On-flash payload (`partition_image_bytes`: `102,317,504` / `93,401,152` / `243,789,184` B) |
| Uncompressed DRAM size (`+0x50`) | `351,817,728` B (`335.5 MiB`) | `314,712,064` B (`300.1 MiB`) | `271,187,968` B (`258.6 MiB`) | Matches external A7 V `314.7 MB` unpacked report; XR2 achieves **3.45×** (R6) and **3.38×** (A7 V) compression |

## Reproducibility and evidence classification

All counts, SHA-256 hashes, ELF dynamic symbols, DTB nodes, `kemco.txt` diffs, `qcom_cfg.ini` keys, and `WBI2` header fields were verified programmatically in read-only Python (`pyelftools 0.33`, `dtc`) and recorded in [2026-12-30-xr2-subsystems-and-cross-verification.json](../../data/2026-12-30-xr2-subsystems-and-cross-verification.json).

- **Direct observation**: All file counts, module/library diffs, ELF symbols, `libIMDB.so` references, `amss.bin` / `qcom_cfg.ini` byte equality and strings, `linux.dtb` PCIe/USB nodes, `kemco.txt` diffs, and `WBI2` header fields.
- **Inference**: Role of `libInfraAltModeUsb.so` connecting `appFw.so` `USB_ALTERNATE_MODE_KIND_{TC,RELEASE}` states to `usb_pmg1.ko`; allocation of R6's extra 2 GiB `memrsv` exclusively to uncached imaging buffers.
- **Unverified**: Runtime Wi-Fi 6E MIMO chainmask (1×1 vs 2×2) and regional 6 GHz activation, runtime USB-C Alternate Mode accessory interoperability, and `WBI2` LZ77 decompression contents on R6 1.02.
