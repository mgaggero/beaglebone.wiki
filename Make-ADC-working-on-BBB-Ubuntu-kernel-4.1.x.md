This tutorial is based on Matthew McNeely's page [Enabling ADC (AIN0 - AIN6) on BBB for newer Linux kernels that do not support device tree overlays](https://gist.github.com/matthewmcneely/bf44655c74096ff96475).

### 1. Download Robert C Nelson's dtb-rebuilder
```
git clone https://github.com/RobertCNelson/dtb-rebuilder.git
cd dtb-rebuilder/
git checkout 3.19.x
```

### 2. To the am335x-boneblack.dts file, add the neccesary ADC definitions
```
vi src/arm/am335x-boneblack.dts
```
The content should look like as follows:
```
/*
 * Copyright (C) 2012 Texas Instruments Incorporated - http://www.ti.com/
 *
 * This program is free software; you can redistribute it and/or modify
 * it under the terms of the GNU General Public License version 2 as
 * published by the Free Software Foundation.
 */
/dts-v1/;

#include "am33xx.dtsi"
#include "am335x-bone-common.dtsi"

/ {
        model = "TI AM335x BeagleBone Black";
        compatible = "ti,am335x-bone-black", "ti,am335x-bone", "ti,am33xx";
};

&ldo3_reg {
        regulator-min-microvolt = <1800000>;
        regulator-max-microvolt = <1800000>;
        regulator-always-on;
};

&mmc1 {
        vmmc-supply = <&vmmcsd_fixed>;
};

&mmc2 {
        vmmc-supply = <&vmmcsd_fixed>;
        pinctrl-names = "default";
        pinctrl-0 = <&emmc_pins>;
        bus-width = <8>;
        status = "okay";
};

&am33xx_pinmux {
        nxp_hdmi_bonelt_pins: nxp_hdmi_bonelt_pins {
                pinctrl-single,pins = <
                        0x1b0 0x03      /* xdma_event_intr0, OMAP_MUX_MODE3 | AM33XX_PIN_OUTPUT */
                        0xa0 0x08       /* lcd_data0.lcd_data0, OMAP_MUX_MODE0 | AM33XX_PIN_OUTPUT | AM33XX_PULL_DISA */
                        0xa4 0x08       /* lcd_data1.lcd_data1, OMAP_MUX_MODE0 | AM33XX_PIN_OUTPUT | AM33XX_PULL_DISA */
                        0xa8 0x08       /* lcd_data2.lcd_data2, OMAP_MUX_MODE0 | AM33XX_PIN_OUTPUT | AM33XX_PULL_DISA */
                        0xac 0x08       /* lcd_data3.lcd_data3, OMAP_MUX_MODE0 | AM33XX_PIN_OUTPUT | AM33XX_PULL_DISA */
                        0xb0 0x08       /* lcd_data4.lcd_data4, OMAP_MUX_MODE0 | AM33XX_PIN_OUTPUT | AM33XX_PULL_DISA */
                        0xb4 0x08       /* lcd_data5.lcd_data5, OMAP_MUX_MODE0 | AM33XX_PIN_OUTPUT | AM33XX_PULL_DISA */
                        0xb8 0x08       /* lcd_data6.lcd_data6, OMAP_MUX_MODE0 | AM33XX_PIN_OUTPUT | AM33XX_PULL_DISA */
                        0xbc 0x08       /* lcd_data7.lcd_data7, OMAP_MUX_MODE0 | AM33XX_PIN_OUTPUT | AM33XX_PULL_DISA */
                        0xc0 0x08       /* lcd_data8.lcd_data8, OMAP_MUX_MODE0 | AM33XX_PIN_OUTPUT | AM33XX_PULL_DISA */
                        0xc4 0x08       /* lcd_data9.lcd_data9, OMAP_MUX_MODE0 | AM33XX_PIN_OUTPUT | AM33XX_PULL_DISA */
                        0xc8 0x08       /* lcd_data10.lcd_data10, OMAP_MUX_MODE0 | AM33XX_PIN_OUTPUT | AM33XX_PULL_DISA */
                        0xcc 0x08       /* lcd_data11.lcd_data11, OMAP_MUX_MODE0 | AM33XX_PIN_OUTPUT | AM33XX_PULL_DISA */
                        0xd0 0x08       /* lcd_data12.lcd_data12, OMAP_MUX_MODE0 | AM33XX_PIN_OUTPUT | AM33XX_PULL_DISA */
                        0xd4 0x08       /* lcd_data13.lcd_data13, OMAP_MUX_MODE0 | AM33XX_PIN_OUTPUT | AM33XX_PULL_DISA */
                        0xd8 0x08       /* lcd_data14.lcd_data14, OMAP_MUX_MODE0 | AM33XX_PIN_OUTPUT | AM33XX_PULL_DISA */
                        0xdc 0x08       /* lcd_data15.lcd_data15, OMAP_MUX_MODE0 | AM33XX_PIN_OUTPUT | AM33XX_PULL_DISA */
                        0xe0 0x00       /* lcd_vsync.lcd_vsync, OMAP_MUX_MODE0 | AM33XX_PIN_OUTPUT */
                        0xe4 0x00       /* lcd_hsync.lcd_hsync, OMAP_MUX_MODE0 | AM33XX_PIN_OUTPUT */
                        0xe8 0x00       /* lcd_pclk.lcd_pclk, OMAP_MUX_MODE0 | AM33XX_PIN_OUTPUT */
                        0xec 0x00       /* lcd_ac_bias_en.lcd_ac_bias_en, OMAP_MUX_MODE0 | AM33XX_PIN_OUTPUT */
                >;
        };
        nxp_hdmi_bonelt_off_pins: nxp_hdmi_bonelt_off_pins {
                pinctrl-single,pins = <
                        0x1b0 0x03      /* xdma_event_intr0, OMAP_MUX_MODE3 | AM33XX_PIN_OUTPUT */
                >;
        };

        mcasp0_pins: mcasp0_pins {
                pinctrl-single,pins = <
                        0x1ac (PIN_INPUT_PULLUP | MUX_MODE0)    /* mcasp0_ahclkx.mcasp0_ahclkx */
                        0x19c (PIN_OUTPUT_PULLDOWN | MUX_MODE2) /* mcasp0_ahclkr.mcasp0_axr2 */
                        0x194 (PIN_OUTPUT_PULLUP | MUX_MODE0)   /* mcasp0_fsx.mcasp0_fsx */
                        0x190 (PIN_OUTPUT_PULLDOWN | MUX_MODE0) /* mcasp0_aclkx.mcasp0_aclkx */
                        0x06c (PIN_OUTPUT_PULLDOWN | MUX_MODE7) /* gpmc_a11.GPIO1_27 */
                >;
        };

        mcasp0_pins_sleep: mcasp0_pins_sleep {
                pinctrl-single,pins = <
                        0x1ac (PIN_INPUT_PULLDOWN | MUX_MODE7)  /* mcasp0_ahclkx.mcasp0_ahclkx */
                        0x19c (PIN_INPUT_PULLDOWN | MUX_MODE7) /* mcasp0_ahclkr.mcasp0_axr2 */
                        0x194 (PIN_INPUT_PULLDOWN | MUX_MODE7)  /* mcasp0_fsx.mcasp0_fsx */
                        0x190 (PIN_INPUT_PULLDOWN | MUX_MODE7)  /* mcasp0_aclkx.mcasp0_aclkx */
                        0x06c (PIN_INPUT_PULLDOWN | MUX_MODE7)  /* gpmc_a11.GPIO1_27 */
                >;
        };
};

&lcdc {
        status = "okay";
};

&mcasp0 {
        pinctrl-names = "default", "sleep";
        pinctrl-0 = <&mcasp0_pins>;
        pinctrl-1 = <&mcasp0_pins_sleep>;
        status = "okay";
        op-mode = <0>;  /* MCASP_IIS_MODE */
        tdm-slots = <2>;
        serial-dir = <  /* 0: INACTIVE, 1: TX, 2: RX */
                        0 0 1 0
                >;
        tx-num-evt = <1>;
        rx-num-evt = <1>;
};

/ {
        hdmi {
                compatible = "ti,tilcdc,slave";
                i2c = <&i2c0>;
                pinctrl-names = "default", "off";
                pinctrl-0 = <&nxp_hdmi_bonelt_pins>;
                pinctrl-1 = <&nxp_hdmi_bonelt_off_pins>;
                status = "okay";
        };

        clk_mcasp0_fixed: clk_mcasp0_fixed {
              #clock-cells = <0>;
              compatible = "fixed-clock";
              clock-frequency = <24576000>;
        };

        clk_mcasp0: clk_mcasp0 {
              #clock-cells = <0>;
              compatible = "gpio-gate-clock";
              clocks = <&clk_mcasp0_fixed>;
              enable-gpios = <&gpio1 27 0>; /* BeagleBone Black Clk enable on GPIO1_27 */
        };

        hdmi_audio: hdmi_audio@0 {
               compatible = "linux,hdmi-audio";
               status = "okay";
        };

        sound {
                compatible = "ti,beaglebone-black-audio";
                ti,model = "TI BeagleBone Black";
                ti,audio-codec = <&hdmi_audio>;
                ti,mcasp-controller = <&mcasp0>;
                ti,audio-routing =
                        "HDMI Out",     "TX";
                clocks = <&clk_mcasp0>;
                clock-names = "mclk";
        };
};

&tscadc {
    status = "okay";
};

&am335x_adc {
    ti,adc-channels = <0 1 2 3 4 5 6 7>;
};
```

### 3. Build and install the new dtb (make up a back up first)
```
make all
sudo cp /boot/dtbs/$(uname -r)/am335x-boneblack.dtb /boot/dtbs/$(uname -r)/am335x-boneblack.dtb.bak
sudo cp src/arm/am335x-boneblack.dtb /boot/dtbs/$(uname -r)/
```

### 4. Reboot

Once rebooted, listing of /sys/bus/iio should resemble this:

```
cd /sys/bus/iio/devices/iio\:device0
ls -l
```
```
total 0
drwxr-xr-x 2 root root    0 Mar 24 14:40 buffer
-r--r--r-- 1 root root 4096 Mar 24 14:40 dev
-rw-r--r-- 1 root root 4096 Mar 24 14:40 in_voltage0_raw
-rw-r--r-- 1 root root 4096 Mar 24 14:40 in_voltage1_raw
-rw-r--r-- 1 root root 4096 Mar 24 14:40 in_voltage2_raw
-rw-r--r-- 1 root root 4096 Mar 24 14:40 in_voltage3_raw
-rw-r--r-- 1 root root 4096 Mar 24 14:40 in_voltage4_raw
-rw-r--r-- 1 root root 4096 Mar 24 14:40 in_voltage5_raw
-rw-r--r-- 1 root root 4096 Mar 24 14:40 in_voltage6_raw
-rw-r--r-- 1 root root 4096 Mar 24 14:40 in_voltage7_raw
-r--r--r-- 1 root root 4096 Mar 24 14:40 name
drwxr-xr-x 2 root root    0 Mar 24 14:40 power
drwxr-xr-x 2 root root    0 Mar 24 14:40 scan_elements
lrwxrwxrwx 1 root root    0 Mar 24 14:40 subsystem -> ../../../../../../bus/iio
-rw-r--r-- 1 root root 4096 Mar 24 13:41 uevent
```