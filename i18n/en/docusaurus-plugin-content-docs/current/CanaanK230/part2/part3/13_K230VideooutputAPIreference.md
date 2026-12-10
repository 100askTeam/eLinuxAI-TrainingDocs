---
sidebar_position: 13
---

# K230 video output API

## 1. Overview {#1-概述}

The VO (Video Output) module actively reads video and graphic data from the corresponding memory location and outputs video and graphic data through the corresponding display device. The chip supports display/write back devices, video layers, and graphic layers.

LAYER layer support:

|            | LAYER0             | LAYER1             | LAYER2                    |
|------------|--------------------|--------------------|---------------------------|
| Input format   | YUV420 NV12        | YUV420 NV12        | YUV420 NV12 YUV422 NV16 ? |
| Maximum resolution | 1920x1080          | 1920x1080          | 1920x1080                 |
| Overlay display   | Supports configurable overlay sequence | Supports configurable overlay sequence | Supports configurable overlay sequence        |
| Rotation   | √                  | √                  | -                         |
| Scaler     | √                  | -                  | -                         |
| Mirror     | √                  | √                  | -                         |
| Gray       | √                  | √                  | -                         |
| Independent switch   | √                  | √                  | √                         |

OSD layer support

|                    | OSD0                                                      | OSD1                                                      | OSD2                                                      | OSD3                                                      |
|--------------------|-----------------------------------------------------------|-----------------------------------------------------------|-----------------------------------------------------------|-----------------------------------------------------------|
| Input format           | RGB888  RGB565 ARGB8888 Monochrome-8-bit RGB4444 RGB1555  | RGB888  RGB565 ARGB8888 Monochrome-8-bit RGB4444 RGB1555  | RGB888  RGB565 ARGB8888 Monochrome-8-bit RGB4444 RGB1555  | RGB888  RGB565 ARGB8888 Monochrome-8-bit RGB4444 RGB1555  |
| Maximum resolution         | 1920x1080                                                 | 1920x1080                                                 | 1920x1080                                                 | 1920x1080                                                 |
| Overlay display           | Supports configurable overlay sequence                                        | Supports configurable overlay sequence                                        | Supports configurable overlay sequence                                        | Supports configurable overlay sequence                                        |
| ARGB 265 Level ALPHA | √                                                         | √                                                         | √                                                         | √                                                         |
| Independent switch           | √                                                         | √                                                         | √                                                         | √                                                         |

### 1.1 Hardware description {#11-硬件描述}

This hardware introduction is done with evblp3

#### 1.1.1 Mipi interface {#111-mipi接口}

The hardware pins on the evblp3 are as follows:

![Image contains Icon Description is automatically generated](../../../../../../../docs/CanaanK230/part2/part3/images/d7197713d3821fdd3e5c0f2b10dfd5b1.png)

- iic4 for touchscreen iic (scl: gpio7, sda gpio8)
- Touch screen rst:gpio29, int:gpio30
- Screen rst: gpio9, backlight: gpio31
- The pins of Mipi and the pins of the screen correspond one by one

#### 1.1.2 Physical map {#112-实物图}

![Image contains Game console, Electronics, Circuit Description is automatically generated](../../../../../../../docs/CanaanK230/part2/part3/images/69dbfc0ef3144c90f5978f1019482030.png)

- Figure 1 is a mipi interface, using soft wiring
- Figure 2 is the mipi signal test point, consisting of four data lines and one clk line

### 1.2 Software description {#12-软件描述}

Video output software configuration is divided into 3 parts configuration: physic configuration, dsi configuration, VO configuration,

#### 1.2.1 Configuration of PHY {#121-phy的配置流程}

Phy frequency requires three parameters, calculating PLL, configuration voc, configuration freq, based on these three parameters can be determined the frequency of txphy, each parameter is calculated as follows.

##### 1.2.1.1 Computing the pll of phy {#1211-计算phy的pll}

Data rate is given by twice the PLL output clock phase frequency: Data rate (Gbps) = PLL Fout (GHz) \* The output frequency is a function of the input reference frequency and the multiple/sub-frequency ratio. The pll of the calculation of phy is divided into four ranges, different frequencies corresponding to different frequencies, and it can be determined by the following way:

| M      | m+2 |
|--------|-----|
| N      | n+1 |
| Fclkin | 24M |

For：

![Text, Letter Description is automatically generated](../../../../../../../docs/CanaanK230/part2/part3/images/e99b3eec46b58875ae936ea4ab23d86b.png)

However, the following limitations must be observed:

![Image contains text Description is automatically generated](../../../../../../../docs/CanaanK230/part2/part3/images/cfd696fc1b6157fbf0220a4f1545a963.png)

For：

![Text, Letter Description is automatically generated](../../../../../../../docs/CanaanK230/part2/part3/images/e0df5cfd79b26cd1c688cb8f82000188.png)

For：

![Text, Letter Description is automatically generated](../../../../../../../docs/CanaanK230/part2/part3/images/fb853b016887c1d58cc45f4507d9276c.png)

![Text Description has been automatically generated](../../../../../../../docs/CanaanK230/part2/part3/images/9cd0c8d3bd975f1f19a5eec9b846d00b.png)

For：

![Text Moderate confidence description generated automatically](../../../../../../../docs/CanaanK230/part2/part3/images/659e3d039a5c3c623b3ffd6fb24ee777.png)

Each for above corresponds to a level of pll, different levels correspond to different calculation formulas and limitations, as shown in the following example:

Example：

The speed of the MPI is 445.5M: so the speed of the PLL is 222.75M, you should choose the second formula, calculated as follows

222750000 = 1M / 2N = (m+2) / 2(n+1) \* 24000000, complete the formula as follows:

222.75n + 198.75 = 12m, calculated by Excel as follows:

![Table Description has been generated automatically](../../../../../../../docs/CanaanK230/part2/part3/images/8ff8dac9c9f9b815001733e37e44e4cc.png)

The resulting m = 295, n = 15.

If the values of m and n are integers, then the pll is configured to add one and subtract one from the values of m and n, and then push back to see which frequency you need most recently, and then verify that it is available.

##### 1.2.1.2 Configuring voc for phy {#1212-配置phy的voc}

The voc of the physic configuration can be queryed by the table:

![Table Description has been generated automatically](../../../../../../../docs/CanaanK230/part2/part3/images/174b1b96f4a280ab5350f4ed5452d43f.png)

![Table Description has been generated automatically](../../../../../../../docs/CanaanK230/part2/part3/images/8e1970bbd7ffb862547feaf8a59cab48.png)

Example：

The speed of mipi is 445.5M: so the speed of pll is 222.75M, voc = 010111 = 0x17

##### 1.2.1.3 Configuration frequency {#1213-配置freq}

The frequency of physic can be configured by querying the table:

![Table Description has been generated automatically](../../../../../../../docs/CanaanK230/part2/part3/images/95941399975cca1c16253927129d8e19.png)

![Table Description has been generated automatically](../../../../../../../docs/CanaanK230/part2/part3/images/22628c5b4acf510370e51188734fe172.png)

![Table Description has been generated automatically](../../../../../../../docs/CanaanK230/part2/part3/images/4a233637850b4e84b5208317666c4314.png)

Example：

Mipi's rate is 445.5M:pll is 222.75M, freq select 0100101, which requires maximum bit for this configuration\[7\] = 1, all frequencies = 10100101 = 0xa5

#### 1.2.2 Configuration of DSI {#122-dsi的配置}

DSI (Display Serial Interface) is a part of a consortium of communication protocols defined by MIPI, primarily digital controllers that implement all protocol functions defined in the MIPI DSI specification, including bidirectional PHY with two and four channels.

DSI configures the timing and sending command functions for screen display in the software.

##### 1.2.2.1 Configuring the timing of the display {#1221-配置显示器的timing}

The screen of each manufacturer has a set of time sequences used to control the screen, consisting mainly of frame control sequences and line control sequences, as shown in the following figure:

![The description has been automatically generated](../../../../../../../docs/CanaanK230/part2/part3/images/01cabbb3d5c1dc60d0baa95a0f87104f.png)

![Icons, diagrams Description generated automatically](../../../../../../../docs/CanaanK230/part2/part3/images/507a7bd277508dc177ebb0c4cfb49b9e.png)

DSI also uses these parameters, the configuration time and screen consistency.

##### 1.2.2.2 Orders issued by DSI {#1222-dsi的命令下发}

Switch DSI to low-power (LP) mode before sending commands. Use the following APIs.

- [kd_mpi_dsi_set_lp_mode_send_cmd](#226-kd_mpi_dsi_set_lp_mode_send_cmd)
- [kd_mpi_dsi_send_cmd](#223-kd_mpi_dsi_send_cmd)

Data is sent in 8-bit format, and the long or short packet is automatically selected according to the amount of data.

##### 1.2.2.3 Self-test mode of DSI {#1223-dsi-的自测模式}

The DSI self-test mode sends color bar data according to the dsi timing you have configured, so that you do not depend on vo to read data from ddr. The test mode displays the following diagram:

![Background pattern Moderate confidence description generated automatically](../../../../../../../docs/CanaanK230/part2/part3/images/25246d8f3ff85d6e9b1de1b03369fbb3.png)

The color bar is configured by the 24-bit interface between DSI and VO, so the color bar is the effect of the above diagram, the method of use only needs to be configured after completing dsi to color bar, the API as follows

- [kd_mpi_dsi_set_test_pattern](#225-kd_mpi_dsi_set_test_pattern)

#### 1.2.3 Configuration of VO {#123-vo的配置}

VO (video output) is mainly the VO (Video Output) module actively reads video and graphic data from the corresponding memory location, and outputs video and graphic data through the corresponding display device. The VO part contains two configurations, one is the configuration of timing, the other is the configuration of video layer.

##### 1.2.3.1 VO Time Series Configuration {#1231-vo-时序配置}

The VO timing configuration and the dsi timing configuration use the same configuration parameters, specific row and column are the same, see dsi timing introduction

##### V1.2.3.2 O layer configuration {#v1232-o的layer层配置}

The VO layer layer currently supports 3 layer layers and 4 ost layers. Layer layer can only display yuv image formats (layer0 and layer1 support functionality in [Overview](#1-概述) Figure 1.

##### 1.2.3.3 Configuring VO's writeback function {#1233-vo-的回写功能配置}

VO also supports write back function, this can verify whether the VO configuration is correct, after the VO configuration is completed, the data will be written back to the ddr, convenient to verify whether the configuration of VO occurs exceptions

#### 1.2.4 Debugging the VO module {#124-vo模块的调试方法}

##### 1.2.4.1 Screen testing methods {#1241-屏幕的测试方法}

- You can configure the screen to self-test mode by LP command, see if the image produced is normal
- Read the screen register with LP command to see if there is a return

##### 1.2.4.2 Testing methods for DSI {#1242-dsi-的测试方法}

- After configuring dsi, let the screen go into auto-testing mode, measure the signal and see if it is normal, and also see if the screen produces a color bar image
- Check the err state register of phy, see if there is an err state, which can be checked by proc

##### 1.2.4.3 Test methods for VO {#1243-vo的测试方法}

- After VO configuration is complete, turn on writeback function, and check if it is consistent with the configuration requirements
- Reads the DSI error state register, checks for underflow and overflow in data transfer between VO and DSI, if occurs, adjusts timing appropriately and retries

## 2. API references {#2-api-参考}

### 2.1 TXPHY

The function module provides the following APIs:

- [kd_mpi_set_mipi_phy_attr](#211-kd_mpi_set_mipi_phy_attr)

#### 2.1.1 kd_mpi_set_mipi_phy_attr

Description

Set the frequency of physic

Syntax

k_s32 kd_mpi_set_mipi_phy_attr(k_vo_mipi_phy_attr \*attr)

Parameters

| Parameter name | Description               | Input/output |
|----------|--------------------|-----------|
| attr     | Frequency structure description of Phy | Input      |

Return value

| Return value | Description               |
|--------|--------------------|
| 0      | Success.             |
| Nonzero    | Failure. See the error codes. |

Chip-specific differences

No

Requirements

- Header files: mpi_vo_api.h k_vo_comm.h
- Library: libvo.a

Notes

No

Example

No

Related topics

No

### 2.2 DSI

The function module provides the following APIs:

- [kd_mpi_dsi_set_attr](#221-kd_mpi_dsi_set_attr)
- [kd_mpi_dsi_enable](#222-kd_mpi_dsi_enable)
- [kd_mpi_dsi_send_cmd](#223-kd_mpi_dsi_send_cmd)
- [kd_mpi_dsi_read_pkg](#224-kd_mpi_dsi_read_pkg)
- [kd_mpi_dsi_set_test_pattern](#225-kd_mpi_dsi_set_test_pattern)
- [kd_mpi_dsi_set_lp_mode_send_cmd](#226-kd_mpi_dsi_set_lp_mode_send_cmd)

#### 2.2.1 kd_mpi_dsi_set_attr

Description

Configuring dsi property parameters

Syntax

k_s32 kd_mpi_dsi_set_attr(k_display_mode \*&#91;Parameters&#93;

| Parameter name | Description         | Input/output |
|----------|--------------|-----------|
| attr     | dss attribute parameter | Input      |

Return value

| Return value | Description               |
|--------|--------------------|
| 0      | Success.             |
| Nonzero    | Failure. See the error codes. |

Chip-specific differences

No

Requirements

- Header files: mpi_vo_api.h k_vo_comm.h
- Library: libvo.a

Notes

No

Example

No

Related topics

No

#### 2.2.2 kd_mpi_dsi_enable

Description

Open the dsi

Syntax

k_s32 kd_mpi_dsi_enable(void)

Parameters

No

Return value

| Return value | Description               |
|--------|--------------------|
| 0      | Success.             |
| Nonzero    | Failure. See the error codes. |

Chip-specific differences

No

Requirements

- Header files: mpi_vo_api.h
- Library: libvo.a

Notes

No

Example

No

Related topics

No

#### 2.2.3 kd_mpi_dsi_send_cmd

Description

Dsi Send Command

Syntax

k_s32 kd_mpi_dsi_send_cmd(k_u8 \*data, k_s32 cmd_len)

Parameters

| Parameter name | Description       | Input/output |
|----------|------------|-----------|
| data     | Data sent | Input      |
| cmd_len  | Data length   | Input      |

Return value

| Return value | Description               |
|--------|--------------------|
| 0      | Success.             |
| Nonzero    | Failure. See the error codes. |

Chip-specific differences

No

Requirements

- Header files: mpi_vo_api.h
- Library: libvo.a

Notes

No

Example

No

Related topics

No

#### 2.2.4 kd_mpi_dsi_read_pkg

Description

Dsi read command

Syntax

k_s32 kd_mpi_dsi_read_pkg(k_u8 \*rx_buf, k_s32 cmd_len)

Parameters

| Parameter name | Description       | Input/output |
|----------|------------|-----------|
| rx_buf,  | Accepted data | Input      |
| cmd_len  | Data length   | Input      |

Return value

| Return value | Description               |
|--------|--------------------|
| 0      | Success.             |
| Nonzero    | Failure. See the error codes. |

Chip-specific differences

No

Requirements

- Header files: mpi_vo_api.h
- Library: libvo.a

Notes

No

Example

No

Related topics

No

#### 2.2.5 kd_mpi_dsi_set_test_pattern

Description

Configuring dsi to enter self-test mode

Syntax

k_s32 kd_mpi_dsi_set_test_pattern(void)

&#91;Parameters&#93;,

No

Return value

| Return value | Description               |
|--------|--------------------|
| 0      | Success.             |
| Nonzero    | Failure. See the error codes. |

Chip-specific differences

No

Requirements

- Header files: mpi_vo_api.h
- Library: libvo.a

Notes

No

Example

No

Related topics

No

#### 2.2.6 kd_mpi_dsi_set_lp_mode_send_cmd

Description

Enter the library and enter the command.

Syntax

k_s32 kd_mpi_dsi_set_lp_mode_send_cmd(void)

Parameters

No

Return value

| Return value | Description               |
|--------|--------------------|
| 0      | Success.             |
| Nonzero    | Failure. See the error codes. |

Chip-specific differences

No

Requirements

- Header files: mpi_vo_api.h
- Library: libvo.a

Notes

No

Example

No

Related topics

No

### 2.3 VO

- [kd_mpi_vo_init](#231-kd_mpi_vo_init)
- [kd_mpi_vo_set_dev_param](#232-kd_mpi_vo_set_dev_param)
- [kd_mpi_vo_enable_video_layer](#233-kd_mpi_vo_enable_video_layer)
- [kd_mpi_vo_disable_video_layer](#234-kd_mpi_vo_disable_video_layer)
- [kd_mpi_vo_enable](#235-kd_mpi_vo_enable)
- [kd_mpi_vo_chn_insert_frame](#236-kd_mpi_vo_chn_insert_frame)
- [kd_mpi_vo_chn_dump_frame](#237-kd_mpi_vo_chn_dump_frame)
- [kd_mpi_vo_chn_dump_release](#238-kd_mpi_vo_chn_dump_release)
- [kd_mpi_vo_osd_enable](#239-kd_mpi_vo_osd_enable)
- [kd_mpi_vo_osd_disable](#2310-kd_mpi_vo_osd_disable)
- [kd_mpi_vo_set_video_osd_attr](#2311-kd_mpi_vo_set_video_osd_attr)
- [kd_mpi_vo_set_wbc_attr](#2312-kd_mpi_vo_set_wbc_attr)
- [kd_mpi_vo_enable_wbc](#2313-kd_mpi_vo_enable_wbc)
- [kd_mpi_vo_disable_wbc](#2314-kd_mpi_vo_disable_wbc)
- [kd_display_reset](#2315-kd_display_reset)
- [kd_display_set_backlight](#2316-kd_display_set_backlight)
- [kd_mpi_vo_set_user_sync_info](#2317-kd_mpi_vo_set_user_sync_info)
- kd_mpi_vo_draw_frame

#### 2.3.1 kd_mpi_vo_init

Description

Vo initialization default parameters

Syntax

k_s32 kd_mpi_vo_init(void);

Parameters

No

Return value

| Return value | Description               |
|--------|--------------------|
| 0      | Success.             |
| Nonzero    | Failure. See the error codes. |

Chip-specific differences

No

Requirements

- Header files: mpi_vo_api.h
- Library: libvo.a

Notes

No

Example

No

Related topics

No

#### 2.3.2 kd_mpi_vo_set_dev_param

Description

Dsi Send Command

Syntax

k_s32 kd_mpi_vo_set_dev_param(k_vo_pub_attr \*attr)

Parameters

| Parameter name | Description                             | Input/output |
|----------|----------------------------------|-----------|
| attr     | The video output device's common property tree pointer. | Input      |

Return value

| Return value | Description               |
|--------|--------------------|
| 0      | Success.             |
| Nonzero    | Failure. See the error codes. |

Chip-specific differences

No

Requirements

- Header files: mpi_vo_api.h k_vo_comm.h
- Library: libvo.a

Notes

No

Example

No

Related topics

No

#### 2.3.3 kd_mpi_vo_enable_video_layer

Description

Configure layer property parameters

Syntax

k_s32 kd_mpi_vo_enable_video_layer([k_vo_layer](#315-k_vo_layer) layer)

Parameters

| Parameter name | Description                                                 | Input/output |
|----------|------------------------------------------------------|-----------|
| layer    | Video output video layer number Range of values 【0 – K_MAX_VO_LAYER_NUM】 |  Input     |
| attr     | Video Layer Property Structure Pointer                                 | Input      |

Return value

| Return value | Description               |
|--------|--------------------|
| 0      | Success.             |
| Nonzero    | Failure. See the error codes. |

Chip-specific differences

No

Requirements

- Header files: mpi_vo_api.h
- Library: libvo.a

Notes

No

Example

No

Related topics

No

#### 2.3.4 kd_mpi_vo_disable_video_layer

Description

Close video layer

Syntax

k_s32 kd_mpi_vo_disable_video_layer([k_vo_layer](#315-k_vo_layer) layer)

Parameters

| Parameter name | Description                                                 | Input/output |
|----------|------------------------------------------------------|-----------|
| layer    | Video output video layer number Range of values 【0 – K_MAX_VO_LAYER_NUM】 | Input      |

Return value

| Return value | Description               |
|--------|--------------------|
| 0      | Success.             |
| Nonzero    | Failure. See the error codes. |

Chip-specific differences

No

Requirements

- Header files:
- Repository documents:

Notes

No

Example

No

Related topics

No

#### 2.3.5 kd_mpi_vo_enable

Description

Open vo

Syntax

k_u8 kd_mpi_vo_enable(void);

Parameters

No

Return value

| Return value | Description               |
|--------|--------------------|
| 0      | Success.             |
| Nonzero    | Failure. See the error codes. |

Chip-specific differences

No

Requirements

- Header files:
- Repository documents:

Notes

No

Example

No

Related topics

No

#### 2.3.6 kd_mpi_vo_chn_insert_frame

Description

Insert frame to vo channel

Syntax

k_s32 kd_mpi_vo_chn_insert_frame(k_u32 chn_num, [k_video_frame_info](#3119-k_video_frame_info) \*vf_info)

Parameters

| Parameter name | Description                 | Input/output |
|----------|----------------------|-----------|
| chn_num  | Number of channels             | Input      |
| vf_info  | Structure pointer of video frame. | Input      |

Return value

| Return value | Description               |
|--------|--------------------|
| 0      | Success.             |
| Nonzero    | Failure. See the error codes. |

Chip-specific differences

No

Requirements

- Header files: mpi_vo_api.h k_video_comm.h
- Library: libvo.a

Notes

No

Example

No

Related topics

No

#### 2.3.7 kd_mpi_vo_chn_dump_frame

Description

Grab a frame of data from the channel of vo

Syntax

k_s32 kd_mpi_vo_chn_dump_frame(k_u32 chn_num, [k_video_frame_info](#3119-k_video_frame_info) \*vf_info, k_u32 timeout_ms);

Parameters

| Parameter name   | Description               | Input/output |
|------------|--------------------|-----------|
| chn_num    | Channel id             | Input      |
| vf_info    | Structure pointer of video frame | Input      |
| timeout_ms | Timeout           | Input      |

Return value

| Return value | Description               |
|--------|--------------------|
| 0      | Success.             |
| Nonzero    | Failure. See the error codes. |

Chip-specific differences

No

Requirements

- Header files: mpi_vo_api.h k_video_comm.h
- Library: libvo.a

Notes

No

Example

No

Related topics

No

#### 2.3.8 kd_mpi_vo_chn_dump_release

Description

Release the capture frame

Syntax

k_s32 kd_mpi_vo_chn_dump_release(k_u32 chn_num, const [k_video_frame_info](#3119-k_video_frame_info) \*vf_info);

Parameters

| Parameter name | Description               | Input/output |
|----------|--------------------|-----------|
| chn_num  | Channel id             | Input      |
| vf_info  | Structure pointer of video frame | Input      |

Return value

| Return value | Description               |
|--------|--------------------|
| 0      | Success.             |
| Nonzero    | Failure. See the error codes. |

Chip-specific differences

No

Requirements

- Header files: mpi_vo_api.h k_video_comm.h
- Library: libvo.a

Notes

No

Example

No

Related topics

No

#### 2.3.9 kd_mpi_vo_osd_enable

Description

Open the ost layer

Syntax

k_s32 kd_mpi_vo_osd_enable([k_vo_osd](#314-k_vo_osd) layer)

Parameters

| Parameter name | Description                                               | Input/output |
|----------|----------------------------------------------------|-----------|
| layer    | Video output video level Range of values 【0 – K_MAX_VO_OSD_NUM】 | Input      |

Return value

| Return value | Description               |
|--------|--------------------|
| 0      | Success.             |
| Nonzero    | Failure. See the error codes. |

Chip-specific differences

No

Requirements

- Header files: mpi_vo_api.h k_vo_comm.h
- Library: libvo.a

Notes

No

Example

No

Related topics

No

#### 2.3.10 kd_mpi_vo_osd_disable

Description

Close the oSD layer

Syntax

k_s32 kd_mpi_vo_osd_disable([k_vo_osd](#314-k_vo_osd) layer)

Parameters

| Parameter name | Description                                               | Input/output |
|----------|----------------------------------------------------|-----------|
| layer    | Video output video level Range of values 【0 – K_MAX_VO_OSD_NUM】 | Input      |

Return value

| Return value | Description               |
|--------|--------------------|
| 0      | Success.             |
| Nonzero    | Failure. See the error codes. |

Chip-specific differences

No

Requirements

- Header files: mpi_vo_api.h k_vo_comm.h
- Library: libvo.a

Notes

No

Example

No

Related topics

No

#### 2.3.11 kd_mpi_vo_set_video_osd_attr

Description

Set the oSD layer properties

Syntax

k_s32 kd_mpi_vo_set_video_osd_attr([k_vo_osd](#314-k_vo_osd) layer, [k_vo_video_osd_attr](#3118-k_vo_video_osd_attr) \*attr)

Parameters

| Parameter name       | Description                                               | Input/output |
|----------------|----------------------------------------------------|-----------|
| layer          | Video output video level Range of values 【0 – K_MAX_VO_OSD_NUM】 | Input      |
| osd layer property parameters | osd layer property parameters                                     | Input      |

Return value

| Return value | Description               |
|--------|--------------------|
| 0      | Success.             |
| Nonzero    | Failure. See the error codes. |

Chip-specific differences

No

Requirements

- Header files: mpi_vo_api.h k_vo_comm.h
- Library: libvo.a

Notes

No

Example

No

Related topics

No

#### 2.3.12 kd_mpi_vo_set_wbc_attr

Description

Set Writeback Properties

Syntax

k_s32 kd_mpi_vo_set_wbc_attr([k_vo_wbc_attr](#3112-k_vo_wbc_attr) \*attr)

Parameters

| Parameter name | Description               | Input/output |
|----------|--------------------|-----------|
| attr     | writeback attribute parameters | Input      |

Return value

| Return value | Description               |
|--------|--------------------|
| 0      | Success.             |
| Nonzero    | Failure. See the error codes. |

Chip-specific differences

No

Requirements

- Header files: mpi_vo_api.h k_vo_comm.h
- Library: libvo.a

Notes

No

Example

No

Related topics

No

#### 2.3.13 kd_mpi_vo_enable_wbc

Description

Enable writeback

Syntax

k_s32 kd_mpi_vo_enable_wbc(void)

Parameters

No

Return value

| Return value | Description               |
|--------|--------------------|
| 0      | Success.             |
| Nonzero    | Failure. See the error codes. |

Chip-specific differences

No

Requirements

- Header files: mpi_vo_api.h k_vo_comm.h
- Library: libvo.a

Notes

No

Example

No

Related topics

No

#### 2.3.14 kd_mpi_vo_disable_wbc

Description

Close writeback

Syntax

k_s32 kd_mpi_vo_disable_wbc(void)

Parameters

No

Return value

| Return value | Description               |
|--------|--------------------|
| 0      | Success.             |
| Nonzero    | Failure. See the error codes. |

Chip-specific differences

No

Requirements

- Header files: mpi_vo_api.h k_vo_comm.h
- Library: libvo.a

Notes

No

Example

No

Related topics

No

#### 2.3.15 kd_display_reset

Description

Reset video output subsystem

Syntax

k_s32 kd_display_reset(void)

Parameters

No

Return value

| Return value | Description               |
|--------|--------------------|
| 0      | Success.             |
| Nonzero    | Failure. See the error codes. |

Chip-specific differences

No

Requirements

- Header files: mpi_vo_api.h k_vo_comm.h
- Library: libvo.a

Notes

No

Example

No

Related topics

No

#### 2.3.16 kd_display_set_backlight

Description

Reset the screen and turn on the backlight

Syntax

k_s32 kd_display_set_backlight(void)

Parameters

No

Return value

| Return value | Description               |
|--------|--------------------|
| 0      | Success.             |
| Nonzero    | Failure. See the error codes. |

Chip-specific differences

No

Requirements

- Header files: mpi_vo_api.h k_vo_comm.h
- Library: libvo.a

Notes

No

Example

No

Related topics

No

#### 2.3.17 kd_mpi_vo_set_user_sync_info

Description

Set user interface time series information for configuration of clock source, clock size and clock sub-frequency ratio

Syntax

k_s32 kd_mpi_vo_set_user_sync_info([k_vo_user_sync_info](#318-k_vo_user_sync_info) \*sync_info)

Parameters

| Parameter name | Description            | Input/output |
| -------- | --------------- | --------- |
| pre_div  | User sub-frequency      | Input      |
| clk_en   | Subfrequency enable |           |

Return value

| Return value | Description               |
|--------|--------------------|
| 0      | Success.             |
| Nonzero    | Failure. See the error codes. |

Chip-specific differences

No

Requirements

- Header files: mpi_vo_api.h k_vo_comm.h
- Library: libvo.a

Notes

No

Example

No

Related topics

No

#### 2.3.18 kd_mpi_vo_draw_frame

Description

Painting box

Syntax

k_s32 kd_mpi_vo_draw_frame([k_vo_draw_frame](#3115-k_vo_draw_frame) \*frame)

Parameters

| Parameter name | Description           | Input/output |
|----------|----------------|-----------|
| frame    | Property parameters of the box | Input      |

Return value

| Return value | Description               |
|--------|--------------------|
| 0      | Success.             |
| Nonzero    | Failure. See the error codes. |

Chip-specific differences

No

Requirements

- Header files: mpi_vo_api.h k_vo_comm.h
- Library: libvo.a

Notes

No

Example

No

Related topics

No

#### 2.3.19 kd_mpi_get_connector_info

Description

Get the data structure of a connector by connection type

Syntax

k_s32 kd_mpi_get_connector_info([k_connector_type](#3120-k_connector_type) connector_type, [k_connector_info](#3125-k_connector_info) \*connector_info)

Parameters

| Parameter name       | Description             | Input/output |
| -------------- | ---------------- | --------- |
| connector_type | Type of connector     | Input      |
| connector_info | Data structure of connectors | Input      |

Return value

| Return value | Description               |
| ------ | ------------------ |
| 0      | Success.             |
| Nonzero    | Failure. See the error codes. |

Chip-specific differences

No

Requirements

- Header files: mpi_vo_api.h k_vo_comm.h k_connector_comm.h
- Library: libvo.a libconnector.a

Notes

No

Example

No

Related topics

No

#### 2.3.20 kd_mpi_connector_open

Description

Get the data structure of a connector by connection type

Syntax

k_s32 kd_mpi_connector_open(const char \*connector_name)

Parameters

| Parameter name       | Description             | Input/output |
| -------------- | ---------------- | --------- |
| connector_name | Device node of connector | Input      |

Return value

| Return value | Description                |
| ------ | ------------------- |
| fd     | Return to the previous page |
| Less than 0  | Failure. See the error codes.  |

Chip-specific differences

No

Requirements

- Header files: mpi_vo_api.h k_vo_comm.h k_connector_comm.h
- Library: libvo.a libconnector.a

Notes

No

Example

No

Related topics

No

#### 2.3.21 kd_mpi_connector_power_set

Description

Power on the connector

Syntax

k_s32 kd_mpi_connector_power_set(k_s32 fd, k_bool on)

Parameters

| Parameter name | Description             | Input/output |
| -------- | ---------------- | --------- |
| fd       | Device node of connector | Input      |
| on       | Switches for Connector Equipment | Input      |

Return value

| Return value | Description               |
| ------ | ------------------ |
| 0      | Success.             |
| Nonzero    | Failure. See the error codes. |

Chip-specific differences

No

Requirements

- Header files: mpi_vo_api.h k_vo_comm.h k_connector_comm.h
- Library: libvo.a libconnector.a

Notes

No

Example

No

Related topics

No

#### 2.3.22 kd_mpi_connector_init

Description

Initialization of vo connector

Syntax

k_s32 kd_mpi_connector_init(k_s32 fd, [k_connector_info](#3125-k_connector_info) info)

Parameters

| Parameter name | Description               | Input/output |
| -------- | ------------------ | --------- |
| fd       | Device node of connector   | Input      |
| info     | Parameters for Connector Initialization | Input      |

Return value

| Return value | Description               |
| ------ | ------------------ |
| 0      | Success.             |
| Nonzero    | Failure. See the error codes. |

Chip-specific differences

No

Requirements

- Header files: mpi_vo_api.h k_vo_comm.h k_connector_comm.h
- Library: libvo.a libconnector.a

Notes

No

Example

No

Related topics

No

#### 2.3.23 kd_mpi_connector_get_negotiated_data

Description

Display driver and display automatically negotiate resolution, and when negotiated successfully, negotiated data is saved to the negotiated_data variable

Syntax

k_s32 kd_mpi_connector_get_negotiated_data(k_s32 fd, [k_connector_negotiated_data](#3126-k_connector_negotiated_data) *negotiated_data);

Parameters

| Parameter name        | Description                                | Input/output |
| --------------- | ----------------------------------- | --------- |
| fd              | File descriptor                          | Input      |
| negotiated_data | Data after negotiation between Display Driver and HDMI Monitor | Input      |

Return value

| Return value | Description                                          |
| ------ | --------------------------------------------- |
| >= 1   | Successful, number of resolutions supported by the Display driver after adaptation |
| -1     | Failed, see error code                              |

Chip-specific differences

No

Requirements

- Header files: mpi_vo_api.h k_vo_comm.h k_connector_comm.h
- Library: libvo.a libconnector.a

Notes

kd_mpi_connector_get_negotiated_data() will only negotiate with the display, and will not set the optimal resolution on VO, DSI, HDMI modules after successful negotiation

Example

No

Related topics

No

#### 2.3.24 kd_mpi_connector_adapt_resolution

Description

Display driver and monitor automatically negotiate resolutions, and the negotiated data is saved to the negotiated_data variable after successful negotiation, and the optimal resolution is set to VO, DSI, HDMI modules

Syntax

k_s32 kd_mpi_connector_adapt_resolution(k_connector_type type, [k_connector_negotiated_data](#3126-k_connector_negotiated_data) *negotiated_data)

Parameters

| Parameter name        | Description                                                         | Input/output |
| --------------- | ------------------------------------------------------------ | --------- |
| type            | The device node of the connector, HDMI interface is usually set to LT9611_MIPI_ADAPT_RESOLUTION | Input      |
| negotiated_data | Data after negotiation between Display Driver and HDMI Monitor                          | Input      |

Return value

| Return value | Description             |
| ------ | ---------------- |
| 0      | Success             |
| -1     | Failed, see error code |

Chip-specific differences

No

Requirements

- Header files: mpi_vo_api.h k_vo_comm.h k_connector_comm.h
- Library: libvo.a libconnector.a

Notes

1 kd_mpi_connector_adapt_resolution() internally by calling kd_mpi_connector_get_negotiated_data() and displays for negotiation

2 When the application calls the kd_mpi_connector_adapt_resolution() function to complete adaptive settings, it can still be called
kd_mpi_get_connector_info(), kd_mpi_connector_open(), kd_mpi_connector_power_set(), kd_mpi_connector_init() Reset output resolution

Example

No

Related topics

No

#### 2.3.25 kd_mpi_connector_set_mirror

Description

Setting up screen mirroring function

Syntax

k_s32 kd_mpi_connector_set_mirror(k_s32 fd, k_connector_mirror mirror)

Parameters

| Parameter name | Description              | Input/output |
| -------- | ----------------- | --------- |
| fd       | File descriptor        | Input      |
| mirror   | Screen mirroring functionality | Input      |

Return value

| Return value | Description             |
| ------ | ---------------- |
| 0      | Success             |
| -1     | Failed, see error code |

Chip-specific differences

No

Requirements

- Header files: mpi_vo_api.h k_vo_comm.h k_connector_comm.h
- Library: libvo.a libconnector.a

Notes

1 kd_mpi_connector_adapt_resolution() internally by calling kd_mpi_connector_get_negotiated_data() and displays for negotiation

2 When the application calls the kd_mpi_connector_adapt_resolution() function to complete adaptive settings, it can still be called
kd_mpi_get_connector_info(), kd_mpi_connector_open(), kd_mpi_connector_power_set(), kd_mpi_connector_init() Reset output resolution

Example

No

Related topics

No

## 3. Data types {#3-数据类型}

### 3.1 VO

#### 3.1.1 k_vo_intf_sync

Description

Define resolution and frame rate in video

Definition

```c
typedef enum {
K_VO_OUT_1080P30,
K_VO_OUT_1080P60,
}k_vo_intf_sync;
```

Members

| Member name               | Description                                           |
|------------------------|------------------------------------------------|
| K_VO_OUT_1080P30       | 1080 is 1920x1080 pixels.30 is 30fps.      |
| K_VO_OUT_1080P60       | 1080 is 1920x1080 pixels. 60 is 60fps.      |
| K_VO_OUT_1080x1920P30  | 1080x1920 is represented by 1080x1920 pixels.30 represents 30fps |
| K_VO_OUT_11080x1920P60 | 1080x1920 is represented by 1080x1920 pixels.60 represents 60fps |

Notes

No

Related data types and interfaces

#### 3.1.2 k_vo_intf_type

Description

Define resolution and frame rate in video

Definition
```
typedef enum {
&emsp;K_VO_INTF_MIPI = 0,
}k_vo_intf_type;
```
Members

| Member name       | Description      |
|----------------|-----------|
| K_VO_INTF_MIPI | Mipi interface |

Notes

No

Related data types and interfaces

#### 3.1.3 k_pixel_format

Description

Displays the data formats supported by the layer in question. The structure below lists only the supported data formats, not all data formats

Definition
```
typedef enum {  
/\*yuv\*/  
&emsp;PIXEL_FORMAT_YVU_PLANAR_420,
&emsp;PIXEL_FORMAT_YVU_PLANAR_422,
/\*RGB\*/  
&emsp;PIXEL_FORMAT_RGB_565,
&emsp;PIXEL_FORMAT_RGB_888,
/\*ARGB\*/  
&emsp;PIXEL_FORMAT_ARGB_8888,
&emsp;PIXEL_FORMAT_ARGB_4444,
&emsp;PIXEL_FORMAT_ARGB_1555,
&emsp;PIXEL_FORMAT_RGB_MONOCHROME_8BPP,
}k_pixel_format;
```
Members

| Member name                         | Description        |
|----------------------------------|-------------|
| PIXEL_FORMAT_YVU_PLANAR_420      | YUV420 NV12 |
| PIXEL_FORMAT_YVU_PLANAR_422      | YUV422 NV16 |
| PIXEL_FORMAT_RGB_565             | RGB565      |
| PIXEL_FORMAT_RGB_888             | RGB888      |
| PIXEL_FORMAT_RGB_MONOCHROME_8BPP |  8 BIT RGB  |
| PIXEL_FORMAT_ARGB_8888           | ARGB8888    |
| PIXEL_FORMAT_ARGB_4444           | ARGB4444    |
| PIXEL_FORMAT_ARGB_1555           | ARGB1444    |

Notes

No

Related data types and interfaces

No

#### 3.1.4 k_vo_osd

Description

Number of OSDs and number of each OSD

Definition
```
typedef enum {  
&emsp;K_VO_OSD0,
&emsp;K_VO_OSD1,
&emsp;K_VO_OSD2,
&emsp;K_VO_OSD3,
&emsp;K_MAX_VO_OSD_NUM,
}k_vo_osd;
```
Members

| Member name         | Description                |
|------------------|---------------------|
| K_VO_OSD0        | Level 0 oSD            |
| K_VO_OSD1        | Level 1 osd            |
| K_VO_OSD2        | Level 2 osd            |
| K_VO_OSD3        | Level 3 OSD            |
| K_MAX_VO_OSD_NUM |  Maximum number of OSD layer markers |

Notes

No

Related data types and interfaces

No

#### 3.1.5 k_vo_layer

Description

The number of layers and the number of each layer

Definition
```
typedef enum {  
&emsp;K_VO_LYAER0 = 0,
&emsp;K_VO_LYAER1,
&emsp;K_VO_LYAER2,
&emsp;K_MAX_VO_LAYER_NUM,
}k_vo_layer;
```
Members

| Member name           | Description                  |
|--------------------|-----------------------|
| K_VO_LYAER0        | Layer 0            |
| K_VO_LYAER1        | Layer 1            |
| K_VO_LYAER2        | Layer 2            |
| K_VO_LYAER3        | Layer 3            |
| K_MAX_VO_LAYER_NUM |  layer Maximum number of layers marked |

Notes

No

Related data types and interfaces

No

#### 3.1.6 k_vo_rotation

Description

Features supported by Layer rotation

Definition
```
typedef enum {
&emsp;K_ROTATION_0 = (0x01L \<\< 0),
&emsp;K_ROTATION_90 = (0x01L \<\< 1),
&emsp;K_ROTATION_180 = (0x01L \<\< 2),
&emsp;K_ROTATION_270 = (0x01L \<\< 3),
} k_vo_rotation;
```
Notes

No

Related data types and interfaces

No

#### 3.1.7 k_vo_mirror_mode

Description

Features supported by Layer mirror.

Definition
```
typedef enum {
&emsp;K_VO_MIRROR_NONE = (0x01L \<\< 4),
&emsp;K_VO_MIRROR_HOR = (0x01L \<\< 5),
&emsp;K_VO_MIRROR_VER = (0x01L \<\< 6),
&emsp;K_VO_MIRROR_BOTH = (0x01L \<\< 7),
} k_vo_mirror_mode;
```
Members

| Member name         | Description                    |
|------------------|-------------------------|
| K_VO_MIRROR_NONE | Layer Not Mirrored        |
| K_VO_MIRROR_HOR  | Layer Only horizontal mirrot    |
| K_VO_MIRROR_VER  | Layer only vertical mirror     |
| K_VO_MIRROR_BOTH | Layer to mirror vertically and horizontally |

Notes

No

Related data types and interfaces

No

#### 3.1.8 k_vo_user_sync_info

Description

User custom clock frequency.

Definition
```
typedef struct {
&emsp;k_u32 ext_div;
&emsp;k_u32 dev_div;
&emsp;k_u32 clk_en;
} k_vo_user_sync_info;
```
Members

| Member name | Description             |
|----------|------------------|
| ext_div; | Clkext Frequency Division      |
| dev_div  | Clk subfrequency         |
| clk_en   | Display Clock Enable |

Notes

No

Related data types and interfaces

No

#### 3.1.9 k_vo_point

Description

Define coordinate information structures.

Definition
```
typedef struct {
&emsp;k_u32 x;
&emsp;k_u32 y;
}k_vo_point;
```
Members

| Member name | Description   |
|----------|--------|
| x        | Horizontal coordinates |
| y        | Vertical coordinates |

Notes

No

Related data types and interfaces

No

#### 3.1.10 k_vo_size

Description

Define the size of the information structure.

Definition
```
typedef struct {
&emsp;k_u32 width;
&emsp;k_u32 height;
} k_vo_size;
```
Members

| Member name | Description |
|----------|------|
| width    | Width |
| height   | Altitude |

Notes

No

Related data types and interfaces

No

#### 3.1.11 k_vo_video_layer_attr

Description

Define display layer properties

Definition
```
typedef struct {
&emsp;k_point display_rect;
&emsp;k_size img_size;
&emsp;k_pixel_format pixel_format;
&emsp;k_u32 stride;
&emsp;k_u32 uv_swap_en;
&emsp;k_u32 alptha_tpye; //only osd use  
} k_vo_video_layer_attr;
```
Members

| Member name      | Description                                                                                                                                                            |
|---------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| display_rect; | Starting position of the OSD layer                                                                                                                                             |
| img_size      | Image resolution structure, i.e. size of the composite image                                                                                                                              |
| pixel_format  | Data formats supported by video layers                                                                                                                                            |
| stride        | Stride of the image                                                                                                                                                    |
| uv_swap_en    | UV exchange                                                                                                                                                         |
| alptha_tpye   | Alptha type, used only on the oSD layer. It is divided into fixed alpha (256 levels), R in RGB as alpha channel, G in RGB as alpha channel, B in RGB as alpha channel, and alpha channel as alpha channel |

Notes

alptha_tpye is used only for oSD layers

Related data types and interfaces

No

#### 3.1.12 k_vo_wbc_attr

Description

Define the writeback property.

Definition
```
typedef struct {
&emsp;[k_vo_size](#3110-k_vo_size) target_size;
&emsp;[k_pixel_format](#313-k_pixel_format) pixel_format;
&emsp;k_u32 stride;
&emsp;k_u32 y_phy_addr;
} k_vo_wbc_attr;
```
Members

| Member name       | Description       |
|---------------|------------|
| target_size   | Target size of writeback  |
| pixel_format  | Data formats to write back |
| pixel_format  | Data format   |
| stride;       | Return to Stride   |
| y_addr        | Physical address of the image write back    |

Notes

y_addr needs to allocate space

Related data types and interfaces

No

#### 3.1.13 k_vo_pub_attr

Description

Configure the public properties of the video output device.

Definition
```
typedef struct {
&emsp;k_u32 bg_color; //yuv
&emsp;[k_vo_intf_type](#312-k_vo_intf_type) intf_type;
&emsp;[k_vo_intf_sync](#311-k_vo_intf_sync) intf_sync;
&emsp;[k_vo_display_resolution](#3116-k_vo_display_resolution) \*sync_info;
&emsp;}k_vo_pub_attr; |
```
Members

|           |                          |
|-----------|--------------------------|
| Member name  | Description                     |
| bg_color  | Background color                   |
| type      | Interface type, currently only supports mipi |
| intf_sync | Resolution and frame rate in video     |
| sync_info | Time sequence of image output           |

Notes

No

Related data types and interfaces

No

#### 3.1.14 k_vo_scaler_attr

Description

Define the scaler property

Definition
```
typedef struct{
&emsp;k_size in_size;
&emsp;k_size out_size;
&emsp;k_u32 stride;
}k_vo_scaler_attr;
```
Members

| Member name | Description               |
|----------|--------------------|
| in_size  | Dimensions of the input         |
| out_size | Dimensions of the output         |
| stride   | Stride of Input       |
| y_addr   | Physical address of the image write back |

Notes

No

Related data types and interfaces

No

#### 3.1.15 k_vo_draw_frame

Description

Define the properties of the box

Definition
```
typedef struct {
&emsp;k_u32 draw_en;
&emsp;k_u32 line_x_start;
&emsp;k_u32 line_y_start;
&emsp;k_u32 line_x_end;
&emsp;k_u32 line_y_end;
&emsp;k_u32 frame_num;
}k_vo_draw_frame;
```
Members

| Member name     | Description                     |
|--------------|--------------------------|
| draw_en      | Frame Enable                 |
| line_x_start | Start of X direction             |
| line_y_start | Start of y direction              |
| line_x_end   | End of X direction unknown          |
| line_y_end   | End of y direction unknown          |
| frame_num    | The current number of the box &#91;0 - 16&#93; |

Notes

No

Related data types and interfaces

No

#### 3.1.16 k_vo_display_resolution

Description

Display timing property.

Definition
```
typedef struct{
&emsp;k_u32 pclk;
&emsp;k_u32 phyclk;
&emsp;k_u32 htotal;
&emsp;k_u32 hdisplay;
&emsp;k_u32 hsync_len;
&emsp;k_u32 hback_porch;
&emsp;k_u32 hfront_porch;
&emsp;k_u32 vtotal;
&emsp;k_u32 vdisplay;
&emsp;k_u32 vsync_len;
&emsp;k_u32 vback_porch;
&emsp;k_u32 vfront_porch;
} k_vo_display_resolution;
```
Members

| Member name     | Description               |
|--------------|--------------------|
| pclk         | The pix clk frequency of Vo  |
| phyclk       |  Frequency of d-phy      |
| htotal       | Total pixels of a line       |
| hdisplay     | Number of effective pixels per line |
| hsync_len    | Number of pixels in line sync   |
| hback_porch  | Number of pixels of the back shoulder    |
| hfront_porch | Number of pixels of the front shoulder    |
| vtotal       | Total number of lines             |
| vdisplay     | Number of valid lines per frame     |
| vsync_len    | Number of pixels in frame synchronization   |
| vback_porch  | Number of rows of back shoulder        |
| vfront_porch | Number of rows of front shoulder        |

Notes

No

Related data types and interfaces

No

#### 3.1.17 k_vo_mipi_phy_attr

&#91;&#91;Notes&#93;

Define the structure of the mipi phy frequency

Definition
```
typedef struct {
&emsp;k_u32 n;
&emsp;k_u32 m;
&emsp;k_u32 voc;
&emsp;k_u32 phy_lan_num;
&emsp;k_u32 hs_freq;
}k_vo_mipi_phy_attr;
```
Members

| Member name    | Description           |
|-------------|----------------|
| n           | Pll coefficient       |
| m           | Pll coefficient       |
| voc         | Pll coefficient       |
| hs_freq     | Frequency range of Phy |
| phy_lan_num | Number of Lans in Phy |

Notes

No

Related data types and interfaces

No

#### 3.1.18 k_vo_video_osd_attr

Description

Configure the public properties of the oSD layer.

Definition
```
typedef struct {
&emsp;[k_vo_point](#3110-k_vo_size) display_rect;
&emsp;[k_vo_size](#3110-k_vo_size) img_size;
&emsp;[k_pixel_format](#313-k_pixel_format) pixel_format;
&emsp;k_u32 stride;
&emsp;k_u8 global_alptha;
} k_vo_video_osd_attr;
```
Members

| Member name      | Description       |
|---------------|------------|
| display_rect  | Location information   |
| img_size      | Effective size |
| pixel_format  | Data format   |
| stride;       | Stride     |
| global_alptha | Transparency     |

Notes

No

Related data types and interfaces

No

#### 3.1.19 k_video_frame_info

Description

A frame of information.

Definition
```
typedef struct {
&emsp;k_video_frame v_frame; /\*\*\< Video picture frame \*/
&emsp;k_u32 pool_id; /\*\*\< VB pool ID \*/
&emsp;k_mod_id mod_id; /\*\*\< Logical unit for generating video frames \*/
} k_video_frame_info;
```
Members

| Member name | Description        |
|----------|-------------|
| v_frame  | Information of the frame    |
| pool_id  | VB pool ID  |
| mod_id   | ID of the video frame |

Notes

No

Related data types and interfaces

No

#### 3.1.20 k_connector_type

Description

Type of connected screen.

Definition
```
typedef enum {  
&emsp;HX8377_V2_MIPI_4LAN_1080X1920_30FPS;
&emsp;LT9611_MIPI_4LAN_1920X1080_60FPS;
&emsp;LT9611_MIPI_4LAN_1920X1080_30FPS;
} k_connector_type;
```
Members

| Member name                            | Description                |
| ----------------------------------- | ------------------- |
| v_frame                             | Information of the frame            |
| HX8377_V2_MIPI_4LAN_1080X1920_30FPS | hx8377 Screen Initialization    |
| LT9611_MIPI_4LAN_1920X1080_60FPS    | HDMI 1080p60 Initialization |
| LT9611_MIPI_4LAN_1920X1080_30FPS    | HDMI 1080p30 Initialization |

Notes

No

Related data types and interfaces

No

#### 3.1.21 k_dsi_lan_num

Description

The number of lanes in the dsi.

Definition
```
typedef enum {  
&emsp;K_DSI_1LAN = 0,  
&emsp;K_DSI_2LAN = 1,  
&emsp;K_DSI_4LAN = 3,  
} k_dsi_lan_num;
```
Members

| Member name   | Description    |
| ---------- | ------- |
| K_DSI_1LAN | 1-line mode |
| K_DSI_2LAN | 2-line mode |
| K_DSI_4LAN | 4-line mode |

Notes

No

Related data types and interfaces

No

#### 3.1.22 k_dsi_work_mode

Description

The working mode of DSI

Definition
```
typedef enum{  
&emsp;K_BURST_MODE = 0,  
&emsp;K_NON_BURST_MODE_WITH_SYNC_EVENT = 1,  
&emsp;K_NON_BURST_MODE_WITH_PULSES = 2,  
} k_dsi_work_mode;
```
Members

| Member name                         | Description                             |
| -------------------------------- | -------------------------------- |
| K_BURST_MODE                     | Dsi working in brust mode             |
| K_NON_BURST_MODE_WITH_SYNC_EVENT | DSI works in non brust event mode  |
| K_NON_BURST_MODE_WITH_PULSES     | DSI works in non brust pulses mode |

Notes

No

Related data types and interfaces

No

#### 3.1.23 k_vo_dsi_cmd_mode

Description

The mode of sending the command.

Definition
```
typedef enum {  
&emsp;K_VO_LP_MODE,  
&emsp;K_VO_HS_MODE,  
} k_vo_dsi_cmd_mode;
```
Members

| Member name     | Description            |
| ------------ | --------------- |
| K_VO_LP_MODE | lp mode send command |
| K_VO_HS_MODE | hs mode send command |

Notes

No

Related data types and interfaces

No

#### 3.1.24 k_connectori_phy_attr

Description

connector Connector Information about how to configure the physic.

Definition
```
typedef struct {  
&emsp;k_u32 n;  
&emsp;k_u32 m;  
&emsp;k_u32 voc;  
&emsp;k_u32 hs_freq;  
} k_connectori_phy_attr;
```
Members

| Member name | Description           |
| -------- | -------------- |
| n        | Pll coefficient       |
| m        | Pll coefficient       |
| voc      | Pll coefficient       |
| hs_freq  | Frequency range of Phy |

Notes

No

Related data types and interfaces

No

#### 3.1.25 k_connector_info

Description

Connector information.

Definition
```
typedef struct {  
&emsp;const char *connector_name;  
&emsp;k_u32 screen_test_mode;  
&emsp;k_u32 dsi_test_mode;  
&emsp;k_u32 bg_color;  
&emsp;k_u32 intr_line;  
&emsp;[k_dsi_lan_num](#3121-k_dsi_lan_num) lan_num;  
&emsp;[k_dsi_work_mode](#3122-k_dsi_work_mode) work_mode;  
&emsp;[k_vo_dsi_cmd_mode](#3123-k_vo_dsi_cmd_mode) cmd_mode;  
&emsp;[k_connectori_phy_attr](#3124-k_connectori_phy_attr) phy_attr;  
&emsp;[k_vo_display_resolution](#3116-k_vo_display_resolution) resolution;  
&emsp;[k_connector_type](#3120-k_connector_type) type;  
} k_connector_info;
```
Members

| Member name | Description        |
| -------- | ----------- |
| v_frame  | Information of the frame    |
| pool_id  | VB pool ID  |
| mod_id   | ID of the video frame |

Notes

No

Related data types and interfaces

No

#### 3.1.26 k_connector_negotiated_data

Description

Data after negotiation between Display Driver and HDMI Monitor

Definition

```C
typedef struct {  
&emsp;k_u32 connection_status;  
&emsp;k_u32 negotiated_count;  
&emsp;k_connector_type negotiated_types[256];  
} k_connector_negotiated_data;

```

Members

| Member name              | Description                                                         |
| --------------------- | ------------------------------------------------------------ |
| connection_status     | HDMI interface connection status                                             |
| negotiated_count      | Number of resolutions supported by the Display driver after consultation with the HDMI monitor   |
| negotiated_types[256] | Display driver and HDMI monitor negotiated, list of resolutions supported by the Display driver, negotiated_types&#91;0&#93; indicates the best resolution |

Notes

No

Related data types and interfaces

No

#### 3.1.27 k_connector_mirror

Description

Display driven mirror function

Definition

```C
typedef enum {  
&emsp;K_CONNECTOR_MIRROR_HOR = 1,  
&emsp;K_CONNECTOR_MIRROR_VER,  
&emsp;K_CONNECTOR_MIRROR_BOTH,  
}k_connector_mirror;

```

Members

| Member name                | Description               |
| ----------------------- | ------------------ |
| K_CONNECTOR_MIRROR_HOR  | Horizontal mirror         |
| K_CONNECTOR_MIRROR_VER  | Vertical mirror         |
| K_CONNECTOR_MIRROR_BOTH | Mirror horizontally and vertically |

Notes

No

Related data types and interfaces

No



## 4. Error code {#4-错误码}

Table 41 xxx API error codes

| Error code   | Macro definition                 | Description           |
| ---------- | ---------------------- | -------------- |
| 0xa00b8006 | K_ERR_VO_NULL_PTR      | Parameter empty pointer error |
| 0xa00b8001 | K_ERR_VO_INVALID_DEVID | Invalid dev id     |
| 0xa00b8002 | K_ERR_VO_INVALID_CHNID | Invalid chn id    |
| 0xa00b8005 | K_ERR_VO_UNEXIST       | Video cache does not exist |
| 0xa00b8004 | K_ERR_VO_EXIST         | Video cache is present   |
| 0xa00b8003 | K_ERR_VO_ILLEGAL_PARAM | Invalid parameter setting   |
| 0xa00b8010 | K_ERR_VO_NOTREADY      | Not ready yet.     |
| 0xa00b8012 | K_ERR_VO_BUSY          | System busy         |
| 0xa00b8007 | K_ERR_VO_NOT_CONFIG    | Configuration not allowed     |
| 0xa00b8008 | K_ERR_VO_NOT_SUPPORT   | Not supported operations   |
| 0xa00b8009 | K_ERR_VO_NOT_PERM      | Operation not allowed     |
| 0xa00b800c | K_ERR_VO_NOMEM         | Memory allocation failed   |
| 0xa00b800d | K_ERR_VO_NOBUF         | No buff       |
| 0xa00b800e | K_ERR_VO_BUF_EMPTY     | Buf is empty       |
| 0xa00b800f | K_ERR_VO_BUF_FULL      | Buf is full       |
| 0xa00b8011 | K_ERR_VO_BADADDR       | Incorrect address     |
| 0xa00b8012 | K_ERR_VO_BUSY          | System busy         |
|            |                        |                |
