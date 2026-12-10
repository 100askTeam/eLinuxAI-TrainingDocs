---
sidebar_position: 3
---
# K230 SDK development guide

## 1. Overview {#1概述}

The K230 SDK is a software development kit for the K230 development board, containing the source code, toolchain and other related resources needed to develop a Linux&RT-smart dual-core isotopic system. This section mainly describes the files in the SDK and how to develop them.

```
ubuntu@ubuntu2004:~/k230_sdk$ ls
board      Kconfig.board      Kconfig.wifi  output          repo.mak
configs    Kconfig.memory     LICENSE       parse.mak       src
defconfig  Kconfig.storage    Makefile      prepare_memory  toolchain
Kconfig    Kconfig.toolchain  Memory        README.md       tools
```

- board: describes the rules for generating mirrored boards
- configs: board-level configuration files
- toolchain: RISC-V toolchain
- tools: additional tools (docker, ota, etc.)
- src: (common public, big core rt-smart, little core Linux, AI, etc. source code)

## 2.RT-smart big core development {#2rt-smart大核开发}

This article focuses on the multimedia component of the system drive and application development. The big core source directory is as follows:

```
ubuntu@ubuntu2004:~/k230_sdk/src/big$ ls
kmodel  mpp  nncase  rt-smart  unittest  utils
```

- kmodel: chip-side model inference file
- mpp: Multimedia-related drivers and applications
- nncase: Chip-end model inference framework
- rt-smart: Big core system source code
- unittest: unit testing framework (allows developers to write test programs using a unified interface)
- utils: additional libraries

All multimedia drivers and application examples are stored in the mpp directory, and you can modify the files in this directory if you need to develop multimedia applications or drivers.

Store the source code of a hybrid OS based on RT-Thread OS in the rt-smart directory.

![smart_arch_full.drawio](../../../../../../docs/CanaanK230/part2/${images}/smart_arch_full.drawio-1725882551230-2.png)

### 2.1 MPP system development {#21-mpp系统开发}

The documents under the mpp directory are as follows:

```
ubuntu@ubuntu2004:~/k230_sdk/src/big/mpp$ ls
build_env.sh  include  kernel  middleware  README.md  userapps
```

- build_env.sh: compile script
- include: mpp-related header files (containing the multimedia types used by the drive)
- kernel: multimedia-related drivers (camera, display, etc.)
- userapps: user-state applications (containing programs in the k230 end-side system)



The following sections describe the files in each mpp directory and their purpose.

**Introduction to the include directory**

This directory contains header files that are available for both applications and drivers.

```
ubuntu@ubuntu2004:~/k230_sdk/src/big/mpp/include$ ls
comm  ioctl  k_errno.h  k_module.h  k_type.h
```

- comm: This directory stores the multimedia-related driver type definitions, and applications can access this header file to find the driver type definitions and use the corresponding driver files.

```
ubuntu@ubuntu2004:~/k230_sdk/src/big/mpp/include/comm$ ls
k_acodec_comm.h        k_cipher_comm.h     k_nonai_2d_comm.h  k_venc_comm.h
k_adec_comm.h          k_connector_comm.h  k_payload_comm.h   k_vicap_comm.h
k_aenc_comm.h          k_dewarp_comm.h     k_pm_comm.h        k_video_comm.h
k_ai_comm.h            k_dma_comm.h        k_sensor_comm.h    k_vo_comm.h
k_ao_comm.h            k_dpu_comm.h        k_sys_comm.h       k_vvi_comm.h
k_audio_comm.h         k_isp_comm.h        k_vb_comm.h        k_vvo_comm.h
k_autoconf_comm.h      k_log_comm.h        k_vdec_comm.h
k_board_config_comm.h  k_mmz_comm.h        k_vdss_comm.h
```

> If you want to add a new drive, modify the header file for the drive, add the driver description and number, etc.

- ioctl: This directory stores a list of all multimedia drives that use the ioctl command.

```
ubuntu@ubuntu2004:~/k230_sdk/src/big/mpp/include/ioctl$ ls
k_connector_ioctl.h  k_fft_ioctl.h  k_ioctl.h  k_pm_ioctl.h  k_sensor_ioctl.h
```

- k_errno.h: Definition of multimedia-related error codes.
- k_module.h: Definition of multimedia-related data types.
- k_type.h: System data type definition.



**Introduction to the kernel directory**

This directory contains multimedia related driver files.

> Note: All driver implementations in the kernel are registered on the system that generates the k230 chip.

```
ubuntu@ubuntu2004:~/k230_sdk/src/big/mpp/kernel$ ls
connector  fft  include  lib  Makefile  mediafreq  mpp.mk  pm  rt-smart.mk  sensor
```

- connector: Contains the display-related drivers in the multimedia drive. If you want to add a new display driver, you can add driver files under this directory.

```
ubuntu@ubuntu2004:~/k230_sdk/src/big/mpp/kernel/connector/src$ ls
connector_comm.c  connector_dev.h  ili9806.c  st7701.c
connector_dev.c   hx8399.c         lt9611.c   virtdev.c.c
```

- fft: Contains fft-related drivers.

```
ubuntu@ubuntu2004:~/k230_sdk/src/big/mpp/kernel/fft/src$ ls
fft_dev.c
```

- include: The compiler profile for the RT thread in GCC, usually not required to be modified.

```
ubuntu@ubuntu2004:~/k230_sdk/src/big/mpp/kernel/include$ ls
cconfig.h
```

- lib: Multimedia-related driver dependency files.

```
ubuntu@ubuntu2004:~/k230_sdk/src/big/mpp/kernel/lib$ ls
libaudio.a      libdma.a  liblog.a        libpm.a      libvb.a     libvo.a   libvvo.a
libcmpi.a       libdpu.a  libmediafreq.a  libsensor.a  libvdss.a   libvpu.a
libconnector.a  libfft.a  libmmz.a        libsys.a     libvicap.a  libvvi.a
```

- mediafreq: multimedia timer service, a high-precision timer, where applications can specify interval requests and accept timer information to obtain time-related parameters.

```
ubuntu@ubuntu2004:~/k230_sdk/src/big/mpp/kernel/mediafreq/src$ tree
.
├── media_freq_mod.c
└── sysctl
    └── sysctl_media_clock
        ├── sysctl_media_clk.c
        └── sysctl_media_clk.h

2 directories, 3 files
```

- pm: k230 SOC power domain driver.

```
ubuntu@ubuntu2004:~/k230_sdk/src/big/mpp/kernel/pm/src$ ls
pm_core.c    pm_domain_cpu.c   pm_domain_dpu.c  pm_domain_kpu.c
pm_domain.c  pm_domain_disp.c  pm_domain.h      pm_domain_vpu.c
```

- sensor: Contains the camera-related drivers in the multimedia drive. If you want to add a new camera driver, you can add a new driver file under this directory.

```
buntu@ubuntu2004:~/k230_sdk/src/big/mpp/kernel/sensor/src$ ls
gc2053.c           ov5647_drv.c    sensor_comm.c      xs9950_csi1_drv.c
gc2093.c           ov9286_drv.c    sensor_dev.c       xs9950_csi2_drv.c
imx335_drv.c       ov9732_drv.c    sensor_dev.h
ov5647_csi1_drv.c  sc035hgs_drv.c  xs9922b_drv.c
ov5647_csi2_drv.c  sc201cs_drv.c   xs9950_csi0_drv.c
```



**Middleware Directory Introduction**

This directory contains multimedia middleware related content, such as unpacks, rtsp, ffmpeg, and ports of libraries or protocols.

```
ubuntu@ubuntu2004:~/k230_sdk/src/big/mpp/middleware$ tree -L 2
.
├── Makefile
├── mpp.mk
├── rt-smart.mk
├── sample
│   ├── Makefile
│   ├── sample_demuxer
│   ├── sample_muxer
│   ├── sample_player
│   ├── sample_rtspclient
│   ├── sample_rtsppusher
│   └── sample_rtspserver
└── src
    ├── ffmpeg
    ├── kdmedia
    ├── live555
    ├── Makefile
    ├── mp4_format
    ├── mp4_player
    ├── rtsp_client
    ├── rtsp_pusher
    ├── rtsp_server
    └── x264

17 directories, 5 files
```



**Introduction to the userapps directory**

This directory contains the APIs, dependencies, and applications used for user states.

```
ubuntu@ubuntu2004:~/k230_sdk/src/big/mpp/userapps$ ls
api  lib  sample  src
```

- api: Contains all available api headers for the application, referring to the multimedia-related API reference manual.

```
ubuntu@ubuntu2004:~/k230_sdk/src/big/mpp/userapps/api$ ls
mpi_adec_api.h    mpi_connector_api.h  mpi_isp_api.h       mpi_vb_api.h     mpi_vo_api.h
mpi_aenc_api.h    mpi_dewarp_api.h     mpi_nonai_2d_api.h  mpi_vdec_api.h   mpi_vvi_api.h
mpi_ai_api.h      mpi_dma_api.h        mpi_pm_api.h        mpi_vdss_api.h
mpi_ao_api.h      mpi_dpu_api.h        mpi_sensor_api.h    mpi_venc_api.h
mpi_cipher_api.h  mpi_fft_api.h        mpi_sys_api.h       mpi_vicap_api.h
```

- lib: Contains all dependency files needed by the application.

```
ubuntu@ubuntu2004:~/k230_sdk/src/big/mpp/userapps/lib$ ls
lib3a.a                 libcam_device.a       libdpu.a      libsensor.a        libvdec.a
libadec.a               libcam_engine.a       libebase.a    libstart_engine.a  libvdss.a
libaenc.a               libcameric_drv.a      libfft.a      libswitch.a        libvenc.a
libai.a                 libcameric_reg_drv.a  libfpga.a     libsys.a           libvicap.a
libao.a                 libcipher.a           libhal.a      libt_common_c.a    libvideo_in.a
libauto_ctrol.a         libcmd_buffer.a       libisi.a      libt_database_c.a  libvirtual_hal.a
libbinder.a             libcommon.a           libisp_drv.a  libt_json_c.a      libvo.a
libbuffer_management.a  libconnector.a        liboslayer.a  libt_mxml_c.a      libvvi.a
libcam_caldb.a          libdma.a              libpm.a       libvb.a
```

- sample: contains all the sample programs supported by k230.

```
ubuntu@ubuntu2004:~/k230_sdk/src/big/mpp/userapps/sample$ ls
elf                    sample_canaan_uart_tx  sample_gpio                      sample_vdd_r
fastboot_app           sample_cipher          sample_log                       sample_vdec
fastboot_elf           sample_csc             sample_mcm                       sample_vdss
linker_scripts         sample_dma             sample_mmz                       sample_vdv
Makefile               sample_dma_bind        sample_nonai_2d                  sample_venc
mpp.mk                 sample_dpu             sample_otp                       sample_vicap
opencv_camera_test     sample_dpu_vicap       sample_pm                        sample_vicap_100ask
rt-smart.mk            sample_dpu_vo          sample_pwm                       sample_virtual_vio
sample_adc             sample_dw200           sample_sensor_otp                sample_vo
sample_audio           sample_face_ae         sample_triple_camera_facedetect  sample_wdt
sample_av              sample_face_detect     sample_ts
sample_canaan_uart_rx  sample_fft             sample_vb
```

- src: This directory stores the external profile files used by all multimedia applications.

```
ubuntu@ubuntu2004:~/k230_sdk/src/big/mpp/userapps/src$ tree -L 2
.
├── cipher
│   ├── Makefile
│   └── mpi_cipher.c
├── connector
│   ├── Makefile
│   └── mpi_connector.c
├── fft
│   ├── Makefile
│   └── mpi_fft.c
├── Makefile
├── mpp.mk
├── pm
│   ├── Makefile
│   └── mpi_pm.c
├── rt-smart.mk
└── sensor
    ├── config
    ├── dewarp
    ├── Makefile
    ├── mpi_sensor.c
    └── mpi_sensor_type_to_mirror.c

7 directories, 14 files
```

### 2.2 Rt-smart system development {#22-rt-smart系统开发}

```
ubuntu@ubuntu2004:~/k230_sdk/src/big/rt-smart$ ls
init.sh  kernel  maix3_toolchain.sh  README.md  smart-env.sh  tools  userapps
```

- **init.sh** Initialization scripts, usually used to set environment variables or execute some commands required at startup.
- **kernel**: Kernel-related folder containing the source code and configuration files for the operating system kernel.
- **maix3_toolchain.sh**: Toolchain script, which may be used to configure and install compiler toolchains, especially for development on the Maix3 platform.
- **README.md**: Project description document, providing basic information on the project, installation steps, methods of use, etc.
- **smart-env.sh** Environment Configuration Script: A script for setting the variables and paths required by the development environment.
- **tools**: Tool folder containing various development and debugging tools.
- **userapps** User Application Folder: The user application folder that stores the user-developed application code.

## 3.Linux little core development {#3linux小核开发}

The files in the little core directory consist of three folders: buildroot, linux kernel, and uboot.

```
ubuntu@ubuntu2004:~/k230_sdk/src/little$ ls
buildroot-ext  linux  uboot  utils
```

If you need to add a buildroot package or modify the buildroot program, you can modify the files in the buildroot-ext directory.

If you need to add a new Linux little core driver or modify the content of Linux, you can edit the files in the Linux directory.

If you need the uboot little core driver or want to modify the contents of uboot, you can modify the files in the uboot directory.

> Note: uboot is needed to boot big core rt-smart!



The buildroot-ext directory is as follows:

```
board：包含特定开发板的配置文件和支持文件，用于定义不同硬件平台的构建选项。
configs：存放各种预定义的配置文件，这些文件可以用来快速生成特定的构建环境。
dl：下载目录，存放构建过程中下载的源代码和其他资源文件。
package：包含所有软件包的定义和构建脚本，每个软件包都有自己的子目录。
patches：存放需要应用到源代码的补丁文件，用于修正或增强功能。
buildroot-9d1d4818c39d97ad7a1cdf6e075b9acae6dfff71：这是一个特定版本的Buildroot源代码目录，包含该版本的所有文件和代码。
```

> Note: Example programs that run in the small nucleus of linux, such as lvgl, i2c-tool, are managed through buildroot.



Linux directory is standard Linux, below is a brief introduction to the device tree, configuration files and other information.

The Linux device tree directory for the K230 is:

```
k230_sdk/src/little/linux/arch/riscv/boot/dts/kendryte
```

This directory contains all device tree files supported by the K230.



The K230 kernel configuration directory is:

```
k230_sdk/src/little/linux/arch/riscv/configs
```

This directory contains the configuration files for the K230.



> If you want to add drivers to the Linux little core, you can do so using the standard Linux drivers. Currently, the drivers used in Linux little core include:
>
> - Network drive (Ethernet, WiFi)
> - TF card drive
> - USB drive
> - Display drivers



The uboot directory is the standard uboot, its main function is to boot the rt-smart kernel Linux kernel. Below is a brief introduction to the device tree, configuration files, etc.

The uboot device tree directory for K230 is:

```
k230_sdk/src/little/uboot/arch/riscv/dts
```

This directory contains the uboot device tree files, which are files starting with k230 for configuration files supported by K230.



The K230 kernel configuration directory is:

```
k230_sdk/src/little/uboot/configs
```

This directory contains the uboot configuration files, which for K230 supported configurations are files beginning with k230.



## 4.AI Application Development {#4ai应用开发}

If you want to develop AI applications, you can learn from the example programs in this directory.

```
ubuntu@ubuntu2004:~/k230_sdk/src/reference$ ls
ai_poc  business_poc  fancy_poc
```

- ai_poc: AI basic demo program
- business_poc: Smart Door Lock Sample Program
- fancy_poc: Multi-scene application authentication.



**ai_poc**: Contains human face, human body, hand, car plate, word continuation, voice, dms and other modules, contains classification, detection, division, recognition, tracking, single object distance measurement and many other functions. Specific compilation use please see the K230 AI Demo Introduction.

```
ubuntu@ubuntu2004:~/k230_sdk/src/reference/ai_poc$ ls
anomaly_det           face_detection     head_detection         pose_detect         sq_handkp_ocr
build_app.sh          face_emotion       helmet_detect          pose_det_rtsp_plug  sq_handreco
bytetrack             face_gender        k230_bin               pphumanseg          traffic_light_detect
cmake                 face_glasses       kws                    puzzle_game         translate_en_ch
CMakeLists.txt        face_landmark      licence_det            segment_yolov8n     tts_zh
crosswalk_detect      face_mask          licence_det_rec        self_learning       vehicle_attr
dec_ai_enc            face_mesh          llamac                 shell               version
demo_mix              face_parse         nanotracker            smoke_detect        virtual_keyboard
distraction_reminder  face_pose          object_detect_yolov8n  space_resize        vi_vo
dms_system            face_verification  ocr                    sq_hand_det         yolop_lane_seg
dynamic_gesture       falldown_detect    person_attr            sq_handkp_class
eye_gaze              finger_guessing    person_detect          sq_handkp_det
face_alignment        fitness            person_distance        sq_handkp_flower
```



**fancy_poc**: Includes projects such as multimodal_chat_robot, meta_human, meta_hand and finger_reader. For compilation use, see K230 Fancy POC Introduction.

```
ubuntu@ubuntu2004:~/k230_sdk/src/reference/fancy_poc$ ls
ai_scale      cmake           face_recognition  housekeeper  meta_human             version
build_app.sh  CMakeLists.txt  finger_reader     meta_hand    multimodal_chat_robot  vi_vo
```



**business_poc**: Smart door lock integrated project demonstration, this project integrates UI, face detection, face recognition, face registration function program, specific compilation use please see the K230 scenario practice - smart door lock POC.

```
ubuntu@ubuntu2004:~/k230_sdk/src/reference/business_poc$ ls
dictionary_pen_poc  doorlock  doorlock_ov9286  peephole
```

