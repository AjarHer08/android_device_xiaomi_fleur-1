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

Checked against LineageOS `vendor/lineage`, `hardware/mediatek`, `hardware/interfaces`,
`frameworks/av`, `device/mediatek/sepolicy_vndr`, `hardware/google/pixel` branch `lineage-24.0`
and the AOSP `android-17.0.0_r1` trees:

- **Kernel / clang (`BoardConfig.mk`)**: removed `TARGET_KERNEL_NO_GCC`; 24.0 always passes
  `LLVM=1 LLVM_IAS=1` and `CC="ccache clang" LD=ld.lld` (vendor/lineage
  config/BoardConfigKernel.mk + build/tasks/kernel.mk) and no longer reads that variable.
  `KERNEL_LTO := thin` stays (still handled by kernel.mk). No `TARGET_KERNEL_CLANG_VERSION` pin:
  the kernel uses the default prebuilt clang (`LLVM_AOSP_PREBUILTS_VERSION`), as on other 4.19
  devices on lineage-24.0 (r8q/sm8250). Compiling 4.19.325 with that clang was not tested here.
- **`hardware/mediatek`**: upstream `LineageOS/android_hardware_mediatek` `lineage-24.0` is used
  (the mt6781-devs fork is 23.2-only). Device-side changes:
  - Memtrack: `android.hardware.memtrack-service.mediatek-mali` -> `android.hardware.memtrack-service.mediatek`
    (24.0 has one service that includes the ION/DMA-heap/PVR/Mali backends; its Android.bp no
    longer links `libion_mtk` directly). Verified in upstream 24.0.
  - Codec2: upstream 24.0 no longer ships `aidl/codec2`, so `android.hardware.media.c2-mtk-service`
    is built from `device/xiaomi/fleur/codec2/` (from hardware/mediatek 23.2, same service name
    and `android_hardware_mediatek_codec2` soong variable). `libcodec2-hidl-defaults`,
    `libcodec2-aidl-defaults`, `codec2/hidl/1.2/ComponentStore.h` and `crash_dump.policy` all
    still exist in lineage-24.0. `vendor.cpp` starts the HIDL default store in a thread next to
    the AIDL store (same fix as the malachite lineage-24.0 MTK port), because vendor clients still
    call `IComponentStore@1.0/default`. `link_v33_libstagefright_foundation` is no longer set:
    frameworks/av 24.0 moved `libstagefright_foundation` to `media/module/foundation` and does not
    define the `-v33` module.
  - Wi-Fi: upstream 24.0 removed `libwifi-hal-wrapper` and now ships the open-source
    `libwifi-hal-mediatek` HAL instead. Fleur's stock `libwifi-hal-mtk.so` is a pre-Android-14-QPR2
    blob, so the wrapper (4 files, identical to the malachite/yunluo lineage-24.0 MTK ports) is
    carried in `device/xiaomi/fleur/libwifi-hal-wrapper/`, `libwifi-hal-wrapper:64` is installed,
    and `BoardConfig.mk` sets `soong_config_set_bool(mediatek_wifi_hal,use_pre_u_qpr2_struct,true)`.
    `wlan_assistant` still comes from upstream 24.0.
  - Soong namespaces: `hardware/mediatek/libaedv` no longer exists as a namespace in 24.0 and is
    removed from `device.mk` and `extract-files.py`; `hardware/google/pixel` was split, so
    `hardware/google/pixel/{pixelstats,power-libperfmgr,thermal}` and
    `hardware/lineage/interfaces/power-libperfmgr` are added (needed by
    `android.hardware.power-service.pixel-libperfmgr` and hardware/mediatek imports).
  - `fastbootd` is dropped from `PRODUCT_PACKAGES`: vendor/lineage 24.0 adds it in config/common.mk.
- **SELinux**: upstream `device/mediatek/sepolicy_vndr` `lineage-24.0` is used as-is. The fleur
  additions from the mt6781-devs 23.2 fork are in `sepolicy/vendor/` of this tree (c2-mtk-service,
  `libneuron_adapter*.so`, fpsgo for camera, `vendor_mtk_radio_prop` for ccci_mdinit and
  nvram_daemon). Entries that sepolicy_vndr 24.0 now provides were removed from the device tree to
  avoid duplicate `genfscon`/property/service labels: 3 Mali `sysfs_gpu` paths, 2 mt6358 wakeup
  paths, imgsys wakeup, `vendor.dynamic_sensor.`, `ro.vendor.vt.` (now
  `vendor_mtk_vendor_vt_prop`) and the neuralnetworks shim-legacy service label.
- **Blobs (`proprietary-files.txt`, `extract-files.py`)**: Android 17 adds a vendor_available
  platform `libmnl` and a platform `libformatter`, so MediaTek's blobs are renamed
  `libmnl_mtk.so` / `libformatter_mtk.so` (`FIX_SONAME`) and `vendor/bin/mnld` and
  `libcodec2_mtk_vdec/venc.so` are patched with `replace_needed`.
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
