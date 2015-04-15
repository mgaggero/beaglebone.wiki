## BBB Boot Loader eMMC Installation

Suppose that:
* the new Boot Loader files _MLO_ and _u-boot.img_ are on the _/boot/uboot/_ directory;
* the eMMC is _/dev/mmcblk1_.

```
dd if=/boot/uboot/MLO of=/dev/mmcblk1 count=1 seek=1 conv=notrunc bs=128k
dd if=/boot/uboot/u-boot.img of=/dev/mmcblk1 count=2 seek=1 conv=notrunc bs=384k
```
### References
<a name='uboot_part'></a>[1] [Beagleboard:U-boot partitioning layout 2.0](http://elinux.org/Beagleboard:U-boot_partitioning_layout_2.0#uEnv.txt_Boot_Partition_.2FuEnv.txt)