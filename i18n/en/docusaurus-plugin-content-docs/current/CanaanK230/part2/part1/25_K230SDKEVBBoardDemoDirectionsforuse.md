---
sidebar_position: 25
---

# K230 SDK EVB demo guide

## 1. Overview {#1-概述}

This document describes the demo functions provided by the K230 SDK, how to use them, etc. The executable programs on rt-smart are compiled by default in the little core /sharefs directory, and when testing big core programs, you need to wait for little core to start completely, and then enter / in the big core msh.sharefs/appTesting in the directory. Audio and video resource files used in each test demo are available at the following link 

## 2. Demo Introduction {#2-demo介绍}

### 2.1 Display_demo

#### 2.1.1 display_demo {#211-display_demo简介}

The VO (Video Output) module actively reads video and graphic data from the corresponding memory location and outputs video and graphic data through the corresponding display device. The chip supports display/write back devices, video layers, and graphic layers.

#### 2.1.2 Feature description {#212-feature说明}

video ouput contains three use cases, one is the dsi self-testing mode, vo and vvi binding testing, and vo layer insert frame testing

#### 2.1.3 Dependency on resources {#213-依赖资源}

Need a screen

#### 2.1.4 Instructions for use {#214-使用说明}

##### 2.1.4.1 Compilation {#2141-编译}

Software compilation references README.md in release sdk package

##### 2.1.4.2 Implementation {#2142-执行}

Dsi Self-Test Mode Demo Run

```
./sample_vo.elf 2
```

The color bar image will be displayed on the screen as follows:

![Background pattern Description has been generated automatically](../../../../../../../docs/CanaanK230/part2/part1/${images}/30666ad0db223389adabf15fe92e1e80.png)

1. vo and vvi binding demo runs

   `./sample_vo.elf 9`

   Then press return vvvi to start sending the argb data, and on pressing return the program exits

   The display effect is an alternate display of red, green and blue in three primary colors, as follows:

   ![Description of the image](../../../../../../../docs/CanaanK230/part2/part1/${images}/fa40ad5ac1c894a2243c684096dcd8b.png)

2. vo layer Insert frame demo run

   `./sample_vo.elf 7`

   After executing the command, press one time back to insert a picture in the user layer, and then press another time back to exit the program

   The effects are shown as follows:

   ![Description of the image](../../../../../../../docs/CanaanK230/part2/part1/${images}/965a442d281e6cc9d3ecbbedad808f10.png)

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



sensor_index = 1 `k230_docs/zh/01_software/board/mpp/K230_Camera_Sensor适配指南.md` The documentation description of k_vicap_sensor_type, default is 7

Examples:

```
./sample_venc.elf 0 -sensor 7 -o out.265
```



##### 2.2.4.2 MAPI encoding demo {#2242-mapi编码demo}

The default sensor type used by sample_venc is IMX335_MIPI_2LANE_RAW12_1920X1080_30FPS_LINEAR. The demo currently supports 3-way encoding, and the sensor type and other parameters can be modified via command line.

After launching the development board:

1. using `lsmod` Checks if the little core side has loaded the k_ipcm module, and if not, executes it `insmod k_ipcm.ko` Loading k_ipcm module
2. Initiating inter-core communication processes on the big core side, executing `./sample_sys_inif.elf`
3. Run under the /mnt directory on the little core side `./sample_venc` The default is 1-way h264 video encoding, resolution 1280x720, and the generated code stream file is stored in the /tmp directory. If you need to transfer it, you can refer to the following parameters:

```
Usage: ./sample_venc -s 0 -n 2 -o /tmp -t 0
                     -s or --sensor_type [sensor_index],\n");
                            see vicap doc
                     -n or --chn_num [number], 1, 2, 3
                     -t or --type [type_index]
                            0: h264 type
                            1: h265 type
                            2: jpeg type
                     -o or --out_path [output_path]
                     -h or --help, will print usage
```



sensor_index = 1 `k230_docs/zh/01_software/board/mpp/K230_Camera_Sensor适配指南.md` The documentation description of k_vicap_sensor_type, default is 7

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

Vdec demo implements the function of video decoding.H.264/H.265/JPEGThe input data formats supported are:.264/.264/.jpeg。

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
./sample_vdec.elf -i canaan.264
```

###### 2.4.4.1.2 Display of the VO decoded by MAPI VDEC {#24412-mapi-vdec绑定vo解码显示}

```
./sample_vdec.elf -i canaan.264
```

##### 2.4.4.2 Viewing the results {#2442-查看结果}

The decoding results can be viewed on the screen.

### 2.5 Audio_demo

#### 2.5.1 audio_demo introduction {#251-audio_demo简介}

audio demo audio demo is a demo that allows you to test audio input and output by calling the api interface. Audio input includes i2s and pdm modules, audio output includes i2s modules. The demo contains use cases that can test audio input or audio output separately, as well as use cases that can test audio input and output simultaneously.

#### 2.5.2 Feature description {#252-feature说明}

##### 2.5.2.1 Audio input {#2521-音频输入}

Audio input is analyzed for normality by capturing sounds from the environment and saving them as files.

Audio input includes i2s and pdm two modules testing, demo captured 15s hour audio data, captured file format is wav, can be used VLC directly play. i2s audio input has 2 groups, demo default use group 0 as audio input. pdm audio input has 4 groups, demo default use group 0 as audio input.

##### 2.5.2.2 Audio output {#2522-音频输出}

Audio output is judged by playing wav file, plug in headphones and listen to sound to judge whether it is normal.

Audio output only includes i2s module testing, demo by playing wav to test audio output functionality, can upload different audio formats wav file to test audio output functionality. i2s audio output has 2 groups, the default in the demo use group 0 as audio output.

##### 2.5.2.3 Audio input output {#2523-音频输入输出}

Audio input and output can be tested simultaneously.

1. Testing the functionality of the i2s module, i.e., real-time acquisition of sounds in the environment through the i2s audio input and output through the i2s audio output, connecting headphones to hear sounds in the environment in real time.
2. Testing the functionality of the PDM module, i.e., real-time acquisition of sounds in the environment through the PDM audio input and audio output through i2s, connecting headphones to hear sounds in the environment in real time.

##### 2.5.2.4 Audio codecs {#2524-音频编解码}

Built-ing711a/u 16bit audio codec, users can register other external codecs.

##### 2.5.2.5 Data links {#2525-数据链路}

1. Audio codec receives signal from analog microphone, converted to PCM data in I2S format, input to audio I2S; I2S output PCM data, through audio codec, turned to analog signal, this mode does not use digital IO, fixed use of I2S sdi0 and sdo0 interfaces.
2. The I2S is connected directly to the digital microphone and PA on the chip. There are two interface sets available: sdi0, sdo0 and sdi1, sdo1.
3. Outside-chip PDM microphone, input up to 8 PDM data to audio through 4 input data interfaces.

Audio related functions can be tested using the built-in codec or external devices (audio subboards). Using the built-in codec, one set of I2S audio inputs and outputs and audio codec related functions can be tested, and using the audio subboards, two sets of i2s audio inputs and outputs and four sets of pdm audio inputs can be tested.

![audio hw](../../../../../../../docs/CanaanK230/part2/part1/${images}/173605eb81594328bcb17479f8ea0525.png)

##### 2.5.2.6. Notes {#2526-注意事项}

1. The built-in codec supports 24bit maximum sampling accuracy, 32bit is not supported; therefore, only i2s audio input/output is supported when using the built-in codec.16/24 bit sampling accuracy.

2. The audio subboard i2s receive and send feedback test, only supports 32bit sampling accuracy. The reasons are as follows:

   Audio subboard capture using silicon microphone MSM261S3526Z0CM, I2S Philips format; Audio subboard output uses codec tm8211, i2s right-aligned format, 16bit sampling. Right because i2s modules receive and send use the same ws, send and receive running at the same time can only be configured in one i2s alignment format. In order to correctly acquire audio data, a silicon microphone MSM261S3526Z0CM is required, so the i2s receiver/transmitter is configured in the Philips I2S format. However, the output is right-aligned, so the output data loses accuracy. However, when using 32bit accuracy, the i2s alignment format is not affected and therefore has no effect.

   If the audio input or audio output is tested separately, not affected by sampling accuracy,16/24/32bitAll supported.

3. When using audio subboards to capture audio, sample rate support range (8k~48k).

   The audio subboard capture module uses a MSM261S3526Z0CM silicon microphone with a maximum clock of 4MHZ. When sampling at 96k (6.144MHZ) and 192k (12.288MHZ), the sound captured from the audio subboard is abnormal.

#### 2.5.3 Dependency on resources {#253-依赖资源}

1. Audio testing depends on the audio subboard.

The circuit diagram of the audio subboard is as follows:

![Icons, diagrams Description generated automatically](../../../../../../../docs/CanaanK230/part2/part1/${images}/e5a812cf93366dad91283fce4aea1008.png)

![Icons, diagrams Description generated automatically](../../../../../../../docs/CanaanK230/part2/part1/${images}/c2aafa076e1f78c99c824ed37f29592d.png)

When testing the i2s input-output, the audio subboard can be connected via jumper cap as follows:

![Jumper caps for i2s](../../../../../../../docs/CanaanK230/part2/part1/${images}/818c74d25d2fb4e277bd8cab41863b56.png)

pdm audio capture, when collecting data from group 0 pdm channel or group 1 pdm channel, using pins that do not conflict with i2s pins.

When using group 2 and group 3 pdm channels, switching to pdm channel mode is required using jumper caps as follows:

![Jumper caps for pdm](../../../../../../../docs/CanaanK230/part2/part1/${images}/d655177a42702226fff924fd4c150aa2.png)

#### 2.5.4 Instructions for use {#254-使用说明}

##### 2.5.4.1 Compilation {#2541-编译}

1. Software Compilation Environment Reference SDK `README.md`。
2. The sharefs environment is built, and all read and write files depend on sharefs.

##### 2.5.4.2 Implementation {#2542-执行}

After logging into the rt-smart system, go to the /sharefs directory, `sample_audio.elf` For testing demo.

- Inputable `./sample_audio.elf -help` See how to use the demo.
- `-type` Options to test the functionality of different modules;
- `-samplerate` Option to configure different sample rates for audio input and output (8k-192k), default 44.1k;
- `-enablecodec` Use of an on-board codec or external audio sub-card;
- `-loglevel` Printing the kernel log level;
- `-bitwidth` Set the audio sampling precision (16/24/32);
- `-filename` Loading or storingwav/g711The name of the file.

![Text Description has been automatically generated](../../../../../../../docs/CanaanK230/part2/part1/${images}/e73b403fe42ae077746ee4e5928a1d86.png)

###### 2.5.4.2.1 I2S audio input testing {#25421-i2s音频输入测试}

- Input `./sample_audio.elf -type 0` to capture pcm audio data in 15s,
- `-samplerate` Options to select audio captured at different sample rates,
- `-bitwidth` Come and set different sampling accuracy,
- `-enablecodec` Set whether to use the built-in codec,
- `-filename` Save data to file. After 15s of data collection, demo exits automatically.

The test is performed by calling the following function: `kd_mpi_ai_get_frame` and `kd_mpi_ai_release_frame` Note that the ai dev number for i2s is 0.

![i2s input](../../../../../../../docs/CanaanK230/part2/part1/${images}/100ece476c397937609fc134d00b06f4.png)

###### 2.5.4.2.2 pdm audio input test {#25422-pdm音频输入测试}

- Input `./sample_audio.elf -type 1` To capture pcm audio data in 15s
- `-samplerate` Options to select audio captured at different sample rates
- `-bitwidth` Come and set different sampling accuracy
- `-enablecodec` Sets whether to use the built-in codec. After 15s of data capture, demo exits automatically and saves data to a file.

The test is performed by calling the following function: `kd_mpi_ai_get_frame` and `kd_mpi_ai_release_frame` The data is collected by the PDM. Note that the ai dev number for the PDM is 1.

![pdm in log](../../../../../../../docs/CanaanK230/part2/part1/${images}/f3da90949599f726a60f56b35b69f7cb.png)

###### 2.5.4.2.3 I2S audio output testing {#25423-i2s音频输出测试}

The demo will loop play a wav file (any other wav file is also possible), and the user can press any key to exit the feature test.

The test is performed by calling the following function: `kd_mpi_ao_send_frame` To output sound in real time.

![Text Description has been automatically generated](../../../../../../../docs/CanaanK230/part2/part1/${images}/09cbde8d64c0df2f2cb4f7c96e00ec99.png)

###### 2.5.4.2.4 I2S audio input output API interface testing {#25424-i2s音频输入输出api接口测试}

Input `./sample_audio.elf -type 3 -bitwidth 32` The audio input output function is tested in real time through the API interface.

By calling the API: `kd_mpi_ai_get_frame` Get audio data and call `kd_mpi_ao_send_frame` Output audio data to test the audio input and output functionality. Users can press any key to exit the functionality test. During the test, real-time output of the time stamp information captured by the ai is provided.

![Text Description has been automatically generated](../../../../../../../docs/CanaanK230/part2/part1/${images}/8438ab40fd6e987e1a8878660364143a.png)

![Description of the image](../../../../../../../docs/CanaanK230/part2/part1/${images}/d8f4d2a4c90f58fe67a7343a836f1b18.png)

###### 2.5.4.2.5 System binding test of I2S audio input and output modules {#25425-i2s音频输入和输出模块的系统绑定测试}

Input `./sample_audio.elf -type 4` The audio input and output functions are tested in real time by connecting the ai and ao modules.

Binding the API interface by calling the system: `kd_mpi_sys_bind` The ai and ao modules are bound together to test the audio input and output functionality. Users can press any key to exit the functionality test.

![Text Description has been automatically generated](../../../../../../../docs/CanaanK230/part2/part1/${images}/2bd93e4768f76c6af98aa69137156f09.png)

###### 2.5.4.2.6 pdm audio input, i2s output api interface testing {#25426-pdm音频输入i2s输出api接口测试}

Input `./sample_audio.elf -type 5 -bitwidth 32` The audio input output function is tested in real time through the API interface.

Get audio data and call it by calling the API interface: kd_mpi_ai_get_frame `kd_mpi_ao_send_frame` Output audio data to test the audio input and output functionality. Users can press any key to exit the functionality test. During the test, real-time output of the time stamp information captured by the ai is provided.![pdm in i2s out log](../../../../../../../docs/CanaanK230/part2/part1/${images}/b7e6e2c2a324b2f5fd97cdafed0a1816.png)

###### 2.5.4.2.7 pdm audio input, i2s output system binding test {#25427-pdm音频输入i2s输出系统绑定测试}

Input `./sample_audio.elf -type 6 -bitwidth 32` The audio input and output functions are tested in real time by connecting the ai and ao modules.

Binding the API interface by calling the system: `kd_mpi_sys_bind` The ai and ao modules are bound together to test the audio input and output functionality. Users can press any key to exit the functionality test.

![pdm in is2 out bind](../../../../../../../docs/CanaanK230/part2/part1/${images}/db1519081e96825e6bf20f520a28ebb8.png)

###### 2.5.4.2.8 Coding test {#25428-编码测试}

Gets ai data and encodes it to save to file. Codec only supportedg711a/u，16bit。

System binding: `./sample_audio.elf -type 7 -bitwidth 16 -enablecodec 1 -filename /sharefs/i2s_codec.g711a`

![audio enc bind log](../../../../../../../docs/CanaanK230/part2/part1/${images}/d100e8aff87b92e3903227ace2822675.png)

API interface: `./sample_audio.elf -type 9 -bitwidth 16 -enablecodec 1 -filename /sharefs/i2s_codec.g711a`

![audio enc log](../../../../../../../docs/CanaanK230/part2/part1/${images}/8c32c668277867b2ab314e47c2d96d03.png)

###### 2.5.4.2.9 Decoding Testing {#25429-解码测试}

Read file data and decode for playback. Decoding only supportedg711a/u，16bit。

System binding: `./sample_audio.elf -type 8 -filename /sharefs/gyz.g711a -enablecodec 1 -bitwidth 16`

![audio dec bind](../../../../../../../docs/CanaanK230/part2/part1/${images}/764192b171dc3580719e4e2f6bfecaef.png)

API interface: `./sample_audio.elf -type 10 -filename /sharefs/gyz.g711a -enablecodec 1 -bitwidth 16`

![audio dec](../../../../../../../docs/CanaanK230/part2/part1/${images}/48a50a418c0daae2a69d6bb70306b0b8.png)

###### 2.5.4.2.10 Audio Full-Flow Testing {#254210-音频全流程测试}

1) Recording module ai-&#62;aenc-&#62;file and playback module file-&#62;adec-&#62;ao are both running at the same time, simulating the voice-over scene. Using the built-in codec, 16bit accuracy to simulate. `-filename` to select the file to play, in the g711a format, `-samplerate` Record file name: After the file name for playback +`_rec` The filename is: `/sharefs/test.g711a` The recorded file is named: `/sharefs/test.g711a_rec`.

![Description of the image](../../../../../../../docs/CanaanK230/part2/part1/${images}/96d5c266517e45cfc95d9bcb65bcebaa.png)

2) ai-&#62;aenc, adec-&#62;ao two links link loop test. Using built-in codec, 16bit accuracy to simulate.

Test the stream timestamp after g711 encoding.

![Description of the image](../../../../../../../docs/CanaanK230/part2/part1/${images}/4ecbd28b50bd69bd41b768f4f2755970.png)

Input `cat /proc/umap/sysbind` System bindings between modules can be viewed.

![Description of the image](../../../../../../../docs/CanaanK230/part2/part1/${images}/23f111756ad924f5538cce7c691da0df.png)

###### 2.5.4.2.11 mapi audio testing {#254211-mapi音频测试}

Make sure the big core has started the inter-kernel communication process: Run on the big core: `/bin/sample_sys_init.elf &` Make sure little core loads the inter-kernel communication driver module: `insmod /mnt/k_ipcm.ko`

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

The current version supports image acquisition preview for OV9732 and OV9286, imx335 three camera modules, supports up to three data streams output from a single camera, and up to three camera data input.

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
usage: ./sample_vicap -mode 0 -dev 0 -sensor 0 -chn 0 -chn 1 -ow 640 -oh 480 -preview 1 -rotation 1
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
| -sensor      | 0: ov9732@1280x720, 1: ov9286_ir@1280x720, 2: ov9286_speckle@1280x720, 3: imx335_2lan@1920x1080, 4:imx335_2lan@2592x1944, 5: imx335_4lan@2592x1944 | Specifies the sensor type currently used. The current system supports three types of image output: ov9732 1280x720 RGB image output, ov9286 1280x720 infrared image output, and ov9286 1280x720 scattered image output. imx335 outputs an image in rgb. |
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
./sample_vicap -dev 0 -sensor 0 -chn 0 -chn 1 -ow 640 -oh 480
```

Note: bind ov9732@1280x720 RGB to vicap device 0 and enable vicap device output channels 0 and 1, where channel 0 output size is default to input image size (1280x720) and channel 1 output image size is 640x480

Example 2:

```
./sample_vicap.elf -mode 1 -dev 0 -sensor 0 -chn 0 -ow 1080 -oh 720 -dev 1 -sensor 1 -chn 0 -ow 1080 -oh 720 -dev 2 -sensor 2 -chn 0 -ow 1080 -oh 720 -preview 0
```

Note: Three inputs and outputs. Bind ov9732@1280x720 RGB to VICAP device 0 and set channel 0 output size to 1080x720 image; bind ov9286@1280x720 IR to VICAP device 1 and set channel 0 output size to 1080x720 image; bind ov9286@1280x720 Spot to VICAP device 2 and set channel 0 output size to 1080x720 image (no preview);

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
/bin/sample_dma.elf
```

Test messages will appear on the screen, and input q to end the run.

1. Binding mode demo run

```
/bin/sample_dma_bind.elf
```

Test messages will appear on the screen, and input q to end the run.

### 2.8 DPU_demo

#### 2.8.1 dpu_demo Overview {#281-dpu_demo简介}

##### 2.8.1.1 Non-binding mode {#2811-非绑定模式}

Parse parameters from the configuration file and configure device properties and channel properties for dpu, read and configure reference and template maps from specified paths, loop input infrared and scatter maps, obtain results and test for correct calculation.

##### 2.8.1.2 Binding mode {#2812-绑定模式}

Parse parameters from the configuration file and configure device properties and channel properties for dpu, read and configure reference maps and template maps from the specified path, pipeline binding with vvi as an simulated pre-level, input infrared and scattered maps, dpu calculates results, user state obtains results and saves depth maps as a file (depth maps can be opened with the appropriate software), press q to exit the program.

#### 2.8.2 Feature description {#282-feature说明}

Includes configuration file parsing, device and channel property configuration, device and channel start-up pause, user state input data, output results, release results, and pipeline bound input/output.

#### 2.8.3 Dependency on resources {#283-依赖资源}

No

#### 2.8.4 Instructions for use {#284-使用说明}

##### 2.8.4.1 Compilation {#2841-编译}

The software compilation environment is referenced in the SDK as README.md. Since this module depends on files, the following steps are required during compilation:

##### 2.8.4.2 Implementation {#2842-执行}

1. demo The required configuration files and input output of the golden data are stored in `k230_sdk/test_resource/dpu` The entire text of the report could be included under the index for ease of use. `dpu` Copy folder to `/sharefs/` (on `sharefs`, see the corresponding documentation). After you copy the files, the large core will have `/sharefs/dpu/` Contents.

2. set `k230_sdk/src/big/mpp/userapps/sample/elf/sample_dpu.elf` Copy to `/sharefs/`.

3. Demo Running in Non-Binding Mode

   `/sharefs/sample_dpu.elf /sharefs/dpu/`

   The test message will be displayed on the screen, and the run will end after 10 frames. In the above command, the parameter `/sharefs/dpu/` This can be set based on the path where the user profile is actually stored.

4. Binding mode demo run

   `/sharefs/sample_dpu.elf /sharefs/dpu/ BOUND`

   The test message will appear on the screen, and enter q to stop running. In the above command, the parameter `/sharefs/dpu/` This can be set based on the path where the user profile is actually stored.

### 2.9 UVC_demo

#### 2.9.1 Introduction to uvc_demo {#291-uvc_demo简介}

The uvc demo uses the K230 development board as a USB camera, connected to the PC via USB cable, and the PC player can play the real camera image.

#### 2.9.2 Feature description {#292-feature说明}

The current version supports bulk transfers and ISO transfers.

Current version only supports 640x480 NV12 format images 1280x720 H264/MJPEGFormat the image.

Supports configuration of PID, VID and device names by modifying shell scripts.

#### 2.9.3 Dependency on resources {#293-依赖资源}

Camera modules,OV9732/IMX335Camera.

Type C cable connecting USB0 and PC

Camera application on PC or install PotPlayer software

#### 2.9.4 Instructions for use {#294-使用说明}

##### 2.9.4.1 Compilation {#2941-编译}

Software compilation environment references README.md in the SDK.

1. The little core user program source code is located at `cdk/user/mapi/sample/camera`
2. little core drivers located in `linux/drivers/usb/dwc2`
3. little core drivers located in `linux/drivers/usb/gadget`
4. Big core programs involve the mpp repository and cdk

Big core rtt implements camera drive functionality.

Little core Linux implements USB drive functionality, using mapi to get camera images from big core.

see [K230_USB Applications_UVC Transmission of YUV and Code Streams](https://www.kendryte.com/k230/zh/dev/02_applications/tutorials/K230_USB应用实战_UVC传输YUV及编码码流.html)

##### 2.9.4.2 Implementation {#2942-执行}

After entering the big core rt-smart system, enter the /bin directory and execute

```
msh /sharefs/app>./sample_sys_init.elf
```



The little core Linux system, enter the `/mnt`, implementation

```
./canaan-camera.sh start otg0

./camera -t 7
```



Typec USB cable connect USB0 with PC, potplayer player play camera.

The default is to use BULK transfer, but it can be changed to ISO transfer using the following command.

```
./canaan-camera.sh stop

./canaan-camera.sh start otg0 iso

./camera -i -t 7
```



The -t option is used to specify the type of the vicap sensor, see `k230_docs/zh/01_software/board/mpp/K230_Camera_Sensor适配指南.md` The documentation describes k_vicap_sensor_type, with a default value of 7.

Enter the PotPlayer -&#62; `选项` -> `设备` -> `摄像头` Interface, `视频录制设备`->`设备` Select, `UVC Camera` `视频录制设备`-> `格式` Select, `H264 1280*720 30(P 16:9)` or `MJPG 1280*720 30(P 16:9)` or `NV12 640*360p 30(P 16:9)`

PotPlayer -> `打开` -> `摄像头/其他设备`

### 2.10 USB_demo

#### 2.10.1. USB_demo 2.10.1 Introduction {#2101-usb_demo简介}

USB demo currently debugged 4 functions,

Since K230 upgrade function can only use USB0, so USB0 as a device, simulate U disk, simulate mouse keyboard. Jumping cable cap can not connect J5pin1/pin2As a device, it cannot provide 5V power.

As a host, connect the USB drive, connect the mouse keyboard. You need to use jumper cap to connect J5pin3/pin45V power supply.

#### 2.10.2 Feature description {#2102-feature说明}

The USB demo function is the native integrated function of the Linux system.

#### 2.10.3 Dependency on resources {#2103-依赖资源}

typeC, typeC to typeA.

#### 2.10.4 Instructions for use {#2104-使用说明}

##### 2.10.4.1 Emulating USB as a device {#21041-作为device模拟u盘}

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



Connect the USB0 of the development board, typeC connect to PC, display U disk connection on PC.

##### 2.10.4.2 Connecting the USB drive as a host {#21042-作为host连接u盘}

K230 development board USB1 through typeC to typeA connect U disk.

##### 2.10.4.3 Mouse keyboard as device {#21043-作为device模拟鼠标键盘}

K230 development board USB0 through typeC connected to another computer device to test

```
[root@canaan / ]#gadget-hid.sh

[root@canaan / ]#hid_gadget_test /dev/hidg0 mouse
#Based on the prompt input corresponding operation, such as -123 -123, you can see the mouse pointer move on the PC.

[root@canaan / ]#hid_gadget_test /dev/hidg1 keyboard
#Based on the prompt input, you can see similar keyboard input on a PC. For example, a b c --return
```



##### 2.10.4.4 Connecting the mouse keyboard as a host {#21044-作为host连接鼠标键盘}

K230 development board USB1 through typeC to typeA mouse or keyboard connection.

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



### 2.11 GPU_demo

#### 2.11.1 GPU_demo Introduction {#2111-gpu_demo简介}

GPU demo contains three executables

- `tiger`: Drawing a Tiger Vector Graphics
- `linearGrad`: Example of drawing a linear gradient
- `imgIndex`: Drawing Color Finding Representation Example

#### 2.11.2 Feature description {#2112-feature说明}

GPU demo mainly covers the GPU's vector drawing, linear gradient (implemented by pattern), color search table three functions.

#### 2.11.3 Dependency on resources {#2113-依赖资源}

File system is writeable.

#### 2.11.4 Instructions for use {#2114-使用说明}

Enter a writeable directory, execute procedure

##### 2.11.4.1 tiger

Operations `tiger` The command, after execution, generates a tiger.png in the current directory, as shown in the following figure

![Tiger images](../../../../../../../docs/CanaanK230/part2/part1/${images}/e54764629a9e9fb63ec4340d316e4f42.png)

##### 2.11.4.2 linearGrad

Operations `linearGrad` The command, after execution, generates linearGrad.png in the current directory, as shown in the following figure

![Linear gradient](../../../../../../../docs/CanaanK230/part2/part1/${images}/24db1c231608cd26a5a981e055aa6910.png)

##### 2.11.4.3 imgIndex

Operations `imgIndex` Command, after execution completes generates 4 image files in the current directory as shown in the figure below

- `imgIndex1.png`: index1 mode, supports 2 colors

![index1](../../../../../../../docs/CanaanK230/part2/part1/${images}/9f7f9bfaedf0f183b63b59ace6e1569e.png)

- `imgIndex2.png`: Index2 mode, supports 4 colors

![index2](../../../../../../../docs/CanaanK230/part2/part1/${images}/c4bb92a96fd0ba1f4973a27ecd6f60eb.png)

- `imgIndex4.png`: Index4 mode, supports 16 colors

![index4](../../../../../../../docs/CanaanK230/part2/part1/${images}/9a3c47da0975b0226e75453a79a8da2c.png)

- `imgIndex8.png`: Index8 mode, supports 256 colors

![index8](../../../../../../../docs/CanaanK230/part2/part1/${images}/1f24a6530d8c0d1ed22bb3eea26a33fb.png)

##### 2.11.4.4 vglite_drm

Operations `vglite_drm` Command, which displays the pattern drawn by the GPU on the LCD screen, press again `Enter` Key displays the next pattern as shown in the figure

![The first pattern](../../../../../../../docs/CanaanK230/part2/part1/${images}/gpu-1-1721379508404-90.jpg)

![The second pattern](../../../../../../../docs/CanaanK230/part2/part1/${images}/gpu-3-1721379510737-93.jpg)

##### 2.11.4.5 vglite_cube

Operations `vglite_cube` command, which displays a rotating cube drawn by the GPU on the LCD screen, as shown in the following figure

![Cube](../../../../../../../docs/CanaanK230/part2/part1/${images}/gpu-11.jpg)

The kernel will have a lot of print messages when this demo runs, if you don't want to display these messages you can lower the kernel print level

```
sysctl -w kernel.printk=6
```



### 2.12 DRM display demo {#212-drm显示demo}

#### 2.12.1 Demo Use {#2121-demo使用简介}

The demo runs on a K230 little core Linux system, specifically displaying images on the screen.

#### 2.12.2 Features description {#2122-features说明}

1. DRM supports 5 layers of image operation, specifically: 1 video layer and 4 OSD layers;
2. Video layer supports NV12, NV21, NV16, NV61 color spaces
3. OSD layer supports ARGB8888, ARGB4444, RGB888, RGB565 color spaces

#### 2.12.3 Dependency on resources {#2123-依赖资源}

LCD screen

#### 2.12.4 Instructions for use {#2124-使用说明}

##### 2.12.4.1 Compilation {#21241-编译}

Software compilation references README.md in release sdk package

##### 2.12.4.2 Implementation {#21242-执行}

```
modetest -M canaan-drm -D 0 -a -s 38@36:1080x1920-30  -P 31@36:1080x1920@NV12 -v -F smpte
```



After executing the above command, a colored bar will appear on the LCD screen as shown below:

![Description of the image](../../../../../../../docs/CanaanK230/part2/part1/${images}/modetest_video0_nv12.jpg)

### 2.13 LVGL demo

#### 2.13.1 Demo Use Guide {#2131-demo使用简介}

The demo runs on a K230 little core Linux system and displays a configuration interface on the screen that supports touch operation.

#### 2.13.3 Dependency on resources {#2133-依赖资源}

LCD screen

#### 2.13.2 Features description {#2132-features说明}

1. Support button, slider function
2. Support Touch Function

#### 2.13.4 Instructions for use {#2134-使用说明}

##### 2.13.4.1 Compilation {#21341-编译}

Software compilation references README.md in release sdk package

##### 2.13.4.2 Implementation {#21342-执行}

```
lvgl_demo_widgets
```



After executing the above command, the configuration interface is displayed on the LCD screen and can be configured via touch screen as shown below:

![Description of the image](../../../../../../../docs/CanaanK230/part2/part1/${images}/lvgl_demo_widgets-1721379517591-100.png)

### 2.14 Rtsp Stream Demo {#214-rtsp推流demo}

#### 2.14.1 Demo Introduction {#2141-demo简介}

The demo implements rtsp push streams.

#### 2.14.2 Feature description {#2142-feature说明}

The demo supports audio and video streams simultaneously pushed to the RTS server, where through `mapi venc&aenc` The interface encodes audio video; push streams are pulled through URLs, and the demo currently supports 3-way URL pull streams.

#### 2.14.3 Dependency on resources {#2143-依赖资源}

You need a usb to eth port converter, connect the development board to the network cable

#### 2.14.4 Instructions for use {#2144-使用说明}

##### 2.14.4.1 Compilation {#21441-编译}

The release sdk package `README.md` The docker environment is a virtual machine that is built in the docker environment. `k230_sdk/src/common/cdk/user/out/little` Generate executable under rtsp_demo

##### 2.14.4.2 Implementation {#21442-执行}

The default sensor type used by rtsp_demo is IMX335_MIPI_2LANE_RAW12_1920X1080_30FPS_LINEAR, but the sensor type and other parameters can be modified via command line, as described below:

After launching the development board:

1. using `lsmod` Checks if the little core side has loaded the k_ipcm module, and if not, executes it `insmod k_ipcm.ko` Loading k_ipcm module
2. Initiating inter-core communication processes on the big core side, executing `/sharefs/app/sample_sys_init.elf`
3. Run under the little core side /mnt directory `./rtsp_demo` The default is 1-way h265 video encoding stream, resolution is 1280x720, if you need to transmit see the following parameters, when streaming mjpeg code stream, resolution currently supports maximum 2032x1944, minimum resolution is 640x480.

```
Usage: ./rtsp_demo -s 0 -n 2 -t h265 -w 1280 -h 720 -a 0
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

### 2.15 FaceAeDemo

#### 2.15.1 Demo Introduction {#2151-demo介绍}

The demo is used in big core, is a demo of VICAP, KPU, VO (video output), AERoi coordination, can be adjusted properly through the face detection interface to the brightness of exposure face.

#### 2.15.2 Compilation {#2152-编译}

1. First, refer to the README.md in the release sdk package and compile the image using docker.
2. After compilation, the sample (sample_face_ae.elf) is stored in this path by default `k230_sdk/src/big/mpp/userapps/sample/elf`
3. As KPU linkage requires testing model test.kmodel, the path is stored after compilation `k230_sdk/src/big/mpp/userapps/sample/elf`

#### 2.15.3 Implementation {#2153-执行}

The operating system is a virtual machine that is used to create and manage the system. `sample_face_ae.elf` and `test.kmodel` The little core shares the file system to the big core. Files can be placed on the little core file system by mounting, transferring via tftp, etc. The current default files are already stored in the little core ~ directory.

```
cd /mnt
insmod k_ipcm.ko
mkdir /sharefs
cp ~/sample_face_ae.elf /sharefs/
cp test.kmodel /sharefs/
./sharefs &
```



After the little core starts sharefs, the big core shares the file system with sample and kmodel

```
cd /sharefs
./sample_face_ae.elf test.kmodel 1 # Arg1: Model Name, arg2: Open face ae
等待初始化完成提示任意字母+enter
键入a，键入回车，运行face ae demo
执行成功后，会打印每一帧图像的物理地址
```



### 2.16 DPU_Vicap_demo

#### 2.16.1 demo introduction {#2161-demo-简介}

The demo process is as follows:

1. Launch of vicap;
2. a frame scatter map dumped in user state;
3. The scatter map obtained from vicap is sent to dma for processing by rotation of 90 degrees;
4. Image after dma rotation in user state;
5. The dma rotated image is sent to the dpu for deep processing;
6. Depth map after dpu processing in user state;
7. Save as a file to the large little core share directory `/sharefs` Come on, we can go. `mnt` The action shares the file on the server and uses the tool to view the depth map.

#### 2.16.2 Feature description {#2162-feature-说明}

The isp captures the image, the dma rotates the image, and the dpu performs deep processing.

#### 2.16.3 Dependency on resources {#2163-依赖资源}

Calibration files are required, including profile and reference chart files. Profile and reference chart files need to be matched with sensor. The paths to profile and reference chart files are in `k230_sdk/test_resource/dpu` Under the directory, the profile and reference diagram files correspond only to sensor1.

#### 2.16.4 Instructions for use {#2164-使用说明}

##### 2.16.4.1 Compilation {#21641-编译}

1. Place the profile and reference diagram files in `k230_sdk/src/big/rt-smart/userapps/root/bin/dpu`, the following figure is shown: ![conf_file](../../../../../../../docs/CanaanK230/part2/part1/${images}/demo_dpu_conf_ref_file_02140401.png)
2. in `k230_sdk` Execute compilation commands under directories `make`
3. After the compilation is completed, `k230_sdk/src/big/mpp/userapps/sample/elf` There will be a demo corresponding to the directory. `sample_dpu_vicap.elf` Documents. `k230_sdk/output/k230_evb_defconfig/images` The system image file will be in the directory `sysimage-sdcard.img`。

For more detailed compilation procedures, refer to README.md in the release sdk package.

##### 2.16.4.2 Implementation {#21642-执行}

1. Mount nfs using the following command:

   ```
   ifconfig eth0 up
   udhcpc
   # The IP address and path of the server is the same as the IP address and path of the server.
   mount -t nfs 10.10.1.94:/home/user/nfs  /sharefs -o nolock
   ```

   

   You can see the little core after the successful mounting. `/sharefs` Directory, demo to be compiled `sample_dpu_vicap.elf` Copy to the nfs directory of the server (here is `/home/user/nfs` I'm in the big core rtt. `/sharefs` You can also see the corresponding elf file below.

2. Use of commands `./sample_dpu_vicap.elf -dev 0 -sensor 2 -chn 0 -preview 1 -rotation 1` Start the demo, and output the print information as shown below:

   ![run](../../../../../../../docs/CanaanK230/part2/part1/${images}/dpu_demo_run_02140401.png)

3. Input `d` The output print information is as follows:

   ![save](../../../../../../../docs/CanaanK230/part2/part1/${images}/dpu_demo_save_02140401.png)

4. Input `q` The withdrawal procedure.

5. At the same time `/sharefs` There is a `depth_out.bin` The file, which is the depth map file of the dpu output, can be opened with the appropriate software.

##### 2.16.4.3 The effect is as follows {#21643-效果如下}

1. The actual scenario is as follows:

   ![real](../../../../../../../docs/CanaanK230/part2/part1/${images}/dpu_demo_real_02140401.jpg)

2. The scattered images taken by the sensor are as follows:

   ![vicap](../../../../../../../docs/CanaanK230/part2/part1/${images}/dpu_demp_vicap_02140401.jpg)

3. dma The scatter plot after clockwise rotation of 90 degrees is as follows:

   ![dma](../../../../../../../docs/CanaanK230/part2/part1/${images}/dpu_demo_dma_02140401.jpg)

4. The depth chart result of the dpu output is as follows:

   ![dpu](../../../../../../../docs/CanaanK230/part2/part1/${images}/dpu_demo_dpu_02140401.jpg)

### 2.17 VICAP_DMA_DPU_demo

#### 2.17.1 demo introduction {#2171-demo-简介}

The demo process is as follows:

1. bind vicap to dma, and dma to dpu;
2. Initiation of dpu, dma, vicap;
3. isp sends the scatter map to dma, which rotates 90 degrees and sends it to dpu, which prints the depth map address on the screen after depth processing;

#### 2.17.2 Feature description {#2172-feature-说明}

The isp captures the image, the dma rotates the image, and the dpu performs deep processing.

#### 2.17.3 Dependency on resources {#2173-依赖资源}

Calibration files are required, including profile and reference chart files. Profile and reference chart files need to be matched with sensor. The paths to profile and reference chart files are in `k230_sdk/test_resource/dpu` Under the directory, the profile and reference diagram files correspond only to sensor1.

#### 2.17.4 Instructions for use {#2174-使用说明}

##### 2.17.4.1 Compilation {#21741-编译}

1. Place the profile and reference diagram files in `k230_sdk/src/big/rt-smart/userapps/root/bin/dpu`, the following figure is shown:

   ![conf_file](../../../../../../../docs/CanaanK230/part2/part1/${images}/demo_dpu_conf_ref_file_02140401.png)

2. in `k230_sdk` Execute compilation commands under directories `make`

3. After the compilation is completed, `k230_sdk/src/big/mpp/userapps/sample/elf` There will be a demo corresponding to the directory. `sample_vdd_r.elf` Documents. `k230_sdk/output/k230_evb_defconfig/images` The system image file will be in the directory `sysimage-sdcard.img`。

> For more detailed compilation procedures, refer to README.md in the release sdk package.

##### 2.17.4.2 Implementation {#21742-执行}

1. Mount nfs using the following command:

   ```
   ifconfig eth0 up
   udhcpc
   # The IP address and path of the server is the same as the IP address and path of the server.
   mount -t nfs 10.10.1.94:/home/user/nfs  /sharefs -o nolock
   ```

   

   You can see the little core after the successful mounting. `/sharefs` Directory, demo to be compiled `sample_vdd_r.elf` Copy to the nfs directory of the server (here is `/home/user/nfs` I'm in the big core rtt. `/sharefs` You can also see the corresponding elf file below.

2. Use of commands `./sample_vdd_r.elf` Launching demo;

3. Input `q` Stops the demo running and saves the depth map as a file to `/sharefs` The following names are `depthout.bin`

4. The depth chart can be viewed using the appropriate software.

5. The results are as follows:

   ![depth](../../../../../../../docs/CanaanK230/part2/part1/${images}/dpu_demo_bind_depth_02150402.png)

### 2.18 Voice Talk Demo {#218-语音对讲demo}

#### 2.18.1 Demo Introduction {#2181-demo简介}

This demo is used to demonstrate the two-way transmission and processing of audio data (the current version implements some voice interaction functionality)

#### 2.18.2 Feature description {#2182-feature说明}

The voice intercom involves two ends, both of which can real-time capture encoding to send audio data to the other end, and also receive audio data from the other end to decode and output. The current implementation refers to ONVIF, extending backchannel on the basis of rtsp protocol, thus supporting the sending of audio data from client to server; server and client are used below to refer to the two ends of the voice intercom respectively.

The functions currently implemented are as follows:

1. The audio stream format is G711 mu-Law;
2. The server implements real-time audio capture encoding and sending, and receives audio data from the client through the backchannel for decoding and output; The receiver does not implement jitter buffer;
3. The client side implements the reception, decoding and playback of audio streams, as well as real-time capture of audio, G711 mu-Law encoding, and sending it to the server via backchannel; The receiver side does not implement jitter buffer;
4. Supports only one-to-one interaction (supports only one-way backchannel);
5. No support for echo cancellation and other processing (device-side audio output to headphones, external speakers cannot be used);

#### 2.18.3 Dependency on resources {#2183-依赖资源}

Two K230 devices are needed to connect the development board to the same LAN via a USB-to-eth port converter.

#### 2.18.4 Instructions for use {#2184-使用说明}

##### 2.18.4.1 Compilation {#21841-编译}

The release sdk package `README.md` The docker environment is a virtual machine that is built in the docker environment. `k230_sdk/src/common/cdk/user/out/little` Generate executable under rtsp_server, backchannel_client

##### 2.18.4.2 Description of the rtsp_server parameter {#21842-rtsp_server参数说明}

| Parameter Name | Description                  | Range of parameters              | Default value |
| ------ | --------------------- | --------------------- | ------ |
| h      | Print command line parameter information    | -                     | -      |
| v      | Create a video session | -                     | -      |
| t      | Code type              | h264、h265            | h265   |
| w      | Video encoding width          | `[640, 1920]`         | 1280   |
| h      | Video encoding height          | `[480, 1080]`         | 720    |
| b      | Video encoding rate          | -                     | 2000   |
| a      | Sound setting              | `[-12, 12]`           | 0      |
| s      | Sensor type            | View camera sensor documentation | 7      |

Sensor Type View `k230_docs/zh/01_software/board/mpp/K230_Camera_Sensor适配指南.md` Description of k_vicap_sensor_type in the documentation

##### 2.18.4.3 Implementation {#21843-执行}

For ease of description, the board running the server is named board A and the client is named board B:

1. First, board A runs rtsp_server, mic input, headphone output;
2. Then board B runs backchannel_client, mic input, headphone output;

Specific implementation steps on plate A:

1. After booting the development board, go to the little core /mnt directory:
2. Run on little core: `insmod k_ipcm.ko`
3. Run on big core: `cd /bin; ./sample_sys_init.elf`
4. Run on little core: `./rtsp_server`(Running rtsp_server will print the following: `rtsp://<server_ip>:8554/BackChannelTest` The URL of the page

Specific implementation steps on plate B:

1. After booting the development board, go to the little core /mnt directory:
2. Run on little core: `insmod k_ipcm.ko`
3. Run on big core: `cd /bin; ./sample_sys_init.elf`
4. Run on little core: `./backclient_test rtsp：<server_ip>：8554/BackChannelTest`）

Backclient_test execution command description: `./backclient_test <rtsp_url> <out_type>`, where rtsp_url is the rtsp address and out_type is the output type, see `k230_docs/zh/01_software/board/mpp/K230_视频输出_API参考.md` The k_connector_type description in k_connector_type, out_type defaults to 0

### 2.19 Depth Chart Display Demo {#219-深度图显示-demo}

#### 2.19.1 Demo Introduction {#2191-demo-简介}

This demo is used to display a depth chart of dpu processing on the screen.

#### 2.19.2 Feature description {#2192-feature说明}

1. bind vicap to dma, and dma to dpu;
2. Initiation of dpu, dma, vicap, vo;
3. isp sends the scatter map to dma, dma rotates 90 degrees and sends it to dpu, dpu performs depth processing;
4. (a) In-depth results in user-oriented manner;
5. Passes the depth map to vo for display.

#### 2.19.3 Dependency on resources {#2193-依赖资源}

Calibration files are required, including profile and reference chart files. Profile and reference chart files need to be matched with sensor. The paths to profile and reference chart files are in `k230_sdk/test_resource/dpu` Under the directory, the profile and reference diagram files correspond only to sensor1.

#### 2.19.4 Instructions for use {#2194-使用说明}

##### 2.19.4.1 Compilation {#21941-编译}

1. Place the profile and reference diagram files in `k230_sdk/src/big/rt-smart/userapps/root/bin/dpu`.
2. in `k230_sdk` Execute compilation commands under directories `make`
3. After the compilation is completed, `k230_sdk/src/big/mpp/userapps/sample/elf` There will be a demo corresponding to the directory. `sample_dpu_vo.elf` Documents. `k230_sdk/output/k230_evb_defconfig/images` The system image file will be in the directory `sysimage-sdcard.img`。

> For more detailed compilation procedures, refer to README.md in the release sdk package.

##### 2.19.4.2 Implementation {#21942-执行}

1. Mount nfs, and after the mount is successful, you can see it in the big little core. `/sharefs` Directory, demo to be compiled `sample_dpu_vo.elf` Copy to the nfs directory of the server, now in big core rtt `/sharefs` The corresponding elf file is also shown below.
2. Use of commands `./sample_dpu_vo.elf` Start the demo, which displays the depth map after dpu processing on the screen.
3. Press 'q' to exit the demo.

### 2.20 OTA Remote Upgrade Demo {#220-ota远程升级-demo}

#### 2.20.1 Demo Introduction {#2201-demo-简介}

OTA is an over the air technology (Over The Air), different from on-site update, which updates the device firmware via the network.

#### 2.20.2 Feature description {#2202-feature说明}

1. The flash mode and firmware updates are stored on a remote server, which makes it easy to modify.
2. Support for upgrade package validation encryption to ensure data integrity and security;
3. Disaster recovery options are not supported. Common OTA disaster recovery mechanisms includeA/BBackup programs, or recovery programs. The K230 application scenarios can use small capacity Norflash, or large capacity eMMC. Specific use cases can be developed based on this demo.

#### 2.20.3 Dependency on resources {#2203-依赖资源}

Build a http server, for example using a hfs network file server.

#### 2.20.4 Instructions for use {#2204-使用说明}

##### 2.20.4.1 Creating upgrade packages {#22041-制作升级包}

```
xxx@develop:~/k230/k230_sdk/tools/ota$ tree
.
├── ota_package
│   ├── rootfs
│   │   ├── etc
│   │   └── mnt
│   └── rtt_system.bin
├── ota_private.pem
├── ota_public.pem
├── ota_upgrade.sh
├── package_kpk.sh
└── README
```



1. Upgrade Pack Method: Enterk230_sdk/tools/otaContents, implementation./package_kpk.sh The ota_package generates the ota_package.kpk upgrade package. The ota_package directory is created by the system itself and contains the partition firmware to be upgraded (e.g., rtt_system.bin) and the files for the little core linux file system. Note that the upgrade mechanism is to download the upgrade package to memory and unzip it for flashing, subject to memory capacity limitations, and the partition file contained in the ota_package cannot be too large, no more than 20MB.
2. Partitioning firmware references for different mediak230_sdk/tools/gen_image_cfg/xxx.cfgFiles, even if some partitions are not visible on the little core Linux system, can be upgraded by writing off the entire disk space by offset address shift.
3. The ota_upgrade.sh is the device-side upgrade script, and if the partition is modified, the script needs to be modified accordingly.
4. ota_private.pem upgrades the private key of the package signature, which needs to be compiled or copied to the device/etc/ directory. Reference README

##### 2.20.4.2 Compiling device-side programs {#22042-编译设备端程序}

1. The device is not connected to the network.buildroot-ext/package/ota, compile the buildroot and install the eta program into the file system/usr/binThe OTA.cfg file is installed in the /etc/directory. OTA.cfg configures the download link for the server-side upgrade package and the path to the public key.

##### 2.20.4.3 Implementation {#22043-执行}

1. Open hfs.exe, Add folder from disk add a directory, copy the upgrade package to this directory.
2. Make sure that the board network and server can communicate properly. Run ota on the board to complete the download of the upgrade package and upgrade operations.

### 2.21 FFT Demo

#### 2.21.1 Demo Introduction {#2211-demo-简介}

This demo is for verifying the fft api use, test fft functions, code seesrc/big/mpp/userapps/sample/sample_fft/

#### 2.21.2 Feature description {#2212-feature说明}

First fft calculation, then ifft calculation

#### 2.21.3 Dependency on resources {#2213-依赖资源}

No

#### 2.21.4 Instructions for use {#2214-使用说明}

##### 2.21.4.1 Compilation {#22141-编译}

> Please refer to README.md in the release sdk package.

##### 2.21.4.2 Implementation {#22142-执行}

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