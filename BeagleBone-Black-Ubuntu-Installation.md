## BeagleBone Black Ubuntu Installation

    cd ~
    mkdir BeagleBone
    cd BeagleBone
    mkdir rootfs
    mkdir bootfs

    wget https://rcn-ee.net/rootfs/2015-02-19/ubuntu-14.04.2-console-armhf-2015-02-19.tar.xz

Suppose that your microSD device is seen in your host computer as _/dev/sdb_, so we will go to create two partitions in it:
* the **BOOT** partition, '_/dev/sdb1_', a FAT16 partition, bootable, of about 60 MB;
* the **ROOT** partition, '_/dev/sdb2_', a Linux Ext4 partition, as big as possible.

    sudo sfdisk --in-order --Linux --unit M /dev/sdb <<-__EOF__
    ,60,0x0e,*
    ,,0x83
    __EOF__

