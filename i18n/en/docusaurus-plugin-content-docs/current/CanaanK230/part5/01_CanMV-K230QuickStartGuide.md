# CanMV-K230 quick start

## 1. Development Board Overview {#1-开发板概况}

CanMV-K230 development board is based on the latest generation SoC chip K230 from Canaan Kendryte® series AIoT chips. The chip adopts a new multi-isomer unit accelerated computing architecture, integrates two RISC-V energy-efficient computing cores, and incorporates a new generation KPU (Knowledge Process Unit) intelligent computing unit, with multi-precision AI computing power, broadly supports general AI computing framework, and the utilization rate of some typical networks exceeds 70%.

The chip has a wide variety of external interfaces and several dedicated hardware acceleration units for 2D, 2.5D, scalar, vector, graphics, etc., which can accelerate the entire process of computing for a variety of computing tasks such as images, video, audio, AI, etc., and has low latency, high performance, low power consumption, fast startup, high security and many other features.

![K230_block_diagram](../../../../../../docs/CanaanK230/part5/${images}/K230_block_diagram.png)

## 2. CanMV-K230 Default Suite {#2-canmv-k230默认套件}

The CanMV-K230 development board default kit includes the following items:

1, CanMV-K230 motherboard x 1

2. GC2093 camera x 1

3, Type-C data line x 1 (micropython needs 2 Type-C data lines, please prepare 1 user)

In addition, the following accessories are required by the user:

1,TF card, for burning firmware, boot system (required)

2, with HDMI interface monitor and HDMI cable, display requires support 1080P30, otherwise cannot be displayed

4, Type-C data cable

## 3. Firmware and flash {#3-固件获取及烧录}

### 3.1 Firmware acquisition {#31-固件获取}

CanMV-K230 Firmware Download Address: https://pan.baidu.com/s/1VBd0n3FKO0bj8yHOWk4HEw?pwd=ov5d Access code: ov5d

> Note: Flash the firmware in the 10_Micropython system firmware directory, selecting the version of the memory firmware you want to flash.

CanMV source download address as follows:

```
https://github.com/canmv-k230/superproject_k230_rtsmart/
```



### 3.2 Firmware flash {#32-固件烧录}

Burn the firmware to the TF card through the computer.

#### 3.2.1 Flash in Linux {#321-linux下烧录}

Before inserting the TF card into the host, enter:

```
ls -l /dev/sd\*
```

View the current storage device.

After inserting the TF card into the host, enter again:

```
ls -l /dev/sd\*
```

Look at the storage device at this time, the new addition is the TF card device node.

Assumptions/dev/sdcThat is TF card device node, execute the following command to flash TF card:

```
sudo dd if=sysimage-sdcard.img of=/dev/sdc bs=1M oflag=sync
```

#### 3.2.2 Flash in Windows {#322-windows下烧录}

Windows can flash TF card by rufus tool (rufus tool download address `http://rufus.ie/downloads/`）。

1) Insert the TF card into the PC, then launch the Rufus tool, click the "Select" button of the tool interface, select the firmware to be burned.

![rufus-flash-from-file](../../../../../../docs/CanaanK230/part5/${images}/rufus_select.png)

2) Click the "Start" button to start burning, the burning process has a progress bar display, after burning ends prompts "ready".

![rufus-flash](../../../../../../docs/CanaanK230/part5/${images}/rufus_start.png) ![rufus-sure](../../../../../../docs/CanaanK230/part5/${images}/rufus_sure.png) ![rufus-warning](../../../../../../docs/CanaanK230/part5/${images}/rufus_warning.png) ![rufus-finish](../../../../../../docs/CanaanK230/part5/${images}/rufus_finish.png)

## 4. USB connection {#4-usb连接}

Use two Type-C lines to connect CanMV-K230 positions, and the other end of the line to a computer. Please note that the 3rd burnout TF card is inserted on the board.



### 4.1 Windows

View Device Manager

![CanMV-K230-micropython-serial](../../../../../../docs/CanaanK230/part5/${images}/CanMV-K230-micropython-serial.png)

- `USB-Enhanced-SERIAL-A CH342（COM80）` Little Core Linux 1.0.0.0
- `USB-Enhanced-SERIAL-B CH342（COM81）` Serial port for big core rt-smart debugging
- `USB串行设备（COM75）` For micropython REPL serial port is the serial port that CanMV-IDE needs to connect. If this device is not available, make sure both USB ports are connected to the computer and the firmware of the TF card flash is the firmware that begins with "CanMV-K230_micropython".

### 4.2 linux

Linux serial port displays as follows:

- `/dev/ttyACM0` Little Core Linux 1.0.0.0
- `/dev/ttyACM1` Serial port for big core rt-smart debugging
- `/dev/ttyACM2` For micropython REPL serial port is the serial port that CanMV-IDE needs to connect. If this device is not available, make sure both USB ports are connected to the computer and the firmware of the TF card flash is the firmware that begins with "CanMV-K230_micropython".

## 5. CanMV-IDE download {#5-canmv-ide下载}

Download address: https://www.kendryte.com/resource Download the latest CanMV IDE

## 6. Starting the system {#6-启动系统}

Insert the TF card with the burned firmware into the CanMV-K230 TF card slot, connect the Type-C cable to the computer and the POWER port on the board end, the board is powered up and the system starts. **Note: Both USB ports must be connected to the computer, otherwise the board cannot connect to IDE**) 

### 6.1 Connecting the development board {#61-连接开发板}

Open the CanMV-IDE and connect the development board as shown below ![Canmv-link-board](../../../../../../docs/CanaanK230/part5/${images}/Canmv-link-board.png)

Click the red box button in the lower left corner.

![canmv_connect_pass](../../../../../../docs/CanaanK230/part5/${images}/canmv_connect_pass.png)

The icon in the lower left corner turns to a green triangle, indicating that the connection was successful.

### 6.2 Running Python {#62-运行python}

in [kendryte/k230_canmv](https://github.com/kendryte/k230_canmv/tree/main/tests) Download the test program and load it through the IDE.)**Before V0.5, recommended to use virtual USB drive after V0.5**)

![canmv_open_py](../../../../../../docs/CanaanK230/part5/${images}/canmv_open_py.png)

Click the Open button, select the downloaded file and open it. Click the green button in the lower left corner to run, wait a while, the display will show the image captured by the sensor, the program is a face detection program, you can see the face framed.

(**After the version V0.5 has supported virtual drive function, can directly open the example in the TF card**)

Viewing "My Computer" or "This Computer" will show the "CanMV" device in the device and drive lists. ![virtual_Udisk](../../../../../../docs/CanaanK230/part5/${images}/virtual_Udisk.png)

Use the example in the virtual drive. ![open_Udisk](../../../../../../docs/CanaanK230/part5/${images}/open_Udisk.png) ![face_detect_file](../../../../../../docs/CanaanK230/part5/${images}/face_detect_file.png)

![CanMV-K230-aidemo](../../../../../../docs/CanaanK230/part5/${images}/CanMV-K230-aidemo.png)