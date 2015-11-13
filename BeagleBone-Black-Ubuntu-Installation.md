Requirements:
* a BeagleBone Black single board computer;
* a 5V power adapter for BeagleBone Black;
* a microSD card of at least 4GB with a microSD-SD card adapter;
* a host PC with Internet connection and one of Linux, MacOS X or Windows operating system.

![Image](https://github.com/mgaggero/beaglebone/wiki/pictures/beaglebone_empty.jpg)

Optional:
* a microSD/SD USB card reader, if the host PC doesn't have one.

![Image](https://github.com/mgaggero/beaglebone/wiki/pictures/microsd_sd_adapter.jpg)


## Getting the Ubuntu image
### Download the latest software image
BeagleBone Black images can be found [here](https://rcn-ee.net/rootfs/2015-02-19/microsd/).

The latest Ubuntu image for BeagleBone Black available is [14.04.2-console](https://rcn-ee.net/rootfs/2015-02-19/microsd/bone-ubuntu-14.04.2-console-armhf-2015-02-19-2gb.img.xz).

It can be used a common web browser like Firefox or Chrome or, from a Linux or MacOS X terminal:

the _wget_ command-line program:

```
wget https://rcn-ee.net/rootfs/2015-02-19/microsd/bone-ubuntu-14.04.2-console-armhf-2015-02-19-2gb.img.xz
```

or _cURL_:

```
curl -O  https://rcn-ee.net/rootfs/2015-02-19/microsd/bone-ubuntu-14.04.2-console-armhf-2015-02-19-2gb.img.xz
```
 
_Notes_: The download may take 30 minutes or more.
The file you download will have an .img.xz extension. This is a compressed sector-by-sector image of the SD.

## SD installation using a Linux Host
In Linux, open the _Terminal_ program and install the utility to uncompress the image:

```
sudo apt-get install xz-utils
```

then download and uncompress the image:
```
wget https://rcn-ee.net/rootfs/2015-02-19/microsd/bone-ubuntu-14.04.2-console-armhf-2015-02-19-2gb.img.xz

unxz bone-ubuntu-14.04.2-console-armhf-2015-02-19-2gb.img.xz
```

Use the the microSD card to SD adapter or a USB adapter to connect the SD card to your computer. Insert the microSD and find out its device name: it should be something like _/dev/sdX_ with _X_ a letter. 
If it is _mounted_, unmount it:

```
sudo unmount /dev/sdX
```

Then deploy the image:

```
sudo dd if=bone-ubuntu-14.04.2-console-armhf-2015-02-19-2gb.img of=/dev/sdaX bs=1m
```

It will take some time. When finished, unplug the microSD from the reader or the adapter.

## SD installation using a MacOS X Host
Supposing to have [_Homebrew_](http://brew.sh/) package manager installed on MacOS X, open the _Terminal_ program and install the utility to uncompress the image:

```
brew install xz
```

then download and uncompress the image:
```
curl -O https://rcn-ee.net/rootfs/2015-02-19/microsd/bone-ubuntu-14.04.2-console-armhf-2015-02-19-2gb.img.xz

unxz bone-ubuntu-14.04.2-console-armhf-2015-02-19-2gb.img.xz
```

Use the the microSD card to SD adapter or a USB adapter to connect the SD card to your computer. In order to find out its device name: 
```
diskutil list
```

to get the current list of devices. The insert your flash media and run diskutils again to determine the device node assigned to your flash media (e.g. /dev/disk2).

Unmount but don't eject the microSD:
```
diskutil unmountDisk /dev/diskN
```
with _N_ a number. Then deploy the image:
```
sudo dd if=bone-ubuntu-14.04.2-console-armhf-2015-02-19-2gb.img of=/dev/rdiskN bs=1m
```

It will take some time. When finished, eject the microSD device:

```
diskutil eject /dev/diskN
```

and unplug from the reader or the adapter.

(_Based on [How to create a bootable USB stick on OS X
](http://www.ubuntu.com/download/desktop/create-a-usb-stick-on-mac-osx)_)

## SD installation using a Windows Host
* Download and install the utility to uncompress the image: [7-zip](http://www.7-zip.org/download.html).
* Download and install the utility to deploy the image to the microSD: [Image Writer for Windows](http://sourceforge.net/projects/win32diskimager/files/latest/download).
* Download the image from [here](https://rcn-ee.net/rootfs/2015-02-19/microsd/bone-ubuntu-14.04.2-console-armhf-2015-02-19-2gb.img.xz).
* Uncompress the image using **7-zip**.
* Deploy the image using **Image Writer**.
It will take some time. When finished, eject the microSD device and unplug from the reader or the adapter.

(_Based on [Getting Started with BeagleBone & BeagleBone Black](http://beagleboard.org/getting-started)_)