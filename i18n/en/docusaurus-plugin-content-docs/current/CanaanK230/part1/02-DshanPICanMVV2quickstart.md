---
sidebar_position: 2
boards: [CanMV_V2]
---
# DshanPI-CanMV V2 quick start

## Hardware requirements {#硬件要求}

### What's in the box {#盒子里包括的内容}

When you purchase a brand new DshanPI-CanMV_V2 kit, the box will contain:

1. DshanPI-CanMV Development Board
2. One USB Type-C data cable

### Additional equipment {#盒子中不包含的内容}

You will also need:

1. MIPI display
2. One MIPI camera

> You also need a working PC with internet access.

## Connect the camera {#连接摄像头}

To use the camera to obtain image data, you may need to purchase a separate camera if you only purchased the DshanPI-CanMV development board separately. The following image shows a guide to connecting the camera to the DshanPI-CanMV development board.

![image-20250329141742541](../../../../../../docs/CanaanK230/part1/${images}/image-20250329141742541.png)

## Connect the display {#连接显示屏}

To use the display to display the images captured by the camera, you may need to purchase a MIPI display if you purchased only the DshanPI-CanMV development board separately. Below is a guide to connecting the MIPI display to the DshanPI-CanMV development board.

![image-20250329142149402](../../../../../../docs/CanaanK230/part1/${images}/image-20250329142149402.png)

## Boot the board for the first time {#开发板首次启动}

 Connect the board to a PC via Type-C cable, you can use the Type-C cable in the DshanPI-CanMV box. The connection guidelines are as follows:

![image-20250627093612460](../../../../../../docs/CanaanK230/part1/${images}/image-20250627093612460.png)

> Note: The dial switch must be set to Boot0 ON and Boot1 OFF; and the power switch must be turned to the Type-C line.

### First boot {#第一次启动}

Power on the board and wait for it to boot. File Explorer should show the `CanMV` drive. Device Manager should also list a USB serial device.

![image-20250329144710055](../../../../../../docs/CanaanK230/part1/${images}/image-20250329144710055.png)



### Download and install the IDE {#下载并安装ide开发工具}

A tool to download IDE from the Canaan developers' community: [Kendryte Developer Center downloads](https://www.kendryte.com/zh/resource?selected=0-2-1)

![image-20250329145733348](../../../../../../docs/CanaanK230/part1/${images}/image-20250329145733348.png)

> if `CANMV IDE K230 for windows ` The tool has updated, please download the latest version!

You will receive a confirmation email when the download is completed. `exe` Installation package, double-click the installation package to install it on your computer. After installation, open the IDE tool `CanMV IDE K230`. Open the IDE to see the following screen.

![image-20250329150817380](../../../../../../docs/CanaanK230/part1/${images}/image-20250329150817380.png)

Click the Connect to Development Board button at the red box in the image above. When the connection is complete, you can see that the launcher button turns green.

![image-20250329150943785](../../../../../../docs/CanaanK230/part1/${images}/image-20250329150943785.png)

Clicking on the serial terminal will show the output of the USB serial device in the device manager, and clicking on the green button in the above figure will run the default printer program as shown below:

![image-20250329151709053](../../../../../../docs/CanaanK230/part1/${images}/image-20250329151709053.png)

MicroPython programming can then be performed under this IDE.



Official routine tutorial: https://www.kendryte.com/k230_canmv/zh/main/zh/example/index.html



## &#91;Extension&#93; Accessing the serial port of the development board {#拓展访问开发板的串口}

Hardware requirements:

- USB to UART serial module
- Type-C Single Serial Port Module
- Type-C to Dual Serial Port Module

Software Notes:

- MicroPython system (default): UART0
- RT-smart system: UART0
- Linux system: UART0
- Rt-smart+Linux dual system: UART0(Linux little core), UART3(Rt-smart big core)

### Access single serial ports with Type-C {#使用type-c访问单串口}

Connect the Type-C data cable to the Type-C serial port module, and the DuPont cable end connects to the USB serial port module. After successful connection, the USB serial port module needs to be connected to a computer, using the computer to access the serial port module, the port rate is 115200.

> Note:
>
> - Connect RX on the USB-C dual-UART module to TX on the USB-to-serial adapter.
> - Connect TX on the USB-C dual-UART module to RX on the USB-to-serial adapter.
> - Connect GND on the USB-C dual-UART module to GND on the USB-to-serial adapter.

The reference wiring diagram is shown as follows:

![image-20260310102312806](../../../../../../docs/CanaanK230/part1/images/image-20260310102312806.png)

The default access to the single serial port is UART0.

Once the connection is complete, access the supporting information `02_开发工具/【Windows】USB串口驱动` Install the serial port driver.

### Access dual serial ports with Type-C {#使用type-c访问双串口}

Connect the Type-C data cable to the Type-C dual serial port module, and the Dupont cable end connects to the USB serial converter module. After successful connection, the USB serial converter module needs to be connected to a computer, using the computer to access the serial port module, port rate is 115200.

> Note:
>
> - Connect RX on the USB-C dual-UART module to TX on the USB-to-serial adapter.
> - Connect TX on the USB-C dual-UART module to RX on the USB-to-serial adapter.
> - Connect GND on the USB-C dual-UART module to GND on the USB-to-serial adapter.

![image-20250627100241144](../../../../../../docs/CanaanK230/part1/${images}/image-20250627100241144.png)

> - MicroPython: only UART0 carries the system console output.
> - RT-Smart: only UART0 carries the system console output.
> - Linux: only UART0 carries the system console output.
> - RT-Smart + Linux: UART0 is the console for Linux on the little core. UART3 is the console for RT-Smart on the big core.

### Access serial ports using Extended Pins {#使用拓展排针访问串口}

The UART0 and UART3 are also hardware-oriented on the extension pin, so you can use the USB to UART serial port to connect the serial port on the extension pin with a Dupont cable. You can see the extension pin part of the hardware diagram, and know the location of UART0 and UART3:

![image-20250627102544058](../../../../../../docs/CanaanK230/part1/${images}/image-20250627102544058.png)

The following shows how to access UART0 by extending the pin:

![image-20250627104141126](../../../../../../docs/CanaanK230/part1/${images}/image-20250627104141126.png)

The actual connection diagram is shown below:
![image-20250627104829720](../../../../../../docs/CanaanK230/part1/${images}/image-20250627104829720.png)

> - MicroPython: only UART0 carries the system console output.
> - RT-Smart: only UART0 carries the system console output.
> - Linux: only UART0 carries the system console output.
> - RT-Smart + Linux: UART0 is the console for Linux on the little core. UART3 is the console for RT-Smart on the big core.

Here is how to access UART3 by expanding the pin:

![image-20250627104348893](../../../../../../docs/CanaanK230/part1/${images}/image-20250627104348893.png)

The actual connection diagram is shown below:

![image-20250627144635760](../../../../../../docs/CanaanK230/part1/${images}/image-20250627144635760.png)

> - MicroPython: only UART0 carries the system console output.
> - RT-Smart: only UART0 carries the system console output.
> - Linux: only UART0 carries the system console output.
> - RT-Smart + Linux: UART0 is the console for Linux on the little core. UART3 is the console for RT-Smart on the big core.
