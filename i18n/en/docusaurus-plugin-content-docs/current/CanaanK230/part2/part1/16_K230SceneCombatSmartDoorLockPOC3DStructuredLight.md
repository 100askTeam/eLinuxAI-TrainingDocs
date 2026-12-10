---
sidebar_position: 16
---

# K230 smart lock proof of concept

## K230 Smart Door Lock {#k230-智能门锁}

The K230 platform developed a set of integrated UI, face detection, IR detection, depth detection, face recognition, face registration function program.Using 8-wire nor flash fast start, from power to output image within 400ms, to unlock within 700ms, using flash size is 32M, DDR size is 128M.

### 1. Hardware environment {#1硬件环境}

- K230-USIP-LP3-EVB-V1.0/K230-USIP-LP3-EVB-V1.1
- LCD modules
- K230-USIP-OV9286-SENSOR-V1.1 Module

### 2. Overview {#2概述}

Smart door lock program as a POC project, provides to the customer how to use lvgl, big little core communication, multimedia pipeline and AI functions reference, the program mainly divided into two parts, big core end program mainly complete video input output, AI processing and related functions, little core end complete UI and face feature value management function, big little core through IPCMSG communication, in the development board through norflash start.

### 3. Notes {#3备注}

1. To ensure the recognition effect, the profile file and reference frame file used by DPU must be matched with the sensor used, if not match, please in `src/reference/business_poc/doorlock_ov9286/big/bin/` Replacement of the path under the accessories `H1280W720_conf.bin` and `H1280W720_ref.bin` Replace the image and recompile it.

2. Before power off and reset, you should now input the little core serial port `halt` Protecting the file system from being damaged.

3. In the door lock POC scenario, personal private information such as facial characteristic values must be stored in cipher text to the media, to avoid private information being stolen by attackers and thus leaving security risks. In the K230 smart door lock POC scenario, the face feature value is encrypted stored in norflash, and uboot phase moves the cipher data from flash to ddr and completes data decryption. The project uses AES-GCM decryption algorithm to decrypt the characteristic values, and the key used for decryption is hard-coded in plain text form into the app, so that customers can more easily experience the POC functionality of the door lock. However, the key is encoded in plain text form to the app itself is unsafe behavior, if there is a need, later we will provide a complete set of facial characteristics values and decrypt storage solution, the specific process as follows:

3.1 After the customer gets the k230 development board kit, it is necessary to flash the key to the OTP key area;

3.2 In the door lock POC scenario, when the customer needs to store facial characteristic values, the key is read from the OTP and then used for AES-GCM encryption;

3.3 Uboot phase, read the key of the user flash in the OTP key area to decrypt.

### 4. Source Code Location {#4源码位置}

The source code is available at: `src/reference/business_poc/doorlock_ov9286/big` The structure of the index is as follows:

```sh
.
├── anchors_320.cc
├── bin
│   ├── H1280W720_conf.bin
│   └── H1280W720_ref.bin
├── build
├── CMakeLists.txt
├── main.cc
├── mobile_face.cc
├── mobile_face.h
├── mobilenetv2_depth.cc
├── mobilenetv2_depth.h
├── mobilenetv2_ir.cc
├── mobilenetv2_ir.h
├── mobile_retinaface.cc
├── mobile_retinaface.h
├── model.cc
├── model.h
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
in `k230_sdk` Implementation under directory `make CONF=k230_evb_doorlock_ov9286_defconfig`，`k230_sdk/src/reference/business_poc/doorlock_ov9286/big/out` Generate big core programs under directories `door_lock.elf`，`k230_sdk/output/k230_evb_doorlock_ov9286_defconfig/little/buildroot-ext/target` Generate little core programs `app` Contents.

#### 4.2 Operating procedures {#42-运行程序}

Smart locks in the nor flash image, big little core programs booting,K230-USIP-LP3-EVB-V1.0/K230-USIP-LP3-EVB-V1.1The development board is a 100% free software. `output/k230_evb_doorlock_ov9286_defconfig/images/` Generated under directory `sysimage-spinor32m.img` image, burn nor flash image, set the development board dial switch to nor flash boot

#### 4.3 Function demonstration {#43-功能演示}

1. The interface after the little core program starts is as follows:![ov9286_door_lock_menu](../../../../../../../docs/CanaanK230/part2/part1/${images}/ov9286_door_lock_menu.png)

1. sd face image import function, must be in/sharefs/picPlace the image, to ensure the recognition effect, the import image format is required to be jpg, resolution of 720 &#42; 1280, ratio of 9:16, the user needs to import face image put in `/sharefs/pic`, press the image import button. The program extracts the features and uses the filename as the label when it recognizes the image.![ov9286_door_lock_import](../../../../../../../docs/CanaanK230/part2/part1/${images}/ov9286_door_lock_import.png)

1. Face real-time registration function, click the face registration button, enter the lable through the keyboard displayed in the UI, to ensure the recognition effect, the face should be located in the center of the image when registering, the operation effect is as follows:![ov9286_door_lock_singup](../../../../../../../docs/CanaanK230/part2/part1/${images}/ov9286_door_lock_singup.png)
Identification effects:![ov9286_door_lock_singup_show](../../../../../../../docs/CanaanK230/part2/part1/${images}/ov9286_door_lock_singup_show.png)

1. Face base delete function, delete all faces registered through SD card and face real time, operation effect as follows:![ov9286_door_lock_delete](../../../../../../../docs/CanaanK230/part2/part1/${images}/ov9286_door_lock_delete.png)

#### 4.4 OTA

1. The rtt_system.bin file is the same as the rtt_system.bin file, but the rtt_system.bin file is not the same as the rtt_system.bin file.
2. Enter the server IP address via the upgrade button
3. Serial ports for serial input `killall -9 ui` Mounting the SD card to the computer `/tmp目录` For example , `mount /dev/mmcblk0p2 /tmp`
4. Ensure that the LAN server network is connected, implement `/usr/bin/ota` Command, reboot device after successful upgrade
