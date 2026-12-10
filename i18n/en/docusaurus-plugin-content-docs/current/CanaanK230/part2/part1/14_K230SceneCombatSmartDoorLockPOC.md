---
sidebar_position: 14
---

# K230 smart lock proof of concept

## K230 Smart Door Lock {#k230-智能门锁}

A set of integrated UI, face detection, face recognition, face registration functions developed on the K230 platform.

### 1. Hardware environment {#1硬件环境}

- K230-USIP-LP3-EVB-V1.0/K230-USIP-LP3-EVB-V1.1/K230-SIP-EVB-V1.0
- LCD modules
- K230-USIP-IMX335-SENSOR-V1.1 Module

### 2. Overview {#2概述}

Smart door lock program as a POC project, provides to the customer how to use lvgl, big little core communication, multimedia pipeline and AI functions reference, the program mainly divided into two parts, big core end program mainly complete video input output, AI processing and related functions, little core end complete UI and face feature value management function, big little core through IPCMSG communication, in the development board through norflash start.

### 3. Notes {#3备注}

1. Before power off and reset, you should now input the little core serial port `halt` Protecting the file system from being damaged.

### 4. Source Code Location {#4源码位置}

The source code is available at: `src/reference/business_poc/doorlock/big` The structure of the index is as follows:

```sh
.
├── anchors_320.cc
├── CMakeLists.txt
├── main.cc
├── mbface.kmodel
├── mobile_face.cc
├── mobile_face.h
├── mobile_retinaface.cc
├── mobile_retinaface.h
├── model.cc
├── model.h
├── retinaface.kmodel
├── util.cc
├── util.h
└── vi_vo.h

```

The source code is available at: `src/little/buildroot-ext/package/door_lock` The structure of the index is as follows:

```sh
.
├── Config.in
├── src
│   ├── CMakeLists.txt
│   └── ui
│       ├── CMakeLists.txt
│       ├── data
│       │   └── img
│       │       ├── delete.png
│       │       ├── import.png
│       │       └── signup.png
│       ├── demo
│       │   └── main.c
│       ├── lvgl_port
│       │   ├── CMakeLists.txt
│       │   ├── k230
│       │   │   ├── buf_mgt.cpp
│       │   │   ├── buf_mgt.hpp
│       │   │   ├── CMakeLists.txt
│       │   │   ├── lv_port_disp.cpp
│       │   │   └── lv_port_indev.c
│       │   ├── lv_conf_demo.h
│       │   ├── lv_conf.h
│       │   └── lv_port.h
│       └── src
│           ├── db_proc.c
│           ├── db_proc.h
│           ├── main.c
│           ├── msg_proc.cpp
│           ├── msg_proc.h
│           ├── scr_main.c
│           ├── scr_signup.c
│           └── ui_common.h
└── src.mk

```

#### 4.1 Compiler procedure {#41-编译程序}

K230-USIP-LP3-EVB-V1.0/K230-USIP-LP3-EVB-V1.1Development Board Compiler:
in `k230_sdk` Implementation under directory `make CONF=k230_evb_doorlock_defconfig`，`k230_sdk/src/reference/business_poc/doorlock/big/out` Generate big core programs under directories `door_lock.elf`，`k230_sdk/output/k230_evb_doorlock_defconfig/little/buildroot-ext/target` Generate little core programs `app` Contents.

K230-SIP-EVB-V1.0 Development Board Compiler:
in `k230_sdk` Implementation under directory `make CONF=k230d_doorlock_defconfig`，`k230_sdk/src/reference/business_poc/doorlock/big/out` Generate big core programs under directories `door_lock.elf`，`k230_sdk/output/k230d_doorlock_defconfig/little/buildroot-ext/target` Generate little core programs `app` Contents.

Notes:
When compiling the k230d_doorlock_defconfig image, it is necessary to replace k230_sdk&#92;src&#92;big&#92;mpp&#92;kernel&#92;lib&#92;libvo.a.

1. Download

`https://kendryte-download.canaan-creative.com/k230/downloads/mpp_lib/libvo_k230d.a`

2. Replacement

First backup a libvo.a, then replace the downloaded libvo_k230d.a with libvo.a, and then recompile

#### 4.2 Operating procedures {#42-运行程序}

Smart locks in the nor flash image, big little core programs booting,K230-USIP-LP3-EVB-V1.0/K230-USIP-LP3-EVB-V1.1The development board is a 100% free software. `output/k230_evb_doorlock_defconfig/images/` Generated under directory `sysimage-spinor32m.img` image, K230-SIP-LP3-EVB-V1.0 development board compilation will be completed in `output/k230d_doorlock_defconfig/images/` Generated under directory `sysimage-spinor32m.img` image, burn nor flash image, set the development board dial switch to nor flash boot

#### 4.3 Function demonstration {#43-功能演示}

1. The interface after the little core program starts is as follows:![door_lock_menu](../../../../../../../docs/CanaanK230/part2/part1/${images}/door_lock_menu.png)

1. sd face image import function, must be in/sharefs/picThe image is placed in the file, and to ensure the recognition effect, the import image format is jpg, resolution is 720&#42;1280, the user puts the face image to be imported `/sharefs/pic`, press the image import button. The program extracts the features and uses the filename as the label when it recognizes the image.![door_lock_import](../../../../../../../docs/CanaanK230/part2/part1/${images}/door_lock_import.png)

1. Face real-time registration function, click the face registration button, enter the lable through the keyboard displayed in the UI, to ensure the recognition effect, the face should be located in the center of the image when registering, the operation effect is as follows:![door_lock_singup](../../../../../../../docs/CanaanK230/part2/part1/${images}/door_lock_singup.png)
Identification effects:![door_lock_singup_show](../../../../../../../docs/CanaanK230/part2/part1/${images}/door_lock_singup_show.png)

1. Face base delete function, delete all faces registered through SD card and face real time, operation effect as follows:![door_lock_delete](../../../../../../../docs/CanaanK230/part2/part1/${images}/door_lock_delete.png)
