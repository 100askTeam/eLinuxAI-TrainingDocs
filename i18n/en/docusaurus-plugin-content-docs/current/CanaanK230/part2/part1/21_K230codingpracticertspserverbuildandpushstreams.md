---
sidebar_position: 21
---

# Set up an RTSP server and stream video

## 1. Environmental preparedness {#1-环境准备}

### 1.1 Hardware environment {#11-硬件环境}

- K230-USIP-LP3-EVB-V1.0/K230-UNSIP-LP3-EVB-V1.1
- Ubuntu PC 20.04
- Typec USB cable &#42;2.
  - One connected toUART0/3UART0 is the little core, and UART3 is the big core.
  - One connected to DC:5V interface for power supply.
- USB TypeC switches to Ethernet, connecting to USB0.
- One net line
- SD card (if booting with SD card or software needs to access SD card)
- Camera subboard (IMX335, for rtsp voice video stream)
- Headset (for voice interaction)
- One Dupont cable, connect USB0_OTG_EN and high level as shown below

![usb_ethnet_pin](../../../../../../../docs/CanaanK230/part2/part1/${images}/usb_ethnet_pin.png)

Note: Two sets of equipment are required for audio intercom.

### 1.2 Software environment {#12-软件环境}

- K230 SDK
- VLC Player

### 1.3 Operational readiness {#13-运行准备}

Running the rtsp program on EVB requires the network service to be started and ensure that the PC and EVB board are in the same network segment.

## 2. Source Code Introduction {#2-源码介绍}

### 2.1 Source code location {#21-源码位置}

The RTSp demo included in the SDK is located at `k230_sdk/src/common/cdk/user/samples`, where

- `rtsp_demo`: Voice-over video streaming program
- `rtsp`: Voice interlocutor server-side program
- `backchannel_client`: Voice interlocutor client program

### 2.2 Source code introduction {#22-源码介绍}

K230 SDK adopts dual-core architecture, little core runs Linux system, realize network control service. big core runs RTT system, realize audio video hardware control. little core in the startup process is responsible for guiding big core. big little core through inter-kernel communication for message communication and memory sharing. multimedia software architecture as follows:

![mpp_sturcture](../../../../../../../docs/CanaanK230/part2/part1/${images}/mpp_structure.png)

The little core web service has the live source code ported, path: `k230_sdk/src/common/cdk/user/thirdparty/live`
Audio is encoded using G711.
In audio-video streaming, the default maximum resolution of video is related to the sensor_type of the configuration, and the default maximum resolution is 1920x1080.

#### 2.2.1 Main steps of the procedure {#221-程序主要步骤}

##### 2.2.1.1 Audio and video streaming programs {#2211-音视频推流程序}

1. `new StreamingPlayer`
   - Initialize inter-kernel communication.
   - Configure video buffer.
1. `InitVicap`: Initialization of camera.
1. `CreateSession`：
   - Create a server session.
   - Create and enable an audio input channel with an audio sampling rate of 44.1k and a sample width of 16bit.
   - Initialized audio encoding, audio using G711A encoding.
   - Create video encoding channels to enable IDR frames.
1. `Start`：
   - Open the video encoding channel and bind to vo.
   - Open the video encoding channel and bind the video input to the video encoder.
   - Start audio and video streaming.

##### 2.2.1.2 Voice intercom procedures {#2212-语音对讲程序}

1. `Init`：
   - Create a server session.
   - Initialize inter-kernel communication.
   - Configure video buffer.
   - Create and enable an audio input channel with an audio sampling rate of 8k and a sample width of 16bit.
   - Audio encoding channels are created, audio is encoded using G711U.
   - Create audio output channels and audio decoding channels, and bind audio decoding to audio output.
1. `Start`：
   - Start the audio stream.
   - Open the video encoding channel and bind the video input to the video encoder.

## 3. Procedural implementation {#3程序执行}

### 3.1 RTSp voice video stream {#31-rtsp推音视频流}

#### 3.1.1 Parameter description {#311-参数说明}

| Parameter Name | Description |Range of parameters | Default value |
|:--|:--|:--|:--|
| help | Print command line parameter information | - | - |
| n | Number of sessions | `[1, 3]` | 1 |
| t | Code type | h264、h265、mjpeg | h264 |
| w | Video encoding width | `[128, 1920]` | 1280 |
| h | Video encoding height | `[64, 1080]` |720 |
| s | sensor type.| 0: ov9732；1: ov9286 ir；2: ov9286 speckle；3: imx335 2LANE 1920Wx1080H；4: imx335 2LANE 2592Wx1944H；5: imx335 4LANE 2592Wx1944H；6: imx335 2LANE MCLK 7425 1920Wx1080H；7: imx335 2LANE MCLK 7425 2592Wx1944H；8: imx335 4LANE MCLK 7425 2592Wx1944H | 7 |

#### 3.1.2 Compiler procedures {#312-编译程序}

in `k230_sdk` Implementation under directory `make cdk-user` In `k230_sdk/src/common/cdk/user/out/little/` Generated under directory `rtsp_demo`

Source code directory `k230_sdk/src/common/cdk/user/samples/rtsp_demo`

#### 3.1.3 Operating procedures {#313-运行程序}

Supports audio and video streams simultaneously pushed to the RTS server, where through `mapi venc&aenc` The interface encodes audio and video; push streams are pulled through URLs, and currently supports two-way URL pull streams.

1. Run on big core: `cd /sharefs; ./sample_sys_init.elf`
1. Run on little core: `./rtsp_demo`
1. Running rtsp_demo on little core will print out the following: `rtsp://ip:8554/session0` and `rtsp://ip:8554/session01` The URL address can be pulled from VLC to play the corresponding stream.
   VLC pull stream: Media-&#62; Open network stream-&#62; In the opened window enter the corresponding URL.
   ![vlc](../../../../../../../docs/CanaanK230/part2/part1/${images}/vlc.png)

### 3.2 Voice over {#32-语音对讲}

Used to realize bidirectional transmission and processing of audio data.
Voice intercom involves two ends, both of which can real-time capture encoding to send audio data to the other end, and also receive audio data from the other end for decoding and output.
The current implementation refers to ONVIF and extends the backchannel based on the RTS protocol, thus supporting audio data from client to server; server and client are used below to refer to the ends of the voice intercom.

1. The audio stream format is G711 mu-Law;
1. The server end enables real-time audio capture encoding and sending, and receives audio data from the client through the backchannel for decoding and output;
1. The client side performs the reception, decoding and playback of audio streams, as well as real-time audio capture, G711 mu-Law encoding, and sending to the server side via backchannel.
1. Only supports one-to-one interaction (only supports one-way backchannel);
1. No support for echo cancellation and other processing (device-side audio output to headphones, external speakers cannot be used);

#### 3.2.1 Compiler procedures {#321-编译程序}

in `k230_sdk` Implementation under directory `make cdk-user` In `k230_sdk/src/common/cdk/user/out/little/` Generated under directory `rtsp_server` and `backclient_test`

Source Code Directory:
`k230_sdk/src/common/cdk/user/samples/rtsp_demo/rtsp_server`
`k230_sdk/src/common/cdk/user/samples/rtsp_demo/backchannel_client`

#### 3.2.2 Operating procedures {#322-运行程序}

Two EVBs are connected to the same segment, one as server and one as client.

Run the following command:

- Run on big core: `cd /sharefs; ./sample_sys_init.elf`
- Run on little core: `cd /mnt; ./rtsp_server`(Running rtsp_server will print the following: `rtsp://<server_ip>:8554/BackChannelTest` The URL of the page

The following command is used:

- Run on big core: `cd /sharefs; ./sample_sys_init.elf`
- Run on little core: `./backclient_test rtsp://<server_ip>:8554/BackChannelTest`）

## 4. Run sharefs {#4-运行sharefs}

Big core `sample_sys_init.elf` By default, it is not loaded to the big core. You can run it on the big core in two ways.

1. Modification `k230_sdk/Makefile` in `mpp-apps` The compiler script, in `cd -;` Insert the following order before and after `k230_sdk` Implementation under directory `make rt-smart;make build-image` The image file is in the big core. `/bin` The index is included `sample_sys_init.elf`

    ```sh
    cp userapps/sample/elf/sample_sys_init.elf $(RTSMART_SRC_DIR)/userapps/root/bin/; \
    ```

1. After starting the little core, the executable is transferred to the EVB board via sharefs and tftp.
   /sharefs is used to share files between large little cores, and each small core can access its own /sharefs directory to achieve shared file system functionality. Big core's own file system is read-only. You can mount the /sharefs directory to SD card partitions or PC's nfs directories, etc. in little core, and you can transfer files via tftp.

    ```sh
    mount /dev/mmcblk1p4 /sharefs #Mount /sharefs to SD card partition
    ```

    ```sh
    mount -t nfs -o nolock <ipaddr>:<nfs_path> /sharefs/ #Mount /sharefs to the nfs_path directory of ipaddr
    ```

    The tftp command is as follows:

    ```sh
    tftp -gr <filename> <ipaddr> #Transfer the file <filename> from the host of ipaddr to the board
    tftp -pl <filename> <ipaddr> #Transfer the file <filename> from the board to the host of ipaddr
    ```
