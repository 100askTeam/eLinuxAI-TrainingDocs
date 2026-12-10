---
sidebar_position: 20
---

# Stream YUV and encoded video over USB UVC

## Overview {#概述}

This article will explain how to implement USB camera function on the k230 development board. That is, connect the K230 development board to a computer, the computer can play through the player the images captured by the K230 camera.

## 1. Environmental preparedness {#1-环境准备}

### 1.1 Hardware environment {#11-硬件环境}

- K230-UNSIP-LP3-EVB-V1.0/K230-UNSIP-LP3-EVB-V1.1
- Ubuntu PC 20.04
- Typec USB cable &#42;1 at least
- USB TypeC to Ethernet (if using TFTP boot and NFS file system)
- One net line
- SD card (if booting with SD card or software needs to access SD card)

### 1.2 Software environment {#12-软件环境}

The tool chains are provided in k230_sdk, in the following paths.

- Big core rt-samrt tool chain

``` shell
k230_sdk/toolchain/riscv64-linux-musleabi_for_x86_64-pc-linux-gnu
```

- Little Core Linux Toolchain

``` shell
k230_sdk/toolchain/Xuantie-900-gcc-linux-5.10.4-glibc-x86_64-V2.6.0
```

You can also download the tool chain from the following link

``` shell
wget https://download.rt-thread.org/rt-smart/riscv64/riscv64-unknown-linux-musl-rv64imafdcv-lp64d-20230222.tar.bz2
wget https://occ-oss-prod.oss-cn-hangzhou.aliyuncs.com/resource//1659325511536/Xuantie-900-gcc-linux-5.10.4-glibc-x86_64-V2.6.0-20220715.tar.gz
```

## 2. SDK UVC demo experience {#2-sdk-uvc-demo体验}

### 2.1 release sdk compile firmware, flash firmware {#21-release-sdk编译固件烧录固件}

Refer to the sections "Building the Environment" and "Getting Started with the Development Board" for descriptions.

### 2.2 Executing commands test demo {#22-执行命令测试demo}

Refer to the K230_SDK_Demo User Guide 2.9 UVC_demo section

## 3. How to develop UVC functionality {#3-如何开发uvc功能}

### 3.1 USB/UVCAgreement {#31-usbuvc协议}

### 3.1.1 USB protocol {#311-usb协议}

USB protocol is a very common interface, and there is a lot of information on the Internet. This article describes only some of the points I think helpful to understand USB protocol.

USB2.0 has 4 wires,VBUS/GND/D+/D-Low speed/full speed uses 3.3V voltage, high speed uses 400mV voltage. In addition to transmitting data, differential signal transmission.0/1In addition to signals, other voltage combinations can be used as speed identification, idle, reset, wake signals, etc.

PHY can be understood as doing a parallel sequence operation, turning the UTMI+ signal into aD+/D-Differential signal.

![usb_phy](../../../../../../../docs/CanaanK230/part2/part1/${images}/usb_phy.png)

In theory, two data signals could be controlled by gpio, but the protocol is too complex and the gpio changes too slowly.SPI/SDIO/UART/IICUSB controllers are designed to provide the software with the interfaces necessary for the software to work, and to allow the software to do as little as possible.USB controllers are designed to provide the hardware with the functions of the protocol as much as possible, such as speed negotiation, automatic response packets after receiving data packets, etc. Provide some register interfaces to inform the software of the current USB communication status. Of course, the most important thing is to provide an interface for data transfer, so that the software can receive and send different data, which is usually sent using DMA.

USB data transfer is based on packets as the basic unit. The following figure shows the composition of the package

![packet](../../../../../../../docs/CanaanK230/part2/part1/${images}/usb_packet.png)

The PID determines the type of packet, token packet, data packet, handshake packet, and special packet, and different packet types contain different field components, for example, a data packet contains only PID+ data + CRC, and a handshake packet only PID.

The package consists of transactions, token package + data package (optional) + handshake package (optional). The following figure shows the USB interaction information captured by Nanjing Xinheng USB2.0 High Speed Bus Analyzer, if you want to capture data on USB line, this instrument is recommended.

![transaction](../../../../../../../docs/CanaanK230/part2/part1/${images}/usb_transaction.png)

The first is the enumeration transfer, which includes the SETUP transaction, dataIN/OUTServices, statusIN/OUTService. The next is synchronous transmission, which includes data IN service.

Transmissions consist of single or multiple transactions and there are four types of transmissions:

Control transmission - In the enumeration phase, all USB devices connected to the host require a unified protocol to identify all USB device types. The USB controller initially leaves the endpoint 0 as the bidirectional control endpoint.

![control](../../../../../../../docs/CanaanK230/part2/part1/${images}/usb_control.png)

Intermittent transmission - small data volumes and discontinuity, and high time requirements. E.g. mouse keyboard.

![interrupt](../../../../../../../docs/CanaanK230/part2/part1/${images}/usb_interrupt.png)

Synchronous transmission - large data volumes, continuous, and real-time requirements. For example, USB camera devices.

![iso](../../../../../../../docs/CanaanK230/part2/part1/${images}/usb_iso.png)

Bulk transfer - used for large data volumes but without real-time requirements. For example, USB devices.

![bulk](../../../../../../../docs/CanaanK230/part2/part1/${images}/usb_bulk.png)

The USB protocol stack of an operating system such as Linux provides an interface for these four modes of transmission.

### 3.1.2 UVC protocol {#312-uvc协议}

### 3.1.2.1 UVC descriptors {#3121-uvc描述符}

USB descriptors are used to let hosts know about the properties of the device. When the device is connected to the host, the host sends a request command that is supported by all devices. Common descriptors include device descriptors, configuration descriptors, interface descriptors, endpoint descriptors, and string descriptors. Different device types may define unique descriptors to extend the description of the device.

On windows you can use UsbTreeView software to view the USB device descriptor. The following diagram shows a UVC device with its descriptors overall layout.

![usb_uvc_layout](../../../../../../../docs/CanaanK230/part2/part1/${images}/usb_uvc_layout.png)

In the displayer layout, the first item is the device descriptor, followed by the configuration descriptor, and the device has a configuration descriptor. The configuration descriptor is followed by an interface associated descriptor IAD, which has a video control interface VC and N video stream interfaces.

The video control interface includes the video control interface verbal descriptor, input terminal descriptor, processing unit descriptor, encoding unit descriptor, output terminal descriptor, breakpoint descriptor.

The video stream interface consists of an interface and its corresponding alternate settings.

The host end through the video control interface descriptor, can know the topology of the UVC camera, and control. For example, the processing unit PU, including backlight, contrast, color, etc. adjustment, the host end first through the descriptor is informed what are adjustable items, then interact with the UVC device to learn the control range information.

![usb_unit](../../../../../../../docs/CanaanK230/part2/part1/${images}/usb_unit.png)

### 3.1.2.2 UVC video stream format selection {#3122-uvc视频流格式选择}

The VS interface contains many Formats (YUV/MJPEG/H264The process of setting parameters requires consultation between the host and USB device, and the consultation process is shown in the following diagram:

![usb_vs](../../../../../../../docs/CanaanK230/part2/part1/${images}/usb_vs.png)

Process description:

- Host first sends the desired settings to the USB device (PROBE)
- The device changes the Host expectations within its own capabilities and returns to the Host (PROBE)
- The host decides if the setting is feasible, and commits it.
- Set the current interface settings to a certain setting

### 3.1.2.3 UVC video stream load {#3123-uvc视频流负载}

![uvc_payload](../../../../../../../docs/CanaanK230/part2/part1/${images}/uvc_payload.png)

The payload data is a set of data that is sent to the host computer by a USB device.

The payload header fixes the first 2 bytes and the extension after it. Focus on FID - different formats have different specifications. But all formats use this bit to switch between 0 and 1 to identify a new frame of image data.

![uvc_payload](../../../../../../../docs/CanaanK230/part2/part1/${images}/uvc_payload_header.png)

### 3.2 Linux driver layer {#32-linux驱动层}

The K230 SDK is designed to put video audio function on big core RTT for performance. USB function on Linux is mature, so UVC function based on Linux development, through inter-kernel mapi communication to obtain big core video data.

![uvc_payload](../../../../../../../docs/CanaanK230/part2/part1/${images}/uvc_framework.png)

### 3.2.1 Controller drive {#321-控制器驱动}

![usb_gadget](../../../../../../../docs/CanaanK230/part2/part1/${images}/usb_gadget.png)

The K230 integrates the USB module of Sinse Technology,linux/drivers/usb/dwc2The directory is the driver for the controller.

The current SDK design UVC fixed use USB1, and Otg identified as device mode by ID signal.

platform.c, which makes some sort of reset, registration abort, configuration parameters, etc. USB of SDK, by default, supports the Buffer DMA mode. The Scatter Gate DMA mode enhances ISO transmission performance, and the HOST mode does not support HUB.

Gadget.c, focusing on the driver, dwc2_gadget_init to initialise important structures, gadget.ops and ep.ops. Usb_ep_ops Que is a request for data receipt and dispatch, which is actually placed in a processing chain. The USB will process requests on these chains and report back.

``` c
//Equipment tree
usbotg1: usb-otg@91540000 {
    compatible = "kendryte,k230-otg";
    reg = <0x0 0x91540000 0x0 0x10000>;
    interrupt-parent = <&intc>;
    interrupts = <174>;
    g-rx-fifo-size = <512>;
    g-np-tx-fifo-size = <64>;
    g-tx-fifo-size = <512 1024 64 64 64 64>;
    dr_mode = "otg";
    otg-rev = <0x200>;
};
```

### 3.2.2 Gadget drivers {#322-gadget驱动}

Source code is located atlinux/drivers/usb/gadget

- legacy: entry for the entire Gadget device drive.driver/usb/gadget/legacyThe driver samples for common USB devices are given below. Their function is to configure the USB device descriptor information, provide a usb_composite_driver, and then register it in the composite layer. They can also be dynamically created via functionfs, which is more flexible, and the USB gadget demo provided by K230 uses this method.
- functions: function drivers for various usb subclass devices.driver/usb/gadget/functionsThe following files are used to create the USB interface: uvc_video.c, uvc_v4l2.c, uvc_queue.c, uvc_configfs.c, f_uvc.c

The K230 UVC has little modification to the gadget driver layer, only ports H264 format support functionality and extension modules.

Add USB Gadget Framework to Linux Compilation Kernel

``` shell
-> Device Drivers
    -> USB support
        -> USB Gadget Support
```

![udc_linux_menuconfig](../../../../../../../docs/CanaanK230/part2/part1/${images}/udc_linux_menuconfig.png)

![uvc_linux_menuconfig](../../../../../../../docs/CanaanK230/part2/part1/${images}/uvc_linux_menuconfig.png)

uvc involves the functionality of v4l2 modules, and also needs to add media framework

``` shell
-> Device Drivers
    -> Multimedia support
        -> Media core support
            -> Media core support
```

![media_linux_menuconfig](../../../../../../../docs/CanaanK230/part2/part1/${images}/media_linux_menuconfig.png)

### 3.3 Application layer {#33-uvc-gadget应用层}

From the K230 SDK design architecture, it can be seen that the difference between the K230 UVC functionality and the simple Linux UVC functionality is that video data is obtained from the big core RTT via inter-kernel communication.

K230 UVC application layer code location:cdk/user/mapi/sample/camera

Source code file description:

application.c - Main function

camera.c - Provides camera object operations, can containuvc/uacControl of

frame_cache.c - Managing complex buffers

kstream.c - Implement video streaming

kuvc.c - Implement kuvc object operations

sample_venc.c - Get encoded images from big core via mapi

sample_yuv.c - Gets the YUV image from big core via mapi

uvc-gadget.c - Implementation of uvc device operations

The debugging step is to first port the uvc_app on Linux, run the standalone function on Linux, that is, play the fixed image data. Then debug the function to play the real camera image data.

The following is a flowchart of the design of K230 UVC APP

![uvc_app_flow](../../../../../../../docs/CanaanK230/part2/part1/${images}/uvc_app_flow.png)

uvc app is mostly a common operation and more information is available on the Internet. This is about K230 private operations, focusing on the processing of the venc_normalp_classic function.

- First, configure the vicap device property information, including camera type, etc.
kd_mapi_vicap_set_dev_attr
- k_vicap_sensor_info
- Calculate the required vb buffer size based on the image to be exported from vicap and distribute the buffer kd_mapi_media_init
- Configure channel properties, including resolution of output, format, etc. kd_mapi_vicap_set_chn_attr
- kd_mapi_vicap_start
  - Get a frame of an image kd_mapi_vicap_dump_frame
  - Release image buffer kd_mapi_vicap_release_frame
- Initialization of vinc modules, including code format, frame, resolution etc. kd_mapi_venc_init
- kd_mapi_venc_registercallback : Callback function after registration coding is completed
- Enables H264 GOP spacing to create IDR frames kd_mapi_venc_enable_idr
- kd_mapi_venc_start
- kd_mapi_venc_bind_vi
  - get_venc_stream

### 3.4 Reference material for learning recommendations {#34-参考资料学习推荐}

- [USB2.0 Official Document Download](https://www.usb.org/document-library/usb-20-specification)
- [UUV1.1 Official document download](https://www.usb.org/document-library/video-class-v11-document-set)
- [UUV1.5 Official document download](https://www.usb.org/document-library/video-class-v15-document-set)
- [USB Chinese Network](https://www.usbzh.com/article/forum-12.html)
