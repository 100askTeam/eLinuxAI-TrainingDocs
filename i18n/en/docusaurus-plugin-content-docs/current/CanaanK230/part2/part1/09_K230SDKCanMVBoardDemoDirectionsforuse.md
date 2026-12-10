---
sidebar_position: 9
---

# CanMV board demo guide

## 1. Overview {#1-概述}

This document describes the demo functions provided by the K230 SDK, how to use them, etc. The executable programs on rt-smart are compiled by default in the little core /sharefs directory, and when testing big core programs, you need to wait for little core to start completely, and then enter / in the big core msh.sharefs/appTesting in the directory. Audio and video resource files used in each test demo are available at the following link 

## 2. Demo Introduction {#2-demo介绍}

### 2.1 Display_demo

#### 2.1.1 display_demo {#211-display_demo简介}

The VO (Video Output) module actively reads video and graphic data from the corresponding memory location and outputs video and graphic data through the corresponding display device. The chip supports display/write back devices, video layers, and graphic layers.

#### 2.1.2 Feature description {#212-feature说明}

video ouput contains a use case, i.e. a test of the vo osd layer inserting frames

#### 2.1.3 Dependency on resources {#213-依赖资源}

Monitor with HDMI interface and HDMI cable, display requires support 1080P30, otherwise not displayed

#### 2.1.4 Instructions for use {#214-使用说明}

##### 2.1.4.1 Compilation {#2141-编译}

Software compilation references README.md in release sdk package

##### 2.1.4.2 Implementation {#2142-执行}

vo osd layer insert frame

```
./sample_vo.elf 17    //18:DshanPI-CanMV MIPI
./sample_vo.elf 15    //15:DshanPI-CanMV HDMI
```

After executing the command, press return to insert a pure green picture, and press return to exit the program

The effects are shown as follows:

![Description of the image](../../../../../../../docs/CanaanK230/part2/part1/${images}/sample_vo_hdmi_15.png)

### 2.2 Venc_demo

#### 2.2.1 Venc_demo Introduction {#221-venc_demo简介}

Venc demo implements encoding of vi received to graphics, and can overlay frame and OSD on input images. Supported encoding protocols are:H.264/H.265/JPEGThe encoding results can be stored in a file, exported locally and played back using video software.

#### 2.2.2 Feature description {#222-feature说明}

Only supports 1280x720 resolution.

#### 2.2.3 Dependency on resources {#223-依赖资源}

Cameras

#### 2.2.4 Instructions for use {#224-使用说明}

##### 2.2.4.1 mpp_demo execution {#2241-mpp_demo执行}

Implementation `./sample_venc.elf -h` After that, output the demo instructions for use, as follows:

```
Usage : ./sample_venc.elf [index] -sensor [sensor_index] -o [filename]
index:
    0) H.265e.
    1) JPEG encode.
    2) OSD + H.264e.
    3) OSD + Border + H.265e.

sensor_index: see vicap doc
```



sensor_index = 1 `k230_docs/zh/01_software/board/mpp/K230_Camera_Sensor适配指南.md` The documentation description for k_vicap_sensor_type, default value 7, GC2093_MIPI_CSI2_1920X1080_30FPS_10 **52**

Examples:

```
./sample_venc.elf 0 -sensor 24 -o out.265 // Canmv-K230-V1.0/1.1 board
./sample_venc.elf 0 -sensor 39 -o out.265 // Canmv-K230-V2.0 board
./sample_venc.elf 0 -sensor 52 -o out.265 // DshanPI-CanMV
```



##### 2.2.4.2 MAPI encoding demo {#2242-mapi编码demo}

The default sensor type used by sample_venc is IMX335_MIPI_2LANE_RAW12_1920X1080_30FPS_LINEAR. The demo currently supports 3-way encoding, and the sensor type and other parameters can be modified via command line.

After launching the development board:

1. using `lsmod` Checks if the little core side has loaded the k_ipcm module, and if not, executes it `insmod k_ipcm.ko` Loading k_ipcm module
2. Initiating inter-core communication processes on the big core side, executing `./sample_sys_init.elf`
3. Run under the /mnt directory on the little core side `./sample_venc` The default is 1-way h264 video encoding, resolution 1280x720, and the generated code stream file is stored in the /tmp directory. If you need to transfer it, you can refer to the following parameters:

```
Usage: ./sample_venc -s 24 -n 2 -o /tmp -t 0            // Canmv-K230-V1.0/1.1 board
                     -s or --sensor_type [sensor_index],\n");
                            see vicap doc
                     -n or --chn_num [number], 1, 2, 3
                     -t or --type [type_index]
                            0: h264 type
                            1: h265 type
                            2: jpeg type
                     -o or --out_path [output_path]
                     -h or --help, will print usage

Usage: ./sample_venc -s 39 -n 2 -o /tmp -t 0            // Canmv-K230-V2.0 board
Usage: ./sample_venc -s 52 -n 2 -o /tmp -t 0            // DshanPI-CanMV
```



sensor_index = 1 `k230_docs/zh/01_software/board/mpp/K230_Camera_Sensor适配指南.md` The documentation description for k_vicap_sensor_type, default value 7, GC2093_MIPI_CSI2_1920X1080_30FPS_10 **52**

Passable `ctrl+c` Stopped, depending on the type of code, a different stream file is generated under the specified output directory for the nuclear, and for the h264 type it is formed as follows: `stream_chn0.264` Document, where 0 represents 0 channels; for h265 type, it will generate the form as `stream_chn0.265` File, again 0 represents 0 channels; for jpeg type, it will generate the shape as `chn0_0.jpg` The jpg image, representing the 0 channel of the 0 picture, will generate 10 jpg images by default.

##### 2.2.4.3 Viewing the results {#2243-查看结果}

The output files can be exported locally for viewing with video player software.

### 2.3 Nonai_2d_demo

#### 2.3.1 Nonai_2d_demo Introduction {#231-nonai_2d_demo简介}

Nonai_2d demo implements image overlay function on input files.

#### 2.3.2 Feature description {#232-feature说明}

Nonai_2d performs image overlay operations by reading yuv (I420 format) files.

#### 2.3.3 Dependency on resources {#233-依赖资源}

None.

#### 2.3.4 Instructions for use {#234-使用说明}

The input parameters are as follows:

| Parameter Name | Description       | Default value |
| ------ | ---------- | ------ |
| -i     | Input file name | -      |
| -w     | Image width   | -      |
| -h     | Image height   | -      |
| -o     | Output file name | -      |

##### 2.3.4.1 Implementation {#2341-执行}

Examples:

```
./sample_nonai_2d.elf -i /sharefs/foreman_128x64_3frames.yuv -w 128 -h 64 -o /sharefs/out_2d.yuv
```



##### 2.3.4.2 Viewing the results {#2342-查看结果}

The output file can be exported locally and viewed with yuv player software.

### 2.4 Vdec_demo

#### 2.4.1 Vdec_demo Introduction {#241-vdec_demo简介}

Vdec demo implements the function of video decoding.H.264/H.265/JPEGThe input data formats supported are:.264/.265/.jpeg。

#### 2.4.2 Feature description {#242-feature说明}

Vdec demo decodes by reading stream files. The decoding output results are displayed on the screen.

#### 2.4.3 Dependency on resources {#243-依赖资源}

None.

#### 2.4.4 Instructions for use {#244-使用说明}

##### 2.4.4.1 Implementation {#2441-执行}

Implementation `./sample_vdec.elf -help` The default values are shown in the following table:

| Parameter Name | Description                                       | Default value |
| ------ | ------------------------------------------ | ------ |
| i      | Enter the file name, with the required extensions:.264/.265/.jpg | -      |
| type   | vo connector type, see vo documentation         | 0      |

The type of the data is `k230_docs/zh/01_software/board/mpp/K230_视频输出_API参考.md` The description of k_connector_type in the file, set to 0

###### 2.4.4.1.1 VDEC binding VO decoding display {#24411-vdec绑定vo解码显示}

```
./sample_vdec.elf -type 2 -i output-480-800.h264   // DshanPI-CanMV
```

###### 2.4.4.1.2 Display of the VO decoded by MAPI VDEC {#24412-mapi-vdec绑定vo解码显示}

```
./sample_vdec.elf -type 2 -i output-480-800.h264   // DshanPI-CanMV
```

##### 2.4.4.2 Viewing the results {#2442-查看结果}

The decoding results can be viewed on the screen.

### 2.5 Audio_demo

#### 2.5.1 audio_demo introduction {#251-audio_demo简介}

audio demo audio demo is a demo that allows you to test audio input and output by calling the api interface. Audio input and output are both used by i2s modules. The demo contains use cases that can be tested separately for audio input or audio output, as well as use cases that can be tested simultaneously for audio input and output.

#### 2.5.2 Feature description {#252-feature说明}

##### 2.5.2.1 Audio input {#2521-音频输入}

Audio input is analyzed for normality by capturing sounds from the environment and saving them as files.

The demo captures 15s audio data, the file format is wav, can be played directly using VLC.

##### 2.5.2.2 Audio output {#2522-音频输出}

Audio output is judged by playing wav file, plug in headphones and listen to sound to judge whether it is normal.

Test the audio output function by playing wav in the demo, you can upload wav files of different audio formats to test the audio output function.

##### 2.5.2.3 Audio input output {#2523-音频输入输出}

Audio input and output can be tested simultaneously.

1. Testing the functionality of the i2s module, i.e., real-time acquisition of sounds in the environment through the i2s audio input and output through the i2s audio output, connecting headphones to hear sounds in the environment in real time.

##### 2.5.2.4 Audio codecs {#2524-音频编解码}

Built-ing711a/u 16bit audio codec, users can register other external codecs.

#### 2.5.3 Instructions for use {#253-使用说明}

##### 2.5.3.1 Compilation {#2531-编译}

1. Software Compilation Environment Reference SDK `README.md`。

##### 2.5.3.2 Implementation {#2532-执行}

After entering the rt-smart system, enter /sharefs/app, `sample_audio.elf` For testing demo.

- Inputable `./sample_audio.elf -help` See how to use the demo.
- `-type` Options to test the functionality of different modules;
- `-samplerate` Option to configure different sample rates for audio input and output (8k-192k), default 44.1k;
- `-enablecodec` Use of an on-board codec or external audio sub-card;
- `-loglevel` Printing the kernel log level;
- `-bitwidth` Set the audio sampling precision (16/24/32);
- `-filename` Loading or storingwav/g711The name of the file.

![Text Description has been automatically generated](../../../../../../../docs/CanaanK230/part2/part1/${images}/e73b403fe42ae077746ee4e5928a1d86.png)

###### 2.5.3.2.1 I2S audio input testing {#25321-i2s音频输入测试}

- Input `./sample_audio.elf -type 0` to capture pcm audio data in 15s,
- `-samplerate` Options to select audio captured at different sample rates,
- `-bitwidth` Come and set different sampling accuracy,
- `-enablecodec` Set whether to use the built-in codec,
- `-filename` Save data to file. After 15s of data collection, demo exits automatically.

The test is performed by calling the following function: `kd_mpi_ai_get_frame` and `kd_mpi_ai_release_frame` Note that the ai dev number for i2s is 0.

![i2s input](../../../../../../../docs/CanaanK230/part2/part1/${images}/100ece476c397937609fc134d00b06f4.png)

###### 2.5.3.2.2 I2S audio output testing {#25322-i2s音频输出测试}

The demo will loop play a wav file (any other wav file is also possible), and the user can press any key to exit the feature test.

The test is performed by calling the following function: `kd_mpi_ao_send_frame` To output sound in real time.

![Text Description has been automatically generated](../../../../../../../docs/CanaanK230/part2/part1/${images}/09cbde8d64c0df2f2cb4f7c96e00ec99.png)

###### 2.5.3.2.3 I2S audio input output API interface testing {#25323-i2s音频输入输出api接口测试}

Input `./sample_audio.elf -type 3 -bitwidth 16` The audio input output function is tested in real time through the API interface.

By calling the API: `kd_mpi_ai_get_frame` Get audio data and call `kd_mpi_ao_send_frame` Output audio data to test the audio input and output functionality. Users can press any key to exit the functionality test. During the test, real-time output of the time stamp information captured by the ai is provided.

![Description of the image](../../../../../../../docs/CanaanK230/part2/part1/${images}/d8f4d2a4c90f58fe67a7343a836f1b18.png)

###### 2.5.3.2.4 System binding test of I2S audio input and output modules {#25324-i2s音频输入和输出模块的系统绑定测试}

Input `./sample_audio.elf -type 4` The audio input and output functions are tested in real time by connecting the ai and ao modules.

Binding the API interface by calling the system: `kd_mpi_sys_bind` The ai and ao modules are bound together to test the audio input and output functionality. Users can press any key to exit the functionality test.

![Text Description has been automatically generated](https://www.kendryte.com/k230/zh/dev/_images/2bd93e4768f76c6af98aa69137156f09.png)

###### 2.5.3.2.5 Coding tests {#25325-编码测试}

Gets ai data and encodes it to save to file. Codec only supportedg711a/u，16bit。

System binding: `./sample_audio.elf -type 7 -bitwidth 16 -enablecodec 1 -filename /sharefs/i2s_codec.g711a`

![audio enc bind log](../../../../../../../docs/CanaanK230/part2/part1/${images}/d100e8aff87b92e3903227ace2822675.png)

API interface: `./sample_audio.elf -type 9 -bitwidth 16 -enablecodec 1 -filename /sharefs/i2s_codec.g711a`

![audio enc log](../../../../../../../docs/CanaanK230/part2/part1/${images}/8c32c668277867b2ab314e47c2d96d03.png)

###### 2.5.3.2.6 Decoding Testing {#25326-解码测试}

Read file data and decode for playback. Decoding only supportedg711a/u，16bit。

System binding: `./sample_audio.elf -type 8 -filename /sharefs/gyz.g711a -enablecodec 1 -bitwidth 16`

![audio dec bind](../../../../../../../docs/CanaanK230/part2/part1/${images}/764192b171dc3580719e4e2f6bfecaef.png)

API interface: `./sample_audio.elf -type 10 -filename /sharefs/gyz.g711a -enablecodec 1 -bitwidth 16`

![audio dec](../../../../../../../docs/CanaanK230/part2/part1/${images}/48a50a418c0daae2a69d6bb70306b0b8.png)

###### 2.5.3.2.7 Audio Full-Flow Testing {#25327-音频全流程测试}

1) Recording module ai-&#62;aenc-&#62;file and playback module file-&#62;adec-&#62;ao are both running at the same time, simulating the voice-over scene. Using the built-in codec, 16bit accuracy to simulate. `-filename` to select the file to play, in the g711a format, `-samplerate` Record file name: After the file name for playback +`_rec` The filename is: `/sharefs/test.g711a` The recorded file is named: `/sharefs/test.g711a_rec`.

![Description of the image](../../../../../../../docs/CanaanK230/part2/part1/${images}/96d5c266517e45cfc95d9bcb65bcebaa.png)

2) ai-&#62;aenc, adec-&#62;ao two links link loop test. Using built-in codec, 16bit accuracy to simulate.

Test the stream timestamp after g711 encoding.

![Description of the image](../../../../../../../docs/CanaanK230/part2/part1/${images}/4ecbd28b50bd69bd41b768f4f2755970.png)

Input `cat /proc/umap/sysbind` System bindings between modules can be viewed.

![Description of the image](../../../../../../../docs/CanaanK230/part2/part1/${images}/23f111756ad924f5538cce7c691da0df.png)

###### 2.5.3.2.8 mapi audio testing {#25328-mapi音频测试}

Make sure that the big core has started the inter-kernel communication process: first make sure that the little core loads the k_ipcm.ko module, then make sure that the big core starts: `/sharefs/app/sample_sys_init.elf &`

- Inputable `/mnt/sample_audio -help` See how to use the demo.
- `-type` Options to test different module functionality.
- `-samplerate` Options to configure audio input and output at different sample rates (8k-192k), default is 44.1k.
- `-enablecodec` Use the built-in codec or an external audio subcard, by default using the built-in codec.
- `-filename` Load or save g711 file name.
- `-channels`: Specifies the number of audio channels.8

![image-20230530101801685](../../../../../../../docs/CanaanK230/part2/part1/${images}/image-20230530101801685.png)

- ai-&#62;aenc test

Run the command on little core: `/mnt/sample_audio -type 0 -filename test.g711a` Demo can capture audio data in real time and encode it into g711a format and save it to a file. ![image-20230530102014642](../../../../../../../docs/CanaanK230/part2/part1/${images}/image-20230530102014642.png)

- Ao Test

Run the command on little core: `/mnt/sample_audio -type 1 -filename tes.g711a` Demo can play a local g711a format file in loop decoding. ![image-20230530102747862](../../../../../../../docs/CanaanK230/part2/part1/${images}/image-20230530102747862.png)

- ai-&#62;aenc adec-&#62;ao loopback test

Run command on little core:/mnt/sample_audio Demo can capture audio data in real time and encode it into g711a format, then decode the g711a format data and play the output. ![image-20230530102916366](../../../../../../../docs/CanaanK230/part2/part1/${images}/image-20230530102916366.png)

### 2.6 Vicap_demo

#### 2.6.1 vicap_demo introduction {#261-vicap_demo简介}

vicap demo implements camera data acquisition preview function by calling the mpe interface.

#### 2.6.2 Feature description {#262-feature说明}

The CanMV development board uses the OV5647 camera module by default, supporting up to three output data streams per single camera.

#### 2.6.3 Dependency on resources {#263-依赖资源}

Camera module

#### 2.6.4 Instructions for use {#264-使用说明}

##### 2.6.4.1 Compilation {#2641-编译}

Software Compilation Environment Reference SDK `README.md`。

1. Run in the k230_sdk directory `make mpp-clean && rt-smart && make build-image`, compile the large core changes into the sd card image, will `k230_sdk/output/k230_evb_defconfig/images/` Create image files under directories `sysimage-sdcard.img`。

##### 2.6.4.2 Implementation {#2642-执行}

1. set `src/big/mpp/userapps/sample/elf/sample_vicap.elf` Copy files to locally specified directory
2. Mount the directory to the little core Linux `/sharefs`
3. On the big core end, through `cd /sharefs` Command In `/sharefs`
4. Run under this directory `./sample_vicap` Command Get command help

When input: `sample_vicap` The command is followed by the following prompt:

```
usage: ./sample_vicap -mode 0 -dev 0 -sensor 23 -chn 0 -chn 1 -ow 640 -oh 480 -preview 1 -rotation 1      // Canmv-K230-V1.0/1.1 board
usage: ./sample_vicap -mode 0 -dev 0 -sensor 33 -chn 0 -chn 1 -ow 640 -oh 480 -preview 1 -rotation 1      // Canmv-K230-V2.0 board
Options:
 -mode:         vicap work mode[0: online mode, 1: offline mode. only offline mode support multiple sensor input]     default 0
 -dev:          vicap device id[0,1,2]        default 0
 -dw:           enable dewarp[0,1]    default 0
 -sensor:       sensor type[0: ov9732@1280x720, 1: ov9286_ir@1280x720], 2: ov9286_speckle@1280x720]
 -ae:           ae status[0: disable AE, 1: enable AE]        default enable
 -awb:          awb status[0: disable AWB, 1: enable AWb]     default enable
 -chn:          vicap output channel id[0,1,2]        default 0
 -ow:           the output image width, default same with input width
 -oh:           the output image height, default same with input height
 -ox:           the output image start position of x
 -oy:           the output image start position of y
 -crop:         crop enable[0: disable, 1: enable]
 -ofmt:         the output pixel format[0: yuv, 1: rgb888, 2: rgb888p, 3: raw], only channel 0 support raw data, default yuv
 -preview:      the output preview enable[0: disable, 1: enable], only support 2 output channel preview
 -rotation:     display rotaion[0: degree 0, 1: degree 90, 2: degree 270, 3: degree 180, 4: unsupport rotaion]
 -help:         print this help
```



The parameters are described as follows:

| **Parameter name** | **Optional parameter values**                                               | **Parameters**                                                 |
| ------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| -dev         | 0: Vicap equipment 0 1: Vicap equipment 1 2: Vicap equipment 2                   | Specifies that the system supports up to three vicap devices that are currently in use. By specifying the device number, you can bind sensor to different vicap devices. For example: -dev 1-sensor 0 means binding ov9732 1280 x 720 RGB image output to vicap device 1. |
| -mode        | 0: online mode; 1: offline mode                                     | Specifies the working mode of the vicap device, the current prior online mode and offline mode. For multiple sensor inputs, it must be specified as offline mode. |
| -conn        | 0: Screen hx8399; 1: HDMI lt9611-1920x1080p60; 2: HDMI lt9611-1920x1080p30 | Specify the display mode, screen or HDMI can be selected. Default is 0                     |
| -sensor      | 23：OV5647（Canmv-K230-V1.0/1.133: OV5647 (Canmv-K230-V2.0 board) | Specify the sensor type currently used                                     |
| -chn         | 0: the output channel of the vicAP device 0 1: the output channel of the vicAP device 1 2: the output channel of the vicAP device 2. | Specifies the currently used vicap device output channel, with a vicap device supporting up to three-way output and only channel 0 supporting RAW image output |
| -ow          |                                                              | Specifies the output image width, which is by default the input image width. The width needs to be aligned by 16 bytes. If the default width exceeds the maximum width of the display output, use the display output width as the final output width of the image. If the output width is smaller than the input image width and no ox or oy parameters are specified, the default is scaled output |
| -oh          |                                                              | Specifies the height of the output image, by default the height of the input image. If the default height is greater than the maximum height of the display output, use the display output height as the final output height of the image. If the output height is smaller than the input image height and no ox or oy parameters are specified, scaled output is used by default |
| -ox          |                                                              | Specifies the starting position of the image output horizontally, this parameter greater than 0 will perform the output cropping operation      |
| -oy          |                                                              | Specifies the vertical starting position of the image output, this parameter greater than 0 will perform output cropping      |
| -crop        | 0: Disable the trimming function 1: Enable the trimming function                              | When the output image size is smaller than the input image size, the default is unscaled output, if the flag is specified, the output is cropped |
| -ofmt        | 0: yuv format output 1: rgb format output 2: raw format output                 | Specifies the output image format, defaulting to yuv output.                            |
| -preview     | 0: Disable preview display 1: Enable preview display                              | Specify output image preview display function. By default enabled. Currently supports up to 2 output images simultaneously preview. |
| -rotation    | 0: rotate 0 degrees 1: rotate 90 degrees 2: rotate 180 degrees 3: rotate 270 degrees 4: no rotation support | Specifies the angle of rotation of the preview display window. By default, only the first output image window supports rotation. |

Example 1:

```
./sample_vicap -conn 1 -dev 0 -sensor 23 -chn 0 -chn 1 -ow 640 -oh 480 -preview 0 // Canmv-K230-V1.0/1.1 board
./sample_vicap -conn 1 -dev 0 -sensor 33 -chn 0 -chn 1 -ow 640 -oh 480 -preview 0 // Canmv-K230-V2.0 board
./sample_vicap -conn 3 -dev 0 -sensor 46 -chn 0 -chn 1 -ow 640 -oh 480 -preview 1 // DshanPI-CanMV
./sample_vicap -conn 1 -dev 0 -sensor 46 -chn 0 -chn 1 -ow 640 -oh 480 -preview 0 // DshanPI-CanMV HDMI
```

Note: bind the ov5647@1920x1080 RGB output to the vicap device 0 and enable the vicap device to output channels 0 and 1, where channel 0 output size is defaulted to the input image size (1920x1080) and channel 1 output image size is 640x480

### 2.7 DMA_demo

#### 2.7.1 DMA_demo Introduction {#271-dma_demo简介}

##### 2.7.1.1 Non-binding mode {#2711-非绑定模式}

dma channels 0-3 are gdma, 4-7 are sdma.

- Channel 0 Continuous input image resolution of 1920x1080, 8bit, YUV400, single channel mode, output after rotation 90 degrees, and golden data pair
- Channel 1 Continuous input image resolution of 1280x720, 8bit, YUV420, dual channel mode, output after rotation 180 degrees, and golden data pair
- Channel 2 Continuous input resolution 1280x720 images, 10bit, YUV420, three channel mode, x-mirror, y-mirror after output, and golden data pair
- Channel 4 loops a data segment for 1d mode, and checks with golden data after the transfer is completed
- Channel 5 loops a data segment for 2d mode, and checks with golden data after the transfer is complete

##### 2.7.1.2 Binding mode {#2712-绑定模式}

Using vvi as the analog dma input, channel 0 of vvi device 0 binds to channel 0 of dma, and channel 1 of vvi device 0 binds to channel 1 of dma. Every second, vvi inputs a 640x320, YUV400, 8bit, 90° rotated image to channel 0, and a 640x320, YUV400, 8bit, 180° rotated image to channel 1.

#### 2.7.2 Feature description {#272-feature说明}

Includes dma device property configuration, channel property configuration, graphical input, output, release, pipeline binding and other functions.

#### 2.7.3 Dependency on resources {#273-依赖资源}

No

#### 2.7.4 Instructions for use {#274-使用说明}

##### 2.7.4.1 Compilation {#2741-编译}

For software compilation, refer to the README.md in the release sdk package.

##### 2.7.4.2 Implementation {#2742-执行}

1. Demo Running in Non-Binding Mode

```
/sharefs/app/sample_dma.elf
```

Test messages will appear on the screen, and input q to end the run.

1. Binding mode demo run

```
/sharefs/app/sample_dma_bind.elf
```

Test messages will appear on the screen, and input q to end the run.

### 2.8 USB_demo

#### 2.8.1. USB_demo 2.8.1 {#281-usb_demo简介}

USB demo currently debugged 4 functions,

As a device, simulate USB drive, simulate mouse keyboard.

As a host, connect the USB drive, connect the mouse keyboard.

#### 2.8.2 Feature description {#282-feature说明}

The USB demo function is the native integrated function of the Linux system.

#### 2.8.3 Dependency on resources {#283-依赖资源}

typeC, typeC to typeA.

#### 2.8.4 Instructions for use {#284-使用说明}

##### 2.8.4.1 Emulating USB as a device {#2841-作为device模拟u盘}

```
#Plan a memory space as disk space for the emulated USB drive.
[root@canaan / ]#gadget-storage-mem.sh
2+0 records in
2+0 records out
mkfs.fat 4.1 (2017-01-24)
[ 1218.882053] Mass Storage Function, version: 2009/09/11
[ 1218.887308] LUN: removable file: (no medium)
[ 1218.895464] dwc2 91500000.usb-otg: bound driver configfs-gadget
[root@canaan / ]#[ 1219.019554] dwc2 91500000.usb-otg: new device is high-speed
[ 1219.056629] dwc2 91500000.usb-otg: new address 5

##Use the FAT partition of SD/eMMC as disk space for the U disk.
[root@canaan ~ ]#gadget-storage.sh
[  359.995510] Mass Storage Function, version: 2009/09/11
[  360.000762] LUN: removable file: (no medium)
[  360.013138] dwc2 91500000.usb-otg: bound driver configfs-gadget
[root@canaan ~ ]#[  360.136809] dwc2 91500000.usb-otg: new device is high-speed
[  360.173543] dwc2 91500000.usb-otg: new address 43
```

Connect the USB port of the development board, typeC connect to PC, display U disk connection on PC.

##### 2.8.4.2 Connecting the USB drive as a host {#2842-作为host连接u盘}

K230 development board USB port through typeC to typeA connect U disk.

##### 2.8.4.3 Mouse keyboard as device {#2843-作为device模拟鼠标键盘}

K230 development board USB port through typeC connect another computer device to test

```
[root@canaan / ]#gadget-hid.sh

[root@canaan / ]#hid_gadget_test /dev/hidg0 mouse
#Based on the prompt input corresponding operation, such as -123 -123, you can see the mouse pointer move on the PC.

[root@canaan / ]#hid_gadget_test /dev/hidg1 keyboard
#Based on the prompt input, you can see similar keyboard input on a PC. For example, a b c --return
```

##### 2.8.4.4 Connecting the mouse keyboard as a host {#2844-作为host连接鼠标键盘}

K230 development board USB through typeC to typeA mouse or keyboard connection.

```
#The event corresponding to the input device is determined by the following command. If the K230 development board does not connect the screen, the event corresponding to the mouse keyboard connection will change.
[root@canaan ~ ]#cat /proc/bus/input/devices
...
I: Bus=0003 Vendor=046d Product=c52f Version=0111
N: Name="Logitech USB Receiver"
P: Phys=usb-91500000.usb-otg-1/input0
S: Sysfs=/devices/platform/soc/91500000.usb-otg/usb1/1-1/1-1:1.0/0003:046D:C52F.0001/input/input2
U: Uniq=
H: Handlers=event2
B: PROP=0
B: EV=17
B: KEY=ffff0000 0 0 0 0
B: REL=1943
B: MSC=10
```

```
[root@canaan / ]$ test_mouse /dev/input/event2
#Click or move the mouse, and the serial port will be displayed correspondingly.

[root@canaan / ]$ test_keyboard /dev/input/event2
#Press different keys on the keyboard, and the serial port will have a corresponding display.
```

### 2.9 GPU_demo

#### 2.9.1 GPU_demo Overview {#291-gpu_demo简介}

GPU demo contains three executables

- `tiger`: Drawing a Tiger Vector Graphics
- `linearGrad`: Example of drawing a linear gradient
- `imgIndex`: Drawing Color Finding Representation Example

#### 2.9.2 Feature description {#292-feature说明}

GPU demo mainly covers the GPU's vector drawing, linear gradient (implemented by pattern), color search table three functions.

#### 2.9.3 Dependency on resources {#293-依赖资源}

File system is writeable.

#### 2.9.4 Instructions for use {#294-使用说明}

Enter a writeable directory, execute procedure

##### 2.9.4.1 tiger

little core running `tiger` The command, after execution, generates a tiger.png in the current directory, as shown in the following figure

![Tiger images](../../../../../../../docs/CanaanK230/part2/part1/${images}/e54764629a9e9fb63ec4340d316e4f42.png)

##### 2.9.4.2 linearGrad

little core running `linearGrad` The command, after execution, generates linearGrad.png in the current directory, as shown in the following figure

![Linear gradient](../../../../../../../docs/CanaanK230/part2/part1/${images}/24db1c231608cd26a5a981e055aa6910.png)

##### 2.9.4.3 imgIndex

little core running `imgIndex` Command, after execution completes generates 4 image files in the current directory as shown in the figure below

- `imgIndex1.png`: index1 mode, supports 2 colors

![index1](../../../../../../../docs/CanaanK230/part2/part1/${images}/9f7f9bfaedf0f183b63b59ace6e1569e.png)

- `imgIndex2.png`: Index2 mode, supports 4 colors

![index2](../../../../../../../docs/CanaanK230/part2/part1/${images}/c4bb92a96fd0ba1f4973a27ecd6f60eb.png)

- `imgIndex4.png`: Index4 mode, supports 16 colors

![index4](../../../../../../../docs/CanaanK230/part2/part1/${images}/9a3c47da0975b0226e75453a79a8da2c.png)

- `imgIndex8.png`: Index8 mode, supports 256 colors

![index8](../../../../../../../docs/CanaanK230/part2/part1/${images}/1f24a6530d8c0d1ed22bb3eea26a33fb.png)

##### 2.9.4.4 vglite_drm

little core running `vglite_drm` Command, which displays the pattern drawn by the GPU on the LCD screen, press again `Enter` Key displays the next pattern as shown in the figure

![The first pattern](../../../../../../../docs/CanaanK230/part2/part1/${images}/gpu-hdmi-2.jpg)

##### 2.9.4.5 vglite_cube

little core running `vglite_cube` command, which displays a rotating cube drawn by the GPU on the LCD screen, as shown in the following figure

![Cube](../../../../../../../docs/CanaanK230/part2/part1/${images}/gpu-hdmi-1.jpg)

The kernel will have a lot of print messages when this demo runs, if you don't want to display these messages you can lower the kernel print level

```
sysctl -w kernel.printk=6
```



### 2.10 DRM display demo {#210-drm显示demo}

#### 2.10.1 Demo Use {#2101-demo使用简介}

The demo runs on a K230 little core Linux system, specifically displaying images on the screen.

#### 2.10.2 Features description {#2102-features说明}

1. DRM supports 5 layers of image operation, specifically: 1 video layer and 4 OSD layers;
2. Video layer supports NV12, NV21, NV16, NV61 color spaces
3. OSD layer supports ARGB8888, ARGB4444, RGB888, RGB565 color spaces

#### 2.10.3 Dependency on resources {#2103-依赖资源}

HDMI Display Port

#### 2.10.4 Instructions for use {#2104-使用说明}

##### 2.10.4.1 Compilation {#21041-编译}

Software compilation references README.md in release sdk package

##### 2.10.4.2 Implementation {#21042-执行}

```
modetest -M canaan-drm -D 0 -a -s 38@36:1920x1080-30  -P 32@36:1920x1080@AR24 -v -F smpte
```

After executing the above command, a colored bar will appear on the HDMI display as shown below:

![Description of the image](../../../../../../../docs/CanaanK230/part2/part1/${images}/modetest_ar24_smpte_hdmi.png)

### 2.11 LVGL demo

#### 2.11.1 Demo Use {#2111-demo使用简介}

The demo runs on a K230 little core Linux system and displays a configuration interface on a HDMI display.

#### 2.11.3 Dependency on resources {#2113-依赖资源}

HDMI Display Port

#### 2.11.3 Instructions for use {#2113-使用说明}

##### 2.11.3.1 Compilation {#21131-编译}

Software compilation references README.md in release sdk package

##### 2.11.3.2 Implementation {#21132-执行}

```
lvgl_demo_widgets
```

After executing the above command, the configuration interface will be displayed on the HDMI monitor, as shown below:

![Description of the image](../../../../../../../docs/CanaanK230/part2/part1/${images}/lvgl_demo_widgets_hdmi.png)

### 2.12 Rtsp Streaming Demo {#212-rtsp推流demo}

#### 2.12.1 Demo Introduction {#2121-demo简介}

The demo implements rtsp push streams.

#### 2.12.2 Feature description {#2122-feature说明}

The demo supports audio and video streams simultaneously pushed to the RTS server, where through `mapi venc&aenc` The interface encodes audio video; push streams are pulled through URLs, and the demo currently supports 3-way URL pull streams.

#### 2.12.3 Dependency on resources {#2123-依赖资源}

You need a usb to eth port converter, connect the development board to the network cable

#### 2.12.4 Instructions for use {#2124-使用说明}

##### 2.12.4.1 Compilation {#21241-编译}

The release sdk package `README.md` The docker environment is a virtual machine that is built in the docker environment. `k230_sdk/src/common/cdk/user/out/little` Generate executable under rtsp_demo

##### 2.12.4.2 Implementation {#21242-执行}

The default sensor type used by rtsp_demo is IMX335_MIPI_2LANE_RAW12_1920X1080_30FPS_LINEAR, but the sensor type and other parameters can be modified via command line, as described below:

After launching the development board:

1. using `lsmod` Checks if the little core side has loaded the k_ipcm module, and if not, executes it `insmod k_ipcm.ko` Loading k_ipcm module
2. Initiating inter-core communication processes on the big core side, executing `./sample_sys_inif.elf`
3. Run under the little core side /mnt directory `./rtsp_demo` The default is 1-way h265 video encoding stream, resolution is 1280x720, if you need to transmit see the following parameters, when streaming mjpeg code stream, resolution currently supports maximum 2032x1944, minimum resolution is 640x480.

```
Usage: ./rtsp_demo -s 24 -n 2 -t h265 -w 1280 -h 720 -a 0  // Canmv-K230-V1.0/1.1 board
Usage: ./rtsp_demo -s 39 -n 2 -t h265 -w 1280 -h 720 -a 0  // Canmv-K230-V2.0 board
Usage: ./rtsp_demo -s 52 -n 2 -t h264 -w 480 -h 800 -a 0   // DshanPI-CanMV
                    -s: the sensor type:
                        see vicap doc
                    -n: the session number, range: 1, 2，3
                    -t: the video encoder type: h264/h265/mjpeg
                    -w: the video encoder width
                    -h: the video encoder height
                    -a: audio input type(0:mic input  1:headphone input):default 0.
```



Sensor type: `k230_docs/zh/01_software/board/mpp/K230_Camera_Sensor适配指南.md` The documentation describes k_vicap_sensor_type. The audio input type can be selected: on-board mic or headphone input.

When the small core is operational rtsp_demo, it will be printed in the following form: `rtsp://ip:8554/session0` The url address of the stream, where 0 represents the path 0, can be played by VLC pull the url stream; if you want to stop running, stop VLC pull the stream first and then execute `ctrl+c` Stop running rtsp_demo.

### 2.13 FaceAeDemo

#### 2.13.1 Demo Introduction {#2131-demo介绍}

The demo is used in big core, is a demo of VICAP, KPU, VO (video output), AERoi coordination, can be adjusted properly through the face detection interface to the brightness of exposure face.

#### 2.13.2 Compilation {#2132-编译}

1. First, refer to the README.md in the release sdk package and compile the image using docker.
2. After compilation, the sample (sample_face_ae.elf) is stored in this path by default `k230_sdk/src/big/mpp/userapps/sample/elf`
3. As KPU linkage requires testing model test.kmodel, the path is stored after compilation `k230_sdk/src/big/mpp/userapps/sample/elf`

#### 2.13.3 Implementation {#2133-执行}

```
cd /sharefs/app
./sample_face_ae.elf test.kmodel 1 # Arg1: Model Name, arg2: Open face ae
等待初始化完成提示任意字母+enter
键入a，键入回车，运行face ae demo
执行成功后，会打印每一帧图像的物理地址
```



### 2.14 FFT Demo

#### 2.14.1 Demo Introduction {#2141-demo-简介}

This demo is for verifying the fft api use, test fft functions, code seesrc/big/mpp/userapps/sample/sample_fft/

#### 2.14.2 Feature description {#2142-feature说明}

First fft calculation, then ifft calculation

#### 2.14.3 Dependency on resources {#2143-依赖资源}

No

#### 2.14.4 Instructions for use {#2144-使用说明}

##### 2.14.4.1 Compilation {#21441-编译}

> Please refer to README.md in the release sdk package.

##### 2.14.4.2 Implementation {#21442-执行}

1. After the little core system is up, run the following command on the big core command line:

   ```
   cd /sharefs/app;./sample_fft.elf
   ```

   The big core serial output is as follows:

   ```
   msh /sharefs/app>./sample_fft.elf 1 0
   -----fft ifft point 0064  -------
       max diff 0003 0001
       i=0045 real  hf 0000  hif fc24 org fc21 dif 0003
       i=0003 imag  hf ffff  hif 0001 org 0000 dif 0001
   -----fft ifft point 0064 use 133 us result: ok
   
   
   -----fft ifft point 0128  -------
       max diff 0003 0002
       i=0015 real  hf 0001  hif fca1 org fc9e dif 0003
       i=0031 imag  hf 0001  hif fffe org 0000 dif 0002
   -----fft ifft point 0128 use 121 us result: ok
   
   
   -----fft ifft point 0256  -------
       max diff 0003 0001
       i=0030 real  hf 0000  hif fca1 org fc9e dif 0003
       i=0007 imag  hf ffff  hif 0001 org 0000 dif 0001
   -----fft ifft point 0256 use 148 us result: ok
   
   
   -----fft ifft point 0512  -------
       max diff 0003 0003
       i=0060 real  hf 0000  hif fca1 org fc9e dif 0003
       i=0314 imag  hf 0001  hif fffd org 0000 dif 0003
   -----fft ifft point 0512 use 206 us result: ok
   
   
   -----fft ifft point 1024  -------
       max diff 0005 0002
       i=0511 real  hf 0000  hif fc00 org fc05 dif 0005
       i=0150 imag  hf 0000  hif fffe org 0000 dif 0002
   -----fft ifft point 1024 use 328 us result: ok
   
   
   -----fft ifft point 2048  -------
       max diff 0005 0003
       i=1022 real  hf 0000  hif fc00 org fc05 dif 0005
       i=1021 imag  hf 0000  hif 0003 org 0000 dif 0003
   -----fft ifft point 2048 use 574 us result: ok
   
   
   -----fft ifft point 4096  -------
       max diff 0005 0002
       i=4094 real  hf 027b  hif 041f org 0424 dif 0005
       i=0122 imag  hf 0000  hif 0002 org 0000 dif 0002
   -----fft ifft point 4096 use 1099 us result: ok
   ```

### 2.15 SDIO WIFI

#### 2.15.1 Demo Introduction {#2151-demo介绍}

The CANMV development board uses a SDIO WIFI AP6212 that supports 2.4G. It supports STA and softAP mode.

#### 2.15.2 Compilation {#2152-编译}

k230_sdk compiles CANMV configuration by default to support AP6212 WIFI.

make menuconfig

```
K230 SDK Configuration
    wifi configurations  --->
        [*] enable ap6212a
```

After enabling ap6212a, k230_sdk copies the firmware or nvram configuration required for WIFI to the file system.

make linux-menuconfig

```
Linux/riscv 5.10.4 Kernel Configuration
    Device Drivers  --->
        [*] Network device support  --->
            [*]   Wireless LAN  --->
                <M>   Broadcom FullMAC wireless cards support
                (/etc/firmware/fw_bcm43456c5_ag.bin) Firmware path
                (/etc/firmware/nvram.txt) NVRAM path
                    Enable Chip Interface (SDIO bus interface support)  --->
                    Interrupt type (In-Band Interrupt)  --->
```

Configuring the LINUX compiled WiFi driver, CANMV defaults to the STA and softAP coexistence mode of WiFi. Source path:

src/little/linux/drivers/net/wireless/bcmdhd

make buildroot-menuconfig

```
Buildroot 2021.02-git Configuration
    Target packages  --->
        Networking applications  --->
            [*] hostapd
            [*]   Enable hostap driver
            [*]   Enable nl80211 driver
            [ ]   Enable wired driver
            [*]   Enable ACS
            [*]   Enable EAP
            [*]   Enable WPS
            [*]   Enable WPA3 support
            [*]   Enable VLAN support
            [*]     Enable dynamic VLAN support
            [*]     Use netlink-based API for VLAN operations

            [*] wireless tools
                [*]   Install shared library

            [*] wpa_supplicant
                [*]   Enable nl80211 support
                [*]   Enable AP mode
                [*]     Enable Wi-Fi Display
                [*]     Enable mesh networking
                [*]   Enable autoscan
                [*]   Enable EAP
                [*]   Enable HS20
                [*]   Enable syslog support
                [*]   Enable WPS
                [*]   Enable WPA3 support
                [*]   Install wpa_clibinary
                [ ]   Install wpa_client shared library
                [*]   Install wpa_passphrase binary
                [*]   Enable support for the DBus control interface
```



Compiled buildroot, adding tools for wireless use.

The WIFI module is reset in uboot when the system starts. Source:

src/little/uboot/board/canaan/k230_canmv/board.c : board_late_init

WIFI module after system boot, if wlan down/up The WIFI module is powered up and powered down. Source code:

```
&gpio1 {
    status = "okay";
};

&mmc_sd0{
    status = "okay";
    io_fixed_1v8;
    rx_delay_line = <0x00>;
    tx_delay_line = <0x00>;
    bcmdhd_wlan {
        compatible = "android,bcmdhd_wlan";
        gpio_wl_reg_on = <&port1 0 GPIO_ACTIVE_HIGH>;
    };
};
```

#### 2.14.5 Implementation {#2145-执行}

STA is the abbreviation of Station, which is a terminal site device in the wireless network, can be seen as a client, generally speaking, the device in STA mode itself does not accept wireless access, the device connects to the AP node for network access, our mobile phone is as the STA connection router.

AP is an acronym for Access Point, which means wireless access point, and it is a central node of a wireless network that can be seen as a server. It acts as the central node of a network, providing wireless access services, allowing other wireless devices to access the node, and all wireless signal data from devices connected to the node must pass through it in order to exchange and access each other. General wireless routers, gateways, hotspots work in AP mode, allowing connections between AP nodes and AP nodes.

##### 2.14.5.1 STA testing {#21451-sta测试}

```
ifconfig -a
ifconfig  wlan0 up
wpa_supplicant -D nl80211 -i wlan0 -c /etc/wpa_supplicant.conf -B
wpa_cli -i wlan0 scan
wpa_cli -i wlan0 scan_result
wpa_cli -i wlan0 add_network
wpa_cli -i wlan0 set_network 1 psk '"12345678"'
wpa_cli -i wlan0 set_network 1 ssid '"wifi_test"'
wpa_cli -i wlan0 select_network 1
udhcpc -i wlan0 -q
```

##### 2.14.5.2 AP testing {#21452-ap测试}

```
[root@canaan ~ ]#cat /etc/hostapd.conf
ctrl_interface=/var/run/hostapd
driver=nl80211
ieee80211n=1
interface=wlan1
hw_mode=g
channel=6
beacon_int=100
dtim_period=1
ssid=k230_ap
auth_algs=1
ap_isolate=0
ignore_broadcast_ssid=0
```

```
ifconfig wlan1 192.168.1.1
udhcpd /etc/udhcpd.conf &
hostapd /etc/hostapd.conf &
```

sta can connect directly to k230_ap hotspots without password.

### 2.15 UVC_demo

#### 2.15.1 uvc_demo Introduction {#2151-uvc_demo简介}

The uvc demo uses the K230 development board as a USB camera, connected to the PC via USB cable, and the PC player can play the real camera image.

#### 2.15.2 Feature description {#2152-feature说明}

The current version supports bulk transfers and ISO transfers.

Current version only supports 640x480 NV12 format images 1280x720 H264/MJPEGFormat the image.

Supports configuration of PID, VID and device names by modifying shell scripts.

#### 2.15.3 Dependency on resources {#2153-依赖资源}

Type C cable connecting USB0 and PC

Camera application on PC or install PotPlayer software

#### 2.15.4 Instructions for use {#2154-使用说明}

##### 2.15.4.1 Compilation {#21541-编译}

Software compilation environment references README.md in the SDK.

1. The little core user program source code is located at `cdk/user/mapi/sample/camera`
2. little core drivers located in `linux/drivers/usb/dwc2`
3. little core drivers located in `linux/drivers/usb/gadget`
4. Big core programs involve the mpp repository and cdk

Big core rtt implements camera drive functionality.

Little core Linux implements USB drive functionality, using mapi to get camera images from big core.

see [K230_USB Applications_UVC Transmission of YUV and Code Streams](https://www.kendryte.com/k230/zh/dev/02_applications/tutorials/K230_USB应用实战_UVC传输YUV及编码码流.html)

##### 2.15.4.2 Implementation {#21542-执行}

After entering the big core rt-smart system, enter the /bin directory and execute

```
msh /sharefs/app>./sample_sys_init.elf
```

The little core Linux system, enter the `/mnt`, implementation

```
./canaan-camera.sh start otg0

./camera -t 24
./camera -t 52  // DshanPI-CanMV
```

Typec USB cable connect USB0 with PC, potplayer player play camera.

The default is to use BULK transfer, but it can be changed to ISO transfer using the following command.

```
./canaan-camera.sh stop

./canaan-camera.sh start otg0 iso

./camera -i -t 24  // Canmv-K230-V1.0/1.1 board
./camera -i -t 39  // Canmv-K230-V2.0 board
./camera -i -t 52  // DshanPI-CanMV
```

The -t option is used to specify the type of the vicap sensor, see `k230_docs/zh/01_software/board/mpp/K230_Camera_Sensor适配指南.md` In the documentation description for k_vicap_sensor_type, CanMV is specified to 24.

Enter the PotPlayer -&#62; `选项` -> `设备` -> `摄像头` Interface, `视频录制设备`->`设备` Select, `UVC Camera` `视频录制设备`-> `格式` Select, `H264 1280*720 30(P 16:9)` or `MJPG 1280*720 30(P 16:9)` or `NV12 640*360p 30(P 16:9)`

PotPlayer -> `打开` -> `摄像头/其他设备`

### 2.16 YUV Sensor demo

#### 2.16.1 Demo Introduction {#2161-demo简介}

Three-way sensor input, output yuv444 packed format to DDR via MCM hardware of the vicap, using the CSC function of nonai_2d hardware converted to nv12 format.

vicap binds nonai_2d, nonai_2d binds venc and vo, and makes rtsp streams and screens.

#### 2.16.2 Feature description {#2162-feature说明}

Only supports 1280x720 resolution.

#### 2.16.3 Dependency on resources {#2163-依赖资源}

Reliance on special switchboard hardware, as shown in the following figure:

![Description of the image](../../../../../../../docs/CanaanK230/part2/part1/${images}/yuv_sensor.png)

#### 2.16.4 Instructions for use {#2164-使用说明}

After entering the big core rt-smart system, execute

```
/sharefs/app/sample_yuv_sensor.elf
```

The little core Linux system is a very simple system.

```
/mnt/yuv_sensor_demo -n 
```

When the small core is operational rtsp_demo, it will be printed in the following form: `rtsp://10.100.228.150:8554/BackChannelTest0` The url address, where 0 represents the 0 route, can be played through VLC pull the url stream, and also connect HDMI output to the screen view