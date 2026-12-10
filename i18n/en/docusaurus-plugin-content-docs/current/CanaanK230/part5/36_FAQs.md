---
sidebar_position: 36
---
# Frequently asked questions

## 1. Hardware type questions {#1硬件类问题解答}

## 2. SDK type questions and answers {#2sdk类问题解答}

### 2.1 IDE can't connect to Canmv-K230 development board {#21-ide无法联接canmv-k230开发板}

1, please ensure that the development board both USB ports are connected to the computer. ![CanMV-K230-poweron](../../../../../../docs/CanaanK230/part5/${images}/CanMV-K230-poweron-1721614962756-1.png)

2,TF card flash firmware is firmware "CanMV-K230_micropython" starts, flash other firmware cannot be connected.

Device Manager is the device manager for your computer. ![CanMV-K230-micropython-serial](../../../../../../docs/CanaanK230/part5/${images}/CanMV-K230-micropython-serial-1721614966597-3.png)

If there is a device with an USB serial device (COMxx), reconnect the USB if not. If not, replace the USB cable.

### 2.2 Where is the virtual USB drive? How to use it? {#22-虚拟u盘在哪如何使用}

Canmv image after version V0.5 support virtual USB drives, which virtualize the TF card as a USB drive, and can be operated on the TF as a USB drive. ![virtual_Udisk](../../../../../../docs/CanaanK230/part5/${images}/virtual_Udisk-1721614968477-5.png)

By default, the micropython example is stored in the USB flash drive. It is recommended to use the example here, as it ensures that the image is consistent with the example version.

## 3. NNcase-type questions {#3nncase类问题解答}

## 4.AI demo type questions and answers {#4ai-demo类问题解答}

## 5.IDE Class Questions and Answers {#5ide-类问题解答}

### 5.1 IDE displays low image frame rate {#51-ide-显示的图像帧率很低}

The default source of the IDE display image is the reflection of the VideoOutput module, fixed at 1080P when using HDMI, and due to the USB transfer speed limitation, the frame rate can only reach 15-20FPS.

The image.compress_for_ide() function can be used to send a specified image, refer to camera_480p.py in the example, using a hardware encoder to send 480P images can reach 30FPS, you need to note that hardware encoders have certain requirements for the image, in general there are a few points

1. The image source must be vb (images obtained through sensor.snapshot() meet this requirement)
2. All the planer physical addresses of the image buffer must be aligned 4096 (images obtained through sensor.snapshot() meet this requirement)
3. The image must be in the format YUV420SP/YUV422SP/ARGB8888/BGRA8888 The four types

If the image does not meet the above requirements, compress_for_ide will use CPU to encode, which may result in a lower frame rate.