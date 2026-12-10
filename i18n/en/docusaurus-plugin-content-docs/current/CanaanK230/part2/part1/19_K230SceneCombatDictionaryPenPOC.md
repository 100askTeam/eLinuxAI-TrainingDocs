---
sidebar_position: 19
---

# K230 dictionary pen proof of concept

## 1.K230 Dictionary Pen {#1k230-词典笔}

A set of integrated UI, text recognition, text translation functions developed on the K230 platform.

### 1.1 Hardware environment {#11-硬件环境}

- K230-USIP-LP4-EVB-V1.0
- LCD modules
- K230-USIP-SC035-SENSOR-V1.1 Module

### 1.2. Overview {#12-概述}

Dictionary pen program as a POC project, provides to the customer how to use vicap data acquisition, in doing AI processing, finally push to display function reference, the program mainly runs on big core, big core completed image acquisition, image to text, text translation function, in the development board through SD card start, DDR size needs to use 2G.

### 1.3 Notes {#13-备注}

1. Before power off and reset, you should now input the little core serial port `halt` Protecting the file system from being damaged.

### 1.4 Source code location {#14-源码位置}

The source code is located at `src/reference/business_poc/dictionary_pen_poc` The structure of the index is as follows:

```
.
├── audio
│   ├── audio_buf_play.cc
│   ├── audio_buf_play.h
│   └── sample_audio.c
├── build.sh
├── CMakeLists.txt
├── main.cpp
├── README.md
├── include
│   ├── API
│   ├── det_ocr
│   └── stitch
│   └── tts
└── vo
    ├── vo.cc
    └── vo.h
```



The code in the include when algorithm colleagues provide, each kmodel and code needs to match use.

#### 1.4.1 Compiler procedures {#141-编译程序}

K230-USIP-LP4-EVB-V1.0 Development Board Compiler Program: In `k230_sdk` Implementation under directory `make prepare_sourcecode CONF=k230_evb_usiplpddr4_dictionary_pen_defconfig` This time download the source code of the dictionary pen and komdel. `k230_sdk` Implementation under directory `make CONF=k230_evb_usiplpddr4_dictionary_pen_defconfig` , Index `k230_sdk/output/k230_evb_usiplpddr4_dictionary_pen_defconfig/images/big-core/app/` The following are the main features: `dictionary_pen` where the implementation procedure is `dictionary_pen.elf`。

Note: In `make prepare_sourcecode` It must be a good thing. `CONF=k230_evb_usiplpddr4_dictionary_pen_defconfig` Otherwise, the kmodel required to run the dictionary pen will not be downloaded.

#### 1.4.2 Operating procedures {#142-运行程序}

The K230-USIP-LP4-EVB-V1.0 development board is a 16-bit, 32-bit, 64-bit, and 128-bit computer program that is designed to be used with the K230-USIP-LP4-EVB-V1.0 development board. `output/k230_evb_usiplpddr4_dictionary_pen_defconfig/images/` Generated under directory `sysimage-sdcard.img` image. Run the development board into the big core `sharefs\app\dictionary_pen` Run under directory `dictionary_pen.elf` You can then scan the text with the dictionary pen's tip to translate it.

Notes: 1. When the pen tip is pressed, the dictionary starts scanning the text, release the pen tip and starts translation, the dictionary pen display will show the text before and after translation. 2. Currently the dictionary pen demo only supports Chinese-English translation.

#### 1.4.3 Function demonstration {#143-功能演示}

The results of the procedure are translated from Chinese into English as follows:![door_lock_menu](../../../../../../../docs/CanaanK230/part2/part1/${images}/dictionary_pen_zh_translate_en.jpg)

The results of the procedure are translated from English into Chinese as follows:![door_lock_menu](../../../../../../../docs/CanaanK230/part2/part1/${images}/dictionary_pen_en_translate_zh.jpg)
