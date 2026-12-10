---
sidebar_position: 1
---
# Record MP4 video

## 1. Objective {#1实验目的}

Record video via camera and pack it into MP4 file.



## 2. Core code {#2核心代码}

### Initializing MP4 Encoder {#初始化-mp4-封装器}

```
mp4_handle = mp4_muxer_init(file_name, fmp4_flag)
```

**`file_name`** Name the MP4 file to be saved

`fmp4_flag` Whether to save as Fragment MP4 (streaming fragment format)

Return `mp4_handle` for subsequent addition of tracks and writing of data

```
kd_mp4_create(handle, mp4_cfg)
```

> Actually, call the underlying MP4 installer to create the function.



### Create a video track {#创建视频轨道}

```
mp4_video_track_handle = mp4_muxer_create_video_track(mp4_handle, width, height, video_payload_type)
```

Configure video width, height and encoding format (H264 or H265)

`video_payload_type` is `K_MP4_CODEC_ID_H264` or `K_MP4_CODEC_ID_H265`

Return to orbit handle `mp4_video_track_handle` For writing to video frames

### Initialization Sensor {#初始化-sensor}

```
sensor = Sensor()
sensor.set_framesize(width=width, height=height)
sensor.set_pixformat(Sensor.YUV420SP)
```

Set image resolution to 1280x720

Set pixel format to YUV420 half-plane (compatible encoder)

### Start the capture {#启动采集}

```
sensor.run()
```

### Starting the video encoder {#启动视频编码器}

```
encoder = Encoder()
encoder.SetOutBufs(venc_chn, 8, width, height)
```

Allocates 8 output cache pools for encoded video frames

What is the code channel? `VENC_CHN_ID_0` Channel 0

```
encoder.Create(venc_chn, chnAttr)
encoder.Start(venc_chn)
```

Create and start the encoder, using specified resolution, format

`chnAttr` Payload type and profile containing the encoder (e.g. H264_MAIN)

### Binding acquisition and coding modules {#绑定采集和编码模块}

```
link = MediaManager.link(sensor.bind_info()['src'], (VIDEO_ENCODE_MOD_ID, VENC_DEV_ID, venc_chn))
```

Link the Sensor output to the Encoder input. Otherwise, there is no connection between the two.

### Capture code save frame {#采集编码保存帧}

```
encoder.GetStream(venc_chn, streamData)
```

Get a frame-encoded video stream from the encoder

`streamData` Structures contain data pointers, sizes, PTS (timestamps), etc.

```
if not get_first_I_frame:
    if stream_type == encoder.STREAM_TYPE_I:
        # Merge header + I frame, write to MP4
```

The first frame must be a key frame (IDR)

You need to add this I frame on the header base to start writing MP4

```
frame_data.codec_id = video_payload_type
frame_data.data = uctypes.addressof(save_idr)
frame_data.data_length = idr_index
frame_data.time_stamp = streamData.pts[0] - video_start_timestamp
kd_mp4_write_frame(...)
```

`frame_data` Frame data structure written to MP4

Writes requires frame type, time stamp, buffer address and length

```
frame_data.data = streamData.data[0]
frame_data.data_length = streamData.data_size[0]
frame_data.time_stamp = streamData.pts[0] - video_start_timestamp
kd_mp4_write_frame(...)
```

- Write encoded video stream data directly to MP4 video tracks
- Time stamps are relative, minus the first frame time stamp

### Release of resources {#释放资源}

```
sensor.stop()
del link
encoder.Stop(venc_chn)
encoder.Destroy(venc_chn)
kd_mp4_destroy(mp4_handle)
```

Shut down Sensor, unlink, stop encoder

Destroy MP4 Encoder



## 2. Example code {#2示例代码}

```
'''
本程序遵循GPL V3协议, 请遵循协议
实验平台: DshanPI CanMV
开发板文档站点	: https://eai.100ask.net/
百问网学习平台   : https://www.100ask.net
百问网官方B站    : https://space.bilibili.com/275908810
百问网官方淘宝   : https://100ask.taobao.com
'''
from media.mp4format import *
from mpp.mp4_format import *
from mpp.mp4_format_struct import *
from media.vencoder import *
from media.sensor import *
from media.media import *
import uctypes
import time
import os

# Initialized MP4 muxer
def mp4_muxer_init(file_name,  fmp4_flag):
    mp4_cfg = k_mp4_config_s()
    mp4_cfg.config_type = K_MP4_CONFIG_MUXER
    mp4_cfg.muxer_config.file_name[:] = bytes(file_name, 'utf-8')
    mp4_cfg.muxer_config.fmp4_flag = fmp4_flag

    handle = k_u64_ptr()
    ret = kd_mp4_create(handle, mp4_cfg)
    if ret:
        raise OSError("kd_mp4_create failed.")
    return handle.value

# Create a video track
def mp4_muxer_create_video_track(mp4_handle, width, height, video_payload_type):
    video_track_info = k_mp4_track_info_s()
    video_track_info.track_type = K_MP4_STREAM_VIDEO
    video_track_info.time_scale = 1000
    video_track_info.video_info.width = width
    video_track_info.video_info.height = height
    video_track_info.video_info.codec_id = video_payload_type
    video_track_handle = k_u64_ptr()
    ret = kd_mp4_create_track(mp4_handle, video_track_handle, video_track_info)
    if ret:
        raise OSError("kd_mp4_create_track failed.")
    return video_track_handle.value

# Create an audio track
def mp4_muxer_create_audio_track(mp4_handle,channel,sample_rate, bit_per_sample ,audio_payload_type):
    audio_track_info = k_mp4_track_info_s()
    audio_track_info.track_type = K_MP4_STREAM_AUDIO
    audio_track_info.time_scale = 1000
    audio_track_info.audio_info.channels = channel
    audio_track_info.audio_info.codec_id = audio_payload_type
    audio_track_info.audio_info.sample_rate = sample_rate
    audio_track_info.audio_info.bit_per_sample = bit_per_sample
    audio_track_handle = k_u64_ptr()
    ret = kd_mp4_create_track(mp4_handle, audio_track_handle, audio_track_info)
    if ret:
        raise OSError("kd_mp4_create_track failed.")
    return audio_track_handle.value

# Video recording with sensor + VENC encoder + MP4
def vi_bind_venc_mp4_test(file_name,width=1280, height=720,venc_payload_type = K_PT_H264,fmp4_flag = False):
    print("venc_test start")
    venc_chn = VENC_CHN_ID_0
    width = ALIGN_UP(width, 16)

    frame_data = k_mp4_frame_data_s()
    save_idr = bytearray(width * height * 3 // 4)
    idr_index = 0

    # Initializing MP4 Mixer
    mp4_handle = mp4_muxer_init(file_name, fmp4_flag)

    # Create a video track
    if venc_payload_type == K_PT_H264:
        video_payload_type = K_MP4_CODEC_ID_H264
    elif venc_payload_type == K_PT_H265:
        video_payload_type = K_MP4_CODEC_ID_H265
    mp4_video_track_handle = mp4_muxer_create_video_track(mp4_handle, width, height, video_payload_type)

    # Initialization camera
    sensor = Sensor()
    sensor.reset()
    sensor.set_framesize(width = width, height = height, alignment=12)  # Set Output Size
    sensor.set_pixformat(Sensor.YUV420SP)  # Set pixel format

    # Create encoder instances and set output cache
    encoder = Encoder()
    encoder.SetOutBufs(venc_chn, 8, width, height)

    # Connecting sensors and encoders
    link = MediaManager.link(sensor.bind_info()['src'], (VIDEO_ENCODE_MOD_ID, VENC_DEV_ID, venc_chn))
    MediaManager.init()

    # Configuring Encoder Properties
    if venc_payload_type == K_PT_H264:
        chnAttr = ChnAttrStr(encoder.PAYLOAD_TYPE_H264, encoder.H264_PROFILE_MAIN, width, height)
    elif venc_payload_type == K_PT_H265:
        chnAttr = ChnAttrStr(encoder.PAYLOAD_TYPE_H265, encoder.H265_PROFILE_MAIN, width, height)

    streamData = StreamData()
    encoder.Create(venc_chn, chnAttr)
    encoder.Start(venc_chn)
    sensor.run()

    frame_count = 0
    print("保存视频文件到: ", file_name)

    video_start_timestamp = 0
    get_first_I_frame = False

    try:
        while True:
            os.exitpoint()
            encoder.GetStream(venc_chn, streamData)  # Get a frame code stream
            stream_type = streamData.stream_type[0]

            # Detects the first key frame (IDR) and writes it to the MP4 file
            if not get_first_I_frame:
                if stream_type == encoder.STREAM_TYPE_I:
                    get_first_I_frame = True
                    video_start_timestamp = streamData.pts[0]
                    save_idr[idr_index:idr_index+streamData.data_size[0]] = uctypes.bytearray_at(streamData.data[0], streamData.data_size[0])
                    idr_index += streamData.data_size[0]

                    frame_data.codec_id = video_payload_type
                    frame_data.data = uctypes.addressof(save_idr)
                    frame_data.data_length = idr_index
                    frame_data.time_stamp = streamData.pts[0] - video_start_timestamp

                    ret = kd_mp4_write_frame(mp4_handle, mp4_video_track_handle, frame_data)
                    if ret:
                        raise OSError("kd_mp4_write_frame failed.")
                    encoder.ReleaseStream(venc_chn, streamData)
                    continue

                elif stream_type == encoder.STREAM_TYPE_HEADER:
                    save_idr[idr_index:idr_index+streamData.data_size[0]] = uctypes.bytearray_at(streamData.data[0], streamData.data_size[0])
                    idr_index += streamData.data_size[0]
                    encoder.ReleaseStream(venc_chn, streamData)
                    continue
                else:
                    encoder.ReleaseStream(venc_chn, streamData)
                    continue

            # Write ordinary video frames to MP4 files
            frame_data.codec_id = video_payload_type
            frame_data.data = streamData.data[0]
            frame_data.data_length = streamData.data_size[0]
            frame_data.time_stamp = streamData.pts[0] - video_start_timestamp

            ret = kd_mp4_write_frame(mp4_handle, mp4_video_track_handle, frame_data)
            if ret:
                raise OSError("kd_mp4_write_frame failed.")

            encoder.ReleaseStream(venc_chn, streamData)

            frame_count += 1
            print("帧数 = ", frame_count)
            if frame_count >= 200:
                break
    except KeyboardInterrupt as e:
        print("用户终止录制: ", e)
    except BaseException as e:
        import sys
        sys.print_exception(e)

    # Stop sensor acquisition
    sensor.stop()
    # Unbinding
    del link
    # Stop encoder
    encoder.Stop(venc_chn)
    encoder.Destroy(venc_chn)
    MediaManager.deinit()

    # Destroy MP4 resources
    kd_mp4_destroy_tracks(mp4_handle)
    kd_mp4_destroy(mp4_handle)
    print("录制完成")

# Record MP4 using more advanced mount mode

def mp4_muxer_test():
    print("mp4_muxer_test start")
    width = 1280
    height = 720
    mp4_muxer = Mp4Container()
    mp4_cfg = Mp4CfgStr(mp4_muxer.MP4_CONFIG_TYPE_MUXER)
    if mp4_cfg.type == mp4_muxer.MP4_CONFIG_TYPE_MUXER:
        file_name = "/sdcard/examples/test.mp4"
        mp4_cfg.SetMuxerCfg(file_name, mp4_muxer.MP4_CODEC_ID_H265, width, height, mp4_muxer.MP4_CODEC_ID_G711U)

    mp4_muxer.Create(mp4_cfg)
    mp4_muxer.Start()

    frame_count = 0
    try:
        while True:
            os.exitpoint()
            mp4_muxer.Process()  # Processing audio and video data
            frame_count += 1
            print("帧数 = ", frame_count)
            if frame_count >= 200:
                break
    except BaseException as e:
        print(e)

    mp4_muxer.Stop()
    mp4_muxer.Destroy()
    print("mp4_muxer_test stop")

if __name__ == "__main__":
    os.exitpoint(os.EXITPOINT_ENABLE)
    vi_bind_venc_mp4_test("/sdcard/examples/test.mp4", 1280, 720)
    #mp4_muxer_test()

```

## 3. Expected results {#3实验结果}

After executing the code, the image is captured by the camera, encoded using the chip's built-in codec, and packaged as an MP4 file, with a total of 200 frames, which is saved in the memory after the program is finished. `/sdcard/examples/test.mp4` Path.

![image-20250423144906803](../../../../../../docs/CanaanK230/part15/${images}/image-20250423144906803.png)

IQ can be copied. `test.mp4` Go to the local computer.

![image-20250423145029673](../../../../../../docs/CanaanK230/part15/${images}/image-20250423145029673.png)