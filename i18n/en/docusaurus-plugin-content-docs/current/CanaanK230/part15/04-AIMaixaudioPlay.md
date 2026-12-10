---
sidebar_position: 4
boards: [AIMaix,CanMV_V3]
---
# Play audio

## 1. Objective {#1实验目的}

Learn to experiment with the headphone interface for sound playback.



## 2. Sample source code {#2示例源码}

```
import os
from media.media import *   #Import media module for initializing vb buffer
from media.pyaudio import * #Import the pyaudio module for audio capture and playback
import media.wave as wave   #Import wav module for saving and loading wav audio files
from machine import FPIOA, Pin

def exit_check():
    try:
        os.exitpoint()
    except KeyboardInterrupt as e:
        print("user stop: ", e)
        return True
    return False

def play_audio(filename):
    try:

        wf = wave.open(filename, 'rb')#打开wav文件
        CHUNK = int(wf.get_framerate()/25)#设置音频chunk值

        p = PyAudio()
        MediaManager.init()    #vb buffer initialization

        #Creates an audio output stream with the audio parameters set to those obtained from the wave
        stream = p.open(format=p.get_format_from_width(wf.get_sampwidth()),
                    channels=wf.get_channels(),
                    rate=wf.get_framerate(),
                    output=True,frames_per_buffer=CHUNK)

        #Set the volume of the audio output stream
        stream.volume(vol=70)

        data = wf.read_frames(CHUNK)#从wav文件中读取数一帧数据

        while data:
            stream.write(data)  #Write frame data to the audio output stream
            data = wf.read_frames(CHUNK) #Read a frame of data from a wav file
            if exit_check():
                break
    except BaseException as e:
            print(f"Exception {e}")
    finally:
        stream.stop_stream() #Stop audio output stream
        stream.close()#关闭音频输出流
        p.terminate()#释放音频对象
        wf.close()#关闭wav文件

        MediaManager.deinit() #Release the vb buffer

if __name__ == "__main__":
    os.exitpoint(os.EXITPOINT_ENABLE)
    print("音频示例开始")
    fpioa = FPIOA()
    fpioa.set_function(30, FPIOA.GPIO33)
    pin = Pin(30, Pin.OUT, pull=Pin.PULL_NONE, drive=7)
    pin.value(1)

    play_audio('/data/test.wav')  # 播放WAV文件
```



## 3. Expected results {#3实验结果}

After the program is run, the audio can be output at the headphone interface.

![image-20250423151422948](../../../../../../docs/CanaanK230/part15/${images}/image-20250423151422948.png)