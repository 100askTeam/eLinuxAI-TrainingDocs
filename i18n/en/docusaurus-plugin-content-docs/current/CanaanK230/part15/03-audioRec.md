---
sidebar_position: 3
exclude_boards: [AIMaix,CanMV_V3]
---
# Record audio

## 1. Objective {#1实验目的}

Learn to record with experimental pickups.

## 2. Example code {#2示例代码}

```
import os
from media.media import *   #Import media module for initializing vb buffer
from media.pyaudio import * #Import the pyaudio module for audio capture and playback
import media.wave as wave   #Import wav module for saving and loading wav audio files

def exit_check():
    try:
        os.exitpoint()
    except KeyboardInterrupt as e:
        print("user stop: ", e)
        return True
    return False

def record_audio(filename, duration):
    CHUNK = 44100//25  #Set Audio Chunk Value
    FORMAT = paInt16       #Set sample accuracy, support 16bit (paInt16) / 24bit (paInt24) / 32bit (paInt32)
    CHANNELS = 2           #Set the number of audio channels, support mono (1) / stereo (2)
    RATE = 44100           #Set the sample rate

    try:
        p = PyAudio()
        MediaManager.init()    #vb buffer initialization

        #Create an audio input stream
        stream = p.open(format=FORMAT,
                        channels=CHANNELS,
                        rate=RATE,
                        input=True,
                        frames_per_buffer=CHUNK)

        stream.volume(vol=55, channel=LEFT)
        print("volume :",stream.volume())

        #Enable Audio 3A function: Automatic Noise Cancellation (ANS)
        stream.enable_audio3a(AUDIO_3A_ENABLE_ANS)

        frames = []
        #Acquisition of audio data and storage in lists
        for i in range(0, int(RATE / CHUNK * duration)):
            data = stream.read()
            frames.append(data)
            if exit_check():
                break
        #Save data from the list to a wav file
        wf = wave.open(filename, 'wb') #创建wav 文件
        wf.set_channels(CHANNELS) #Set wav channel number
        wf.set_sampwidth(p.get_sample_size(FORMAT))  #Set wav sampling accuracy
        wf.set_framerate(RATE)  #Set wav sample rate
        wf.write_frames(b''.join(frames)) #存储wav音频数据
        wf.close() #Close the wav file
    except BaseException as e:
            print(f"Exception {e}")
    finally:
        stream.stop_stream() #Stop audio data collection
        stream.close()#关闭音频输入流
        p.terminate()#释放音频对象
        MediaManager.deinit() #Release the vb buffer

if __name__ == "__main__":
    os.exitpoint(os.EXITPOINT_ENABLE)
    print("音频示例开始")
    record_audio('/data/test.wav', 5)  # 录制WAV文件
```



## 3. Expected results {#3实验结果}

The recording will be saved in the file system. `/data/test.wav` Contents.

![image-20250423150543397](../../../../../../docs/CanaanK230/part15/${images}/image-20250423150543397.png)

You can see the audio files in the data directory.

![image-20250423150622039](../../../../../../docs/CanaanK230/part15/${images}/image-20250423150622039.png)