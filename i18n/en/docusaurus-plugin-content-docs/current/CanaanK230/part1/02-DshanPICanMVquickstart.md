---
sidebar_position: 2
boards: [CanMV_V1]
---
# DshanPI-CanMV V1 quick start

## Hardware requirements {#硬件要求}

### What's in the box {#盒子里包括的内容}

When you purchase a brand new DshanPI-CanMV kit, the box will contain:

1. DshanPI-CanMV Development Board
2. Two Type-C data cables
3. One 2.4GHz antenna
4. One camera.

### Additional equipment {#盒子中不包含的内容}

You will also need:

1. MIPI display

> You also need a working PC with internet access.

## Connecting antenna {#连接天线}

To use WIFI, you need to connect the 2.4GHz antenna provided in the DshanPI-CanMV box, below is a guide to connect the antenna to the DshanPI-CanMV development board.

![image-20240729190953729](../../../../../../docs/CanaanK230/part1/${images}/image-20240729190953729.png)

## Connect the camera {#连接摄像头}

To use the camera to obtain image data, you may need to purchase a separate camera if you only purchased the DshanPI-CanMV development board separately. The following image shows a guide to connecting the camera to the DshanPI-CanMV development board.

![image-20240729191037660](../../../../../../docs/CanaanK230/part1/${images}/image-20240729191037660.png)

## Connect the display {#连接显示屏}

To use the display to display the images captured by the camera, you may need to purchase a MIPI display if you purchased only the DshanPI-CanMV development board separately. Below is a guide to connecting the MIPI display to the DshanPI-CanMV development board.

![image-20240729191053581](../../../../../../docs/CanaanK230/part1/${images}/image-20240729191053581.png)

## Boot the board for the first time {#开发板首次启动}

 Connect the board to a PC via Type-C cable, you can use the Type-C cable in the DshanPI-CanMV box. The connection guidelines are as follows:

![image-20240729191106689](../../../../../../docs/CanaanK230/part1/${images}/image-20240729191106689.png)

> Note: The dial switches must be set to Boot0 ON and Boot1 OFF.

### First Startup {#第一次开机}

Once the development board kit is powered, a red light will light on the core module, the location of which is shown in the red box in the following figure:

![image-20240729191242060](../../../../../../docs/CanaanK230/part1/${images}/image-20240729191242060.png)

### Access the serial port debugging console {#访问串口调试控制台}

 If you have connected the serial port to your computer by the previous step, to view the motherboard boot log and access the DongshanPI-Vision console, you can determine the serial port number through Device Manager and use [MobaXterm](https://mobaxterm.mobatek.net/) Serial application accesses the port number. Below is a guide to using serial port to access the debugging console of the development board

1. Open the door **Device Manager** and expand the list of ports (COM and LPT).

2. Note the number of USB serial ports, as shown in the following figure, where the serial port for the little core is serial port A, and the serial port for the big core is serial port B.

![image-20240729191439789](../../../../../../docs/CanaanK230/part1/${images}/image-20240729191439789.png)

3.Use MobaXterm serial software to access the port number in the device manager.

![image-20240729191539514](../../../../../../docs/CanaanK230/part1/${images}/image-20240729191539514.png)

4. Enter the serial port debugging console, if the board is starting uboot or kernel will continue to print output information until the system is fully booted, if the board has already fully started, it will not print information, you can directly press the Return key, enter the board system control console

![image-20240729191632426](../../../../../../docs/CanaanK230/part1/${images}/image-20240729191632426.png)

> Note: Linux little core username is root
>



### Start autostart applications {#开机自启应用程序}

 After booting, if you connected the camera and monitor properly, the system will run the face recognition program in the big core RT-Smart after the uboot system on the little core Linux is completed. Press q+return to end the autostart program



