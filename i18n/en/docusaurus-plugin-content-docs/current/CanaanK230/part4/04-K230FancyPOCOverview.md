---
sidebar_position: 3
---
# 4. K230 Fancy POC overview

This chapter provides several POC engineering build processes using K230 development board, demonstrates the powerful capabilities of K230, and provides ideas for users to build POC using K230.

## 4.1. Overview {#41-概述}

The K230 Fancy Poc collection includes projects such as multimodal_chat_robot, meta_human, meta_hand and finger_reader.

## 4.2 Source code location {#42-源码位置}

The source code path is located in the k230 sdk root directory `src/reference/fancy_poc`（[k230_sdk/src/reference/fancy_poc at main · kendryte/k230_sdk (github.com)](https://github.com/kendryte/k230_sdk/tree/main/src/reference/fancy_poc) or [src/reference/fancy_poc · kendryte/k230_sdk - Code Cloud - Open Source China (gitee.com)](https://gitee.com/kendryte/k230_sdk/tree/main/src/reference/fancy_poc) Introduction to each POC:

**ai_scale** : K230 analog AI electronic scale  

- github：[ai_scale](https://github.com/kendryte/k230_sdk/tree/main/src/reference/fancy_poc/ai_scale)  

- gitee：[ai_scale](https://gitee.com/kendryte/k230_sdk/tree/main/src/reference/fancy_poc/ai_scale)

face_recognition : K230 Face Recognition System  

- github:[face_recognition](https://github.com/kendryte/k230_sdk/tree/main/src/reference/fancy_poc/face_recognition)  
- gitee:[face_recognition](https://gitee.com/kendryte/k230_sdk/tree/main/src/reference/fancy_poc/face_recognition)

finger_reader: K230 finger reading project  

- github:[finger_reader](https://github.com/kendryte/k230_sdk/tree/main/src/reference/fancy_poc/finger_reader)  
- gitee[finger_reader](https://gitee.com/kendryte/k230_sdk/tree/main/src/reference/fancy_poc/finger_reader)

housekeeper  

- github：[housekeeper](https://github.com/kendryte/k230_sdk/tree/main/src/reference/fancy_poc/housekeeper)  
- gitee：[housekeeper](https://gitee.com/kendryte/k230_sdk/tree/main/src/reference/fancy_poc/housekeeper)

meta_hand  K230 gesture rendering

- gitHub：  [meta_hand](https://github.com/kendryte/k230_sdk/tree/main/src/reference/fancy_poc/meta_hand) 
- gitee: [meta_hand](https://gitee.com/kendryte/k230_sdk/tree/main/src/reference/fancy_poc/meta_hand)

meta_human  K230 Virtual Digital Human  

- github:[meta_human](https://github.com/kendryte/k230_sdk/tree/main/src/reference/fancy_poc/meta_human)  
- gitee:[meta_human](https://gitee.com/kendryte/k230_sdk/tree/main/src/reference/fancy_poc/meta_human)

multimodal_chat_robot  K230 Multimodal Chat Robot  

- github:[multimodal_chat_robot](https://github.com/kendryte/k230_sdk/tree/main/src/reference/fancy_poc/multimodal_chat_robot)  
- gitee:[multimodal_chat_robot](https://gitee.com/kendryte/k230_sdk/tree/main/src/reference/fancy_poc/multimodal_chat_robot)

## 4.3 Compiling and running programs {#43-编译及运行程序}

**This section is based on [kendryte/k230_sdk: Kendryte K230 SDK (github.com)](https://github.com/kendryte/k230_sdk/tree/main) or [k230_sdk: Kendryte K230 SDK (Gitee.com)](https://gitee.com/kendryte/k230_sdk/tree/main) The latest version of the source code implementation.**

### 4.3.1. Self-compiling image onboarding process {#431-自编译镜像上板流程}

- According to [kendryte/k230_sdk: Kendryte K230 SDK (github.com)](https://github.com/kendryte/k230_sdk/tree/main) or [k230_sdk: Kendryte K230 SDK (Gitee.com)](https://gitee.com/kendryte/k230_sdk/tree/main) Build docker containers and compile onboard image;

  ```
  # Download docker compilation image
  docker pull ghcr.io/kendryte/k230_sdk
  # You can use the following command to confirm that the docker image is pulled successfully:
  docker images | grep ghcr.io/kendryte/k230_sdk
  # Download the source code
  git clone https://github.com/kendryte/k230_sdk.git
  cd k230_sdk
  # Download toolchain Linux and RT-Smart toolchain, buildroot package, AI package etc.
  make prepare_sourcecode
  # Create a docker container, $(pwd):$(pwd) indicates that the system's current directory is mapped to the same directory inside the docker container, and maps the toolchain directory under the system to the /opt/toolchain directory inside the docker container
  docker run -u root -it -v $(pwd):$(pwd) -v $(pwd)/toolchain:/opt/toolchain -w $(pwd) ghcr.io/kendryte/k230_sdk /bin/bash
  make CONF=k230_canmv_defconfig
  ```

  

- Please wait patiently for the image to be compiled, in k230_sdk root directory/output/k230_canmv_defconfig/imagesDownload the compiled image and flash it to the SD card, flash steps reference [image flash](https://www.kendryte.com/k230_canmv/dev/zh/CanMV-K230快速入门指南.html#id5)：

  ```
  k230_canmv_defconfig/images
   ├── big-core
   ├── little-core
   ├── sysimage-sdcard.img    # SD card boot image
   └── sysimage-sdcard.img.gz # SD card boot image zip package
  ```

  

- In the docker, go to the root directory of k230_sdk and run the following command to compile the fancy poc part:

  ```
  cd src/reference/fancy_poc
  # If build_app.sh is not allowed, run chmod +x build_app.sh
  ./build_app.sh
  ```

  

- insrc/reference/fancy_poc/k230_binIn the, select the corresponding files for the poc compilation, including the elf executable running on the big core and the little core executable running on the little core;

- If the files to be copied exceed the available size of the development board, a repartitioning operation is required;

  ***Note:***

  1.sharefs is a large little core shared directory, which provides the big core with access to the little core file system by accessing the little core's own /sharefs directory. In practice, the executable programs of the big core are usually stored in the /sharefs directory, and the big core executes these programs through sharefs functionality, facilitating the development and debugging of applications on the big core; see: [Use ShareFS between K230 cores](https://www.kendryte.com/k230/dev/zh/02_applications/tutorials/K230_大小核通讯_sharefs用法介绍.html)。

  2. To ensure system space, the size of the last disk may not be enough to store all files; you can use the following command to modify the size of the last partition; see: [K230 SDK FAQ](https://www.kendryte.com/k230/dev/zh/03_other/K230_SDK常见问题解答_C.html#linux) Question 9.

  ```
  umount /sharefs/
  parted   -l /dev/mmcblk1
  # 31.3GB size refer to the disk output from the previous command line /dev/mmcblk1
  parted  -a minimal  /dev/mmcblk1  resizepart 4  31.3GB
  mkfs.ext2 /dev/mmcblk1p4
  mount /dev/mmcblk1p4 /sharefs
  ```

  

- After partitioning, reboot the development board, create a new test_poc directory under little core sharefs, choose card reader copy or scp copy, because the transfer is slower not recommended to use tftp copy;

- Choose the POC you are interested in and read [k230_sdk/src/reference/fancy_poc at main · kendryte/k230_sdk (github.com)](https://github.com/kendryte/k230_sdk/tree/main/src/reference/fancy_poc) The documentation of the different POC subdirectories is downloaded, according to the documentation instructions, and the onboarding is completed with the elf and executable files compiled above;

### 4.3.2. Compile-free mirroring process {#432-免编译镜像上板流程}

- Select [Developer Community](https://www.kendryte.com/resource) The following links are to the image burner provided by K230-Images, k230_sdk and nncase versions:

  [**K230 SDK nncase HYPACT-K230 Document (canaan-creative.com)**](https://www.kendryte.com/k230/dev/zh/03_other/K230_SDK_nncase版本对应关系.html)

  Flash Please click here [image flash](https://www.kendryte.com/k230_canmv/dev/zh/CanMV-K230快速入门指南.html#id5)。

- According to [kendryte/k230_sdk: Kendryte K230 SDK (github.com)](https://github.com/kendryte/k230_sdk/tree/main) or [k230_sdk: Kendryte K230 SDK (Gitee.com)](https://gitee.com/kendryte/k230_sdk/tree/main) Build docker containers;

  ```
  # Download docker compilation image
  docker pull ghcr.io/kendryte/k230_sdk
  # You can use the following command to confirm that the docker image is pulled successfully:
  docker images | grep ghcr.io/kendryte/k230_sdk
  # Download the source code
  git clone https://github.com/kendryte/k230_sdk.git
  cd k230_sdk
  # Download toolchain Linux and RT-Smart toolchain, buildroot package, AI package etc.
  make prepare_sourcecode
  # Create a docker container, $(pwd):$(pwd) indicates that the system's current directory is mapped to the same directory inside the docker container, and maps the toolchain directory under the system to the /opt/toolchain directory inside the docker container
  docker run -u root -it -v $(pwd):$(pwd) -v $(pwd)/toolchain:/opt/toolchain -w $(pwd) ghcr.io/kendryte/k230_sdk /bin/bash
  make mpp
  make CONF=k230_canmv_defconfig prepare_memory；
  ```

  

  mpp compilation takes much less time than image compilation;

- In the docker, go to the root directory of k230_sdk and run the following command to compile the fancy poc part:

  ```
  cd src/reference/fancy_poc
  # If build_app.sh is not allowed, run chmod +x build_app.sh
  ./build_app.sh
  ```

  

- insrc/reference/fancy_poc/k230_binIn the, select the corresponding files for the poc compilation, including the elf executable running on the big core and the little core executable running on the little core;

- If the files to be copied exceed the available size of the development board, a repartitioning operation is required;

  ***Note:***

  1.sharefs is a large little core shared directory, which provides the big core with access to the little core file system by accessing the little core's own /sharefs directory. In practice, the executable programs of the big core are usually stored in the /sharefs directory, and the big core executes these programs through sharefs functionality, facilitating the development and debugging of applications on the big core; see: [Use ShareFS between K230 cores](https://www.kendryte.com/k230/dev/zh/02_applications/tutorials/K230_大小核通讯_sharefs用法介绍.html)。

  2. To ensure system space, the size of the last disk may not be enough to store all files; you can use the following command to modify the size of the last partition; see: [K230 SDK FAQ](https://www.kendryte.com/k230/dev/zh/03_other/K230_SDK常见问题解答_C.html#linux) Question 9.

  ```
  umount /sharefs/
  parted   -l /dev/mmcblk1
  # 31.3GB size refer to the disk output from the previous command line /dev/mmcblk1
  parted  -a minimal  /dev/mmcblk1  resizepart 4  31.3GB
  mkfs.ext2 /dev/mmcblk1p4
  mount /dev/mmcblk1p4 /sharefs
  ```

  

- After partitioning, reboot the development board, create a new test_poc directory under little core sharefs, choose card reader copy or scp copy, because the transfer is slower not recommended to use tftp copy;

- Choose the POC you are interested in and read [k230_sdk/src/reference/fancy_poc at main · kendryte/k230_sdk (github.com)](https://github.com/kendryte/k230_sdk/tree/main/src/reference/fancy_poc) or [src/reference/fancy_poc · kendryte/k230_sdk - Code Cloud - Open Source China (gitee.com)](https://gitee.com/kendryte/k230_sdk/tree/main/src/reference/fancy_poc) The documentation of the different POC subdirectories is downloaded, according to the documentation instructions, and the onboarding is completed with the elf and executable files compiled above;

> **＠You**：
>
> The AI Demo and Fancy POC sections are designed to demonstrate the powerful performance and wide application scenarios of the K230 in the AI field. Although we provide the relevant source code for users' reference, these sources are mostly based on implementations of specific Demo or POC task scenarios.
>
> For users who want to understand the K230 AI development process in depth, recommended learning [Chapter 5](https://www.kendryte.com/ai_docs/zh/main/fast_learn) and [Chapter 6](https://www.kendryte.com/ai_docs/zh/main/K230_Fancy_POC概述.html#teach_ai) In these two chapters, we describe multimedia applications of K230, AI inference process and artificial intelligence development process based on K230 in detail, and we analyze the AI development knowledge of K230 from the code level.