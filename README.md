Tested and working TWRP 11 device tree for the **Samsung Galaxy A02 (`SM-A022F`)**, verified on firmware `A022FXXS3BWH1` (Android 11, Binary 3 / S3).

## Device Specifications
- **SoC:** MediaTek MT6739 (32-bit `armeabi-v7a`, Linux 4.14.186)
- **Display:** 720x1600 MTK `fbdev` (stride 2944, `RECOVERY_GRAPHICS_USE_LINELENGTH := true`)
- **Partition Layout:** Non-A/B, dynamic partitions (`super`), 24 MiB `recovery` partition (`25,165,824` bytes)
- **Boot Header:** v2, page size 2048, base `0x40000000`, gzip ramdisk + DTB + recovery DTBO

## Working Features
- Display & steady backlight
- Touchscreen (`NVT-ts`)
- Permissive SELinux (requires kernel built with `CONFIG_SECURITY_SELINUX_BOOTPARAM_VALUE=1` and `sel_write_enforce` permissive patch)
- USB ConfigFS (`musb-hdrc`): persistent ADB, MTP (`mtp.gs0`), and userspace `fastbootd`
- Dynamic partition mapping (`system`, `vendor`, `product`, `odm`), backups, and `.img`/`.zip` flashing

## Known Limitations
- **Encrypted `/data` decryption is disabled:** Samsung's TEEGRIS Keymaster blocks FBE key release once `vbmeta` verification is disabled. Use microSD, `adb sideload`, or disable force-encryption via a Samsung Android 11 multidisabler + **Wipe -> Format Data** (keep `/data` as `f2fs`).

## Build Instructions
```bash
source build/envsetup.sh
lunch twrp_a02-eng
mka recoveryimage
