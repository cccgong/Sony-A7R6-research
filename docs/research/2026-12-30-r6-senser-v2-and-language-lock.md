# A7R VI SENSER v2 authentication and regional BK4 language presets

## Question and scope

On 2026-12-30, extracted binaries and regional factory backup presets (`0110_backup/`) from the A7R VI 1.02 (`ILCE-7RM6`) were analyzed statically and compared with the A7 V 2.00 (`ILCE-7M5`), A7R V 4.00 (`ILCE-7RM5`), and α6700 2.00 (`ILCE-6700`). Two open questions were investigated:

1. Why USB service tools receive a 516-byte SENSER reply with command type `9` from A7R VI bodies, as reported externally on firmware 1.01 and 1.02 ([CAMSET and PMCA review](2026-12-09-r6-camset-and-pmca-review.md)).
2. How regional menu languages are encoded in Sony's `BK4` backup presets and read by `appFw.so`, including how preset language sets differ across regions and camera generations.

All findings below come from read-only static inspection of previously decrypted local firmware archives. No camera was connected, modified, or tested at runtime.

## Inputs and environment

The extraction provenance for all four firmware packages is recorded in [firmware-manifest.json](../../data/firmware-manifest.json), the [BIONZ XR2 comparison](2026-12-07-bionz-xr2-and-language-comparison.md), and the [regional resource follow-up](2026-12-07-regional-menu-resource-coverage.md). Analysis ran on macOS arm64 with CPython 3.14.2, `pyelftools 0.33`, `capstone 5.0.9`, and `pycryptodomex 3.24.1`.

| Camera | Processor | Component | Size in bytes | SHA-256 |
| --- | --- | --- | ---: | --- |
| A7R VI 1.02 (`ILCE-7RM6`) | BIONZ XR2 | `libsencore.so` | 414,392 | `e8b6db0695e99ed47cca01a5c1318cc6e707b2321ec21dd0e8f955e005249a7d` |
| A7 V 2.00 (`ILCE-7M5`) | BIONZ XR2 | `libsencore.so` | 410,296 | `eb36e752b06d968e9d73b611332649d42cd388fdb07a78e67ff532beb83f7a99` |
| A7R V 4.00 (`ILCE-7RM5`) | BIONZ XR | `libsencore.so` | 381,424 | `70f668a75241dc98269b21574e379280c45364f9d74cd6aee9c63563c0a04c8a` |
| α6700 2.00 (`ILCE-6700`) | BIONZ XR | `libsencore.so` | 385,520 | `62241744565abf87a683c94ea8e22357aaf3d5b10adecb0821f0a42192409ba7` |
| A7R VI 1.02 (`ILCE-7RM6`) | BIONZ XR2 | `appFw.so` | 118,559,704 | `802ea07f87f1f9e00b64f151bb51a0684631e56e9499277f01f9fde1d61efdf8` |
| A7R VI 1.02 (`ILCE-7RM6`) | BIONZ XR2 | `libSaveLoadSettings.so` | 18,752 | `506a3188993af18d704bbdf46861737d2ab7a018e0cf2401dac6b716f8e80206` |

## SENSER v2 architecture in `libsencore.so`

### Compile-time split between BIONZ XR and BIONZ XR2

**Direct observation.** All four `libsencore.so` binaries export both SENSER v1 symbols (`_Z5xxhopPhS_`, `_Z6xxstepPhS_i`, `_Z6xxjumpPhS_`, `_Z6xxkickPhS_S_Pm`) and SENSER v2 symbols (`_Z6xxhop2...`, `_Z7xxstep2...`, `_Z7xxjump2...`, `_Z7xxkick2...`). However, Capstone disassembly of the authentication thread `NinThread` shows a clean compile-time split by processor generation:

| Camera | `NinThread` VA (size) | Authentication calls made by `NinThread` | Public key JSONs in `/usr/share/data/` |
| --- | --- | --- | --- |
| A7R V 4.00 | `0xbbfc` (1,268 B) | `xxhop`, `xxstep`, `xxjump`, `xxkick` (v1 only) | Absent |
| α6700 2.00 | `0xbccc` (1,268 B) | `xxhop`, `xxstep`, `xxjump`, `xxkick` (v1 only) | Absent |
| A7 V 2.00 | `0xc838` (2,932 B) | `xxhop2`, `xxstep2`, `xxjump2`, `xxkick2` (v2 only) | `key_{A,B,C}_public.json` |
| A7R VI 1.02 | `0xc838` (2,932 B) | `xxhop2`, `xxstep2`, `xxjump2`, `xxkick2` (v2 only) | `key_{A,B,C}_public.json` |

On both BIONZ XR2 cameras, `NinThread` contains no calls to `xxhop`, `xxstep`, or `xxjump` and provides no runtime fallback to SENSER v1. The legacy v1 functions remain as unreferenced dynamic exports.

### Public keys in `/usr/share/data/`

**Direct observation.** Both A7R VI 1.02 and A7 V 2.00 ship three byte-for-byte identical JSON files under `/usr/share/data/`. Parsing each file's embedded PEM public key confirms RSA-4096 with public exponent `65537`. No key material or moduli are reproduced here.

| File | Size in bytes | SHA-256 | Level | ID | Product | Comment | Key parameters |
| --- | ---: | --- | --- | --- | --- | --- | --- |
| `key_A_public.json` | 918 | `b750999a1ed5e24462419a31e53ca72b624a24caebd5289d6b3e229a5e0d1b19` | `A` | `1` | `ARES1` | `Key for developers` | RSA-4096, `e=65537` |
| `key_B_public.json` | 946 | `533e1802fc0ecebe32c8cb66ea56c029a9b9ea3a0d4c8259af5f4bcb21f5e488` | `B` | `2` | `251HDslrDiadem` | `251H_Dslr-Diadem 241H_DslrArgo-Diadem` | RSA-4096, `e=65537` |
| `key_C_public.json` | 946 | `dde03e991fa0f04144f454a0763faa2daf2b1b93ef6fc1bc597d4295101dfb8d` | `C` | `3` | `251HDslrDiadem` | `251H_Dslr-Diadem 241H_DslrArgo-Diadem` | RSA-4096, `e=65537` |

### Protocol state machine and reply type 9 root cause

**Direct observation.** In A7R VI 1.02 `libsencore.so`, `NinThread` reads 516-byte (`0x204`) packets, decodes the framing header with `_Z9CmdDecodePtPh` (`0x17630`), and dispatches commands `1..12` through a 12-entry signed 16-bit relative jump table at `0x187cc` (base `0xcdf8`, entry shifted left by 2).

| Host command | Dispatch VA | Handler | Camera reply type | Notes |
| --- | --- | --- | --- | --- |
| `0x01` (HOP) | `0xcdf8` | `_Z6xxhop2...` (`0x17a34`) | `0x09` | Reads requested level byte at packet offset `4` (`'C'` -> 1, `'B'` -> 2, `'A'` -> 3). Returns reply `0x09` even on invalid level bytes (error `-3`), including legacy SENSER v1 packets with byte `4 == 0x00`. |
| `0x0a` (STEP) | `0xcf28` | `_Z7xxstep2...` (`0x17c08`) | `0x0b` | Requires prior reply `0x09`; reads host nonce offset and signature length; computes `SHA-256(host_nonce_32B || cam_nonce_32B)` via `SEN_SSL_GenerateDigestData` (`0x18050`). |
| `0x0c` (JUMP) | `0xcfd4` | `_Z7xxjump2...` (`0x17dbc`) | `0x0b` (chunk) / `0x04` (final) | Streams signature bytes in 512-byte chunks, verifies with `SEN_SSL_DecryptData_Using_RSA_PublicKey` (`0x181d0`, OpenSSL `EVP_PKEY_verify_recover` with `RSA_PKCS1_PADDING`), and compares the recovered 32-byte digest with `memcmp`. |
| `0x07` (KICK) | `0xd0c4` | `_Z7xxkick2...` (`0x179ac`) | `0x06` | Delegates to `_Z6xxkickPhS_S_Pm` (`0x178a4`) and calls `WorkerThreadManager::onComplete` (`0xd3c4`). |
| `0x02..0x06`, `0x08`, `0x09`, `0x0b` | `0xd298` | Unknown command | Error | Includes SENSER v1 `0x03` and `0x05`, which are rejected directly. |

In the HOP reply (`cmd=0x09`), the 516-byte response contains `0x02` (protocol v2 marker) at offset `4`, the null-terminated model name read from backup ID `0x003e0005` (`"ILCE-7RM6"` in stock BK4) starting at offset `5`, the little-endian 32-bit `pubKeyId` (`1`, `2`, or `3`) at offset `0x15`, a 32-byte camera random challenge from `SEN_SSL_GenerateRandomData` (`0x18018`) at offset `0x19`, and a status byte at offset `0x39`.

**Inference.** This directly explains both external type-9 observations (`menega` on A7R VI 1.01 and `Yangzhihong23` on A7R VI 1.02): sending a legacy SENSER v1 HOP (`cmd=0x01`) elicits a 516-byte reply with type `0x09`, which older tools fail to parse as a SENSER v1 reply (`0x02`). Because authentication relies on RSA-4096 signatures verified against Sony's embedded public keys, completing a SENSER v2 handshake requires the corresponding private signing key.

### Three-tier command privileges

**Direct observation.** On successful authentication, `WorkerThreadManager::onComplete` (`0xd3c4`) selects one of three static command dispatch tables based on authenticated key level:

| Key level | Table symbol (VA, size) | Permitted service command IDs |
| --- | --- | --- |
| Level `C` | `pFunc_level_C` (`0x749b8`, 32 B) | `0x0040` (`AdjustControlFunc`) |
| Level `B` | `pFunc_level_B` (`0x74978`, 64 B) | `0x0040`, `0x0010` (`ProductInfoFunc`), `0x0020` (`FirmwareUpdateFunc`) |
| Level `A` | `pFunc_level_A` (`0x74908`, 112 B) | `0x0010`, `0x0020`, `0x0030` (`MiconAccessFunc`), `0x0040`, `0xff00` (`TestMode`), `0xff02` (`SonarFunc`) |

Only Level `A` clears the global flag `terminal_change_function_is_disabled` (`0x74a60`) and writes `"AA"` to `/ramdsk/dev/mode`.

## Regional BK4 presets and language enforcement

### BK4 format and `appFw.so` language getters

**Direct observation.** The A7R VI 1.02 firmware contains 14 regional backup preset files under `0110_backup/SYSARGO-DSLR/SL/` (six NTSC-default `CX85300_*` files and eight PAL-default `CX85301_*` files); `0110_backup/MainDest.txt` points to `SYSARGO-DSLR / SL / CX85300_UC2.bin`. Each `.bin` file stores two `BK4\0` banks (`0x0` and `0x11c000`, `844` groups). Each group entry at `base + 0x100` is `(u16 n_items, u32 start_idx)`, followed at `base + 0x100 + n_groups*6 + 2` by 6-byte item entries `(u24_le offset_from_bank_base, u8 size, u16 attr)`. Across all 14 R6 files, 64 BKIDs differ in Bank 0 and 49 BKIDs differ in Bank 1.

In A7R VI 1.02 `appFw.so`, `lib::backup_get_language_dst(int32_t)` (`0x3b2b330`) reads a 1-byte BKID value and treats `0x01` as enabled and `0x02` as disabled. Thirty-six consecutive 12-byte tail-call getters at `0x3b2c294..0x3b2c438` invoke `0x3b2b330` for 36 language BKIDs (`0x010d008f..0x010d00b1` plus `0x010d0189` for Hindi). Their order matches the 36 contiguous `language_dst_*` strings starting at file offset `0x557a5fd`, and the first 34 match the `VAL_setting_language_LANGUAGE_*` enum table at `0x6955d28`.

Key regional BKIDs verified across all 14 R6 presets (values in Bank 0 and Bank 1 match identically for all 36 language flags):

- `0x010d008e`: factory default language code (`0x01` English, `0x02` Japanese, `0x08` Simplified Chinese, `0x0b` Korean).
- `0x02cf0418` (`BKID_APP_SETTING_LANGUAGE`, `attr=0x40`): active UI language index (`0x00` English, `0x01` Japanese, `0x19` Simplified Chinese, `0x1c` Korean). Note that this numeric sub-ID varies by model build (`0x02cf03ff` on A7 V 2.00; `0x02cf03fe` on A7R V 4.00).
- `0x02cf0004` (`backup_get_ntsc_pal_selector_dst`): `0x00` (disabled) only on `J1`; `0x01` on all other 13 presets.
- `0x02cf0005` (`backup_get_wi_fi_frequency_band_dst`): `0x03` (`ALLLANG`, `E38`, `J1`, `KR2`, `UC2`, `AP2`, `CEC`), `0x01` (`LA5`, `CN2`, `FS1`, `IN5`, `JE3`), `0x00` (`AF1`).
- `0x010d00bf` (`backup_get_summer_time_name_dst`): `0x02` only on `UC2`, `0x01` elsewhere.
- `0x02cf0057` / `0x02cf0058`: Japanese compliance strings `"D240008019"` and `"007-AN0131"`, populated only in `J1` and `JE3`.
- `0x02cf1844`: `0x00` only in `CN2`, `0x01` in all other 13 presets.

The complete 14-preset table, including per-file SHA-256 hashes and all enabled language lists, is stored in [2026-12-30-r6-regional-languages.csv](../../data/2026-12-30-r6-regional-languages.csv).

| Preset | Default (`0x010d008e`) | NTSC/PAL (`0x02cf0004`) | Enabled count | EN (`0x010d008f`) | JA (`0x010d0090`) | ZH-CN (`0x010d0096`) | KO (`0x010d0099`) |
| --- | --- | --- | ---: | --- | --- | --- | --- |
| `CX85300_J1.bin` | `0x02` (JA) | `0x00` | 1 | No | Yes | No | No |
| `CX85300_KR2.bin` | `0x0b` (KO) | `0x01` | 7 | No | No | Yes | Yes |
| `CX85301_CN2.bin` | `0x08` (ZH-CN) | `0x01` | 7 | No | No | Yes | Yes |
| `CX85300_LA5.bin` | `0x01` (EN) | `0x01` | 5 | Yes | No | Yes | Yes |
| `CX85300_UC2.bin` | `0x01` (EN) | `0x01` | 6 | Yes | No | Yes | No |
| `CX85301_FS1.bin` | `0x01` (EN) | `0x01` | 7 | Yes | No | No | No |
| `CX85301_AF1.bin` | `0x01` (EN) | `0x01` | 8 | Yes | No | Yes | No |
| `CX85301_IN5.bin` | `0x01` (EN) | `0x01` | 11 | Yes | No | Yes | Yes |
| `CX85300_E38.bin` | `0x01` (EN) | `0x01` | 12 | Yes | No | Yes | Yes |
| `CX85301_JE3.bin` | `0x01` (EN) | `0x01` | 12 | Yes | No | Yes | Yes |
| `CX85301_AP2.bin` | `0x01` (EN) | `0x01` | 14 | Yes | No | Yes | Yes |
| `CX85301_CEC.bin` | `0x01` (EN) | `0x01` | 18 | Yes | No | No | No |
| `CX85300_ALLLANG.bin` / `CX85301_ALLLANG.bin` | `0x02` (JA) | `0x01` | 36 | Yes | Yes | Yes | Yes |

### Cross-camera change in the `KR2` preset

**Direct observation.** Comparing `KR2` and `CN1`/`CN2` presets across all four extracted cameras reveals a policy change that occurred between the A7R V (2022) and the α6700 (2023), and carries forward into both BIONZ XR2 cameras:

| Camera | Preset file | SHA-256 (first 16 hex) | Default (`0x010d008e`) | English (`0x010d008f`) | Enabled count | Enabled language set |
| --- | --- | --- | --- | --- | ---: | --- |
| A7R V 4.00 | `CX89200_KR2.bin` | `fdee34087520675b` | `0x0b` | `0x01` (enabled) | 12 | EN, FR, ES, PT, FA, AR, ZH-TW, ZH-CN, KO, TH, MS, PT-BR |
| A7R V 4.00 | `CX89201_CN2.bin` | `84406c970097c6ce` | `0x08` | `0x02` (disabled) | 7 | FA, AR, ZH-TW, ZH-CN, KO, TH, MS |
| α6700 2.00 | `CX89500_KR2.bin` | `18e85746fbb838b2` | `0x0b` | `0x02` (disabled) | 7 | Same 7 languages as `CN1` |
| A7 V 2.00 | `CX76800_KR2.bin` | `fe8d4e4445df7351` | `0x0b` | `0x02` (disabled) | 7 | Same 7 languages as `CN1` |
| A7R VI 1.02 | `CX85300_KR2.bin` | `c8746e236a5d7ec9` | `0x0b` | `0x02` (disabled) | 7 | Same 7 languages as `CN2` |

In α6700 2.00, A7 V 2.00, and A7R VI 1.02, the `KR2` preset shares the exact same 7-language mask as `CN1`/`CN2` (Persian, Arabic, Traditional Chinese, Simplified Chinese, Korean, Thai, Malay), differing in language configuration only by its default language (`0x0b` Korean vs `0x08` Simplified Chinese). Mapping factory preset codes to specific retail shipments in South Korea is **unverified** without a hardware dump from a retail body, though this matches the external Korean-market A7R VI 1.01 report noting absent English ([issue #1](https://github.com/LAK132/Sony-PMCA-RE/issues/1)).

### `libSaveLoadSettings.so` scope

**Direct observation.** `libSaveLoadSettings.so` (18,752 B) is a thin infrastructure wrapper that registers only two fixed-size callback slots (`id=0x2` at 22 bytes and `id=0x3` at 14 bytes). User-facing menu settings live in `appFw.so`'s 6,642-entry `BKID_APP_*` catalog, consistent with Sony's documentation that CAMSET exports omit display language ([CAMSET review](2026-12-09-r6-camset-and-pmca-review.md#camset-scope)).

## Limitations and next checks

- Static analysis establishes how `libsencore.so` authenticates sessions and how `appFw.so` reads regional `BK4` language flags. It does not execute firmware code on camera hardware.
- Retail SKU-to-BK4 preset mapping for individual markets (such as whether specific South Korean retail batches ship `KR2` or another destination) remains **unverified** without hardware inspection.
- No public or reproducible method to authenticate SENSER v2 without Sony's private RSA-4096 keys or to change menu languages on a region-restricted A7R VI 1.02 was observed.

## Reproduction

Run against local extracted copies of `libsencore.so`, `appFw.so`, and `0110_backup/SYSARGO-DSLR/SL/*.bin` (read-only):

```sh
R6_DIR="/path/to/R6/firmware.tar_unpacked" .venv/bin/python - <<'PY'
import hashlib, io, json, os, struct
from pathlib import Path
from capstone import Cs, CS_ARCH_ARM64, CS_MODE_LITTLE_ENDIAN
from elftools.elf.elffile import ELFFile

root = Path(os.environ["R6_DIR"])
sen = root / "0700_part_image/dev/nflasha15.gz_unpacked_unpacked/lib/libsencore.so"
raw = sen.read_bytes()
assert hashlib.sha256(raw).hexdigest() == "e8b6db0695e99ed47cca01a5c1318cc6e707b2321ec21dd0e8f955e005249a7d"
jtbl = {i + 1: hex(0xcdf8 + (struct.unpack_from("<h", raw, 0x187cc + i * 2)[0] << 2)) for i in range(12)}
print("NinThread jump table:", jtbl)
for k in ("key_A_public.json", "key_B_public.json", "key_C_public.json"):
    kp = root / "0700_part_image/dev/nflasha15.gz_unpacked_unpacked/share/data" / k
    meta = json.loads(kp.read_text())
    print(k, kp.stat().st_size, hashlib.sha256(kp.read_bytes()).hexdigest(), meta["level"], meta["id"], meta["product"])
PY
```
