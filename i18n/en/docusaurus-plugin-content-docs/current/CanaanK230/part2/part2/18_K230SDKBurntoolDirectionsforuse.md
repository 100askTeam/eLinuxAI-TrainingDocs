---
sidebar_position: 18
---

# K230 SDK Burntool user guide

## 1. Use of K230 flash tool {#1-k230烧录工具的用途}

1. For devices with SD card storage, users can remove the SD card flash image. But for devices with SD card storage, the flash image is not available.emmc/nand/norDevice, the user cannot do this, so the K230 provides a mechanism via USB flash.
2. The K230 chip provides 768bytes of space for the user to use. It can store MAC addresses that need to be permanently bound to the product information. By the way, note that the k230 chip is the only chip with random, not need to use otp to store chip information.
3. The K230 flashing tool v3 has been supported for burningSD/emmc/nand/nor/otpSupport for partitioning flash, support for reading data from storage media.

## 2. How K230 flashing tool is used {#2-k230烧录工具如何使用}

The k230 chip fails to power from the storage media, and checks to connect the USB cable, then enters USB flash mode.

You can see the k230 device on the computer

![k230_usb_boot_device](../../../../../../../docs/CanaanK230/part2/part2/${images}/k230_usb_boot_device.png)

If this is the case below, zadig-2.8.exe will be required to install usb driver

![k230_usb_boot_device_driver](../../../../../../../docs/CanaanK230/part2/part2/${images}/k230_usb_boot_device_driver.png)

![zadig](../../../../../../../docs/CanaanK230/part2/part2/${images}/zadig.png)

Download the k230_burntool package and open the software

![interface_disc](../../../../../../../docs/CanaanK230/part2/part2/${images}/interface_disc.png)

The first action is the loader.bin selection, which can be done by opening a file and selecting the loader.bin used for the device (the package contains package_canmvpi package_evb package_canmvzero and so on). loader.bin is required, so the first line is excluded from editing permissions except for file selection, to avoid the user's difficulty in choosing.

**1** In the first column, select whether to write, and leave it unchecked if you only need to read data from the device storage media.

**2** The second column, choose whether to read, if you only need to write data to the device storage media, do not check. Read data save file name "file path + target name", such as fn_ug_u-boot.bin.uboot_a

**3** , third column, target address, , initial partition address of storage media, flash or non-flashsd/emmcAll of them are in the same category.sd/emmcFirmware partitioning, in relation toK230_sdk/board/common/gen_image_cfg/genimage-sdcard.cfg Relevant.

**4**, column 4, target size.sd/emmc/norflash, if this is empty, the software uses the actual size of the file. For nand, because of the bad block skip mechanism, the user must specify a partition size.

**5** Except for the loader on the first line, which is fixed, other partitions can be entered arbitrarily as long as they are not duplicated.

**6** The path to the flash partition file is the path to the flash partition file.

**7** Open the file. Select the flash partition file

**8** Target equipment selection,SDIO0/SDIO1It can be used with SD cards and EMC.NOR/NANDIt can be spi0, or it can bespi1/spi2

**9** After the previous option is configured and the k230 chip is in usb flash mode, click to start flash.

## 3. K230 USB flash mechanism {#3-k230-usb-烧录机制}

![k230_dfu](../../../../../../../docs/CanaanK230/part2/part2/${images}/k230_dfu.png)

The USB flash function of K230 is implemented in the bootrom. When bootrom boot failed, it jumps to USB flash mode. For example, the device uses SD card as storage medium, one solution is to switch to another media boot via bootio, so K230 boot failed to enter USB flash mode. Another solution is to remove the SD card, so K230 boot failed to enter USB flash mode. Foremmc/nand/norThe first option is the only one possible.

ROMs simply provide the functionality of USB downloading data to SRAM and allowing CPU execution. Read-write drives specifically for storage media are implemented by loader.bin.

Different devices have different DDR training, and storage media options may differ, so different devices will correspond to their own loader.bin.

## 4. How K230 flashing tool loader.bin was developed {#4-k230-烧录工具loaderbin如何开发}

The source code of the loader.bin is included in sdk1.5's uboot. The following devices are supported. Customer-designed devices can be modified using these configuration files.

```
k230_canmv_burntool_defconfig
k230d_canmv_burntool_defconfig
k230_evb_burntool_defconfig
```



Implementation compilation

```
cd uboot
export ARCH=riscv
export CROSS_COMPILE=riscv64-unknown-linux-gnu-
make k230_canmv_burntool_defconfig O=out
make -C out -j
```



The u-boot.bin is the loader.bin