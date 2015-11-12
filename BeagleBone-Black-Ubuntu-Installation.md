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
Download the desired image from [here](https://rcn-ee.net/rootfs/2015-02-19/microsd/).

The latest Ubuntu image for BeagleBone Black available is [2015-02-19](https://rcn-ee.net/rootfs/2015-02-19/microsd/bone-ubuntu-14.04.2-console-armhf-2015-02-19-2gb.img.xz).

A common web browser (Firefox, Chrome) can be used, or using Linux or MacOS X host PC, command line programs like **wget** and **cURL** can be used:

for _wget_ type in the terminal:

`wget https://rcn-ee.net/rootfs/2015-02-19/microsd/bone-ubuntu-14.04.2-console-armhf-2015-02-19-2gb.img.xz`

or using _cURL_:

`curl -O  https://rcn-ee.net/rootfs/2015-02-19/microsd/bone-ubuntu-14.04.2-console-armhf-2015-02-19-2gb.img.xz`
 
Note: Due to sizing necessities, this download may take 30 minutes or more.
The file you download will have an .img.xz extention. This is a compressed sector-by-sector image of the SD , and must be uncompressed ard.


## SD Installation using a Linux Host

## SD Installation using a MacOS X Host

## SD Installation using a Windows Host