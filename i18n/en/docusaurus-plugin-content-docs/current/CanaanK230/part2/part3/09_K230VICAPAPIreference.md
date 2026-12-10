---
sidebar_position: 9
---
# K230 VICAP API

## 1. Overview {#1-概述}

### 1.1. Overview {#11-概述}

VICAP subsystem is the subsystem in K230 SOC responsible for video image input capture processing. By real-time processing of sensor output signal, it obtains restored and enhanced digital image, making it closer to the image seen in the human eye. Mainly includes MIPI RxDphy, MIPI CSI, ISP and DW. MIPI is used to receive high-speed differential signal from sensor, and turn it to DVP interface, for ISP processing; ISP is used for image information processing; DW is used for fisheye correction and multi-channel resize output.

This document mainly describes the application programming interface for the VICAP module, which provides an operating interface and configuration parameters for application developers to capture video image data through the VICAP module.

### 1.2 Functional description {#12-功能描述}

#### 1.2.1 VICAP

The VICAP module is an abstract description of the entire image acquisition processing unit.

The VICAP hardware consists of Sensor, VI, ISP, Dewarp four modules (as shown in Figure 1-1). Support up to three sensors simultaneously, MCM module through the ISP internally realize time reuse management of multiple sensors, multiple sensor output data through MCM memory interface write to DDR, then read through the read interface and loaded to ISP Pipeline for processing.

![](../../../../../../../docs/CanaanK230/part2/part3/images/745a46d8e083d93521d0c5233bdaccdd.png)

Figure 1-1 VICAP hardware architecture diagram

The VICAP software architecture is shown in Figure 1-2, from top to bottom: application interface layer, media interface layer, system framework layer, driver layer and hardware layer.

- Application Layer Interface: Provides an API interface in the form of kd_mapi_vicap_xxx and instructions for use. It is a further package of the function interface provided by the Media Interface Layer submodules, simplifying the application development process.
- Media interface layer: This layer consists of VICAP submodules, each of which provides its own media interface API package.
- Framework layer: This layer is responsible for controlling and managing the software functions and business logic of the entire VICAP system. By integrating the interfaces and functions provided by the individual submodules, it forms a complete set of VICAP system control logic and processes.
- Driver layer: The collection of kernel driver functions for each hardware module of VICAP.

Hardware layer: The collection of specific hardware modules of VICAP, including sensors.

![](../../../../../../../docs/CanaanK230/part2/part3/images/250b6c36cbd4447bd8c734548fc3b890.png)

#### 1.2.2 Sensor

The Sensor module is one of the data sources for VICAP image capture, responsible for configuring the operational parameters and working mode of the image sensor unit.

The K230 platform supports many types of sensor interfaces, we will use the most common MIPI CSI interface Sensor as an example. The sensor and the main control platform hardware connection diagram is as follows:

![The description has been automatically generated](../../../../../../../docs/CanaanK230/part2/part3/images/e20100e34c268ad615e69966cb28e5a6.png)

Figure 1-3

The master controls the sensor's work by sending configuration registers via I2C interface, and the sensor sends image data to the master SOC via MIPI CSI interface.

The sensor module system architecture is shown in Figure 1-4 below:

![Graphical User Interface, Application, Email Description Auto-generated](../../../../../../../docs/CanaanK230/part2/part3/images/camera_sensor_arch.png)

Figure 1-4 Sensor system diagram

Media interface layer, hardware driver layer, and hardware layer

- Media interface layer: Provides the kd_mpi_sensor_xxx interface to external modules to operate and access sensor devices.
- The driver layer: This layer consists of two parts, sensor_dev and sensor_drv.
- sensor_dev: registers device driver files and provides the implementation of file operation interfaces. By registering device files, nodes/dev/sensorxxProvides user-space programs with access to kernel drivers.
- sensor_drv: hardware driver for specific sensors, and packaging sensor-specific operations as a unified interface.
- Hardware layer: sensor module hardware, currently supporting up to three hardware sensors simultaneously.

## 2. API references {#2-api-参考}

### 2.1 VICAP

The function module provides the following APIs:

- [kd_mpi_vicap_get_sensor_info](https://www.kendryte.com/k230/dev/zh/01_software/board/mpp/K230_VICAP_API参考.html#kd-mpi-vicap-get-sensor-info)
- [kd_mpi_vicap_set_dev_attr](https://www.kendryte.com/k230/dev/zh/01_software/board/mpp/K230_VICAP_API参考.html#kd-mpi-vicap-set-dev-attr)
- [kd_mpi_vicap_get_dev_attr](https://www.kendryte.com/k230/dev/zh/01_software/board/mpp/K230_VICAP_API参考.html#kd-mpi-vicap-get-dev-attr)
- [kd_mpi_vicap_set_chn_attr](https://www.kendryte.com/k230/dev/zh/01_software/board/mpp/K230_VICAP_API参考.html#kd-mpi-vicap-set-chn-attr)
- [kd_mpi_vicap_get_chn_attr](https://www.kendryte.com/k230/dev/zh/01_software/board/mpp/K230_VICAP_API参考.html#kd-mpi-vicap-get-chn-attr)
- [kd_mpi_vicap_init](https://www.kendryte.com/k230/dev/zh/01_software/board/mpp/K230_VICAP_API参考.html#kd-mpi-vicap-init)
- [kd_mpi_vicap_deinit](https://www.kendryte.com/k230/dev/zh/01_software/board/mpp/K230_VICAP_API参考.html#kd-mpi-vicap-deinit)
- [kd_mpi_vicap_start_stream](https://www.kendryte.com/k230/dev/zh/01_software/board/mpp/K230_VICAP_API参考.html#kd-mpi-vicap-start-stream)
- [kd_mpi_vicap_stop_stream](https://www.kendryte.com/k230/dev/zh/01_software/board/mpp/K230_VICAP_API参考.html#kd-mpi-vicap-stop-stream)
- [kd_mpi_vicap_dump_frame](https://www.kendryte.com/k230/dev/zh/01_software/board/mpp/K230_VICAP_API参考.html#kd-mpi-vicap-dump-frame)
- [kd_mpi_vicap_dump_release](https://www.kendryte.com/k230/dev/zh/01_software/board/mpp/K230_VICAP_API参考.html#kd-mpi-vicap-dump-release)
- [kd_mpi_vicap_set_vi_drop_frame](https://www.kendryte.com/k230/dev/zh/01_software/board/mpp/K230_VICAP_API参考.html#kd-mpi-vicap-set-vi-drop-frame)
- [kd_mpi_vicap_set_mclk](https://www.kendryte.com/k230/dev/zh/01_software/board/mpp/K230_VICAP_API参考.html#kd-mpi-vicap-set-mclk)
- [kd_mpi_vicap_set_dump_reserved](https://www.kendryte.com/k230/dev/zh/01_software/board/mpp/K230_VICAP_API参考.html#kd-mpi-vicap-set-dump-reserved)
- [kd_mpi_vicap_set_slave_enable](https://www.kendryte.com/k230/dev/zh/01_software/board/mpp/K230_VICAP_API参考.html#kd-mpi-vicap-set-slave-enable)
- [kd_mpi_vicap_set_slave_attr](https://www.kendryte.com/k230/dev/zh/01_software/board/mpp/K230_VICAP_API参考.html#kd-mpi-vicap-set-slave-attr)
- [kd_mpi_vicap_3d_mode_crtl](https://www.kendryte.com/k230/dev/zh/01_software/board/mpp/K230_VICAP_API参考.html#kd-mpi-vicap-3d-mode-crtl)

#### 2.1.1 kd_mpi_vicap_get_sensor_info

Description

Retrieve sensor configuration information based on specified sensor configuration type

Syntax

k_s32 kd_mpi_vicap_get_sensor_info(k_vicap_sensor_type sensor_type, k_vicap_sensor_info *sensor_info)

Parameters

| **Parameter name** | **Description**       | **Input/output** |
| ------------ | -------------- | ------------- |
| sensor_type  | Sensor Configuration Type | Input          |
| sensor_info  | Sensor Configuration Information | Output          |

Return value

| **Return value** | **Description**               |
| ---------- | ---------------------- |
| 0          | Success.                 |
| Nonzero        | Failure. See the error code definitions. |

Chip-specific differences

None.

Requirements

- Header files: mpi_vicap_api.h
- Library: libvicap.a

Notes

The application developer needs to first call the API to obtain sensor configuration information, depending on the sensor configuration type required, and initialize the other VICAP modules according to the configuration information called by the subsequent interface.

Example

None.

Related topics

#### 2.1.2 kd_mpi_vicap_set_dev_attr

Description

Set VICAP device properties

Syntax

k_s32 kd_mpi_vicap_set_dev_attr(k_vicap_dev dev_num, k_vicap_dev_attr dev_attr)

Parameters

| **Parameter name** | **Description**      | **Input/output** |
| ------------ | ------------- | ------------- |
| dev_num      | VICAP equipment number   | Input          |
| dev_attr     | VICAP device properties | Input          |

Return value

| **Return value** | **Description**               |
| ---------- | ---------------------- |
| 0          | Success.                 |
| Nonzero        | Failure. See the error code definitions. |

Chip-specific differences

None.

Requirements

- Header files: mpi_vicap_api.h
- Library: libvicap.a

Notes

None.

Example

None.

Related topics

#### 2.1.3 kd_mpi_vicap_get_dev_attr

Description

Get VICAP device properties

Syntax

k_s23 kd_mpi_vicap_set_chn_attr(k_vicap_dev dev, k_vicap_chn_attr chn_attr)

Parameters

| **Parameter name** | **Description**      | **Input/output** |
| ------------ | ------------- | ------------- |
| dev_num      | VICAP equipment number   | Input          |
| dev_attr     | VICAP device properties | Output          |

Return value

| **Return value** | **Description**               |
| ---------- | ---------------------- |
| 0          | Success.                 |
| Nonzero        | Failure. See the error code definitions. |

Chip-specific differences

None.

Requirements

- Header files: mpi_vicap_api.h
- Library: libvicap.a

Notes

None.

Example

None.

Related topics

#### 2.1.4 kd_mpi_vicap_set_chn_attr

Description

Set VICAP device properties

Syntax

k_s32 kd_mpi_vicap_set_chn_attr(k_vicap_dev dev_num, k_vicap_chn chn_num, k_vicap_chn_attr chn_attr)

Parameters

| **Parameter name** | **Description**          | **Input/output** |
| ------------ | ----------------- | ------------- |
| dev_num      | VICAP equipment number       | Input          |
| chn_num      | VICAP output channel number   | Input          |
| chn_attr     | VICAP output channel properties | Input          |

Return value

| **Return value** | **Description**               |
| ---------- | ---------------------- |
| 0          | Success.                 |
| Nonzero        | Failure. See the error code definitions. |

Chip-specific differences

None.

Requirements

- Header files: mpi_vicap_api.h
- Library: libvicap.a

Notes

None.

Example

None.

Related topics

#### 2.1.5 kd_mpi_vicap_get_chn_attr

Description

Get VICAP device properties

Syntax

k_s32 kd_mpi_vicap_get_chn_attr(k_vicap_dev dev_num, k_vicap_chn chn_num, k_vicap_chn_attr *chn_attr)

Parameters

| **Parameter name** | **Description**          | **Input/output** |
| ------------ | ----------------- | ------------- |
| dev_num      | VICAP equipment number       | Input          |
| chn_num      | VICAP output channel number   | Input          |
| chn_attr     | VICAP output channel properties | Output          |

Return value

| **Return value** | **Description**               |
| ---------- | ---------------------- |
| 0          | Success.                 |
| Nonzero        | Failure. See the error code definitions. |

Chip-specific differences

None.

Requirements

- Header files: mpi_vicap_api.h
- Library: libvicap.a

Notes

None.

Example

None.

Related topics

#### 2.1.6 kd_mpi_vicap_init

Description

VICAP device initialization

Syntax

k_s32 kd_mpi_vicap_init(k_vicap_dev dev_num)

Parameters

| **Parameter name** | **Description**    | **Input/output** |
| ------------ | ----------- | ------------- |
| dev_num      | VICAP equipment number | Input          |

Return value

| **Return value** | **Description**               |
| ---------- | ---------------------- |
| 0          | Success.                 |
| Nonzero        | Failure. See the error code definitions. |

Chip-specific differences

None.

Requirements

- Header files: mpi_vicap_api.h
- Library: libvicap.a

Notes

Before using this interface, you must first call kd_mpi_vicap_set_dev_attr to set the device property, and then kd_mpi_vicap_set_chn_attr to set the output channel property.

Example

No

Related topics

#### 2.1.7 kd_mpi_vicap_deinit

Description

VICAP device deinitialization

Syntax

k_s32 kd_mpi_vicap_deinit(k_vicap_dev dev_num)

Parameters

| **Parameter name** | **Description**    | **Input/output** |
| ------------ | ----------- | ------------- |
| dev_num      | VICAP equipment number | Input          |

Return value

| **Return value** | **Description**               |
| ---------- | ---------------------- |
| 0          | Success.                 |
| Nonzero        | Failure. See the error code definitions. |

Chip-specific differences

None.

Requirements

- Header files: mpi_vicap_api.h
- Library: libvicap.a

Notes

None.

Example

None.

Related topics

#### 2.1.8 kd_mpi_vicap_start_stream

Description

Start the VICAP device output data stream

Syntax

k_s32 kd_mpi_vicap_start_stream(k_vicap_dev dev_num)

Parameters

| **Parameter name** | **Description**    | **Input/output** |
| ------------ | ----------- | ------------- |
| dev_num      | VICAP equipment number | Input          |

Return value

| **Return value** | **Description**               |
| ---------- | ---------------------- |
| 0          | Success.                 |
| Nonzero        | Failure. See the error code definitions. |

Chip-specific differences

None.

Requirements

- Header files: mpi_vicap_api.h
- Library: libvicap.a

Notes

None.

Example

None.

Related topics

#### 2.1.9 kd_mpi_vicap_stop_stream

Description

Stop data stream output of VICAP device

Syntax

k_s32 kd_mpi_vicap_stop_stream(k_vicap_dev dev_num)

Parameters

| **Parameter name** | **Description**    | **Input/output** |
| ------------ | ----------- | ------------- |
| dev_num      | VICAP equipment number | Input          |

Return value

| **Return value** | **Description**               |
| ---------- | ---------------------- |
| 0          | Success.                 |
| Nonzero        | Failure. See the error code definitions. |

Chip-specific differences

None.

Requirements

- Header files: mpi_vicap_api.h
- Library: libvicap.a

Notes

No

Example

None.

Related topics

#### 2.1.10 kd_mpi_vicap_dump_frame

Description

Dump vicap data according to specified device and output channel

Syntax

k_s32 kd_mpi_vicap_dump_frame(k_vicap_dev dev_num, k_vicap_chn chn_num, k_vicap_dump_format foramt,

k_video_frame_info *vf_info, k_u32 milli_sec)

Parameters

| **Parameter name** | **Description**        | **Input/output** |
| ------------ | --------------- | ------------- |
| dev_num      | VICAP equipment number     | Input          |
| chn_num      | VICAP output channel number | Input          |
| foramt       | Dump data type    | Input          |
| vf_info      | Dump frame information      | Output          |
| milli_sec    | Timeout        | Input          |

Return value

| **Return value** | **Description**               |
| ---------- | ---------------------- |
| 0          | Success.                 |
| Nonzero        | Failure. See the error code definitions. |

Chip-specific differences

None.

Requirements

- Header files: mpi_vicap_api.h
- Library: libvicap.a

Notes

None.

Example

None.

Related topics

#### 2.1.11 kd_mpi_vicap_dump_release

Description

Release dump data frame

Syntax

k_s32 kd_mpi_vicap_dump_release(k_vicap_dev dev_num, k_vicap_chn chn_num, const k_video_frame_info *vf_info)

Parameters

| **Parameter name** | **Description**        | **Input/output** |
| ------------ | --------------- | ------------- |
| dev_num      | VICAP equipment number     | Input          |
| chn_num      | VICAP output channel number | Input          |
| vf_info      | Dump frame information      | Input          |

Return value

| **Return value** | **Description**               |
| ---------- | ---------------------- |
| 0          | Success.                 |
| Nonzero        | Failure. See the error code definitions. |

Chip-specific differences

None.

Requirements

- Header files: mpi_vicap_api.h
- Library: libvicap.a

Notes

None.

Example

None.

Related topics

#### 2.1.12 kd_mpi_vicap_set_vi_drop_frame

Description

Set hardware frame drop

Syntax

k_s32 kd_mpi_vicap_set_vi_drop_frame(k_vicap_csi_num csi, k_vicap_drop_frame *frame, k_bool enable)

Parameters

| **Parameter name** | **Description**         | **Input/output** |
| ------------ | ---------------- | ------------- |
| csi          | VICAP equipment number      | Input          |
| frame        | Structure, see below     |               |
| m            | Loss of n frames per m frames | Input          |
| n            | Loss of n frames per m frames | Input          |
| mode         | hdr mode         | Input          |
| enable       | Whether it is open         | Input          |

Return value

| **Return value** | **Description**               |
| ---------- | ---------------------- |
| 0          | Success.                 |
| Nonzero        | Failure. See the error code definitions. |

Chip-specific differences

None.

Requirements

- Header files: mpi_vicap_api.h
- Library: libvicap.a

#### 2.1.13 kd_mpi_vicap_set_mclk

Description

Setting MCLK Frequency

Syntax

k_s32 kd_mpi_vicap_set_mclk(k_vicap_mclk_id id, k_vicap_mclk_sel sel, k_u8 mclk_div, k_u8 mclk_en)

Parameters

| **Parameter name** | **Description** | **Input/output** |
| ------------ | -------- | ------------- |
| id           | MCLK ID  | Input          |
| sel          | Clock Source   | Input          |
| mclk_div     | Frequency division factor | Input          |
| mclk_en      | Whether it is open | Input          |

Return value

| **Return value** | **Description**               |
| ---------- | ---------------------- |
| 0          | Success.                 |
| Nonzero        | Failure. See the error code definitions. |

Chip-specific differences

None.

Requirements

- Header files: mpi_vicap_api.h
- Library: libvicap.a

#### 2.1.14 kd_mpi_vicap_set_dump_reserved

Description

Set whether to enable quick dump mode

Syntax

void kd_mpi_vicap_set_dump_reserved(k_vicap_dev dev_num, k_vicap_chn chn_num, k_bool reserved)

Parameters

| **Parameter name** | **Description**              | **Input/output** |
| ------------ | --------------------- | ------------- |
| dev_num      | VICAP equipment number           | Input          |
| chn_num      | VICAP output channel number       | Input          |
| reserved     | Whether to enable quick dump mode | Input          |

Return value

| **Return value** | **Description**               |
| ---------- | ---------------------- |
| 0          | Success.                 |
| Nonzero        | Failure. See the error code definitions. |

Chip-specific differences

None.

#### 2.1.15 kd_mpi_vicap_set_slave_enable

Description

Slave mode

Syntax

k_s32 kd_mpi_vicap_set_slave_enable(k_vicap_slave_id id, k_vicap_slave_enable *enable)

Parameters

| **Parameter name** | **Description**              | **Input/output** |
| ------------ | --------------------- | ------------- |
| id           | The id of the slave mode       | Input          |
| enable       | Whether to enable slave mode | Input          |

Return value

| **Return value** | **Description**               |
| ---------- | ---------------------- |
| 0          | Success.                 |
| Nonzero        | Failure. See the error code definitions. |

Chip-specific differences

None.

#### 2.1.16 kd_mpi_vicap_set_slave_attr

Description

Setting the slave mode parameters

Syntax

k_s32 kd_mpi_vicap_set_slave_attr(k_vicap_slave_id id, k_vicap_slave_info *info)

Parameters

| **Parameter name** | **Description**          | **Input/output** |
| ------------ | ----------------- | ------------- |
| id           | The id of the slave mode   | Input          |
| info         | Parameters of slave mode | Input          |

Return value

| **Return value** | **Description**               |
| ---------- | ---------------------- |
| 0          | Success.                 |
| Nonzero        | Failure. See the error code definitions. |

Chip-specific differences

None.

#### 2.1.17 kd_mpi_vicap_3d_mode_crtl

Description

Set 3d mode enable

Syntax

k_s32 kd_mpi_vicap_3d_mode_crtl(k_bool enable)

Parameters

| **Parameter name** | **Description**    | **Input/output** |
| ------------ | ----------- | ------------- |
| enable       | 3d mode enable | Input          |

Return value

| **Return value** | **Description**               |
| ---------- | ---------------------- |
| 0          | Success.                 |
| Nonzero        | Failure. See the error code definitions. |

Chip-specific differences

None.

Requirements

- Header files: mpi_vicap_api.h
- Library: libvicap.a

### 2.2 Sensor

The function module provides the following APIs:

- [kd_mpi_sensor_open](https://www.kendryte.com/k230/dev/zh/01_software/board/mpp/K230_VICAP_API参考.html#kd-mpi-sensor-open)
- [kd_mpi_sensor_close](https://www.kendryte.com/k230/dev/zh/01_software/board/mpp/K230_VICAP_API参考.html#kd-mpi-sensor-close)
- [kd_mpi_sensor_power_set](https://www.kendryte.com/k230/dev/zh/01_software/board/mpp/K230_VICAP_API参考.html#kd-mpi-sensor-power-set)
- [kd_mpi_sensor_id_get](https://www.kendryte.com/k230/dev/zh/01_software/board/mpp/K230_VICAP_API参考.html#kd-mpi-sensor-id-get)
- [kd_mpi_sensor_init](https://www.kendryte.com/k230/dev/zh/01_software/board/mpp/K230_VICAP_API参考.html#kd-mpi-sensor-init)
- [kd_mpi_sensor_reg_read](https://www.kendryte.com/k230/dev/zh/01_software/board/mpp/K230_VICAP_API参考.html#kd-mpi-sensor-reg-read)
- [kd_mpi_sensor_reg_write](https://www.kendryte.com/k230/dev/zh/01_software/board/mpp/K230_VICAP_API参考.html#kd-mpi-sensor-reg-write)
- [kd_mpi_sensor_mode_get](https://www.kendryte.com/k230/dev/zh/01_software/board/mpp/K230_VICAP_API参考.html#kd-mpi-sensor-mode-get)
- [kd_mpi_sensor_mode_set](https://www.kendryte.com/k230/dev/zh/01_software/board/mpp/K230_VICAP_API参考.html#kd-mpi-sensor-mode-set)
- [kd_mpi_sensor_stream_enable](https://www.kendryte.com/k230/dev/zh/01_software/board/mpp/K230_VICAP_API参考.html#kd-mpi-sensor-stream-enable)
- [kd_mpi_sensor_again_set](https://www.kendryte.com/k230/dev/zh/01_software/board/mpp/K230_VICAP_API参考.html#kd-mpi-sensor-again-set)
- [kd_mpi_sensor_again_get](https://www.kendryte.com/k230/dev/zh/01_software/board/mpp/K230_VICAP_API参考.html#kd-mpi-sensor-again-get)
- [kd_mpi_sensor_dgain_set](https://www.kendryte.com/k230/dev/zh/01_software/board/mpp/K230_VICAP_API参考.html#kd-mpi-sensor-dgain-set)
- [kd_mpi_sensor_dgain_get](https://www.kendryte.com/k230/dev/zh/01_software/board/mpp/K230_VICAP_API参考.html#kd-mpi-sensor-dgain-get)
- [kd_mpi_sensor_intg_time_set](https://www.kendryte.com/k230/dev/zh/01_software/board/mpp/K230_VICAP_API参考.html#kd-mpi-sensor-intg-time-set)
- [kd_mpi_sensor_intg_time_get](https://www.kendryte.com/k230/dev/zh/01_software/board/mpp/K230_VICAP_API参考.html#kd-mpi-sensor-intg-time-get)
- [kd_mpi_sensor_otpdata_get](https://www.kendryte.com/k230/dev/zh/01_software/board/mpp/K230_VICAP_API参考.html#kd-mpi-sensor-otpdata-get)
- [kd_mpi_sensor_otpdata_set](https://www.kendryte.com/k230/dev/zh/01_software/board/mpp/K230_VICAP_API参考.html#kd-mpi-sensor-otpdata-set)

#### 2.2.1 kd_mpi_sensor_open

Description

Open sensor devices based on sensor device name

Syntax

k_s32 kd_mpi_sensor_open(const char *sensor_name)

Parameters

| **Parameter name** | **Description**       | **Input/output** |
| ------------ | -------------- | ------------- |
| sensor_name  | Sensor device name | Input          |

Return value

| **Return value** | **Description**               |
| ---------- | ---------------------- |
| Positive value       | Success. Returns device descriptor   |
| Negative value       | Failure. See the error code definitions. |

Chip-specific differences

None.

Requirements

- Header files: mpi_sensor_api.h
- Library: libsensor.a

Notes

None.

Example

None.

Related topics

#### 2.2.2 kd_mpi_sensor_close

Description

Shut down sensor device

Syntax

k_s32 kd_mpi_sensor_close (k_s32 fd)

Parameters

| **Parameter name** | **Description**             | **Input/output** |
| ------------ | -------------------- | ------------- |
| fd           | Sensor device file descriptor | Input          |

Return value

| **Return value** | **Description**               |
| ---------- | ---------------------- |
| 0          | Success.                 |
| Nonzero        | Failure. See the error code definitions. |

Chip-specific differences

None.

Requirements

- Header files: mpi_sensor_api.h
- Library: libsensor.a

Notes

None.

Example

None.

Related topics

#### 2.2.3 kd_mpi_sensor_power_set

Description

Set sensor power status

Syntax

k_s32 kd_mpi_sensor_power_set(k_s32 fd, k_bool on)

Parameters

| **Parameter name** | **Description**                                      | **Input/output** |
| ------------ | --------------------------------------------- | ------------- |
| fd           | Sensor device file descriptor                          | Input          |
| on           | Sets the sensor power status, K_TRUE: power on, K_FALSE: power off | Input          |

Return value

| **Return value** | **Description**               |
| ---------- | ---------------------- |
| 0          | Success.                 |
| Nonzero        | Failure. See the error code definitions. |

Chip-specific differences

None.

Requirements

- Header files: mpi_sensor_api.h
- Library: libsensor.a

Notes

None.

Example

None.

Related topics

#### 2.2.4 kd_mpi_sensor_id_get

Description

Get sensor id

Syntax

k_s32 kd_mpi_sensor_id_get(k_s32 fd, k_u32 *sensor_id)

Parameters

| **Parameter name** | **Description**             | **Input/output** |
| ------------ | -------------------- | ------------- |
| fd           | Sensor device file descriptor | Input          |
| sensor_id    | Sensor ID      | Output          |

Return value

| **Return value** | **Description**               |
| ---------- | ---------------------- |
| 0          | Success.                 |
| Nonzero        | Failure. See the error code definitions. |

Chip-specific differences

None.

Requirements

- Header files: mpi_sensor_api.h
- Library: libsensor.a

Notes

None.

Example

None.

Related topics

#### 2.2.5 kd_mpi_sensor_init

Description

Sensor initialization

Syntax

k_s32 kd_mpi_sensor_init(k_s32 fd, k_sensor_mode mode)

Parameters

| **Parameter name** | **Description**                                    | **Input/output** |
| ------------ | ------------------------------------------- | ------------- |
| fd           | Sensor device file descriptor                        | Input          |
| mode         | Initialize sensor configuration registers according to specified sensor mode | Input          |

Return value

| **Return value** | **Description**               |
| ---------- | ---------------------- |
| 0          | Success.                 |
| Nonzero        | Failure. See the error code definitions. |

Chip-specific differences

None.

Requirements

- Header files: mpi_sensor_api.h
- Library: libsensor.a

Notes

None.

Example

None.

Related topics

#### 2.2.6 kd_mpi_sensor_reg_read

Description

Read the sensor register content

Syntax

k_s32 kd_mpi_sensor_reg_read(k_s32 fd, k_u32 reg_addr, k_u32 *reg_val)

Parameters

| **Parameter name** | **Description**             | **Input/output** |
| ------------ | -------------------- | ------------- |
| fd           | Sensor device file descriptor | Input          |
| reg_addr     | Sensor register address     | Input          |
| reg_val      | Read the content of the register       | Output          |

Return value

| **Return value** | **Description**               |
| ---------- | ---------------------- |
| 0          | Success.                 |
| Nonzero        | Failure. See the error code definitions. |

Chip-specific differences

None.

Requirements

- Header files: mpi_sensor_api.h
- Library: libsensor.a

Notes

None.

Example

None.

Related topics

#### 2.2.7 kd_mpi_sensor_reg_write

Description

Write sensor register content

Syntax

k_s32 kd_mpi_sensor_reg_write(k_s32 fd, k_u32 reg_addr, k_u32 reg_val)

Parameters

| **Parameter name** | **Description**             | **Input/output** |
| ------------ | -------------------- | ------------- |
| fd           | Sensor device file descriptor | Input          |
| reg_addr     | Sensor register address     | Input          |
| reg_val      | Writes the sensor register content | Input          |

Return value

| **Return value** | **Description**               |
| ---------- | ---------------------- |
| 0          | Success.                 |
| Nonzero        | Failure. See the error code definitions. |

Chip-specific differences

None.

Requirements

- Header files: mpi_sensor_api.h
- Library: libsensor.a

Notes

None.

Example

None.

Related topics

#### 2.2.8 kd_mpi_sensor_mode_get

Description

Get sensor mode configuration

Syntax

k_s32 kd_mpi_sensor_mode_get(k_s32 fd, k_sensor_mode *mode)

Parameters

| **Parameter name** | **Description**                      | **Input/output** |
| ------------ | ----------------------------- | ------------- |
| fd           | Sensor device file descriptor          | Input          |
| mode         | Returns the sensor mode configuration parameters obtained | Output          |

Return value

| **Return value** | **Description**               |
| ---------- | ---------------------- |
| 0          | Success.                 |
| Nonzero        | Failure. See the error code definitions. |

Chip-specific differences

None.

Requirements

- Header files: mpi_sensor_api.h
- Library: libsensor.a

Notes

None.

Example

None.

Related topics

#### 2.2.9 kd_mpi_sensor_mode_set

Description

Set sensor mode configuration

Syntax

k_s32 kd_mpi_sensor_mode_get(k_s32 fd, k_sensor_mode mode)

Parameters

| **Parameter name** | **Description**                | **Input/output** |
| ------------ | ----------------------- | ------------- |
| fd           | Sensor device file descriptor    | Input          |
| mode         | Set sensor mode configuration parameters | Input          |

Return value

| **Return value** | **Description**               |
| ---------- | ---------------------- |
| 0          | Success.                 |
| Nonzero        | Failure. See the error code definitions. |

Chip-specific differences

None.

Requirements

- Header files: mpi_sensor_api.h
- Library: libsensor.a

Notes

None.

Example

None.

Related topics

#### 2.2.10 kd_mpi_sensor_stream_enable

Description

Set sensor mode configuration

Syntax

k_s32 kd_mpi_sensor_stream_enable(k_s32 fd, k_s32 enable)

Parameters

| **Parameter name** | **Description**                                         | **Input/output** |
| ------------ | ------------------------------------------------ | ------------- |
| fd           | Sensor device file descriptor                             | Input          |
| enable       | Set sensor flow output status, 0: disable output, non-0: enable output | Input          |

Return value

| **Return value** | **Description**               |
| ---------- | ---------------------- |
| 0          | Success.                 |
| Nonzero        | Failure. See the error code definitions. |

Chip-specific differences

None.

Requirements

- Header files: mpi_sensor_api.h
- Library: libsensor.a

Notes

None.

Example

None.

Related topics

#### 2.2.11 kd_mpi_sensor_again_set

Description

Set sensor analog gain

Syntax

k_s32 kd_mpi_sensor_again_set(k_s32 fd, k_sensor_gain gain)

Parameters

| **Parameter name** | **Description**             | **Input/output** |
| ------------ | -------------------- | ------------- |
| fd           | Sensor device file descriptor | Input          |
| gain         | gain configuration parameters         | Input          |

Return value

| **Return value** | **Description**               |
| ---------- | ---------------------- |
| 0          | Success.                 |
| Nonzero        | Failure. See the error code definitions. |

Chip-specific differences

None.

Requirements

- Header files: mpi_sensor_api.h
- Library: libsensor.a

Notes

None.

Example

None.

Related topics

#### 2.2.12 kd_mpi_sensor_again_get

Description

Get sensor analog gain

Syntax

k_s32 kd_mpi_sensor_again_set(k_s32 fd, k_sensor_gain *gain)

Parameters

| **Parameter name** | **Description**             | **Input/output** |
| ------------ | -------------------- | ------------- |
| fd           | Sensor device file descriptor | Input          |
| gain         | gain configuration parameters         | Output          |

Return value

| **Return value** | **Description**               |
| ---------- | ---------------------- |
| 0          | Success.                 |
| Nonzero        | Failure. See the error code definitions. |

Chip-specific differences

None.

Requirements

- Header files: mpi_sensor_api.h
- Library: libsensor.a

Notes

None.

Example

None.

Related topics

#### 2.2.13 kd_mpi_sensor_dgain_set

Description

Set sensor digital gain

Syntax

k_s32 kd_mpi_sensor_dgain_set(k_s32 fd, k_sensor_gain gain)

Parameters

| **Parameter name** | **Description**             | **Input/output** |
| ------------ | -------------------- | ------------- |
| fd           | Sensor device file descriptor | Input          |
| gain         | gain configuration parameters         | Input          |

Return value

| **Return value** | **Description**               |
| ---------- | ---------------------- |
| 0          | Success.                 |
| Nonzero        | Failure. See the error code definitions. |

Chip-specific differences

None.

Requirements

- Header files: mpi_sensor_api.h
- Library: libsensor.a

Notes

None.

Example

None.

Related topics

#### 2.2.14 kd_mpi_sensor_dgain_get

Description

Get sensor digital gain

Syntax

k_s32 kd_mpi_sensor_dgain_get(k_s32 fd, k_sensor_gain *gain)

Parameters

| **Parameter name** | **Description**             | **Input/output** |
| ------------ | -------------------- | ------------- |
| fd           | Sensor device file descriptor | Input          |
| gain         | gain configuration parameters         | Output          |

Return value

| **Return value** | **Description**               |
| ---------- | ---------------------- |
| 0          | Success.                 |
| Nonzero        | Failure. See the error code definitions. |

Chip-specific differences

None.

Requirements

- Header files: mpi_sensor_api.h
- Library: libsensor.a

Notes

None.

Example

None.

Related topics

#### 2.2.15 kd_mpi_sensor_intg_time_set

Description

Set sensor integral time

Syntax

k_s32 kd_mpi_sensor_intg_time_set(k_s32 fd, k_sensor_intg_time time)

Parameters

| **Parameter name** | **Description**             | **Input/output** |
| ------------ | -------------------- | ------------- |
| fd           | Sensor device file descriptor | Input          |
| time         | Integral time configuration parameters     | Input          |

Return value

| **Return value** | **Description**               |
| ---------- | ---------------------- |
| 0          | Success.                 |
| Nonzero        | Failure. See the error code definitions. |

Chip-specific differences

None.

Requirements

- Header files: mpi_sensor_api.h
- Library: libsensor.a

Notes

None.

Example

None.

Related topics

#### 2.2.16 kd_mpi_sensor_intg_time_get

Description

Get sensor credit time

Syntax

k_s32 kd_mpi_sensor_intg_time_get(k_s32 fd, k_sensor_intg_time *time)

Parameters

| **Parameter name** | **Description**             | **Input/output** |
| ------------ | -------------------- | ------------- |
| fd           | Sensor device file descriptor | Input          |
| time         | Integral time configuration parameters     | Output          |

Return value

| **Return value** | **Description**               |
| ---------- | ---------------------- |
| 0          | Success.                 |
| Nonzero        | Failure. See the error code definitions. |

Chip-specific differences

None.

Requirements

- Header files: mpi_sensor_api.h
- Library: libsensor.a

Notes

None.

Example

None.

Related topics

#### 2.2.17 kd_mpi_sensor_otpdata_get

Description

Retrieve sensor otp data

Syntax

k_s32 kd_mpi_sensor_otpdata_get(k_s32 fd, void *ota_data)

Parameters

| **Parameter name** | **Description**             | **Input/output** |
| ------------ | -------------------- | ------------- |
| fd           | Sensor device file descriptor | Input          |
| ota_data     | OTP data             | Input          |

Return value

| **Return value** | **Description**               |
| ---------- | ---------------------- |
| 0          | Success.                 |
| Nonzero        | Failure. See the error code definitions. |

Chip-specific differences

None.

Requirements

- Header files: mpi_sensor_api.h
- Library: libsensor.a

Notes

None.

Example

None.

Related topics

#### 2.2.18 kd_mpi_sensor_otpdata_set

Description

Set sensor otp data

Syntax

k_s32 kd_mpi_sensor_otpdata_set(k_s32 fd, void *ota_data)

Parameters

| **Parameter name** | **Description**             | **Input/output** |
| ------------ | -------------------- | ------------- |
| fd           | Sensor device file descriptor | Input          |
| ota_data     | OTP data             | Input          |

Return value

| **Return value** | **Description**               |
| ---------- | ---------------------- |
| 0          | Success.                 |
| Nonzero        | Failure. See the error code definitions. |

Chip-specific differences

None.

Requirements

- Header files: mpi_sensor_api.h
- Library: libsensor.a

Notes

None.

Example

None.

Related topics

## 3. Data types {#3-数据类型}

### 3.1 VICAP

The data types for this functional module are defined as follows:

- [k_vicap_sensor_type](https://www.kendryte.com/k230/dev/zh/01_software/board/mpp/K230_VICAP_API参考.html#k-vicap-sensor-type)
- [k_vicap_dev](https://www.kendryte.com/k230/dev/zh/01_software/board/mpp/K230_VICAP_API参考.html#k-vicap-dev)
- [k_vicap_chn](https://www.kendryte.com/k230/dev/zh/01_software/board/mpp/K230_VICAP_API参考.html#k-vicap-chn)
- [k_vicap_csi_num](https://www.kendryte.com/k230/dev/zh/01_software/board/mpp/K230_VICAP_API参考.html#k-vicap-csi-num)
- [k_vicap_mipi_lanes](https://www.kendryte.com/k230/dev/zh/01_software/board/mpp/K230_VICAP_API参考.html#k-vicap-mipi-lanes)
- [k_vicap_csi_data_type](https://www.kendryte.com/k230/dev/zh/01_software/board/mpp/K230_VICAP_API参考.html#k-vicap-csi-data-type)
- [k_vicap_data_source](https://www.kendryte.com/k230/dev/zh/01_software/board/mpp/K230_VICAP_API参考.html#k-vicap-data-source)
- [k_vicap_vi_dvp_port](https://www.kendryte.com/k230/dev/zh/01_software/board/mpp/K230_VICAP_API参考.html#k-vicap-vi-dvp-port)
- [k_vicap_vi_flash_mode](https://www.kendryte.com/k230/dev/zh/01_software/board/mpp/K230_VICAP_API参考.html#k-vicap-vi-flash-mode)
- [k_vicap_img_window](https://www.kendryte.com/k230/dev/zh/01_software/board/mpp/K230_VICAP_API参考.html#k-vicap-img-window)
- [k_vicap_work_mode](https://www.kendryte.com/k230/dev/zh/01_software/board/mpp/K230_VICAP_API参考.html#k-vicap-work-mode)
- [k_vicap_sensor_info](https://www.kendryte.com/k230/dev/zh/01_software/board/mpp/K230_VICAP_API参考.html#k-vicap-sensor-info)
- [k_vicap_dump_format](https://www.kendryte.com/k230/dev/zh/01_software/board/mpp/K230_VICAP_API参考.html#k-vicap-dump-format)
- [k_vicap_dev_attr](https://www.kendryte.com/k230/dev/zh/01_software/board/mpp/K230_VICAP_API参考.html#k-vicap-dev-attr)
- [k_vicap_chn_attr](https://www.kendryte.com/k230/dev/zh/01_software/board/mpp/K230_VICAP_API参考.html#k-vicap-chn-attr)

#### 3.1.1 k_vicap_sensor_type

The sensor type is the sensor type of the current system.

Definition

```
typedef enum {
OV_OV9732_MIPI_1280X720_30FPS_10BIT_LINEAR = 0,
OV_OV9286_MIPI_1280X720_30FPS_10BIT_LINEAR_IR = 1,
OV_OV9286_MIPI_1280X720_30FPS_10BIT_LINEAR_SPECKLE = 2,
OV_OV9286_MIPI_1280X720_60FPS_10BIT_LINEAR_IR = 3,
OV_OV9286_MIPI_1280X720_60FPS_10BIT_LINEAR_SPECKLE = 4,
OV_OV9286_MIPI_1280X720_30FPS_10BIT_LINEAR_IR_SPECKLE = 5,
OV_OV9286_MIPI_1280X720_60FPS_10BIT_LINEAR_IR_SPECKLE  = 6,
IMX335_MIPI_2LANE_RAW12_1920X1080_30FPS_LINEAR = 7,
IMX335_MIPI_2LANE_RAW12_2592X1944_30FPS_LINEAR = 8,
IMX335_MIPI_4LANE_RAW12_2592X1944_30FPS_LINEAR = 9,
IMX335_MIPI_2LANE_RAW12_1920X1080_30FPS_MCLK_7425_LINEAR = 10,
IMX335_MIPI_2LANE_RAW12_2592X1944_30FPS_MCLK_7425_LINEAR = 11,
IMX335_MIPI_4LANE_RAW12_2592X1944_30FPS_MCLK_7425_LINEAR = 12,
IMX335_MIPI_4LANE_RAW10_2XDOL = 13,
IMX335_MIPI_4LANE_RAW10_3XDOL = 14,
SC_SC035HGS_MIPI_1LANE_RAW10_640X480_120FPS_LINEAR = 15,
SC_SC035HGS_MIPI_1LANE_RAW10_640X480_60FPS_LINEAR = 16,
SC_SC035HGS_MIPI_1LANE_RAW10_640X480_30FPS_LINEAR = 17,
OV_OV9286_MIPI_1280X720_30FPS_10BIT_MCLK_25M_LINEAR_SPECKLE = 18,
OV_OV9286_MIPI_1280X720_30FPS_10BIT_MCLK_25M_LINEAR_IR = 19,
OV_OV9732_MIPI_1280X720_30FPS_10BIT_MCLK_16M_LINEAR = 20,
OV_OV5647_MIPI_1920X1080_30FPS_10BIT_LINEAR = 21,
OV_OV5647_MIPI_2592x1944_10FPS_10BIT_LINEAR = 22,
OV_OV5647_MIPI_640x480_60FPS_10BIT_LINEAR = 23,
OV_OV5647_MIPI_CSI0_1920X1080_30FPS_10BIT_LINEAR = 24,
SC_SC201CS_MIPI_1LANE_RAW10_1600X1200_30FPS_LINEAR = 25,
SC_SC201CS_SLAVE_MODE_MIPI_1LANE_RAW10_1600X1200_30FPS_LINEAR = 26,
OV_OV5647_MIPI_CSI1_1920X1080_30FPS_10BIT_LINEAR = 27,
OV_OV5647_MIPI_CSI2_1920X1080_30FPS_10BIT_LINEAR = 28,
XS9922B_MIPI_CSI0_1280X720_30FPS_YUV422_DOL3 = 29,
XS9950_MIPI_CSI0_1280X720_30FPS_YUV422 = 30,
XS9950_MIPI_CSI1_1280X720_30FPS_YUV422 = 31,
XS9950_MIPI_CSI2_1280X720_30FPS_YUV422 = 32,
XS9950_MIPI_CSI0_1920X1080_30FPS_YUV422 = 33,
OV_OV9286_MIPI_1280X720_30FPS_10BIT_MCLK_25M_LINEAR_SPECKLE_V2 = 34,
OV_OV9286_MIPI_1280X720_30FPS_10BIT_MCLK_25M_LINEAR_IR_V2 = 35,
OV_OV9732_MIPI_1280X720_30FPS_10BIT_MCLK_16M_LINEAR_V2 = 36,
OV_OV5647_MIPI_CSI0_1920X1080_30FPS_10BIT_LINEAR_V2 = 37,
OV_OV5647_MIPI_CSI1_1920X1080_30FPS_10BIT_LINEAR_V2 = 38,
OV_OV5647_MIPI_CSI2_1920X1080_30FPS_10BIT_LINEAR_V2 = 39,
GC2053_MIPI_CSI0_1920X1080_30FPS_10BIT_LINEAR = 40,
SENSOR_TYPE_MAX,
} k_vicap_sensor_type;
```



Members

| **Member name**                                                 | **Description**                                                     |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| OV_OV9732_MIPI_1280X720_30FPS_10BIT_LINEAR                   | OV9732 1LAN 10bit 720P30frame linear output configuration external transistor 16M contact csi0    |
| OV_OV9286_MIPI_1280X720_30FPS_10BIT_LINEAR_IR                | OV9286 2LAN 10bit 720P30frame linear output configuration IR image external transistor 25M contact csi1 |
| OV_OV9286_MIPI_1280X720_30FPS_10BIT_LINEAR_SPECKLE           | OV9286 2lan 10bit 720P30frame linear output configuration speckle image external transistor 25M contact csi1 |
| OV_OV9286_MIPI_1280X720_60FPS_10BIT_LINEAR_IR                | OV9286 2LAN 10bit 720P60frame linear output configuration IR image external transistor 25M contact csi1 |
| OV_OV9286_MIPI_1280X720_60FPS_10BIT_LINEAR_SPECKLE           | OV9286 2lan 10bit 720P60frame linear output configuration speckle image external transistor 25M contact csi1 |
| IMX335_MIPI_2LANE_RAW12_1920X1080_30FPS_LINEAR               | Imx335 12bit 2lan 1080P30 linear output external crystal-firing 24M to csi0       |
| IMX335_MIPI_2LANE_RAW12_2592X1944_30FPS_LINEAR               | imx335 12bit 2lan full size 30frame linear output external transistor 24M contact csi0      |
| IMX335_MIPI_4LANE_RAW12_2592X1944_30FPS_LINEAR               | imx335 12bit 4lan full size 30 frame linear output external transistor 24M contact csi0      |
| IMX335_MIPI_2LANE_RAW12_1920X1080_30FPS_MCLK_7425_LINEAR     | imx335 12bit 2lan 1080P30frame linear output chip output 74.25M clock receiver csi0 |
| IMX335_MIPI_2LANE_RAW12_2592X1944_30FPS_MCLK_7425_LINEAR     | imx335 12bit 2lan full size 30 frame linear output chip output 74.25M clock csi0 |
| IMX335_MIPI_4LANE_RAW12_2592X1944_30FPS_MCLK_7425_LINEAR     | imx335 12bit 4lan full size 30 frame linear output chip output 74.25M clock csi0 |
| IMX335_MIPI_4LANE_RAW10_2XDOL                                | imx335 10bit 4lan full size 15 frame 2dol output external transistor 24M contact csi0      |
| IMX335_MIPI_4LANE_RAW10_3XDOL                                | imx335 10bit 4lan full size 15 frame 3dol output external transistor 24M contact csi0      |
| SC_SC035HGS_MIPI_1LANE_RAW10_640X480_120FPS_LINEAR           | sc035 10bit 1lan 640x480 120frame linear output external transistor 24M contact csi2    |
| SC_SC035HGS_MIPI_1LANE_RAW10_640X480_60FPS_LINEAR            | sc035 10bit 1lan 640x480 60frame linear output external transistor 24M contact csi2     |
| SC_SC035HGS_MIPI_1LANE_RAW10_640X480_30FPS_LINEAR            | sc035 10bit 1lan 640x480 30frame linear output external transistor 24M contact csi2     |
| OV_OV9286_MIPI_1280X720_30FPS_10BIT_MCLK_25M_LINEAR_SPECKLE  | OV9286 2LAN 10bit 720P30frame linear output configuration speckle image chip output 25M clock receiver csi1 |
| OV_OV9286_MIPI_1280X720_30FPS_10BIT_MCLK_25M_LINEAR_IR       | OV9286 2LAN 10bit 720P30frame linear output configuration IR image chip output 25M clock csi1 |
| OV_OV9732_MIPI_1280X720_30FPS_10BIT_MCLK_16M_LINEAR          | OV9732 1LAN 10bit 720P30frame linear output configuration chip output 16M clock csi0 |
| OV_OV5647_MIPI_1920X1080_30FPS_10BIT_LINEAR                  | OV5647 2lan 10bit 1080P30frame linear output configuration external transistor 25M csi2   |
| OV_OV5647_MIPI_2592x1944_10FPS_10BIT_LINEAR                  | OV5647 2lan 10bit Full Size 10 Frame Linear Output Configuration External Connection Transistor 25M Connection Csi2 |
| OV_OV5647_MIPI_640x480_60FPS_10BIT_LINEAR                    | OV5647 2LAN 10bit 640x480 60frame linear output configuration external transistor 25M csi2 |
| OV_OV5647_MIPI_CSI0_1920X1080_30FPS_10BIT_LINEAR             | OV5647 2LAN 10bit 1080P30frame linear output configuration chip output 25M clock csi0 |
| SC_SC201CS_MIPI_1LANE_RAW10_1600X1200_30FPS_LINEAR           | sc201 1lan 10bit 1600x1200 30frame linear output transistor 27M contact csi1       |
| SC_SC201CS_SLAVE_MODE_MIPI_1LANE_RAW10_1600X1200_30FPS_LINEAR | sc201 1lan 10bit slave mode 1600x1200 30frame linear output transistor 27M contact csi1 |
| OV_OV5647_MIPI_CSI1_1920X1080_30FPS_10BIT_LINEAR             | OV5647 2lan 10bit 1080P30frame linear output configuration external transistor 25M external connector csi1 |
| OV_OV5647_MIPI_CSI2_1920X1080_30FPS_10BIT_LINEAR             | OV5647 2lan 10bit 1080P30frame linear output configuration external transistor 25M external csi2 |
| XS9950_MIPI_CSI0_1280X720_30FPS_YUV422                       | XS9950 2lan yuv422 720P25 linear output Simulation camera csi0        |
| XS9950_MIPI_CSI1_1280X720_30FPS_YUV422                       | XS9950 2LAN yuv422 720P25 frame linear output analog camera connector csi1        |
| OV_OV9286_MIPI_1280X720_30FPS_10BIT_MCLK_25M_LINEAR_SPECKLE_V2 | OV9286 2LAN 10bit 720P30frame linear output configuration speckle image chip output 25M clock receiver csi1 |
| OV_OV9286_MIPI_1280X720_30FPS_10BIT_MCLK_25M_LINEAR_IR_V2    | OV9286 2LAN 10bit 720P30frame linear output configuration IR image chip output 25M clock csi1 |
| OV_OV9732_MIPI_1280X720_30FPS_10BIT_MCLK_16M_LINEAR_V2       | OV9732 1LAN 10bit 720P30frame linear output configuration chip output 16M clock csi2 |
| OV_OV5647_MIPI_CSI0_1920X1080_30FPS_10BIT_LINEAR_V2          | OV5647 2lan 10bit 1080P30frame linear output configuration external transistor 25M external csi0 |
| OV_OV5647_MIPI_CSI1_1920X1080_30FPS_10BIT_LINEAR_V2          | OV5647 2lan 10bit 1080P30frame linear output configuration external transistor 25M external connector csi1 |
| OV_OV5647_MIPI_CSI2_1920X1080_30FPS_10BIT_LINEAR_V2          | OV5647 2lan 10bit 1080P30frame linear output configuration chip output 25M clock csi2 |
| GC2053_MIPI_CSI0_1920X1080_30FPS_10BIT_LINEAR                | GC2053 2lan 10bit 1080P30frame linear output configuration chip output 16M clock csi0 |

Notes

1. This list requires maintenance by sensor driver developers, who open the specified sensor device type through the sensor type defined here.

#### 3.1.2 k_vicap_dev

&#91;Note&#93; vicap device definition

Definition

```
typedef enum {
VICAP_DEV_ID_0 = 0,
VICAP_DEV_ID_1 = 1,
VICAP_DEV_ID_2 = 2,
VICAP_DEV_ID_MAX,
} k_vicap_dev;
```



Members

| **Member name**   | **Description**   |
| -------------- | ---------- |
| VICAP_DEV_ID_0 | VICAP equipment 0 |
| VICAP_DEV_ID_1 | VICAP equipment1 |
| VICAP_DEV_ID_2 | VICAP equipment 2 |

#### 3.1.3 k_vicap_chn

&#91;Note&#93; vicap output channel definition

Definition

```
typedef enum {
VICAP_CHN_ID_0 = 0,
VICAP_CHN_ID_1 = 1,
VICAP_CHN_ID_2 = 2,
VICAP_CHN_ID_MAX,
} k_vicap_chn;
```



Members

| **Member name**   | **Description**       |
| -------------- | -------------- |
| VICAP_CHN_ID_0 | VICAP output channel 0 |
| VICAP_CHN_ID_1 | VICAP output channel 1 |
| VICAP_CHN_ID_2 | VICAP output channel 2 |

#### 3.1.4 k_vicap_csi_num

&#91;Note&#93; vicap csi label definition

Definition

```
typedef enum {
VICAP_CSI0 = 1,
VICAP_CSI1 = 2,
VICAP_CSI2 = 3,
} k_vicap_csi_num;
```



Members

| **Member name** | **Description** |
| ------------ | -------- |
| VICAP_CSI0   | CSI0     |
| VICAP_CSI1   | CSI1     |
| VICAP_CSI2   | CSI2     |

Notes

The CSI number of the sensor connection is determined by the hardware physical connection.

#### 3.1.5 k_vicap_mipi_lanes

&#91;Note&#93; vicap mipi channel definition

Definition

```
typedef enum {
VICAP_MIPI_1LANE = 0,
VICAP_MIPI_2LANE = 1,
VICAP_MIPI_4LANE = 3,
} k_vicap_mipi_lanes;
```



Members

| **Member name**     | **Description** |
| ---------------- | -------- |
| VICAP_MIPI_1LANE | 1 lane   |
| VICAP_MIPI_2LANE | 2 lane   |
| VICAP_MIPI_4LANE | 4 lane   |

Notes

The number of mipi channels used for sensor connections is determined by the hardware physical connection, and when using 4lane, only two sensors can be connected.

#### 3.1.6 k_vicap_csi_data_type

&#91;Note&#93; vicap mipi channel definition

Definition

```
typedef enum {
VICAP_CSI_DATA_TYPE_RAW8 = 0x2A,
VICAP_CSI_DATA_TYPE_RAW10 = 0x2B,
VICAP_CSI_DATA_TYPE_RAW12 = 0x2C,
VICAP_CSI_DATA_TYPE_RAW14 = 0x2D,
} k_vicap_csi_data_type;
```



Members

| **Member name**              | **Description** |
| ------------------------- | -------- |
| VICAP_CSI_DATA_TYPE_RAW8  | RAW8     |
| VICAP_CSI_DATA_TYPE_RAW10 | RAW10    |
| VICAP_CSI_DATA_TYPE_RAW12 | RAW12    |
| VICAP_CSI_DATA_TYPE_RAW14 | RAW14    |

Notes

No

#### 3.1.7 k_vicap_data_source

&#91;Note&#93; vicap data source

Definition

```
typedef enum {
VICAP_SOURCE_CSI0 = 0, /**< vicap acquire data from the csi0*/
VICAP_SOURCE_CSI1 = 1, /**< vicap acquire data from the csi0*/
VICAP_SOURCE_CSI1_FS_TR0 = 2, /**<vicap acquire data from the csi1 for flash trigger 0*/
VICAP_SOURCE_CSI1_FS_TR1 = 3, /**<vicap acquire data from the csi0 for flash trigger 1*/
VICAP_SOURCE_CSI2 = 4, /**< vicap acquire data from the csi2*/
} k_vicap_data_source;
```



Members

| **Member name**             | **Description**                            |
| ------------------------ | ----------------------------------- |
| VICAP_SOURCE_CSI0        | VICAP data source is CSI0                 |
| VICAP_SOURCE_CSI1        | VICAP data source is CSI1                 |
| VICAP_SOURCE_CSI1_FS_TR0 | VICAP data source is CSI1 Flash trigger 0 |
| VICAP_SOURCE_CSI1_FS_TR1 | VICAP data source is CSI1 Flash trigger 1 |
| VICAP_SOURCE_CSI2        | VICAP data source is CSI2                 |

Notes

#### 3.1.8 k_vicap_vi_dvp_port

&#91;Note&#93; vicap vi dvp port number

Definition

```
typedef enum {
VICAP_VI_DVP_PORT0 = 0,
VICAP_VI_DVP_PORT1 = 1,
VICAP_VI_DVP_PORT2 = 2,
VICAP_VI_DVP_PORT_MAX,
} k_vicap_vi_dvp_port;
```



Members

| **Member name**       | **Description**  |
| ------------------ | --------- |
| VICAP_VI_DVP_PORT0 | DVP Port 0 |
| VICAP_VI_DVP_PORT1 | DVP port 1  |
| VICAP_VI_DVP_PORT2 | DVP port 2  |

Notes

1. Default port 0 corresponds to CSI0, port 1 corresponds to CSI1, and port 2 corresponds to CSI2
2. Only port 0 supports HDR sensors, and when the user needs to use HDR mode, it must be bound to DVP port 0.
3. Binding operations are required when users need to change port mapping relationships

#### 3.1.9 k_vicap_vi_flash_mode

&#91;Note&#93; vicap flash source control mode

Definition

```
typedef enum {
VICAP_FLASH_FOLLOW_STROBE = 0,
VICAP_FLASH_FOLLOW_STROBE_BASE_PWM = 1,
VICAP_FLASH_NORMAL_PWM = 2,
VICAP_FLASH_DISABLE = 3, /**< disable flash light*/
} k_vicap_vi_flash_mode;
```



Members

| **Member name**                       | **Description**                    |
| ---------------------------------- | --------------------------- |
| VICAP_FLASH_FOLLOW_STROBE          | Controlled by strobe signal            |
| VICAP_FLASH_FOLLOW_STROBE_BASE_PWM | PWM mode based on strobe signal control |
| VICAP_FLASH_NORMAL_PWM             | Controlled by PWM signal               |
| VICAP_FLASH_DISABLE                | Disabled                        |

Notes

#### 3.1.10 k_vicap_img_window

Description: VICAP image window definition

Definition

```
typedef struct {
k_u16 h_start;
k_u16 v_start;
k_u16 width;
k_u16 height;
} k_vicap_img_window;
```



Members

| **Member name** | **Description**     |
| ------------ | ------------ |
| h_start      | Horizontal starting position |
| v_start      | Vertical starting position |
| width        | Image width     |
| height       | Image height     |

#### 3.1.11 k_vicap_work_mode

Description: The work mode of the vicap

Definition

```
typedef enum {
VICAP_WORK_ONLINE_MODE,
VICAP_WORK_OFFLINE_MODE,
VICAP_WORK_ONLY_MCM_MODE,
} k_vicap_work_mode;
```



Members

| **Member name**             | **Description**        |
| ------------------------ | --------------- |
| VICAP_WORK_ONLINE_MODE   | Online mode        |
| VICAP_WORK_OFFLINE_MODE  | Offline mode        |
| VICAP_WORK_ONLY_MCM_MODE | Only works in mcm mode |

Note: When supporting multiple camera inputs, the mode must be specified as offline. Configure VICAP_WORK_ONLY_MCM_MODE, and dump images can only be in yuv444 format.

#### 3.1.12 k_vicap_sensor_info

VICAP sensor configuration information

Definition

```
typedef struct {
const char *sensor_name;
k_vicap_csi_num csi_num; /**< CSI NUM that the sensor connects to*/
k_vicap_mipi_lanes mipi_lanes; /**< MIPI lanes that the sensor connects to*/
k_vicap_data_source source_id; /**<source id that the sensor used to*/
k_bool is_3d_sensor;
k_vicap_mipi_phy_freq phy_freq;
k_vicap_csi_data_type data_type;
k_vicap_hdr_mode hdr_mode;
k_vicap_vi_flash_mode flash_mode;
k_vicap_sensor_type sensor_type;
} k_vicap_sensor_info;
```



Members

| **Member name** | **Description**                              |
| ------------ | ------------------------------------- |
| sensor_name  | Sensor Name                            |
| csi_num      | CSI number of the current sensor hardware connection             |
| mipi_lanes   | Number of MIPI channels used by the current sensor hardware connection |
| source_id    | VICAP data source notation used by the current sensor       |
| is_3d_sensor | Whether for 3Dsensor                        |
| phy_freq     | PHY frequency                               |
| data_type    | MIPI CSI data type                      |
| hdr_mode     | HDR mode                               |
| flash_mode   | Flash Configuration Mode                        |
| sensor_type  | Sensor Configuration Type                        |

#### 3.1.13 k_vicap_dump_format

VICAPdumo Data Frame Format

Definition

```
typedef enum {
VICAP_DUMP_YUV = 0,
VICAP_DUMP_RGB = 1,
VICAP_DUMP_RAW = 2,
VICAP_DUMP_YUV444 = 3,
} k_vicap_dump_format;
```



Members

| **Member name**      | **Description**        |
| ----------------- | --------------- |
| VICAP_DUMP_YUV    | Dump YUV data    |
| VICAP_DUMP_RGB    | Dump RGB data    |
| VICAP_DUMP_RAW    | Dump RAW data    |
| VICAP_DUMP_YUV444 | Dump YUV444 data |

#### 3.1.14 k_vicap_dev_attr

Description: VICAP device properties

Definition

```
typedef struct {
    k_vicap_window acq_win;
    k_vicap_work_mode mode;
    k_vicap_isp_pipe_ctrl pipe_ctrl;
    k_u32 cpature_frame;
    k_vicap_sensor_info sensor_info;
    k_bool dw_enable;
    k_u32 buffer_num;
    k_u32 buffer_size;
    k_vicap_mirror mirror;
} k_vicap_dev_attr;
```



Members

| **Member name**  | **Description**                                                     |
| ------------- | ------------------------------------------------------------ |
| acq_win       | Image Capture Window                                                 |
| mode          | Vicap working mode. When supporting multiple camera inputs, it must be specified as offline mode.  |
| pipe_ctrl     | ISP pipeline control switch.                                      |
| cpature_frame | Specify the number of frames to acquire data, input range &#91;0,1023&#93;, 0: continuous acquisition            |
| sensor_info   | Sensor Configuration Information                                               |
| dw_enable     | Dewarp capacitance (for details see [K230_SDK_Dewarp User Guide.md](https://www.kendryte.com/k230/dev/zh/01_software/pc/dewarp/K230_SDK_Dewarp使用指南.html)） |
| buffer_num    | In offline mode, configure the number of buffers for sensor receiving data                   |
| buffer_size   | In offline mode, configure the size of the buffer area for sensor receiving data                   |
| mirror        | Mirror function of sensor                                         |

Note: For low memory application scenarios, it is recommended to disable the 3DNR module to reduce memory usage. When disable the device property for the application, set pipe_ctrl.bits.dnr3_enable to 0

#### 3.1.15 k_vicap_chn_attr

Description: VICAP device properties

Definition

```
typedef struct {
    k_vicap_window out_win;
    k_vicap_window crop_win;
    k_vicap_window scale_win;
    k_bool crop_enable;
    k_bool scale_enable;
    k_bool chn_enable;
    k_pixel_format pix_format;
    k_u32 buffer_num;
    k_u32 buffer_size;
    k_u8 alignment;
} k_vicap_chn_attr;
```



Members

| **Member name** | **Description**                 |
| ------------ | ------------------------ |
| out_win      | Output window size             |
| crop_win     | Trim window size             |
| scale_win    | Scale the window size             |
| crop_enable  | Trimming                 |
| scale_enable | Scaling Enablement                 |
| chn_enable   | Channel enabling                 |
| pix_format   | Output pixel format             |
| buffer_num   | Number of buffers used by the current channel |
| buffer_size  | Buffer size               |
| alignment    | Buffer alignment           |

#### 3.1.16 k_vicap_mirror

The Vicap Sensor Mirror

Definition

```
typedef enum {
VICAP_MIRROR_NONE = 0,
VICAP_MIRROR_HOR = 1,
VICAP_MIRROR_VER = 2,
VICAP_MIRROR_BOTH = 3,
} k_vicap_mirror;
```



Members

| **Member name**      | **Description**                |
| ----------------- | ----------------------- |
| VICAP_MIRROR_NONE | Sensor does not need mirror      |
| VICAP_MIRROR_HOR  | sensor horizontal mirror       |
| VICAP_MIRROR_VER  | sensor vertical mirror       |
| VICAP_MIRROR_BOTH | sensor Horizontal and Vertical Mirror |

Notes

### 3.2 Sensor

The data types for this functional module are defined as follows:

- [k_sensor_bayer_pattern](https://www.kendryte.com/k230/dev/zh/01_software/board/mpp/K230_VICAP_API参考.html#k-sensor-bayer-pattern)
- [k_sensor_exp_frame_type](https://www.kendryte.com/k230/dev/zh/01_software/board/mpp/K230_VICAP_API参考.html#k-sensor-exp-frame-type)
- [k_sensor_exposure_param](https://www.kendryte.com/k230/dev/zh/01_software/board/mpp/K230_VICAP_API参考.html#k-sensor-exposure-param)
- [k_sensor_intg_time](https://www.kendryte.com/k230/dev/zh/01_software/board/mpp/K230_VICAP_API参考.html#k-sensor-intg-time)
- [k_sensor_gain](https://www.kendryte.com/k230/dev/zh/01_software/board/mpp/K230_VICAP_API参考.html#k-sensor-gain)
- [k_sensor_size](https://www.kendryte.com/k230/dev/zh/01_software/board/mpp/K230_VICAP_API参考.html#k-sensor-size)
- [k_sensor_ae_info](https://www.kendryte.com/k230/dev/zh/01_software/board/mpp/K230_VICAP_API参考.html#k-sensor-ae-info)
- [k_sensor_mode](https://www.kendryte.com/k230/dev/zh/01_software/board/mpp/K230_VICAP_API参考.html#k-sensor-mode)
- [k_sensor_otp_date](https://www.kendryte.com/k230/dev/zh/01_software/board/mpp/K230_VICAP_API参考.html#k-sensor-otp-date)

#### 3.2.1 k_sensor_bayer_pattern

The sensor output is a Bayer mode.

```
typedef enum {
BAYER_RGGB = 0,
BAYER_GRBG = 1,
BAYER_GBRG = 2,
BAYER_BGGR = 3,
BAYER_BUTT } k_sensor_bayer_pattern;
```



Members

| **Member name** | **Description** |
| ------------ | -------- |
| BAYER_RGGB   | RGGB mode |
| BAYER_GRBG   | GRBG model |
| BAYER_GBRG   | GBRG model |
| BAYER_BGGR   | BGGR model |

#### 3.2.2 k_sensor_exp_frame_type

Description

Definition

```
typedef enum {
SENSOR_EXPO_FRAME_TYPE_1FRAME = 0,
SENSOR_EXPO_FRAME_TYPE_2FRAMES = 1,
SENSOR_EXPO_FRAME_TYPE_3FRAMES = 2,
SENSOR_EXPO_FRAME_TYPE_4FRAMES = 3,
SENSOR_EXPO_FRAME_TYPE_MAX } k_sensor_exp_frame_type;
```



Members

| **Member name**                   | **Description**           |
| ------------------------------ | ------------------ |
| SENSOR_EXPO_FRAME_TYPE_1FRAME  | Linear mode, single frame exposure |
| SENSOR_EXPO_FRAME_TYPE_2FRAMES | 2-frame HDR exposure mode     |
| SENSOR_EXPO_FRAME_TYPE_3FRAMES | 2-frame HDR exposure mode     |
| SENSOR_EXPO_FRAME_TYPE_4FRAMES | 4-frame HDR exposure mode     |

#### 3.2.3 k_sensor_exposure_param

&#91;Note&#93; Sensor Exposure Parameter Definition

Definition

```
typedef struct {
k_u8 exp_frame_type;
float gain[SENSOR_EXPO_FRAME_TYPE_MAX];
float exp_time[SENSOR_EXPO_FRAME_TYPE_MAX];
} k_sensor_exposure_param;
```



Members

| **Member name**   | **Description** |
| -------------- | -------- |
| exp_frame_type | Type of exposure |
| gain           | Exposure gain |
| exp_time       | Exposure time |

#### 3.2.4 k_sensor_intg_time

Sensor exposure time definition

Definition

```
typedef struct {
k_u8 exp_frame_type;
float intg_time[SENSOR_EXPO_FRAME_TYPE_MAX];
} k_sensor_intg_time;
```



Members

| **Member name**   | **Description** |
| -------------- | -------- |
| exp_frame_type | Type of exposure |
| intg_time      | Integral time |

#### 3.2.5 k_sensor_gain

Exposure gain definition

Definition

```
typedef struct {
k_u8 exp_frame_type;
float gain[SENSOR_EXPO_FRAME_TYPE_MAX];
} k_sensor_gain;
```



Members

| **Member name**   | **Description** |
| -------------- | -------- |
| exp_frame_type | Type of exposure |
| gain           | Exposure gain |

#### 3.2.6 k_sensor_size

The image size definition supported by the sensor

Definition

```
typedef struct {
k_u32 bounds_width;
k_u32 bounds_height;
k_u32 top;
k_u32 left;
k_u32 width;
k_u32 height;
} k_sensor_size;
```



Members

| **Member name**  | **Description** |
| ------------- | -------- |
| bounds_width  | Width boundary |
| bounds_height | Altitude boundary |
| top           | Top boundary |
| left          | Left border   |
| width         | Width     |
| height        | Altitude     |

#### 3.2.7 k_sensor_ae_info

Description: ae parameter configuration

Definition

```
typedef struct {
k_u16 frame_length;
k_u16 cur_frame_length;
float one_line_exp_time;
k_u32 gain_accuracy;
float min_gain;
float max_gain;
float integration_time_increment;
float gain_increment;
k_u16 max_long_integraion_line;
k_u16 min_long_integraion_line;
k_u16 max_integraion_line;
k_u16 min_integraion_line;
k_u16 max_vs_integraion_line;
k_u16 min_vs_integraion_line;
float max_long_integraion_time;
float min_long_integraion_time;
float max_integraion_time;
float min_integraion_time;
float max_vs_integraion_time;
float min_vs_integraion_time;
float cur_long_integration_time;
float cur_integration_time;
float cur_vs_integration_time;
float cur_long_gain;
float cur_long_again;
float cur_long_dgain;
float cur_gain;
float cur_again;
float cur_dgain;
float cur_vs_gain;
float cur_vs_again;
float cur_vs_dgain;
k_sensor_gain_info long_gain;
k_sensor_gain_info gain;
k_sensor_gain_info vs_gain;
k_sensor_gain_info a_long_gain;
k_sensor_gain_info a_gain;
k_sensor_gain_info a_vs_gain;
k_sensor_gain_info d_long_gain;
k_sensor_gain_info d_gain;
k_sensor_gain_info d_vs_gain;
k_u32 max_fps;
k_u32 min_fps;
k_u32 cur_fps;
k_sensor_auto_fps afps_info;
k_u32 hdr_ratio;
} k_sensor_ae_info;
```



Members

| **Member name**               | **Description**              |
| -------------------------- | --------------------- |
| frame_length               | Frame length                |
| cur_frame_length           | Current frame length            |
| one_line_exp_time          | Line exposure time (s) |
| gain_accuracy              | Gain accuracy              |
| min_gain                   | Minimum gain              |
| max_gain                   | Maximum gain              |
| integration_time_increment | Incremental of integral time        |
| gain_increment             | Increment of gain            |
| max_long_integraion_line   | Maximum long frame integral line        |
| min_long_integraion_line   | Minimum long frame integral line        |
| max_integraion_line        | Maximum frame integral row        |
| min_integraion_line        | Minimum frame integral row        |
| max_vs_integraion_line     | Maximum short frame integral line        |
| min_vs_integraion_line     | Minimum Short Frame Integral Line        |
| max_long_integraion_time   | Maximum long frame product time        |
| min_long_integraion_time   | Minimum long frame product time        |
| max_integraion_time        | Maximum frame product time        |
| min_integraion_time        | Minimum frame product time        |
| max_vs_integraion_time     | Maximum short frame accumulation time        |
| min_vs_integraion_time     | Minimum short frame accumulation time        |
| cur_long_integration_time  | Current Long Frame Integral Time      |
| cur_integration_time       | Current frame integration time        |
| cur_vs_integration_time    | Current short frame integral time      |
| cur_long_gain              | Current Long Frame Gain          |
| cur_long_again             | Current Long Frame Analog Gain      |
| cur_long_dgain             | Current Long Frame Digital Gain      |
| cur_gain                   | Current frame gain            |
| cur_again                  | Current frame analog gain        |
| cur_dgain                  | Current frame digital gain        |
| cur_vs_gain                | Current Short Frame Gain          |
| cur_vs_again               | Current Short Frame Analog Gain      |
| cur_vs_dgain               | Current Short Frame Digital Gain      |
| long_gain                  | Long frame gain              |
| gain                       | Gains in                |
| vs_gain                    | Short frame gain              |
| a_long_gain                | Long frame analog gain          |
| a_gain                     | In-frame analog gain          |
| a_vs_gain                  | Short frame analog gain          |
| d_long_gain                | Long frame digital gain          |
| d_gain                     | Midframe digital gain          |
| d_vs_gain                  | Short frame digital gain          |
| max_fps                    | Maximum frame rate              |
| min_fps                    | Minimum frame rate              |
| cur_fps                    | Current frame rate              |
| hdr_ratio                  | HDR ratio              |

#### 3.2.8 k_sensor_mode

Sensor mode parameters

Definition

```
typedef struct {
k_u32 index;
k_vicap_sensor_type sensor_type;
k_sensor_size size;
k_u32 fps;
k_u32 hdr_mode;
k_u32 stitching_mode;
k_u32 bit_width;
k_u32 bayer_pattern;
k_sensor_mipi_info mipi_info;
k_sensor_ae_info ae_info;
k_sensor_reg_list *reg_list;
} k_sensor_mode;
```



Members

| **Member name**   | **Description**                      |
| -------------- | ----------------------------- |
| index          | Current Model Index                  |
| sensor_type    | Sensor Configuration Type                |
| size           | Current mode sensor size            |
| fps            | Frame rate                          |
| hdr_mode       | HDR mode                       |
| stitching_mode | HDR stitching mode              |
| bit_width      | Output data width                  |
| bayer_pattern  | Bayer model                      |
| mipi_info      | MIPI parameter information                  |
| ae_info        | AE parameter information                    |
| reg_list       | Register configuration list for current mode      |
| otp_type       | otp type: sensor custom and user |
| otp_date       | OTP data                       |

#### 3.2.9 k_sensor_otp_date

Sensor otp parameters

Definition

```
typedef struct {
k_u8 otp_type;
k_u8 otp_date[20];
} k_sensor_otp_date;
```



Members

| **Member name** | **Description**                      |
| ------------ | ----------------------------- |
| otp_type     | otp type: sensor custom and user |
| otp_date     | OTP data                       |

## 4. MAPI

The function module provides the following APIs:

- [kd_mapi_vicap_get_sensor_fd]
- [kd_mapi_vicap_get_sensor_info]
- [kd_mapi_vicap_set_dev_attr]
- [kd_mapi_vicap_set_chn_attr]
- [kd_mapi_vicap_start]
- [kd_mapi_vicap_stop]
- [kd_mapi_vicap_dump_frame]
- [kd_mapi_vicap_release_frame]
- [kd_mapi_vicap_set_vi_drop_frame]
- [kd_mapi_vicap_set_mclk]
- [kd_mapi_vicap_tuning]
- [kd_mapi_isp_ae_get_roi]
- [kd_mapi_isp_ae_set_roi]
- [kd_mapi_sensor_otpdata_get]

### 4.1 API

#### 4.1.1 kd_mapi_vicap_get_sensor_fd

Description

Get file descriptors based on specified sensor

Syntax

k_s32 kd_mapi_vicap_get_sensor_fd(k_vicap_sensor_attr *sensor_attr)

Parameters

| **Parameter name** | **Description**   | **Input/output** |
| ------------ | ---------- | ------------- |
| sensor_attr  | Sensor property | Input & Output   |

Return value

| **Return value** | **Description**               |
| ---------- | ---------------------- |
| 0          | Success.                 |
| Nonzero        | Failure. See the error code definitions. |

Chip-specific differences

None.

Requirements

- Header files: mapi_vicap_api.h
- Library: libmapi.a

#### 4.1.2 kd_mapi_vicap_get_sensor_info

Description

To get sensor configuration information based on the specified sensor configuration type, see [kd_mpi_vicap_get_sensor_info](https://www.kendryte.com/k230/dev/zh/01_software/board/mpp/K230_VICAP_API参考.html#kd-mpi-vicap-get-sensor-info)- I'm gonna be there. `sensor_type` Put in. `sensor_info.sensor_type` - I'm not sure.

Syntax

k_s32 kd_mapi_vicap_get_sensor_info(k_vicap_sensor_info *sensor_info)

Return value

| **Return value** | **Description**               |
| ---------- | ---------------------- |
| 0          | Success.                 |
| Nonzero        | Failure. See the error code definitions. |

Chip-specific differences

None.

Requirements

- Header files: mapi_vicap_api.h
- Library: libmapi.a

#### 4.1.3 kd_mapi_vicap_set_dev_attr

Description

To set the VICAP device properties, see [kd_mpi_vicap_set_dev_attr](https://www.kendryte.com/k230/dev/zh/01_software/board/mpp/K230_VICAP_API参考.html#kd-mpi-vicap-set-dev-attr)- I'm gonna be there. `dev_num` Put in. `dev_info.vicap_dev`- I'm not sure.

Syntax

k_s32 kd_mapi_vicap_set_dev_attr(k_vicap_dev_set_info dev_info)

Return value

| **Return value** | **Description**               |
| ---------- | ---------------------- |
| 0          | Success.                 |
| Nonzero        | Failure. See the error code definitions. |

Chip-specific differences

None.

Requirements

- Header files: mapi_vicap_api.h
- Library: libmapi.a

#### 4.1.4 kd_mapi_vicap_set_chn_attr

Description

To set the VICAP channel properties, see [kd_mpi_vicap_set_chn_attr](https://www.kendryte.com/k230/dev/zh/01_software/board/mpp/K230_VICAP_API参考.html#kd-mpi-vicap-set-chn-attr)- I'm gonna be there. `dev_num` Put in. `chn_info.vicap_dev`- I'm gonna be there. `chn_num` Put in. `chn_info.vicap_chn`- I'm not sure.

Syntax

k_s32 kd_mapi_vicap_set_chn_attr(k_vicap_chn_set_info chn_info)

Return value

| **Return value** | **Description**               |
| ---------- | ---------------------- |
| 0          | Success.                 |
| Nonzero        | Failure. See the error code definitions. |

Chip-specific differences

None.

Requirements

- Header files: mapi_vicap_api.h
- Library: libmapi.a

#### 4.1.5 kd_mapi_vicap_start

Description

[kd_mpi_vicap_init](https://www.kendryte.com/k230/dev/zh/01_software/board/mpp/K230_VICAP_API参考.html#kd-mpi-vicap-init) + [kd_mpi_vicap_start_stream](https://www.kendryte.com/k230/dev/zh/01_software/board/mpp/K230_VICAP_API参考.html#kd-mpi-vicap-start-stream)

Syntax

k_s32 kd_mapi_vicap_start(k_vicap_dev vicap_dev)

Return value

| **Return value** | **Description**               |
| ---------- | ---------------------- |
| 0          | Success.                 |
| Nonzero        | Failure. See the error code definitions. |

Chip-specific differences

None.

Requirements

- Header files: mapi_vicap_api.h
- Library: libmapi.a

#### 4.1.6 kd_mapi_vicap_stop

Description

[kd_mpi_vicap_stop_stream](https://www.kendryte.com/k230/dev/zh/01_software/board/mpp/K230_VICAP_API参考.html#kd-mpi-vicap-stop-stream) + [kd_mpi_vicap_deinit](https://www.kendryte.com/k230/dev/zh/01_software/board/mpp/K230_VICAP_API参考.html#kd-mpi-vicap-deinit)

Syntax

k_s32 kd_mapi_vicap_stop(k_vicap_dev vicap_dev)

Return value

| **Return value** | **Description**               |
| ---------- | ---------------------- |
| 0          | Success.                 |
| Nonzero        | Failure. See the error code definitions. |

Chip-specific differences

None.

Requirements

- Header files: mapi_vicap_api.h
- Library: libmapi.a

#### 4.1.7 kd_mapi_vicap_dump_frame

Description

Dump vicap data based on specified device and output channel, see [kd_mpi_vicap_dump_frame](https://www.kendryte.com/k230/dev/zh/01_software/board/mpp/K230_VICAP_API参考.html#kd-mpi-vicap-dump-frame)

Syntax

k_s32 kd_mapi_vicap_dump_frame(k_vicap_dev dev_num, k_vicap_chn chn_num, k_vicap_dump_format foramt, k_video_frame_info *vf_info, k_u32 milli_sec)

Parameters

| **Parameter name** | **Description**        | **Input/output** |
| ------------ | --------------- | ------------- |
| dev_num      | VICAP equipment number     | Input          |
| chn_num      | VICAP output channel number | Input          |
| foramt       | Dump data type    | Input          |
| vf_info      | Dump frame information      | Output          |
| milli_sec    | Timeout        | Input          |

Return value

| **Return value** | **Description**               |
| ---------- | ---------------------- |
| 0          | Success.                 |
| Nonzero        | Failure. See the error code definitions. |

Chip-specific differences

None.

Requirements

- Header files: mapi_vicap_api.h
- Library: libmapi.a

#### 4.1.8 kd_mapi_vicap_release_frame

Description

Release dump data frame, see [kd_mpi_vicap_dump_release](https://www.kendryte.com/k230/dev/zh/01_software/board/mpp/K230_VICAP_API参考.html#kd-mpi-vicap-dump-release)

Syntax

k_s32 kd_mapi_vicap_release_frame(k_vicap_dev dev_num, k_vicap_chn chn_num, const k_video_frame_info *vf_info)

Parameters

| **Parameter name** | **Description**        | **Input/output** |
| ------------ | --------------- | ------------- |
| dev_num      | VICAP equipment number     | Input          |
| chn_num      | VICAP output channel number | Input          |
| vf_info      | Dump frame information      | Input          |

Return value

| **Return value** | **Description**               |
| ---------- | ---------------------- |
| 0          | Success.                 |
| Nonzero        | Failure. See the error code definitions. |

Chip-specific differences

None.

Requirements

- Header files: mapi_vicap_api.h
- Library: libmapi.a

#### 4.1.9 kd_mapi_vicap_set_vi_drop_frame

Description

To set hardware frame drop, see [kd_mpi_vicap_set_vi_drop_frame](https://www.kendryte.com/k230/dev/zh/01_software/board/mpp/K230_VICAP_API参考.html#kd-mapi-vicap-set-vi-drop-frame)

Syntax

k_s32 kd_mapi_vicap_set_vi_drop_frame(k_vicap_csi_num csi, k_vicap_drop_frame *frame, k_bool enable)

Parameters

| **Parameter name** | **Description**         | **Input/output** |
| ------------ | ---------------- | ------------- |
| csi          | VICAP equipment number      | Input          |
| frame        | Structure, see below     |               |
| m            | Loss of n frames per m frames | Input          |
| n            | Loss of n frames per m frames | Input          |
| mode         | hdr mode         | Input          |
| enable       | Whether it is open         | Input          |

Return value

| **Return value** | **Description**               |
| ---------- | ---------------------- |
| 0          | Success.                 |
| Nonzero        | Failure. See the error code definitions. |

Chip-specific differences

None.

Requirements

- Header files: mapi_vicap_api.h
- Library: libmapi.a

#### 4.1.10 kd_mapi_vicap_set_mclk

Description

To set the MCLK frequency, see [kd_mpi_vicap_set_mclk](https://www.kendryte.com/k230/dev/zh/01_software/board/mpp/K230_VICAP_API参考.html#kd-mpi-vicap-set-mclk)

Syntax

k_s32 kd_mapi_vicap_set_mclk(k_vicap_mclk_id id, k_vicap_mclk_sel sel, k_u8 mclk_div, k_u8 mclk_en)

Parameters

| **Parameter name** | **Description** | **Input/output** |
| ------------ | -------- | ------------- |
| id           | MCLK ID  | Input          |
| sel          | Clock Source   | Input          |
| mclk_div     | Frequency division factor | Input          |
| mclk_en      | Whether it is open | Input          |

Return value

| **Return value** | **Description**               |
| ---------- | ---------------------- |
| 0          | Success.                 |
| Nonzero        | Failure. See the error code definitions. |

Chip-specific differences

None.

Requirements

- Header files: mapi_vicap_api.h
- Library: libmapi.a

#### 4.1.11 kd_mapi_vicap_tuning

Description

Commands to handle tuning client messages

Syntax

k_s32 kd_mapi_vicap_tuning(char* string, k_u32 size, char** response, k_u32* response_len)

Return value

| **Return value** | **Description**               |
| ---------- | ---------------------- |
| 0          | Success.                 |
| Nonzero        | Failure. See the error code definitions. |

Chip-specific differences

None.

Requirements

- Header files: mapi_vicap_api.h
- Library: libmapi.a

#### 4.1.12 kd_mapi_isp_ae_get_roi

Description

Get AE ROI Configuration

Syntax

k_s32 kd_mapi_isp_ae_get_roi(k_vicap_dev dev_num, k_isp_ae_roi *ae_roi)

Return value

| **Return value** | **Description**               |
| ---------- | ---------------------- |
| 0          | Success.                 |
| Nonzero        | Failure. See the error code definitions. |

Chip-specific differences

None.

Requirements

- Header files: mapi_isp_api.h
- Library: libmapi.a

#### 4.1.13 kd_mapi_isp_ae_set_roi

Description

Set AE ROI

Syntax

k_s32 kd_mapi_isp_ae_set_roi(k_vicap_dev dev_num, k_isp_ae_roi ae_roi)

Return value

| **Return value** | **Description**               |
| ---------- | ---------------------- |
| 0          | Success.                 |
| Nonzero        | Failure. See the error code definitions. |

Chip-specific differences

None.

Requirements

- Header files: mapi_isp_api.h
- Library: libmapi.a

#### 4.1.14 kd_mapi_sensor_otpdata_get

Description

Retrieve sensor otp data

Syntax

k_s32 kd_mapi_sensor_otpdata_get(k_s32 sensor_type, k_sensor_otp_date *otp_data)

Return value

| **Return value** | **Description**               |
| ---------- | ---------------------- |
| 0          | Success.                 |
| Nonzero        | Failure. See the error code definitions. |

Chip-specific differences

None.

Requirements

- Header files: mapi_isp_api.h
- Library: libmapi.a

## 5. Error code {#5-错误码}

Table 41: VICAP API error codes

| Error code   | Macro definition                    | Description                                         |
| ---------- | ------------------------- | -------------------------------------------- |
| 0xA0158001 | K_ERR_VICAP_INVALID_DEVID | Device ID beyond the legal range                         |
| 0xA0158002 | K_ERR_VICAP_INVALID_CHNID | Channel ID beyond the legal range                         |
| 0xA0158003 | K_ERR_VICAP_ILLEGAL_PARAM | Parameters beyond the legal range                             |
| 0xA0158004 | K_ERR_VICAP_EXIST         | Attempts to apply or create an existing device, channel, or resource |
| 0xA0158005 | K_ERR_VICAP_UNEXIST       | Attempt to use or destroy non-existent equipment, channels or resources   |
| 0xA0158006 | K_ERR_VICAP_NULL_PTR      | A function argument is a null pointer.                           |
| 0xA0158007 | K_ERR_VICAP_NOT_CONFIG    | Not configured before use                                 |
| 0xA0158008 | K_ERR_VICAP_NOT_SUPPORT   | Unsupported parameters or features                         |
| 0xA0158009 | K_ERR_VICAP_NOT_PERM      | This operation is not allowed, as it attempts to modify static configuration parameters         |
| 0xA015800C | K_ERR_VICAP_NOMEM         | Memory allocation failure, such as system memory shortage                 |
| 0xA015800D | K_ERR_VICAP_NOBUF         | Cache allocation fails if requested data buffer is too large         |
| 0xA015800E | K_ERR_VICAP_BUF_EMPTY     | No data in buffer                               |
| 0xA015800F | K_ERR_VICAP_BUF_FULL      | Data in the buffer is full                               |
| 0xA0158010 | K_ERR_VICAP_NOTREADY      | System not initialized or corresponding module not loaded             |
| 0xA0158011 | K_ERR_VICAP_BADADDR       | Address beyond the legal range                             |
| 0xA0158012 | K_ERR_VICAP_BUSY          | VICAP system busy                                  |

## 6. Debugging information {#6-调试信息}

For VICAP memory management and system binding debugging information, see the K230 System Control API Reference.
