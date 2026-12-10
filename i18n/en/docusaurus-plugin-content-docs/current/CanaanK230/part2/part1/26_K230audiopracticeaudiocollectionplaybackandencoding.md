---
sidebar_position: 26
---

# Capture, play, encode, and decode audio

## 1. Overview {#1-概述}

This article describes how to use audio demo on big core rt-smart or little core linux to achieve audio capture, playback, encoding, decoding and other functions.

## 2. Environmental preparedness {#2-环境准备}

### 2.1 Hardware environment {#21-硬件环境}

- K230-UNSIP-LP3-EVB-V1.0/K230-UNSIP-LP3-EVB-V1.1

- Ubuntu PC 20.04

- Typec USB cable &#42;2.
  - One connected toUART0/3UART0 is the little core, and UART3 is the big core.
  - One link to DC:5V interface for power supply.

- USB TypeC switches to Ethernet, connecting to USB0.

- One net line

- SD card (if booting with SD card or software needs to access SD card)

- Audio subboard (required when using external audio circuit), as shown in the following figure, pay attention to the installation location and jumper cap connection. When using the pdm audio transmission interface and external i2s audio transmission interface, audio subboard is required; only when using the built-in i2s audio transmission interface, audio subboard is not required.

  ![image-20230703161821233](../../../../../../../docs/CanaanK230/part2/part1/${images}/audio-board.png)

### 2.2 Compiler procedure {#22-编译程序}

#### 2.2.1 Compilation method {#221-编译方法}

in `k230_sdk` Implementation under directory `make rt-smart` In `k230_sdk/src/big/mpp/userapps/sample/elf` Generated under directory `sample_audio.elf` The sound is a big core rt-smart audio demo.
in `k230_sdk` Implementation under directory `make cdk-user` In `k230_sdk/src/common/cdk/user/out/little/` Generated under directory `sample_audio` The linux kernel is a core of Linux.
By default, sample_audio.elf is in /sharefs on big core rt-smart systems, and sample_audio demo is in /mnt on little core audio systems.

#### 2.2.2 Code location {#222-代码位置}

Source Code Directory:
Big Core Audio Demo Source Code Location: `k230_sdk/src/big/mpp/userapps/sample/sample_audio`
little core audio demo source location: `k230_sdk/src/common/cdk/user/mapi/sample/sample_audio`

## 3. Big Core Audio. {#3-大核音频实战}

Big core demo file is sample_audio.elf, supports audio capture (ai), audio playback (ao), audio encoding (aenc), audio decoding (adec) and other functions.

### 3.1 Parameter description {#31-参数说明}

| Parameter Name | Description | Default value |
|:--|:--|:--|
| help | Print command line parameter information | - |
| samplerate | Set audio sampling rate, effective value `[8000,12000,16000,24000,32000,44100,48000,96000,192000]` | 44100 |
| enablecodec | i2s uses internal (1) or external (0) links, valid values: 0, 1 | 0 |
| bitwidth | Sampling accuracy, effective values: 16, 24, 32 | 16 |
| channels | Number of sound channels, effective value: 1, 2 | 2 |
| filename | File name of the input or output | - |
| type | Functional type, effective value: &#91;0,12&#93;, specific values refer to table below | 0 |

| type value | Description                                                     |
| :----- | :----------------------------------------------------------- |
| 0      | i2s Audio Capture Features                                             |
| 1      | pdm audio capture function                                              |
| 2      | i2s audio playback function                                              |
| 3      | ai-&#62;ao loop function: implemented using the api interface. ai is the i2s interface, ao is the i2s interface.   |
| 4      | ai-&#62;ao loop function: implemented using module binding (ai binding ao). ai is i2s interface, ao is i2s interface. |
| 5      | ai-&#62;ao loop function: implemented using the api interface. ai is the PDM interface, ao is the i2s interface.   |
| 6      | ai-&#62;ao loop function: implemented using module binding (ai binding ao). ai is the PDM interface, ao is the i2s interface. |
| 7      | Audio encoding function: ai-&#62;aenc, using module binding (ai binding aenc) implemented, ai for i2s interface, aenc for g711a encoding format. |
| 8      | Audio decoding function: adec-&#62;ao, using module binding (adec binding ao) implemented, ao for i2s interface, adec for g711a decoding format. |
| 9      | Audio encoding function: ai-&#62;aenc, using api interface, ai for i2s interface, aenc for g711a encoding format. |
| 10     | Audio decoding function: adec-&#62;ao, using API interface, ao for i2s interface, adec for g711a decoding format. |
| 12     | ai-&#62;aenc, adec-&#62;ao loop function: implemented using module binding (ai binds aenc, adec binds ao). ai is i2s interface, ao is i2s interface. |

### 3.2 Audio capture {#32-音频采集}

Audio capture supports both i2s and pdm audio transmission interfaces. i2s audio capture supports two groups, which can work simultaneously; pdm audio capture supports four groups, which can work simultaneously.

i2s Audio Capture: Supports two groups, the first group can be selected as built-in or external channel, and the second group is fixed as external channel. When the first group is used as built-in channel, the left channel sound is headphone linear analog input, the right channel sound is board-mounted analog input, and when set to mono channel working mode, the sound is fixed as board-mounted analog input. When used as external channel, the left and right channel sound are both digital input on subboard.

![image-20230704100947965](../../../../../../../docs/CanaanK230/part2/part1/${images}/audio-capture-i2s.png)

pdm audio capture: four groups can be used simultaneously, with external subboards connected. Each group supports single/dual channel capture, and each channel sound is digitally input on the subboard.

![image-20230704101309168](../../../../../../../docs/CanaanK230/part2/part1/${images}/audio-capture-pdm.png)

### 3.2.1 i2s audio capture {#321-i2s音频采集}

After the development board is booted, run the following test program on the big core: `/sharefs/sample_audio.elf -type 0 -enablecodec 1 -samplerate 48000 -bitwidth 24 -channels 2 -filename /sharefs/test.wav`
Demo uses sample rate 48000, using built-in codec circuit, sampling accuracy 24bit, two audio channels, capture data in wav format saved to /sharefs/test.wavIn the document, 15s data collection is followed by exit.

``` shell
/sharefs/sample_audio.elf -type 0 -enablecodec 1 -samplerate 48000 -bitwidth 24 -channels 2 -filename /sharefs/test.wav
audio type:0,sample rate:48000,bit width:24,channels:2,enablecodec:1
mmz blk total size:8.12 MB
vb_set_config ok
sample ai i2s module
audio i2s set clk freq is 3072000(3072000),ret:1
audio codec adc clk freq is 12288000(12288000)
audio_save_init get vb block size:4320044
======kd_mpi_sys_mmap total size:4320044
[0s] timestamp 0 us,curpts:3232823
[1s] timestamp 1000000 us,curpts:4232823
[2s] timestamp 2000000 us,curpts:5232823
[3s] timestamp 3000000 us,curpts:6232823
[4s] timestamp 4000000 us,curpts:7232823
[5s] timestamp 5000000 us,curpts:8232823
[6s] timestamp 6000000 us,curpts:9232823
[7s] timestamp 7000000 us,curpts:10232823
[8s] timestamp 8000000 us,curpts:11232823
[9s] timestamp 9000000 us,curpts:12232823
[10s] timestamp 10000000 us,curpts:13232823
[11s] timestamp 11000000 us,curpts:14232823
[12s] timestamp 12000000 us,curpts:15232823
[13s] timestamp 13000000 us,curpts:16232823
dump binary memory test1.wav 0x18242000 0x18660b2c
[14s] timestamp 14000000 us,curpts:17232823
destroy vb block
sample done
```

### 3.2.2 pdm audio capture {#322-pdm音频采集}

After the development board is booted, run the following test program on the big core: `/sharefs/sample_audio.elf -type 1 -samplerate 16000 -bitwidth 16 -channels 2 -filename /sharefs/test.wav`
demo sample rate 16000, external audio circuit (requires audio subboard), sampling accuracy 16bit, two audio channels, data captured in wav format saved to/sharefs/test.wavIn the document, 15s data collection is followed by exit.

``` shell
/sharefs/sample_audio.elf -type 1 -samplerate 16000 -bitwidth 16 -channels 2 -filename /sharefs/test.wav
audio type:1,sample rate:16000,bit width:16,channels:2,enablecodec:0
mmz blk total size:2.71 MB
vb_set_config ok
sample ai pdm module
audio_sample_get_ai_pdm_data channel_total:1,rec_channel:0,oversample:0
pdm in init clk freq is 1536000
pdm in set clk freq is 512000(512000)
audio_save_init get vb block size:960044
======kd_mpi_sys_mmap total size:960044
[0s] timestamp 0 us,curpts:1006669
[1s] timestamp 1000000 us,curpts:2006669
[2s] timestamp 2000000 us,curpts:3006669
[3s] timestamp 3000000 us,curpts:4006669
[4s] timestamp 4000000 us,curpts:5006669
[5s] timestamp 5000000 us,curpts:6006669
[6s] timestamp 6000000 us,curpts:7006669
[7s] timestamp 7000000 us,curpts:8006669
[8s] timestamp 8000000 us,curpts:9006669
[9s] timestamp 9000000 us,curpts:10006669
[10s] timestamp 10000000 us,curpts:11006669
[11s] timestamp 11000000 us,curpts:12006669
[12s] timestamp 12000000 us,curpts:13006669
[13s] timestamp 13000000 us,curpts:14006669
dump binary memory test1.wav 0x180c1000 0x181ab62c
[14s] timestamp 14000000 us,curpts:15006669
destroy vb block
sample done
```

### 3.3 Audio playback {#33-音频播放}

Audio playback supports i2s audio transmission interface. i2s audio capture supports two groups, which can work simultaneously. The first group can be selected as a built-in or external channel, and the second group is fixed as an external channel. When the first group is used as a built-in channel, the audio output is the onboard headset output; when an external channel is used, the audio output is the subboard headset output.

![image-20230704104012443](../../../../../../../docs/CanaanK230/part2/part1/${images}/audio-play-i2s.png)

#### 3.3.1 i2s audio playback {#331-i2s音频播放}

After the development board is booted, run the following test program on the big core: `./sample_audio.elf -type 2 -filename test.wav -enablecodec 1`
Demo automatically sets audio attributes according to the wav file format, loops wav files, uses headphones to plug into the board headset jack, and can hear sound. Exit demo by pressing any key.

``` shell
./sample_audio.elf -type 2 -filename test.wav -enablecodec 1
audio type:2,sample rate:44100,bit width:16,channels:2,enablecodec:1
mmz blk total size:7.46 MB
vb_set_config ok
enter any key to exit
sample ao i2s module
========read_wav_header:headerlen:44,channel:2,samplerate:16000,bitpersample:16
open file:test.wav ok,file size:960044,data size:960000,wav header size:44
=======_get_audio_frame virt_addr:0x10010e000
audio i2s set clk freq is 1024000(1024000),ret:1
audio init codec dac clk freq is 11289600
audio set codec dac clk freq is 4096000(4096000)
read file again
q
diable ao audio
destroy vb block
sample done
```

### 3.4 Audio codecs {#34-音频编解码}

Built-ing711a/uThe codec module, if required to support other codec formats, can be implemented by registering an external codec. All codec modules use CPU software codecs and only support 16bit sampling accuracy.

The audio encoding storage process is as follows, with data flowing ai-&#62;aenc.

![image-20230704105447088](../../../../../../../docs/CanaanK230/part2/part1/${images}/audio-capture-i2s-encode.png)

The audio decoding playback process is as follows, the data flow is adec-&#62;ao.

![image-20230704105603766](../../../../../../../docs/CanaanK230/part2/part1/${images}/audio--i2s-decode-play.png)

#### 3.4.1 Audio encoding {#341-音频编码}

After the development board is booted, run the following test program on the big core: `./sample_audio.elf -type 7 -filename /sharefs/test.g711a -channels 2 -samplerate 8000 -bitwidth 16 -enablecodec 1`
The data captured by the ai (dual channel, sample rate 8000, built-in codec link, sampling accuracy 16) is encoded into a file in g711a format and exited by any key.

``` shell
./sample_audio.elf -type 7 -filename /sharefs/test.g711a -channels 2 -samplerate 8000 -bitwidth 16 -enablecodec 1
audio type:7,sample rate:8000,bit width:16,channels:1,enablecodec:1
mmz blk total size:1.35 MB
vb_set_config ok
enter any key to exit
sample aenc module (sysbind)
audio i2s set clk freq is 512000(512000),ret:1
audio codec adc clk freq is 2048000(2048000)
q
destroy vb block
sample done
```

#### 3.4.2 Audio decoding {#342-音频解码}

After the development board is booted, run the following test program on the big core: `./sample_audio.elf -type 8 -filename /sharefs/test.g711a -channels 2 -samplerate 8000 -bitwidth 16 -enablecodec 1`
After decoding the g711a format (sample rate 8000, audio channel number 2, sampling precision 16) file, play the output through ao (built-in codec circuit), exit the demo by pressing any key.

``` shell
./sample_audio.elf -type 8 -filename /sharefs/test.g711a -channels 2 -samplerate 8000 -bitwidth 16 -enablecodec 1
audio type:8,sample rate:8000,bit width:16,channels:2,enablecodec:1
mmz blk total size:1.35 MB
vb_set_config ok
enter any key to exit
sample adec module (sysbind)
audio i2s set clk freq is 512000(512000),ret:1
audio init codec dac clk freq is 4096000
audio set codec dac clk freq is 2048000(2048000)
adec_bind_call_back dev_id:0 chn_id:0
read file again
q
adec_bind_call_back dev_id:0 chn_id:0
destroy vb block
sample done
```

### 3.5 Regression testing {#35-回环测试}

### 3.5.1 i2s capture playback loop {#351-i2s采集播放回环}

After the development board is booted, run the following test program on the big core: `./sample_audio.elf -type 4 -enablecodec 1 -bitwidth 16 -samplerate 48000 -channels 2`
Running the ai and ao modules at the same time, the sound data captured by ai (sample accuracy 16, sample rate 48000, dual channel) is outputted to ao (sample accuracy 16, sample rate 48000, dual channel) in real time, using the built-in codec circuit, exit demo by any key. The specific flowchart is as follows.

![image-20230704111434384](../../../../../../../docs/CanaanK230/part2/part1/${images}/audio-i2s-ai-ao-loopback.png)

``` shell
./sample_audio.elf -type 4 -enablecodec 1 -bitwidth 16 -samplerate 48000 -channels 2
audio type:4,sample rate:48000,bit width:16,channels:2,enablecodec:1
mmz blk total size:8.12 MB
vb_set_config ok
enter any key to exit
sample ai(i2s) bind ao module
audio i2s set clk freq is 3072000(3072000),ret:1
audio codec adc clk freq is 12288000(12288000)
audio i2s set clk freq is 3072000(3072000),ret:1
audio init codec dac clk freq is 2048000
audio set codec dac clk freq is 12288000(12288000)
q
diable ao module
diable ai module
release vb block
destroy vb block
sample done
```

### 3.5.2 pdm capture playback loop {#352-pdm采集播放回环}

After the development board is booted, run the following test program on the big core: `./sample_audio.elf -type 6 -bitwidth 32 -samplerate 48000 -channels 2 -enablecodec 0`
Running simultaneously ai and ao module, the sound data captured by ai (sample accuracy 32, sample rate 48000, two channels) real-time output to ao (sample accuracy 32, sample rate 48000, two channels) playback, using external subboard circuit, exit demo by any key. The specific flowchart is as follows.

![image-20230704111057270](../../../../../../../docs/CanaanK230/part2/part1/${images}/audio-pdm-ai-ao-loopback.png)

``` shell
./sample_audio.elf -type 6 -bitwidth 32 -samplerate 48000 -channels 2 -enablecodec 0
audio type:6,sample rate:48000,bit width:32,channels:2,enablecodec:0
mmz blk total size:8.12 MB
vb_set_config ok
enter any key to exit
sample ai(pdm) bind ao module
pdm in init clk freq is 3072000
pdm in set clk freq is 3072000(3072000)
audio i2s set clk freq is 3072000(3072000),ret:1
q
diable ao module
diable ai module
release vb block
destroy vb block
sample done
```

### 3.5.3 Codec loops {#353-编解码回环}

After the development board is booted, run the following test program on the big core: `./sample_audio.elf -type 12 -samplerate 44100`
The AI, ADEC, AENC, AO modules are running at the same time, and AI binds to AENC, ADEC binds to AEO, and data obtained from AENC is sent to ADEC, thus achieving looping effect. The audio sampling accuracy is fixed at 16bit, and the built-in codec circuit is fixed, and the demo is exited by any key. The data flow is as shown in the following diagram:

![image-20230704105940599](../../../../../../../docs/CanaanK230/part2/part1/${images}/audio-ai-aenc-adec-ao-loopback.png)

``` shell
./sample_audio.elf -type 12 -samplerate 44100
audio type:12,sample rate:44100,bit width:16,channels:2,enablecodec:0
mmz blk total size:7.46 MB
vb_set_config ok
enter any key to exit
sample ai->aenc  adec->ao module (loopback)
Force the sampling accuracy to be set to 16,use inner cocdec
audio i2s set clk freq is 2822400(2822400),ret:1
audio codec adc clk freq is 11289600(11289600)
audio i2s set clk freq is 2822400(2822400),ret:1
audio init codec dac clk freq is 12288000
audio set codec dac clk freq is 11289600(11289600)
adec_bind_call_back dev_id:0 chn_id:0
[0s] g711 stream timestamp 0 us,curpts:1059296
[1s] g711 stream timestamp 1000000 us,curpts:2059296
[2s] g711 stream timestamp 2000000 us,curpts:3059296
[3s] g711 stream timestamp 3000000 us,curpts:4059296
[4s] g711 stream timestamp 4000000 us,curpts:5059296
[5s] g711 stream timestamp 5000000 us,curpts:6059296
[6s] g711 stream timestamp 6000000 us,curpts:7059296
[7s] g711 stream timestamp 7000000 us,curpts:8059296
[8s] g711 stream timestamp 8000000 us,curpts:9059296
q
adec_bind_call_back dev_id:0 chn_id:0
destroy vb block
sample done
```

## 4. Little Core Audio {#4-小核音频实战}

The little core demo file is sample_audio, supporting audio capture (ai), audio playback (ao), audio encoding (aenc), audio decoding (adec) and other functions.

### 4.1 Parameter description {#41-参数说明}

| Parameter Name | Description | Default value |
|:--|:--|:--|
| help | Print command line parameter information | - |
| samplerate | Set audio sampling rate, effective value `[8000,12000,16000,24000,32000,44100,48000,96000,192000]` | 44100 |
| enablecodec | i2s uses internal (1) or external (0) links, valid values: 0, 1 | 0 |
| channels | Number of sound channels, effective value: 1, 2 | 2 |
| filename | File name of the input or output | - |
| type | Function type, effective value: &#91;0,2&#93;, specific values refer to table below | 0 |

| type value | Description                                                     |
| :----- | :----------------------------------------------------------- |
| 0      | Audio capture encoding function: ai-&#62;aenc, using module binding (ai binding aenc) implemented, ai for i2s interface, aenc for g711a encoding format, sample accuracy fixed 16bit. |
| 1      | Audio decoding playback function: adec-&#62;ao, using module binding (adec binding ao) implemented, ao for i2s interface, adec for g711a decoding format, sample accuracy fixed 16bit. |
| 2      | ai-&#62;aenc, adec-&#62;ao loop function: using module binding (ai bind aenc, adec bind ao) realized. ai for i2s interface, aenc for g711a format, adec for g711a format, ao for i2s interface, sampling accuracy fixed 16bit. |

### 4.2 Audio capture encoding {#42-音频采集编码}

After the development board starts, run the program on the big core: /sharefs/sample_sys_init.elf &
Run the following command on the little core: `./sample_audio -type 0 -samplerate 8000 -enablecodec 1 -channels 1 -filename test.g711a`
Encode the data captured by ai (mono channel, sample rate 8000, built-in codec link, sampling accuracy 16) into g711a format and save it to a file, then press q to exit demo. Data flow diagram is as follows:

![image-20230704115247002](../../../../../../../docs/CanaanK230/part2/part1/${images}/audio-capture-i2s-encode-mapi.png)

``` shell
./sample_audio -type 0 -samplerate 8000 -enablecodec 1 -channels 1 -filename test.g711a
audio type:0,sample rate:8000,channels:1,enablecodec:1,filename:test.g711a
mmz blk total size:0.38 MB
[AENC_S] [Func]:_init_datafifo [Line]:174 [Info]:_aenc_datafifo_init_slave ok,datafifo_phyaddr:0x18061000,data_hdl:0x18061000
enter 'q' key to exit
_aenc_dataproc chn_num:0,stream data:0x18003c00,data len:320,seq:0,timestamp:99306
_aenc_dataproc chn_num:0,stream data:0x18005a00,data len:320,seq:1,timestamp:139306
_aenc_dataproc chn_num:0,stream data:0x18007800,data len:320,seq:2,timestamp:179306
_aenc_dataproc chn_num:0,stream data:0x18009600,data len:320,seq:3,timestamp:219306
_aenc_dataproc chn_num:0,stream data:0x1800b400,data len:320,seq:4,timestamp:259306
_aenc_dataproc chn_num:0,stream data:0x1800d200,data len:320,seq:5,timestamp:299306
_aenc_dataproc chn_num:0,stream data:0x1800f000,data len:320,seq:6,timestamp:339306
_aenc_dataproc chn_num:0,stream data:0x18010e00,data len:320,seq:7,timestamp:379306
_aenc_dataproc chn_num:0,stream data:0x18012c00,data len:320,seq:8,timestamp:419306
_aenc_dataproc chn_num:0,stream data:0x18014a00,data len:320,seq:9,timestamp:459306
_aenc_dataproc chn_num:0,stream data:0x18016800,data len:320,seq:10,timestamp:499306
_aenc_dataproc chn_num:0,stream data:0x18018600,data len:320,seq:11,timestamp:539306
_aenc_dataproc chn_num:0,stream data:0x1801a400,data len:320,seq:12,timestamp:579306
_aenc_dataproc chn_num:0,stream data:0x1801c200,data len:320,seq:13,timestamp:619306
_aenc_dataproc chn_num:0,stream data:0x1801e000,data len:320,seq:14,timestamp:659306
_aenc_dataproc chn_num:0,stream data:0x1801fe00,data len:320,seq:15,timestamp:699306
_aenc_dataproc chn_num:0,stream data:0x18021c00,data len:320,seq:16,timestamp:739306
_aenc_dataproc chn_num:0,stream data:0x18023a00,data len:320,seq:17,timestamp:779306
_aenc_dataproc chn_num:0,stream data:0x18025800,data len:320,seq:18,timestamp:819306
_aenc_dataproc chn_num:0,stream data:0x18027600,data len:320,seq:19,timestamp:859306
_aenc_dataproc chn_num:0,stream data:0x18029400,data len:320,seq:20,timestamp:899306
_aenc_dataproc chn_num:0,stream data:0x1802b200,data len:320,seq:21,timestamp:939306
_aenc_dataproc chn_num:0,stream data:0x1802d000,data len:320,seq:22,timestamp:979306
_aenc_dataproc chn_num:0,stream data:0x1802ee00,data len:320,seq:23,timestamp:1019306
_aenc_dataproc chn_num:0,stream data:0x18030c00,data len:320,seq:24,timestamp:1059306
_aenc_dataproc chn_num:0,stream data:0x18032000,data len:320,seq:25,timestamp:1099306
_aenc_dataproc chn_num:0,stream data:0x18033400,data len:320,seq:26,timestamp:1139306
_aenc_dataproc chn_num:0,stream data:0x18034800,data len:320,seq:27,timestamp:1179306
_aenc_dataproc chn_num:0,stream data:0x18035c00,data len:320,seq:28,timestamp:1219306
_aenc_dataproc chn_num:0,stream data:0x18037000,data len:320,seq:29,timestamp:1259306
q
sample done
```

### 4.3 Audio decoding playback {#43-音频解码播放}

After the development board starts, run the program on the big core: /sharefs/sample_sys_init.elf &
Run the following test on the little core: `./sample_audio -type 1 -samplerate 8000 -enablecodec 1 -channels 1 -filename test.g711a`
Decode the g711a format (sample rate 8000, audio channel number 1, sampling accuracy 16) file through ao (built-in codec circuit) output, press q to exit demo.

![image-20230704115817994](../../../../../../../docs/CanaanK230/part2/part1/${images}/audio-decode-i2s-play-mapi.png)

``` shell
./sample_audio -type 1 -samplerate 8000 -enablecodec 1 -channels 1 -filename test.g711a
audio type:1,sample rate:8000,channels:1,enablecodec:1,filename:test.g711a
mmz blk total size:0.38 MB
[ADEC_S] [Func]:_init_datafifo [Line]:189 [Info]:_adec_datafifo_init_slave ok,datafifo_phyaddr:0x18061000,data_hdl:0x18061000
enter 'q' key to exit
[ADEC_S] [Func]:_datafifo_release_func [Line]:157 [Info]:_datafifo_release_func,adec_hdl:0
read file again
read file again
read file again
q
sample done
```

### 4.4 Codec loops {#44-编解码回环}

After the board is booted, run the following program on the big core: `/sharefs/sample_sys_init.elf &`
Run the following test on the little core: `./sample_audio -type 2 -samplerate 48000 -enablecodec 1 -channels 2`
Simultaneously running ai, adec, aenc, ao modules, ai (sample rate 48000, number of sound channels 2, sampling accuracy 16) binds aenc (g711a), adec (g711a) binds ao (sample rate 48000, number of sound channels 2, sampling accuracy 16), data obtained from aenc sent to adec, thereby realizing loop effect.

![image-20230704151614911](../../../../../../../docs/CanaanK230/part2/part1/${images}/audio-loopback-mapi.png)

``` shell
./sample_audio -type 2 -samplerate 48000 -enablecodec 1 -channels 2
audio type:2,sample rate:48000,channels:2,enablecodec:1,filename:
mmz blk total size:2.26 MB
[AENC_S] [Func]:_init_datafifo [Line]:174 [Info]:_aenc_datafifo_init_slave ok,datafifo_phyaddr:0x18242000,data_hdl:0x18242000
[ADEC_S] [Func]:_init_datafifo [Line]:189 [Info]:_adec_datafifo_init_slave ok,datafifo_phyaddr:0x18243000,data_hdl:0x18243000
enter 'q' key to exit
[ADEC_S] [Func]:_datafifo_release_func [Line]:157 [Info]:_datafifo_release_func,adec_hdl:0
q
sample done
```
