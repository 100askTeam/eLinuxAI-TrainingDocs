---
sidebar_position: 2
boards: [CanMV_EVB]
---
# Development board downloads

Download the software, source code, schematics, chip manuals, and development tools supplied with DshanPI-CanMV boards.

DshanPI-K230 BTB EVB downloads: https://pan.baidu.com/s/1jU1_09tT0NnJ4LlUip2a2w?pwd=4tvy Access code: 4tvy

> The sections below explain what each directory in the download contains.



Package contents:

```
01_学习手册
02_开发工具
03_开发板系统固件
04_MicroPython例程源码
05_开发板原理图
06_芯片手册
07_核心板封装库
08_底板参考工程
09_多媒体应用示例源码
```



## 1. Learning materials {#1学习手册}

This folder contains links to the learning resources.

DshanPI-CanMV board documentation is available at: https://eai.100ask.net



## 2. Development tools {#2开发工具}

This folder contains the following tools:

```
【Windows】VMwareWorkstation安装包
【Windows】USB串口驱动
【Windows】TF卡烧录工具
【Windows】SD卡格式化工具
【Windows】MobaXterm(串口工具 ssh工具合集)
【Windows】K230烧录驱动zadig-2.8
【Windows】K230烧录工具
【Vmware】原始的Ubuntu20.04
【VMware】搭建好所有环境的Ubuntu20.04
```

- Windows — VMware Workstation: install it to run the supplied virtual machines.
- Windows — USB serial driver: install it on the host PC to access the serial console.
- Windows — TF card imaging tool: write the system firmware to a microSD card.
- Windows — SD card formatter: format the memory card before writing an image.
- Windows — MobaXterm: connect to the board over serial or SSH.
- Windows — Zadig 2.8: install the USB driver used by the K230 flashing tool.
- Windows — K230 flashing tool: write a system image to the board's eMMC.
- VMware — Base Ubuntu 20.04: open this virtual machine for a minimal Ubuntu installation.
- VMware — Preconfigured Ubuntu 20.04: this virtual machine includes the K230 SDK environment.

> Note:
>
> - The virtual machine uses ubuntu for both the username and password.
> - If you use the preconfigured Ubuntu image, update the SDK source after starting the VM.



## 3. System firmware {#3开发板系统固件}

This folder contains the following tools:

```
01_MicroPython固件
02_RT-smart+Linux双系统固件
03_Linux系统固件
```

- 01 — MicroPython firmware for getting started with the board.
- 02 — RT-Smart + Linux dual-system firmware for developers familiar with the platform.
- 03 — Linux-only firmware for developers working with embedded Linux.



## 4. MicroPython example source code {#4micropython例程源码}

```
01_入门实验/  
	01_helloworld/ 
	02_RTC设置时间/  
	03_ADC电压测量/  
	04_timer软定时器/  
	05_pin引脚控制/  
	06_UART串口通信/  
	07_thread线程/  
	08_wdt看门狗/
	09_PWM/
	10_Touch
02_摄像头实验/ 
	01_摄像头抓图/  
	02_摄像头实时预览/
	03_绘制实验/
	04_洪水填充区域
03_特征检测/  
	01_边缘检测/  
	02_直线检测/ 
    03_圆形检测/
	04_矩形检测/  
	05_快速线性回归/
05_颜色处理/  
	01_单色跟踪/  
	02_多色跟踪/  
	04_机器人巡线/  
06_条形码处理/  
	01_条形码检测/  
	02_二维码识别/  
	03_AprilTag检测/  
	04_AprilTag姿态检测/
07_AI视觉实验/  
	01_人形处理/  
		01-1_人形检测/  
		01-2_人体关键点检测/  
		01-3_跌倒检测/
	02_人脸处理/ 
    	02-1_人脸检测/  
    	02-2_人脸轮廓检测/  
    	02-3_3D人脸网格/  
    	02-4_人脸注视方向检测/  
    	02-5_人脸解析/  
    	02-6_人脸姿态估计/  
    	02-7_人脸识别/
	03_手部处理/  
		03-1_手掌检测/  
		03-2_手势识别/  
		03-3_手掌关键点检测/  
		03-4_手掌关键点分类/  
		03-5_动态手势识别贴图/  
		03-6_手势区域裁剪/  
		03-7_石头剪刀布模拟器/  
		03-8_拼图游戏/
	04_车牌处理/  
		04-1_车牌检测/  
		04-2_车牌识别/
	05_OCR文字/  
		05-1_OCR文字检测/  
		05-2_OCR文字识别/
	06_YOLOV8/
    	06-1_目标检测/  
    	06-2_目标分割/
	07_实时跟踪/  
	08_自学习/
07_多媒体应用/
	01_录制MP4视频/
	02_播放MP4视频/
	03_录制音频/
	04_播放音频
08_网络应用/
	01-有线网络
09_AICube示例/
	01_图像分类/  
	02_多标签分类/  
	03_目标检测/  
	04_OCR文字检测/  
	05_语义分割/  
	06_自学习分类/
```

The supplied MicroPython examples have been tested on the board.



## 5. Board schematics {#5开发板原理图}

This folder contains the following tools:

```
K230-Core-Open_SCH_V1.pdf
DshanPIxCanMV_SCH_V1.pdf
```

- K230-Core-Open_SCH_V1.pdf: K230 core module schematic.
- DshanPI_CanMV_V2.0 carrier board schematic.
- DshanPI_CanMV_V2.0 carrier board component placement drawing.


## 6. Chip documentation {#6芯片手册}

This folder contains the following tools:

```
K230_datasheet.pdf
```

- K230_datasheet.pdf: the K230 chip datasheet.



## 7. Core module PCB footprint {#7核心板封装库}

This folder contains the following tools:

```
K230_Mainboard_V10.PcbLib
```

- K230_Mainboard_V10.PcbLib: import this PCB footprint library when designing a carrier for the K230 core module.



## 8. Carrier board reference design {#8底板参考工程}

This folder contains the following tools:

```
DshanPIxCanMV_BaseBoard_V1.zip
```

- DshanPIxCanMV_BaseBoard_V1.zip: hardware project source files for the development board. Use these as a reference when designing a product around the K230 module.





## 9. RT-Smart + Linux resources {#9rtsmartlinux双系统资料}

```
01_SDK源码
02_多媒体应用RT-smart示例源码
```

- 01 — SDK source for the RT-Smart + Linux dual system.
- 02 — RT-Smart multimedia application example source code.