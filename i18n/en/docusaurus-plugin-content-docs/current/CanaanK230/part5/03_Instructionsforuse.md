
# 1. Usage guide

## 1. Overview {#1-概述}

K230 CanMV is a runable Micropython application based on K230, which allows users to access various hardware resources through the Python language.

CanMV source download address as follows:

```
https://github.com/kendryte/k230_canmv
https://gitee.com/kendryte/k230_canmv
```

## 2. Development environment building {#2-开发环境搭建}

### 2.1 Supported hardware {#21-支持的硬件}

CanMV-K230: Hardware Specification Reference K230_Hardware Design Guide

#### 2.2 Compilation environment {#22-编译环境}

| Host environment                    | Description                                           |
| --------------------------- | ---------------------------------------------- |
| Docker compilation environment              | The dockerfile is provided, which can generate a docker image for compilation. |
| Ubuntu 20.04.4 LTS (x86_64) | Can be compiled under Ubuntu 20.04 environment                   |

K230 CanMV needs to be compiled in a linux environment, supports the docker environment compilation and releases the docker file in the development package `k230_sdk/tools/docker/Dockerfile` The dockerfile use and compilation steps are described in section 4.3.1.

CanMV uses a Docker image based on Ubuntu 20.04, and if you do not use the Docker compiler, you can compile CanMV in Ubuntu 20.04 host environment by referring to the contents of the dockerfile, installing the relevant host package and toolchain.

K230 CanMV has not been validated under other Linux host environments and does not guarantee that it will be compiled through in other environments.

## 3. Compilation process {#3-编译流程}

Note: This chapter is for reference only and the document titles are replaced as appropriate.

CanMV source download address as follows:

```
https://github.com/kendryte/k230_canmv
https://gitee.com/kendryte/k230_canmv
git clone https://github.com/kendryte/k230_canmv.git
cd k230_canmv
make prepare_sourcecode
# Create a docker image (required for the first compilation, skip this step if you have already created a docker image, optional)
docker build -f k230_sdk/tools/docker/Dockerfile -t k230_docker k230_sdk/tools/docker
# Start the docker environment (optional)
docker run -u root -it -v $(pwd):$(pwd) -v $(pwd)/k230_sdk/toolchain:/opt/toolchain -w $(pwd) k230_docker /bin/bash
# The default is CanMV board, if you need another board, use make CONF=k230_xx_defconfig, supported boards are in the configs directory
make CONF=k230_canmv_defconfig
```



The compilation will be completed in `output/k230_xx_defconfig/images` Generated under directory `sysimage-sdcard.img` image

## 4. image Flash {#4-镜像烧录}

### 4.1 Flash in Ubuntu {#41-ubuntu下烧录}

Before inserting the SD card into the host, enter:

```
ls -l /dev/sd\*
```

View the current storage device.

After inserting the SD card into the host, enter again:

```
ls -l /dev/sd\*
```

The SD card is the device that is used to store data.

Assumptions/dev/sdcThat is SD card device node, execute the following command flash SD card:

```
sudo dd if=sysimage-sdcard.img of=/dev/sdc bs=1M oflag=sync
```

Note: `sysimage-sdcard.img`- Yes, I can. `images` Under the index `sysimage-sdcard.img` Documents, or `sysimage-sdcard.img.gz` Files are unzipped after the file.

### 4.2 Flash in Windows {#42-windows下烧录}

Windows can flash TF card by rufus tool (rufus tool download address `http://rufus.ie/downloads/`）。

1) Insert the TF card into the PC, then launch the Rufus tool, click the "Select" button of the tool interface, select the firmware to be burned.

![rufus-flash-from-file](../../../../../../docs/CanaanK230/part5/${images}/rufus_select.png)

2) Click the "Start" button to start burning, the burning process has a progress bar display, after burning ends prompts "ready".

![rufus-flash](../../../../../../docs/CanaanK230/part5/${images}/rufus_start.png) ![rufus-sure](../../../../../../docs/CanaanK230/part5/${images}/rufus_sure.png) ![rufus-warning](../../../../../../docs/CanaanK230/part5/${images}/rufus_warning.png) ![rufus-finish](../../../../../../docs/CanaanK230/part5/${images}/rufus_finish.png)

Note: `sysimage-sdcard.img`- Yes, I can. `images` Under the index `sysimage-sdcard.img` Documents, or `sysimage-sdcard.img.gz` Files are unzipped after the file.

## 5. Onboard testing {#5-上板测试}

### 5.1 Development Board Preparation {#51-开发板准备}

This chapter uses the CanMV-K230 as an example.

Please prepare the following hardware:

- CanMV-K230
- Typec USB cables
- SD card
- One net wire (optional)
- HDMI adapter cable (optional)

CanMV-K230 provides two serial ports for debugging via Power interface, the serial device displayed under Linux is /dev/ttyACMxThe serial port is the same as the serial port of the computer.USB-Enhanced-SERIAL-A/B CH342。

Windows Driver Download `https://www.wch.cn/downloads/CH343SER_EXE.html`。

Using the power and USB interfaces connected separately using type C, the board is charged, and three USB serial devices can be found.

Linux serial port display:

![Serial Port Display](../../../../../../docs/CanaanK230/part5/${images}/linux-serial.jpg)

- `/dev/ttyACM0` Little Core Linux 1.0.0.0
- `/dev/ttyACM1` Serial port for big core rt-smart debugging
- `/dev/ttyACM2` For micropython REPL serial port, if this device is not available, make sure both USB ports are connected to the computer.

Windows serial port display:

![Serial Port Display](../../../../../../docs/CanaanK230/part5/${images}/windows-serial.jpg)

- `USB-Enhanced-SERIAL-A CH342（COM25）` Little Core Linux 1.0.0.0
- `USB-Enhanced-SERIAL-B CH342（COM24）` Serial port for big core rt-smart debugging
- `USB串行设备（COM26）` For micropython REPL serial port, if this device is not available, make sure both USB ports are connected to the computer.

### 5.2 Starting Micropython {#52-启动micropython}

1. Open the big core rt-smart debugging serial port, open the micropython REPL serial port, set the serial port rate `115200 8N1`
2. Input under big core rt-smart debugging serial port `./sdcard/app/micropython`
3. micropython REPL serials will prompt entry into the REPL

The start-up process is shown in the following diagram.

![micropython-start](../../../../../../docs/CanaanK230/part5/${images}/micropython-start.jpg)

## 6. Directory structure {#6-目录结构}

```
k230_canmv
├── configs
├── fs_resource
├── images
├── k230_sdk
├── k230_sdk_overlay
├── micropython
├── output
└── scripts
```



The Catalogue of the

1. `configs`: Various board configurations
2. `fs_resource`: Copying resource files to image at compilation
3. `k230_sdk`: k230_sdk source
4. `k230_sdk_overlay`: Based on the k230 source code
5. `micropython`: Port of Micropython
6. `output`: Compile output results, image files
7. `scripts`: Various auxiliary scripts

where `k230_sdk`, `micropython` The git submodule, the subproject address is:

- `k230_sdk`: [kendryte/k230_sdk.git](https://github.com/kendryte/k230_sdk.git)
- `micropython`: [micropython/micropython.git](https://github.com/micropython/micropython.git)

`k230_sdk_overlay` Directory structure and `k230_sdk` The same, but with a different `k230_sdk_overlay` Sync to `k230_sdk` `output` Generating directories for compilation

`micropython` The index is as follows:

```
micropython
├── micropython
├── overlay
├── port
│   ├── 3d-party
│   ├── Kconfig
│   ├── Makefile
│   ├── ai_cube
│   ├── ai_demo
│   ├── boards
│   ├── builtin_py
│   ├── core
│   ├── include
│   ├── kpu
│   ├── lextab.py
│   ├── machine
│   ├── maix
│   ├── modules
│   ├── mpconfigport.h
│   ├── omv
│   ├── socket_network
│   └── yacctab.py
└── sync.mk
```



The Catalogue of the

1. `micropython`: micropython source
2. `overlay`: Some patch changes to the micropython source code
3. `port/boards`: Various board configurations
4. `port/core` Micropython Core Module
5. `port/machine`: machine modules, including GPIO, SPI, IIC, UART, PWM, WDT etc.
6. `port/kpu`: k230 kpu module, including KPU, AI2D
7. `port/mpp`: k230 mpp module, including VO, VI, AI, AO, MMZ, VPU, DPU etc.
8. `port/maix`: k230 Other modules, including IOMUX, PM, etc.
9. `port/omv`: openmv module
10. `port/include`: Module header files