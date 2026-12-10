---
sidebar_position: 12
---

# K230 video codec API

# 1. Overview

### 1.1. Overview {#11-概述}

Video codec module, support H.264, H.265, JPEG codec.VENC module realizes 2D computing and encoding function, both can be simultaneously enabled or can be operated separately.VDEC module realizes decoding function.

VENC, VENC+2D and VDEC support system binding, but not when 2D is used separately.

### 1.2 Functional description {#12-功能描述}

#### 1.2.1 Video encoding {#121-视频编码}

![encode flow](../../../../../../../docs/CanaanK230/part2/part3/images/9f7f41ea96a97ae9bf514535f6af1622.jpeg)

Figure 1-1 Data encoding flowchart

Typical encoding processes include receiving the input image, blocking and overlapping the image content, encoding the image, and outputting the code stream.

The encoding module consists of the VENC receive channel, encoding channel, 2D receive channel, 2D computing module. The encoding capability and 2D computing capability are shown in the table below.

The green arrows in the data encoding flowchart show the paths for the processes that perform 2D operations separately. The blue arrows show the paths for the processes that perform encoding operations separately. The purple arrows show the paths for the processes that perform 2D operations before encoding.

Table 1-1 Coding Capabilities

| | H264 | HEVC | JPEG |
|---|---|---|---|
| Input format | YUV420 NV12 8bit, ARGB8888, BGRA8888 | YUV420 NV12 8bit, ARGB8888, BGRA8888 | YUV420 NV12 8bit, YUV422 UYVY 8bit, ARGB8888, BGRA8888 |
| Output format | YUV420 H.264 Baseline Profile(BP) ; H.264 Main Profile(MP) ; H.264 High Profile(HP);  H.264 High 10 Profile(HP) | YUV420 HEVC (H.265) Main ; HEVC (H.265) Main 10 Profile | YUV420 and YUV422 JPEG baseline sequential |
| Maximum resolution | 3840x2160 | 3840x2160 | 8192x8192 |
| Bitrate control mode | CBR/VBR/FIXQP | CBR/VBR/FIXQP | FIXQP |
| GOP | I/PFrame | I/PFrame | - |
| Code channel | 4-way | 4-way | 4-way |

Note:H264/HEVC/JPEG4 routes are shared.

Table 1-2 2D Computing Power

| video input format | video output format | Overlay data format | Maximum resolution |
|---|---|---|---|
| I420/NV12/ARGB8888/BGRA8888 | Same input format | ARGB8888/ARGB4444/ARGB1555 | 3840x2160  |

##### 1.2.1.1 Code channels {#1211-编码通道}

The encoding channel serves as a basic container, store multiple user settings of the encoding channel and manage multiple internal resources of the encoding channel. The encoding channel performs image overlay and encoding functions. The 2D module performs image overlay operations, and the encoder module performs image encoding, both of which can be used separately or in conjunction.

![encode channel](../../../../../../../docs/CanaanK230/part2/part3/images/d8ea12750bef3150afebf98c8a4563fd.jpeg)

Figure 1-2 Code channels

##### 1.2.1.2 Bit rate control {#1212-码率控制}

The bit rate controller controls the encoding bit rate.

From the point of view of computer science, the lower the compression ratio of an image, the higher the quality of the compressed image; the higher the compression ratio of an image, the lower the quality of the compressed image. In the case of scene changes, the encoding rate fluctuates greater in order to achieve image quality stability; if the encoding rate is stable, the image quality fluctuates greater.

H264/H265The encoding supports three bitrate control modes: CBR, VBR and FIXQP.

MJPEG only supports FIXQP mode.

###### 1.2.1.2.1 CBR

Constant Bit Rate (CBR) is a bit rate that is constant throughout the encoding time.

###### 1.2.1.2.2 VBR

Variable Bit Rate (VBR) allows the encoding rate to fluctuate over the time of the bit rate statistics, thus ensuring smooth encoding image quality.

###### 1.2.1.2.3 FIXQP

FIXQP fixes the QP value. During the coding statistic time, all encoded image macros have the same QP value, using the user-defined image QP value.

##### 1.2.1.3 GOP structure {#1213-gop结构}

This module only supports Iframe and Pframe

##### 1.2.1.4 2D operations {#1214-2d运算}

The 2D calculation module can overlay OSD on image data, and the OSD mode can overlay 8 regions of image without overlapping each region. Supported OSD formats are:ARGB4444/ARGB1555/ARGB8888。

###### 1.2.1.4.1 Calculation of 2D conversion factors {#12141-2d转换系数的计算}

In OSD overlay operations, if the input video is in YUV format, the OSD layer needs to convert RGB to YUV. The kernel has a set of default conversion factors, and the user can customize a set of 12bit conversion factors if needed.

The conversion formula for RGB to YUV is known as:

![osd formula](../../../../../../../docs/CanaanK230/part2/part3/images/osd_formula.png)

If, 3\*The coefficient in the matrix 3 is multiplied by 256 and rounded to the corresponding conversion factor, 3\*The values in the 1 matrix are the corresponding conversion factors.

For example, the conversion formula for RGB-&#92;&#62;YUV in BT709 LIMITED is:

Y = 0.1826\*R + 0.6142\*G + 0.0620\*B + 16

U = -0.1007\*R - 0.3385\*G + 0.4392\*B + 128

V = 0.4392\*R - 0.3990\*G - 0.0402\*B + 128

obtained, the conversion factor is:{ 47, 157, 16, 16, -26, -86, 112, 128, 112, -102, -10, 128 }

###### 1.2.1.4.2 Configuration of 2D conversion factors {#12142-2d转换系数的配置}

2D conversion factors can be set via user-defined factors interface [kd_mpi_venc_set_2d_custom_coef](#2120-kd_mpi_venc_set_2d_custom_coef) and color gamut configuration interface [kd_mpi_venc_set_2d_color_gamut](#2122-kd_mpi_venc_set_2d_color_gamut) If neither interface is called before the calculation begins, the default coefficient is used for the color space conversion.

##### 1.2.1.5 Limitations {#1215-限制条件}

The following limitations exist in the code operation:

1. If the input data format is YUV420, the physical starting addresses of the image data in the Y, U, and V components must be 4k aligned.
1. If the input data format is NV12, the physical starting address of the image data for Y and UV data must ensure 4k alignment.

The following limitations exist for 2D operations:

1. The physical starting addresses of the source image and the target image in the ddr must be 8byte align.
1. Supports images, ost, frame sizes even.
1. The source and dst addresses of video data in overlay and frame operations must be the same.

The following limitations exist in decoding operations:

1. The physical starting address of each frame of input data requires 4k alignment.

##### 1.2.1.6 Examples of typical coding applications {#1216-编码典型应用举例}

![venc sample flow](../../../../../../../docs/CanaanK230/part2/part3/images/e57bfe4e5657980663f22e7cdef1f182.jpeg)

Figure 1-3 Typical application scenario coding flowchart

#### 1.2.2 Video decoding {#122-视频解码}

Table 12: VPU Decoding Capacity

| | H264 | HEVC | JPEG |
|:--|:--|:--|:--|
| Input format | H.264 Baseline;H.264 Main;H.264 High;H.264 High10;Support interlaced stream | HEVC (H.265) Main/Main10 | JPEG, baseline sequential |
| Output format | YUV420 NV12 | YUV420 NV12 | YUV422 UYVY, YUV420 NV12 |
| Decoding channel | 4-way | 4-way | 4-way |

Note:H264/HEVC/JPEG4 routes are shared.

VDEC supports streaming:

- The K_VDEC_SEND_MODE_STREAM mode allows the user to send a code stream of any length to the decoder at any given time, and the decoder will then identify the frame code stream.H.264/H.265In this mode, the frame is sent to the receiver, and the frame is sent back to the receiver.H.264/H.265Code flow, and cannot expect to start decoding images immediately.

##### 1.2.2.1 Typical applications of decoding {#1221-解码典型应用举例}

![vdec sample flow](../../../../../../../docs/CanaanK230/part2/part3/images/e49f8a05613f3b2524e3dc075009146e.jpeg)

Figure 1-3 Typical application scenario coding flowchart

## 2. API reference {#2-api参考}

### 2.1 Video encoding {#21-视频编码}

The function module provides the following APIs:

- [kd_mpi_venc_create_chn](#211-kd_mpi_venc_create_chn): Create encoded channel.
- [kd_mpi_venc_destory_chn](#212-kd_mpi_venc_destory_chn): Destruction of code channels.
- [kd_mpi_venc_start_chn](#213-kd_mpi_venc_start_chn): Opens the encoding channel to receive the input image.
- [kd_mpi_venc_stop_chn](#214-kd_mpi_venc_stop_chn): Stops the encoding channel from receiving input images.
- [kd_mpi_venc_query_status](#215-kd_mpi_venc_query_status): Query the encoded channel status.
- [kd_mpi_venc_get_stream](#216-kd_mpi_venc_get_stream): Obtains the coded code stream.
- [kd_mpi_venc_release_stream](#217-kd_mpi_venc_release_stream): Release the code stream cache.
- [kd_mpi_venc_send_frame](#218-kd_mpi_venc_send_frame): Supports users sending raw images for encoding.
- [kd_mpi_venc_set_rotaion](#219-kd_mpi_venc_set_rotaion): Sets the angle of rotation of the encoded image.
- [kd_mpi_venc_get_rotaion](#2110-kd_mpi_venc_get_rotaion): Gets the rotation angle of the encoded image.
- [kd_mpi_venc_set_mirror](#2111-kd_mpi_venc_set_mirror): Sets the angle of rotation of the encoded image.
- [kd_mpi_venc_get_mirror](#2112-kd_mpi_venc_get_mirror): Gets the encoded image in reverse mode.
- [kd_mpi_venc_enable_idr](#2113-kd_mpi_venc_enable_idr) Enable IDR frame, generates IDR frame based on GOP interval.
- [kd_mpi_venc_set_2d_mode](#2114-kd_mpi_venc_set_2d_mode): Set 2D operation mode.
- [kd_mpi_venc_get_2d_mode](#2115-kd_mpi_venc_get_2d_mode): Get 2D operational mode.
- [kd_mpi_venc_set_2d_osd_param](#2116-kd_mpi_venc_set_2d_osd_param): Sets the region properties of the OSD in 2D operations.
- [kd_mpi_venc_get_2d_osd_param](#2117-kd_mpi_venc_get_2d_osd_param): Gets the region property of the OSD that is specified in the index in the 2D operation.
- [kd_mpi_venc_set_2d_border_param](#2118-kd_mpi_venc_set_2d_border_param): Sets the box properties in 2D calculations.
- [kd_mpi_venc_get_2d_border_param](#2119-kd_mpi_venc_get_2d_border_param): Gets the box property in 2D calculation.
- [kd_mpi_venc_set_2d_custom_coef](#2120-kd_mpi_venc_set_2d_custom_coef): Sets the image format conversion factor in 2D operations.
- [kd_mpi_venc_get_2d_custom_coef](#2121-kd_mpi_venc_get_2d_custom_coef): Gets the image format conversion factor in 2D computations.
- [kd_mpi_venc_set_2d_color_gamut](#2122-kd_mpi_venc_set_2d_color_gamut): Sets the color space for 2D operations.
- [kd_mpi_venc_get_2d_color_gamut](#2123-kd_mpi_venc_get_2d_color_gamut): Get the color field for 2D operations
- [kd_mpi_venc_attach_2d](#2124-kd_mpi_venc_attach_2d): Link 2D operations to venc.
- [kd_mpi_venc_detach_2d](#2125-kd_mpi_venc_detach_2d): Separate the 2D operation from venc.
- [kd_mpi_venc_send_2d_frame](#2126-kd_mpi_venc_send_2d_frame): Sends a frame of data to the 2D module.
- [kd_mpi_venc_get_2d_frame](#2127-kd_mpi_venc_get_2d_frame): Gets the results of 2D calculations.
- [kd_mpi_venc_start_2d_chn](#2128-kd_mpi_venc_start_2d_chn): Starts 2D channel receiving input image.
- [kd_mpi_venc_stop_2d_chn](#2129-kd_mpi_venc_stop_2d_chn): Stops the 2D channel from receiving input images.
- [kd_mpi_venc_request_idr](#2130-kd_mpi_venc_request_idr) Requests an IDR frame, and generates an IDR frame immediately after the call.
- [kd_mpi_venc_set_h265_sao](#2131-kd_mpi_venc_set_h265_sao): Set the Sao property of the H.265 channel.
- [kd_mpi_venc_get_h265_sao](#2132-kd_mpi_venc_get_h265_sao): Gets the Sao attribute of the H.265 channel.
- [kd_mpi_venc_set_dblk](#2133-kd_mpi_venc_set_dblk): Sets the Deblocking enablement of the protocol encoding channel.
- [kd_mpi_venc_get_dblk](#2134-kd_mpi_venc_get_dblk): Gets the Deblocking state of the protocol encoding channel.
- [kd_mpi_venc_set_roi_attr](#2135-kd_mpi_venc_set_roi_attr): SettingH.264/H.265The ROI property of the channel.
- [kd_mpi_venc_get_roi_attr](#2136-kd_mpi_venc_get_roi_attr): AcquisitionH.264/H.265The ROI property of the channel.
- [kd_mpi_venc_set_h264_entropy](#2137-kd_mpi_venc_set_h264_entropy) The H.264 protocol is a video coding protocol.
- [kd_mpi_venc_get_h264_entropy](#2138-kd_mpi_venc_get_h264_entropy) The H.264 protocol is a video coding protocol.
- [kd_mpi_venc_set_h265_entropy](#2139-kd_mpi_venc_set_h265_entropy) The H.265 protocol is a video coding protocol that is used for video streaming.
- [kd_mpi_venc_get_h265_entropy](#2140-kd_mpi_venc_get_h265_entropy): Gets the entropy coding mode of the H.265 protocol encoding channel.

#### 2.1.1 kd_mpi_venc_create_chn

Description

Create encoded channels.

Syntax

k_s32 kd_mpi_venc_create_chn(k_u32 chn_num, const [k_venc_chn_attr](#3115-k_venc_chn_attr) \*attr);

Parameters

| Parameter name | Description | Input/output |
|---|---|---|
| chn_num  | Encode channel information. Range: &#91;0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, [VENC_MAX_CHN_NUM](#311-venc_max_chn_num))。 | Input      |
| attr     | Encodes the channel attribute pointer.                                                   | Input      |

Return value

| Return value | Description |
|---|---|
| 0      | Success.                        |
| Nonzero    | Failed, see [Error code](#5-错误码)。 |

Chip-specific differences

None.

Requirements

- Header files: mpi_venc_api.h, k_type.h, k_module.h, k_sys_comm.h, k_venc_comm.h
- Library: libvenc.a

Notes

- The channel widths supported by the encoder are shown in the following table:

| H.264/H.265 | JPEG   |       |        |      |     |      |     |
|-------------|--------|-------|--------|------|-----|------|-----|
| WIDTH       | HEIGHT | WIDTH | HEIGHT |      |     |      |     |
| MAX         | MIN    | MAX   | MIN    | MAX  | MIN | MAX  | MIN |
| 4096        | 128    | 4096  | 64     | 8192 | 128 | 8192 | 64  |

Example

None.

Related topics

None.

#### 2.1.2 kd_mpi_venc_destory_chn

Description

Destruction of code channels.

Syntax

k_s32 kd_mpi_venc_destory_chn(k_u32 chn_num);

Parameters

| Parameter name | Description | Input/output |
|---|---|---|
| chn_num  | Coded channel number. Range: &#91;0, [VENC_MAX_CHN_NUM](#311-venc_max_chn_num))。 | Input      |

Return value

| Return value | Description                          |
|---|---|
| 0      | Success.                        |
| Nonzero    | Failed, see [Error code](#5-错误码)。 |

Chip-specific differences

None.

Requirements

- Header files: mpi_venc_api.h, k_type.h, k_module.h, k_sys_comm.h, k_venc_comm.h
- Library: libvenc.a

Notes

- Receiving images must be stopped before destruction, otherwise return fails.

Example

None.

Related topics

[kd_mpi_venc_stop_chn](#214-kd_mpi_venc_stop_chn)

#### 2.1.3 kd_mpi_venc_start_chn

Description

Enables the encoding channel to receive input images.

Syntax

k_s32 kd_mpi_venc_start_chn(k_u32 chn_num);

Parameters

| Parameter name | Description | Input/output |
|---|---|---|
| chn_num | Coded channel number. Range: &#91;0, [VENC_MAX_CHN_NUM](#311-venc_max_chn_num))。 | Input |

Return value

| Return value | Description                          |
|--------|-------------------------------|
| 0      | Success.                        |
| Nonzero    | Failed, see [Error code](#5-错误码)。 |

Chip-specific differences

None.

Requirements

- Header files: mpi_venc_api.h, k_type.h, k_module.h, k_sys_comm.h, k_venc_comm.h
- Library: libvenc.a

Notes

- If the channel is not created, the failure K_ERR_VENC_UNEXIST is returned.
- If the channel has started receiving images, return operations are not allowed if the interface is not called again to specify the number of frames received before stopping receiving images.
- Only after the reception is activated does the encoder start to receive image encoding.

Example

None.

Related topics

[kd_mpi_venc_create_chn](#211-kd_mpi_venc_create_chn)
[kd_mpi_venc_stop_chn](#214-kd_mpi_venc_stop_chn)

#### 2.1.4 kd_mpi_venc_stop_chn

Description

Stops the encoding channel from receiving input images.

Syntax

k_s32 kd_mpi_venc_stop_chn(k_u32 chn_num);

Parameters

| Parameter name | Description | Input/output |
|---|---|---|
| chn_num | Coded channel number. Range: &#91;0, [VENC_MAX_CHN_NUM](#311-venc_max_chn_num))。 | Input |

Return value

| Return value | Description                          |
|--------|-------------------------------|
| 0      | Success.                        |
| Nonzero    | Failed, see [Error code](#5-错误码)。 |

Chip-specific differences

None.

Requirements

- Header files: mpi_venc_api.h, k_type.h, k_module.h, k_sys_comm.h, k_venc_comm.h
- Library: libvenc.a

Notes

- If the channel is not created, the return fails.
- This interface does not judge whether the current stop is accepting, i.e. allows repeated stops without returning errors.
- This interface is used to encode when the encoding channel stops receiving images, which must stop receiving images before the encoding channel is destroyed or reset.
- Calling this interface only stops receiving raw data encoding, and the codestream buffer is not cleared.

Example

None.

Related topics

[kd_mpi_venc_destory_chn](#212-kd_mpi_venc_destory_chn)

#### 2.1.5 kd_mpi_venc_query_status

Description

Query the encoded channel status.

Syntax

k_s32 kd_mpi_venc_query_status(k_u32 chn_num, [k_venc_chn_status](#3115-k_venc_chn_attr) \*status);

Parameters

| Parameter name | Description | Input/output |
|---|---|---|
| chn_num  | Coded channel number. Range: &#91;0, [VENC_MAX_CHN_NUM](#311-venc_max_chn_num))。 | Input |
| status   | The status indicator of the encoded channel.                                                     | Output |

Return value

| Return value | Description |
|---|---|
| 0      | Success.                        |
| Nonzero    | Failed, see [Error code](#5-错误码)。 |

Chip-specific differences

None.

Requirements

- Header files: mpi_venc_api.h, k_type.h, k_module.h, k_sys_comm.h, k_venc_comm.h
- Library: libvenc.a

Notes

- If the channel is not created, the return fails.

Example

None.

Related topics

[kd_mpi_venc_create_chn](#211-kd_mpi_venc_create_chn)

#### 2.1.6 kd_mpi_venc_get_stream

Description

Get the code stream after encoding.

Syntax

k_s32 kd_mpi_venc_get_stream(k_u32 chn_num, [k_venc_stream](#3123-k_venc_stream) \*stream, k_s32 milli_sec);

Parameters

| Parameter name  | Description | Input/output |
|---|---|---|
| chn_num | Coded channel number. Range: &#91;0, [VENC_MAX_CHN_NUM](#311-venc_max_chn_num))。 | Input |
| stream    | Code Stream Structure Pointer. | Output |
| milli_sec | Timeout for the retrieving code stream. Range: &#91;-1, +∞ ) -1: blocked. 0: not blocked. Greater than 0: timeout | Input |

Return value

| Return value | Description                          |
|--------|-------------------------------|
| 0      | Success.                        |
| Nonzero    | Failed, see [Error code](#5-错误码)。 |

Chip-specific differences

None.

Requirements

- Header files: mpi_venc_api.h, k_type.h, k_module.h, k_sys_comm.h, k_venc_comm.h
- Library: libvenc.a

Notes

- If the channel is not created, return fails.
- If the stream is empty, K_ERR_VENC_NULL_PTR is returned.
- If milli_sec is less than -1, return K_ERR_VENC_ILLEGAL_PARAM.

Example

None.

Related topics

[kd_mpi_venc_create_chn](#211-kd_mpi_venc_create_chn)
[kd_mpi_venc_start_chn](#213-kd_mpi_venc_start_chn)

#### 2.1.7 kd_mpi_venc_release_stream

Description

Release the code stream cache.

Syntax

k_s32 kd_mpi_venc_release_stream(k_u32 chn_num, [k_venc_stream](#3123-k_venc_stream) \*stream);

Parameters

| Parameter name | Description | Input/output |
|---|---|---|
| chn_num  | Coded channel number. Range: &#91;0, [VENC_MAX_CHN_NUM](#311-venc_max_chn_num))。 | Input |
| stream   | Code flow structure pointer. | Output |

Return value

| Return value | Description |
|---|---|
| 0      | Success.                        |
| Nonzero    | Failed, see [Error code](#5-错误码)。 |

Chip-specific differences

None.

Requirements

- Header files: mpi_venc_api.h, k_type.h, k_module.h, k_sys_comm.h, k_venc_comm.h
- Library: libvenc.a

Notes

- If the channel is not created, the error code K_ERR_VENC_UNEXIST is returned.
- If the stream is empty, the error code K_ERR_VENC_NULL_PTR is returned.

Example

None.

Related topics

[kd_mpi_venc_create_chn](#211-kd_mpi_venc_create_chn)
[kd_mpi_venc_start_chn](#213-kd_mpi_venc_start_chn)

#### 2.1.8 kd_mpi_venc_send_frame

Description

Supports users sending raw images for encoding.

Syntax

k_s32 kd_mpi_venc_send_frame(k_u32 chn_num, k_video_frame_info \*frame, k_s32 milli_sec);

Parameters

| Parameter name  | Description | Input/output |
|---|---|---|
| chn_num | Coded channel number. Range: &#91;0, [VENC_MAX_CHN_NUM](#311-venc_max_chn_num))。 | Input |
| frame | The raw image information structure pointer, refer to the K230 System Control API Reference. | Input |
| milli_sec | Timeout for sending image. Range: &#91;-1,+∞ ) -1: blocked. 0: non-blocked. &#92;&#62; 0: timeout. | Input |

Return value

| Return value | Description |
|---|---|
| 0      | Success.                        |
| Nonzero    | Failed, see [Error code](#5-错误码)。 |

Chip-specific differences

None.

Requirements

- Header files: mpi_venc_api.h, k_type.h, k_module.h, k_sys_comm.h, k_venc_comm.h
- Library: libvenc.a

Notes

- This interface supports users sending images to the encoding channel.
- If milli_sec is less than -1, return K_ERR_VENC_ILLEGAL_PARAM.
- Calling the interface to send images, the user must ensure that the encoding channel is created and enabled to receive input images.

Example

None.

Related topics

[kd_mpi_venc_create_chn](#211-kd_mpi_venc_create_chn)
[kd_mpi_venc_start_chn](#213-kd_mpi_venc_start_chn)

#### 2.1.9 kd_mpi_venc_set_rotaion

Description

Sets the angle of rotation of the encoded image.

Syntax

k_s32 kd_mpi_venc_set_rotaion(k_u32 chn_num, const [k_rotation](#3112-k_rotation) rotation);

Parameters

| Parameter name | Description | Input/output |
|---|---|---|
| chn_num  | Channel number. Valid range: &#91;0, [VENC_MAX_CHN_NUM](#311-venc_max_chn_num))。 | Input |
| rotation | Rotation angle enumeration. | Input      |

Return value

| Return value | Description                          |
|--------|-------------------------------|
| 0      | Success.                        |
| Nonzero    | On failure, returns [Error code](#5-错误码)。 |

Chip-specific differences

None.

Requirements

- Header files: mpi_venc_api.h, k_type.h, k_module.h, k_sys_comm.h, k_venc_comm.h
- Library: libvenc.a

Notes

None.

Example

None.

Related topics

None.

#### 2.1.10 kd_mpi_venc_get_rotaion

Description

Get the angle of rotation of the encoded image.

Syntax

k_s32 kd_mpi_venc_get_rotaion(k_u32 chn_num, [k_rotation](#3112-k_rotation) \*rotation);

Parameters

| Parameter name | Description | Input/output |
|---|---|---|
| chn_num  | Channel number. Valid range: &#91;0, [VENC_MAX_CHN_NUM](#311-venc_max_chn_num))。 | Input      |
| rotation | Rotate angle enumeration pointer.                                                   | Output      |

Return value

| Return value | Description                          |
|--------|-------------------------------|
| 0      | Success.                        |
| Nonzero    | On failure, returns [Error code](#5-错误码)。 |

Chip-specific differences

None.

Requirements

- Header files: mpi_venc_api.h, k_type.h, k_module.h, k_sys_comm.h, k_venc_comm.h
- Library: libvenc.a

Notes

None.

Example

None.

Related topics

None.

#### 2.1.11 kd_mpi_venc_set_mirror

Description

Sets the angle of rotation of the encoded image.

Syntax

k_s32 kd_mpi_venc_set_mirror(k_u32 chn_num, const [k_venc_mirror](#3113-k_venc_mirror) mirror);

Parameters

| Parameter name | Description | Input/output |
|---|---|---|
| chn_num | Channel number. Range: &#91;0, VENC_MAX_CHN_NUM&#93;. | Input |
| mirror | The way of the flip. | Input |

Return value

| Return value | Description |
|---|---|
| 0      | Success.                        |
| Nonzero    | On failure, returns [Error code](#5-错误码)。 |

Chip-specific differences

None.
Requirements

- Header files: mpi_venc_api.h, k_type.h, k_module.h, k_sys_comm.h, k_venc_comm.h
- Library: libvenc.a

Notes

None.
Example

None.
Related topics

None.

#### 2.1.12 kd_mpi_venc_get_mirror

Description

Sets the angle of rotation of the encoded image.
Syntax

| k_s32 kd_mpi_venc_get_mirror(k_u32 chn_num, [k_venc_mirror](#3113-k_venc_mirror) mirror);|

Parameters

| Parameter name | Description | Input/output |
|---|---|---|
| chn_num | Channel number. Range: &#91;0, VENC_MAX_CHN_NUM&#93;. | Input |
| mirror | The way of the flip. | Output |

Return value

| Return value | Description |
|---|---|
| 0      | Success.                        |
| Nonzero    | On failure, returns [Error code](#5-错误码)。 |

Chip-specific differences

None.
Requirements

- Header files: mpi_venc_api.h, k_type.h, k_module.h, k_sys_comm.h, k_venc_comm.h
- Library: libvenc.a

Notes

None.
Example

None.
Related topics

None.

#### 2.1.13 kd_mpi_venc_enable_idr

Description

Set IDR frame enable.

Syntax

k_s32 kd_mpi_venc_enable_idr(k_u32 chn_num, const k_bool idr_enable);

Parameters

| Parameter name | Description | Input/output |
|---|---|---|
| chn_num  | Channel number. Valid range: &#91;0,  [K_VENC_2D_MAX_CHN_NUM](#311-venc_max_chn_num))。 | Input |
| idr_enable | Whether the IDR frame is enabled. 0: not enabled. 1: enabled. | Input |

Return value

| Return value | Description                          |
|--------|-------------------------------|
| 0      | Success.                        |
| Nonzero    | On failure, returns [Error code](#5-错误码)。 |

Chip-specific differences

None.

Requirements

- Header files: mpi_venc_api.h, k_type.h, k_module.h, k_sys_comm.h, k_venc_comm.h
- Library: libvenc.a

Notes

- This interface needs to be called before the encoding channel is started after the encoding channel has been created.

Example

None.

Related topics

None.

#### 2.1.14 kd_mpi_venc_set_2d_mode

Description

Set 2D calculation mode.

Syntax

k_s32 kd_mpi_venc_set_2d_mode(k_u32 chn_num, const [k_venc_2d_calc_mode](#318-k_venc_2d_calc_mode) mode);

Parameters

| Parameter name | Description | Input/output |
|---|---|---|
| chn_num  | Channel number. Valid range: &#91;0,  [K_VENC_2D_MAX_CHN_NUM](#311-venc_max_chn_num))。 | Input |
| mode     | 2D operation mode enumeration. | Input |

Return value

| Return value | Description |
|---|---|
| 0      | Success.                        |
| Nonzero    | On failure, returns [Error code](#5-错误码)。 |

Chip-specific differences

None.

Requirements

- Header files: mpi_venc_api.h, k_type.h, k_module.h, k_sys_comm.h, k_venc_comm.h
- Library: libvenc.a

Notes

- The current calculation mode does not support K_VENC_2D_CALC_MODE_CSC mode.

Example

None.

Related topics

None.

#### 2.1.15 kd_mpi_venc_get_2d_mode

Description

Get 2D calculation mode.

Syntax

k_s32 kd_mpi_venc_get_2d_mode(k_u32 chn_num, [k_venc_2d_calc_mode](#318-k_venc_2d_calc_mode) \*mode);

Parameters

| Parameter name | Description | Input/output |
|---|---|---|
| chn_num  | Channel number. Valid range: &#91;0,  [K_VENC_2D_MAX_CHN_NUM](#311-venc_max_chn_num))。 | Input |
| mode     | 2D operation mode enumeration pointer.                                                      | Output |

Return value

| Return value | Description                          |
|---|---|
| 0      | Success.                        |
| Nonzero    | On failure, returns [Error code](#5-错误码)。 |

Chip-specific differences

None.

Requirements

- Header files: mpi_venc_api.h, k_type.h, k_module.h, k_sys_comm.h, k_venc_comm.h

- Library: libvenc.a

Notes

- The current calculation mode does not support K_VENC_2D_CALC_MODE_CSC mode.

Example

None.

Related topics

None.

#### 2.1.16 kd_mpi_venc_set_2d_osd_param

Description

Set the region properties of OSD in 2D operations.

Syntax

k_s32 kd_mpi_venc_set_2d_osd_param(k_u32 chn_num, k_u8 index, const [k_venc_2d_osd_attr](#3125-k_venc_2d_osd_attr) \*attr);

Parameters

| Parameter name | Description | Input/output |
|---|---|---|
| chn_num  | Channel number. Valid range: &#91;0,  [K_VENC_2D_MAX_CHN_NUM](#311-venc_max_chn_num))。 | Input |
| index    | OSD region index. Range: &#91;0, [K_VENC_MAX_2D_OSD_REGION_NUM](#312-k_venc_max_2d_osd_region_num))。 | Input |
| attr     | OSD attribute indicator.                                                                               | Input |

Return value

| Return value | Description                          |
|--------|-------------------------------|
| 0      | Success.                        |
| Nonzero    | On failure, returns [Error code](#5-错误码)。 |

Chip-specific differences

None.

Requirements

- Header files: mpi_venc_api.h, k_type.h, k_module.h, k_sys_comm.h, k_venc_comm.h
- Library: libvenc.a

Notes

- If there are n overlapping areas, the index values should be set to 0&#92;~n-1.

Example

None.

Related topics

None.

#### 2.1.17 kd_mpi_venc_get_2d_osd_param

Description

Gets the region properties of the OSD that specifies the index in the 2D operation.

Syntax

k_s32 kd_mpi_venc_get_2d_osd_param(k_u32 chn_num, k_u8 index, const [k_venc_2d_osd_attr](#3125-k_venc_2d_osd_attr) \*attr);

Parameters

| Parameter name | Description | Input/output |
|---|---|---|
| chn_num  | Channel number. Valid range: &#91;0,  [K_VENC_2D_MAX_CHN_NUM](#311-venc_max_chn_num))。 | Input |
| index    | OSD region index. Range: &#91;0, [K_VENC_MAX_2D_OSD_REGION_NUM](#312-k_venc_max_2d_osd_region_num))。 | Input |
| attr     | OSD attribute indicator. | Output |

Return value

| Return value | Description                          |
|--------|-------------------------------|
| 0      | Success.                        |
| Nonzero    | On failure, returns [Error code](#5-错误码)。 |

Chip-specific differences

None.

Requirements

- Header files: mpi_venc_api.h, k_type.h, k_module.h, k_sys_comm.h, k_venc_comm.h
- Library: libvenc.a

Notes

None.

Example

None.

Related topics

None.

#### 2.1.18 kd_mpi_venc_set_2d_border_param

Description

Set the box properties in 2D calculations.

Syntax

k_s32 kd_mpi_venc_set_2d_border_param(k_u32 chn_num, k_u8 index, const [k_venc_2d_border_attr](#3126-k_venc_2d_border_attr) \*attr);

Parameters

| Parameter name | Description | Input/output |
|---|---|---|
| chn_num  | Channel number. Valid range: &#91;0,  [K_VENC_2D_MAX_CHN_NUM](#311-venc_max_chn_num))。        | Input |
| index    | The values are taken from the range: &#91;0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23 [K_VENC_MAX_2D_BORDER_NUM](#313-k_venc_max_2d_border_num))。 | Input |
| attr     | Box property pointer. | Input |

Return value

| Return value | Description                          |
|--------|-------------------------------|
| 0      | Success.                        |
| Nonzero    | On failure, returns [Error code](#5-错误码)。 |

Chip-specific differences

None.

Requirements

- Header files: mpi_venc_api.h, k_type.h, k_module.h, k_sys_comm.h, k_venc_comm.h
- Library: libvenc.a

Notes

- If there are n boxes, the index values should be set to 0&#92;~n-1.

Example

None.

Related topics

None.

#### 2.1.19 kd_mpi_venc_get_2d_border_param

Description

Gets the box properties in 2D calculations.

Syntax

k_s32 kd_mpi_venc_get_2d_border_param(k_u32 chn_num, k_u8 index, [k_venc_2d_border_attr](#3126-k_venc_2d_border_attr) \*attr);

Parameters

| Parameter name | Description | Input/output |
|---|---|---|
| chn_num  | Channel number. Valid range: &#91;0,  [K_VENC_2D_MAX_CHN_NUM](#311-venc_max_chn_num))。 | Input |
| index    | The values are taken from the range: &#91;0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23 [K_VENC_MAX_2D_BORDER_NUM](#313-k_venc_max_2d_border_num))。 | Input |
| attr     | Box property pointer. | Output |

Return value

| Return value | Description |
|---|---|
| 0      | Success.                        |
| Nonzero    | On failure, returns [Error code](#5-错误码)。 |

Chip-specific differences

None.

Requirements

- Header files: mpi_venc_api.h, k_type.h, k_module.h, k_sys_comm.h, k_venc_comm.h
- Library: libvenc.a

Notes

None.

Example

None.

Related topics

None.

#### 2.1.20 kd_mpi_venc_set_2d_custom_coef

Description

Sets the image format conversion factor in 2D calculations.

Syntax

k_s32 kd_mpi_venc_set_2d_custom_coef(k_u32 chn_num, const k_s16 \*coef);

Parameters

| Parameter name | Description | Input/output |
|---|---|---|
| chn_num  | Channel number. Valid range: &#91;0,  [K_VENC_2D_MAX_CHN_NUM](#311-venc_max_chn_num))。 | Input |
| coef     | Conversion factor pointer. References [Calculation of 2D conversion factors](#12141-2d转换系数的计算)                    | Input |

Return value

| Return value | Description |
|---|---|
| 0      | Success.                        |
| Nonzero    | On failure, returns [Error code](#5-错误码)。 |

Chip-specific differences

None.

Requirements

- Header files: mpi_venc_api.h, k_type.h, k_module.h, k_sys_comm.h, k_venc_comm.h
- Library: libvenc.a

Notes

- The kernel state has a set of default conversion factors, and if custom conversion factors are required, they can be configured through this interface.
- This interface call should be made after setting the calculation mode.
- Conversion factors are described in detail in [Calculation of 2D conversion factors](#12141-2d转换系数的计算)
- When the operation mode is K_VENC_2D_CALC_MODE_BORDER, the conversion factor is not applied and the interface will fail.

Example

None.

Related topics

[kd_mpi_venc_set_2d_mode](#2114-kd_mpi_venc_set_2d_mode)

#### 2.1.21 kd_mpi_venc_get_2d_custom_coef

Description

Get the image format conversion factor in 2D calculations.

Syntax

k_s32 kd_mpi_venc_get_2d_custom_coef(k_u32 chn_num, k_s16 \*coef);

Parameters

| Parameter name | Description | Input/output |
|---|---|---|
| chn_num  | Channel number. Valid range: &#91;0,  [K_VENC_2D_MAX_CHN_NUM](#311-venc_max_chn_num))。 | Input |
| coef     | Conversion factor pointer. References [Calculation of 2D conversion factors](#12141-2d转换系数的计算)  | Output |

Return value

| Return value | Description                          |
|--------|-------------------------------|
| 0      | Success.                        |
| Nonzero    | On failure, returns [Error code](#5-错误码)。 |

Chip-specific differences

None.

Requirements

- Header files: mpi_venc_api.h, k_type.h, k_module.h, k_sys_comm.h, k_venc_comm.h
- Library: libvenc.a

Notes

- This interface call should be made after setting the calculation mode.
- When the operation mode is K_VENC_2D_CALC_MODE_BORDER, the conversion factor is not applied and the interface will fail.

Example

None.

Related topics

None.

#### 2.1.22 kd_mpi_venc_set_2d_color_gamut

Description

Set the color space for 2D operations.

Syntax

k_s32 kd_mpi_venc_set_2d_color_gamut(k_u32 chn_num, const [k_venc_2d_color_gamut](#3114-k_venc_2d_color_gamut) color_gamut);

Parameters

| Parameter name    | Description | Input/output |
|---|---|---|
| chn_num     | Channel number. Valid range: &#91;0,  [K_VENC_2D_MAX_CHN_NUM](#311-venc_max_chn_num))。 | Input |
| color_gamut | Color gamut enumeration. | Input |

Return value

| Return value | Description                          |
|--------|-------------------------------|
| 0      | Success.                        |
| Nonzero    | On failure, returns [Error code](#5-错误码)。 |

Chip-specific differences

None.

Requirements

- Header files: mpi_venc_api.h, k_type.h, k_module.h, k_sys_comm.h, k_venc_comm.h
- Library: libvenc.a

Notes

- The kernel state has a set of default conversion factors, and if custom conversion factors are required, they can be configured through this interface.
- This interface call should be made after setting the calculation mode.
- When the operation mode is K_VENC_2D_CALC_MODE_BORDER, color spaces are not applied and calls to this interface will result in errors.

Example

None.

Related topics

None.

#### 2.1.23 kd_mpi_venc_get_2d_color_gamut

Description

Get the color space for 2D operations.

Syntax

k_s32 kd_mpi_venc_get_2d_color_gamut(k_u32 chn_num, [k_venc_2d_color_gamut](#3114-k_venc_2d_color_gamut) \*color_gamut);

Parameters

| Parameter name    | Description | Input/output |
|---|---|---|
| chn_num     | Channel number. Valid range: &#91;0,  [K_VENC_2D_MAX_CHN_NUM](#311-venc_max_chn_num))。 | Input |
| color_gamut | Color space enumeration pointer. | Output |

Return value

| Return value | Description |
|---|---|
| 0      | Success.                        |
| Nonzero    | On failure, returns [Error code](#5-错误码)。 |

Chip-specific differences

None.

Requirements

- Header files: mpi_venc_api.h, k_type.h, k_module.h, k_sys_comm.h, k_venc_comm.h
- Library: libvenc.a

Notes

- The kernel state has a set of default conversion factors, and if custom conversion factors are required, they can be configured through this interface.
- This interface call should be made after setting the calculation mode.
- When the operation mode is K_VENC_2D_CALC_MODE_BORDER, color spaces are not applied and calls to this interface will result in errors.

Example

None.

Related topics

None.

#### 2.1.24 kd_mpi_venc_attach_2d

Description

2D operations are associated with venc.

Syntax

k_s32 kd_mpi_venc_attach_2d(k_u32 chn_num);

Parameters

| Parameter name | Description | Input/output |
|---|---|---|
| chn_num  | Channel number. Valid range: &#91;0,  [K_VENC_2D_MAX_CHN_NUM](#311-venc_max_chn_num))。 | Input |

Return value

| Return value | Description |
|---|---|
| 0      | Success.                        |
| Nonzero    | On failure, returns [Error code](#5-错误码)。 |

Chip-specific differences

None.

Requirements

- Header files: mpi_venc_api.h, k_type.h, k_module.h, k_sys_comm.h, k_venc_comm.h
- Library: libvenc.a

Notes

- Currently, binding only supports the same mode of encoding channel number and 2D calculation channel number. Only the first 3 encoding supports attach 2D operation.

Example

None.

Related topics

None.

#### 2.1.25 kd_mpi_venc_detach_2d

Description

Separate the 2D operations from venc.

Syntax

k_s32 kd_mpi_venc_detach_2d(k_u32 chn_num);

Parameters

| Parameter name | Description | Input/output |
|---|---|---|
| chn_num  | 2D operation channel number. Range: &#91;0,  [K_VENC_2D_MAX_CHN_NUM](#311-venc_max_chn_num))。 | Input |

Return value

| Return value | Description |
|---|---|
| 0      | Success.                        |
| Nonzero    | On failure, returns [Error code](#5-错误码)。 |

Chip-specific differences

None.

Requirements

- Header files: mpi_venc_api.h, k_type.h, k_module.h, k_sys_comm.h, k_venc_comm.h
- Library: libvenc.a

Notes

- To call the interface, the user needs to ensure that the encoding channel has been stopped.

Example

None.

Related topics

[kd_mpi_venc_stop_chn](#214-kd_mpi_venc_stop_chn)

#### 2.1.26 kd_mpi_venc_send_2d_frame

Description

Sends a frame of data to the 2D module.

Syntax

| k_s32 kd_mpi_venc_send_2d_frame(k_u32 chn_num, const k_video_frame_info \*frame, k_s32 milli_sec);

Parameters

| Parameter name  | Description | Input/output |
|---|---|---|
| chn_num | 2D operation channel number, value range &#91;0, [K_VENC_2D_MAX_CHN_NUM](#311-venc_max_chn_num))。 | Input |
| frame | The raw image information structure pointer, refer to the K230 System Control API Reference. | Input |
| milli_sec | Timeout for sending image. Range: &#91;-1,+∞ ) -1: blocked. 0: non-blocked. &#92;&#62; 0: timeout. | Input |

Return value

| Return value | Description |
|---|---|
| 0      | Success.                      |
| Nonzero    | On failure, returns [Error code](#5-错误码) |

Chip-specific differences

None.

Requirements

- Header files: mpi_venc_api.h, k_type.h, k_module.h, k_sys_comm.h, k_venc_comm.h
- Library: libvenc.a

Notes

- This interface is only used in scenarios with a single 2D operation, scenarios with encoding after 2D operations require an interface to send graphics using venc [kd_mpi_venc_send_frame](#218-kd_mpi_venc_send_frame)。

Example

None.

Related topics

[kd_mpi_venc_send_frame](#218-kd_mpi_venc_send_frame)

#### 2.1.27 kd_mpi_venc_get_2d_frame

Description

Get 2D calculation results.

Syntax

k_s32 kd_mpi_venc_get_2d_frame(k_u32 chn_num, k_video_frame_info \*frame, k_s32 milli_sec);

Parameters

| Parameter name  | Description | Input/output |
|---|---|---|
| chn_num | 2D operation channel number, value range &#91;0, [K_VENC_2D_MAX_CHN_NUM](#311-venc_max_chn_num))。 | Input  |
| frame | Output image information structure pointers, refer to K230 System Control API Reference.                          | Input |
| milli_sec | Timeout for sending image. Range: &#91;-1,+∞ ) -1: blocked. 0: non-blocked. &#92;&#62; 0: timeout. | Input |

Return value

| Return value | Description                          |
|--------|-------------------------------|
| 0      | Success.                        |
| Nonzero    | On failure, returns [Error code](#5-错误码)。 |

Chip-specific differences

None.

Requirements

- Header files: mpi_venc_api.h, k_type.h, k_module.h, k_sys_comm.h, k_venc_comm.h
- Library: libvenc.a

Notes

- This interface is only used in scenarios with single 2D operations, scenarios with encoding after 2D operations, and the encoded code stream is required [kd_mpi_venc_get_stream](#216-kd_mpi_venc_get_stream)

Example

None.

Related topics

[kd_mpi_venc_get_stream](#216-kd_mpi_venc_get_stream)

#### 2.1.28 kd_mpi_venc_start_2d_chn

Description

Starts 2D channel receiving input image.

Syntax

k_s32 kd_mpi_venc_start_2d_chn(k_u32 chn_num);

Parameters

| Parameter name | Description | Input/output |
|---|---|---|
| chn_num  | 2D operation channel number, value range &#91;0, [K_VENC_2D_MAX_CHN_NUM](#311-venc_max_chn_num))。 | Input      |

Return value

| Return value | Description                          |
|--------|-------------------------------|
| 0      | Success.                        |
| Nonzero    | On failure, returns [Error code](#5-错误码)。 |

Chip-specific differences

None.

Requirements

- Header files: mpi_venc_api.h, k_type.h, k_module.h, k_sys_comm.h, k_venc_comm.h

Notes

- This interface is only used in scenarios with single 2D operations, and is called in scenarios with VENC+2D. [kd_mpi_venc_start_chn](#213-kd_mpi_venc_start_chn)

Example

None.

Related topics

[kd_mpi_venc_start_chn](#213-kd_mpi_venc_start_chn)

#### 2.1.29 kd_mpi_venc_stop_2d_chn

Description

Stops the 2D channel from receiving input images.

Syntax

k_s32 kd_mpi_venc_stop_2d_chn(k_u32 chn_num);

Parameters

| Parameter name | Description | Input/output |
|---|---|---|
| chn_num | 2D operation channel number, value range &#91;0, [K_VENC_2D_MAX_CHN_NUM](#311-venc_max_chn_num))。 | Input |

Return value

| Return value | Description                          |
|--------|-------------------------------|
| 0      | Success.                        |
| Nonzero    | On failure, returns [Error code](#5-错误码)。 |

Chip-specific differences

None.

Requirements

- Header files: mpi_venc_api.h, k_type.h, k_module.h, k_sys_comm.h, k_venc_comm.h
- Library: libvenc.a

Notes

None.

Example

None.

Related topics

None.

#### 2.1.30 kd_mpi_venc_request_idr

Description

Requesting an IDR frame, which produces an IDR frame immediately after the call.

Syntax

k_s32 kd_mpi_venc_request_idr(k_u32 chn_num);

Parameters

| Parameter name | Description | Input/output |
|---|---|---|
| chn_num  | Channel number. Valid range: &#91;0,  [K_VENC_2D_MAX_CHN_NUM](#311-venc_max_chn_num))。 | Input |

Return value

| Return value | Description                          |
|--------|-------------------------------|
| 0      | Success.                        |
| Nonzero    | On failure, returns [Error code](#5-错误码)。 |

Chip-specific differences

None.

Requirements

- Header files: mpi_venc_api.h, k_type.h, k_module.h, k_sys_comm.h, k_venc_comm.h
- Library: libvenc.a

Notes

None.

Example

None.

Related topics

None.

#### 2.1.31 kd_mpi_venc_set_h265_sao

Description

Set the Sao property of the H.265 channel.

Syntax

k_s32 kd_mpi_venc_set_h265_sao(k_u32 chn_num, const [k_venc_h265_sao](#3127-k_venc_h265_sao) *h265_sao);

Parameters

| Parameter name | Description | Input/output |
|---|---|---|
| chn_num  | Channel number. Valid range: &#91;0,  [K_VENC_2D_MAX_CHN_NUM](#311-venc_max_chn_num))。 | Input |
| h265_sao | H.265 protocol encoding channels Sao configuration. | Input |

Return value

| Return value | Description                          |
|--------|-------------------------------|
| 0      | Success.                        |
| Nonzero    | On failure, returns [Error code](#5-错误码)。 |

Chip-specific differences

None.

Requirements

- Header files: mpi_venc_api.h, k_type.h, k_module.h, k_sys_comm.h, k_venc_comm.h
- Library: libvenc.a

Notes

- This interface needs to be called before the encoding channel is started after the encoding channel has been created.

Example

None.

Related topics

None.

#### 2.1.32 kd_mpi_venc_get_h265_sao

Description

Gets the Sao property of the H.265 channel.

Syntax

k_s32 kd_mpi_venc_get_h265_sao(k_u32 chn_num, [k_venc_h265_sao](#3127-k_venc_h265_sao) *h265_sao);

Parameters

| Parameter name | Description | Input/output |
|---|---|---|
| chn_num  | Channel number. Valid range: &#91;0,  [K_VENC_2D_MAX_CHN_NUM](#311-venc_max_chn_num))。 | Input |
| h265_sao | H.265 protocol encoding channels Sao configuration. | Output |

Return value

| Return value | Description                          |
|--------|-------------------------------|
| 0      | Success.                        |
| Nonzero    | On failure, returns [Error code](#5-错误码)。 |

Chip-specific differences

None.

Requirements

- Header files: mpi_venc_api.h, k_type.h, k_module.h, k_sys_comm.h, k_venc_comm.h
- Library: libvenc.a

Notes

None.

Example

None.

Related topics

None.

#### 2.1.33 kd_mpi_venc_set_dblk

Description

SettingH.264/H.265Deblocking of the protocol encoding channels enables.

Syntax

k_s32 kd_mpi_venc_set_dblk(k_u32 chn_num, const k_bool dblk_en);

Parameters

| Parameter name | Description | Input/output |
|---|---|---|
| chn_num  | Channel number. Valid range: &#91;0,  [K_VENC_2D_MAX_CHN_NUM](#311-venc_max_chn_num))。 | Input |
| dblk_en | Whether to enable deblocking. K_TRUE: Enable. K_FALSE: Do not enable. Default enable. | Input |

Return value

| Return value | Description                          |
|--------|-------------------------------|
| 0      | Success.                        |
| Nonzero    | On failure, returns [Error code](#5-错误码)。 |

Chip-specific differences

None.

Requirements

- Header files: mpi_venc_api.h, k_type.h, k_module.h, k_sys_comm.h, k_venc_comm.h
- Library: libvenc.a

Notes

- This interface needs to be called before the encoding channel is started after the encoding channel has been created.

Example

None.

Related topics

None.

#### 2.1.34 kd_mpi_venc_get_dblk

Description

AcquisitionH.264/H.265The Deblocking state of the protocol encoding channel.

Syntax

k_s32 kd_mpi_venc_get_dblk(k_u32 chn_num, k_bool *dblk_en);

Parameters

| Parameter name | Description | Input/output |
|---|---|---|
| chn_num  | Channel number. Valid range: &#91;0,  [K_VENC_2D_MAX_CHN_NUM](#311-venc_max_chn_num))。 | Input |
| dblk_en | Whether to enable deblocking. K_TRUE: Enable. K_FALSE: Do not enable. Default enable. | Output |

Return value

| Return value | Description                          |
|--------|-------------------------------|
| 0      | Success.                        |
| Nonzero    | On failure, returns [Error code](#5-错误码)。 |

Chip-specific differences

None.

Requirements

- Header files: mpi_venc_api.h, k_type.h, k_module.h, k_sys_comm.h, k_venc_comm.h
- Library: libvenc.a

Notes

None.

Example

None.

Related topics

None.

#### 2.1.35 kd_mpi_venc_set_roi_attr

Description

SettingH.264/H.265The ROI property of the channel.

Syntax

k_s32 kd_mpi_venc_set_roi_attr(k_u32 chn_num, const [k_venc_roi_attr](#3129-k_venc_roi_attr) *roi_attr);

Parameters

| Parameter name | Description | Input/output |
|---|---|---|
| chn_num  | Channel number. Valid range: &#91;0,  [K_VENC_2D_MAX_CHN_NUM](#311-venc_max_chn_num))。 | Input |
| dblk_en | Whether to enable deblocking. K_TRUE: Enable. K_FALSE: Do not enable. Default enable. | Input |

Return value

| Return value | Description                          |
|--------|-------------------------------|
| 0      | Success.                        |
| Nonzero    | On failure, returns [Error code](#5-错误码)。 |

Chip-specific differences

None.

Requirements

- Header files: mpi_venc_api.h, k_type.h, k_module.h, k_sys_comm.h, k_venc_comm.h
- Library: libvenc.a

Notes

- This interface needs to be called before the encoding channel is started after the encoding channel has been created.

Example

None.

Related topics

None.

#### 2.1.36 kd_mpi_venc_get_roi_attr

Description

AcquisitionH.264/H.265The ROI property of the channel.

Syntax

k_s32 kd_mpi_venc_get_roi_attr(k_u32 chn_num, [k_venc_roi_attr](#3129-k_venc_roi_attr) *roi_attr);

Parameters

| Parameter name | Description | Input/output |
|---|---|---|
| chn_num  | Channel number. Valid range: &#91;0,  [K_VENC_2D_MAX_CHN_NUM](#311-venc_max_chn_num))。 | Input |
| dblk_en | Whether to enable deblocking. K_TRUE: Enable. K_FALSE: Do not enable. Default enable. | Output |

Return value

| Return value | Description                          |
|--------|-------------------------------|
| 0      | Success.                        |
| Nonzero    | On failure, returns [Error code](#5-错误码)。 |

Chip-specific differences

None.

Requirements

- Header files: mpi_venc_api.h, k_type.h, k_module.h, k_sys_comm.h, k_venc_comm.h
- Library: libvenc.a

Notes

None.

Example

None.

Related topics

None.

#### 2.1.37 kd_mpi_venc_set_h264_entropy

Description

Sets the entropy encoding mode for the H.264 protocol encoding channel.

Syntax

k_s32 kd_mpi_venc_set_h264_entropy(k_u32 chn_num, const [k_venc_h264_entropy](#3130-k_venc_h264_entropy) *h264_entropy);

Parameters

| Parameter name | Description | Input/output |
|---|---|---|
| chn_num  | Channel number. Valid range: &#91;0,  [K_VENC_2D_MAX_CHN_NUM](#311-venc_max_chn_num))。 | Input |
| h264_entropy | The entropy coding mode of the H.264 protocol encoding channel. | Input |

Return value

| Return value | Description                          |
|--------|-------------------------------|
| 0      | Success.                        |
| Nonzero    | On failure, returns [Error code](#5-错误码)。 |

Chip-specific differences

None.

Requirements

- Header files: mpi_venc_api.h, k_type.h, k_module.h, k_sys_comm.h, k_venc_comm.h
- Library: libvenc.a

Notes

- This interface needs to be called before the encoding channel is started after the encoding channel has been created.

Example

None.

Related topics

None.

#### 2.1.38 kd_mpi_venc_get_h264_entropy

Description

Gets the entropy encoding mode for the H.264 protocol encoding channel.

Syntax

k_s32 kd_mpi_venc_get_h264_entropy(k_u32 chn_num, [k_venc_h264_entropy](#3130-k_venc_h264_entropy) *h264_entropy);

Parameters

| Parameter name | Description | Input/output |
|---|---|---|
| chn_num  | Channel number. Valid range: &#91;0,  [K_VENC_2D_MAX_CHN_NUM](#311-venc_max_chn_num))。 | Input |
| h264_entropy | The entropy coding mode of the H.264 protocol encoding channel. | Output |

Return value

| Return value | Description                          |
|--------|-------------------------------|
| 0      | Success.                        |
| Nonzero    | On failure, returns [Error code](#5-错误码)。 |

Chip-specific differences

None.

Requirements

- Header files: mpi_venc_api.h, k_type.h, k_module.h, k_sys_comm.h, k_venc_comm.h
- Library: libvenc.a

Notes

None.

Example

None.

Related topics

None.

#### 2.1.39 kd_mpi_venc_set_h265_entropy

Description

Sets the entropy encoding mode for the H.265 protocol encoding channel.

Syntax

k_s32 kd_mpi_venc_set_h265_entropy(k_u32 chn_num, const [k_venc_h265_entropy](#3131-k_venc_h265_entropy) *h265_entropy);

Parameters

| Parameter name | Description | Input/output |
|---|---|---|
| chn_num  | Channel number. Valid range: &#91;0,  [K_VENC_2D_MAX_CHN_NUM](#311-venc_max_chn_num))。 | Input |
| h265_entropy | The entropy coding mode of the H.265 protocol encoding channel. | Input |

Return value

| Return value | Description                          |
|--------|-------------------------------|
| 0      | Success.                        |
| Nonzero    | On failure, returns [Error code](#5-错误码)。 |

Chip-specific differences

None.

Requirements

- Header files: mpi_venc_api.h, k_type.h, k_module.h, k_sys_comm.h, k_venc_comm.h
- Library: libvenc.a

Notes

- This interface needs to be called before the encoding channel is started after the encoding channel has been created.

Example

None.

Related topics

None.

#### 2.1.40 kd_mpi_venc_get_h265_entropy

Description

Gets the entropy encoding mode for the H.265 protocol encoding channel.

Syntax

k_s32 kd_mpi_venc_get_h265_entropy(k_u32 chn_num, [k_venc_h265_entropy](#3131-k_venc_h265_entropy) *h265_entropy);

Parameters

| Parameter name | Description | Input/output |
|---|---|---|
| chn_num  | Channel number. Valid range: &#91;0,  [K_VENC_2D_MAX_CHN_NUM](#311-venc_max_chn_num))。 | Input |
| h265_entropy | The entropy coding mode of the H.265 protocol encoding channel. | Output |

Return value

| Return value | Description                          |
|--------|-------------------------------|
| 0      | Success.                        |
| Nonzero    | On failure, returns [Error code](#5-错误码)。 |

Chip-specific differences

None.

Requirements

- Header files: mpi_venc_api.h, k_type.h, k_module.h, k_sys_comm.h, k_venc_comm.h
- Library: libvenc.a

Notes

None.

Example

None.

Related topics

None.

### 2.2 Video decoding {#22-视频解码}

The function module provides the following APIs:

- [kd_mpi_vdec_create_chn](#221-kd_mpi_vdec_create_chn): Creates a video decoding channel.
- [kd_mpi_vdec_destroy_chn](#222-kd_mpi_vdec_destroy_chn): Destruction of video decoding channels.
- [kd_mpi_vdec_start_chn](#223-kd_mpi_vdec_start_chn): Enable video decoding channel.
- [kd_mpi_vdec_stop_chn](#224-kd_mpi_vdec_stop_chn): Stops the video decoding channel.
- [kd_mpi_vdec_query_status](#225-kd_mpi_vdec_query_status) The decoder stops receiving the code stream sent by the user.
- [kd_mpi_vdec_send_stream](#226-kd_mpi_vdec_send_stream): Sends code stream data to the video decoding channel.
- [kd_mpi_vdec_get_frame](#227-kd_mpi_vdec_get_frame): Gets the decoded image of the video decoding channel.
- [kd_mpi_vdec_release_frame](#228-kd_mpi_vdec_release_frame): Gets the decoded image of the video decoding channel.
- [kd_mpi_vdec_set_downscale](#229-kd_mpi_vdec_set_downscale): Sets the image to be scaled in the decode output (specify length/width or proportion).
- [kd_mpi_vdec_set_rotation](#2210-kd_mpi_vdec_set_rotation): Sets the decoding rotation angle.

#### 2.2.1 kd_mpi_vdec_create_chn

Description

Create a video decoding channel.

Syntax

k_s32 kd_mpi_vdec_create_chn(k_u32 chn_num, const [k_vdec_chn_attr](#323-k_vdec_chn_attr) \*attr);

Parameters

| Parameter name | Description | Input/output |
|---|---|---|
| chn_num  | Encode channel information. Range: &#91;0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, [K_VDEC_MAX_CHN_NUM](#321-k_vdec_max_chn_num))。 | Input |
| attr     | Decodes the channel attribute pointer. | Input |

Return value

| Return value | Description                          |
|--------|-------------------------------|
| 0      | Success.                        |
| Nonzero    | Failed, see [Error code](#5-错误码)。 |

Chip-specific differences

None.

Requirements

- Header files: mpi_vdec_api.h, k_type.h, k_module.h, k_sys_comm.h, k_vdec_comm.h
- Library: libvdec.a

Notes

None.

Example

None.

Related topics

None.

#### 2.2.2 kd_mpi_vdec_destroy_chn

Description

Destroy video decoding channels.

Syntax

k_s32 kd_mpi_vdec_destroy_chn(k_u32 chn_num);

Parameters

| Parameter name | Description  | Input/output |
|---|---|---|
| chn_num  | Encode channel information. Range: &#91;0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, [K_VDEC_MAX_CHN_NUM](#321-k_vdec_max_chn_num))。 | Input |

Return value

| Return value | Description                          |
|--------|-------------------------------|
| 0      | Success.                        |
| Nonzero    | Failed, see [Error code](#5-错误码)。 |

Chip-specific differences

None.

Requirements

- Header files: mpi_vdec_api.h, k_type.h, k_module.h, k_sys_comm.h, k_vdec_comm.h
- Library: libvdec.a

Notes

None.

Example

None.

Related topics

None.

#### 2.2.3 kd_mpi_vdec_start_chn

Description

Turn on the video decoding channel.

Syntax

k_s32 kd_mpi_vdec_start_chn(k_u32 chn_num);

Parameters

| Parameter name | Description | Input/output |
|---|---|---|
| chn_num  | Encode channel information. Range: &#91;0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, [K_VDEC_MAX_CHN_NUM](#321-k_vdec_max_chn_num))。 | Input |

Return value

| Return value | Description                          |
|--------|-------------------------------|
| 0      | Success.                        |
| Nonzero    | Failed, see [Error code](#5-错误码)。 |

Chip-specific differences

None.

Requirements

- Header files: mpi_vdec_api.h, k_type.h, k_module.h, k_sys_comm.h, k_vdec_comm.h
- Library: libvdec.a

Notes

None.

Example

None.

Related topics

None.

#### 2.2.4 kd_mpi_vdec_stop_chn

Description

Stops the video decoding channel.

Syntax

k_s32 kd_mpi_vdec_stop_chn(k_u32 chn_num);

Parameters

| Parameter name | Description | Input/output |
|---|---|---|
| chn_num  | Encode channel information. Range: &#91;0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, [K_VDEC_MAX_CHN_NUM](#321-k_vdec_max_chn_num))。 | Input |

Return value

| Return value | Description                          |
|--------|-------------------------------|
| 0      | Success.                        |
| Nonzero    | Failed, see [Error code](#5-错误码)。 |

Chip-specific differences

None.

Requirements

- Header files: mpi_vdec_api.h, k_type.h, k_module.h, k_sys_comm.h, k_vdec_comm.h
- Library: libvdec.a

Notes

None.

Example

None.

Related topics

None.

#### 2.2.5 kd_mpi_vdec_query_status

Description

Query the decode channel status.

Syntax

k_s32 kd_mpi_vdec_query_status(k_u32 chn_num, [k_vdec_chn_status](#324-k_vdec_chn_status) \*status);

Parameters

| Parameter name | Description | Input/output |
|---|---|---|
| chn_num  | Encode channel information. Range: &#91;0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, [K_VDEC_MAX_CHN_NUM](#321-k_vdec_max_chn_num))。 | Input |
| status   | Video decoding channel state structure pointer.                                               | Output |

Return value

| Return value | Description                          |
|--------|-------------------------------|
| 0      | Success.                        |
| Nonzero    | Failed, see [Error code](#5-错误码)。 |

Chip-specific differences

None.

Requirements

- Header files: mpi_vdec_api.h, k_type.h, k_module.h, k_sys_comm.h, k_vdec_comm.h
- Library: libvdec.a

Notes

None.

Example

None.

Related topics

None.

#### 2.2.6 kd_mpi_vdec_send_stream

Description

Sends stream data to the video decoding channel.

Syntax

k_s32 kd_mpi_vdec_send_stream(k_u32 chn_num, const [k_vdec_stream](#326-k_vdec_stream) \*stream, k_s32 milli_sec);

Parameters

| Parameter name  | Description | Input/output |
|---|---|---|
| chn_num   | Encode channel information. Range: &#91;0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, [K_VDEC_MAX_CHN_NUM](#321-k_vdec_max_chn_num))。 | Input |
| stream    | Decode stream data pointer. | Input |
| milli_sec | The code flow mode indicator. Range of values: -1: blocked. 0: non-blocked. Positive: timeout, no upper limit, in ms. | Input |

Return value

| Return value | Description                          |
|--------|-------------------------------|
| 0      | Success.                        |
| Nonzero    | Failed, see [Error code](#5-错误码)。 |

Chip-specific differences

No

Requirements

- Header files: mpi_vdec_api.h, k_type.h, k_module.h, k_sys_comm.h, k_vdec_comm.h
- Library: libvdec.a

Notes

No

Example

No

Related topics

No

#### 2.2.7 kd_mpi_vdec_get_frame

Description

Gets the decode image of the video decoding channel.

Syntax

k_s32 kd_mpi_vdec_get_frame(k_u32 chn_num, k_video_frame_info \*frame_info, [k_vdec_supplement_info](#327-k_vdec_supplement_info) \*supplement, k_s32 milli_sec);

Parameters

| Parameter name   | Description | Input/output |
|---|---|---|
| chn | Encode channel information. Range: &#91;0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, [K_VDEC_MAX_CHN_NUM](#321-k_vdec_max_chn_num)(Input) |
| frame_info | For information on the decoded image obtained, refer to the K230 System Control API Reference.| Output |
| supplement | The decoded image obtained supplements the information. | Output |
| milli_sec  | The code flow mode indicator. Range of values: -1: blocked. 0: non-blocked. Positive: timeout, no upper limit, in ms. Dynamic property. | Input |

Return value

| Return value | Description                          |
|--------|-------------------------------|
| 0      | Success.                        |
| Nonzero    | Failed, see [Error code](#5-错误码)。 |

Chip-specific differences

None.

Requirements

- Header files: mpi_vdec_api.h, k_type.h, k_module.h, k_sys_comm.h, k_vdec_comm.h
- Library: libvdec.a

Notes

None.

Example

None.

Related topics

None.

#### 2.2.8 kd_mpi_vdec_release_frame

Description

Gets the decode image of the video decoding channel.

Syntax

k_s32 kd_mpi_vdec_release_frame(k_u32 chn_num, const k_video_frame_info \*frame_info);

Parameters

| Parameter name   | Description | Input/output |
|---|---|---|
| chn        | Encode channel information. Range: &#91;0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, [K_VDEC_MAX_CHN_NUM](#321-k_vdec_max_chn_num))。 | Input |
| frame_info | Decoded image information pointer, by [kd_mpi_vdec_get_frame](#227-kd_mpi_vdec_get_frame) Interface acquisition, see K230 System Control API Reference. | Input |

Return value

| Return value | Description                          |
|--------|-------------------------------|
| 0      | Success.                        |
| Nonzero    | Failed, see [Error code](#5-错误码)。 |

Chip-specific differences

None.

Requirements

- Header files: mpi_vdec_api.h, k_type.h, k_module.h, k_sys_comm.h, k_vdec_comm.h
- Library: libvdec.a

Notes

None.

Example

None.

Related topics

[kd_mpi_vdec_get_frame](#227-kd_mpi_vdec_get_frame)

#### 2.2.9 kd_mpi_vdec_set_downscale

Description

Sets the image to be scaled for decode output (specifies length and width or proportion).

Syntax

k_s32 kd_mpi_vdec_set_downscale(k_u32 chn_num, const  [k_vdec_downscale](#3211-k_vdec_downscale)  *downscale)

Parameters

| Parameter name | Description | Input/output |
|---|---|---|
| chn_num  | Encode channel information. Range: &#91;0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, [K_VDEC_MAX_CHN_NUM](#321-k_vdec_max_chn_num))。 | Input |
| downscale    | Reduce the size of the parameter structure pointer. | Input |

Return value

| Return value | Description                          |
|--------|-------------------------------|
| 0      | Success.                        |
| Nonzero    | Failed, see [Error code](#5-错误码)。 |

Chip-specific differences

None.

Requirements

- Header files: mpi_vdec_api.h, k_type.h, k_module.h, k_sys_comm.h, k_vdec_comm.h
- Library: libvdec.a

Notes

Set between kd_mpi_vdec_create_chn and kd_mpi_vdec_start_chn.

Example

None.

Related topics

None.

#### 2.2.10 kd_mpi_vdec_set_rotation

Description

Set the decoding rotation angle.

Syntax

k_s32 kd_mpi_vdec_set_rotation(k_u32 chn_num, const  [k_rotation](#3112-k_rotation) rotation)

Parameters

| Parameter name | Description | Input/output |
|---|---|---|
| chn_num  | Encode channel information. Range: &#91;0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, [K_VDEC_MAX_CHN_NUM](#321-k_vdec_max_chn_num))。 | Input |
| rotation | Rotation angle enumeration. | Input      |

Return value

| Return value | Description                          |
|--------|-------------------------------|
| 0      | Success.                        |
| Nonzero    | Failed, see [Error code](#5-错误码)。 |

Chip-specific differences

None.

Requirements

- Header files: mpi_vdec_api.h, k_type.h, k_module.h, k_sys_comm.h, k_vdec_comm.h
- Library: libvdec.a

Notes

Set between kd_mpi_vdec_create_chn and kd_mpi_vdec_start_chn.

Example

None.

Related topics

None.

## 3. Data types {#3-数据类型}

### 3.1 Video encoding {#31-视频编码}

The data types for this functional module are defined as follows:

- [VENC_MAX_CHN_NUM](#311-venc_max_chn_num) The maximum number of channels is 12.
- [K_VENC_MAX_2D_OSD_REGION_NUM](#312-k_venc_max_2d_osd_region_num): Define the maximum number of regions for the 2D operations overlapping OSD.
- [K_VENC_MAX_2D_BORDER_NUM](#313-k_venc_max_2d_border_num): Define the maximum number of 2D calculated frames.
- [K_VENC_2D_COFF_NUM](#314-k_venc_2d_coff_num): Define the number of 2D operations for CSC conversion factors.
- [K_VENC_2D_MAX_CHN_NUM](#315-k_venc_2d_max_chn_num) Number of channels: 2D calculations.
- [k_venc_rc_mode](#316-k_venc_rc_mode): Define the encoding channel coding controller mode.
- [k_venc_pack_type](#317-k_venc_pack_type):Defines the JPEG stream PACK type enumeration.
- [k_venc_2d_calc_mode](#318-k_venc_2d_calc_mode): Enumeration of the calculation mode for defining 2d operations.
- [k_venc_2d_src_dst_fmt](#319-k_venc_2d_src_dst_fmt): Defines the input and output data format enumeration for 2D operations.
- [k_venc_2d_osd_fmt](#3110-k_venc_2d_osd_fmt): Defines the OSD layer data format enumeration for 2D operations.
- [k_venc_2d_add_order](#3111-k_venc_2d_add_order): Defines OSD overlapping enumeration of 2D operations.
- [k_rotation](#3112-k_rotation): Define the encoding rotation angle enumeration.
- [k_venc_mirror](#3113-k_venc_mirror): Define the enumeration of code reversal methods.
- [k_venc_2d_color_gamut](#3114-k_venc_2d_color_gamut): Defines the color field enumeration for 2D operations.
- [k_venc_chn_attr](#3115-k_venc_chn_attr): Defines the encoding channel attribute structure.
- [k_venc_attr](#3116-k_venc_attr): Defines the encoder attribute structure.
- [k_venc_rc_attr](#3117-k_venc_rc_attr):Defines the encoding channel coding rate controller property structure.
- [k_venc_cbr](#3118-k_venc_cbr): DefinitionsH.264/H.265Code channel CBR attribute structure.
- [k_venc_vbr](#3119-k_venc_vbr): DefinitionsH.264/H.265Code channel VBR property structure.
- [k_venc_fixqp](#3120-k_venc_fixqp): DefinitionsH.264/H.265Code channel Fixqp property structure.
- [k_venc_mjpeg_fixqp](#3121-k_venc_mjpeg_fixqp):Defines the MJPEG encoding channel Fixqp attribute structure.
- [k_venc_chn_status](#3122-k_venc_chn_status): Defines the state structure of the encoding channel.
- [k_venc_stream](#3123-k_venc_stream): Defines the framecode stream type structure.
- [k_venc_pack](#3124-k_venc_pack): Define framecode stream packet structure.
- [k_venc_2d_osd_attr](#3125-k_venc_2d_osd_attr): 2D superimposed attribute structure.
- [k_venc_2d_border_attr](#3126-k_venc_2d_border_attr): 2D box structure.
- [k_venc_h265_sao](#3127-k_venc_h265_sao) The H.265 protocol is a video coding protocol for video transmission.
- [k_venc_rect](#3128-k_venc_rect): Define the rectangular regional information structure.
- [k_venc_roi_attr](#3129-k_venc_roi_attr): Define coding information of interest to the region.
- [k_venc_h264_entropy](#3130-k_venc_h264_entropy) The H.264 protocol is a video coding protocol.
- [k_venc_h265_entropy](#3131-k_venc_h265_entropy) The H.265 protocol is a video coding protocol.

#### 3.1.1 VENC_MAX_CHN_NUM

Description

Define the maximum number of channels.

Definition

\#define VENC_MAX_CHN_NUM 4

Notes

None.

Related data types and interfaces

None.

#### 3.1.2 K_VENC_MAX_2D_OSD_REGION_NUM

Description

Define the maximum number of Regions for 2D operations overlapping OSD.

Definition

\#define K_VENC_MAX_2D_OSD_REGION_NUM 8

Notes

None.

Related data types and interfaces

None.

#### 3.1.3 K_VENC_MAX_2D_BORDER_NUM

Description

Define the maximum number of 2D calculated frames.

Definition

\#define K_VENC_MAX_2D_BORDER_NUM 32

Notes

None.

Related data types and interfaces

None.

#### 3.1.4 K_VENC_2D_COFF_NUM

Description

Define the number of 2D operations with CSC conversion factors.

Definition

\#define K_VENC_2D_COFF_NUM 12

Notes

None.

Related data types and interfaces

None.

#### 3.1.5 K_VENC_2D_MAX_CHN_NUM

Description

Define the number of channels for 2D computations.

Definition

\#define K_VENC_2D_MAX_CHN_NUM 3

Notes

None.

Related data types and interfaces

None.

#### 3.1.6 k_venc_rc_mode

Description

Define the encoding channel coding rate controller mode.

Definition
```
typedef enum {  
K_VENC_RC_MODE_CBR = 1,  
K_VENC_RC_MODE_VBR,  
K_VENC_RC_MODE_FIXQP,  
K_VENC_RC_MODE_MJPEG_FIXQP,  
K_VENC_RC_MODE_BUTT,  
} k_venc_rc_mode;
```
Members

| Member name | Description |
|---|---|
| K_VENC_RC_MODE_CBR | H.264/H.265 CBR mode. |
| K_VENC_RC_MODE_VBR | H.264/H.265 VBR mode. |
| K_VENC_RC_MODE_FIXQP | H.264/H.265 Fixqp mode. |
| K_VENC_RC_MODE_MJPEG_FIXQP | MJPEG Fixqp mode. |

Notes

None.

Related data types and interfaces

None.

#### 3.1.7 k_venc_pack_type

Description

Define the JPEG stream PACK type enumeration.

Definition
```
typedef enum {  
K_VENC_P_FRAME = 1,  
K_VENC_I_FRAME = 2,  
K_VENC_HEADER = 3,  
K_VENC_BUTT  
} k_venc_pack_type;
```
Members

| Member name       | Description     |
|----------------|----------|
| K_VENC_P_FRAME | I frame.    |
| K_VENC_I_FRAME | P frame.    |
| K_VENC_HEADER  | Header。 |

Notes

None.

Related data types and interfaces

None.

#### 3.1.8 k_venc_2d_calc_mode

Description

Define the calculation mode enumeration for 2d operations.

Definition
```
typedef enum {  
K_VENC_2D_CALC_MODE_CSC = 0,  
K_VENC_2D_CALC_MODE_OSD,  
K_VENC_2D_CALC_MODE_BORDER,  
K_VENC_2D_CALC_MODE_OSD_BORDER,  
K_VENC_2D_CALC_MODE_BUTT  
} k_venc_2d_calc_mode;
```
Members

| Member name                       | Description                     |
|--------------------------------|--------------------------|
| K_VENC_2D_CALC_MODE_CSC        | Image format conversion.           |
| K_VENC_2D_CALC_MODE_OSD        | Picture overlay.               |
| K_VENC_2D_CALC_MODE_BORDER     | Box.                   |
| K_VENC_2D_CALC_MODE_OSD_BORDER | First, overlay the images and then draw the boxes. |

Notes

- The K_VENC_2D_CALC_MODE_CSC mode is not currently supported.

Related data types and interfaces

None.

#### 3.1.9 k_venc_2d_src_dst_fmt

Description

Defines the input output data format enumeration for 2D operations.

Definition
```
typedef enum {  
K_VENC_2D_SRC_DST_FMT_YUV420_NV12= 0,  
K_VENC_2D_SRC_DST_FMT_YUV420_NV21,  
K_VENC_2D_SRC_DST_FMT_YUV420_I420,  
K_VENC_2D_SRC_DST_FMT_ARGB8888 = 4,  
K_VENC_2D_SRC_DST_FMT_ARGB4444,  
K_VENC_2D_SRC_DST_FMT_ARGB1555,  
K_VENC_2D_SRC_DST_FMT_XRGB8888,  
K_VENC_2D_SRC_DST_FMT_XRGB4444,  
K_VENC_2D_SRC_DST_FMT_XRGB1555,  
K_VENC_2D_SRC_DST_FMT_BGRA8888,  
K_VENC_2D_SRC_DST_FMT_BGRA4444,  
K_VENC_2D_SRC_DST_FMT_BGRA5551,  
K_VENC_2D_SRC_DST_FMT_BGRX8888,  
K_VENC_2D_SRC_DST_FMT_BGRX4444,  
K_VENC_2D_SRC_DST_FMT_BGRX5551,  
K_VENC_2D_SRC_DST_FMT_RGB888,  
K_VENC_2D_SRC_DST_FMT_BGR888,  
K_VENC_2D_SRC_DST_FMT_RGB565,  
K_VENC_2D_SRC_DST_FMT_BGR565,  
K_VENC_2D_SRC_DST_FMT_SEPERATE_RGB,  
K_VENC_2D_SRC_DST_FMT_BUTT  
} k_venc_2d_src_dst_fmt;
```
Notes

None.

Related data types and interfaces

None.

#### 3.1.10 k_venc_2d_osd_fmt

Description

Defines the OSD layer data format enumeration for 2D operations.

Definition

```
typedef enum {  
K_VENC_2D_OSD_FMT_ARGB8888= 0,  
K_VENC_2D_OSD_FMT_ARGB4444,  
K_VENC_2D_OSD_FMT_ARGB1555,  
K_VENC_2D_OSD_FMT_XRGB8888,  
K_VENC_2D_OSD_FMT_XRGB4444,  
K_VENC_2D_OSD_FMT_XRGB1555,  
K_VENC_2D_OSD_FMT_BGRA8888,  
K_VENC_2D_OSD_FMT_BGRA4444,  
K_VENC_2D_OSD_FMT_BGRA5551,  
K_VENC_2D_OSD_FMT_BGRX8888,  
K_VENC_2D_OSD_FMT_BGRX4444,  
K_VENC_2D_OSD_FMT_BGRX5551,  
K_VENC_2D_OSD_FMT_RGB888,  
K_VENC_2D_OSD_FMT_BGR888,  
K_VENC_2D_OSD_FMT_RGB565,  
K_VENC_2D_OSD_FMT_BGR565,  
K_VENC_2D_OSD_FMT_SEPERATE_RGB,  
K_VENC_2D_OSD_FMT_BUTT  
} k_venc_2d_osd_fmt;
```
Notes

- Currently, overlay images only support the formats ARGB8888, ARGB4444 and ARGB1555.

Related data types and interfaces

None.

#### 3.1.11 k_venc_2d_add_order

Description

OSD overlay (video, oSD and background layers) sequence enumeration for 2D operations.

Definition

```
typedef enum {  
/\* bottom ------\> top \*/  
K_VENC_2D_ADD_ORDER_VIDEO_OSD= 0,  
K_VENC_2D_ADD_ORDER_OSD_VIDEO,  
K_VENC_2D_ADD_ORDER_VIDEO_BG,  
K_VENC_2D_ADD_ORDER_BG_VIDEO,  
K_VENC_2D_ADD_ORDER_VIDEO_BG_OSD,  
K_VENC_2D_ADD_ORDER_VIDEO_OSD_BG,  
K_VENC_2D_ADD_ORDER_BG_VIDEO_OSD,  
K_VENC_2D_ADD_ORDER_BG_OSD_VIDEO,  
K_VENC_2D_ADD_ORDER_OSD_VIDEO_BG,  
K_VENC_2D_ADD_ORDER_OSD_BG_VIDEO,  
K_VENC_2D_ADD_ORDER_BUTT  
} k_venc_2d_add_order;
```
Members

| Member name                         | Description                                     |
|----------------------------------|------------------------------------------|
| K_VENC_2D_ADD_ORDER_VIDEO_OSD    | Video is on the bottom layer, OSD on the top.                 |
| K_VENC_2D_ADD_ORDER_OSD_VIDEO    | The OSD is on the bottom layer, and the video on the top.                 |
| K_VENC_2D_ADD_ORDER_VIDEO_BG     | Video on the bottom, background color on the top.                |
| K_VENC_2D_ADD_ORDER_BG_VIDEO     | Background color on the bottom, video on the top.                |
| K_VENC_2D_ADD_ORDER_VIDEO_BG_OSD | Video is in the bottom layer, background color in the middle layer, and OSD on the top layer. |
| K_VENC_2D_ADD_ORDER_VIDEO_OSD_BG | Video is in the lower layer, OSD in the middle layer, background color in the top layer. |
| K_VENC_2D_ADD_ORDER_BG_VIDEO_OSD | Background color is in the bottom layer, video in the middle layer, and OSD on the top layer. |
| K_VENC_2D_ADD_ORDER_BG_OSD_VIDEO | Background color is in the bottom layer, OSD in the middle layer, and video in the top layer. |
| K_VENC_2D_ADD_ORDER_OSD_VIDEO_BG | OSD is in the bottom layer, video in the middle layer, background color in the top layer. |
| K_VENC_2D_ADD_ORDER_OSD_BG_VIDEO | OSD is in the bottom layer, background color in the middle layer, video in the top layer. |

Notes

None.

Related data types and interfaces

None.

#### 3.1.12 k_rotation

Description

Defines the coding of rotation angle enumeration.

Definition

```
typedef enum {  
K_VPU_ROTATION_0 = 0,  
K_VPU_ROTATION_90 = 1,  
K_VPU_ROTATION_180 = 2,  
K_VPU_ROTATION_270 = 3,  
K_VPU_ROTATION_BUTT  
} k_rotation;
```
Members

| Member name             | Description              |
|----------------------|-------------------|
| K_VPU_ROTATION_0    | No rotation, rotation 0 degrees. |
| K_VPU_ROTATION_90   | Rotate 90 degrees.        |
| K_VPU_ROTATION_180  | Turn 180 degrees.       |
| K_VPU_ROTATION_270  | Rotate 270 degrees.       |

Notes

None.

Related data types and interfaces

None.

#### 3.1.13 k_venc_mirror

Description

The code reversal method is enumerated.

Definition

```
typedef enum {  
K_VENC_MIRROR_HORI = 0,  
K_VENC_MIRROR_VERT = 1,  
K_VENC_MIRROR_BUTT  
} k_venc_mirror;
```
Members

| Member name             | Description              |
|----------------------|-------------------|
| K_VENC_MIRROR_HORI   | Horizontal flip. |
| K_VENC_MIRROR_VERT   | Vertical flip. |

Notes

None.

Related data types and interfaces

None.

#### 3.1.14 k_venc_2d_color_gamut

Description

Define the color field enumeration for 2D operations.

Definition

```
typedef enum {  
VENC_2D_COLOR_GAMUT_BT601 = 0,  
VENC_2D_COLOR_GAMUT_BT709,  
VENC_2D_COLOR_GAMUT_BT2020,  
VENC_2D_COLOR_GAMUT_BUTT  
} k_venc_2d_color_gamut;
```
Members

| Member name                   | Description        |
|----------------------------|-------------|
| VENC_2D_COLOR_GAMUT_BT601  | BT.601 color space  |
| VENC_2D_COLOR_GAMUT_BT709, | BT.709 color space  |
| VENC_2D_COLOR_GAMUT_BT2020 | BT.2020 color space |

Notes

None.

Related data types and interfaces

None.

#### 3.1.15 k_venc_chn_attr

Description

Define the encoding channel property structure.

Definition

```
typedef struct {
[k_venc_attr](#3116-k_venc_attr) venc_attr;
[k_venc_rc_attr](#3117-k_venc_rc_attr) rc_attr;
} k_venc_chn_attr;
```
Members

| Member name  | Description             |
|-----------|------------------|
| venc_attr | Encoder properties.     |
| rc_attr   | The bitrate controller property. |

Notes

None.

Related data types and interfaces

None.

#### 3.1.16 k_venc_attr

Description

Define the encoder property structure.

Definition

```
typedef struct {  
k_payload_type type;  
k_u32 stream_buf_size;  
k_u32 stream_buf_cnt;  
k_u32 pic_width;  
k_u32 pic_height;  
k_venc_profile profile;  
} k_venc_attr;
```
Members

| Member name | Description |
|---|---|
| type            | Codec protocol type. |
| stream_buf_size | The codestream buffer size. |
| stream_buf_size | The codestream buffer size. |
| stream_buf_cnt  | The number of code stream buffers.|
| profile         | The level of coding is enumerated.|
| pic_width       | Code image width. Range of values: `[MIN_WIDTH, MAX_WIDTH]` The MIN_ALIGN value must be an integer multiplier of the MIN_ALIGN.   |
| pic_height      | Encode the height of the image. Range of values: `[MIN_HEIGHT, MAX_HEIGHT]` The MIN_ALIGN value must be an integer multiplier of the MIN_ALIGN. |

Notes

None.

Related data types and interfaces

None.

#### 3.1.17 k_venc_rc_attr

Description

Define the encoding channel coding rate controller property structure.

Definition

```
typedef struct {  
[k_venc_rc_mode](#316-k_venc_rc_mode) rc_mode;  
union { [k_venc_cbr](#3118-k_venc_cbr) cbr;  
[k_venc_vbr](#3119-k_venc_vbr) vbr;  
[k_venc_fixqp](#3120-k_venc_fixqp) fixqp;  
[k_venc_mjpeg_fixqp](#3121-k_venc_mjpeg_fixqp) mjpeg_fixqp;  
};  
} k_venc_rc_attr;
```
Members

| Member name     | Description                                        |
|--------------|---------------------------------------------|
| rc_mode      | RC mode.                                    |
| cbr          | H.264/H.265The protocol encoding channel fixes the bitrate mode property. |
| Vbr          | H.264/H.265The variable bitrate mode property of the protocol encoding channel. |
| fixqp        | H.264/H.265The protocol encoding channel fixes the qp mode property.     |
| mjpeg_fixqp  | Mjpeg protocol encoding channel Fixqp mode property.            |

Notes

None.

Related data types and interfaces

None.

#### 3.1.18 k_venc_cbr

Description

DefinitionH.264/H.265Code channel CBR attribute structure.

Definition

```
typedef struct {  
k_u32 gop;  
k_u32 stats_time;  
k_u32 src_frame_rate;  
k_u32 dst_frame_rate;  
k_u32 bit_rate;  
} k_venc_cbr;
```
Members

| Member name        | Description                                               |
|-----------------|----------------------------------------------------|
| gop             | gop value.                                            |
| stats_time      | CBR code rate statistical time, in seconds. Range of values: `[1, 60]`。 |
| src_frame_rate  | Input frame rate, in fps.                            |
| dst_frame_rate  | The frame rate of the encoder output, in fps.                      |
| bit_rate        | Average bitrate, in kbps.                        |

Notes

- Real-time encoding cannot be guaranteed if the set code rate exceeds the maximum real-time code rate specified in the chip manual.

Related data types and interfaces

None.

#### 3.1.19 k_venc_vbr

Description

DefinitionH.264/H.265Code channel VBR property structure.

Definition

```
typedef struct {  
k_u32 gop;  
k_u32 stats_time;  
k_u32 src_frame_rate;  
k_u32 dst_frame_rate;  
k_u32 max_bit_rate;  
k_u32 bit_rate;  
} k_venc_vbr;
```
Members

| Member name        | Description                                               |
|-----------------|----------------------------------------------------|
| gop             | gop value.                                            |
| stats_time      | VBR code rate statistical time, in seconds. Range of values: `[1, 60]`。 |
| src_frame_rate  | Input frame rate, in fps.                            |
| dst_frame_rate  | The frame rate of the encoder output, in fps.                      |
| max_bit_rate    | Maximum bitrate, in kbps.                        |
| bit_rate        | Average bitrate, in kbps.                        |

Notes

Please see [k_venc_cbr](#3118-k_venc_cbr) Notes on the src_frame_rate and dst_frame_rate.

Related data types and interfaces

None.

#### 3.1.20 k_venc_fixqp

Description

DefinitionH.264/H.265Code channel Fixqp property structure.

Definition

```
typedef struct {  
k_u32 gop;  
k_u32 src_frame_rate;  
k_u32 dst_frame_rate;  
k_u32 i_qp; k_u32 p_qp;  
} k_venc_fixqp;
```
Members

| Member name        | Description                                   |
|-----------------|----------------------------------------|
| gop             | gop value.                                |
| src_frame_rate  | Input frame rate, in fps.                |
| dst_frame_rate  | The frame rate of the encoder output, in fps.          |
| i_qp            | Qp values for all macros in the I frame. Value range: `[0, 51]`。 |
| q_qp            | Qp values for all macros in the P frame. Value range: `[0, 51]`。 |

Notes

Please see [k_venc_cbr](#3118-k_venc_cbr) Notes on the src_frame_rate and dst_frame_rate.

Related data types and interfaces

None.

#### 3.1.21 k_venc_mjpeg_fixqp

Description

Defines the Fixqp property structure for MJPEG encoding channels.

Definition

```
typedef struct {  
k_u32 src_frame_rate;  
k_u32 dst_frame_rate;  
k_u32 q_factor;  
} k_venc_mjpeg_fixqp;
```
Members

| Member name        | Description                                      |
|-----------------|-------------------------------------------|
| src_frame_rate  | Input frame rate, in fps.                   |
| dst_frame_rate  | The frame rate of the encoder output, in fps.             |
| q_factor        | Qfactor of MJPEG encoding. Range of values: `[1, 99]`。 |

Notes

Please see [k_venc_cbr](#3118-k_venc_cbr) Notes on the src_frame_rate and dst_frame_rate.

Related data types and interfaces

None.

#### 3.1.22 k_venc_chn_status

Description

Defines the state structure of the encoding channel.

Definition

```
typedef struct {  
k_u32 cur_packs;  
k_u64 release_pic_pts;  
k_bool end_of_stream;  
} k_venc_chn_status;
```
Members

| Member name         | Description                    |
|------------------|-------------------------|
| cur_packs        | The number of code stream packets in the current frame.    |
| release_pic_pts  | Release the PTS of the image corresponding to the code stream. |
| end_of_stream    | The end of the stream.      |

Notes

None.

Related data types and interfaces

None.

#### 3.1.23 k_venc_stream

Description

Define framecode stream type structures.

Definition

```
typedef struct {  
[k_venc_pack](#3124-k_venc_pack) \*pack;  
k_u32 pack_cnt;  
} k_venc_stream;
```
Members

| Member name | Description                     |
|----------|--------------------------|
| pack     | Framecode stream packet structure.           |
| pack_cnt | The number of packets in a framecode stream. |

Notes

None.

Related data types and interfaces

None.

#### 3.1.24 k_venc_pack

Description

Define the framecode stream package structure.

Definition
```

typedef struct {  
k_u64 phys_addr;  
k_u32 len;  
k_u64 pts;  
[k_venc_pack_type](#317-k_venc_pack_type) type;  
} k_venc_pack;
```
Members

| Member name   | Description                |
|------------|---------------------|
| phys_addr  | The physical address of the codestream packet.    |
| len        | The length of the code stream packet.        |
| pts        | Time stamp. Unit: us. |
| type       | The packet data type.        |

Notes

None.

Related data types and interfaces

None.

#### 3.1.25 k_venc_2d_osd_attr

Description

2D overlapping property structures.

Definition

```
typedef struct{  
k_u16 width;  
k_u16 height;  
k_u16 startx;  
k_u16 starty;  
k_u32 phys_addr`[3]`;  
k_u8 bg_alpha;  
k_u8 osd_alpha;  
k_u8 video_alpha;  
[k_venc_2d_add_order](#3111-k_venc_2d_add_order) add_order;  
k_u32 bg_color;  
[k_venc_2d_osd_fmt](#3110-k_venc_2d_osd_fmt) fmt;  
} k_venc_2d_osd_attr;
```
Members

| Member name    | Description                                                                      |
|-------------|---------------------------------------------------------------------------|
| width       | The width of the OSD overlay area.                                                       |
| height      | The height of the OSD overlay area.                                                       |
| startx      | Pixel shift in the x direction of the original image in the upper left corner of the OSD overlay area                                |
| starty      | Pixel shift in the y direction of the upper left corner of the OSD overlay area in the original image                                |
| phys_addr   | Physical address of the OSD image.                                                       |
| bg_alpha    | Transparency of the background layer.                                                          |
| osd_alpha   | Transparency of OSD image.                                                         |
| video_alpha | video Enters the transparency of the image.                                                   |
| add_order   | OSD overlay order enumeration.                                                         |
| bg_color    | OSD Background Layer Color, YUV444 Format. Y: bit0 &#92;&#92;bit7 U: bit8 &#92;&#92;bit15 V: bit16 &#92;&#92;bit 23 |
| fmt         | OSD image formats listed.                                                         |

Notes

- The source image and the target image must be 8byte align in the initial address of the ddr.
- Support images, ost sizes even.
- The OSD's source and dst addresses must be the same.

Related data types and interfaces

None.

#### 3.1.26 k_venc_2d_border_attr

Description

2D frame structure.

Definition

```
typedef struct {  
k_u16 width;  
k_u16 height;  
k_u16 line_width;  
k_u32 color;  
k_u16 startx;  
k_u16 starty;  
} k_venc_2d_border_attr;
```
Members

| Member name   | Description                                                                 |
|------------|----------------------------------------------------------------------|
| width      | The width of the box area, which is the outer box width, including line width.                             |
| height     | The height of the box area, which is the outer frame height, including line width.                             |
| line_width | The line width of the box.                                                         |
| color      | The color of the box. Formatted as YUV444 Y: bit0&#92;~bit7 U: bit8&#92;~bit15 V: bit16&#92;~bit 23 |
| startx     | Pixel offset in the x direction of the original image at the top left of the box area                              |
| starty     | Pixel offset in the y direction of the original image at the top left of the box area                              |

Notes

- The source image and the target image must be 8byte align in the initial address of the ddr.
- Supports images, frame sizes are even.
- The src and dst addresses must be the same.

Related data types and interfaces

None.

#### 3.1.27 k_venc_h265_sao

Description

The structure of the H.265 protocol encoding channel Sao is defined.

Definition

```
typedef struct {  
k_u32 slice_sao_luma_flag;  
k_u32 slice_sao_chroma_flag;  
} k_venc_h265_sao;
```
Members

| Member name | Description |
|:--|:--|
| slice_sao_luma_flag | The default is 1. Range: 0 or 1. |
| slice_sao_chroma_flag | The default is 1. Range: 0 or 1. |

Notes

None.

#### 3.1.28 k_venc_rect

Description

Define the rectangular region information structure.

Definition

```
typedef struct {  
k_s32 left;  
k_s32 right;  
k_u32 top;  
k_u32 bottom;  
} k_venc_rect;
```
Members

| Member name | Description |
|:--|:--|
| left   | Left offset。 |
| right  | Right offset。 |
| top    | Top offset。 |
| bottom | Bottom offset。 |

Notes

None.

Related data types and interfaces

None.

#### 3.1.29 k_venc_roi_attr

Description

Define coding information of interest area.

Definition

```
typedef struct {  
k_u32 idx;  
k_bool enable;  
k_bool is_abs_qp;  
k_s32 qp;  
[k_venc_rect](#3128-k_venc_rect) rect;  
} k_venc_roi_attr;
```
Members

| Member name | Description |
|:--|:--|
| idx | Indexes of ROI regions, system supported index ranges are: `[0,15]` Indexes beyond this range are not supported. |
| enable | Whether to enable this ROI area. |
| is_abs_qp | QP mode for ROI region. K_FALSE: relative QP. K_TRUE: absolute QP.|
| qp | QP value, range `[0,51]`。 |
| rect | ROI area. left, right, top, bottom must be 16-aligned. |

Notes

None.

Related data types and interfaces

None.

#### 3.1.30 k_venc_h264_entropy

Description

Define the H.264 protocol encoding channel entropy encoding structure.

Definition

```
typedef struct {  
k_u32 entropy_coding_mode;  
k_u32 cabac_init_idc;  
} k_venc_h264_entropy;
```
Members

| Member name | Description |
|:--|:--|
| entropy_coding_mode | Entropy encoding mode.0: cavlc.1: cabac.&#62;=2 is meaningless. Baseline does not support cabac. Default value is 1.|
| cabac_init_idc | Range: `[0, 2]` The default value is 0, see H.264 protocol for the specific meaning. |

Notes

None.

Related data types and interfaces

None.

#### 3.1.31 k_venc_h265_entropy

Description

Define the H.265 protocol encoding channel entropy encoding structure.

Definition

```
typedef struct {  
k_u32 cabac_init_flag;  
} k_venc_h265_entropy;
```
Members

| Member name | Description |
|:--|:--|
| cabac_init_flag | Range: `[0, 1]` The default value is 1, see H.265 protocol for specific meaning. |

Notes

None.

Related data types and interfaces

None.

### 3.2 Video decoding {#32-视频解码}

The data types for this functional module are defined as follows:

- [K_VDEC_MAX_CHN_NUM](#321-k_vdec_max_chn_num) The maximum number of channels is 12.
- [k_vdec_send_mode](#322-k_vdec_send_mode): Defines the decoding channel attribute structure.
- [k_vdec_chn_attr](#323-k_vdec_chn_attr): Defines the decoding channel attribute structure.
- [k_vdec_chn_status](#324-k_vdec_chn_status): Defines the channel state structure.
- [k_vdec_dec_err](#325-k_vdec_dec_err): Defines the decoding error message structure.
- [k_vdec_stream](#326-k_vdec_stream): Define the code stream structure for video decoding.
- [k_vdec_supplement_info](#327-k_vdec_supplement_info): Define the output frame supplementary information.

#### 3.2.1 K_VDEC_MAX_CHN_NUM

Description

Define the maximum number of channels.

Definition

\#define K_VDEC_MAX_CHN_NUM 4

Notes

None.

Related data types and interfaces

None.

#### 3.2.2 k_vdec_send_mode

Description

Define the decoding channel attribute structure.

Definition

```
typedef enum {  
K_VDEC_SEND_MODE_STREAM = 0,  
K_VDEC_SEND_MODE_FRAME,  
K_VDEC_SEND_MODE_BUTT  
} k_vdec_send_mode;
```
Members

| Member name                | Description                           |
|-------------------------|--------------------------------|
| K_VDEC_SEND_MODE_STREAM | Send code streams by stream mode.             |
| OT_VDEC_SEND_MODE_FRAME | The code stream is sent by frame. Frames are used as the unit. |

Notes

Currently only streaming is supported.

Related data types and interfaces

None.

#### 3.2.3 k_vdec_chn_attr

Description

Define the decoding channel attribute structure.

Definition

```
typedef struct {  
k_payload_type type;  
[k_vdec_send_mode](#322-k_vdec_send_mode) mode;  
k_u32 pic_width;  
k_u32 pic_height;  
k_u32 stream_buf_size;  
k_u32 frame_buf_size;  
k_u32 frame_buf_cnt;  
k_pixel_format pic_format;  
} k_vdec_chn_attr;
```
Members

| Member name         | Description                                              |
|------------------|---------------------------------------------------|
| type             | Decode protocol type enumeration value.                              |
| mode             | Code stream sending mode.                                    |
| pic_width        | Maximum width of decoded image supported by channel (in pixels)          |
| pic_height       | Maximum height of decoded image supported by channel (in pixels)          |
| stream_buf_size  | The size of the codestream cache.                                  |
| frame_buf_size   | Decodes the image frame storage buffer size.                          |
| pic_format       | Input data formats are listed in the K230 System Control API Reference. |

Notes

- Currently supported pic_formats are: PIXEL_FORMAT_YUV_SEMIPLANAR_420 and PIXEL_FORMAT_YVU_PLANAR_420.

Related data types and interfaces

None.

#### 3.2.4 k_vdec_chn_status

Description

Define the channel state structure.

Definition

```
typedef struct {  
k_payload_type type;  
k_bool is_started;  
k_u32 recv_stream_frames;  
k_u32 dec_stream_frames;  
[k_vdec_dec_err](#325-k_vdec_dec_err) dec_err;  
k_u32 width;  
k_u32 height;  
k_u64 latest_frame_pts;  
k_bool end_of_stream;  
} k_vdec_chn_status;
```
Members

| Member name            | Description                                                           |
|---------------------|----------------------------------------------------------------|
| type                | Decode protocol.                                                     |
| is_started          | Whether the decoder has started receiving the stream.                                   |
| recv_stream_frames  | "The number of code stream frames received in the code stream buffer. -1 is invalid. Stream mode is invalid when sent." |
| dec_stream_frames   | The number of frames decoded in the codestream buffer.                                       |
| dec_err             | Decode error messages.                                                 |
| width               | Image width.                                                     |
| height              | Image height.                                                     |
| latest_frame_pts    | The time stamp of the latest decoded image.                                         |
| end_of_stream       | The end of the stream.                                             |

Notes

None.

Related data types and interfaces

None.

#### 3.2.5 k_vdec_dec_err

Description

Define the decoding error message structure.

Definition

```
typedef struct {  
k_s32 set_pic_size_err;  
k_s32 format_err;  
k_s32 stream_unsupport;  
} k_vdec_dec_err;
```
Members

| Member name          | Description                                                     |
|-------------------|----------------------------------------------------------|
| set_pic_size_err  | The image is wider (or higher) than the channel.                   |
| format_err        | Unsupported format.                                           |
| stream_unsupport  | Unsupported specifications (code stream specifications that do not match the specifications that the solution claims to support). |

Notes

None.

Related data types and interfaces

None.

#### 3.2.6 k_vdec_stream

Description

Define the code stream structure for video decoding.

Definition

```
typedef struct {  
k_bool end_of_stream;  
k_u64 pts;  
k_u32 len;  
k_u8 \* addr;  
} k_vdec_stream;
```
Members

| Member name      | Description                         |
|---------------|------------------------------|
| end_of_stream | Whether all code streams have been sent.           |
| pts           | Time stamp of the code stream packet. United in μs. |
| len           | The length of the code stream packet. |
| addr          | The address of the code stream packet.               |

Notes

None.

Related data types and interfaces

None.

#### 3.2.7 k_vdec_supplement_info

Description

Define additional information for the output frame.

Definition

```
typedef struct {  
k_payload_type type;  
k_bool is_valid_frame;  
k_bool end_of_stream;  
} k_vdec_supplement_info;
```
Members

| Member name       | Description                 |
|----------------|----------------------|
| type           | Decode protocol type enumeration value. |
| is_valid_frame | Whether the frame is valid.       |
| end_of_stream  | The end of the stream.   |

Notes

None.

Related data types and interfaces

None.

#### 3.2.8 k_vdec_dsl_mode

Description

Define the decoding size reduction mode enumeration.

Definition

```
typedef enum {  
K_VDEC_DSL_MODE_BY_SIZE,  
K_VDEC_DSL_MODE_BY_RATIO,  
K_VDEC_DSL_MODE_BUTT  
} k_vdec_dsl_mode;
```
Members

| Member name                | Description                           |
|-------------------------|--------------------------------|
| K_VDEC_DSL_MODE_BY_SIZE | Reduce according to size.             |
| K_VDEC_DSL_MODE_BY_RATIO | Proportional reduction.            |

Notes

None.

Related data types and interfaces

None.

#### 3.2.9 k_vdec_dsl_size

Description

Define the decoding according to the size reduction parameter structure.

Definition

```
typedef struct {  
k_u32 dsl_frame_width;  
k_u32 dsl_frame_height;  
} k_vdec_dsl_size;
```
Members

| Member name                | Description                           |
|-------------------------|--------------------------------|
| dsl_frame_width | The width after the size reduction.             |
| dsl_frame_height | The height after the reduction in size.            |

Notes

None.

Related data types and interfaces

None.

#### 3.2.10 k_vdec_dsl_ratio

Description

Defines decoding parameter structures that reduce size proportionally.

Definition

```
typedef struct {  
k_u8 dsl_ratio_hor;  
k_u8 dsl_ratio_ver;  
} k_vdec_dsl_ratio;
```
Members

| Member name                | Description                           |
|-------------------------|--------------------------------|
| dsl_frame_width | Decreases the proportion of the horizontal direction of the size.             |
| dsl_frame_height | Decrease the proportion of vertical direction of the size.            |

Notes

None.

Related data types and interfaces

None.

#### 3.2.11 k_vdec_downscale

Description

Reduce the size of the structure.

Definition
```
typedef struct {  
    k_vdec_dsl_mode dsl_mode;  
    union  
    {  
    k_vdec_dsl_size dsl_size;  
    k_vdec_dsl_ratio dsl_ratio;  
    };  
} k_vdec_downscale;
```
Members

| Member name       | Description                 |
|----------------|----------------------|
| dsl_mode       | Reduce size mode enumeration. |
| dsl_size       | The structure is reduced according to the size parameters.       |
| dsl_ratio      | Reduce the size of the parameter structure proportionally.   |

Notes

None.

Related data types and interfaces

None.

## 4. MAPI

### 4.1 Video encoding {#41-视频编码}

#### 4.1.1. Overview {#411-概述}

MAPI is called by the little core to obtain code stream data from venc.

#### 4.1.2 Data flow charts {#412-编码数据流图}

Figure 4-1

![mapi encode channel](../../../../../../../docs/CanaanK230/part2/part3/images/d71726ec1aa4be0868689b0b36beaa4f.png)

Typical encoding processes include receiving input images, encoding images, transferring data streams across cores, and outputting code streams.

The above-described encoding module (VENC) consists of a VENC receive channel, encoding channel, 2D receive channel, and 2D computing module, as detailed in [1.2.1](#121-视频编码) 。

#### 4.1.3 API

Video encoding module mainly provides video encoding channel creation and destruction, video encoding channel opening and stopping receiving images, setting and obtaining encoding channel properties, registration and deregistration of code stream callback functions such as functions.

The functional module provides the following MAPI:

[kd_mapi_venc_init](#4131-kd_mapi_venc_init)

[kd_mapi_venc_deinit](#4132-kd_mapi_venc_deinit)

[kd_mapi_venc_registercallback](#4133-kd_mapi_venc_registercallback)

[kd_mapi_venc_unregistercallback](#4134-kd_mapi_venc_unregistercallback)

[kd_mapi_venc_start](#4135-kd_mapi_venc_start)

[kd_mapi_venc_stop](#4136-kd_mapi_venc_stop)

[kd_mapi_venc_bind_vi](#4137-kd_mapi_venc_bind_vi)

[kd_mapi_venc_unbind_vi](#4138-kd_mapi_venc_unbind_vi)

[kd_mapi_venc_request_idr](#4139-kd_mapi_venc_request_idr)

[kd_mapi_venc_enable_idr](#41310-kd_mapi_venc_enable_idr)

##### 4.1.3.1 kd_mapi_venc_init

Description

Initialization encoding channel.

Syntax

k_s32 kd_mapi_venc_init(k_u32 chn_num, [k_venc_chn_attr](#3115-k_venc_chn_attr) \* pst_venc_attr)

Parameters

| Parameter name      | Description                                        | Input/output |
|---------------|---------------------------------------------|-----------|
| chn_num       | VENC Channel Number Range: &#91;0, VENC_MAX_CHN_NUM&#93; | Input      |
| pst_venc_attr | VENC channel attribute pointer. Static attribute.              | Input      |

Return value

| Return value | Description               |
|--------|--------------------|
| 0      | Success               |
| Nonzero    | Failed, value is error code |

Chip-specific differences

No .

Requirements

Header files: mapi_venc_api.h, k_venc_comm.h
Library: libmapi.a libipcmsg.a libdatafifo.a

Notes

- Before calling this interface, kd_mapi_sys_init() and kd_mapi_media_init() must be initialized successfully, as described in the "SYS MAPI" section.
- Repeat initialization returns success

Example

Please refer to the sample_venc code

Related topics

[kd_mapi_venc_deinit](#4132-kd_mapi_venc_deinit)
[k_venc_chn_attr](#3115-k_venc_chn_attr)

##### 4.1.3.2 kd_mapi_venc_deinit

Description

The encoding channel is deinitialized.

Syntax

k_s32 kd_mapi_venc_deinit(k_u32 chn_num)

Parameters

| Parameter name | Description                                        | Input/output |
|----------|---------------------------------------------|-----------|
| chn_num  | VENC Channel Number Range: &#91;0, VENC_MAX_CHN_NUM&#93; | Input      |

Return value

| Return value | Description                          |
|--------|-------------------------------|
| 0      | Success                          |
| Nonzero    | Failure. The value is [Error code](#5-错误码) |

Chip-specific differences

No .

Requirements

Header files: mapi_venc_api.h, k_venc_comm.h
Library: libmapi.a libipcmsg.a libdatafifo.a

Notes

None.

Example

None.

Related topics

[kd_mapi_venc_init](#4131-kd_mapi_venc_init)

##### 4.1.3.3 kd_mapi_venc_registercallback

Description

Registered encoding channel callback function for encoding data retrieval.

Syntax

k_s32 kd_mapi_venc_registercallback(k_u32 chn_num, [kd_venc_callback_s](#4141-kd_venc_callback_s) \*pst_venc_cb);

Parameters

| Parameter name    | Description                                        | Input/output |
|-------------|---------------------------------------------|-----------|
| chn_num     | VENC Channel Number Range: &#91;0, VENC_MAX_CHN_NUM&#93; | Input      |
| pst_venc_cb | The encoder returns a function structure pointer.                  | Input      |

Return value

| Return value | Description                          |
|--------|-------------------------------|
| 0      | Success                          |
| Nonzero    | Failure. The value is [Error code](#5-错误码) |

Chip-specific differences

No .

Requirements

Header files: mapi_venc_api.h, k_venc_comm.h
Library: libmapi.a libipcmsg.a libdatafifo.a

Notes

- The callback function structure pointer cannot be empty.
- When the structure is identical in content, it means that the return function structure is equal.
- Up to five callback functions are supported per channel.

Example

No

Related topics

kd_mapi_venc_unregistercallback
kd_venc_callback_s

##### 4.1.3.4 kd_mapi_venc_unregistercallback

Description

Deregister encoded channel callback function.

Syntax

k_s32 kd_mapi_venc_unregistercallback(k_u32 chn_num, [kd_venc_callback_s](#4141-kd_venc_callback_s) \*pst_venc_cb);

Parameters

| Parameter name    | Description                                        | Input/output |
|-------------|---------------------------------------------|-----------|
| chn_num     | VENC Channel Number Range: &#91;0, VENC_MAX_CHN_NUM&#93; | Input      |
| pst_venc_cb | The encoder returns a function structure pointer.                  | Input      |

Return value

| Return value | Description                          |
|--------|-------------------------------|
| 0      | Success                          |
| Nonzero    | Failure. The value is [Error code](#5-错误码) |

Chip-specific differences

No .

Requirements

Header files: mapi_venc_api.h, k_venc_comm.h

Library: libmapi.a libipcmsg.a libdatafifo.a

Notes

The pst_venc_cb return call function is deregistered when the structure contents of the pst_venc_cb return call function match the structure contents of the pst_venc_cb return call function at registration.

Example

No

Related topics

[kd_mapi_venc_registercallback](#4133-kd_mapi_venc_registercallback)

##### 4.1.3.5 kd_mapi_venc_start

Description

Start the encoding channel.

Syntax

k_s32 kd_mapi_venc_start(k_s32 chn_num ,k_s32 s32_frame_cnt);

Parameters

| Parameter name      | Description                                        | Input/output |
|---------------|---------------------------------------------|-----------|
| chn_num       | VENC Channel Number Range: &#91;0, VENC_MAX_CHN_NUM&#93; | Input      |
| s32_frame_cnt | Number of expected code frames                            | Input      |

Return value

| Return value | Description                          |
|--------|-------------------------------|
| 0      | Success                          |
| Nonzero    | Failure. The value is [Error code](#5-错误码) |

Chip-specific differences

No .

Requirements

Header files: mapi_venc_api.h, k_venc_comm.h
Library: libmapi.a libipcmsg.a libdatafifo.a

Notes

- Scenario 1: Under video stream encoding scenario, s32_frame_cnt is taken [KD_VENC_LIMITLESS_FRAME_COUNT](#4146-kd_venc_limitless_frame_count)
- Scenario 2: In the case of single or multiple data encodings, the previous encoding must be completed before the re-initiation.
- When switching between scenes, the kd_mapi_venc_stop interface is called first.
- Scene 2 switches between scenes by calling the kd_mapi_venc_stop interface first, or by restarting encoding after encoding is complete.
- Please see the mark of coding completion [kd_venc_data_s](#4143-kd_venc_data_s) End_of_stream.

Example

None.

Related topics

[kd_mapi_venc_stop](#4136-kd_mapi_venc_stop)

##### 4.1.3.6 kd_mapi_venc_stop

Description

Stops the encoding channel.

Syntax

k_s32 kd_mapi_venc_stop(k_s32 chn_num);

Parameters

| Parameter name | Description                                        | Input/output |
|----------|---------------------------------------------|-----------|
| chn_num  | VENC Channel Number Range: &#91;0, VENC_MAX_CHN_NUM&#93; | Input      |

Return value

| Return value | Description                          |
|--------|-------------------------------|
| 0      | Success                          |
| Nonzero    | Failure. The value is [Error code](#5-错误码) |

Chip-specific differences

None.

Requirements

Header files: mapi_venc_api.h, k_venc_comm.h
Library: libmapi.a libipcmsg.a libdatafifo.a

Notes

None.

Example

None.

Related topics

[kd_mapi_venc_start](#4135-kd_mapi_venc_start)

##### 4.1.3.7 kd_mapi_venc_bind_vi

Description

Encode channel binding input source VI

Syntax

k_s32 kd_mapi_venc_bind_vi(k_s32 src_dev, k_s32 src_chn,k_s32 chn_num);

Parameters

| Parameter name | Description                                        | Input/output |
|----------|---------------------------------------------|-----------|
| src_dev  | Input SourceDevice ID                             | Input      |
| src_chn  | Input Source Channel ID                            | Input      |
| chn_num  | VENC Channel Number Range: &#91;0, VENC_MAX_CHN_NUM&#93; | Input      |

Return value

| Return value | Description                          |
|--------|-------------------------------|
| 0      | Success                          |
| Nonzero    | Failure. The value is [Error code](#5-错误码) |

Chip-specific differences

None.

Requirements

Header files: mapi_venc_api.h, k_venc_comm.h
Library: libmapi.a libipcmsg.a libdatafifo.a

Notes

None.

Example

None.

Related topics

[kd_mapi_venc_unbind_vi](#4138-kd_mapi_venc_unbind_vi)

##### 4.1.3.8 kd_mapi_venc_unbind_vi

Description

Unbind the input source VI of the encoding channel.

Syntax

k_s32 kd_mapi_venc_unbind_vi(k_s32 src_dev, k_s32 src_chn, k_s32 chn_num);

Parameters

| Parameter name | Description                                        | Input/output |
|----------|---------------------------------------------|-----------|
| src_dev  | Input SourceDevice ID                             | Input      |
| src_chn  | Input Source Channel ID                            | Input      |
| chn_num  | VENC Channel Number Range: &#91;0, VENC_MAX_CHN_NUM&#93; | Input      |

Return value

| Return value | Description                          |
|--------|-------------------------------|
| 0      | Success                          |
| Nonzero    | Failure. The value is [Error code](#5-错误码) |

Chip-specific differences

None.

Requirements

Header files: mapi_venc_api.h, k_venc_comm.h
Library: libmapi.a libipcmsg.a libdatafifo.a

Notes

None.

Example

None.

Related topics

[kd_mapi_venc_bind_vi](#4137-kd_mapi_venc_bind_vi)

##### 4.1.3.9 kd_mapi_venc_request_idr

Description

Requesting an IDR frame, which produces an IDR frame immediately after the call.

Syntax

k_s32 kd_mapi_venc_request_idr(k_s32 chn_num);

Parameters

| Parameter name | Description                                        | Input/output |
|----------|---------------------------------------------|-----------|
| chn_num  | VENC channel number Value range: `[0, VENC_MAX_CHN_NUM]`   | Input      |

Return value

| Return value | Description                          |
|--------|-------------------------------|
| 0      | Success                          |
| Nonzero    | Failure. The value is [Error code](#5-错误码) |

Chip-specific differences

None.

Requirements

Header files: mapi_venc_api.h, k_venc_comm.h
Library: libmapi.a libipcmsg.a libdatafifo.a

Notes

None.

Example

None.

Related topics

[kd_mapi_venc_start](#4135-kd_mapi_venc_start)

##### 4.1.3.10 kd_mapi_venc_enable_idr

Description

Enable IDR frame, which generates IDR frame based on GOP interval.

Syntax

k_s32 kd_mapi_venc_enable_idr(k_s32 chn_num, k_bool idr_enable);

Parameters

| Parameter name | Description                                        | Input/output |
|----------|---------------------------------------------|-----------|
| chn_num  | VENC channel number Value range: `[0, VENC_MAX_CHN_NUM]`   | Input      |
| idr_enable  | Whether IDR frame is enabled, 0: no enablement 1: enablement              | Input      |

Return value

| Return value | Description                          |
|--------|-------------------------------|
| 0      | Success                          |
| Nonzero    | Failure. The value is [Error code](#5-错误码) |

Chip-specific differences

None.

Requirements

Header files: mapi_venc_api.h, k_venc_comm.h
Library: libmapi.a libipcmsg.a libdatafifo.a

Notes

- The interface should be at [kd_mpi_venc_create_chn](#211-kd_mpi_venc_create_chn) After that, [kd_mpi_venc_start_chn](#213-kd_mpi_venc_start_chn) Before calling.

Example

None.

Related topics

[kd_mapi_venc_start](#4135-kd_mapi_venc_start)

#### 4.1.4 Data types {#414-数据类型}

Data types related to video encoding are defined as follows:

- [kd_venc_callback_s](#4141-kd_venc_callback_s)
- [pfn_venc_dataproc](#4142-pfn_venc_dataproc)
- [kd_venc_data_s](#4143-kd_venc_data_s)
- [k_venc_data_pack_s](#4144-k_venc_data_pack_s)
- [KD_VENC_MAX_FRAME_PACKCOUNT](#4145-kd_venc_max_frame_packcount)
- [KD_VENC_LIMITLESS_FRAME_COUNT](#4146-kd_venc_limitless_frame_count)

##### 4.1.4.1 kd_venc_callback_s

Description

Code callback function structure.

Definition
```
typedef struct  
{  
[pfn_venc_dataproc](#4142-pfn_venc_dataproc)  
k_u8 \*p_private_data;  
}kd_venc_callback_s;
```
Members

| Member name       | Description                                                  |
|----------------|-------------------------------------------------------|
| pfn_data_cb    | Callback processing function. Used to get encoded data                        |
| p_private_data | Private data pointer. Called as a parameter in pfn_venc_dataproc. |

Notes

- After the structure is registered, and encoding is started, if there is encoding data, the pfn_data_cb function is called.
- p_private_data is private data, optional for the user.

Related data types and interfaces

- [kd_mapi_venc_registercallback](#4133-kd_mapi_venc_registercallback)
- [kd_mapi_venc_unregistercallback](#4134-kd_mapi_venc_unregistercallback)
- [pfn_venc_dataproc](#4142-pfn_venc_dataproc)

##### 4.1.4.2 pfn_venc_dataproc

Description

Define the encoding data callback function.

Definition
```
typedef k_s32 (*pfn_venc_dataproc)(k_u32 chn_num, [kd_venc_data_s](#4144-k_venc_data_pack_s) \*p_vstream_data, k_u8 \*p_private_data);
```
Members

| Member name       | Description         |
|----------------|--------------|
| chn_num        | Code channel handle |
| kd_venc_data_s | Data indicators     |
| p_private_data | Private Data Index |

Notes

None.

Related data types and interfaces

- [kd_mapi_venc_registercallback](#4133-kd_mapi_venc_registercallback)
- [kd_mapi_venc_unregistercallback](#4134-kd_mapi_venc_unregistercallback)

##### 4.1.4.3 kd_venc_data_s

Description

The type of encoded packet.

Definition
```
typedef struct
{
[k_venc_chn_status](#3122-k_venc_chn_status);
k_u32 u32_pack_cnt;
[k_venc_data_pack_s](#4144-k_venc_data_pack_s) astPack `[`[KD_VENC_MAX_FRAME_PACKCOUNT](#4145-kd_venc_max_frame_packcount)`]`;
}kd_venc_data_s;
```
Members

| Member name     | Description     |
|--------------|----------|
| status       | Channel state |
| u32_pack_cnt | Number of packages |
| astPack      | Data package   |

Notes

None.

Related data types and interfaces

[pfn_venc_dataproc](#4142-pfn_venc_dataproc)
[kd_mapi_venc_start](#4135-kd_mapi_venc_start)

##### 4.1.4.4 k_venc_data_pack_s

Description

The type of encoded packet.

Definition
```
typedef struct  
{  
k_char * vir_addr;  
k_u64 phys_addr;  
k_u32 len;  
k_u64 pts;  
k_venc_pack_type type;  
}k_venc_data_pack_s;
```
Members

| Member name  | Description             |
|-----------|------------------|
| vir_addr  | Virtual address of the packet |
| phys_addr | Physical address of the packet |
| len       | Length of the packet     |
| pts       | Time stamp           |
| type      | Code Stream PACK Type     |

Notes

vir_addr and phys_addr both have an address;

Related data types and interfaces

[kd_venc_data_s](#4143-kd_venc_data_s)

##### 4.1.4.5 KD_VENC_MAX_FRAME_PACKCOUNT

Description

Define the maximum number of packets in each frame of data.

Definition

\#define KD_VENC_MAX_FRAME_PACKCOUNT 12

Notes

No

Related data types and interfaces

No

##### 4.1.4.6 KD_VENC_LIMITLESS_FRAME_COUNT

Description

Define video unlimited encoding.

Definition

\#define KD_VENC_LIMITLESS_FRAME_COUNT -1

Notes

None.

Related data types and interfaces

[kd_mapi_venc_start](#4135-kd_mapi_venc_start)

### 4.2 Video decoding {#42-视频解码}

#### 4.2.1 API

Video decoding module mainly provides video decoding channel creation and destruction, video decoding channel opening and stopping receiving images, setting and obtaining decoding channel properties, and output decoding image with vo binding functions.

The functional module provides the following MAPI:

[kd_mapi_vdec_init](#4211-kd_mapi_vdec_init)

[kd_mapi_vdec_deinit](#4212-kd_mapi_vdec_deinit)

[kd_mapi_vdec_start](#4213-kd_mapi_vdec_start)

[kd_mapi_vdec_stop](#4214-kd_mapi_vdec_stop)

[kd_mapi_vdec_bind_vo](#4137-kd_mapi_venc_bind_vi)

[kd_mapi_vdec_unbind_vo](#4138-kd_mapi_venc_unbind_vi)

[kd_mapi_vdec_send_stream](#4139-kd_mapi_venc_request_idr)

[kd_mapi_vdec_query_status](#4218-kd_mapi_vdec_query_status)

##### 4.2.1.1 kd_mapi_vdec_init

Description

Initial decoding channel.

Syntax

k_s32 kd_mapi_vdec_init(k_u32 chn_num,const [k_vdec_chn_attr](#323-k_vdec_chn_attr) *attr);

Parameters

| Parameter name      | Description                                        | Input/output |
|---------------|---------------------------------------------|-----------|
| chn_num       | VDEC Channel Number Range: &#91;0, VDEC_MAX_CHN_NUM&#93; | Input      |
| attr          | VDEC channel attribute pointer. Static attribute.              | Input      |

Return value

| Return value | Description               |
|--------|--------------------|
| 0      | Success               |
| Nonzero    | Failed, value is error code |

Chip-specific differences

No .

Requirements

Header files: mapi_vdec_api.h, k_vdec_comm.h
Library: libmapi.a libipcmsg.a libdatafifo.a

Notes

- Before calling this interface, kd_mapi_sys_init() and kd_mapi_media_init() must be initialized successfully, as described in the "SYS MAPI" section.
- Repeat initialization returns success

Example

Please refer to the sample_vdec code

Related topics

[kd_mapi_vdec_deinit](#4212-kd_mapi_vdec_deinit)

##### 4.2.1.2 kd_mapi_vdec_deinit

Description

The encoding channel is deinitialized.

Syntax

k_s32 kd_mapi_vdec_deinit(k_u32 chn_num);

Parameters

| Parameter name | Description                                        | Input/output |
|----------|---------------------------------------------|-----------|
| chn_num  | VDEC Channel Number Range: &#91;0, VDEC_MAX_CHN_NUM&#93; | Input      |

Return value

| Return value | Description                          |
|--------|-------------------------------|
| 0      | Success                          |
| Nonzero    | Failure. The value is [Error code](#5-错误码) |

Chip-specific differences

No .

Requirements

Header files: mapi_vdec_api.h, k_vdec_comm.h
Library: libmapi.a libipcmsg.a libdatafifo.a

Notes

None.

Example

None.

Related topics

[kd_mapi_vdec_init](#4211-kd_mapi_vdec_init)

##### 4.2.1.3 kd_mapi_vdec_start

Description

Start the decoding channel.

Syntax

k_s32 kd_mapi_vdec_start(k_u32 chn_num);

Parameters

| Parameter name      | Description                                        | Input/output |
|---------------|---------------------------------------------|-----------|
| chn_num       | VDEC Channel Number Range: &#91;0, VDEC_MAX_CHN_NUM&#93; | Input      |

Return value

| Return value | Description                          |
|--------|-------------------------------|
| 0      | Success                          |
| Nonzero    | Failure. The value is [Error code](#5-错误码) |

Chip-specific differences

No .

Requirements

Header files: mapi_venc_api.h, k_venc_comm.h
Library: libmapi.a libipcmsg.a libdatafifo.a

Notes

None.
Example

None.

Related topics

[kd_mapi_vdec_stop](#4214-kd_mapi_vdec_stop)

##### 4.2.1.4 kd_mapi_vdec_stop

Description

Stops decoding channel.

Syntax

k_s32 kd_mapi_vdec_stop(k_u32 chn_num);

Parameters

| Parameter name | Description                                        | Input/output |
|----------|---------------------------------------------|-----------|
| chn_num  | VDEC Channel Number Range: &#91;0, VDEC_MAX_CHN_NUM&#93; | Input      |

Return value

| Return value | Description                          |
|--------|-------------------------------|
| 0      | Success                          |
| Nonzero    | Failure. The value is [Error code](#5-错误码) |

Chip-specific differences

None.

Requirements

Header files: mapi_vdec_api.h, k_vdec_comm.h
Library: libmapi.a libipcmsg.a libdatafifo.a

Notes

None.

Example

None.

Related topics

[kd_mapi_vdec_start](#4213-kd_mapi_vdec_start)

##### 4.2.1.5 kd_mapi_vdec_bind_vo

Description

Decode channel binding output source VO

Syntax

k_s32 kd_mapi_vdec_bind_vo(k_s32 chn_num,k_s32 vo_dev, k_s32 vo_chn);

Parameters

| Parameter name | Description                                        | Input/output |
|----------|---------------------------------------------|-----------|
| chn_num  | VDEC Channel Number Range: &#91;0, VDEC_MAX_CHN_NUM&#93;  | Input      |
| vo_dev   | vo device id                            | Input      |
| vo_chn   | Output vo device channel                       | Input      |

Return value

| Return value | Description                          |
|--------|-------------------------------|
| 0      | Success                          |
| Nonzero    | Failure. The value is [Error code](#5-错误码) |

Chip-specific differences

None.

Requirements

Header files: mapi_vdec_api.h, k_vdec_comm.h
Library: libmapi.a libipcmsg.a libdatafifo.a

Notes

None.

Example

None.

Related topics

[kd_mapi_vdec_unbind_vo](#4216-kd_mapi_vdec_unbind_vo)

##### 4.2.1.6 kd_mapi_vdec_unbind_vo

Description

Unbind the output source VO of the decoding channel.

Syntax

k_s32 kd_mapi_vdec_unbind_ao(k_s32 chn_num,k_s32 vo_dev, k_s32 vo_chn);

Parameters

| Parameter name | Description                                        | Input/output |
|----------|---------------------------------------------|-----------|
| chn_num  | VDEC Channel Number Range: &#91;0, VDEC_MAX_CHN_NUM&#93;  | Input      |
| vo_dev   | vo device id                            | Input      |
| vo_chn   | Output vo device channel                       | Input      |

Return value

| Return value | Description                          |
|--------|-------------------------------|
| 0      | Success                          |
| Nonzero    | Failure. The value is [Error code](#5-错误码) |

Chip-specific differences

None.

Requirements

Header files: mapi_vdec_api.h, k_vdec_comm.h
Library: libmapi.a libipcmsg.a libdatafifo.a

Notes

None.

Example

None.

Related topics

[kd_mapi_vdec_bind_vo](#4215-kd_mapi_vdec_bind_vo)

##### 4.2.1.7 kd_mapi_vdec_send_stream

Description

Send stream data decoding.

Syntax

k_s32 kd_mapi_vdec_send_stream(k_u32 chn_num, [k_vdec_stream](#326-k_vdec_stream) *stream, k_s32 milli_sec);

Parameters

| Parameter name | Description                                        | Input/output |
|----------|---------------------------------------------|-----------|
| chn_num  | VDEC Channel Number Range: &#91;0, VDEC_MAX_CHN_NUM&#93;  | Input      |
| stream    | Decode stream data pointer. | Input |
| milli_sec | The code flow mode indicator. Range of values: -1: blocked. 0: non-blocked. Positive: timeout, no upper limit, in ms. | Input |

Return value

| Return value | Description                          |
|--------|-------------------------------|
| 0      | Success                          |
| Nonzero    | Failure. The value is [Error code](#5-错误码) |

Chip-specific differences

None.

Requirements

Header files: mapi_vdec_api.h, k_vdec_comm.h
Library: libmapi.a libipcmsg.a libdatafifo.a

Notes

None.

Example

None.

Related topics

None.

##### 4.2.1.8 kd_mapi_vdec_query_status

Description

Query the decode channel status.

Syntax

k_s32 kd_mapi_vdec_query_status(k_u32 chn_num, k_vdec_chn_status *status);

Parameters

| Parameter name | Description | Input/output |
|---|---|---|
| chn_num  | Encode channel information. Range: &#91;0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, [K_VDEC_MAX_CHN_NUM](#321-k_vdec_max_chn_num))。 | Input |
| status   | Video decoding channel state structure pointer.                                               | Output |

Return value

| Return value | Description                          |
|--------|-------------------------------|
| 0      | Success                          |
| Nonzero    | Failure. The value is [Error code](#5-错误码) |

Chip-specific differences

None.

Requirements

Header files: mapi_vdec_api.h, k_vdec_comm.h
Library: libmapi.a libipcmsg.a libdatafifo.a

Notes

None.

Example

None.

Related topics

None.

## 5. Error code {#5-错误码}

Table 41: Coding API error codes
| Error code   | Macro definition                   | Description                                         |
|------------|--------------------------|----------------------------------------------|
| 0xa0098001 | K_ERR_VENC_INVALID_DEVID | Device ID exceeds legal range                           |
| 0xa0098002 | K_ERR_VENC_INVALID_CHNID | Channel ID exceeds legal range                           |
| 0xa0098003 | K_ERR_VENC_ILLEGAL_PARAM | Parameters beyond the legal range                             |
| 0xa0098004 | K_ERR_VENC_EXIST         | Attempts to apply or create an existing device, channel, or resource |
| 0xa0098005 | K_ERR_VENC_UNEXIST       | Attempt to use or destroy non-existent equipment, channels or resources   |
| 0xa0098006 | K_ERR_VENC_NULL_PTR      | A function argument is a null pointer.                           |
| 0xa0098007 | K_ERR_VENC_NOT_CONFIG    | Not configured before use                                 |
| 0xa0098008 | K_ERR_VENC_NOT_SUPPORT   | Unsupported parameters or features                         |
| 0xa0098009 | K_ERR_VENC_NOT_PERM      | This operation is not allowed, as it attempts to modify static configuration parameters         |
| 0xa009800c | K_ERR_VENC_NOMEM         | Memory allocation failure, such as system memory shortage                 |
| 0xa009800d | K_ERR_VENC_NOBUF         | Cache allocation fails if requested data buffer is too large         |
| 0xa009800e | K_ERR_VENC_BUF_EMPTY     | No data in buffer                               |
| 0xa009800f | K_ERR_VENC_BUF_FULL      | Data in the buffer is full                               |
| 0xa0098010 | K_ERR_VENC_NOTREADY      | System not initialized or corresponding module not loaded             |
| 0xa0098011 | K_ERR_VENC_BADADDR       | Address beyond the legal range                             |
| 0xa0098012 | K_ERR_VENC_BUSY          | VENC system busy                                   |

Table 42 Decoding API Error Codes
| Error code   | Macro definition                   | Description                                         |
|------------|--------------------------|----------------------------------------------|
| 0xa00a8001 | K_ERR_VDEC_INVALID_DEVID | Device ID exceeds legal range                           |
| 0xa00a8002 | K_ERR_VDEC_INVALID_CHNID | Channel ID exceeds legal range                           |
| 0xa00a8003 | K_ERR_VDEC_ILLEGAL_PARAM | Parameters beyond the legal range                             |
| 0xa00a8004 | K_ERR_VDEC_EXIST         | Attempts to apply or create an existing device, channel, or resource |
| 0xa00a8005 | K_ERR_VDEC_UNEXIST       | Attempt to use or destroy non-existent equipment, channels or resources   |
| 0xa00a8006 | K_ERR_VDEC_NULL_PTR      | A function argument is a null pointer.                           |
| 0xa00a8007 | K_ERR_VDEC_NOT_CONFIG    | Not configured before use                                 |
| 0xa00a8008 | K_ERR_VDEC_NOT_SUPPORT   | Unsupported parameters or features                         |
| 0xa00a8009 | K_ERR_VDEC_NOT_PERM      | This operation is not allowed, as it attempts to modify static configuration parameters         |
| 0xa00a800c | K_ERR_VDEC_NOMEM         | Memory allocation failure, such as system memory shortage                 |
| 0xa00a800d | K_ERR_VDEC_NOBUF         | Cache allocation fails if requested data buffer is too large         |
| 0xa00a800e | K_ERR_VDEC_BUF_EMPTY     | No data in buffer                               |
| 0xa00a800f | K_ERR_VDEC_BUF_FULL      | Data in the buffer is full                               |
| 0xa00a8010 | K_ERR_VDEC_NOTREADY      | System not initialized or corresponding module not loaded             |
| 0xa00a8011 | K_ERR_VDEC_BADADDR       | Address beyond the legal range                             |
| 0xa00a8012 | K_ERR_VDEC_BUSY          | VDEC system busy                                   |

## 6. Debugging information {#6-调试信息}

For multimedia memory management and system binding debugging information, see the K230 System Control API Reference.
