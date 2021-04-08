# How to upgrade OpenIPC

Currently full automatic system upgrade like [sysupgrade](https://github.com/openwrt/openwrt/blob/master/package/base-files/files/sbin/sysupgrade) in OpenWRT is not supported. Use partial manual update instead.


### Partial manual update

**NB!** _Partial upgrade of U-boot and kernel are recommended only in special cases and should be done with caution._

#### Update u-boot

`flashcp -v openwrt-hi35xx-XXXXX-u-boot.bin boot`

or

`flashcp -v openwrt-hi35xx-XXXXX-u-boot.bin /dev/mtd0`

#### Update kernel

`flashcp -v openwrt-hi35xx-XXXXX-default-uImage kernel`

#### Update rootfs

`flashcp -v openwrt-hi35xx-XXXXX-default-root.squashfs rootfs`