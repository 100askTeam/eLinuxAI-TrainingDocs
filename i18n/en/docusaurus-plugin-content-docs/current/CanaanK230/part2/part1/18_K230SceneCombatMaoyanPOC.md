---
sidebar_position: 18
---

# K230 video door viewer proof of concept

## 1.K230 Cat Eye {#1k230-猫眼}

Cat Eye is a product-level application developed on the K230 platform that integrates UI, video intercom, and doll detection functions. Cat Eye products support both remote cat eye and local cat eye, so-called remote cat eye is cat eye device can interact with remote mobile device.

### 1.1 Hardware environment {#11-硬件环境}

- K230-USIP-LP3-EVB-V1.0/K230-USIP-LP3-EVB-V1.1 :: 2
- LCD modules &#42; 2
- K230-USIP-IMX335-SENSOR-V1.1 Module &#42; 2
- typeC switching port interface &#42; 2
- External audio subboard one piece
- One net line

In addition to external audio subboards and network cables, remote cat eye requires two sets of equipment, one as cat eye equipment and one analog phone device. Audio subboards are used on the cat eye device end.

![peephole boards](../../../../../../../docs/CanaanK230/part2/part1/${images}/peephole_boards.jpg)

The left-handed EVB board runs the cat eye device side, and the right-handed EVB board runs the analog phone side. The key functions on the interface UI are as follows:

- Talk key: Controls the start/cancel of the talk.
- Sound switch: Controls the enable/disable of sound switches.
- Play button: Enter the playback interface, playback of recorded video or captured image.
- Shutdown key: Controls the shutdown of the cat eye device.

## 2. Overview {#2概述}

CatEye is a POC project that provides customers with references on how to use lvgl, little core communication, network communication, multimedia pipeline and AI.

Main functions of the procedure:

1. Two wake-up modes are simulated: PIR wake-up and doorbell wake-up.
   - PIR wake-up:
     - Cat eye device side performs puppet detection and grabs the deposit.
   - Doorbell wakes up:
     - Remote video interrogation, local voice interrogation, recording and playback are possible.
2. RTP network service and RPC service.
3. Big little core events, data communication.
4. Image capture, video and playback.
5. GUI display.

The procedure has two main parts:

- Cat Eye device-side programs: two of them are big core programs and two are little core programs
  1. Big core program Mainly completes AI figure detection, video input, video/image encoding, audio input and encoding, audio decoding and output functions.
  2. Little core program mainly performs UI interface control, audio video streaming, storage, playback, interaction with mobile devices to realize video intercom function, and local voice intercom function.
- Mobile device side program: only includes little core program Little core side program mainly completes through the UI control video interview start, end, sound function, and cat eye device interaction video interview function.

## 3. Function Demonstration {#3功能演示}

### 3.1 Doorbell mode {#31-门铃模式}

Cat Eye device Launched by long pressing the key, launches the UI interface, key functions as follows:

- Interlocutor key: Interlocutor enable/cancel, used only for local doorbell interlocution. Interlocution starts after the first press of the key when the program is running.
- Volume key: Controls the volume enable/cancel, only for local doorbell interlocutors, no volume by default.
- Play button: Press the button for playback, to play locally stored video and images. (Note that local interviews require cancellation before playback)
- Shutdown key: controls the shutdown of the equipment.

The local IP address is displayed above the interlocutor button.

When the doorbell wakes up the Cat Eye device, the screen displays video captured by the local camera and video interaction can be carried out in two ways. One is local doorbell voice interaction and the other is remote doorbell visual interaction.

#### 3.1.1 Local doorbell voice intercom {#311-本地门铃语音对讲}

Click the speaker button on the Cat Eye device end, start talking inside and outside the door. Connect the headset to the Cat Eye device's evb board headset interface and subboard headset interface, you can hear the voice of the other end.

#### 3.1.2 Remote doorbell with visual intercom {#312-远程门铃可视对讲}

Remotely, you need another development board to run the mobile program. When connected to the device, the mobile displays the pop-up box "Connected", then the pop-up box disappears, and continues to display the main interface.

- Talking key: Controls the talk to enable/cancel, after the program runs, a box appears for the wake mode. This key then triggers the talk, and when pressed for the first time, the talk starts.
- Volume control: Controls the volume to enable/cancel, default is no volume.
- Shutdown key: Remote control of the cat eye device shutdown.

## 4. Limitations and descriptions {#4限制条件及说明}

1. Currently only supports network direct test, mobile and device ends are configured static IP.
2. Remote video interlocutor is suspended and reconnection is not supported.
3. Remote video interaction is not supported after the replay is completed.
4. The doorbell mode starts to save the disk after the computer is started, and the storage format is mp4. Again, starting with the doorbell mode, the last saved disk will be overwritten.
5. PIR mode detects the image after the person, and it is necessary to wake up through the doorbell mode, click the playback button to view.
6. The current storage configuration is 256MB.

## 5. Source Code Location {#5源码位置}

- The source code of the cat eye device big core is located at `k230_sdk/src/reference/business_poc/peephole/big`
- The source code of the little core is located at `k230_sdk/src/reference/business_poc/peephole/peephole_device`
- The source code path is located at `k230_sdk/src/reference/business_poc/peephole/peephole_phone`

## 6. Compiler procedure {#6编译程序}

### 6.1 Cat eye equipment {#61-猫眼设备}

The cat eye device side requires compilation with the cat eye device configuration script, compile command as follows `make CONF=k230_evb_peephole_device_defconfig`。 **Note that after CONF is configured, the next compiler commands will use the previous CONF even if CONF is not configured, and the compiled output will be in the `k230_sdk/output/${CONF}`** The default CONF is `k230_evb_defconfig` The image is generated in `output/k230_evb_peephole_device_defconfig/images/sysimage-spinor32m.img` Flash the image, which automatically runs the cat eye device side after launch.

### 6.2 Analog mobile phones {#62-模拟手机设备}

You can pass. `make CONF=k230_evb_peephole_phone_defconfig` The image is the same as the original image. `output/k230_evb_peephole_phone_defconfig/images/sysimage-sdcard.img.gz` Flash the image, and automatically run the emulator of the mobile phone program after launching.

## 7. Operating procedures {#7运行程序}

### 7.1 Running Cat Eye device-side programs {#71-运行猫眼设备端程序}

The cat eye device end can be activated in two ways as shown in the figure below.

- Method 1: Dial the dial switch to `ON` This is the way to simulate PIR awakening.
  - The device will capture the first frame, detect the puppet, and detect the puppet after 10 seconds. The puppet detection referred to in this article is the whole person.
  - Once this mode is activated, it can be entered by short pressing the doorbell button.
- Method 2: Long press of the key, simulating a doorbell wake-up.
  - The mic and headset on the evb board simulate the scene outside the door; the mic and headset on the audio subboard simulate the scene inside the door.

![peephole_device](../../../../../../../docs/CanaanK230/part2/part1/${images}/peephole_device.png)

The cat eye image is self-start mode, flash cat eye image after, it is necessary to short-circuit J1 pins 1, 2, pins 13, 14, pins 9, 15 two two, as shown in the following figure.

![pmu connection](../../../../../../../docs/CanaanK230/part2/part1/${images}/pmu_connection.jpg)

### 7.2 Running an analog phone {#72-运行模拟手机端}

After flash simulates the phone image, the phone program is automatically run after launching. After the successful connection of the waiting box prompt, you can interact with the cat eye device by key control.
