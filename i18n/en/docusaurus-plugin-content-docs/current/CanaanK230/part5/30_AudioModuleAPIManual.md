---
sidebar_position: 30
---
# 3.3 Audio API

## Introduction {#前言}

### Overview {#概述}

This document describes the CanMV audio module, which guides developers in how to call the Python API to achieve audio capture and playback functionality.

### Audience {#读者对象}

This guide is intended for:

- Technical support engineers
- Software developers

### Abbreviations {#缩略词定义}

| Abbreviations          | Description                            |
| ------------- | ------------------------------- |
| media         | k230 media package, containing multimedia related modules |
| media.pyaudio | Audio processing module                    |
| media.wave    | wav file processing module                 |

### Revision history {#修订记录}

| Document version number | Note on amendment                                                     | Modifiers | Date       |
| ---------- | ------------------------------------------------------------ | ------ | ---------- |
| V1.0       | First edition                                                         | Sun Xiaobo | 2023-09-18 |
| V1.1       | Change the memory allocation of audio modules: all modules are allocated by media.media, see [Sample procedure](https://www.kendryte.com/k230_canmv/main/zh/api/mpp/K230_CanMV_Audio模块API手册.html#id9) Media.buffer_init() | Sun Xiaobo | 2023/10/12 |

## 1. Overview {#1-概述}

This document describes the CanMV audio module, which guides developers in how to call the Python API to achieve audio capture and playback functionality.

## 2. API Description {#2-api描述}

### 2.1 mpp.wave

The wave module provides a simple way to read and process WAV files. The wave.open function opens a wav file and returns the following objects. The wave.Wave_read class provides a method for obtaining metadata from WAV files (such as sample rate, sample point, channel, and sampling accuracy) and reading wav audio data from the file. The wave.Wave_write class provides metadata for setting WAV file metadata (such as sample rate, sample point, channel, and sampling accuracy) and a method for saving pcm audio data to wav files. This module works with the Pyaudio module to easily play wav file audio and capture and save wav audio files.

#### 2.1.1 open

Description

Opens a wave file to read or write audio data.

Syntax

```
def open(f, mode=None)
```



Parameters

| Parameter name | Description                        | Input/output |
| -------- | --------------------------- | --------- |
| f        | File name                    | Input      |
| mode     | Open mode (‘r’, ‘rb’, ‘w’, ‘wb’) | Input      |

Return value

| Return value                      | Description           |
| --------------------------- | -------------- |
| Wave_read or Wave_write objects | Success.         |
| Other                        | Failure, throw exception |

#### 2.1.2 wave.Wave_read

The Wave_read class provides a method for obtaining metadata (such as sample rate, sample point, channel, and sampling accuracy) from a WAV file and reading wav audio data from the file.

##### 2.1.2.1 get_channels

Description

Get the number of channels.

Syntax

```
def get_channels(self)
```



Parameters

No

Return value

| Return value | Description   |
| ------ | ------ |
| >0     | Success. |
| 0      | Failure   |

##### 2.1.2.2 get_sampwidth

Description

Get sample byte length.

Syntax

```
def get_sampwidth(self)
```



Parameters

No

Return value

| Return value                                           | Description   |
| ------------------------------------------------ | ------ |
| &#62;0 Effective range &#91;1,2,3,4&#93; corresponds to sampling accuracy &#91;8,16,24,32&#93; | Success. |
| 0                                                | Failure   |

##### 2.1.2.2 get_framerate

Description

Get sample frequency.

Syntax

```
def get_framerate(self)
```



Parameters

No

Return value

| Return value                   | Description   |
| ------------------------ | ------ |
| &#62;0 Effective range (8000~192000) | Success. |
| 0                        | Failure   |

##### 2.1.2.3 read_frames

Description

Reads frame data.

Syntax

```
def read_frames(self, nframes)
```



Parameters

| Parameter name | Description                                        | Input/output |
| -------- | ------------------------------------------- | --------- |
| nframes  | Frame length read (number of channels &#42; sampling accuracy per sample point / 8) | Input      |

Return value

| Return value        | Description |
| ------------- | ---- |
| bytes Byte sequence |      |

#### 2.1.3 wave.Wave_write

Wave_write is a class object that provides metadata for setting WAV file metadata (such as sample rate, sample point, channel, and sampling accuracy) and a method to save pcm audio data to wav files.

##### 2.1.3.1 set_channels

Description

Set the number of audio channels.

Syntax

```
def set_channels(self, nchannels)
```



Parameters

| Parameter name  | Description   | Input/output |
| --------- | ------ | --------- |
| nchannels | Number of voice channels | Input      |

Return value

No

##### 2.1.3.2 set_sampwidth

Description

Sets the sample byte length.

Syntax

```
def set_sampwidth(self, sampwidth)
```



Parameters

| Parameter name  | Description                                                        | Input/output |
| --------- | ----------------------------------------------------------- | --------- |
| sampwidth | Sample byte length, effective range &#91;1,2,3,4&#93; corresponding to sampling accuracy &#91;8,16,24,32&#93; | Input      |

Return value

No

##### 2.1.3.3 set_framerate

Description

Set the sample rate.

Syntax

```
def set_framerate(self, framerate)
```



Parameters

| Parameter name  | Description                  | Input/output |
| --------- | --------------------- | --------- |
| framerate | Sample frequency &#91;8000~192000&#93; | Input      |

Return value

No

##### 2.1.3.4 write_frames

Description

Write audio data.

Syntax

```
def write_frames(self, data)
```



Parameters

| Parameter name | Description                      | Input/output |
| -------- | ------------------------- | --------- |
| data     | Audio data (byte byte sequence) | Input      |

Return value

No

### 2.2 mpp.pyaudio

The mpp.wave library is used to play wav files and save the data captured into wav files. [Sample procedure](https://www.kendryte.com/k230_canmv/main/zh/api/mpp/K230_CanMV_Audio模块API手册.html#id9) Part.

#### 2.2.1 pyaudio.PyAudio

Manages multiple audio input and output paths, each represented by a Stream object.

##### 2.2.1.1 open

Description

Open the Stream.

Syntax

```
def open(self, *args, **kwargs)
```



Parameters

Variable parameters, see &#91;Stream. __init__]。

Return value

| Return value            | Description           |
| ----------------- | -------------- |
| py:class:`Stream` | Success.         |
| Other              | Failure, throw exception |

##### 2.2.1.2 close

Description

Shut down the stream.

Syntax

```
def close(self, stream)
```



Parameters

No

Return value

No

Notes

This function calls the close of a Stream object and removes the Stream object from the PyAudio object. The function is therefore uncallable, and calls Stream.close.

##### 2.2.1.3 terminate

Description

The function is used to release audio resources when PyAudio is no longer in use. For example, in the default build function: request vb block, release vb block in that function.

Syntax

```
def terminate(self)
```



Parameters

No

Return value

No

Notes

This function calls the close of a Stream object and removes the Stream object from the PyAudio object. The function is therefore uncallable, and calls Stream.close.

#### 2.2.2 pyaudio.Stream

Stream is an audio stream object that manages one-way audio input or output paths.

##### 2.2.2.1 __init__

Description

The functions of the matrix.

Syntax

```
def __init__(self,
                PA_manager,
                rate,
                channels,
                format,
                input=False,
                output=False,
                input_device_index=None,
                output_device_index=None,
                enable_codec=True,
                frames_per_buffer=1024,
                start=True,
                stream_callback=None)
```



Parameters

| Parameter name            | Description                                           | Input/output |
| ------------------- | ---------------------------------------------- | --------- |
| PA_manager          | PyAudio class object                                  | Input      |
| rate                | Sampling rate                                         | Input      |
| channels            | Number of voice channels                                         | Input      |
| format              | Number of sample points bytes                                   | Input      |
| input               | Whether to use audio input, default is False                  | Input      |
| output              | Whether to use audio output, default is False                  | Input      |
| input_device_index  | Enter the channel group number &#91;0,1&#93;, default value is None: use default channel 0 | Input      |
| output_device_index | Outputs the channel group number &#91;0,1&#93;, default value is None: use default channel 0 | Input      |
| enable_codec        | Whether to enable the built-in codec, using the built-in codec by default           | Input      |
| frames_per_buffer   | Number of frames per capture                                   | Input      |
| start               | Whether to start the stream, start by default                       | Input      |
| stream_callback     | Write or read data by callback, not enabled by default   | Input      |

Return value

No

##### 2.2.2.2 start_stream

Description

If the parameter start=True is set in the constructor function, the stream is started by default after creating the Stream object.

Syntax

```
def start_stream(self)
```



Parameters

No

Return value

No

##### 2.2.2.3 stop_stream

Description

Stop the stream. After stopping the stream, you can restart the stream again.

Syntax

```
def stop_stream(self)
```



Parameters

No

Return value

No

##### 2.2.2.4 write

Description

Writes to the stream, used to play audio. If the stream is written by callback, this function is not called.

Syntax

```
def write(self, frames,num_frames=None)
```



Parameters

| Parameter name   | Description                                                | Input/output |
| ---------- | --------------------------------------------------- | --------- |
| frames     | Audio data (byte byte sequence)                           | Input      |
| num_frames | The number of frames written, default is None: the frame length will be calculated automatically by rooting frames | Input      |

Return value

No

##### 2.2.2.5 read

Description

Reads the stream used to capture audio. If the stream is read by callback, this function is not called.

Syntax

```
def read(self, num_frames)
```



Parameters

| Parameter name   | Description       | Input/output |
| ---------- | ---------- | --------- |
| num_frames | Number of read frames | Input      |

Return value

| Return value               | Description |
| -------------------- | ---- |
| bytes byte sequence length &#62; 0 | Success |
| bytes byte sequence length=0 | Failure |

##### 2.2.2.6 close

Description

Closes the stream. The object is deleted from the PyAudio object.

Syntax

```
def close(self)
```



Parameters

No

Return value

No

## 3. Model procedures {#3-示例程序}

### 3.1 Capture wav audio {#31-采集wav音频}

```
from media.pyaudio import *
import media.wave as wave
from media.media import *

def record_audio(filename, duration):
    CHUNK = int(44100/25)
    FORMAT = paInt16
    CHANNELS = 2
    RATE = 44100

    p = PyAudio()
    p.initialize(CHUNK)
    ret = media.buffer_init()
    if ret:
        print("record_audio, buffer_init failed")

    stream = p.open(format=FORMAT,
                    channels=CHANNELS,
                    rate=RATE,
                    input=True,
                    frames_per_buffer=CHUNK)

    frames = []

    for i in range(0, int(RATE / CHUNK * duration)):
        data = stream.read()
        frames.append(data)

    stream.stop_stream()
    stream.close()
    p.terminate()

    wf = wave.open(filename, 'wb')
    wf.set_channels(CHANNELS)
    wf.set_sampwidth(p.get_sample_size(FORMAT))
    wf.set_framerate(RATE)
    wf.write_frames(b''.join(frames))
    wf.close()

    media.buffer_deinit()

record_audio('/sdcard/app/output.wav', 15)
```



### 3.2 Playing wav audio {#32-播放wav音频}

```
from media.pyaudio import *
import media.wave as wave
from media.media import *

def play_audio(filename):
    #Reading audio files
    wf = wave.open(filename, 'rb')
    CHUNK = int(wf.get_framerate()/25)

    #Play Audio Actions
    p = PyAudio()
    p.initialize(CHUNK)
    ret = media.buffer_init()
    if ret:
        print("play_audio, buffer_init failed")

    stream = p.open(format=p.get_format_from_width(wf.get_sampwidth()),
                channels=wf.get_channels(),
                rate=wf.get_framerate(),
                output=True,frames_per_buffer=CHUNK)
    data = wf.read_frames(CHUNK)

    while data:
        stream.write(data)
        data = wf.read_frames(CHUNK)

    stream.stop_stream()
    stream.close()
    p.terminate()
    wf.close()

    media.buffer_deinit()

play_audio('/sdcard/app/input.wav')
```



### 3.3 Capture playback loops {#33-采集播放回环}

```
from media.pyaudio import *
import media.wave as wave
from media.media import *

def loop_audio(duration):
    CHUNK = int(44100/25)
    FORMAT = paInt16
    CHANNELS = 2
    RATE = 44100

    p = PyAudio()
    p.initialize(CHUNK)
    ret = media.buffer_init()
    if ret:
        print("loop_audio, buffer_init failed")

    input_stream = p.open(format=FORMAT,
                    channels=CHANNELS,
                    rate=RATE,
                    input=True,
                    frames_per_buffer=CHUNK)

    output_stream = p.open(format=FORMAT,
                     channels=CHANNELS,
                     rate=RATE,
                     output=True,
                     frames_per_buffer=CHUNK)

    for i in range(0, int(RATE / CHUNK * duration)):
        output_stream.write(input_stream.read())


    input_stream.stop_stream()
    output_stream.stop_stream()
    input_stream.close()
    output_stream.close()
    p.terminate()

    media.buffer_deinit()

loop_audio(15)
```