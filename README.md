# Device tree for Redmi Note 11S 4G / POCO M4 Pro 4G (fleur) — lineage-24.0 / BlueOS

Base: `mt6781-devs/android_device_xiaomi_fleur` branch `lineage-23.2` (commit 45289f6),
ported to `lineage-24.0` for LineageOS 24.0 (Android 17) + BlueOS.

## Target

| Item | Value |
|---|---|
| SoC | MediaTek MT6781 (Helio G96) |
| Firmware base | HyperOS `V816.0.9.0.TKEMIXM` (Android 13, kernel 4.19) |
| Kernel | `kernel/xiaomi/mt6781`, Linux **4.19.325**, defconfig `fleur_defconfig` |
| Partitions | Dynamic (super 8.5 GiB), Virtual A/B, erofs vendor/odm, ext4 system/product/system_ext |
| Arch | arm64 only (`ZYGOTE_FORCE_64`, no 32-bit zygote) |

## Changes for LineageOS 24.0

Checked against LineageOS `vendor/lineage` and `hardware/mediatek` branch `lineage-24.0`:

- **Kernel / clang (`BoardConfig.mk`)**: removed `TARGET_KERNEL_NO_GCC`; 24.0 always builds the
  kernel with `LLVM=1 LLVM_IAS=1` and the default prebuilt clang, and no longer reads that
  variable. `KERNEL_LTO := thin` stays (still handled by vendor/lineage build/tasks/kernel.mk).
  The 4.19.325 kernel Makefile supports `LLVM=1`; no `TARGET_KERNEL_CLANG_VERSION` pin, same as
  other 4.19 devices on lineage-24.0 (e.g. r8q/sm8250).
- **`hardware/mediatek`**: use upstream `LineageOS/android_hardware_mediatek` `lineage-24.0`
  (the mt6781-devs fork is 23.2-only). Changes in `device.mk`:
  - Wi-Fi: `libwifi-hal-wrapper:64` + `soong_config mediatek_wifi_hal` replaced by
    `libwifi-hal-mediatek`, `wlan_assistant` and namespace `hardware/mediatek/wlan/wifi_hal`.
  - Memtrack: `android.hardware.memtrack-service.mediatek-mali` -> `android.hardware.memtrack-service.mediatek`
    (24.0 has one service that includes the Mali/PVR/DMA-heap backends).
  - Codec2: upstream 24.0 no longer ships `aidl/codec2`, so `android.hardware.media.c2-mtk-service`
    is built from `device/xiaomi/fleur/codec2/` (copied from hardware/mediatek 23.2, same service name
    and `android_hardware_mediatek_codec2` soong variable).
- **SELinux**: upstream `device/mediatek/sepolicy_vndr` `lineage-24.0` is used as-is. The fleur
  additions from the mt6781-devs 23.2 fork are in `sepolicy/vendor/` of this tree (c2-mtk-service,
  neuron shim-legacy labels, `libneuron_adapter.so`, fpsgo for camera, `vendor_mtk_radio_prop` for
  ccci_mdinit and nvram_daemon). No fork of sepolicy_vndr needed; `emiupfw` rules are unused on fleur.
- **Not verified by a compile**: this workspace has no LineageOS source tree and no clang toolchain.

## Local manifest

Use `fleur-blueos/local_manifests/blueos-fleur.xml` from the workspace chat, with:
- `device/xiaomi/fleur` -> `AjarHer08/android_device_xiaomi_fleur-1` branch `lineage-24.0`
- `kernel/xiaomi/mt6781` -> `mt6781-devs/android_kernel_xiaomi_mt6781` branch `lineage-23.2`
- `hardware/mediatek`, `device/mediatek/sepolicy_vndr` -> LineageOS `lineage-24.0`
- `vendor/blueos` -> `m89wppy/BlueOS` main

## Blobs

`extract-files.py` pulls `proprietary-files.txt` (1347 entries) from a connected phone
or a HyperOS `V816.0.9.0.TKEMIXM` dump into `vendor/xiaomi/fleur`.
