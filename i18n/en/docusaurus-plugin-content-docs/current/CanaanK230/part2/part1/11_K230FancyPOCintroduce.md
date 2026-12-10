---
sidebar_position: 11
---

# K230 Fancy POC overview

## K230 Fancy POC

### 1. Overview {#1概述}

The K230 Fancy Poc collection, which includes projects such as multimodal_chat_robot, meta_human, meta_hand and finger_reader, aims to provide POC build process ideas for customers.

### 2. Hardware environment {#2硬件环境}

- `CanMV-K230-V1.x / CanMV-K230-V2.x / K230-UNSIP-LPx-EVB-V1.x`

### 3. Source Code Location {#3源码位置}

Source code path is located at `k230_sdk/src/reference/fancy_poc` The structure of the index is as follows:

```
.
├── ai_scale
├── build_app.sh
├── cmake
├── CMakeLists.txt
├── face_recognition
├── finger_reader
├── housekeeper
├── meta_hand
├── meta_human
├── multimodal_chat_robot
└── version
```

### 4. Compile and run the program {#4编译及运行程序}

(1) Ensure that the development environment of Ubuntu20.04 is configured according to the K230 SDK environment build

(2) Get the latest SDK: git clone https://e.coding.net/weidongshan/dshanpi-canmv/k230_sdk.git

(3) Environmental preparedness

```
cd k230_sdk
make prepare_sourcecode #(If previously implemented, ignore)
sudo mount --bind $(pwd)/toolchain /opt/toolchain
make mpp
make cdk-user
#Depending on the model of the development board used, different commands are executed separately
#If the model is DshanPI-CanMV, run the following command
make CONF=k230_canmv_dongshanpi_defconfig prepare_memory
cd src/reference/fancy_poc
```
(4) Compile Applications
```
./build_app.sh
```
- The build_app.sh file will generate the corresponding big core and little core files tok230_sdk/src/reference/fancy_poc/k230_binCatalogue
- Select the POC executable from the k230_bin directory and copy it to the development board. (The executable for each POC can be found in the readme under each POC)
- The binary files needed for each POC onboard, such as kmodel, are referenced in the POC directory.src/download.shDownload for use



