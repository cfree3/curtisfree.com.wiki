## ROMs

* [CyanogenMod](http://www.cyanogenmod.org/)
  * ["Standard" Google Apps](http://goo.im/gapps)
  * [Paranoid Android's Google Apps](http://forum.xda-developers.com/showthread.php?t=2397942)
* Bugless Beast (Great while it lasted; now even the author's website is gone.)
* [Shiny ROM](http://rootzwiki.com/topic/36706-romaosp8914-shiny-rom-ota-like-stock-android-444-ktu84p/) (Verizon, Samsung Galaxy Nexus)
* [Digitalhigh GPE](http://forum.xda-developers.com/showthread.php?t=2716306) (Verizon, HTC One M8)

## Kernels

* [franco.Kernel](http://forum.xda-developers.com/showthread.php?t=1367341)
* [Leankernel](http://forum.xda-developers.com/showthread.php?t=2226290)

## Tips

* [Flashing a ROM on an encrypted Galaxy Nexus](http://forum.xda-developers.com/showpost.php?p=25340449&postcount=39)
* [`adb backup`](http://forum.xda-developers.com/showthread.php?t=1420351)
* Upgrading (without wiping) from a Nexus factory image involves [manually flashing](https://www.reddit.com/r/Nexus5/comments/2phqy7/howto_upgrade_android_using_nexus_factory_images/) [partitions individually](https://www.reddit.com/r/nexus6/comments/2ywu1m/guide_to_flashing_51_factory_image_without_wiping)

## Scripts

### Restore some settings for franco.Kernel after boot

Stick this on the SD card:

```bash
#!/bin/bash
# Run this after rebooting Toro (VZW Galaxy Nexus) with the franco.Kernel.
## See http://forum.xda-developers.com/showpost.php?p=28152737&postcount=2.

# Color Multipliers
## Set to system default.
echo 2000000000 2000000000 2000000000 > /sys/class/misc/colorcontrol/multiplier
echo "[x] Color Multipliers"

# Gamma Control
## No special weighting.
echo 0 0 0 > /sys/class/misc/colorcontrol/v1_offset
echo "[x] Gamma Control"

# Sound High Performance
## Enable it!
echo 1 > /sys/devices/virtual/misc/soundcontrol/highperf_enabled
echo "[x] Sound High Performance"

```

Boot -> open a terminal -> run:

```bash
bash /sdcard/franco_kernel_toro_setup.sh
```
