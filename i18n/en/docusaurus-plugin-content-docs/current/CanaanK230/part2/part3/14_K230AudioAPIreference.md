---
sidebar_position: 14
---

# K230 audio API

## 1. Overview {#1-概述}

### 1.1. Overview {#11-概述}

Audio module includes audio input ai, audio output ao, audio encoding aenc, audio decoding adec four submodules and support for built-in analog audio codec. Audio input module includes i2s and pdm audio interfaces, with pdma memory copy, support digital microphone (DSP) and digital audio output (DAC).pdm/i2sI'm not sure what I'm talking about, but it's just that I'm not sure what I'm doing. It's a built-in simulation of audio codec. Support for voice quality enhancement (VQE) processing of audio data: 3A (AEC echo elimination, ANR noise reduction, AGC automatic gain). Audio output modules support i2s audio interfaces, copy memory in conjunction with pdma, and allow external access to data horns or simulate audio codec as sound output. The audio encoding and decoder module temporarily supports the sound decoding function in G711 format, as well as the registration of external decodors.

The audio module is divided into several submodules, and the data streams are transmitted between the modules in a low-couple way, which is sufficient for the multimedia business under MAIX3. The following figure shows the audio module's use in voice intercom business scenario. The audio data captured by the audio input module is encoded by the audio encoding module and sent to the remote end via the network, and the audio encoding data obtained from the remote end is decoded by the audio decoding module and played by the audio output module.

![img](../../../../../../../docs/CanaanK230/part2/part3/images/b96e2ea6fe9536e76af33afe46b2069e.png)

### 1.2 Functional description {#12-功能描述}

#### 1.2.1 Audio input {#121-音频输入}

Audio input module (AI) mainly realizes the configuration and enable audio input device, obtaining audio frame data, etc. functions.

The audio input module supports I2S and PDMS protocol interfaces. i2S supports simultaneous recording of up to 2 channels of dual audio, and PDMS supports simultaneous recording of up to 8 channels of single audio.

- I2S audio interface

  1. Data sampling rate support8kHz/12kHz/16kHz/24kHz/32kHz/44.1kHz/48kHz/96kHz/192kHzSample accuracy support16/24/32bit。

  1. Supports 2 sets of configurable IO for input/output of I2S audio data, supporting full dual mode.

- pdm audio interface

  1. Supports PDM audio input, 1bit bit width, sampling clock frequency 1000 MHz0.256MHz/0.384MHz/0.512MHz/0.768MHz/1.024MHz/1.4112MHz/1.536MHz/2.048MHz/2.8224MHz/3.072MHz/4.096MHz/5.6448MHz/6.144MHz/12.288MHz/24.576MHzThe input PCM audio sample rate is8kHz/12kHz/16kHz/24kHz/32kHz/44.1kHz/48kHz/96kHz/192kHzSample accuracy support16/24/32bit.

  1. Supports 128, 64 and 32x over sampling.

  1. Supports 1-4 IO for input PDM audio data.

  1. Input support can be configured 1-8 PDM audio channels, support PDM left and right mono channel mode and bichannel mode, each IO audio channel mode unified, PDM bichannel mode up to 4 IO

  1. The channel sequence of the enablement is small to large and continuous, and does not support random enablement of channels

#### 1.2.2 Audio output {#122-音频输出}

Audio output (AO) mainly realizes the functions of enabling audio output devices, sending audio frames to the output channel.

Audio output module supports I2s protocol interface. i2s supports simultaneous output of up to 2 channels of dual audio.

- i2s audio interface

  1. Data sampling rate support8kHz/12kHz/16kHz/24kHz/32kHz/44.1kHz/48kHz/96kHz/192kHzSample accuracy16/24/32bit。

  1. Supports 2 sets of configurable IO for input/output of I2S audio data, supporting full dual mode.

#### 1.2.3 Audio links {#123-音频链路}

- Audio codec receives signal from analog microphone, converted to PCM data in I2S format, input to audio I2S; I2S output PCM data, through audio codec, turned to analog signal, this mode does not use digital IO, fixed use of I2S sdi0 and sdo0 interfaces.

- The I2S is connected directly to the digital microphone and PA on the chip. There are two interface sets available: sdi0, sdo0 and sdi1, sdo1.

- Outside-chip PDM microphone, input up to 8 PDM data to audio through 4 input data interfaces.

Available links include:

- 3 groups of pdm_in + 1 group of i2s_in + 2 groups of i2s out, of which 1 group of i2s_in can use the built-in audio codec or external

- 4 groups pdm_in + 2 groups i2s out

- 2 groups i2s_in + 2 groups pdm_in + 2 groups i2s out

Audio related functions can be tested using the built-in codec or external devices (audio subboards). Using the built-in codec, one set of I2S audio inputs and outputs and audio codec related functions can be tested, and using the audio subboards, two sets of i2s audio inputs and outputs and four sets of pdm audio inputs can be tested.

![img](../../../../../../../docs/CanaanK230/part2/part3/images/b76dc39c5256a09c53be0e7572c2f587.png)

#### 1.2.4 Sound quality improvements {#124-声音质量增强}

The audio module supports sound quality enhancement processing of audio data, and achieves audio 3A function. Currently supported sampling accuracy is 16bit, and supported sample rate is 16k.

## 2. API references {#2-api-参考}

### 2.1 Audio input {#21-音频输入}

The function module provides the following APIs:

- [kd_mpi_ai_set_pub_attr](#211-kd_mpi_ai_set_pub_attr)
- [kd_mpi_ai_get_pub_attr](#212-kd_mpi_ai_get_pub_attr)
- [kd_mpi_ai_enable](#213-kd_mpi_ai_enable)
- [kd_mpi_ai_disable](#214-kd_mpi_ai_disable)
- [kd_mpi_ai_enable_chn](#215-kd_mpi_ai_enable_chn)
- [kd_mpi_ai_disable_chn](#215-kd_mpi_ai_enable_chn)
- [kd_mpi_ai_get_frame](#217-kd_mpi_ai_get_frame)
- [kd_mpi_ai_release_frame](#218-kd_mpi_ai_release_frame)
- [kd_mpi_ai_set_vqe_attr](#219-kd_mpi_ai_set_vqe_attr)
- [kd_mpi_ai_get_vqe_attr](#2110-kd_mpi_ai_get_vqe_attr)

#### 2.1.1 kd_mpi_ai_set_pub_attr

Description

Set AI device properties.

Syntax

k_s32 kd_mpi_ai_set_pub_attr([k_audio_dev](#312-k_audio_dev) ai_dev, const [k_aio_dev_attr](#3112-k_aio_dev_attr) \*attr);

Parameters

| Parameter name | Description              | Input/output |
|----------|-------------------|-----------|
| ai_dev   | Audio device number.      | Input      |
| attr     | AI device attribute indicator.  | Input      |

Return value

| Return value | Description                 |
|--------|----------------------|
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

Requirements

- Header files: mpi_ai_api.h
- Library: libai.a

Notes

No

Example

```c
k_aio_dev_attr aio_dev_attr;
aio_dev_attr.audio_type = KD_AUDIO_INPUT_TYPE_I2S;
aio_dev_attr.kd_audio_attr.i2s_attr.sample_rate = 44100;
aio_dev_attr.kd_audio_attr.i2s_attr.bit_width = KD_AUDIO_BIT_WIDTH_16
aio_dev_attr.kd_audio_attr.i2s_attr.chn_cnt = 2;
aio_dev_attr.kd_audio_attr.i2s_attr.i2s_mode = K_STANDARD_MODE;
aio_dev_attr.kd_audio_attr.i2s_attr.frame_num = 25;
aio_dev_attr.kd_audio_attr.i2s_attr.point_num_per_frame = 44100/25;
aio_dev_attr.kd_audio_attr.i2s_attr.i2s_type = K_AIO_I2STYPE_INNERCODEC;
if (K_SUCCESS != kd_mpi_ai_set_pub_attr(0, &aio_dev_attr))
{
printf("kd_mpi_ai_set_pub_attr failed\n");
return K_FAILED;
}
if (K_SUCCESS != kd_mpi_ai_enable(0))
{
printf("kd_mpi_ai_set_pub_attr failed\n");
return K_FAILED;
}
if (K_SUCCESS != kd_mpi_ai_enable_chn(0, 0))
{
printf("kd_mpi_ai_set_pub_attr failed\n");
return K_FAILED;
}
```

#### 2.1.2 kd_mpi_ai_get_pub_attr

Description

Get AI device properties.

Syntax

k_s32 kd_mpi_ai_get_pub_attr([k_audio_dev](#312-k_audio_dev) ai_dev, [k_aio_dev_attr](#3112-k_aio_dev_attr) \*attr);

Parameters

| Parameter name | Description             | Input/output |
|----------|------------------|-----------|
| ai_dev   | Audio device number.     | Input      |
| attr     | AI device attribute indicator. | Output      |

Return value

| Return value | Description                 |
|--------|----------------------|
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

Requirements

- Header files: mpi_ai_api.h
- Library: libai.a

#### 2.1.3 kd_mpi_ai_enable

Description

Enable AI equipment.

Syntax

k_s32 kd_mpi_ai_enable([k_audio_dev](#312-k_audio_dev) ai_dev);

Parameters

| Parameter name | Description          | Input/output |
|----------|---------------|-----------|
| ai_dev   | Audio device number.  | Input      |

Return value

| Return value | Description                 |
|--------|----------------------|
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

Requirements

- Header files: mpi_ai_api.h
- Library: libai.a

#### 2.1.4 kd_mpi_ai_disable

Description

Disable ai devices.

Syntax

k_s32 kd_mpi_ai_disable([k_audio_dev](#312-k_audio_dev) ai_dev);

Parameters

| Parameter name | Description          | Input/output |
|----------|---------------|-----------|
| ai_dev   | Audio device number.  | Input      |

Return value

| Return value | Description                 |
|--------|----------------------|
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

Requirements

- Header files: mpi_ai_api.h
- Library: libai.a

#### 2.1.5 kd_mpi_ai_enable_chn

Description

Enable ai channel.

Syntax

k_s32 kd_mpi_ai_enable_chn([k_audio_dev](#312-k_audio_dev) ai_dev,[k_ai_chn](#313-k_ai_chn) ai_chn);

Parameters

| Parameter name | Description          | Input/output |
|----------|---------------|-----------|
| ai_dev   | Audio device number.  | Input      |
| ai_chn   | Audio channel number.  | Input      |

Return value

| Return value | Description                 |
|--------|----------------------|
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

Requirements

- Header files: mpi_ai_api.h
- Library: libai.a

#### 2.1.6 kd_mpi_ai_disable_chn

Description

Disable ai channel.

Syntax

k_s32 kd_mpi_ai_disable_chn([k_audio_dev](#312-k_audio_dev) ai_dev,[k_ai_chn](#313-k_ai_chn) ai_chn);

Parameters

| Parameter name | Description          | Input/output |
|----------|---------------|-----------|
| ai_dev   | Audio device number.  | Input      |
| ai_chn   | Audio channel number.  | Input      |

Return value

| Return value | Description                 |
|--------|----------------------|
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

Requirements

- Header files: mpi_ai_api.h
- Library: libai.a

#### 2.1.7 kd_mpi_ai_get_frame

Description

Get audio frames.

Syntax

k_s32 kd_mpi_ai_get_frame([k_audio_dev](#312-k_audio_dev) ai_dev,[k_ai_chn](#313-k_ai_chn) ai_chn,[k_audio_frame](#3114-k_audio_frame)\*frame, k_u32 milli_sec);

Parameters

| Parameter name  | Description                                                                                                                                        | Input/output |
|-----------|---------------------------------------------------------------------------------------------------------------------------------------------|-----------|
| ai_dev    | Audio device number.                                                                                                                                | Input      |
| ai_chn    | Audio channel number.                                                                                                                                | Input      |
| frame     | Audio frame data.                                                                                                                                | Output      |
| milli_sec | Timeout for data retrieval. -1 indicates block mode, waiting for no data; 0 indicates non-block mode, returning errors when no data is returned; &#62;0 indicates block milli_sec milliseconds, returning errors when timeout is returned.  | Input      |

Return value

| Return value | Description                 |
|--------|----------------------|
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

Requirements

- Header files: mpi_ai_api.h
- Library: libai.a

Notes

- The value of milli_sec must be greater than or equal to -1, which means that data is obtained in block mode when -1 is reached, and in non-block mode when 0 is reached.

Block mode acquires data, and if greater than 0, block milli_sec milliseconds, no data is returned, timeout and error.

- Before obtaining audio frame data, the corresponding AI channel must be enabled.

Example

```c
k_audio_frame audio_frame;
while(true)
{
//get frame
if (K_SUCCESS != kd_mpi_ai_get_frame(dev_num, channel, &audio_frame, 1000))
{
printf("=========kd_mpi_ai_get_frame timeout\n");
continue ;
}
//process frame
process_frame(&audio_frame);
//release frame
kd_mpi_ai_release_frame(dev_num, channel, &audio_frame);
}
```

#### 2.1.8 kd_mpi_ai_release_frame

Description

Release audio frames.

Syntax

k_s32 kd_mpi_ai_release_frame([k_audio_dev](#312-k_audio_dev) ai_dev,[k_ai_chn](#313-k_ai_chn) ai_chn,const [k_audio_frame](#3114-k_audio_frame) &#42;frame);

| Parameter name | Description          | Input/output |
|----------|---------------|-----------|
| ai_dev   | Audio device number.  | Input      |
| ai_chn   | Audio channel number.  | Input      |
| frame    | Audio frame data.  | Input      |

Return value

| Return value | Description                 |
|--------|----------------------|
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

Requirements

- Header files: mpi_ai_api.h
- Library: libai.a

#### 2.1.9 kd_mpi_ai_set_vqe_attr

Description

Set AI's sound quality enhancement function related properties.

Syntax

k_s32 kd_mpi_ai_set_vqe_attr([k_audio_dev](#312-k_audio_dev) ai_dev, [k_ai_chn](#313-k_ai_chn) ai_chn, const k_bool \*vqe_enable);

Parameters

| Parameter name   | Description                                                      | Input/output |
|------------|-----------------------------------------------------------|-----------|
| ai_dev     | Audio device number.                                              | Input      |
| ai_chn     | Audio channel number.                                              | Input      |
| vqe_enable | The audio quality enhancement enable marker bit. K_TRUE: enable. K_FALSE: not enable. | Input      |

Return value

| Return value | Description                 |
|--------|----------------------|
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

Requirements

- Header files: mpi_ai_api.h

Library: libai.a

Notes

The currently supported sampling accuracy is 16bit and the support sampling rates are 8k and 16k.

#### 2.1.10 kd_mpi_ai_get_vqe_attr

Description

Get AI's sound quality enhancement features related properties.

Syntax

k_s32 kd_mpi_ai_get_vqe_attr([k_audio_dev](#312-k_audio_dev) ai_dev, [k_ai_chn](#313-k_ai_chn) ai_chn, k_bool \*vqe_enable);

Parameters

| Parameter name   | Description                                                          | Input/output |
|------------|---------------------------------------------------------------|-----------|
| ai_dev     | Audio device number.                                                  | Input      |
| ai_chn     | Audio channel number.                                                  | Input      |
| vqe_enable | Sound quality enhancement enables the marker pointer. K_TRUE: enables. K_FALSE: does not enable. | Output      |

Return value

| Return value | Description                 |
|--------|----------------------|
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

Requirements

- Header files: mpi_ai_api.h
- Library: libai.a

### 2.2 Audio output {#22-音频输出}

The function module provides the following APIs:

- [kd_mpi_ao_set_pub_attr](#221-kd_mpi_ao_set_pub_attr)
- [kd_mpi_ao_get_pub_attr](#212-kd_mpi_ai_get_pub_attr)
- [kd_mpi_ao_enable](#223-kd_mpi_ao_enable)
- [kd_mpi_ao_disable](#224-kd_mpi_ao_disable)
- [kd_mpi_ao_enable_chn](#225-kd_mpi_ao_enable_chn)
- [kd_mpi_ao_disable_chn](#226-kd_mpi_ao_disable_chn)
- [kd_mpi_ao_send_frame](#227-kd_mpi_ao_send_frame)

#### 2.2.1 kd_mpi_ao_set_pub_attr

Description

Sets the AO device properties.

Syntax

k_s32 kd_mpi_ao_set_pub_attr([k_audio_dev](#312-k_audio_dev) ao_dev, const [k_aio_dev_attr](#3112-k_aio_dev_attr) *attr);

Parameters

| Parameter name | Description              | Input/output |
|----------|-------------------|-----------|
| ao_dev   | Audio device number.      | Input      |
| attr     | AO device property pointer.  | Input      |

Return value

| Return value | Description                 |
|--------|----------------------|
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

Requirements

- Header files: mpi_ao_api.h
- Library: libao.a

Notes

No

Example

```c
k_aio_dev_attr ao_dev_attr;
ao_dev_attr.audio_type = KD_AUDIO_OUTPUT_TYPE_I2S;
ao_dev_attr.kd_audio_attr.i2s_attr.sample_rate = 48000;
ao_dev_attr.kd_audio_attr.i2s_attr.bit_width = KD_AUDIO_BIT_WIDTH_24;
ao_dev_attr.kd_audio_attr.i2s_attr.chn_cnt = 2;
ao_dev_attr.kd_audio_attr.i2s_attr.i2s_mode = K_RIGHT_JUSTIFYING_MODE;
ao_dev_attr.kd_audio_attr.i2s_attr.frame_num = 15;
ao_dev_attr.kd_audio_attr.i2s_attr.point_num_per_frame = 48000/25;
ao_dev_attr.kd_audio_attr.i2s_attr.i2s_type = K_AIO_I2STYPE_EXTERN;
if (K_SUCCESS != kd_mpi_ao_set_pub_attr(0, &ao_dev_attr))
{
printf("kd_mpi_ao_set_pub_attr failed\n");
return K_FAILED;
}

if (K_SUCCESS != kd_mpi_ai_enable(0))
{
printf("kd_mpi_ai_enable failed\n");
return K_FAILED;
}

if (K_SUCCESS != kd_mpi_ai_enable_chn(0,1))
{
printf("kd_mpi_ai_enable_chn failed\n");
return K_FAILED;
}
```

#### 2.2.2 kd_mpi_ao_get_pub_attr

Description

Gets the AO device properties.

Syntax

k_s32 kd_mpi_ao_get_pub_attr([k_audio_dev](#312-k_audio_dev) ao_dev, [k_aio_dev_attr](#3112-k_aio_dev_attr) *attr);

Parameters

| Parameter name | Description             | Input/output |
|----------|------------------|-----------|
| ao_dev   | Audio device number.     | Input      |
| attr     | AO device property pointer. | Output      |

Return value

| Return value | Description                 |
|--------|----------------------|
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

Requirements

- Header files: mpi_ao_api.h
- Library: libao.a

#### 2.2.3 kd_mpi_ao_enable

Description

Enable ao equipment.

Syntax

k_s32 kd_mpi_ao_enable([k_audio_dev](#312-k_audio_dev) ao_dev);

Parameters

| Parameter name | Description          | Input/output |
|----------|---------------|-----------|
| ao_dev   | Audio device number.  | Input      |

Return value

| Return value | Description                 |
|--------|----------------------|
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

Requirements

- Header files: mpi_ao_api.h
- Library: libao.a

#### 2.2.4 kd_mpi_ao_disable

Description

Disable the ao device.

Syntax

k_s32 kd_mpi_ao_disable([k_audio_dev](#312-k_audio_dev) ao_dev);

Parameters

| Parameter name | Description          | Input/output |
|----------|---------------|-----------|
| ao_dev   | Audio device number.  | Input      |

Return value

| Return value | Description                 |
|--------|----------------------|
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

Requirements

- Header files: mpi_ao_api.h
- Library: libao.a

#### 2.2.5 kd_mpi_ao_enable_chn

Description

It's a good thing.

Syntax

k_s32 kd_mpi_ao_enable_chn([k_audio_dev](#312-k_audio_dev) ao_dev,[k_ao_chn](#314-k_ao_chn) ao_chn);

Parameters

| Parameter name | Description          | Input/output |
|----------|---------------|-----------|
| ao_dev   | Audio device number.  | Input      |
| ao_chn   | Audio channel number.  | Input      |

Return value

| Return value | Description                 |
|--------|----------------------|
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

Requirements

- Header files: mpi_ao_api.h
- Library: libao.a

#### 2.2.6 kd_mpi_ao_disable_chn

Description

Disable ao channel.

Syntax

k_s32 kd_mpi_ao_disable_chn([k_audio_dev](#312-k_audio_dev) ao_dev,[k_ao_chn](#314-k_ao_chn) ao_chn);

Parameters

| Parameter name | Description          | Input/output |
|----------|---------------|-----------|
| ao_dev   | Audio device number.  | Input      |
| ao_chn   | Audio channel number.  | Input      |

Return value

| Return value | Description                 |
|--------|----------------------|
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

Requirements

- Header files: mpi_ao_api.h
- Library: libao.a

#### 2.2.7 kd_mpi_ao_send_frame

Description

Sends the ao frame data.

Syntax

k_s32 kd_mpi_ao_send_frame

([k_audio_dev](#312-k_audio_dev) ao_dev,[k_ao_chn](#314-k_ao_chn) ao_chn,const [k_audio_frame](#3114-k_audio_frame)*frame,k_s32 milli_sec);

Parameters

| Parameter name  | Description                                                                                                                                        | Input/output |
|-----------|---------------------------------------------------------------------------------------------------------------------------------------------|-----------|
| ao_dev    | Audio device number.                                                                                                                                | Input      |
| ao_chn    | Audio channel number.                                                                                                                                | Input      |
| frame     | Audio frame data pointer.                                                                                                                            | Input      |
| milli_sec | Timeout for sending data. -1 indicates block mode, waiting for no data; 0 indicates non-block mode, returning errors when no data is sent; &#62;0 indicates block milli_sec milliseconds, returning errors when timeout is reached.  | Input      |

Return value

| Return value | Description                 |
|--------|----------------------|
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

Requirements

- Header files: mpi_ai_api.h
- Library: libai.a

Notes

- The value of milli_sec must be greater than or equal to -1, which means that data is obtained in block mode when -1 is reached, and in non-block mode when 0 is reached.

Block mode acquires data, and if greater than 0, block milli_sec milliseconds, no data is returned, timeout and error.

- Before sending audio frame data, the corresponding AO channel must be enabled.

Example

```c
k_audio_frame audio_frame;
k_s32 ret = 0;
while (true)
{
//get ai frame
ret = kd_mpi_ai_get_frame(0, 0, &audio_frame, 1000);
if (K_SUCCESS != ret)
{
printf("=========kd_mpi_ai_get_frame timeout\n");
continue ;
}
//send ai frame to ao
ret = kd_mpi_ao_send_frame(0, 1, &audio_frame, 0);
if (K_SUCCESS != ret)
{
printf("=======kd_mpi_ao_send_frame failed\n");
}
//release ai frame
kd_mpi_ai_release_frame(0, 0, &audio_frame);
}
```

### 2.3 Audio encoding {#23-音频编码}

Audio encoding mainly realizes the functions of creating encoding channels, sending audio frame encoding and obtaining encoding streams. Audio encoding part, providedg711a/uThe encoding, for the time being, only supports 16bit sampling accuracy.

The function module provides the following APIs:

- [kd_mpi_aenc_register_encoder](#231-kd_mpi_aenc_register_encoder): Register encoder.
- [kd_mpi_aenc_unregister_encoder](#232-kd_mpi_aenc_unregister_encoder): Cancellation of encoders.
- [kd_mpi_aenc_create_chn](#233-kd_mpi_aenc_create_chn) Create a coded channel
- [kd_mpi_aenc_destroy_chn](#234-kd_mpi_aenc_destroy_chn): Destroy the code channel
- [kd_mpi_aenc_send_frame](#235-kd_mpi_aenc_send_frame): Send audio encoded audio frames
- [kd_mpi_aenc_get_stream](#236-kd_mpi_aenc_get_stream): Get audio encoding stream
- [kd_mpi_aenc_release_stream](#237-kd_mpi_aenc_release_stream): Release audio encoding stream

#### 2.3.1 kd_mpi_aenc_register_encoder

- Description

Register the encoder.

- Syntax

k_s32 kd_mpi_aenc_register_encoder(k_s32 \*handle, const [k_aenc_encoder](#322-k_aenc_encoder) \*encoder);

- Parameters

| **Parameter name** | **Description**           | **Input/output** |
|--------------|--------------------|---------------|
| handle       | Registered handle.         | Output          |
| encoder      | The encoder property structure. | Input          |

- Description

User registers an encoder to the AENC module by passing the encoder property structure and returns the registration statement

The handle, the user can finally cancel the encoder by registering the handle.

AENC module can register up to 20 encoders and is self-registered G711.a, G711.u

Two encoders.

The same encoding protocol does not allow duplicate registration of encoders, for example, if a G711 encoder is registered, it is not allowed to register another encoder.

Externally re-register a G711 encoder

- Return value

| Return value | Description                 |
|--------|----------------------|
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

Requirements

- Header files: mpi_aenc_api.h
- Library: libaenc.a

#### 2.3.2 kd_mpi_aenc_unregister_encoder

- Description

Cancel the encoder.

- Syntax

k_s32 kd_mpi_aenc_unregister_encoder(k_s32 handle);

- Parameters

| **Parameter name** | **Description**    | **Input/output** |
|--------------|-------------|---------------|
| handle       | Cancel handle.  | Input          |

- Return value

| Return value | Description                 |
|--------|----------------------|
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

Requirements

- Header files: mpi_aenc_api.h
- Library: libaenc.a

#### 2.3.3 kd_mpi_aenc_create_chn

- Description

Create audio encoding channels.

- Syntax

k_s32 kd_mpi_aenc_create_chn([k_aenc_chn](#326-k_aenc_chn) aenc_chn, const [k_aenc_chn_attr](#323-k_aenc_chn_attr) \*attr);

| **Parameter name** | **Description**                                                           | **Input/output** |
|--------------|--------------------------------------------------------------------|---------------|
| aenc_chn     | Channel number. Range: &#91;0, 1, 2, 3, 4, 5, 6&#93; [AENC_MAX_CHN_NUM](#324-aenc_max_chn_nums))。  | Input          |
| attr         | Audio encoding channel attribute pointer.                                             | Input          |

- Description

The buffer size in frames, with a range of &#91;2, [K_MAX_AUDIO_FRAME_NUM](#315-k_max_audio_frame_num), it is suggested that the configuration should be 10 or more, and a too small buffer configuration may result in anomalies such as drop frames. Each encoded channel will configure the queue size according to the buffer size for cache coding frame data.

- Return value

| Return value | Description                 |
|--------|----------------------|
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

Requirements

- Header files: mpi_aenc_api.h
- Library: libaenc.a

#### 2.3.4 kd_mpi_aenc_destroy_chn

- Description

Destroy audio encoding channels.

- Syntax

k_s32 kd_mpi_aenc_destroy_chn([k_aenc_chn](#326-k_aenc_chn) aenc_chn);

| **Parameter name** | **Description**                                                           | **Input/output** |
|--------------|--------------------------------------------------------------------|---------------|
| aenc_chn     | Channel number. Range: &#91;0, 1, 2, 3, 4, 5, 6&#93; [AENC_MAX_CHN_NUM](#324-aenc_max_chn_nums))。  | Input          |

- Description

No

- Return value

| Return value | Description                 |
|--------|----------------------|
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

Requirements

- Header files: mpi_aenc_api.h
- Library: libaenc.a

#### 2.3.5 kd_mpi_aenc_send_frame

- Description

Sends audio encoding frames.

- Syntax

k_s32 kd_mpi_aenc_send_frame([k_aenc_chn](#326-k_aenc_chn) aenc_chn,const [k_audio_frame](#3114-k_audio_frame) \*frame);

- Parameters

| **Parameter name** | **Description**                                          | **Input/output** |
|--------------|---------------------------------------------------|---------------|
| aenc_chn     | Channel number. Range: &#91;0, AENC_MAX_CHN_NUM). | Input          |
| frame        | Audio frame structure pointer.                                | Input          |

- Description

The audio encoding send stream is a non-blocking interface, and if the audio stream cache is full, it fails to return directly. This interface is used for user-active sending of audio frames for encoding, and if the AENC channel has been bound to AI via the system binding interface, it is not necessary or recommended to set this interface. When calling this interface to send audio encoding audio frames, the corresponding encoding channel must be created first.

- Return value

| Return value | Description                 |
|--------|----------------------|
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

Requirements

- Header files: mpi_aenc_api.h
- Library: libaenc.a

#### 2.3.6 kd_mpi_aenc_get_stream

- Description

Get audio encoding streams.

- Syntax

k_s32 kd_mpi_aenc_get_stream([k_aenc_chn](#326-k_aenc_chn) aenc_chn, [k_audio_stream](#327-k_audio_stream) \*stream, k_s32 milli_sec);

- Parameters

| **Parameter name** | **Description**                                                                                                                                          | **Input/output** |
|--------------|---------------------------------------------------------------------------------------------------------------------------------------------------|---------------|
| aenc_chn     | Channel number. Range: &#91;0, AENC_MAX_CHN_NUM&#93;.                                                                                                       | Input          |
| stream       | The audio stream is obtained.                                                                                                                                  | Output          |
| milli_sec    | Timeout for data retrieval -1 indicates block mode, waiting for no data; 0 indicates non-block mode, returning errors when no data is returned; &#92;&#62;0 indicates block s32MilliSec milliseconds, returning errors when timeout is returned.  | Input          |

- Description

The channel must be created before the code stream can be accessed, otherwise the direct return fails, if the code stream is lost during the process of attainment.

The channel will be destroyed and return to failure immediately.

s32MilliSec must be greater than or equal to -1, which is used to obtain data in block mode when -1 is equal to 0, and in block mode when 0 is equal to 1.

Data is obtained in non-blocking mode, blocking s32MilliSec milliseconds after 0 if greater than 0, returning hyper if no data

The error is not reported.

- Return value

| Return value | Description                 |
|--------|----------------------|
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

Requirements

- Header files: mpi_aenc_api.h
- Library: libaenc.a

#### 2.3.7 kd_mpi_aenc_release_stream

- Description

Release audio encoding streams.

- Syntax

k_s32 kd_mpi_aenc_release_stream([k_aenc_chn](#326-k_aenc_chn) aenc_chn, const [k_audio_stream](#327-k_audio_stream) \*stream);

- Parameters

| **Parameter name** | **Description**                                     | **Input/output** |
|--------------|----------------------------------------------|---------------|
| aenc_chn     | Channel number. Range: &#91;0, AENC_MAX_CHN_NUM&#93;.  | Input          |
| stream       | The audio stream is obtained.                             | Output          |

- Description

No

- Return value

| Return value | Description                 |
|--------|----------------------|
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

Requirements

- Header files: mpi_aenc_api.h
- Library: libaenc.a

### 2.4 Audio decoding {#24-音频解码}

Audio decoding mainly realizes decoding channel, sending audio code stream decoding and obtaining after decoding audio frame functions.

Audio codec component, providedg711a/uDecode, temporarily supporting 16bit sampling accuracy.

The function module provides the following APIs:

- [kd_mpi_adec_register_decoder](#241-kd_mpi_adec_register_decoder): Register Decoder
- [kd_mpi_adec_unregister_decoder](#242-kd_mpi_adec_unregister_decoder): Cancellation of decoder
- [kd_mpi_adec_create_chn](#243-kd_mpi_adec_create_chn) Create an audio decoder channel
- [kd_mpi_adec_destroy_chn](#244-kd_mpi_adec_destroy_chn): Destruction of audio decoding channels
- [kd_mpi_adec_send_stream](#245-kd_mpi_adec_send_stream): Send audio stream to audio decoding channel
- [kd_mpi_adec_clr_chn_buf](#246-kd_mpi_adec_clr_chn_buf) Clears the current audio data cache in the ADEC channel.
- [kd_mpi_adec_get_frame](#247-kd_mpi_adec_get_frame): Get audio decoding frame data
- [kd_mpi_adec_release_frame](#248-kd_mpi_adec_release_frame): Release audio decoding frame data

#### 2.4.1 kd_mpi_adec_register_decoder

- Description

Register the decoder.

- Syntax

k_s32 kd_mpi_adec_register_decoder(k_s32 \*handle, const [k_adec_decoder](#329-k_adec_decoder) \*decoder);

- Parameters

| **Parameter name** | **Description**           | **Input/output** |
|--------------|--------------------|---------------|
| handle       | Registered handle.         | Output          |
| decoder      | The decoder attribute structure. | Input          |

- Description

The user registers a decoder to the ADEC module by passing it through the decoder property tree and returning to the registration handle, where the user can finally cancel the decoder by using the registration handle. The ADEC module can register up to 20 decoders, and has registered two decoders, G711a and G711u. The same decoding protocol does not allow for multiple registrations of decoders, for example, if a G711 decoder is registered, no additional G711 decoder can be registered.

- Return value

| Return value | Description                 |
|--------|----------------------|
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

Requirements

Header files: mpi_adec_api.h

Library: libadec.a

#### 2.4.2 kd_mpi_adec_unregister_decoder

- Description

Cancel the decoder.

- Syntax

k_s32 kd_mpi_adec_unregister_decoder(k_s32 handle);

- Parameters

| **Parameter name** | **Description**    | **Input/output** |
|--------------|-------------|---------------|
| handle       | Cancel handle.  | Input          |

- Return value

| Return value | Description                 |
|--------|----------------------|
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

- Requirements
- Header files: mpi_adec_api.h
- Library: libadec.a

#### 2.4.3 kd_mpi_adec_create_chn

- Description

Create audio decoding channels.

- Syntax

k_s32 kd_mpi_adec_create_chn([k_adec_chn](#3212-k_adec_chn) adec_chn, const [k_adec_chn_attr](#328-k_adec_chn_attr) \*attr);

- Parameters

| **Parameter name** | **Description**                                                            | **Input/output** |
|--------------|---------------------------------------------------------------------|---------------|
| adec_chn     | Channel number. Range: &#91;0, [ADEC_MAX_CHN_NUM](#3211-adec_max_chn_nums))。  | Input          |
| attr         | Channel property pointer.                                                      | Input          |

- Description

The protocol type specifies the decoding protocol for the channel, currently supporting G711. Some attributes of audio decoding must match the output device attributes, such as sample rate, frame length (number of sample points per frame), etc. [K_MAX_AUDIO_FRAME_NUM](#315-k_max_audio_frame_num), it is proposed to be configured at 10 or more, and a too small buffer configuration may cause anomalies such as frame-discards. This interface will only be used before the channel is created (or destroyed) and, if the channel has been created, the return channel will have been created.

- Return value

| Return value | Description                 |
|--------|----------------------|
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

Requirements

Header files: mpi_adec_api.h

Library: libadec.a

#### 2.4.4 kd_mpi_adec_destroy_chn

- Description

Destroy audio decoding channels.

- Syntax

k_s32 kd_mpi_adec_destroy_chn([k_adec_chn](#3212-k_adec_chn) adec_chn);

- Parameters

| **Parameter name** | **Description**                                                           | **Input/output** |
|--------------|--------------------------------------------------------------------|---------------|
| adec_chn     | Channel number. Range: &#91;0, 1, 2, 3, 4, 5, 6&#93; [ADEC_MAX_CHN_NUM](#3211-adec_max_chn_nums))。  | Input          |

- Description

No

- Return value

| Return value | Description                 |
|--------|----------------------|
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

- Requirements
- Header files: mpi_adec_api.h
- Library: libadec.a

#### 2.4.5 kd_mpi_adec_send_stream

- Description

Sends the audio stream to the audio decoding channel.

- Syntax

k_s32 kd_mpi_adec_send_stream(k_adec_chn adec_chn,const k_audio_stream \*stream,k_bool block);

- Parameters

| **Parameter name** | **Description**                                         | **Input/output** |
|--------------|--------------------------------------------------|---------------|
| adec_chn     | Channel number. Range: &#91;0, [ADEC_MAX_CHN_NUM](#3211-adec_max_chn_nums))。      | Input          |
| stream       | Audio Codec Stream.                                       | Input          |
| block        | Blocking identifier. HI_TRUE: blocked. HI_FALSE: not blocked.  | Input          |

- Description

When sending data, it must be ensured that the channel has been created or that it has failed to return directly, or that destruction of the channel will fail if it is done immediately. Supporting blocking or non-obstruction means transmitting the stream. When a blockage sends the stream, if the Buffer frame used to cache decode the interface is full, the access will be blocked until the decoded audio frame data is removed or the ADEC channel destroyed.

- Return value

| Return value | Description                 |
|--------|----------------------|
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

- Requirements

Header files: mpi_adec_api.h

Library: libadec.a

#### 2.4.6 kd_mpi_adec_clr_chn_buf

- Description

Clears the current audio data cache in the ADEC channel.

- Syntax

k_s32 kd_mpi_adec_clr_chn_buf([k_adec_chn](#3212-k_adec_chn) adec_chn);

- Parameters

| **Parameter name** | **Description**                                                           | **Input/output** |
|--------------|--------------------------------------------------------------------|---------------|
| adec_chn     | Channel number. Range: &#91;0, 1, 2, 3, 4, 5, 6&#93; [ADEC_MAX_CHN_NUM](#3211-adec_max_chn_nums))。  | Input          |

- Description

The requested decoding channel has been created, and if the channel has not been created, the returned channel does not contain an error code.

- Return value

| Return value | Description                 |
|--------|----------------------|
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

- Requirements

Header files: mpi_adec_api.h

Library: libadec.a

#### 2.4.7 kd_mpi_adec_get_frame

- Description

Get audio decoding frame data.

- Syntax

k_s32 kd_mpi_adec_get_frame([k_adec_chn](#3212-k_adec_chn) adec_chn, [k_audio_frame](#3114-k_audio_frame) \*frame, k_s32 milli_sec);

- Parameters

| **Parameter name** | **Description**                 | **Input/output** |
|--------------|--------------------------|---------------|
| adec_chn     | Audio decoding channels.           | Input          |
| frame_info   | Audio frame data structure  Output   | Output          |
| block        | Whether obtained by blocking       | Input          |

- Return value

| Return value | Description                 |
|--------|----------------------|
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

- Requirements

Header files: mpi_adec_api.h

Library: libadec.a

#### 2.4.8 kd_mpi_adec_release_frame

- Description

Release the acquired audio decoding frame data.

- Syntax

k_s32 kd_mpi_adec_release_frame([k_adec_chn](#326-k_aenc_chn) adec_chn, const [k_audio_frame](#3114-k_audio_frame) \*frame);

- Parameters

| **Parameter name** | **Description**                 | **Input/output** |
|--------------|--------------------------|---------------|
| adec_chn     | Audio decoding channels.           | Input          |
| frame_info   | Audio frame data structure  Output   | Input          |

- Return value

| Return value | Description                 |
|--------|----------------------|
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

- Requirements

Header files: mpi_adec_api.h

Library: libadec.a

### 2.5 Built-in Audio Codec {#25-内置audio-codec}

The built-in audio codec mainly provides operation of hardware devices through ioctl. In the cmd provided by ioctl, some

The cmd user can use the default values when loading the module. The ioctl call implements read-write of the built-in Audio Codec register.

The current version of the audio codec control operations mainly include: adc digital and analog volume, dac digital / analog volume,adc/dacSilent control. Sample rate, sampling accuracy, i2s alignment mode are controlled by the user by calling the api interfaces ai and ao in the kernel (the kernel code automatically performs operations on codec hardware devices), no longer providing ioctl interface to control.

Built-in Audio Codec Standard Features cmd:

- [k_acodec_set_gain_micl](#251-k_acodec_set_gain_micl): Left audio channel input analog gain control
- [k_acodec_set_gain_micr](#252-k_acodec_set_gain_micr): Right channel input analog gain control
- [k_acodec_set_adcl_volume](#253-k_acodec_set_adcl_volume): Left audio channel input digital volume control
- [k_acodec_set_adcr_volume](#254-k_acodec_set_adcr_volume): Right audio channel input digital volume control
- [k_acodec_set_alc_gain_micl](#255-k_acodec_set_alc_gain_micl) Analog gain control for the alc left channel input
- [k_acodec_set_alc_gain_micr](#256-k_acodec_set_alc_gain_micr) Analog gain control for the alc right channel input
- [k_acodec_set_gain_hpoutl](#257-k_acodec_set_gain_hpoutl): Left channel output analog volume control
- [k_acodec_set_gain_hpoutr](#258-k_acodec_set_gain_hpoutr): Right channel output analog volume control
- [k_acodec_set_dacl_volume](#259-k_acodec_set_dacl_volume): Left channel output digital volume control
- [k_acodec_set_dacr_volume](#2510-k_acodec_set_dacr_volume): Right channel output digital volume control
- [k_acodec_set_micl_mute](#2511-k_acodec_set_micl_mute): Left channel input mute control
- [k_acodec_set_micr_mute](#2512-k_acodec_set_micr_mute): Right channel input mute control
- [k_acodec_set_dacl_mute](#2513-k_acodec_set_dacl_mute): Left channel output mute control
- [k_acodec_set_dacr_mute](#2514-k_acodec_set_dacr_mute): Right channel output mute control
- [k_acodec_get_gain_micl](#2515-k_acodec_get_gain_micl): Get analog gain value of left channel input
- [k_acodec_get_gain_micr](#2516-k_acodec_get_gain_micr): Get analog gain value of right channel input
- [k_acodec_get_adcl_volume](#2518-k_acodec_get_adcl_volume): Get left channel input digital volume value
- [k_acodec_get_adcr_volume](#2519-k_acodec_get_adcr_volume): Get right channel input digital volume value
- [k_acodec_get_alc_gain_micl](#255-k_acodec_get_alc_gain_micl): Get analog gain value of alc left channel input
- [k_acodec_get_alc_gain_micr](#256-k_acodec_get_alc_gain_micr): Get analog gain value of alc right channel input
- [k_acodec_get_gain_hpoutl](#257-k_acodec_get_gain_hpoutl): Get analog volume value of left channel output
- [k_acodec_get_gain_hpoutr](#258-k_acodec_get_gain_hpoutr): Get analog volume value of right channel output
- [k_acodec_get_dacl_volume](#259-k_acodec_get_dacl_volume): Get left channel output digital volume value
- [k_acodec_get_dacr_volume](#2510-k_acodec_get_dacr_volume): Get right channel output digital volume value
- [k_acodec_reset](#2510-k_acodec_reset) Volume reset

#### 2.5.1 k_acodec_set_gain_micl

- Description

Left channel analog gain control

- Syntax

int ioctl (int fd, k_acodec_set_gain_micl, k_u32 \*arg);

- Parameters

| **Parameter name**           | **Description**                  | **Input/output** |
| ---------------------- | ------------------------- | ------------- |
| fd                     | Audio codec device file descriptor | Input          |
| k_acodec_set_gain_micl | ioctl request number                   | Input          |
| arg                    | Unsigned integer pointer            | Input          |

- Return value

| Return value | Description                 |
|--------|----------------------|
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

- Requirements

Header files: k_acodec_comm.h

Library: libacodec.a

- Notes

Analog gain range is 0db, 6db, 20db, 30db.

#### 2.5.2 k_acodec_set_gain_micr

- Description

Analog gain control for right channel input

- Syntax

int ioctl (int fd, k_acodec_set_gain_micr, k_u32 \*arg);

- Parameters

| **Parameter name**           | **Description**                  | **Input/output** |
| ---------------------- | ------------------------- | ------------- |
| fd                     | Audio codec device file descriptor | Input          |
| k_acodec_set_gain_micr | ioctl request number                   | Input          |
| arg                    | Unsigned integer pointer            | Input          |

- Return value

| Return value | Description                 |
|--------|----------------------|
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

- Requirements

Header files: k_acodec_comm.h

Library: libacodec.a

- Notes

Analog gain range is 0db, 6db, 20db, 30db.

#### 2.5.3 k_acodec_set_adcl_volume

- Description

Digital gain control for left audio channel input.

- Syntax

int ioctl (int fd, k_acodec_set_adcl_volume, float \*arg);

- Parameters

| **Parameter name**             | **Description**                  | **Input/output** |
| ------------------------ | ------------------------- | ------------- |
| fd                       | Audio codec device file descriptor | Input          |
| k_acodec_set_adcl_volume | ioctl request number                   | Input          |
| arg                      | Floating-point pointer with symbol          | Input          |

- Return value

| Return value | Description                 |
|--------|----------------------|
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

- Requirements

Header files: k_acodec_comm.h

Library: libacodec.a

- Notes

Simulation gain range `[-97,30]` The higher the value, the higher the volume, incremental by 0.5db.

#### 2.5.4 k_acodec_set_adcr_volume

- Description

Right channel input digital gain control.

- Syntax

int ioctl (int fd, k_acodec_set_adcr_volume, float \*arg);

- Parameters

| **Parameter name**             | **Description**                  | **Input/output** |
| ------------------------ | ------------------------- | ------------- |
| fd                       | Audio codec device file descriptor | Input          |
| k_acodec_set_adcr_volume | ioctl request number                   | Input          |
| arg                      | Floating-point pointer with symbol          | Input          |

- Return value

| Return value | Description                 |
|--------|----------------------|
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

- Requirements

Header files: k_acodec_comm.h

Library: libacodec.a

- Notes

Simulation gain range `[-97,30]` The higher the value, the higher the volume, incremental by 0.5db.

#### 2.5.5 k_acodec_set_alc_gain_micl

- Description

Left channel alc input analog gain control.

- Syntax

int ioctl (int fd, k_acodec_set_alc_gain_micl, float \*arg);

- Parameters

| **Parameter name**               | **Description**                  | **Input/output** |
| -------------------------- | ------------------------- | ------------- |
| fd                         | Audio codec device file descriptor | Input          |
| k_acodec_set_alc_gain_micl | ioctl request number                   | Input          |
| arg                        | Floating-point pointer with symbol          | Input          |

- Return value

| Return value | Description                 |
|--------|----------------------|
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

- Requirements

Header files: k_acodec_comm.h

Library: libacodec.a

- Notes

Simulation gain range `[-18,28.5]` The higher the value, the higher the volume, incremental by 1.5db.

#### 2.5.6 k_acodec_set_alc_gain_micr

- Description

Right channel alc input analog gain control.

- Syntax

int ioctl (int fd, k_acodec_set_alc_gain_micr, float \*arg);

- Parameters

| **Parameter name**               | **Description**                  | **Input/output** |
| -------------------------- | ------------------------- | ------------- |
| fd                         | Audio codec device file descriptor | Input          |
| k_acodec_set_alc_gain_micr | ioctl request number                   | Input          |
| arg                        | Floating-point pointer with symbol          | Input          |

- Return value

| Return value | Description                 |
|--------|----------------------|
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

- Requirements

Header files: k_acodec_comm.h

Library: libacodec.a

- Notes

Simulation gain range `[-18,28.5]` The higher the value, the higher the volume, incremental by 1.5db.

#### 2.5.7 k_acodec_set_gain_hpoutl

- Description

Left channel output analog gain control.

- Syntax

int ioctl (int fd, k_acodec_set_gain_hpoutl, float \*arg);

- Parameters

| **Parameter name**             | **Description**                  | **Input/output** |
| ------------------------ | ------------------------- | ------------- |
| fd                       | Audio codec device file descriptor | Input          |
| k_acodec_set_gain_hpoutl | ioctl request number                   | Input          |
| arg                      | Floating-point pointer with symbol          | Input          |

- Return value

| Return value | Description                 |
|--------|----------------------|
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

- Requirements

Header files: k_acodec_comm.h

Library: libacodec.a

- Notes

Simulation gain range `[-39,6]` The higher the value, the higher the volume, incremental by 1.5db.

#### 2.5.8 k_acodec_set_gain_hpoutr

- Description

Analog gain control for the right audio channel output.

- Syntax

int ioctl (int fd, k_acodec_set_gain_hpoutr, float \*arg);

- Parameters

| **Parameter name**             | **Description**                  | **Input/output** |
| ------------------------ | ------------------------- | ------------- |
| fd                       | Audio codec device file descriptor | Input          |
| k_acodec_set_gain_hpoutr | ioctl request number                   | Input          |
| arg                      | Floating-point pointer with symbol          | Input          |

- Return value

| Return value | Description                 |
|--------|----------------------|
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

- Requirements

Header files: k_acodec_comm.h

Library: libacodec.a

- Notes

Simulation gain range `[-39,6]` The higher the value, the higher the volume, incremental by 1.5db.

#### 2.5.9 k_acodec_set_dacl_volume

- Description

Digital gain control for left audio channel output.

- Syntax

int ioctl (int fd, k_acodec_set_dacl_volume, float \*arg);

- Parameters

| **Parameter name**             | **Description**                  | **Input/output** |
| ------------------------ | ------------------------- | ------------- |
| fd                       | Audio codec device file descriptor | Input          |
| k_acodec_set_dacl_volume | ioctl request number                   | Input          |
| arg                      | Floating-point pointer with symbol          | Input          |

- Return value

| Return value | Description                 |
|--------|----------------------|
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

- Requirements

Header files: k_acodec_comm.h

Library: libacodec.a

- Notes

Simulation gain range `[-120,7]` The higher the value, the higher the volume, incremental by 0.5db.

#### 2.5.10 k_acodec_set_dacr_volume

- Description

Right channel output digital gain control.

- Syntax

int ioctl (int fd, k_acodec_set_dacr_volume, float \*arg);

- Parameters

| **Parameter name**             | **Description**                  | **Input/output** |
| ------------------------ | ------------------------- | ------------- |
| fd                       | Audio codec device file descriptor | Input          |
| k_acodec_set_dacr_volume | ioctl request number                   | Input          |
| arg                      | Floating-point pointer with symbol          | Input          |

- Return value

| Return value | Description                 |
|--------|----------------------|
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

- Requirements

Header files: k_acodec_comm.h

Library: libacodec.a

- Notes

Simulation gain range `[-120,7]` The higher the value, the higher the volume, incremental by 0.5db.

#### 2.5.11 k_acodec_set_micl_mute

- Description

Left channel input mute control.

- Syntax

int ioctl (int fd, k_acodec_set_micl_mute, k_bool \*arg);

- Parameters

| **Parameter name**           | **Description**                  | **Input/output** |
| ---------------------- | ------------------------- | ------------- |
| fd                     | Audio codec device file descriptor | Input          |
| k_acodec_set_micl_mute | ioctl request number                   | Input          |
| arg                    | Boolean pointer                | Input          |

- Return value

| Return value | Description                 |
|--------|----------------------|
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

- Requirements

Header files: k_acodec_comm.h

Library: libacodec.a

- Notes

The values are: K_TRUE mute, K_FALSE unmute.

#### 2.5.12 k_acodec_set_micr_mute

- Description

Right channel input mute control.

- Syntax

int ioctl (int fd, k_acodec_set_micr_mute, k_bool \*arg);

- Parameters

| **Parameter name**           | **Description**                  | **Input/output** |
| ---------------------- | ------------------------- | ------------- |
| fd                     | Audio codec device file descriptor | Input          |
| k_acodec_set_micr_mute | ioctl request number                   | Input          |
| arg                    | Boolean pointer                | Input          |

- Return value

| Return value | Description                 |
|--------|----------------------|
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

- Requirements

Header files: k_acodec_comm.h

Library: libacodec.a

- Notes

The values are: K_TRUE mute, K_FALSE unmute.

#### 2.5.13 k_acodec_set_dacl_mute

- Description

Left channel output mute control.

- Syntax

int ioctl (int fd, k_acodec_set_dacl_mute, k_bool \*arg);

- Parameters

| **Parameter name**           | **Description**                  | **Input/output** |
| ---------------------- | ------------------------- | ------------- |
| fd                     | Audio codec device file descriptor | Input          |
| k_acodec_set_dacl_mute | ioctl request number                   | Input          |
| arg                    | Boolean pointer                | Input          |

- Return value

| Return value | Description                 |
|--------|----------------------|
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

- Requirements

Header files: k_acodec_comm.h

Library: libacodec.a

- Notes

The values are: K_TRUE mute, K_FALSE unmute.

#### 2.5.14 k_acodec_set_dacr_mute

- Description

Right channel output mute control.

- Syntax

int ioctl (int fd, k_acodec_set_dacr_mute, k_bool \*arg);

- Parameters

| **Parameter name**           | **Description**                  | **Input/output** |
| ---------------------- | ------------------------- | ------------- |
| fd                     | Audio codec device file descriptor | Input          |
| k_acodec_set_dacr_mute | ioctl request number                   | Input          |
| arg                    | Boolean pointer                | Input          |

- Return value

| Return value | Description                 |
|--------|----------------------|
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

- Requirements

Header files: k_acodec_comm.h

Library: libacodec.a

- Notes

The values are: K_TRUE mute, K_FALSE unmute.

#### 2.5.15 k_acodec_get_gain_micl

- Description

Gets the analog gain value for the left audio channel input.

- Syntax

int ioctl (int fd, k_acodec_get_gain_micl, k_u32 \*arg);

- Parameters

| **Parameter name**           | **Description**                  | **Input/output** |
| ---------------------- | ------------------------- | ------------- |
| fd                     | Audio codec device file descriptor | Input          |
| k_acodec_get_gain_micl | ioctl request number                   | Input          |
| arg                    | Unsigned integer pointer            | Output          |

- Return value

| Return value | Description                 |
| ------ | -------------------- |
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

- Requirements

Header files: k_acodec_comm.h

Library: libacodec.a

- Notes

The analog gain range is 0db, 6db, 20db, 30db.

#### 2.5.16 k_acodec_get_gain_micr

- Description

Gets the analog gain value for the right audio channel input.

- Syntax

int ioctl (int fd, k_acodec_get_gain_micr, k_u32 \*arg);

- Parameters

| **Parameter name**           | **Description**                  | **Input/output** |
| ---------------------- | ------------------------- | ------------- |
| fd                     | Audio codec device file descriptor | Input          |
| k_acodec_get_gain_micr | ioctl request number                   | Input          |
| arg                    | Unsigned integer pointer            | Output          |

- Return value

| Return value | Description                 |
| ------ | -------------------- |
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

- Requirements

Header files: k_acodec_comm.h

Library: libacodec.a

- Notes

The analog gain range is 0db, 6db, 20db, 30db.

#### 2.5.18 k_acodec_get_adcl_volume

- Description

Get digital volume values for left channel input

- Syntax

int ioctl (int fd, k_acodec_get_adcl_volume, float \*arg);

- Parameters

| **Parameter name**             | **Description**                  | **Input/output** |
| ------------------------ | ------------------------- | ------------- |
| fd                       | Audio codec device file descriptor | Input          |
| k_acodec_get_adcl_volume | ioctl request number                   | Input          |
| arg                      | Floating-point pointer with symbol          | Output          |

- Return value

| Return value | Description                 |
| ------ | -------------------- |
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

- Requirements

Header files: k_acodec_comm.h

Library: libacodec.a

- Notes

Simulation gain range `[-97,30]` The higher the value, the higher the volume, incremental by 0.5db.

#### 2.5.19 k_acodec_get_adcr_volume

- Description

Gets the right channel input digital gain control value.

- Syntax

int ioctl (int fd, k_acodec_get_adcr_volume, float \*arg);

- Parameters

| **Parameter name**             | **Description**                  | **Input/output** |
| ------------------------ | ------------------------- | ------------- |
| fd                       | Audio codec device file descriptor | Input          |
| k_acodec_get_adcr_volume | ioctl request number                   | Input          |
| arg                      | Floating-point pointer with symbol          | Output          |

- Return value

| Return value | Description                 |
| ------ | -------------------- |
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

- Requirements

Header files: k_acodec_comm.h

Library: libacodec.a

- Notes

Simulation gain range `[-97,30]` The higher the value, the higher the volume, incremental by 0.5db.

#### 2.5.5 k_acodec_get_alc_gain_micl

- Description

Get analog gain values for the left channel alc input.

- Syntax

int ioctl (int fd, k_acodec_set_alc_gain_micl, float \*arg);

- Parameters

| **Parameter name**               | **Description**                  | **Input/output** |
| -------------------------- | ------------------------- | ------------- |
| fd                         | Audio codec device file descriptor | Input          |
| k_acodec_get_alc_gain_micl | ioctl request number                   | Input          |
| arg                        | Floating-point pointer with symbol          | Output          |

- Return value

| Return value | Description                 |
| ------ | -------------------- |
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

- Requirements

Header files: k_acodec_comm.h

Library: libacodec.a

- Notes

Simulation gain range `[-18,28.5]` The higher the value, the higher the volume, incremental by 1.5db.

#### 2.5.6 k_acodec_get_alc_gain_micr

- Description

Gets analog gain values for the right channel alc input.

- Syntax

int ioctl (int fd, k_acodec_get_alc_gain_micr, float \*arg);

- Parameters

| **Parameter name**               | **Description**                  | **Input/output** |
| -------------------------- | ------------------------- | ------------- |
| fd                         | Audio codec device file descriptor | Input          |
| k_acodec_get_alc_gain_micr | ioctl request number                   | Input          |
| arg                        | Floating-point pointer with symbol          | Output          |

- Return value

| Return value | Description                 |
| ------ | -------------------- |
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

- Requirements

Header files: k_acodec_comm.h

Library: libacodec.a

- Notes

Simulation gain range `[-18,28.5]` The higher the value, the higher the volume, incremental by 1.5db.

#### 2.5.7 k_acodec_get_gain_hpoutl

- Description

Gets the analog gain value for the left audio channel output.

- Syntax

int ioctl (int fd, k_acodec_get_gain_hpoutl, float \*arg);

- Parameters

| **Parameter name**             | **Description**                  | **Input/output** |
| ------------------------ | ------------------------- | ------------- |
| fd                       | Audio codec device file descriptor | Input          |
| k_acodec_get_gain_hpoutl | ioctl request number                   | Input          |
| arg                      | Floating-point pointer with symbol          | Output          |

- Return value

| Return value | Description                 |
| ------ | -------------------- |
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

- Requirements

Header files: k_acodec_comm.h

Library: libacodec.a

- Notes

Simulation gain range `[-39,6]` The higher the value, the higher the volume, incremental by 1.5db.

#### 2.5.8 k_acodec_get_gain_hpoutr

- Description

Get analog gain controls for the right channel output.

- Syntax

int ioctl (int fd, k_acodec_get_gain_hpoutr, float \*arg);

- Parameters

| **Parameter name**             | **Description**                  | **Input/output** |
| ------------------------ | ------------------------- | ------------- |
| fd                       | Audio codec device file descriptor | Input          |
| k_acodec_get_gain_hpoutr | ioctl request number                   | Input          |
| arg                      | Floating-point pointer with symbol          | Output          |

- Return value

| Return value | Description                 |
| ------ | -------------------- |
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

- Requirements

Header files: k_acodec_comm.h

Library: libacodec.a

- Notes

Simulation gain range `[-39,6]` The higher the value, the higher the volume, incremental by 1.5db.

#### 2.5.9 k_acodec_get_dacl_volume

- Description

Gets the digital gain value of the left audio channel output.

- Syntax

int ioctl (int fd, k_acodec_get_dacl_volume, float \*arg);

- Parameters

| **Parameter name**             | **Description**                  | **Input/output** |
| ------------------------ | ------------------------- | ------------- |
| fd                       | Audio codec device file descriptor | Input          |
| k_acodec_get_dacl_volume | ioctl request number                   | Input          |
| arg                      | Floating-point pointer with symbol          | Output          |

- Return value

| Return value | Description                 |
| ------ | -------------------- |
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

- Requirements

Header files: k_acodec_comm.h

Library: libacodec.a

- Notes

Simulation gain range `[-120,7]` The higher the value, the higher the volume, incremental by 0.5db.

#### 2.5.10 k_acodec_get_dacr_volume

- Description

Gets the digital gain value of the right channel output.

- Syntax

int ioctl (int fd, k_acodec_get_dacr_volume, float \*arg);

- Parameters

| **Parameter name**             | **Description**                  | **Input/output** |
| ------------------------ | ------------------------- | ------------- |
| fd                       | Audio codec device file descriptor | Input          |
| k_acodec_get_dacr_volume | ioctl request number                   | Input          |
| arg                      | Floating-point pointer with symbol          | Output          |

- Return value

| Return value | Description                 |
| ------ | -------------------- |
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

- Requirements

Header files: k_acodec_comm.h

Library: libacodec.a

- Notes

Simulation gain range `[-120,7]` The higher the value, the higher the volume, incremental by 0.5db.

#### 2.5.10 k_acodec_reset

- Description

Volume reset: includes adc, dac, alc digital analog gain.

- Syntax

int ioctl (int fd, k_acodec_reset, ...);

- Parameters

| **Parameter name**   | **Description**                  | **Input/output** |
| -------------- | ------------------------- | ------------- |
| fd             | Audio codec device file descriptor | Input          |
| k_acodec_reset | ioctl request number                   | Input          |

- Return value

| Return value | Description                 |
| ------ | -------------------- |
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

- Requirements

Header files: k_acodec_comm.h

Library: libacodec.a

- Notes

No

### 2.6 Audio encoding MAPI {#26-音频编码mapi}

The Audio Encoding Function Module provides the following MAPI:

- [kd_mapi_aenc_init](#261-kd_mapi_aenc_init): Initialization encoding channel
- [kd_mapi_aenc_deinit](#262-kd_mapi_aenc_deinit): Deinitialized encoding channel.
- [kd_mapi_aenc_start](#263-kd_mapi_aenc_start): Initiate encoding channel.
- [kd_mapi_aenc_stop](#264-kd_mapi_aenc_stop): Stop encoding channel.
- [kd_mapi_aenc_registercallback](#265-kd_mapi_aenc_registercallback): Register code callback function.
- [kd_mapi_aenc_unregistercallback](#266-kd_mapi_aenc_unregistercallback): Decode the register code callback function.
- [kd_mapi_aenc_bind_ai](#267-kd_mapi_aenc_bind_ai): Binding ai.
- [kd_mapi_aenc_unbind_ai](#268-kd_mapi_aenc_unbind_ai): Unbind ai.
- [kd_mapi_register_ext_audio_encoder](#269-kd_mapi_register_ext_audio_encoder): Register external audio encoder.
- [kd_mapi_unregister_ext_audio_encoder](#2610-kd_mapi_unregister_ext_audio_encoder): Unregister external audio encoder.
- [kd_mapi_aenc_send_frame](#2611-kd_mapi_aenc_send_frame): Send audio-encoded audio frames.

#### 2.6.1 kd_mapi_aenc_init

- Description

Initialization encoding channel.

- Syntax

kd_mapi_aenc_init([k_handle](#331-k_handle) aenc_hdl,const [k_aenc_chn_attr](#323-k_aenc_chn_attr) \*attr);

#### 2.6.2 kd_mapi_aenc_deinit

- Description

Deinitialize the encoding channel.

- Syntax

kd_mapi_aenc_deinit([k_handle](#331-k_handle) aenc_hdl);

#### 2.6.3 kd_mapi_aenc_start

- Description

Start the encoding channel.

- Syntax

kd_mapi_aenc_start([k_handle](#331-k_handle) aenc_hdl);

#### 2.6.4 kd_mapi_aenc_stop

- Description

Stops the encoding channel.

- Syntax

kd_mapi_aenc_stop([k_handle](#331-k_handle) aenc_hdl);

#### 2.6.5 kd_mapi_aenc_registercallback

- Description

Register code callback function.

- Syntax

k_s32 kd_mapi_aenc_registercallback([k_handle](#331-k_handle) aenc_hdl,k_aenc_callback_s \*aenc_cb);

#### 2.6.6 kd_mapi_aenc_unregistercallback

- Description

Register code callback function.

- Syntax

k_s32 kd_mapi_aenc_unregistercallback([k_handle](#331-k_handle) aenc_hdl);

#### 2.6.7 kd_mapi_aenc_bind_ai

- Description

Binding ai.

- Syntax

k_s32 kd_mapi_aenc_bind_ai([k_handle](#331-k_handle) ai_hdl,[k_handle](#331-k_handle) aenc_hdl);

#### 2.6.8 kd_mapi_aenc_unbind_ai

- Description

Unbind ai.

- Syntax

k_s32 kd_mapi_aenc_unbind_ai([k_handle](#331-k_handle) ai_hdl,[k_handle](#331-k_handle) aenc_hdl);

#### 2.6.9 kd_mapi_register_ext_audio_encoder

- Description

Register external encoders.

- Syntax

k_s32 kd_mapi_register_ext_audio_encoder(const [k_aenc_encoder](#322-k_aenc_encoder) \*encoder,[k_handle](#331-k_handle) \* aencoder_hdl)；

#### 2.6.10 kd_mapi_unregister_ext_audio_encoder

- Description

Unregister external audio encoders.

- Syntax

k_s32 kd_mapi_unregister_ext_audio_encoder( [k_handle](#331-k_handle) aencoder_hdl);

#### 2.6.11 kd_mapi_aenc_send_frame

- Description

Send audio encoded audio frames

- Syntax

k_s32 kd_mapi_aenc_send_frame([k_handle](#331-k_handle) ai_hdl,const [k_audio_frame](#3114-k_audio_frame) \*frame);

### 2.7 Audio decoding MAPI {#27-音频解码mapi}

The Audio Decoding Function Module provides the following MAPI:

- [kd_mapi_adec_init](#261-kd_mapi_aenc_init): Initial decoding channel
- [kd_mapi_adec_deinit](#271-kd_mapi_adec_init): Initialization of the decoding channel.
- [kd_mapi_adec_start](#273-kd_mapi_adec_start): Start decoding channel.
- [kd_mapi_adec_stop](#274-kd_mapi_adec_stop): Stop decoding channel.
- [kd_mapi_adec_registercallback](#275-kd_mapi_adec_registercallback): Register decoding callback function.
- [kd_mapi_adec_unregistercallback](#276-kd_mapi_adec_unregistercallback): Decode the callback function.
- [kd_mapi_adec_bind_ao](#277-kd_mapi_adec_bind_ao): Binding ao.
- [kd_mapi_adec_unbind_ao](#278-kd_mapi_adec_unbind_ao): Unbinding ao.
- [kd_mapi_register_ext_audio_decoder](#279-kd_mapi_register_ext_audio_decoder): Register external audio decoder.
- [kd_mapi_unregister_ext_audio_decoder](#2710-kd_mapi_unregister_ext_audio_decoder): Unregister external audio decoder.
- [kd_mapi_adec_send_stream](#2711-kd_mapi_adec_send_stream): Send audio decoding audio frames.

#### 2.7.1 kd_mapi_adec_init

- Description

Initial decoding channel.

- Syntax

kd_mapi_adec_init([k_handle](#331-k_handle) adec_hdl,const [k_adec_chn_attr](#323-k_aenc_chn_attr) \*attr);

#### 2.7.2 kd_mapi_adec_deinit

- Description

Go to the initialization decoding channel.

- Syntax

kd_mapi_adec_deinit([k_handle](#331-k_handle) adec_hdl);

#### 2.7.3 kd_mapi_adec_start

- Description

Start the decoding channel.

- Syntax

kd_mapi_adec_start([k_handle](#331-k_handle) adec_hdl);

#### 2.7.4 kd_mapi_adec_stop

- Description

Stops decoding channel.

- Syntax

kd_mapi_adec_stop([k_handle](#331-k_handle) adec_hdl);

#### 2.7.5 kd_mapi_adec_registercallback

- Description

Register decode callback function.

- Syntax

k_s32 kd_mapi_adec_registercallback([k_handle](#331-k_handle) adec_hdl,k_adec_callback_s \*adec_cb);

#### 2.7.6 kd_mapi_adec_unregistercallback

- Description

Register decode callback function.

- Syntax

k_s32 kd_mapi_adec_unregistercallback([k_handle](#331-k_handle) adec_hdl);

#### 2.7.7 kd_mapi_adec_bind_ao

- Description

Binding ao.

- Syntax

k_s32 kd_mapi_adec_bind_ao([k_handle](#331-k_handle) ao_hdl,[k_handle](#331-k_handle) adec_hdl);

#### 2.7.8 kd_mapi_adec_unbind_ao

- Description

Unbind the ao.

- Syntax

k_s32 kd_mapi_adec_unbind_ao([k_handle](#331-k_handle) ao_hdl,[k_handle](#331-k_handle) adec_hdl);

#### 2.7.9 kd_mapi_register_ext_audio_decoder

- Description

Register the external decoder.

- Syntax

k_s32 kd_mapi_register_ext_audio_decoder(const [k_adec_decoder](#329-k_adec_decoder) \*decoder,[k_handle](#331-k_handle) \* adecoder_hdl)；

#### 2.7.10 kd_mapi_unregister_ext_audio_decoder

- Description

Unregister external audio decoders.

- Syntax

k_s32 kd_mapi_unregister_ext_audio_decoder( [k_handle](#331-k_handle) adecoder_hdl);

#### 2.7.11 kd_mapi_adec_send_stream

- Description

Send audio decoding audio frames.

- Syntax

k_s32 kd_mapi_adec_send_stream([k_handle](#331-k_handle) ai_hdl,const [k_audio_stream](#327-k_audio_stream) \*stream)；

## 3. Data types {#3-数据类型}

### 3.1 Audio input output {#31-音频输入输出}

The data type and data structure for audio input and output are defined as follows:

- [k_audio_type](#311-k_audio_type): Define the audio input output type.
- [k_audio_dev](#312-k_audio_dev): Define audio devices.
- [k_ai_chn](#313-k_ai_chn): defines the ai channel.
- [k_ao_chn](#314-k_ao_chn): Define ao channel.
- [K_MAX_AUDIO_FRAME_NUM](#315-k_max_audio_frame_num) The maximum number of frames in the audio decoding cache.
- [k_audio_bit_width](#316-k_audio_bit_width): Define the audio sampling accuracy.
- [k_audio_snd_mode](#317-k_audio_snd_mode): Define the audio channel mode.
- [k_audio_pdm_oversample](#318-k_audio_pdm_oversample):Defines pdm over sampling.
- [k_aio_dev_attr](#3112-k_aio_dev_attr):Defines the audio input output device property structure.
- [k_audio_pdm_attr](#319-k_audio_pdm_attr): Defines the pdm audio input property.
- [k_i2s_work_mode](#3111-k_i2s_work_mode): Define the i2s working mode.
- [k_audio_i2s_attr](#3110-k_audio_i2s_attr): Define the i2s audio input attribute.
- [k_aio_i2s_type](#3113-k_aio_i2s_type):Defines the i2s pairing device type.
- [k_audio_frame](#3114-k_audio_frame): Defines the audio frame structure.
- [k_audio_anr_cfg](#3115-k_audio_anr_cfg):Defines the audio voice noise reduction function configuration information structure.
- [k_audio_agc_cfg](#3116-k_audio_agc_cfg): Define the audio auto-gain configuration information structure.
- [k_ai_vqe_cfg](#3117-k_ai_vqe_cfg): Define the audio input sound quality enhancement configuration information structure.

#### 3.1.1 k_audio_type

Description

Define the audio input output type.

Definition

```c
typedef enum {
KD_AUDIO_INPUT_TYPE_I2S = 0,//i2s in
KD_AUDIO_INPUT_TYPE_PDM = 1,//pdm in
KD_AUDIO_OUTPUT_TYPE_I2S = 2,//i2s out
} k_audio_type;
```

Notes

Audio input includes both i2s and pdm, audio output only i2s.

Related data types and interfaces

No

#### 3.1.2 k_audio_dev

Description

Define audio devices.

Definition

**typedef k_u32 k_audio_dev;**

Notes

ai module, k_audio_dev values 0 and 1, where 0 is i2s audio input, and 1 is pdm audio input.

The ao module, k_audio_dev is fixed to 0, i.e. i2s audio output.

#### 3.1.3 k_ai_chn

Description

Define the ai audio channel.

Definition

**typedef k_u32 k_ai_chn;**

Notes

I2s audio input, 2 groups in total, range of values: `[0,1]`。

pdm audio input, 4 groups in total, range of values: `[0,3]`。

#### 3.1.4 k_ao_chn

Description

Define the ao audio channel.

Definition

**typedef k_u32 k_ao_chn;**

Notes

I2s audio output, 2 groups in total, range of values: `[0,1]`。

#### 3.1.5 K_MAX_AUDIO_FRAME_NUM

Description

Define the maximum number of audio decoding cache frames.

Definition

\#define K_MAX_AUDIO_FRAME_NUM 50

#### 3.1.6 k_audio_bit_width

Description

- Define the audio sampling precision.

Definition

```c
typedef enum {
KD_AUDIO_BIT_WIDTH_16 = 0, /* 16bit width */
KD_AUDIO_BIT_WIDTH_24 = 1, /* 24bit width */
KD_AUDIO_BIT_WIDTH_32 = 2, /* 32bit width */
} k_audio_bit_width;
```

Notes

No

Related data types and interfaces

No

#### 3.1.7 k_audio_snd_mode

Description

- Define the channel mode.

Definition

```c
typedef enum {
KD_AUDIO_SOUND_MODE_MONO = 0, /* mono */
KD_AUDIO_SOUND_MODE_STEREO = 1, /* stereo */
} k_audio_snd_mode;
```

#### 3.1.8 k_audio_pdm_oversample

Description

Define pdm over sampling.

Definition

```c
typedef enum
{
KD_AUDIO_PDM_INPUT_OVERSAMPLE_32 = 0,
KD_AUDIO_PDM_INPUT_OVERSAMPLE_64 ,
KD_AUDIO_PDM_INPUT_OVERSAMPLE_128 ,
} k_audio_pdm_oversample;
```

#### 3.1.9 k_audio_pdm_attr

Description

Define the pdm audio input property.

Definition

```c
typedef struct {
k_u32 chn_cnt; /* channle number on FS,i2s valid value:1/2,pdm valid value:1/2/3/4*/
k_audio_sample_rate rate;
k_audio_bit_width width;
k_audio_snd_mode mode;
k_audio_pdm_oversample oversample;
k_u32 frame_num; /* frame num in buf[2,K_MAX_AUDIO_FRAME_NUM] */
k_u32 point_num_per_frame;
} k_audio_pdm_attr;
```

Members

| Member name            | Description                                                |
|---------------------|-----------------------------------------------------|
| chn_cnt             | Number of channels supported. Support 1-4 channels, channels allowing for continuity. |
| sample_rate         | Sample rate: Support 8k &#92; ~ 192k                                 |
| bit_width           | Sampling accuracy: support16/24/32                              |
| snd_mode            | Audio channel mode. Supports single channel and dual channel.                  |
| pdm_oversample      | Oversampling: Supports 32, 64, 128x oversampling.                   |
| frame_num           | Number of cached frames `[2,K_MAX_AUDIO_FRAME_NUM]`。               |
| point_num_per_frame | The number of sample points per frame.                                  |

Notes

No

Related data types and interfaces

No

#### 3.1.10 k_audio_i2s_attr

Description

Define i2s audio input properties.

Definition

```c
typedef struct
{
k_u32 chn_cnt; /* channle number on FS,i2s valid value:1/2,pdm valid value:1/2/3/4 */
k_u32 sample_rate; /* sample rate 8k ~192k */
k_audio_bit_width bit_width;
k_audio_snd_mode snd_mode; /* momo or stereo */
k_i2s_work_mode   i2s_mode;  /*i2s work mode*/
k_u32 frame_num; /* frame num in buf[2,K_MAX_AUDIO_FRAME_NUM] */
k_u32 point_num_per_frame;
k_aio_i2s_type type;
} k_audio_i2s_attr;
```

Members

| Member name            | Description                                                 |
| ------------------- | ---------------------------------------------------- |
| chn_cnt             | Number of channels supported. 1-2 channels supported.                    |
| sample_rate         | Sample rate: support 8k~192k                                   |
| bit_width           | Sampling accuracy: support16/24/32                               |
| snd_mode            | Audio channel mode. Supports single channel and dual channel.                   |
| I2s_mode            | I2s working mode: support Philips mode, left alignment mode, right alignment mode. |
| frame_num           | Number of cached frames `[2,K_MAX_AUDIO_FRAME_NUM]`。              |
| point_num_per_frame | Number of sample points per frame `[sample_rate/100,sample_rate]`。    |
| i2s_type            | i2s pairing device type: built-in codec or external device.                |

Notes

point_num_per_frame and sample rate sample_rate values for each frame determine hardware generation

The frequency of interruptions, too high frequency will affect the system performance, and with other operations will interact, recommended that these two factors

The number of values satisfies the following formula: (point_num_per_frame &#42;1000)/ sample_rate &#62;=10 (100 interrupts), for example in sampling

For a rate of 16000Hz, it is recommended to set the number of sampling points to 160 or more.

Related data types and interfaces

No

#### 3.1.11 k_i2s_work_mode

Description

Define the i2s working mode.

Definition

```c
typedef enum
{
K_STANDARD_MODE = 1,
K_RIGHT_JUSTIFYING_MODE = 2,
K_LEFT_JUSTIFYING_MODE = 4
} k_i2s_work_mode;
```

Notes

No

Related data types and interfaces

No

#### 3.1.12 k_aio_dev_attr

Description

Define the audio input output device property structure.

Definition

```c
typedef struct {
k_audio_type type;
union
{
k_audio_pdm_attr pdm_attr;
k_audio_i2s_attr i2s_attr;
} kd_audio_attr;
} k_aio_dev_attr;
```

Members

| Member name      | Description         |
|---------------|--------------|
| audio_type    | Audio type.   |
| kd_audio_attr | Audio Property Settings |

Notes

No

Related data types and interfaces

No

#### 3.1.13 k_aio_i2s_type

Description

Define the i2s pairing device type.

Definition

```c
typedef enum
{
K_AIO_I2STYPE_INNERCODEC = 0, /* AIO I2S connect inner audio CODEC */
K_AIO_I2STYPE_EXTERN,/* AIO I2S connect extern hardware */
} k_aio_i2s_type;
```

Notes

The internal audio codec is fixed to use the group 0 i2s channel, while the group 1 i2s channel still uses an external codec.

Related data types and interfaces

No

#### 3.1.14 k_audio_frame

Description

Define the audio frame structure.

Definition

```c
typedef struct {
k_audio_bit_width bit_width;
k_audio_snd_mode snd_mode;
void* virt_addr;
k_u64 phys_addr;
k_u64 time_stamp; /* audio frame time stamp */
k_u32 seq; /* audio frame seq */
k_u32 len; /* data lenth per channel in frame */
k_u32 pool_id;
} k_audio_frame;
```

Members

| Member name   | Description                       |
|------------|----------------------------|
| bit_width  | Sampling accuracy.                 |
| snd_mode   | Audio channel mode.             |
| virt_addr  | Virtual address of audio frame data.       |
| phys_addr  | The physical address of the audio frame data.       |
| time_stamp | Audio frame time stamp, in μs. |
| seq        | Audio chapter number.               |
| len        | Audio frame length, in bytes. |
| pool_id    | The audio frame cache pool ID.           |

Notes

No

Related data types and interfaces

No

#### 3.1.15 k_audio_anr_cfg

Description

Define the audio speech noise reduction configuration information structure.

Definition

```c
typedef struct

{
k_bool anr_switch;
} k_audio_anr_cfg;
```

Members

| Member name   | Description                   |
|------------|------------------------|
| anr_switch | Audio Voice Noise Reduction function enables. |

Notes

No

Related data types and interfaces

No

#### 3.1.16 k_audio_agc_cfg

Description

Define the audio auto-gain configuration information structure.

Definition

```c
typedef struct
{
k_bool agc_switch;
} k_audio_agc_cfg;
```

Members

| Member name   | Description                   |
|------------|------------------------|
| agc_switch | Audio Auto Gain function enables. |

Notes

No

Related data types and interfaces

No

#### 3.1.17 k_ai_vqe_cfg

Description

Define audio input sound quality enhancement configuration information structures.

Definition
```
typedef struct
{
k_audio_anr_cfg anr_cfg;
k_audio_agc_cfg agc_cfg;
} k_ai_vqe_cfg;
```
Members

| Member name | Description                       |
|----------|----------------------------|
| anr_cfg  | Audio Voice Noise Reduction Configuration Parameters. |
| agc_cfg  | Audio Auto Gain controls configuration parameters. |

Notes

No

Related data types and interfaces

No

### 3.2 Audio codecs {#32-音频编解码}

The data types and data structures related to audio codecs are defined as follows:

[k_payload_type](#321-k_payload_type)

[k_aenc_encoder](#322-k_aenc_encoder)

[k_aenc_chn_attr](#323-k_aenc_chn_attr)

[AENC_MAX_CHN_NUMS](#324-aenc_max_chn_nums)

[K_MAX_ENCODER_NAME_LEN](#325-k_max_encoder_name_len)

[k_aenc_chn](#326-k_aenc_chn)

[k_audio_stream](#327-k_audio_stream)

[k_adec_chn_attr](#328-k_adec_chn_attr)

[k_adec_decoder](#329-k_adec_decoder)

[K_MAX_DECODER_NAME_LEN](#3210-k_max_decoder_name_len)

[ADEC_MAX_CHN_NUMS](#3211-adec_max_chn_nums)

#### 3.2.1 k_payload_type

Description

Define audio video net load type enumeration.

Definition

```c
typedef enum {
K_PT_PCMU = 0,
K_PT_1016 = 1,
K_PT_G721 = 2,
K_PT_GSM = 3,
K_PT_G723 = 4,
K_PT_DVI4_8K = 5,
K_PT_DVI4_16K = 6,
K_PT_LPC = 7,
K_PT_PCMA = 8,
K_PT_G722 = 9,
K_PT_S16BE_STEREO = 10,
K_PT_S16BE_MONO = 11,
K_PT_QCELP = 12,
K_PT_CN = 13,
K_PT_MPEGAUDIO = 14,
K_PT_G728 = 15,
K_PT_DVI4_3 = 16,
K_PT_DVI4_4 = 17,
K_PT_G729 = 18,
K_PT_G711A = 19,
K_PT_G711U = 20,
K_PT_G726 = 21,
K_PT_G729A = 22,
K_PT_LPCM = 23,
K_PT_CelB = 25,
K_PT_JPEG = 26,
K_PT_CUSM = 27,
K_PT_NV = 28,
K_PT_PICW = 29,
K_PT_CPV = 30,
K_PT_H261 = 31,
K_PT_MPEGVIDEO = 32,
K_PT_MPEG2TS = 33,
K_PT_H263 = 34,
K_PT_SPEG = 35,
K_PT_MPEG2VIDEO = 36,
K_PT_AAC = 37,
K_PT_WMA9STD = 38,
K_PT_HEAAC = 39,
K_PT_PCM_VOICE = 40,
K_PT_PCM_AUDIO = 41,
K_PT_MP3 = 43,
K_PT_ADPCMA = 49,
K_PT_AEC = 50,
K_PT_X_LD = 95,
K_PT_H264 = 96,
K_PT_D_GSM_HR = 200,
K_PT_D_GSM_EFR = 201,
K_PT_D_L8 = 202,
K_PT_D_RED = 203,
K_PT_D_VDVI = 204,
K_PT_D_BT656 = 220,
K_PT_D_H263_1998 = 221,
K_PT_D_MP1S = 222,
K_PT_D_MP2P = 223,
K_PT_D_BMPEG = 224,
K_PT_MP4VIDEO = 230,
K_PT_MP4AUDIO = 237,
K_PT_VC1 = 238,
K_PT_JVC_ASF = 255,
K_PT_D_AVI = 256,
K_PT_DIVX3 = 257,
K_PT_AVS = 258,
K_PT_REAL8 = 259,
K_PT_REAL9 = 260,
K_PT_VP6 = 261,
K_PT_VP6F = 262,
K_PT_VP6A = 263,
K_PT_SORENSON = 264,
K_PT_H265 = 265,
K_PT_VP8 = 266,
K_PT_MVC = 267,
K_PT_PNG = 268,
K_PT_AMR = 1001,
K_PT_MJPEG = 1002,
K_PT_AMRWB = 1003,
K_PT_PRORES = 1006,
K_PT_OPUS = 1007,
K_PT_BUTT
} k_payload_type;
```

Notes

No

Related data types and interfaces

No

#### 3.2.2 k_aenc_encoder

Description

Define the encoder property structure.

Definition

```c
typedef struct {
k_payload_type k_u32 max_frame_len;
k_char name[K_MAX_ENCODER_NAME_LEN];
k_s32 (func_open_encoder)(void encoder_attr,void *encoder);
k_s32 (func_enc_frame)(void *encoder,const k_audio_frame *data,k_u8 *outbuf, k_u32 *out_len);
k_s32 (*func_close_encoder)(void *encoder);
} k_aenc_encoder;

```

Members

| Member name           | Description                    |
|--------------------|-------------------------|
| type               | The type of encoding protocol.          |
| max_frame_len      | Maximum code stream length.          |
| name               | The encoder name.            |
| func_open_encoder  | Open the function pointer of the encoder.  |
| func_enc_frame     | The function pointer for encoding.    |
| func_close_encoder | Close the function pointer of the encoder.  |

Notes

No

Related data types and interfaces

No

#### 3.2.3 k_aenc_chn_attr

Description

Define the encoder channel property structure.

Definition

```c
typedef struct {
k_payload_type type;
k_u32 point_num_per_frame;
k_u32 buf_size; // buf size[2,K_MAX_AUDIO_FRAME_NUM]
} k_aenc_chn_attr;
```

Members

| Member name            | Description                                                                                                    |
|---------------------|---------------------------------------------------------------------------------------------------------|
| type                | The audio encoding protocol type.                                                                                      |
| point_num_per_frame | The frame length corresponding to the audio encoding protocol (audio frames received at encoding that are shorter than equal to this frame length can be encoded).                          |
| buf_size            | The size of the audio encoding cache. `[2, K_MAX_AUDIO_FRAME_NUM]` The frame is a unit. |

Notes

No

Related data types and interfaces

No

#### 3.2.4 AENC_MAX_CHN_NUMS

Description

Define the maximum number of encoding channels.

Definition

\#define AENC_MAX_CHN_NUMS 4

Notes

No

Related data types and interfaces

No

#### 3.2.5 K_MAX_ENCODER_NAME_LEN

Description

Define the maximum length of audio encoder names.

Definition

\#define K_MAX_ENCODER_NAME_LEN 25

Notes

No

Related data types and interfaces

No

#### 3.2.6 k_aenc_chn

Description

Define the encoding channel type.

Definition

typedef k_u32 k_aenc_chn;

Notes

No

Related data types and interfaces

No

#### 3.2.7 k_audio_stream

Description

Define code stream structures.

Definition

```c
typedef struct {
void *stream; /* the virtual address of stream */
k_u64 phys_addr; /* the physics address of stream */
k_u32 len; /* stream lenth, by bytes */
k_u64 time_stamp; /* frame time stamp */
k_u32 seq; /* frame seq, if stream is not a valid frame,seq is 0 */
} k_audio_stream;
```

Members

| Member name   | Description                         |
|------------|------------------------------|
| stream     | Audio Codec Stream Data Pointer             |
| phys_addr  | The physical address of the audio stream.         |
| len        | Length of audio stream. United in bytes. |
| time_stamp | Audio code stream timestamp.             |
| seq        | The audio code stream sequence number.               |

Notes

No

Related data types and interfaces

No

#### 3.2.8 k_adec_chn_attr

Description

Define the decoder channel property structure.

Definition

```c
typedef struct {
k_payload_type payload_type;
k_u32 point_num_per_frame;
k_u32 buf_size; /* buf size[2~K_MAX_AUDIO_FRAME_NUM] */
} k_adec_chn_attr;
```

Members

| Member name            | Description                                                                                                    |
|---------------------|---------------------------------------------------------------------------------------------------------|
| type                | The audio decoding protocol type.                                                                                      |
| point_num_per_frame | Frame length corresponding to the audio decoding protocol                                                                                  |
| buf_size            | The size of the audio encoding cache. `[2, K_MAX_AUDIO_FRAME_NUM]` The frame is a unit. |

Notes

Some attributes of audio decoding need to match the output device attributes, such as sample rate, frame length (sample per frame)

The number of points, etc.

Related data types and interfaces

No

#### 3.2.9 k_adec_decoder

Description

Define the decoder property structure.

Definition

```c
typedef struct {
k_payload_type payload_type;
k_char name[K_MAX_DECODER_NAME_LEN];
k_s32 (func_open_decoder)(void *decoder_attr, void **decoder);
k_s32 (*func_dec_frame)(void *decoder, k_u8 **inbuf, k_s32 *left_byte, k_u16*outbuf, k_u32 *out_len, k_u32 *chns);
k_s32 (*func_get_frame_info)(void *decoder, void *info);
k_s32 (*func_close_decoder)(void *decoder);
k_s32 (*func_reset_decoder)(void *decoder);
} k_adec_decoder;
```

Members

| Member name            | Description                                    |
|---------------------|-----------------------------------------|
| type                | The decoding protocol type.                          |
| name                | The name of the decoder.                            |
| func_open_decoder   | Open the function pointer of the decoder.                  |
| func_get_frame_info | Function pointer to get audio frame information.              |
| func_close_decoder  | Turn off the function pointer on the decoder.                  |
| func_reset_decoder  | Clear cache buffer, reset function pointer of decoder.  |

Notes

No

Related data types and interfaces

No

#### 3.2.10 K_MAX_DECODER_NAME_LEN

Description

Defines the maximum length of audio decoder names.

Definition

\#define K_MAX_DECODER_NAME_LEN 25

Notes

No

Related data types and interfaces

No

#### 3.2.11 ADEC_MAX_CHN_NUMS

Description

Define the maximum number of decode channels.

Definition

\#define ADEC_MAX_CHN_NUMS 4

Notes

No

Related data types and interfaces

No

#### 3.2.12 k_adec_chn

Description

Define the decoding channel type.

Definition

typedef k_u32 k_adec_chn;

Notes

No

Related data types and interfaces

No

### 3.3 MAPI

The data structure is defined as follows:

[k_handle](#331-k_handle)

#### 3.3.1 k_handle

Description

Define the operation handle.

Definition

typedef k_u32 k_handle;

Related data types and interfaces

No

## 4. Error code {#4-错误码}

### 4.1 Audio Input API Error Codes {#41-音频输入api-错误码}

| Error code | Macro definition                 | Description                        |
|----------|------------------------|-----------------------------|
|0xA0158001| K_ERR_AI_INVALID_DEVID | Audio input device number is invalid          |
|0xA0158002| K_ERR_AI_INVALID_CHNID | Audio input channel number invalid          |
|0xA0158003| K_ERR_AI_ILLEGAL_PARAM | Invalid audio input parameter setting        |
|0xA0158004| K_ERR_AI_NOT_ENABLED   | The audio input device or channel does not enable |
|0xA0158005| K_ERR_AI_NULL_PTR      | Input parameter blank pointer error          |
|0xA0158006| K_ERR_AI_NOT_CFG       | Audio input device property not set      |
|0xA0158007| K_ERR_AI_NOT_SUPPORT   | Operation not supported                  |
|0xA0158008| K_ERR_AI_NOT_PERM      | Operation not allowed                  |
|0xA0158009| K_ERR_AI_NO_MEM        | Memory allocation failed                |
|0xA015800A| K_ERR_AI_NO_BUF        | Audio input cache is insufficient            |
|0xA015800B| K_ERR_AI_BUF_EMPTY     | Audio input cache is empty            |
|0xA015800C| K_ERR_AI_BUF_FULL      | Audio input cache is full            |
|0xA015800D| K_ERR_AI_NOT_READY     | Audio input system not initialized        |
|0xA015800E| K_ERR_AI_BUSY          | Audio input system busy              |

### 4.2 Audio Output API Error Codes {#42-音频输出api-错误码}

| Error code | Macro definition                  | Description                      |
|----------|-------------------------|---------------------------|
|0xA0159001| K_ERR_AO_INVALID_DEV_ID | Audio output device number is invalid        |
|0xA0159002| K_ERR_AO_INVALID_CHN_ID | Audio output channel number invalid        |
|0xA0159003| K_ERR_AO_ILLEGAL_PARAM  | Invalid audio output parameter setting      |
|0xA0159004| K_ERR_AO_NOT_ENABLED    | Audio output device or channel not enabled  |
|0xA0159005| K_ERR_AO_NULL_PTR       | Output blank pointer error            |
|0xA0159006| K_ERR_AO_NOT_CFG        | Audio output device property not set    |
|0xA0159007| K_ERR_AO_NOT_SUPPORT    | Operation not supported              |
|0xA0159008| K_ERR_AO_NOT_PERM       | Operation not allowed                |
|0xA0159009| K_ERR_AO_NO_MEM         | Out of system memory              |
|0xA015900A| K_ERR_AO_NO_BUF         | Audio output cache is insufficient          |
|0xA015900B| K_ERR_AO_BUF_EMPTY      | Audio output cache is empty          |
|0xA015900C| K_ERR_AO_BUF_FULL       | Audio output cache is full          |
|0xA015900D| K_ERR_AO_NOT_READY      | Audio output system not initialized      |
|0xA015900E| K_ERR_AO_BUSY           | Audio output system busy            |
