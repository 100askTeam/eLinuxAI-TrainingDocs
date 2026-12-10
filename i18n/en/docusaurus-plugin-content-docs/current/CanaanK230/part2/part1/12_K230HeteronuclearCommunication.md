---
sidebar_position: 12
---
# K230 heterogeneous inter-core communication demo

Demo mainly implements K230 isomorphic inter-core communication, including IPCMSG and DataFIFO, where IPCMSG is primarily used for sending control-type messages; DataFIFO is primarily used for large data interaction (such as encoding data) communication.

## 1. IPCMSG Demo

IPCMSG is a K230 little core component for communication in user mode, primarily used to send control-type messages. The module includes functions such as service addition and deletion, message creation and deletion, connection disconnection and message sending. Support for three types of message delivery: asynchronous, synchronous and non-response. Synchronized messages support timeout mechanisms, which allow users to customise timeouts when calling the API. If a message that requires a response is not received after 60 seconds of sending, the response message is discarded. The demo shows how little core sends three types of messages to big core, and big core receives the message, processes it according to the message type and returns the result.

1. The little core establishes communication , i.e. establishes two IPCMSG communication services Test1 and Test2 (corresponding to ids 3 and 4 in the log), each IPCMSG service corresponding to one receiving thread
2. little core creates 2 threads using different communication services to send synchronous/asynchronous messages, where the asynchronous message is either Send Message Only without Callback or Send Message with Callback
3. Big core After receiving information, processes responses according to message type
4. The little core receives a response message, and wakes the thread to print the response message.

The operational steps are as follows:

1, big core implementation: `/sharefs/app/sample_receiver.elf`



2. little core enter /mnt, and then execute: `./sample_sender`



3, can press "q" key, return key to exit Demo

- little core log:

  ```shell
  [root@canaan /mnt ]#./sample_sender
  -----Connect: 1
  -----Connect: 0
  Run...
  id:3 send sync: module:1 cmd:03000001 time use:10.895ms
  receive sync resp: modle:1, cmd:03000001, have done., return:0
  sendasync modle:2 cmd:03000001
  receive async resp: modle:2, cmd:03000001, have done., return:0
  sendonly modle:2 cmd:03000001
  Run...
  id:3 send sync: module:1 cmd:03000002 time use:4.120ms
  receive sync resp: modle:1, cmd:03000002, have done., return:0
  sendasync modle:2 cmd:03000002
  id:4 send sync: module:1 cmd:04000003 time use:0.301ms
  ```

- big core log:

  ```shell
  receive sync resp: modle:1, cmd:04000003, done., return:0
  receive async resp: modle:2, cmd:03000002, have done., return:0
  sendonly modle:2 cmd:03000002
  sendasync modle:2 cmd:04000003
  receive async resp: modle:2, cmd:04000003, done., return:0
  sendonly modle:2 cmd:04000003
  id:3 send sync: module:1 cmd:03000004 time use:3.857ms
  receive sync resp: modle:1, cmd:03000004, have done., return:0
  sendasync modle:2 cmd:03000004
  receive async resp: modle:2, cmd:03000004, have done., return:0
  id:4 send sync: module:1 cmd:04000005 time use:1.111ms
  receive sync resp: modle:1, cmd:04000005, done., return:0
  ```

- Corresponding big core log:

  ```shell
  msh /sharefs/app>sample_receiver.elf
  msh /sharefs/app>
  Press q to quit
  start receive msg from 3
  start receive msg from 4
  receive msg from 3: sync 0, len: 16
  receive msg from 3: async 0, len: 16
  receive msg from 3: only 0, len: 16
  receive msg from 3: sync 1, len: 16
  receive msg from 4: sync 2, len: 16
  receive msg from 3: async 1, len: 16
  receive msg from 4: async 2, len: 16
  receive msg from 3: only 1, len: 16
  receive msg from 3: sync 3, len: 16
  receive msg from 4: only 2, len: 16
  receive msg from 3: async 3, len: 16
  receive msg from 4: sync 4, len: 16
  ```

## 2.DataFIFO Demo

DataFIFO is a K230 little core inter-kernel communication component used when large amounts of data interaction (such as encoding data) are performed in the user state. Internally, the data interaction is done mainly using shared memory, data is passed by pointers, and the content of the data is not copied.

1. The little core creates 2 DataFIFOs, 1 read channel and 1 write channel, and establishes connections
2. Big core writes data to DataFIFO buf according to the following code rule, where g_s32Index reads snprintf(buf, BLOCK_LEN, "%d", g_s32Index) with +1 each loop.
3. The little core sends DataFIFO to buf and writes data according to the following code rule, where g_s32Index is +1 with each loop, and big core reads snprintf(buf, BLOCK_LEN, "%d", g_s32Index)



The operational steps are as follows:

1, big core implementation: `/sharefs/app/sample_writer.elf` The log will print two physical addresses.

```shell
msh />/sharefs/app/sample_writer.elf
PhyAddr: 10000000
PhyAddr: 10003000
datafifo_init finish
press any key to start. 
```



2. little core enter /mnt, then execute: `./sample_reader 0x10000000 0x10003000` The address corresponds to the physical address of the big core log.

```shell
[root@canaan /mnt ]#./sample_reader 0x10000000 0x10003000
datafifo_init finish
press any key to start. 
```



3, at this time big core and little core serial port interrupted prompt input any key, start DataFIFO data transfer

- little core log:

  ```shell
  receive:********0********
  receive:********1********
  receive:********2********
  Input q to exit:
  send: ========0========
  send: ========1========
  receive:********3********
  release 0x3fcf7070e0
  release 0x3fcf7074e0
  send: ========2========
  receive:********4********
  receive:********5********
  ```



- big core log:

  ```shell
  send: ********0********
  Input q to exit:
  send: ********1********
  send: ********2********
  release 0x1000000e0
  release 0x1000004e0
  release 0x1000008e0
  send: ********3********
  receive:========0========
  receive:========1========
  release 0x100000ce0
  send: ********4********
  send: ********5********
  receive:========2========
  ```



3, can press the "q" key to return, then press any key to release resources, and exit Demo execution.



## 3.MAPI Demo

MAPI (Media Application Programming Interface) is a refined and abstracted version of MPI (Media Process Platform Programming Interface) interface and function module, simplifying the tedious multimedia processing platform library call process, supporting fast application development input audio video capture,H264/H265/JPEG/ audio encoding, audio video decoding output, multimedia functions, etc. MAPI also supports cross OS calls, i.e. the same API can be called on the K230's big little core to implement the required application scenario (MAPI implementation functions can be seen in the GitHub interface documentation: [K230 SDK_Docs_MAPI](https://github.com/kendryte/k230_docs/blob/main/zh/01_software/board/cdk/K230_系统控制_MAPI参考.md) The following demo shows how MAPI is used, where the big core as the service side operates hardware devices through MPP, and the little core as the device side sends operation requests to the big core.



### 3.1 MAPI video encoding {#31-mapi-视频编码}

sample_venc Demo  little core Encodes images captured by big core Camera and saves them as a file by calling the MAPI encoding interface. Demo supports up to 3 channel output, supports H264, H265, JPGE encoding, but does not support simultaneous 3 channel encoding of different formats.

| **Parameters** | **Optional parameter values** | **Parameters**                                                 |
| ------------ | -------------- | ------------------------------------------------------------ |
| -s           | 3              | sensor model, default use 3                                      |
| -n           | 1，2，3        | Number of output channels, e.g. set to 3, then 3 channels encode output simultaneously            |
| -t           | 0，1，2        | 0：h264 type，1：h265 type，2：jpeg type                     |
| -o           | NA             | Specify the directory of files generated by the encoding, and then generate different stream files under the output directory specified by little core according to the different encoding types. For the h264 type, a file like stream_chn0.264 is generated, where 0 represents 0 channels; For h265 type, a file like stream_chn0.265 is generated, again 0 represents 0 channels; For jpeg type, jpg image will be generated as chn0_0.jpg, representing the 0th image in channel 0, by default 10 jpg images will be generated |



The operational steps are as follows:

1. Start the inter-core communication process on the big core side, and enter /sharefs/app, implementing `./sample_sys_init.elf`



2. In the little core side /mnt directory, execute `./sample_venc -s 3 -n 3 -t 0 -o /sharefs`,3 channels simultaneously encoded H264 and generated encoding files with different resolutions under /sharefs:

- One-way: resolution 1280&#42;720, generated file:/sharefs/stream_chn0.264
- Second: resolution 960&#42;640, generated file:/sharefs/stream_chn1.264
- Three-way: resolution 640&#42;480, document generation:/sharefs/stream_chn2.264



3. After a while, press Ctrl+C to exit the demo.



4. The generated encoding file is passed `scp` Copy the command to the host and download it to a local PC for playback, e.g. using ffplay



### 3.2 MAPI video decoding {#32-mapi-视频解码}

MAPI video decoding

The demo shows the decoding of little core encoding files to big core via MAPI interface and displayed on LCD screen.

1. Start the inter-core communication process on the big core side, enter /sharefs/app, implementing `./sample_sys_init.elf`
2. Run under the /mnt directory on the little core side `./sample_vdec -i /sharefs/test_resource/canaan.264` And then the encoded file is passed through MAPI to the big core decoder and played.



MAPI Audio Encoding

The demo mainly shows how little core captures audio data from big core by calling MAPI interface, encoding it and saving it as a file. The operational steps are as follows:

1. The host performs the audio playback operation, the default audio file is /home/user/hellocannan.wavYou can also manually upload audio files using the &#91;File Upload&#93; button and execute the audio play command: `audio_aplay /home/user/hellocannan.wav`
2. Start the inter-core communication process on the big core side, enter /sharefs/app, implementing `./sample_sys_init.elf`
3. Run under the /mnt directory on the little core side `./sample_audio -type 0 -filename /sharefs/test.g711a`(sample rate 44100, 16bit) for capture encoding
4. Press the keyboard "q" to exit Demo
5. Pass the code generated by test.g711a `scp` Copy command to host and download to local PC for playback
6. The local PC analyzes using audio-video software with the following parameters and then plays the audio of the recording:
   - &#91;Code&#93;: A-Law
   - Byte Order:
   - &#91;Vocal channel&#93;: 2 voice channels (stereo)
   - &#91;Sampling rate&#93;: 44100