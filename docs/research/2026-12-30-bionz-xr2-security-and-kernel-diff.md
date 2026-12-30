# BIONZ XR2 Linux 5.15.179 kernel diff, DTB hardware, and TEE architecture

## Question and scope

Earlier comparison established that Sony's published Linux 5.15.179 kernel source archives for the A7R VI 1.02 (`ILCE-7RM6`), A7 V 2.00 (`ILCE-7M5`), and FX5 (`ILME-FX5`) share 60,683 regular file paths, with 17–18 files differing ([BIONZ XR2 comparison](2026-12-07-bionz-xr2-and-language-comparison.md#published-linux-source-comparison)). On 2026-12-30, we inspected the exact file-level diffs across all three kernel archives, parsed the extracted Device Tree Blobs (DTBs) for A7R VI 1.02, A7 V 2.00, and A7R V 4.00, and inventoried the TrustZone/OP-TEE, storage-encryption, and firmware-verification components introduced on BIONZ XR2 (`CXD90201`).

All observations are read-only static inspections of official published archives and extracted local firmware files. No device was connected or modified.

## Inputs and environment

Analysis ran on macOS arm64 with CPython 3.14.2, `pyelftools 0.33`, and `pycryptodomex 3.24.1`. The three Linux 5.15.179 archives match the SHA-256 hashes recorded on 2026-12-07:

- A7R VI 1.02 `linux-kernel.tar.gz`: 151,550,557 B, SHA-256 `5593d21039d33342e0408eb5ccdebc628a0280217a0d2c56b990fffb0cba1b07`
- A7 V 2.00 `linux-kernel.tar.gz`: 151,536,976 B, SHA-256 `a0bfc71e8ec4c2296fe736884ed6b0e8ca12ad0fa544089b5454c7f966584f80`
- FX5 (unversioned) `linux-kernel.tar.gz`: 151,522,353 B, SHA-256 `1e1cf32816e841462bd1d0f4e93c4897a44d0a9b95641387c74cafb6d6f44190`

## Exact 18-file Linux 5.15.179 source diff

**Direct observation.** Streaming SHA-256 comparison of all 60,683 regular files confirms that the differences across the three BIONZ XR2 kernel trees reduce to exactly two isolated changes:

1. **17 files identical between A7 V 2.00 and FX5, differing from A7R VI 1.02** (`CUSTOMVER_STR "20251204"` on R6 1.02 vs `"20260127"` on A7 V 2.00 and FX5):
   - `.config` and `arch/arm64/configs/cxd90201_ipv4_set2_defconfig`
   - `arch/arm64/include/asm/irq.h`, `arch/arm64/kernel/{entry-common.c,process.c,smp.c,stacktrace.c}`
   - `drivers/irqchip/{irq-gic-common.c,irq-gic-v3.c}`, `drivers/soc/cxd/error.c`
   - `include/linux/sched/debug.h`, `include/linux/{snsc_boot_time.h,snsc_nlver_customver.h}`
   - `kernel/sched/core.c`, `lib/{dump_stack.c,nmi_backtrace.c,snsc_boot_time.c}`
   - **Functional content**: A7 V 2.00 and FX5 enable `CONFIG_ARM64_PSEUDO_NMI=y` and add NMI backtrace flushing to Sony's `snsc_boot_time` diagnostic buffer. A7R VI 1.02 has `# CONFIG_ARM64_PSEUDO_NMI is not set` (and keeps `CONFIG_HAVE_HW_BREAKPOINT=y` in `cxd90201_ipv4_set2_defconfig`).
2. **1 file differing between FX5 and both A7R VI 1.02 / A7 V 2.00**:
   - `drivers/usb/gcore/usb_otgcore.c`: R6 1.02 and A7 V 2.00 are byte-for-byte identical and call `res = usb_otgcore_select_port(port);`. FX5 comments out that call with the annotation `[CPSW25-13366]` noting that the port is determined from the device node rather than via `ioctl`.

## Device Tree hardware comparison (R6 vs A7 V vs R5)

**Direct observation.** Pure-Python Flattened Device Tree (FDT) parsing of `0800_appli/setting/linux.dtb` (R6 1.02 and A7 V 2.00) and `0800_appli/setting/cxd90057.dtb` (R5 4.00) yields:

| Component | Size in bytes | SHA-256 |
| --- | ---: | --- |
| A7R VI 1.02 `linux.dtb` | 24,489 | `ceb10941ddcbb298fcf5da4be54cd30e212bf896bf07221c116ed19451b98d59` |
| A7 V 2.00 `linux.dtb` | 24,489 | `ff22376ca0a36bb7287544e205f38db4c277ef323bb1ea098a68936c5acb842c` |
| A7R V 4.00 `cxd90057.dtb` | 16,841 | `be15e28c10b1468756132a5662a91dc65003ca0a8509c2233f863d31934cf679` |

Across all 76 FDT nodes, **A7R VI 1.02 and A7 V 2.00 differ in exactly one property**:

- `/memory@200000000::reg`: **6 GiB** (`0x180000000` bytes) on A7R VI 1.02 vs **4 GiB** (`0x100000000` bytes) on A7 V 2.00. Both cameras also declare a separate 512 MiB `/memory2@640000000` region.

Key architectural shifts from BIONZ XR (`CXD90057`, A7R V 4.00) to BIONZ XR2 (`CXD90201`, A7R VI 1.02 and A7 V 2.00):

| Subsystem | A7R V 4.00 (`cxd90057.dtb`) | A7R VI 1.02 (`linux.dtb`) |
| --- | --- | --- |
| Application CPU | Quad `arm,cortex-a35` | Quad `arm,cortex-a53` |
| TrustZone / OP-TEE | Absent | `/soc/optee` (`linaro,optee-tz`) |
| PCIe root complexes | Fewer instances | 5 `cxd,pcie-rc` nodes |
| USB controllers | Single controller | Dual (`snps,dwc3` and `snps,dwc2`) |
| eMMC controller | `arasan,sdhci` | `f_sdh30,sdhci` |
| Wireless package (`PackageVersion.txt`) | Previous generation | Qualcomm `QCA2066.LEA.1.0.C2` (`BTFW.HSP.2.1.0`, `WLAN.HSP.1.1`) |

## BIONZ XR2 TrustZone, OP-TEE, and firmware verification architecture

**Direct observation.** Unlike A7R V 4.00 and α6700 2.00, the BIONZ XR2 firmware introduces a full ARM Trusted Firmware-A (TF-A) + OP-TEE OS secure-world stack alongside hardware-backed eMMC encryption and TEE-assisted cryptographic verification.

### Secure-world firmware images (`nflasha3`) and OP-TEE TA (`nflasha15`)

| Component | Size in bytes | SHA-256 | Notes |
| --- | ---: | --- | --- |
| `bl31.dec` | 37,034 | `a9270e361ef41e3a7d58d12dd6cc420241ed2bbb79cf33f88bc538c3ffb5983b` | ARM TF-A BL31; paired with 1,536 B `bl31.drf` (`ASBI` header) |
| `tee-raw.dec` | 1,306,480 | `06933e7f3b957b454ef2c445b29c6d001283c42b6bd222dc56dccd1c413c80be` | OP-TEE OS binary; paired with 1,536 B `tee-raw.drf` |
| `wole_app.dec` | 38,344 | `266116fe3c6f493364473876987eaa4b850a25afff672121205f348d4d59638e` | Wake-on-BLE binary; paired with 1,536 B `wole_app.drf` |
| `6c7aaf8c-3f49-4ef6-46ca-c3fed576e62a.ta` (R6 1.02) | 101,504 | `b3464276fd86ae198379fc98187a6010682e8a277d1f5276441a7f0155a632ca` | OP-TEE `shdr_bootstrap_ta` (`HSTO`, `algo=0x70414930` RSA-PSS-SHA256, 384 B = RSA-3072 signature) |
| `6c7aaf8c-3f49-4ef6-46ca-c3fed576e62a.ta` (A7 V 2.00) | 101,504 | `ce4f2b05c74c808b455d4da57c3871845a9f805b55f8030a441fb0f99d4e4162` | Identical 101,048 B ELF payload and SHA-256 digest (`0x00..0x33`, `0x1c8..end`); only the 384 B randomized RSA-PSS signature (`0x34..0x1b3`) differs |

Eight Pseudo Trusted Applications (PTAs) are compiled into `tee-raw.dec`: `bam.pta`, `crypt_emmc.pta`, `crypto_ram.pta`, `device.pta`, `icrypt_keymng.pta`, `otp.pta`, `rng.pta`, and `system.pta`.

### Userspace TEE libraries, storage encryption, and update verification

| Component | Size in bytes | SHA-256 | Role observed statically |
| --- | ---: | --- | --- |
| `libteec.so.2.0.0` | 22,624 | `b7667a0cfd9c1d5c2e2eaa0aecd907b440c18ace94f7c2cee7d01de12aadad97` | GlobalPlatform TEE Client API |
| `libteeacl.so.0.1.0` | 10,192 | `b6e69cad48f7ad4646844ad8aa2cfb862944ef904a123e142b907d2f21f56ce2` | TEE access control helper |
| `libckteec.so.0.1.0` | 84,568 | `d19fc9493a7c0e2708a1e647a3560f7705044c0cf1b8c61a283b3e406482a802` | PKCS#11 over OP-TEE |
| `libseteec.so.0.1.0` | 10,240 | `f8b688018697a4b3d358ae8816d8ad83182f7c4062d88cdec0ab57be055d73d4` | Secure Element SCP03 APDU client (`se_scp03_enable`, `se_apdu_request`) |
| `libsecvlt.so` | 14,352 | `f34e0355274927e72c381e199b774556963e7e26acec37f7f80b6066b08190d6` | Secure vault client invoking `TEEC_InvokeCommand` |
| `libupdatersec.so` | 27,120 | `079e8078d464914602cc1ae9fe4e3694e19e889f31be2da7173139094f70b152` | `CFirmwareDecrypter::verifyFirmwareSignature_setfirm` (`0x420c`) -> `VerifySignature` (`0x25f0`) |
| `libInfraCrypt.so` | 22,912 | `7dd3b3d049bcd5a1853667b7d80649ae685f7c02a77b37f71be1dbe5cc8e86ab` | `iCrypt_VerifyData`, `SKD_Verify` |
| `libInfraCryptCore.so` | 3,390,584 | `afa8458a63955b7b5fc2d66069c53b1a8dd365a7984abe0a26507484ea72d5ac` | Core crypto library interfacing with `icrypt_keymng.pta` |
| `crypto-emmc-init.ko` | 15,272 | `7e0595b94f50772a6998430a990e7d0aae5a863f4b7ca37c678dd0b7cabb0803` | Initializes eMMC inline crypto keys via `crypt_emmc.pta` |
| `crypto-emmc.ko` | 21,864 | `ad0e42a1ad016ea166bcc7c14d5034f8f9d214ca97d2a5b1148c09d54241f87c` | Inline hardware eMMC crypto low-level driver |

In `sbin/init2`, `tee-supplicant -t ta -d` starts during boot. In `sbin/initrc/fstab`, `/dev/nflasha15` (`/usr`) mounts as `ext2 ro,nodiratime,noatime,sync`, while system and configuration partitions (`/setting`, `/system`, `/cp`, `/sec`, `/log`, `/cert`, `/lens`, `/tmp`) mount as `vfat`.

### Public PEM key comparison (R6 1.02 vs R5 4.00)

**Direct observation.** Inspecting the public key metadata in `/usr/share/data/` (key type, bit length, public exponent, and file SHA-256 only; raw key bodies are omitted):

| Key file | A7R V 4.00 | A7R VI 1.02 | Comparison |
| --- | --- | --- | --- |
| `verify_key.pem` | RSA-3072, 624 B, `357a0101467ddb81...` | RSA-3072, 624 B, `357a0101467ddb81...` | Byte-for-byte identical |
| `public_key.pem` | RSA-3072, 624 B, `d37060a2a34e2250...` | RSA-3072, 624 B, `d37060a2a34e2250...` | Byte-for-byte identical |
| `kikilog_pub.pem` | RSA-3072, 625 B, `6d9b4c2750ecbf98...` | RSA-3072, 625 B, `6d9b4c2750ecbf98...` | Byte-for-byte identical |
| `pub.key` | RSA-2048, 451 B, `382ea9f80bcb8acb...` | RSA-3072, 625 B, `26496596b79b9644...` | Upgraded from RSA-2048 to RSA-3072 |

## Limitations and next checks

- Kernel source comparisons cover only Sony's published GPL tarballs; out-of-tree binary modules (such as `crypto-emmc.ko` and `crypto-emmc-init.ko`) are inspected only as compiled binaries.
- Secure-world runtime boot flow, OTP fuse policy, and on-device signature verification behavior during live firmware installation remain **unverified** without hardware execution.

## Reproduction

Verify the DTB RAM difference and OP-TEE TA header/payload identity locally without connecting a camera:

```sh
R6_DIR="/path/to/R6/firmware.tar_unpacked" A7V_DIR="/path/to/A7V/firmware.tar_unpacked" .venv/bin/python - <<'PY'
import hashlib, os, struct
from pathlib import Path

r6, a7v = Path(os.environ["R6_DIR"]), Path(os.environ["A7V_DIR"])
ta1 = (r6 / "0700_part_image/dev/nflasha15.gz_unpacked_unpacked/lib/ta/6c7aaf8c-3f49-4ef6-46ca-c3fed576e62a.ta").read_bytes()
ta2 = (a7v / "0700_part_image/dev/nflasha15.gz_unpacked_unpacked/lib/ta/6c7aaf8c-3f49-4ef6-46ca-c3fed576e62a.ta").read_bytes()
diffs = [i for i in range(len(ta1)) if ta1[i] != ta2[i]]
print("TA header:", struct.unpack_from("<IIIIHH", ta1, 0))
print("TA diffs:", len(diffs), hex(min(diffs)), hex(max(diffs)), "payload_identical:", ta1[0x1c8:] == ta2[0x1c8:])
PY
```
