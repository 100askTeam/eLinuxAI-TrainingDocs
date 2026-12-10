---
sidebar_position: 3
boards: [CanMV_EVB]
---
# DshanPI-K230 BTB EVB quick start

## Hardware requirements {#硬件要求}

### What's in the box {#盒子里包括的内容}

When you purchase a brand new DshanPI-K230_BTB_EVB_V1 kit, the box will contain:

1. DshanPI-K230_BTB_EVB Development Board
2. One USB Type-C data cable

### Additional equipment {#盒子中不包含的内容}

You will also need:

1. MIPI display
2. One MIPI camera

> You also need a working PC with internet access.

## Connect the camera {#连接摄像头}

To use the camera to obtain image data, you may need to purchase a separate camera if you only purchased the DshanPI-K230_BTB_EVB development board separately. The following image shows a guide to connecting the camera to the DshanPI-K230_BTB_EVB development board.

![image-20250922182419831](../../../../../../docs/CanaanK230/part1/${images}/image-20250922182419831.png)

1. Gently turn up the cap of the FPC connector at the arrow in Figure 1 as shown in Figure 1.
2. Connect the camera wiring to the FPC connector. Note: Wiring connection at the arrow
3. Press the FPC connector cover at the arrow in Figure 3 gently to connect the camera to the development board. Note: Do not forcefully pull the camera wiring afterwards, as it may damage the wiring and cannot be repaired.

## Connect the display {#连接显示屏}

To use the display to display the images captured by the camera, if you purchased only the DshanPI-K230_BTB_EVB development board separately, you may need to purchase a MIPI display separately. Below is a guide to connecting the MIPI display to the DshanPI-K230_BTB_EVB development board.

![image-20250923091841909](../../../../../../docs/CanaanK230/part1/${images}/image-20250923091841909.png)



## Boot the board for the first time {#开发板首次启动}

To connect the board to a PC via Type-C cable, you can use the Type-C cable in the DshanPI-K230_BTB_EVB box. The connection guidelines are as follows:

![image-20250923094720298](../../../../../../docs/CanaanK230/part1/${images}/image-20250923094720298.png)

> Note: The dial switch must be set to Boot0 ON and Boot1 OFF; and the power switch must be turned to the Type-C line.



### First boot {#第一次启动}

Power on the board and wait for it to boot. File Explorer should show the `CanMV` drive. Device Manager should also list a USB serial device.

![image-20250329144710055](../../../../../../docs/CanaanK230/part1/${images}/image-20250329144710055.png)

### Download and install the IDE {#下载并安装ide开发工具}

 Download the IDE development tools from the Garan Developer Community: [Kendryte Developer Center downloads](https://www.kendryte.com/zh/resource?selected=0-2-1)

![image-20250329145733348](../../../../../../docs/CanaanK230/part1/${images}/image-20250329145733348.png)

> if `CANMV IDE K230 for windows ` The tool has updated, please download the latest version!

 After the download is completed, you will receive `exe` Installation package, double-click the installation package to install it on your computer. After installation, open the IDE tool `CanMV IDE K230`. Open the IDE to see the following screen.

![image-20250329150817380](../../../../../../docs/CanaanK230/part1/${images}/image-20250329150817380.png)

Click the Connect to Development Board button at the red box in the image above. When the connection is complete, you can see that the launcher button turns green.

![image-20250329150943785](../../../../../../docs/CanaanK230/part1/${images}/image-20250329150943785.png)

Clicking on the serial terminal will show the output of the USB serial device in the device manager, and clicking on the green button in the above figure will run the default printer program as shown below:

![image-20250329151709053](../../../../../../docs/CanaanK230/part1/${images}/image-20250329151709053.png)

MicroPython programming can then be performed under this IDE.

Official routine tutorial: https://www.kendryte.com/k230_canmv/zh/main/zh/example/index.html



### Follow-up examples of operation {#运行后续示例}

In CANMV IDE K230, select `文件` Down. `新建文件` You can fill in the following arbitrary sample code in the new file.

![image-20250923102200971](../../../../../../docs/CanaanK230/part1/${images}/image-20250923102200971.png)

For example: copy the code into `新建文件` After that, click on the green button in the red box of the image below to start.

![image-20250923105553237](../../../../../../docs/CanaanK230/part1/${images}/image-20250923105553237.png)

## &#91;Extension&#93; Accessing the serial port of the development board {#拓展访问开发板的串口}

Hardware requirements:

- USB to UART serial module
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

![image-20260924113905181](../../../../../../docs/CanaanK230/part1/images/image-20260924113905181.png)

The default serial port is UART0. For DshanPI-K230_BTB_EVB, you only need to load a Type-C serial port module board with a Type-C port.

Once the connection is complete, access the supporting information `02_开发工具/【Windows】USB串口驱动` Install the serial port driver.

### Access dual serial ports with pin {#使用排针访问双串口}

The UART0 and UART3 are also hardware-oriented on the extension pin, so you can use the USB to UART serial port to connect the serial port on the extension pin with a Dupont cable. You can see the extension pin part of the hardware diagram, and know the location of UART0 and UART3:

![image-20260813142918799](../../../../../../docs/CanaanK230/part1/images/image-20260813142918799.png)

The following shows how to access UART0 by extending the pin:

![image-20260813143512715](../../../../../../docs/CanaanK230/part1/images/image-20260813143512715.png)

> - MicroPython: only UART0 carries the system console output.
> - RT-Smart: only UART0 carries the system console output.
> - Linux: only UART0 carries the system console output.
> - RT-Smart + Linux: UART0 is the console for Linux on the little core. UART3 is the console for RT-Smart on the big core.
>

Here is how to access UART3 by expanding the pin:

![image-20260813143734885](../../../../../../docs/CanaanK230/part1/images/image-20260813143734885.png)

> - MicroPython: only UART0 carries the system console output.
> - RT-Smart: only UART0 carries the system console output.
> - Linux: only UART0 carries the system console output.
> - RT-Smart + Linux: UART0 is the console for Linux on the little core. UART3 is the console for RT-Smart on the big core.

## &#91;Expansion&#93; Connecting to CKLink Debugging Tool {#拓展连接cklink调试工具}

Hardware requirements:

- 100ASK Exclusive RISV Debugger

Software requirements:

- Bauxite CPU debugger: https://www.xrvm.cn/soft-tools/tools/debugger-server

- Debug system DebugServer: [XuanTie DebugServer](https://www.xrvm.cn/community/download?spm=a2cl5.29981144.0.0.4888lr4Flr4FWN&id=4380347564587814912&isLatestVersion=1) If you are not able to access this page, please click here. [Xuantie's iron.](https://www.xrvm.cn/)



Download before you start [CPU Debugger](https://www.xrvm.cn/soft-tools/tools/debugger-server), installed on your host after downloading, and the following images can be seen when DebugServer is activated:

![image-20251118144436809](../../../../../../docs/CanaanK230/part1/images/image-20251118144436809.png)



Before powering, make sure that the wiring of the debugger is co-faced and connected to the debugger and K230 development board using the wiring as shown in the following diagram:

![image-20251118144043900](../../../../../../docs/CanaanK230/part1/images/image-20251118144043900.png)

After installation, check that the wiring socket is tightly clamped, otherwise the connection will not be successful!

Enter the CPU debugger interface, click `Run Debugger Server`

![image-20251118144848789](../../../../../../docs/CanaanK230/part1/images/image-20251118144848789.png)

After successful operation, the following image can be seen:

![image-20251118145000453](../../../../../../docs/CanaanK230/part1/images/image-20251118145000453.png)
