## BeagleBone Black Ubuntu Installation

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
Suppose that your microSD device is seen in your host computer as _/dev/sdb_, so we will go to create two partitions in it:
* the **BOOT** partition, '_/dev/sdb1_', a FAT16 partition, bootable, of about 60 MB;
* the **ROOT** partition, '_/dev/sdb2_', a Linux Ext4 partition, as big as possible.

```
sudo sfdisk --in-order --Linux --unit M /dev/sdb <<-__EOF__
1,60,0x0e,*
,,0x83
__EOF__
```

To verify, type:
```
sudo sfdisk -l -uM /dev/sdb
```
and the output should look like close to this (for a 8GB SD card):
```
Disco /dev/sdb: 1021 cilindri, 245 testine, 62 settori/traccia
Unità = mebibyte da 1048576 byte, blocchi da 1024 byte, contando da 0

   Device Boot Start   End    MiB    #blocks   Id  System
/dev/sdb1   *     1     60     60      61440    e  W95 FAT16 (LBA)
/dev/sdb2        61   7579   7519    7699456   83  Linux
/dev/sdb3         0      -      0          0    0  Vuoto
/dev/sdb4         0      -      0          0    0  Vuoto
```
Another way to create the partitions is to use the more friendly **fdisk** or **cfdisk**; see [1](#armhf).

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
sudo mount /dev/sdb1 boot/
sudo mount /dev/sdb2 root/
```

```
unxz bone-ubuntu-14.04.2-console-armhf-2015-02-19-2gb.img.xz
sudo kpartx -a bone-ubuntu-14.04.2-console-armhf-2015-02-19-2gb.img
sudo mount -o ro /dev/mapper/loop0p1 mnt/

sudo rsync --exclude boot/ -avz mnt/ root/
sudo rsync -avz mnt/boot/ boot/
sudo mkdir root/boot

sudo umount /dev/sdb1
sudo umount /dev/sdb2

sudo dd if=mnt/opt/backup/uboot/MLO of=/dev/sdb count=1 seek=1 conv=notrunc bs=128k
sudo dd if=mnt/opt/backup/uboot/u-boot.img of=/dev/sdb count=2 seek=1 conv=notrunc bs=384k

sudo umount /dev/mapper/loop0p1
sudo kpartx -d bone-ubuntu-14.04.2-console-armhf-2015-02-19-2gb.img

```
<a name='armhf'></a>[1] [BeagleBone Black microSD Card Installation](http://www.armhf.com/boards/beaglebone-black/bbb-sd-install/)

<a name='dd_mount'></a>[2] [Mount sd-card image (created using dd)](http://askubuntu.com/questions/445979/mount-sd-card-image-created-using-dd)