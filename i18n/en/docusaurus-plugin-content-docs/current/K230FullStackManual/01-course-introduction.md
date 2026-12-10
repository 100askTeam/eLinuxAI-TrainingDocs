---
sidebar_position: 2
title: "Course overview"
description: "K230 Embedded AI Full-Stack Development Handbook: Course overview"
toc_max_heading_level: 3
---

# Course overview

> Adapted from the K230 Development Manual, version 1.0 (November 30, 2024). The text, tables, sample code, and figures come from the original manual.

## Course content {#课程内容}

RT-Thread Smart is a hybrid operating system based on the RT-Thread operating system, known as rt-smart for short, which separates applications from the kernel to form independent user-state applications with independent address spaces (the independent address space of 4G on 32-bit systems).

Compared to conventional RTOSs such as FreeRTOS, rt-smart supports kernel state, user state isolation, isolation between user programs, and is more robust and reliable: it does not crash the entire system because of one app.

Compared to Linux, rt-smart code is more streamlined, starts faster, and is more suitable in many scenarios, such as products that require fast startup: car cameras, smart door locks, etc.

As an excellent domestic operating system, rt-smart's code structure is not as bulky and complex as Linux, and is particularly suitable for higher education institutions to use it to teach operating system courses.

The course contains the following:

rt-smart is a thread development tool similar to rt-thread, which allows threads to synchronize and exclude each other.

② rt-smart's kernel features, such as microkernel features

3. rt-samrt APP development: user process, thread development

rt-smart driver development

## Hardware platform {#硬件平台}

**Hardware resources:**

The DshanPI-CanMV development board is a RSIC-V AI development board designed by 100ASK for AI application development, mainly for learning how to use the K230 chip of 100ASK for big little core project development and embedded AI application development. The DshanPI-CanMV development board uses the latest generation SoC chip K230 in the Canaan Kendryte® series of AIoT chips. The chip adopts a new multi-isomer unit accelerated computing architecture, integrates two RISC-V high-energy-efficient computing cores, and incorporates a new generation of KPU (Knowledge Process Unit) intelligent computing unit, with multi-precision AI computing power, broadly supports general AI computing framework, and the utilization rate of some typical networks exceeds 70%.

The chip has a wide variety of external interfaces and several dedicated hardware acceleration units for 2D, 2.5D, scalar, vector, graphics, etc., which can accelerate the entire process of computing for a variety of computing tasks such as images, video, audio, AI, etc., and has low latency, high performance, low power consumption, fast startup, high security and many other features.

![K230 Embedded AI Full Stack Development Manual - 002](../../../../../docs/K230FullStackManual/images/image-002.png)

**Detailed description:**

DshanPI-CanMV adopts core module + base board design, extending interface rich, to a great extent play the advantage of K230 high performance, can be directly used for various intelligent products development, accelerating product launch.

| Characteristics | Description |
| --- | --- |
| Processor | Kendryte K230 |
| Memory | 512MB/1GB/2GB LPDDR3 |
| Storage | 8GB/32GB EMMC |
| WIFI / Bluetooth | Antenna: 2.4GHz |
| Video output | MIPI display (MIPI DSI) |
| Video input | 3-way MIPI camera (MIPI CSI &#42;3) |
| Audio input | MIC head |
| Audio output | Headphones |
| USB interface | 3-port USB-TypeA |
| Other connectors | TF card slot · JTAG debugging port |

**Application of the development board diagram:**

CANMV V2

![K230_03(1)](../../../../../docs/K230FullStackManual/images/K230_03(1).jpg)

CANMV V3

![image-20260810143713984](../../../../../docs/K230FullStackManual/images/image-20260810143713984.png)

## Introduction of the teacher {#师资介绍}

100ASK was founded in 2012, but founder Wei Dongshan has been training embedded software since 2008, and has been doing so for 15 years.

This course was created by the 100ASK team and is presented by Wei Dongshan.

Wei Dongshan Profile:

• Dual Degree in Physical Electronics and Computer Science, China University of Science and Technology

• 2003~2004: Zhuhai Yutong Technology Co., Ltd., Hardware board development, driver development

• 2004-2005: Shenzhen Shentong Technology Co., Ltd., developing car phones based on GSM modules, first responsible for hardware development, then software development, and then leading the team

• 2005-2007: Shenzhen Zhongxing Co., Ltd., Linux BSP development.

• 2007-2008: Resigned from work and wrote a best-selling book, The Complete Manual of Embedded Linux Application Development

• 2008-2011: lectures as a guest lecturer at various training institutions, but does not work in these companies, so he can lecture at various institutions at the same time

2011 to the present: The Shenzhen Network Technology Ltd. was created to train in embedded Linux. The Linux video is recorded on 51CTO, CSDN and reaches more than 200 million people.

• 2020: Become the first HarmonyOS system course developer, and receive the OpenHarmony Project Group Developer Contribution Award from the Atomic Open Source Foundation.

• 2021: Development of RTOS training tutorials, can be found in B site search “FreeRTOS”, “RT-Thread”, in the front. In which RT-Thread courses are posted on the website: [https://www.rt-thread.org/video.html#video-neihe](https://www.rt-thread.org/video.html#video-neihe)

• Partnership with major chip manufacturers: Garan, Toshi, ST, Reisa, Pinchugo

• External lecturer, Shenzhen Vocational Technical University

---

Copyright Shenzhen 100ASK Technology Co., Ltd.
Unauthorized copying, reproduction, modification, or distribution of this manual may result in legal action.
