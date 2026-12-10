---
sidebar_position: 4
---

# Flash the eMMC system image

 **Hardware requirements:**

- DshanPI-CanMV Development Board

- Type-C data cable 

**Software requirements:**

- DshanPI-CanMV development board system image (in the package 03_development board system firmware)
  - 01_MicroPython firmware (suitable for zero-based white, recommended!!

- K230BurningTool flash tool
- Zadig Driver Installation Software

Before you start, download the DshanPI-CanMV development board system image and remember the location of its storage on your computer.



## 1.1 Hardware operations {#11-硬件操作}

 The boot0 and boot1 switches in the diagram below are turned downwards, so that the development board enters SD_CARD mode. Use a Type-C cable to connect the development board and the computer, for power supply to the development board and flash EMMC system using OTG port.

**DshanPI CanMV V2 development board:**

![image-20250421103607845](../../../../../../docs/CanaanK230/part1/${images}/image-20250421103607845.png)

**DshanPI-K230-BTB-EVB evaluation board:**

![image-20250923110934125](../../../../../../docs/CanaanK230/part1/${images}/image-20250923110934125.png)

**DshanPI-AIMaix evaluation board:**

Flash mode can be entered in two ways:

- Hold down FEL and press RST to enter flash mode.
- Before charging, hold down the FEL key and connect the USB power supply to enter flash mode.

![image-20260604180835223](../../../../../../docs/CanaanK230/part1/images/image-20260604180835223.png)

**CANMV-V3 evaluation board:**

Flash mode can be entered in two ways:

- Hold down FEL and press RST to enter flash mode.
- Before charging, hold down the FEL key and connect the USB power supply to enter flash mode.

![image-20260721183547876](../../../../../../docs/CanaanK230/part1/images/image-20260721183547876.png)

## 1.2 Update drivers {#12-更新驱动}

The k230 chip fails to boot from storage media, and checks to see if the USB cable is connected, then it enters USB flash mode. At this point, the device manager on the computer can see the k230 device:

![image-20240724102155532](../../../../../../docs/CanaanK230/part1/${images}/image-20240724102155532.png)

If the following is the case, you need to install the USB driver using zadig-2.8.exe:

![image-20240724102215142](../../../../../../docs/CanaanK230/part1/${images}/image-20240724102215142.png)

Open the Zadig software and do the following:

1. Select **Options**
2. Check to list all devices
3. Select K230 USB Boot Device from the drop-down list
4. Select the K230 device and click Install Driver to install the driver

![image-20240724103141981](../../../../../../docs/CanaanK230/part1/${images}/image-20240724103141981.png)

Wait for the installation to be successful, and after that you can flash normally.

## 1.3 Flash image {#13烧录镜像}

Download the EMMC image and remember its location on your computer. Open the K230BurningTool flash tool and enter `KendryteBurningTool\bin` Under the directory, double-click Open `BurningTool.exe`, as set out below.

> Note: Serial port software and virtual machine must be shut down when using K230BurningTool flash tool to prevent serial port occupation

![image-20240723184723099](../../../../../../docs/CanaanK230/part1/${images}/image-20240723184723099.png)

Open `K230BurningTool` The following interface will be displayed:

![image-20250421103645192](../../../../../../docs/CanaanK230/part1/${images}/image-20250421103645192.png)

Click Open File, select the downloaded system image file. Select and save when finished, the steps are as follows:

![image-20250421103936881](../../../../../../docs/CanaanK230/part1/${images}/image-20250421103936881.png)

After the operation, click **Start flash**

![image-20250421104026020](../../../../../../docs/CanaanK230/part1/${images}/image-20250421104026020.png)

The software will automatically flash the program to the development board, please wait!

> Note: After flashing is completed, you need to click on Finish before clicking on Start flash again.

## 1.4 Starting the development board {#14-启动开发板}

After flashing successfully, you need to set the boot0 on the development board to ON, boot1 to OFF, i.e. boot using EMMC.

**DshanPI CanMV V2 development board:**

![image-20250421104249402](../../../../../../docs/CanaanK230/part1/${images}/image-20250421104249402.png)

**DshanPI-K230-BTB-EVB evaluation board:**

![image-20250923111157515](../../../../../../docs/CanaanK230/part1/${images}/image-20250923111157515.png)

**DshanPI-CanMV V3 development board:**

> Note: For CanMV V3, after flashing is complete, press the RST key.

![image-20260721183744726](../../../../../../docs/CanaanK230/part1/images/image-20260721183744726.png)

After adjusting the settings, press the RST key, and the board will start using flash.

If you flashed the MicroPython firmware, the CanMV device will appear on this computer:

![image-20250421104357079](../../../../../../docs/CanaanK230/part1/${images}/image-20250421104357079.png)

You can also view the print information of serial port Uart0.

![image-20240724141048191](../../../../../../docs/CanaanK230/part1/${images}/image-20240724141048191.png)

·
