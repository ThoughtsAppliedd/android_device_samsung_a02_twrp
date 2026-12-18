# TWRP device tree draft: Samsung Galaxy A02 (SM-A022F, MT6739)

Generated from the real device: getprop, kernel.config, lpdump, fstab, by-name, fb0, and the
stock recovery.img (A022FXXS3BWH1, Android 11). UNTESTED. Expect to iterate on the first boot.

## Facts this tree is built on
- 32-bit kernel (ARM 4.14.186) + 32-bit userspace (armeabi-v7a, cortex-a53). Not arm64.
- Android 11, non-A/B, dynamic partitions: super = 4,068,474,880 bytes, group "main" = 4,064,280,576.
- recovery partition = 25,165,824 bytes. Stock image uses 21,316,112 + AVB footer.
- boot header v2, page 2048, base 0x40000000. dtb (1 entry) + recovery dtbo (3 entries) are in prebuilt/.
- Kernel supports gzip ramdisk only.
- Display = MTK fbdev, 720x1600 visible, stride 2944 (padded rows) -> LINELENGTH flag.
- USB = musb-hdrc + configfs; stock recovery writes /sys/class/udc/musb-hdrc/device/cmode = 2.
- vbmeta already has flags = 3 (verification + hashtree disabled).

## Build (twrp-11 minimal manifest)
    mkdir -p device/samsung && cp -r <this folder> device/samsung/a02
    source build/envsetup.sh && lunch twrp_a02-eng && mka recoveryimage

## Things most likely to need tuning on first boot
1. TARGET_RECOVERY_PIXEL_FORMAT: try RGBX_8888, then BGRA_8888, then RGB_565 (wrong colours = wrong format).
2. USB: if the PC sees nothing, check `lsusb` while recovery is up; compare with stock recovery behaviour.
3. Ramdisk size: ~14 MB is available for the ramdisk after kernel + dtb + dtbo.
4. /data decryption is off on purpose.
