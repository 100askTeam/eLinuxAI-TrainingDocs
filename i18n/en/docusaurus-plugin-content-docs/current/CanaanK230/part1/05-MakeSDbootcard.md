---
sidebar_position: 5
exclude_boards: [AIMaix,CanMV_V3]
---
# Create an SD card image

Hardware requirements:

- DshanPI-CanMV Development Board
- microSD card (recommended minimum 8G)
- Type-C data cable 

Software requirements:

- DshanPI-CanMV developer SD card image
- SD card formatting tool: [SD Memory Card Formatter](https://www.sdcard.org/downloads/formatter_4/eula_windows/)
- SD card burning tool: [rufus](https://rufus.ie/zh/)

Before you start, download the DongshanPI-Vision development board SD card image and remember the location of its storage on your computer.

> Before you start, please note: EMMC and SD card do not allow different systems, for example MicroPython system in EMMC, SD does not allow flash Linux system boot, please make sure EMMC and SD are the same system or empty EMMC, otherwise it will cause boot anomaly!!
>
> Remember: only one system can exist on the same hardware!!

## 1. Formatting MicroSD Card {#1格式化microsd卡}

Insert your SD card into your PC via USB port using card reader and format it using SD card formatting tool [SD Memory Card Formatter opens in a new window](https://www.sdcard.org/downloads/formatter_4/eula_windows/) Format your SD card. Click on the red box location in the picture below to start formatting the memory card.

![image-20230721165711205](http://photos.100ask.net/canaan-docs/image-20230721165711205.png)

After clicking on the finish will pop up the prompt box shown below, the prompt warns us that formatting will empty all data in the card, asking us whether to continue, here click `是`

![image-20230721165954580](http://photos.100ask.net/canaan-docs/image-20230721165954580.png)

After the formatting is complete, the following dialog box will pop up, indicating that we have formatted the file system as `FAT32` The SD card is the memory card that is used to store data on your device.

![image-20230721170207480](http://photos.100ask.net/canaan-docs/image-20230721170207480.png)



## 2. Using the Rufus Flash image {#2使用rufus烧录镜像}

 Use Etcher to write DongshanPI-Vision SD card image to your microSD card.

 Download [rufus](https://rufus.ie/zh/) Burn the burning tool and install it. Launch the Etcher application, and after launching the interface is as shown in the following figure:

![image-20240812105615542](../../../../../../docs/CanaanK230/part1/${images}/image-20240812105615542.png)

Click `设备的下拉列表` Click on the red box below and select the inserted SD card, as shown in the figure below.

![QQ_1723431449882](../../../../../../docs/CanaanK230/part1/${images}/QQ_1723431449882.png)

The file manager will pop up and select the DongshanPI-Vision SD card image you just downloaded.

![image-20240812105911850](../../../../../../docs/CanaanK230/part1/${images}/image-20240812105911850.png)

Select the completed session, display the interface below, click on the red box in the image below `开始`。

![image-20240812110031852](../../../../../../docs/CanaanK230/part1/${images}/image-20240812110031852.png)



After clicking Start, a warning will pop up indicating that the data on the SD card will be cleaned, click `确定`。

![image-20240812110154252](../../../../../../docs/CanaanK230/part1/${images}/image-20240812110154252.png)

After clicking OK, you can start flashing the system to the SD card.

![image-20240812110241617](../../../../../../docs/CanaanK230/part1/${images}/image-20240812110241617.png)

After flashing is complete, click Close and eject the SD card from the computer.

![image-20240812110324020](../../../../../../docs/CanaanK230/part1/${images}/image-20240812110324020.png)

## 3. Start the SD card system {#3启动sd卡系统}

 Turn boot0 of the dial switch in the following picture to OFF and boot1 to OFF, so that the development board enters SD card boot mode. Insert the SD card into the card slot of the development board, the steps are as shown in the following picture:

![image-20250421105005687](../../../../../../docs/CanaanK230/part1/${images}/image-20250421105005687.png)

Type-C cables connect the development board and the computer, power the development board and use serial ports to log into the development board console.

