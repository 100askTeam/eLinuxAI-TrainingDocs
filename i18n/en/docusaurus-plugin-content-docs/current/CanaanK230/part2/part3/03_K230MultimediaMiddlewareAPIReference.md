---
sidebar_position: 3
---

# K230 middleware API

## 1. Overview {#1-概述}

### 1.1. Overview {#11-概述}

The position of the intermediate part in the system is as follows: `k230_sdk/src/common/cdk/user/middleware`

This document describes the related middleware components, including the visual interlocutor protocol, mixing, mp4 format packaging and unpacking, player, etc.

### 1.2 Functional description {#12-功能描述}

#### 1.2.1 Visual to speech RTP protocol {#121-可视对讲rtsp协议}

Visual intercom protocol for single-line video, based on the ONVIF rtsp extension;

It's not like it's a good idea to send a bunch of diadio, video, and take in the Backchannel audio mediaSubSesisons.

rtsp-client supports receiving audio, video and sending backchannel audio mediaSubSessions.

See the Visual Intercom Protocol section for a description.

#### 1.2.2 Players {#122-播放器}

MP4 file playback. Video support H264, H265, audio supportg711a/u。

#### 1.2.3 Mixing {#123-混音}

Realizing two pathsg711a/uMix.

#### 1.2.4 MP4 format encapsulation unpacking {#124-mp4格式封装解封装}

It enables you to compress and decompress audio, video and mp4 files.

## 2. API reference {#2-api参考}

### 2.1 Visual speakers {#21-可视对讲rtsp-server}

KdRtspServer provides the following APIs:

- [Init](#211-kdrtspserverinit): initialization.
- [DeInit](#212-kdrtspserverdeinit): Anti-initialization.
- [CreateSession](#213-kdrtspservercreatesession) Create a session
- [DestroySession](#214-kdrtspserverdestroysession): Destroy the rtsp session.
- [Start](#215-kdrtspserverstart): Start the rtsp-server service.
- [Stop](#216-kdrtspserverstop): Stop the rtsp-server service.
- [SendVideoData](#217-kdrtspserversendvideodata): Writes video code stream data.
- [SendAudioData](#218-kdrtspserversendaudiodata): Write audio code stream data.

#### 2.1.1 KdRtspServer::Init

Description

Initialization of rtsp-server.

Syntax

int Init(Port port = 8554, IOnBackChannel *back_channel = nullptr);

Parameters

| Parameter name | Description | Input/output |
|---|---|---|
| port  | The rtsp service port. | Input      |
| back_channel     | The callback pointer for audio data coming from the end.   | Input      |

Return value

| Return value | Description |
|---|---|
| 0      | Success.                        |
| Nonzero    | Failed.                        |

Requirements

- Header files: rtsp_server.h
- Repository documents:

Notes

None.

Example

None.

Related topics

None.

#### 2.1.2 KdRtspServer::DeInit

Description

Anti-initialization.

Syntax

void DeInit();

Parameters

None.

Return value

None.

Requirements

- Header files: rtsp_server.h
- Repository documents:

Example

None.

#### 2.1.3 KdRtspServer::CreateSession

Description

Create the RtspSession.

Syntax

int CreateSession(const std::string &session_name, const SessionAttr &session_attr);

Parameters

| Parameter name | Description | Input/output |
|---|---|---|
| session_name | stream url。 | Input |
| session_attr | session configuration parameters. | Input |

Return value

| Return value | Description                          |
|--------|-------------------------------|
| 0      | Success.                        |
| Nonzero    | Failed. |

Requirements

- Header files: rtsp_server.h
- Repository documents:

Notes

Example

None.

#### 2.1.4 KdRtspServer::DestroySession

Description

Destroy the rtsp session.

Syntax

int DestroySession(const std::string &session_name);

Parameters

| Parameter name | Description | Input/output |
|---|---|---|
| session_name | stream url。| Input |

Return value

| Return value | Description                          |
|--------|-------------------------------|
| 0      | Success.                        |
| Nonzero    | Failed. |

Requirements

- Header files: rtsp_server.h
- Repository documents:

Notes

Example

None.

Related topics

#### 2.1.5 KdRtspServer::Start

Description

Start the RTP server service.

Syntax

void Start();

Parameters

None.

Return value

None.

Requirements

- Header files: rtsp-server.h
- Repository documents:

Notes
No

Example

None.

Related topics

#### 2.1.6 KdRtspServer::Stop

Description

Stop the rtsp-server service.

Syntax

void Stop();

Parameters

No

Return value

No

Requirements

- Header files: rtsp_server.h
- Repository documents:

Notes

Example

None.

#### 2.1.7 KdRtspServer::SendVideoData

Description

Writes the video code stream data.

Syntax

int SendVideoData(const std::string &session_name, const uint8_t *data, size_t size, uint64_t timestamp);

Parameters

| Parameter name | Description | Input/output |
|---|---|---|
| session_name  | stream url | Input |
| data   | The video code stream address. | Input |
| size   | The video code stream size. | Input |
| timestamp   | Code stream time stamp (ms) | Input |

Return value

| Return value | Description |
|---|---|
| 0      | Success.                        |
| Nonzero    | Failed. |

Requirements

- Header files: rtsp_server.h
- Repository documents:

Example

None.

#### 2.1.8 KdRtspServer::SendAudioData

Description

Writes audio code stream data.

Syntax

int SendAudioData(const std::string &session_name, const uint8_t *data, size_t size, uint64_t timestamp);

Parameters

| Parameter name | Description | Input/output |
|---|---|---|
| session_name  | stream url | Input |
| data   | The audio stream address. | Input |
| size   | The size of the audio code stream. | Input |
| timestamp   | Code stream time stamp (ms) | Input |

Return value

| Return value | Description |
|---|---|
| 0      | Success.                        |
| Nonzero    | Failed.  |

Requirements

- Header files: rtsp_server.h
- Repository documents:

Example

None.

### 2.2 Visual speakers rtsp-client {#22-可视对讲rtsp-client}

The KdRtspClient module provides the following APIs:

- [Init](#221-kdrtspclientinit): initialization.
- [DeInit](#222-kdrtspclientdeinit): Anti-initialization.
- [Open](#223-kdrtspclientopen) Open and run the rtspclient connection.
- [Close](#224-kdrtspclientclose): Closes the rtspclient connection.
- [SendAudioData](#225-kdrtspclientsendaudiodata): writes backchannel audio code stream data.

#### 2.2.1 KdRtspClient::Init

Description

Initialization

Syntax

int Init(const RtspClientInitParam &param);

Parameters

| Parameter name | Description | Input/output |
|---|---|---|
| param  | rtspclient initialization parameters | Input |

```c
    class IOnAudioData {
    public:
        virtual ~IOnAudioData() {}
        virtual void OnAudioData(const uint8_t *data, size_t size, uint64_t timestamp) = 0;
    };

    class IOnVideoData {
    public:
        enum VideoType {VideoTypeInvalid, VideoTypeH264, VideoTypeH265};
        virtual ~IOnVideoData() {}
        virtual void OnVideoType(VideoType type, uint8_t *extra_data, size_t extra_data_size) = 0;
        virtual void OnVideoData(const uint8_t *data, size_t size, uint64_t timestamp, bool keyframe) = 0;
    };

    class IRtspClientEvent {
    public:
        virtual ~IRtspClientEvent() {}
        virtual void OnRtspClientEvent(int event) = 0; // event 0: shutdown
    };

    struct RtspClientInitParam {
        IOnVideoData *on_video_data{nullptr}; // Video code stream frame return from server side
        IOnAudioData *on_audio_data{nullptr}; // Recalls audio code stream frames received from the server
        IRtspClientEvent *on_event{nullptr};  // rtspclient event callback
        bool enableBackchanel{false};         // Enable Audio Backchannel
    };
```

Return value

| Return value | Description                          |
|--------|-------------------------------|
| 0      | Success.                        |
| Nonzero    | Failed. |

Requirements

- Header files: rtsp_client.h
- Repository documents:

Notes

None.

Example

None.

Related topics

None.

#### 2.2.2 KdRtspClient::Deinit

Description

Anti-initialization.

Syntax

void DeInit();

Parameters

None.

Return value

None.

Requirements

- Header files: rtsp_client.h
- Repository documents:

Notes

None.

Example

None.

Related topics

None.

#### 2.2.3 KdRtspClient::Open

Description

Open and run the rtspclient connection

Syntax

int Open(const char *url);

Parameters

| Parameter name | Description | Input/output |
|---|---|---|
| url  | rtsp url。 | Input |

Return value

| Return value | Description                          |
|--------|-------------------------------|
| 0      | Success.                        |
| Nonzero    | Failed. |

Requirements

- Header files: rtsp_client.h
- The library files:

Notes

None.

Example

None.

Related topics

None.

#### 2.2.4 KdRtspClient::Close

Description

Close the rtsp client.

Syntax

void Close();

Parameters

Return value

Requirements

- Header files: rtsp_client.h
- The library files:

Notes

None.

Example

None.

Related topics

None.

#### 2.2.5 KdRtspClient::SendAudioData

Description

Writes the audio back channel code stream data.

Syntax

int SendAudioData(const uint8_t *data, size_t size, uint64_t timestamp);

Parameters

| Parameter name | Description | Input/output |
|---|---|---|
| data  | Audio stream data address | Input |
| size  | Audio Codec Stream Data Size | Output |
| timestamp | Audio Codec Stream Data Time Stamp (ms) | Output |

Return value

| Return value | Description                          |
|--------|-------------------------------|
| 0      | Success.                        |
| Nonzero    | Failed. |

Requirements

- Header files: rtsp_client.h
- Repository documents:

Notes

None.

Example

None.

Related topics

None.

### 2.3 Player package {#23-播放器封装}

The KdPlayer module provides the following APIs:

- [kd_player_init](#231-kd_player_init): initialization.
- [kd_player_deinit](#232-kd_player_deinit): Anti-initialization.
- [kd_player_setdatasource](#233-kd_player_setdatasource): Sets the media file to play.
- [kd_player_regcallback](#234-kd_player_regcallback): Registered event callback.
- [kd_player_start](#235-kd_player_start): Playing starts.
- [kd_player_stop](#236-kd_player_stop): Stop play.

#### 2.3.1 kd_player_init

Description

Initialize the player.

Syntax

k_s32 kd_player_init();

Parameters

No

Return value

| Return value | Description                          |
|--------|-------------------------------|
| 0      | Success.                        |
| Nonzero    | Failed. |

Requirements

- Header files: kplayer.h
- Library: libkplayer.a

Notes

None.

Example

None.

Related topics

None.

#### 2.3.2 kd_player_deinit

Description

Anti-initialization.

Syntax

k_s32 kd_player_deinit();

Parameters

No

Return value

| Return value | Description                          |
|--------|-------------------------------|
| 0      | Success.                        |
| Nonzero    | Failed. |

Requirements

- Header files: kplayer.h
- Library: libkplayer.a

Notes

None.

Example

None.

Related topics

None.

#### 2.3.3 kd_player_setdatasource

Description

Anti-initialization.

Syntax

k_s32 kd_player_setdatasource(const k_char* filePath);

Parameters

| Parameter name | Description | Input/output |
|---|---|---|
| filePath  | Media file path | Input |

Return value

| Return value | Description                          |
|--------|-------------------------------|
| 0      | Success.                        |
| Nonzero    | Failed. |

Requirements

- Header files: kplayer.h
- Library: libkplayer.a

Notes

None.

Example

None.

Related topics

None.

#### 2.3.4 kd_player_regcallback

Description

Register Player Event Callback.

Syntax

k_s32 kd_player_regcallback( K_PLAYER_EVENT_FN pfnCallback,void* pData);

Parameters

| Parameter name | Description | Input/output |
|---|---|---|
| pfnCallback  | Callback function pointer | Input |
| pData  | Callback data indicator | Input |

Return value

| Return value | Description                          |
|--------|-------------------------------|
| 0      | Success.                        |
| Nonzero    | Failed. |

Requirements

- Header files: kplayer.h
- Library: libkplayer.a

Notes

None.

Example

None.

Related topics

None.

#### 2.3.5 kd_player_start

Description

Start playing.

Syntax

k_s32 kd_player_start();

Parameters

No

Return value

| Return value | Description                          |
|--------|-------------------------------|
| 0      | Success.                        |
| Nonzero    | Failed. |

Requirements

- Header files: kplayer.h
- Library: libkplayer.a

Notes

None.

Example

None.

Related topics

None.

#### 2.3.6 kd_player_stop

Description

Stop playback.

Syntax

k_s32 kd_player_stop();

Parameters

No

Return value

| Return value | Description                          |
|--------|-------------------------------|
| 0      | Success.                        |
| Nonzero    | Failed. |

Requirements

- Header files: kplayer.h
- Library: libkplayer.a

Notes

None.

Example

None.

Related topics

None.

### 2.4 Audio mixing {#24-音频混音}

The Mix module provides the following APIs:

- [kd_mix_g711a_audio](#241-kd_mix_g711a_audio): g711a mix.
- [kd_mix_g711u_audio](#242-kd_mix_g711u_audio): g711u mix.

#### 2.4.1 kd_mix_g711a_audio

Description

g711a mix

Syntax

k_s32 kd_mix_g711a_audio(k_char \*src_data1, k_char \*src_data2, k_u32 data_len, k_char \*dst_mix_data);

Parameters

| Parameter name | Description | Input/output |
|---|---|---|
| src_data1  | Mixed source data 1 | Input |
| src_data2  | Mixed Source Data 2 | Input |
| data_len  | Mix data length | Input |
| dst_mix_data  | Mixing result data | Output |

Return value

| Return value | Description                          |
|--------|-------------------------------|
| 0      | Success.                        |
| Nonzero    | Failed. |

Requirements

- Header files: g711_mix_audio.h
- Library: libaudio_mix.a

Notes

None.

Example

None.

Related topics

None.

#### 2.4.2 kd_mix_g711u_audio

Description

g711u mix

Syntax

k_s32 kd_mix_g711u_audio(k_char \*src_data1, k_char \*src_data2, k_u32 data_len, k_char \*dst_mix_data);

Parameters

| Parameter name | Description | Input/output |
|---|---|---|
| src_data1  | Mixed source data 1 | Input |
| src_data2  | Mixed Source Data 2 | Input |
| data_len  | Mix data length | Input |
| dst_mix_data  | Mixing result data | Output |

Return value

| Return value | Description                          |
|--------|-------------------------------|
| 0      | Success.                        |
| Nonzero    | Failed. |

Requirements

- Header files: g711_mix_audio.h
- Library: libaudio_mix.a

Notes

None.

Example

None.

Related topics

None.

### 2.5 MP4 format encapsulation unpacking {#25-mp4格式封装解封装}

MP4 format package unpack provides the following API:

- [kd_mp4_create](#251-kd_mp4_create): MP4 instance creation
- [kd_mp4_destroy](#252-kd_mp4_destroy): MP4 instance destruction
- [kd_mp4_create_track](#253-kd_mp4_create_track): Create track for MP4
- [kd_mp4_destroy_tracks](#254-kd_mp4_destroy_tracks): Destroy all tracks for MP4
- [kd_mp4_write_frame](#255-kd_mp4_write_frame): Write frame data into MP4.
- [kd_mp4_get_file_info](#256-kd_mp4_get_file_info): Get MP4 file information.
- [kd_mp4_get_track_by_index](#257-kd_mp4_get_track_by_index): Get track information according to the following.
- [kd_mp4_get_frame](#258-kd_mp4_get_frame): Get track code flow information.

#### 2.5.1 kd_mp4_create

Description

MP4 instance creation

Syntax

int kd_mp4_create(KD_HANDLE *mp4_handle, k_mp4_config_s \*mp4_cfg);

Parameters

|     Parameters   |     Description    |   Input/output   |
|------------|------------|--------------|
| mp4_handle | MP4 example handle |     Output     |
| mp4_cfg    | Parameter configuration information |     Input     |

Return value

|  Return value  |   Description  |
|----------|--------|
|    0     |  Success  |
|   Nonzero    |  Failure  |

Requirements

- Header files: mp4_format.h
- Library: libmp4.a

Notes

The mp4_cfg configuration information allows you to specify the muxer instance or demuxer instance when the MP4 instance is currently created.

Example

The MP4_muxer and MP4_demuxer are the same.

Related topics

No

#### 2.5.2 kd_mp4_destroy

Description

MP4 instance destruction

Syntax

int kd_mp4_destroy(KD_HANDLE mp4_handle);

Parameters

|    Parameters    |    Description    |    Input/output    |
|------------|------------|----------------|
| mp4_handle | MP4 example handle |     Input       |

Return value

|    Return value    |    Description    |
|--------------|-----------|
|      0       |    Success    |
|     Nonzero      |    Failure     |

Requirements

- Header files: mp4_format.h
- Library: libmp4.a

Notes

No

Example

The MP4_muxer and MP4_demuxer are the same.

Related topics

No

#### 2.5.3 kd_mp4_create_track

Description

Create track for MP4

Syntax

int kd_mp4_create_track(KD_HANDLE mp4_handle, KD_HANDLE \*track_handle, k_mp4_track_info_s \*mp4_track_info);

Parameters

|    Parameters    |    Description    |    Input/output    |
|------------|------------|----------------|
| mp4_handle | MP4 example handle |    Input        |
|track_handle| track handle   |    Output        |
|mp4_track_info| Track Configuration |    Input        |

Return value

|    Return value   |    Description    |
|-------------|------------|
|     0       |    Success     |
|    Nonzero      |    Failure     |

Requirements

- Header files: mp4_format.h
- Library: libmp4.a

Notes

- The API is the muxer API, used when the MP4 instance created is a muxer instance
- Up to 3 tracks per MP4 can be created

Example

Reference samples mp4_muxer

Related topics

No

#### 2.5.4 kd_mp4_destroy_tracks

Description

Destroy all tracks for MP4

Syntax

int kd_mp4_destroy_tracks(KD_HANDLE mp4_handle);

Parameters

|    Parameters    |    Description    |    Input/output    |
|------------|------------|----------------|
| mp4_handle |  MP4 examples   |   Input          |

Return value

|    Return value    |    Description    |
|--------------|-----------|
|     0        |   Success     |
|    Nonzero       |   Failure     |

Requirements

- Header files: mp4_format.h
- Library: libmp4.a

Notes

- The API is the muxer API, used when the MP4 instance created is a muxer instance
- Please call the interface after creating MP4 instance and track

Example

Reference samples mp4_muxer

Related topics

No

#### 2.5.5 kd_mp4_write_frame

Description

Write frame data in MP4

Syntax

int kd_mp4_write_frame(KD_HANDLE mp4_handle, KD_HANDLE track_handle, k_mp4_frame_data_s *frame_data);

Parameters

|    Parameters    |    Description    |    Input/output    |
|------------|------------|----------------|
|  mp4_handle| MP4 example handle |  Input          |
| track_handle| track handle  |  Input          |
| frame_data  |  Frame data information |  Input         |

Return value

|    Return value    |    Description    |
|--------------|-----------|
|      0       |    Success    |
|     Nonzero      |    Failure    |

Requirements

- Header files: mp4_format.h
- Library: libmp4.a

Notes

- The API is the muxer API, used when the MP4 instance created is a muxer instance
- Please call the interface after creating MP4 instance and track

Example

Reference samples mp4_muxer

Related topics

No

#### 2.5.6 kd_mp4_get_file_info

Description

Get MP4 File Information

Syntax

int kd_mp4_get_file_info(KD_HANDLE mp4_handle, k_mp4_file_info_s *file_info);

Parameters

|    Parameters    |    Description    |    Input/output    |
|------------|------------|----------------|
| mp4_handle | MP4 example handle |   Input         |
| file_info  | MP4 file information |   Output         |

Return value

|    Return value    |    Description    |
|--------------|-----------|
|      0       |    Success    |
|     Nonzero      |    Failure    |

Requirements

- Header files: mp4_format.h
- Library: libmp4.a

Notes

- This API is the demuxer API, used when the MP4 instance created is a demuxer instance.

Example

mp4_demuxer under samples

Related topics

No

#### 2.5.7 kd_mp4_get_track_by_index

Description

Get track information according to the following

Syntax

int kd_mp4_get_track_by_index(KD_HANDLE mp4_handle, uint32_t index, k_mp4_track_info_s *mp4_track_info);

Parameters

|    Parameters    |    Description    |    Input/output    |
|------------|------------|----------------|
| mp4_handle | MP4 example handle|   Input          |
|   index    |   Underlined     |   Input          |
| mp4_track_info | Track Information | Output         |

Return value

|    Return value    |    Description    |
|--------------|------------|
|      0       |    Success     |
|     Nonzero      |    Failure     |

Requirements

- Header files: mp4_format.h
- Library: libmp4.a

Notes

- This API is the demuxer API, used when the MP4 instance created is a demuxer instance.

Example

mp4_demuxer under samples

Related topics

No

#### 2.5.8 kd_mp4_get_frame

Description

Get track code flow information

Syntax

int kd_mp4_get_frame(KD_HANDLE mp4_handle, k_mp4_frame_data_s *frame_data);

Parameters

|    Parameters    |    Description    |    Input/output    |
|------------|------------|----------------|
| mp4_handle |  MP4 example handle|    Input        |
| frame_data |  Code flow information   |    Output        |

Return value

|    Return value    |    Description    |
|--------------|-----------|
|      0       |   Success     |
|     Nonzero      |   Failure     |

Requirements

- Header files: mp4_format.h
- Library: libmp4.a

Notes

- This API is the demuxer API, used when the MP4 instance created is a demuxer instance.

Example

mp4_demuxer under samples

Related topics

No
