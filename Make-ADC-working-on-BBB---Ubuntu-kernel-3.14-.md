## 0. Upgrade the Kernel and reboot
```
cd /opt/scripts/tools/
sudo ./update_kernel.sh
sudo shutdown -r now
```

## 1. Retrive and compile the default overlay
### 1.1 Retrieve the kernel sources
```
sudo apt-get install linux-headers-$(uname -r)

wget https://github.com/beagleboard/linux/archive/$(uname -r).tar.gz
tar zxvf $(uname -r).tar.gz

cp /usr/src/linux-headers-3.14.47-ti-r71/.config linux-$(uname -r)
```

### 1.2 Install the compiler
```
sudo apt-get install device-tree-compiler
```

### 1.3 Modify the default overlay
The default overlay file _**am335x-boneblack.dts**_ must include the following lines in order to make the **Beaglebone adc** working:
```
&tscadc {
    status = "okay";
    tsc {
        ti,wires = <4>;
        ti,x-plate-resistance = <200>;
        ti,coordinate-readouts = <5>;
        ti,wire-config = <0x00 0x11 0x22 0x33>;
    };

    adc {
        ti,adc-channels = <4 5 6 7>;
    };
};
```

```console
cd linux-$(uname -r)
cp arch/arm/boot/dts/am335x-boneblack{,-adc}.dts

echo "
&tscadc {
    status = \"okay\";
    tsc {
        ti,wires = <4>;
        ti,x-plate-resistance = <200>;
        ti,coordinate-readouts = <5>;
        ti,wire-config = <0x00 0x11 0x22 0x33>;
    };

    adc {
        ti,adc-channels = <4 5 6 7>;
    };
};
" >> arch/arm/boot/dts/am335x-boneblack-adc.dts

make am335x-boneblack-adc.dtb
sudo cp arch/arm/boot/dts/am335x-boneblack-adc.dtb /boot/dtbs/$(uname -r)/
```

## 2. Load the Overlay at boot time
In order to load the overlay at boot time, the _**/boot/uEnv.txt**_ file should contain the line:
```
dtb=am335x-boneblack-adc.dtb
```

```shell
sudo sed -i -e "/dtb=/d" -e "\$adtb=am335x-boneblack-adc.dtb" /boot/uEnv.txt
```

## 3. Load the Kernel modules
```
sudo modprobe ti_am335x_adc 
```

In order to load the '**adc**' module at boot time, append the following line on the file _**/etc/modules**_:
```
ti_am335x_adc
```

## 4. Check the device tree
If the module has been successfully loaded, the directory
```
/sys/bus/iio
```
should exists.

If the overlay has been successfully loaded, the directory
```
/sys/bus/iio/devices/
```
should be non empty.