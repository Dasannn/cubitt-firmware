# Cross-device corroboration: Noise ColorFit Ultra 3 (different watch, same platform)

Contributed from an independent reverse-engineering effort on a different
smartwatch — the **Noise ColorFit Ultra 3** (Nexxbase Marketing, India), app
`com.noisefit` v5.5.5 (versionCode 919). Full writeup and tooling:
https://github.com/CraftParking/noise-watch-re (private at time of writing).

Not a correction to this repo's findings — independent confirmation from a
second, unrelated product on what looks like the same underlying SDK, plus one
authoritative source citation that upgrades an existing "inferred, not confirmed"
item to a precise reference.

## 1. Same platform, different customer

- BLE Device Information Service model string: `lark` (same platform codename
  this repo found at `zephyr_image.bin`@0x8b50c).
- Our official OTA firmware (v1.3.7,
  `https://firmwares-cdn.gonoise.com/production/ultra3/Ultra_3_V1.3.7_UI7_OTA.bin`,
  2,073,768 bytes, sha256
  `928270c151dc5c91bd8b5b5b4fed55e07e1bcb11e170520afebb0d718400efc5`) contains the
  same `ACTHHTCA`-family magic and, decoded, the string `ACTIONS_LARK` plus an
  Actions-style file table (`sdfs.bin`, `.act` resource files, `bt_rf.bin`,
  `bttbl_b.bin`, ...).
- **Exact filename match**: our table lists `admusic.dsp` — the same resource
  this repo's `docs/PLATFORM_SDK.md` maps to the SDK's
  `application/.../sdfs_k/adMUSIC.dsp` (the DSP-core audio firmware).
- **Exact live GATT match**: our own BLE scan of the physical watch (normal
  mode, not OTA mode) found service `0000ffd0` with characteristics `0000ffd1`
  (write) and `0000ffd2` (notify) — the same UUIDs this repo's
  `docs/BLE_OTA_ROUTE.md` §1C lists for the Cubitt Viva Pro 2 in normal mode
  (there, alongside a third `0000ffd3`, which we did not see — possibly a
  firmware/feature difference between the two products).

Together these make it look like both devices share the same reference SDK
(`lvgl/lv_port_actions_technology`) lineage, not just the same chip family as
independently-built firmware.

## 2. Authoritative source citation for the signing question

This repo's `docs/PLATFORM_SDK.md` and `analysis/reports/phase1_signature_verdict.md`
reach "layered CRC integrity without signatures, HIGH confidence" from the
*absence* of a `<sign>`/RSA tag in `firmware.xml` and from decompiled binary
evidence, while noting explicitly that "full confirmation is pending: read the
watch's actual `mbrec`/bootloader ... and compare it against the SDK's `_sign`
and unsigned boards."

We cloned `lvgl/lv_port_actions_technology` and read the actual bootloader
source directly instead of inferring from the partition XML:

- `bootloader/include/partition/partition.h` confirms the partition/flag model:
  `PARTITION_FLAG_ENABLE_CRC`, `PARTITION_FLAG_ENABLE_ENCRYPTION`,
  `PARTITION_FLAG_BOOT_CHECK` — bit flags per partition, matching this repo's
  `enable_crc`/`enable_encryption` XML fields exactly.
- Of the chip's board variants (`ats3085s_dev_watch_ext_nor`, `ats3085s4_*`,
  `ats3085s_watch_boot{emmc,nand}`, `ats3085s_dev_watch_sign`, ...), **only**
  `ats3085s_dev_watch_sign/board_cfg.h` defines
  `#define CONFIG_SOC_SIGN_ENABLE`.
- The actual check, `bootloader/soc/arm/actions/leopard/soc_boot.c`:

  ```c
  #ifdef CONFIG_SOC_SIGN_ENABLE
  __ramfunc int image_security_data_check(image_head_t *ih_app) {
      // real RSA-2048-PSS check via the boot ROM's p_verify_signature API —
      // only compiled in for the _sign board
  }
  #else
  __ramfunc int image_security_data_check(image_head_t *ih_app) {
      return 0;   // unconditional "OK" — no check performed at all
  }
  #endif
  ```

For every board except the one literally named `_sign`, this function is a
two-line stub that always returns success — a compile-time default for this
whole chip family, not a per-unit flashing configuration. This doesn't prove
which exact board either of our two watches ships with, but it does turn
"likely unsigned, needs the real bootloader to confirm" into a precise,
citable mechanism: signing is opt-in and requires a specific, differently-named
board config, not something silently enabled by default.

## Reproduction

```
git clone --depth 1 https://github.com/lvgl/lv_port_actions_technology.git
grep -rn "CONFIG_SOC_SIGN_ENABLE" action_technology_sdk/bootloader
sed -n '60,170p' action_technology_sdk/bootloader/soc/arm/actions/leopard/soc_boot.c
```

Same caveat as this repo's own conclusions applies here too: this is static
source analysis, not a hardware acceptance test. Neither repository has
validated flashing a modified image on real hardware.
