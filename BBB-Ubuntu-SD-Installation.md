## BeagleBone Black SD Ubuntu Installation

### Preparation
```
cd ~
mkdir BeagleBone
cd BeagleBone
mkdir rootfs
mkdir bootfs
mkdir mnt

wget https://rcn-ee.net/rootfs/2015-02-19/microsd/bone-ubuntu-14.04.2-console-armhf-2015-02-19-2gb.img.xz
```

### Partitioning
Suppose that your microSD device is seen in your host computer as _/dev/sdb_, so we will go to create two partitions in it. First of all, erase the MicroSD Boot Sector:
```
sudo dd if=/dev/zero of=/dev/sdb bs=1M count=10
```
then create two partitions [\[1\]](#uboot_part)[\[4\]](#bbb_boot_proc):
* the **BOOT** partition, '_/dev/sdb1_', a FAT16 partition, bootable, of about 60 MB;
* the **ROOT** partition, '_/dev/sdb2_', a Linux Ext4 partition, as big as possible.
with the commands
```
sudo sfdisk --in-order --Linux --unit M /dev/sdb <<-__EOF__
,100,0x0e,*
,,0x83
__EOF__
```

To verify, type:
```
sudo sfdisk -l -uM /dev/sdb
```
and the output should look like close to this (for a 8GB SD card):
```
Disk /dev/sdb: 1021 cylinders, 245 heads, 62 sectors/track
Units = mebibytes of 1048576 bytes, blocks of 1024 bytes, counting from 0

   Device Boot Start   End    MiB    #blocks   Id  System
/dev/sdb1   *     0+    99    100-    102399+   e  W95 FAT16 (LBA)
/dev/sdb2       100   7579   7480    7659520   83  Linux
/dev/sdb3         0      -      0          0    0  Empty
/dev/sdb4         0      -      0          0    0  Empty
```
Another way to create the partitions is to use the more friendly **fdisk** or **cfdisk**; see [\[2\]](#armhf).

Then, create the two filesystems:
```
sudo mkfs.vfat /dev/sdb1
sudo mkfs.ext4 /dev/sdb2
```

Optionally, we can label the partitions:
```
sudo dosfslabel /dev/sdb1 BOOT
sudo e2label /dev/sdb2 ROOT
```
### Filesystems population

```
sudo mount /dev/sdb1 bootfs/
sudo mount /dev/sdb2 rootfs/
```

Uncompress and _loop mount_ the image file [\[3\]](#dd_mount)
```
unxz bone-ubuntu-14.04.2-console-armhf-2015-02-19-2gb.img.xz
sudo kpartx -a bone-ubuntu-14.04.2-console-armhf-2015-02-19-2gb.img
sudo mount -o ro /dev/mapper/loop0p1 mnt/
```

copy the root filesystem and the boot loaders MLO and UBoot:
```
sudo rsync -avz mnt/ rootfs/
sudo cp mnt/opt/backup/uboot/MLO bootfs/
sudo cp mnt/opt/backup/uboot/u-boot.img bootfs/
sudo cp mnt/boot/uEnv.txt bootfs/

sudo umount /dev/sdb1
sudo umount /dev/sdb2

sudo umount /dev/mapper/loop0p1
sudo kpartx -d bone-ubuntu-14.04.2-console-armhf-2015-02-19-2gb.img
```

### References
<a name='uboot_part'></a>[1] [Beagleboard:U-boot partitioning layout 2.0](http://elinux.org/Beagleboard:U-boot_partitioning_layout_2.0#uEnv.txt_Boot_Partition_.2FuEnv.txt)  
<a name='armhf'></a>[2] [BeagleBone Black microSD Card Installation](http://www.armhf.com/boards/beaglebone-black/bbb-sd-install/)  
<a name='dd_mount'></a>[3] [Mount sd-card image (created using dd)](http://askubuntu.com/questions/445979/mount-sd-card-image-created-using-dd)  
<a name='bbb_boot_proc'></a>[4] [Beaglebone Black (BBB) Boot Process](http://dumb-looks-free.blogspot.it/2014/05/beaglebone-black-bbb-boot-process.html)  