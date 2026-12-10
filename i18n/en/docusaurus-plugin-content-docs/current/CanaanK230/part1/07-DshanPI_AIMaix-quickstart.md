---
sidebar_position: 3
boards: [AIMaix]
---
# DshanPI-AIMaix quick start

## Hardware requirements {#硬件要求}

### What's in the box {#盒子里包括的内容}

When you buy a brand new DshanPI-AIMaix kit, the box will contain:

1. DshanPI-AIMaix Development Board
2. One USB Type-C data cable

### Additional equipment {#盒子中不包含的内容}

You will also need:

1. MIPI display
2. One MIPI camera

> You also need a working PC with internet access.

## Connect the camera {#连接摄像头}

To use the camera to obtain image data, you may need to purchase a separate camera if you only purchased the DshanPI-AIMaix development board separately. The following image shows a guide to connecting the camera to the DshanPI-AIMaix development board.

![image-20260601150413724](../../../../../../docs/CanaanK230/part1/images/image-20260601150413724.png)

1. Gently turn up the cap of the FPC connector at the arrow in Figure 1 as shown in Figure 1.
2. Effect of black cover protruding from FPC connector, as shown in Figure 2.
3. Gently connect the camera wires to the FPC connector as shown in Figure 3. Note: The wires at the arrow are connected with the blue face up and the metal face down.
4. Press the FPC connector cover in Figure 4, arrow, gently to connect the camera to the development board. Note: Do not forcefully pull the camera wiring afterwards, as this may damage the wiring and prevent repair.

## Connect the display {#连接显示屏}

To use the display to display the images captured by the camera, if you purchased only the DshanPI-AIMaix development board separately, you may need to purchase a MIPI display separately. Below is a guide to connecting the MIPI display to the DshanPI-AIMaix development board.

![image-20260601150931328](../../../../../../docs/CanaanK230/part1/images/image-20260601150931328.png)

1. Gently turn up the cap of the FPC connector at the arrow in Figure 1 as shown in Figure 1.
2. Effect of black cover protruding from FPC connector, as shown in Figure 2.
3. Gently connect the display wiring to the FPC connector as shown in Figure 3. Note: The wiring connection at the arrow is with the blue face up and the metal face down.
4. Press the FPC connector cover in Figure 4, arrow, gently to connect the display to the development board. Note: Do not forcefully pull the camera wiring afterwards, as it can damage the wiring and cannot be repaired.

## Boot the board for the first time {#开发板首次启动}

Connect the board to a PC via Type-C cable, you can use the Type-C cable in the DshanPI-AIMaix box. The connection guide is as follows:

![image-20260601151209198](../../../../../../docs/CanaanK230/part1/images/image-20260601151209198.png)



### First boot {#第一次启动}

Power on the board and wait for it to boot. File Explorer should show the `CanMV` drive. Device Manager should also list a USB serial device.

![image-20250329144710055](../../../../../../docs/CanaanK230/part1/images/image-20250329144710055-1780298137954-1.png)

### Download and install the IDE {#下载并安装ide开发工具}

 Download the IDE development tools from the Garan Developer Community: [Kendryte Developer Center downloads](https://www.kendryte.com/zh/resource?selected=0-2-1)

![image-20260601151654483](../../../../../../docs/CanaanK230/part1/images/image-20260601151654483.png)

> if `CANMV IDE K230 for windows ` The tool has updated, please download the latest version!

 After the download is completed, you will receive `exe` Installation package, double-click the installation package to install it on your computer. After installation, open the IDE tool `CanMV IDE K230`. Open the IDE to see the following screen.

![image-20260601151758260](../../../../../../docs/CanaanK230/part1/images/image-20260601151758260.png)

Click the Connect to Development Board button at the red box in the image above. When the connection is complete, you can see that the launcher button turns green.

![image-20260601151803723](../../../../../../docs/CanaanK230/part1/images/image-20260601151803723.png)

Clicking on the serial terminal will show the output of the USB serial device in the device manager, and clicking on the green button in the above figure will run the default printer program as shown below:

![image-20260601151810770](../../../../../../docs/CanaanK230/part1/images/image-20260601151810770.png)

MicroPython programming can then be performed under this IDE.

Official routine tutorial: https://www.kendryte.com/k230_canmv/zh/main/zh/example/index.html



### Follow-up examples of operation {#运行后续示例}

In CANMV IDE K230, select `文件` Down. `新建文件` You can fill in the following arbitrary sample code in the new file.

![image-20260601151837349](../../../../../../docs/CanaanK230/part1/images/image-20260601151837349.png)

For example: copy the code into `新建文件` After that, click on the green button in the red box of the image below to start.

![image-20260601151843469](../../../../../../docs/CanaanK230/part1/images/image-20260601151843469.png)

## &#91;Extension&#93; Accessing the serial port of the development board {#拓展访问开发板的串口}

Hardware requirements:

- USB to UART serial module
- Type-C to Dual Serial Port Module

Software Notes:

- MicroPython system (default): UART0
- RT-smart system: UART0
- Linux system: UART0
- Rt-smart+Linux dual system: UART0(Linux little core), UART3(Rt-smart big core)

### Type-C access to UART0 serial port {#使用type-c访问uart0串口}

Connect the Type-C data cable to the Type-C serial port module, and the DuPont cable end connects to the USB serial port module. After successful connection, the USB serial port module needs to be connected to a computer, using the computer to access the serial port module, the port rate is 115200.

> Note:
>
> - Connect RX on the USB-C dual-UART module to TX on the USB-to-serial adapter.
> - Connect TX on the USB-C dual-UART module to RX on the USB-to-serial adapter.
> - Connect GND on the USB-C dual-UART module to GND on the USB-to-serial adapter.

The reference wiring diagram is shown as follows:

![image-20260601152249396](../../../../../../docs/CanaanK230/part1/images/image-20260601152249396.png)

The single serial port is UART0 by default. For DshanPI-AIMaix, you only need to load Type-C port on the Type-C dual serial module board.

![image-20260601152302170](../../../../../../docs/CanaanK230/part1/images/image-20260601152302170.png)

Once the connection is complete, access the supporting information `02_开发工具/【Windows】USB串口驱动` Install the serial port driver.

### Access UART0 serial port with expansion pin {#使用拓展引脚访问uart0串口}

The UART3 is also pointed to the extension pin by the hardware, so you can use the USB to UART serial port to connect to the serial port on the extension pin. You can see the extension pin in the hardware diagram and know the location of UART3:

![image-20260601181400888](../../../../../../docs/CanaanK230/part1/images/image-20260601181400888.png)
