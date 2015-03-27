## BeagleBone Black Ubuntu Installation

```
cd ~
mkdir BeagleBone
cd BeagleBone
mkdir rootfs
mkdir bootfs

wget https://rcn-ee.net/rootfs/2015-02-19/ubuntu-14.04.2-console-armhf-2015-02-19.tar.xz
```

Suppose that your microSD device is seen in your host computer as _/dev/sdb_, so we will go to create two partitions in it:
* the **BOOT** partition, '_/dev/sdb1_', a FAT16 partition, bootable, of about 60 MB;
* the **ROOT** partition, '_/dev/sdb2_', a Linux Ext4 partition, as big as possible.

```
sudo sfdisk --in-order --Linux --unit M /dev/sdb <<-__EOF__
,60,0x0e,*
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
/dev/sdb1   *     0+    59     60-     61439+   e  W95 FAT16 (LBA)
/dev/sdb2        60   7579   7520    7700480   83  Linux
/dev/sdb3         0      -      0          0    0  Empty
/dev/sdb4         0      -      0          0    0  Empty
```
Another way to create the partitions is to use the more friendly **fdisk** or **cfdisk**; see [1](#armhf).

```
sudo mkfs.vfat /dev/sdb1
sudo mkfs.ext4 /dev/sdb2
```

```
sudo dosfslabel /dev/sdb1 BOOT
sudo e2label /dev/sdb2 ROOT
```

<a id="armhf"></a> ArmHf: [BeagleBone Black microSD Card Installation](http://www.armhf.com/boards/beaglebone-black/bbb-sd-install/)