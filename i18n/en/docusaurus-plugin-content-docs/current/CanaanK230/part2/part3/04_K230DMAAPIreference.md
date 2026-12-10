---
sidebar_position: 4
---

# K230 DMA API

## 1. Overview {#1-概述}

### 1.1. Overview {#11-概述}

GSDMA: DMA, which stands for Direct Memory Access, copies data from one address space to another address space and provides high-speed data transfer between memory and memory. GDMA (Graphics Direct Memory Access) is a method of copying images from memory to another memory, and also performs functions such as rotating and mirroring images. SDMA (System Direct Memory Access) is a method of copying data from memory to another memory block, which is called DMA in the traditional sense.

The software code provides the functions of GSDMA hardware as APIs for users to use, helping users to quickly realize image transfer, rotation, mirroring, 2D function and data transfer function. At the same time, module state information statistics and other functions are realized.

### 1.2 Functional description {#12-功能描述}

The dma drive call flow is shown in the following diagram:

![The description has been automatically generated](../../../../../../../docs/CanaanK230/part2/part3/images/5eb26853f9444bbda3a54cdb33688a12.png)

Abstract the dma hardware as a device, eight channels, of which channels 0&#92;~3 are gdma channels, and channels 4&#92;~7 are sdma channels.

#### 1.2.1 gdma

The user can image the image by using gdma, which is called as follows:

1. Configuration of dma device properties;
1. Starts the dma device. After calling this function, the driver automatically applies the VB space as the data buffer for the destination address;
1. Configuration of gdma channel properties;
1. Initiating the gdma channel;
1. The user requests the VB space as a data buffer for the source data in the user state, and calls kd_mpi_dma_send_frame to send the source address of the data to gdma;
1. The drive transfers data from the source address to the destination address data buffer requested in step two;
1. The user calls kd_mpi_dma_get_frame to get the data address in the destination address.

#### 1.2.2 sdma

The user performs data migration through sdma, with the main call flow as follows:

1. Configuration of dma device properties;
1. Starts the dma device. After calling this function, the driver automatically applies the VB space as the data buffer for the destination address;
1. Configuration of sdma channel attributes;
1. Initiation of sdma channel;
1. The user requests the VB space as a data buffer for the source data in the user state, and calls kd_mpi_dma_send_frame to send the source address of the data to sdma;
1. The drive transfers data from the source address to the destination address data buffer requested in step two;
1. The user calls kd_mpi_dma_get_frame to get the data address in the destination address.

## 2. API references {#2-api-参考}

### 2.1 Using DMA {#21-dma-使用}

The function module provides the following APIs:

- [kd_mpi_dma_set_dev_attr](#211-kd_mpi_dma_set_dev_attr)
- [kd_mpi_dma_get_dev_attr](#212-kd_mpi_dma_get_dev_attr)
- [kd_mpi_dma_start_dev](#213-kd_mpi_dma_start_dev)
- [kd_mpi_dma_stop_dev](#214-kd_mpi_dma_stop_dev)
- [kd_mpi_dma_set_chn_attr](#215-kd_mpi_dma_set_chn_attr)
- [kd_mpi_dma_get_chn_attr](#216-kd_mpi_dma_get_chn_attr)
- [kd_mpi_dma_start_chn](#217-kd_mpi_dma_start_chn)
- [kd_mpi_dma_stop_chn](#218-kd_mpi_dma_stop_chn)
- [kd_mpi_dma_send_frame](#219-kd_mpi_dma_send_frame)
- [kd_mpi_dma_get_frame](#2110-kd_mpi_dma_get_frame)
- [kd_mpi_dma_release_frame](#2111-kd_mpi_dma_release_frame)

#### 2.1.1 kd_mpi_dma_set_dev_attr

Description

Configure dma device properties

Syntax

k_s32 kd_mpi_dma_set_dev_attr(k_dma_dev_attr_t \*attr);

Parameters

| Parameter name | Description                      | Input/output |
|----------|---------------------------|-----------|
| attr     | dma Device property structure pointer.  | Input      |

Return value

| Return value | Description                 |
|--------|----------------------|
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

Chip-specific differences

None.

Requirements

- Header files: mpi_dma_api.h
- Library: libdma.a

Notes

No

Example

No

Related topics

[k_dma_dev_attr_t](#314-k_dma_dev_attr_t)

#### 2.1.2 kd_mpi_dma_get_dev_attr

Description

Gets the properties of a dma device that has been configured.

Syntax

k_s32 kd_mpi_dma_get_dev_attr(k_dma_dev_attr_t \*attr);

Parameters

| Parameter name | Description                   | Input/output |
|----------|------------------------|-----------|
| attr     | dma Device Property Structure Pointer | Input      |

Return value

| Return value | Description                 |
|--------|----------------------|
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

Chip-specific differences

No

Requirements

- Header files: mpi_dma_api.h
- Library: libdma.a

Notes

You need to configure the dma device properties before you can get the dma device properties.

Example

No

Related topics

[k_dma_dev_attr_t](#314-k_dma_dev_attr_t)

#### 2.1.3 kd_mpi_dma_start_dev

Description

Start the dma device.

Syntax

k_s32 kd_mpi_dma_start_dev();

Parameters

| Parameter name | Description | Input/output |
|----------|------|-----------|
| No       | No   | No        |

Return value

| Return value | Description                 |
|--------|----------------------|
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

Chip-specific differences

No

Requirements

- Header files: mpi_dma_api.h
- Library: libdma.a

Notes

- You need to configure the dma device property before you can call this function to start dma

Example

No

Related topics

No

#### 2.1.4 kd_mpi_dma_stop_dev

Description

Stop the dma device.

Syntax

kd_mpi_dma_stop_dev();

Parameters

| Parameter name | Description | Input/output |
|----------|------|-----------|
| No       | No   | No        |

Return value

| Return value | Description                 |
|--------|----------------------|
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

Chip-specific differences

No

Requirements

- Header files: mpi_dma_api.h
- Library: libdma.a

Notes

- This function can be called to stop the dma device only after it has been started.

Example

No

Related topics

No

#### 2.1.5 kd_mpi_dma_set_chn_attr

Description

Configure the dma channel properties.

Syntax

k_s32 kd_mpi_dma_set_chn_attr(k_u8 chn_num, k_dma_chn_attr_u \*attr);

Parameters

| Parameter name | Description                                                                                                                             | Input/output |
|----------|----------------------------------------------------------------------------------------------------------------------------------|-----------|
| chn_num  | Channel number                                                                                                                           | Input      |
| attr     | dma channel attributes, this parameter is a combination of the option to configure gdma channel attributes and the option to configure sdma channel attributes. Channels 0&#92;~3 are gdma, channels 4&#92;~7 are sdma | Input      |

Return value

| Return value | Description                 |
|--------|----------------------|
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

Chip-specific differences

No

Requirements

- Header files: mpi_dma_api.h
- Library: libdma.a

Notes

No

Example

No

Related topics

[k_dma_chn_attr_u](#315-k_dma_chn_attr_u)

#### 2.1.6 kd_mpi_dma_get_chn_attr

Description

Gets the dma channel properties that have been configured.

Syntax

k_s32 kd_mpi_dma_get_chn_attr(k_u8 chn_num, k_dma_chn_attr_u \*attr);

Parameters

| Parameter name | Description                                                                                                                             | Input/output |
|----------|----------------------------------------------------------------------------------------------------------------------------------|-----------|
| chn_num  | Channel number                                                                                                                           | Input      |
| attr     | dma channel attribute, this parameter is a combination of the option to get the gdma channel attribute and the option to get the sdma channel attribute. Channel 0&#92;~3 is gdma, channel 4&#92;~7 is sdma | Output      |

Return value

| Return value | Description                 |
|--------|----------------------|
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

Chip-specific differences

No

Requirements

- Header files: mpi_dma_api.h
- Library: libdma.a

Notes

- You need to configure the dma channel properties before you can get the dma channel properties.

Example

No

Related topics

[k_dma_chn_attr_u](#315-k_dma_chn_attr_u)

#### 2.1.7 kd_mpi_dma_start_chn

Description

Start the dma channel.

Syntax

k_s32 kd_mpi_dma_start_chn(k_u8 chn_num);

Parameters

| Parameter name | Description     | Input/output |
|----------|----------|-----------|
| chn_num  | Channel number. | Input      |

Return value

| Return value | Description                 |
|--------|----------------------|
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

Chip-specific differences

No

Requirements

- Header files: mpi_dma_api.h
- Library: libdma.a

Notes

- The dma channel can only be started after the dma device has been configured to start and the dma channel property has been configured.

Example

No

Related topics

No

#### 2.1.8 kd_mpi_dma_stop_chn

Description

Suspend dma channel

Syntax

k_s32 kd_mpi_dma_stop_chn(k_u8 chn_num);

Parameters

| Parameter name | Description     | Input/output |
|----------|----------|-----------|
| chn_num  | Channel number. | Input      |

Return value

| Return value | Description                 |
|--------|----------------------|
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

Chip-specific differences

No

Requirements

- Header files: mpi_dma_api.h
- Library: libdma.a

Notes

- This function can be called to stop the dma channel only after it has been started.

Example

No

Related topics

No

#### 2.1.9 kd_mpi_dma_send_frame

Description

Send data from the user space to the destination address.

Syntax

k_s32 kd_mpi_dma_send_frame(k_u8 chn_num, k_video_frame_info \*df_info, k_s32 millisec);

Parameters

| Parameter name | Description                                                                                                                                                                  | Input/output |
|----------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------|
| chn_num  | Channel number.                                                                                                                                                              | Input      |
| df_info  | Address information for sending data.                                                                                                                                                  | Input      |
| millisec | Wait time. When this parameter is set to -1, blocked; When this parameter is set to 0, unblocked; When this parameter is set to a value greater than 0, waits for the corresponding time until data is successfully sent, and returns failure if data is not successfully sent after timeout. | Input      |

Return value

| Return value | Description                 |
|--------|----------------------|
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

Chip-specific differences

No

Requirements

- Header files: mpi_dma_api.h
- Library: libdma.a

Notes

No

Example

No

Related topics

[k_video_frame_info](#316-k_video_frame_info)

#### 2.1.10 kd_mpi_dma_get_frame

Description

Get data after dma move.

Syntax

k_s32 kd_mpi_dma_get_frame(k_u8 chn_num, k_video_frame_info \*df_info, k_s32 millisec);

Parameters

| Parameter name | Description                                                                                                                                                                  | Input/output |
|----------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------|
| chn_num  | Channel number.                                                                                                                                                              | Input      |
| df_info  | Get address information for the data.                                                                                                                                                  | Output      |
| millisec | Wait time. When this parameter is set to -1, blocked; When this parameter is set to 0, unblocked; When this parameter is set to a value greater than 0, waits for the corresponding time to know that data has been successfully retrieved, and returns failure if the timeout is not met. | Input      |

Return value

| Return value | Description                 |
|--------|----------------------|
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

Chip-specific differences

No

Requirements

- Header files: mpi_dma_api.h
- Library: libdma.a

Notes

No

Example

No

Related topics

[k_video_frame_info](#316-k_video_frame_info)

#### 2.1.11 kd_mpi_dma_release_frame

Description

Release the acquired dma data.

Syntax

k_s32 kd_mpi_dma_release_frame(k_u8 chn_num, k_video_frame_info \*df_info);

Parameters

| Parameter name | Description           | Input/output |
|----------|----------------|-----------|
| chn_num  | Channel number.       | Input      |
| df_info  | The data to be released. | Input      |

Return value

| Return value | Description                 |
|--------|----------------------|
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

Chip-specific differences

No

Requirements

- Header files: mpi_dma_api.h
- Library: libdma.a

Notes

- In the current design, the dma output buffer is 3, and if 3 frames of data are obtained without calling this function to release it, then it is not possible to continue inputting data. Therefore, users should obtain data and release it when they are finished using it.

Example

No

Related topics

[k_video_frame_info](#316-k_video_frame_info)

## 3 Data types {#3-数据类型}

### 3.1 Public data types {#31-公共数据类型}

#### 3.1.1 DMA_MAX_DEV_NUMS

Description

DMA maximum number of devices

Definition

```c
#define DMA_MAX_DEV_NUMS (1)
```

Notes

No

Related data types and interfaces

No

#### 3.1.2 DMA_MAX_CHN_NUMS

Description

DMA maximum number of corridors

Definition

\#define DMA_MAX_CHN_NUMS (8)

Notes

No

Related data types and interfaces

No

#### 3.1.3 k_dma_mode_e

Description

Define the dma working mode.

Definition

```c
typedef enum
{
    DMA_BIND,
    DMA_UNBIND,
} k_dma_mode_e;
```

Members

| Member name | Description       |
|----------|------------|
| BIND     | Binding mode. |
| UNBIND   | Non-binding mode |

Notes

No

Related data types and interfaces

[k_gdma_chn_attr_t](#324-k_gdma_chn_attr_t)
[k_sdma_chn_attr_t](#333-k_sdma_chn_attr_t)

#### 3.1.4 k_dma_dev_attr_t

Description

Define the dma device property.

Definition

```c
typedef struct
{
    k_u8 burst_len;
    k_u8 outstanding;
    k_bool ckg_bypass;
} k_dma_dev_attr_t;
```

Members

| Member name    | Description                     |
|-------------|--------------------------|
| burst_len   | Configure dma burst length |
| outstanding | Configure dma outstanding     |
| ckg_bypass  | Configuration clock gate bypass   |

Notes

No

Related data types and interfaces

[kd_mpi_dma_set_dev_attr](#211-kd_mpi_dma_set_dev_attr)
[kd_mpi_dma_get_dev_attr](#212-kd_mpi_dma_get_dev_attr)

#### 3.1.5 k_dma_chn_attr_u

Description

Define the dma channel property.

Definition

```c
typedef union
{
    k_gdma_chn_attr_t gdma_attr;
    k_sdma_chn_attr_t sdma_attr;
} k_dma_chn_attr_u;
```

Members

| Member name   | Description                   |
|------------|------------------------|
| gdma_attr  | gdma channel properties          |
| sdma_attr  | sdma channel attributes          |
| ckg_bypass | Configuration clock gate bypass |

Notes

No

Related data types and interfaces

[k_gdma_chn_attr_t](#324-k_gdma_chn_attr_t)
[k_sdma_chn_attr_t](#333-k_sdma_chn_attr_t)
[kd_mpi_dma_set_chn_attr](#215-kd_mpi_dma_set_chn_attr)
[kd_mpi_dma_get_chn_attr](#216-kd_mpi_dma_get_chn_attr)

#### 3.1.6 k_video_frame_info

Description

Define the dma data address.

Definition

```c
typedef struct
{
    k_video_frame v_frame;  /**< Video picture frame */
    k_u32 pool_id;          /**< VB pool ID */
    k_mod_id mod_id;        /**< Logical unit for generating video frames */
} k_video_frame_info;
```

Members

| Member name | Description                     |
|----------|--------------------------|
| v_frame  | Time stamp, valid under binding mode. |
| pool_id  | The pool id of the data vb pool.   |
| mod_id   | Module id                  |

Notes

No

Related data types and interfaces

[kd_mpi_dma_send_frame](#219-kd_mpi_dma_send_frame)
[kd_mpi_dma_get_frame](#2110-kd_mpi_dma_get_frame)
[kd_mpi_dma_release_frame](#2111-kd_mpi_dma_release_frame)

#### 3.1.7 k_video_frame

Description

The dma data address is defined. The common data structure k_video_frame is used, but only a part of its members are used.

Definition

```c
typedef struct
{
    k_u64 phys_addr[3];
    k_u64 virt_addr[3];
    k_u32 time_ref;
    k_u64 pts;
} k_video_frame;
```

Members

| Member name  | Description                                                                                                                                         |
|-----------|----------------------------------------------------------------------------------------------------------------------------------------------|
| phys_addr | The physical address of the image, for single-channel images only the first physical address is required; for dual-channel images only the first two physical addresses are required; for three-channel images three physical addresses are required. |
| virt_addr | The virtual address of the image, if it is a single channel image, only the first virtual address needs to be configured; if it is a dual channel image, only the first two virtual addresses need to be configured; if it is a three channel image, three virtual addresses need to be configured. |
| time_ref  | Frame number of the transmission, in binding mode, input from the front end                                                                                                         |
| pts       | Time stamp of the transmission, in binding mode, input by the front end                                                                                                       |

Notes

No

Related data types and interfaces

[kd_mpi_dma_send_frame](#219-kd_mpi_dma_send_frame)
[kd_mpi_dma_get_frame](#2110-kd_mpi_dma_get_frame)

### 3.2 Gdma channel data types {#32-gdma-通道数据类型}

The module has the following data types

- [GDMA_MAX_CHN_NUMS](#321-gdma_max_chn_nums)
- [k_gdma_rotation_e](#322-k_gdma_rotation_e)
- [k_pixel_format_dma_e](#323-k_pixel_format_dma_e)
- [k_gdma_chn_attr_t](#324-k_gdma_chn_attr_t)

#### 3.2.1 GDMA_MAX_CHN_NUMS

Description

GDMA Maximum number of channels

Definition

```c
define GDMA_MAX_CHN_NUMS (4)
```

Notes

No

Related data types and interfaces

No

#### 3.2.2 k_gdma_rotation_e

Description

Defines the rotation angle of the gdma channel.

Definition

```c
typedef enum
{
    DEGREE_0,       /**< Rotate 0 degrees */
    DEGREE_90,      /**< Rotate 90 degrees */
    DEGREE_180,     /**< Rotate 180 degrees */
    DEGREE_270,     /**< Rotate 270 degrees */
} k_gdma_rotation_e;
```

Notes

No

Related data types and interfaces

[k_gdma_chn_attr_t](#324-k_gdma_chn_attr_t)

#### 3.2.3 k_pixel_format_dma_e

Description

Define the gdma image format.

Definition

```c
typedef enum
{
    DMA_PIXEL_FORMAT_RGB_444 = 0,
    DMA_PIXEL_FORMAT_RGB_555,
    DMA_PIXEL_FORMAT_RGB_565,
    DMA_PIXEL_FORMAT_RGB_888,

    DMA_PIXEL_FORMAT_BGR_444,
    DMA_PIXEL_FORMAT_BGR_555,
    DMA_PIXEL_FORMAT_BGR_565,
    DMA_PIXEL_FORMAT_BGR_888,

    DMA_PIXEL_FORMAT_ARGB_1555,
    DMA_PIXEL_FORMAT_ARGB_4444,
    DMA_PIXEL_FORMAT_ARGB_8565,
    DMA_PIXEL_FORMAT_ARGB_8888,

    DMA_PIXEL_FORMAT_ABGR_1555,
    DMA_PIXEL_FORMAT_ABGR_4444,
    DMA_PIXEL_FORMAT_ABGR_8565,
    DMA_PIXEL_FORMAT_ABGR_8888,

    DMA_PIXEL_FORMAT_YVU_PLANAR_420_8BIT,
    DMA_PIXEL_FORMAT_YVU_PLANAR_420_10BIT,
    DMA_PIXEL_FORMAT_YVU_PLANAR_420_16BIT,
    DMA_PIXEL_FORMAT_YVU_PLANAR_444_8BIT,
    DMA_PIXEL_FORMAT_YVU_PLANAR_444_10BIT,

    DMA_PIXEL_FORMAT_YUV_PLANAR_420_8BIT,
    DMA_PIXEL_FORMAT_YUV_PLANAR_420_10BIT,
    DMA_PIXEL_FORMAT_YUV_PLANAR_420_16BIT,

    DMA_PIXEL_FORMAT_YVU_SEMIPLANAR_420_8BIT,
    DMA_PIXEL_FORMAT_YVU_SEMIPLANAR_420_10BIT,
    DMA_PIXEL_FORMAT_YVU_SEMIPLANAR_420_16BIT,

    DMA_PIXEL_FORMAT_YUV_SEMIPLANAR_420_8BIT,
    DMA_PIXEL_FORMAT_YUV_SEMIPLANAR_420_10BIT,
    DMA_PIXEL_FORMAT_YUV_SEMIPLANAR_420_16BIT,

    DMA_PIXEL_FORMAT_YUV_400_8BIT,
    DMA_PIXEL_FORMAT_YUV_400_10BIT,
    DMA_PIXEL_FORMAT_YUV_400_12BIT,
    DMA_PIXEL_FORMAT_YUV_400_16BIT,

    DMA_PIXEL_FORMAT_YUV_PACKED_444_8BIT,
    DMA_PIXEL_FORMAT_YUV_PACKED_444_10BIT,

    /* SVP data format */
    DMA_PIXEL_FORMAT_BGR_888_PLANAR,
} k_pixel_format_dma_e;
```

#### 3.2.4 k_gdma_chn_attr_t

Description

Define the gdma channel property.

Definition

```c
typedef struct
{
    k_u8 buffer_num;
    k_gdma_rotation_e rotation;
    k_bool x_mirror;
    k_bool y_mirror;
    k_u16 width;
    k_u16 height;
    k_u16 src_stride[3];
    k_u16 dst_stride[3];
    k_dma_mode_e work_mode;
    k_pixel_format_dma_e pixel_format;
} k_gdma_chn_attr_t;
```

Members

| Member name     | Description                                                                                                                                                                                                                     |
|--------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| buffer_num   | The number of gdma channel buffers, at least 1. |
| rotation     | The rotation angle of the gdma channel.                                                                                                                                                                                                      |
| x_mirror     | Whether to image the gdma channel horizontally                                                                                                                                                                                                |
| y_mirror     | Whether to perform vertical mirroring of the gdma channel                                                                                                                                                                                                |
| width        | gdma Channel width, in pixels.                                                                                                                                                                                            |
| height       | gdma Channel height, in pixels.                                                                                                                                                                                            |
| src_stride   | gdma source data stride. If the image format is single channel mode, just configure `src_stride[0]` If the image format is dual channel mode, configuration is required `src_stride[0]`，`src_stride[1]` If the image format is three-channel mode, configuration is required `src_stride[0]`，`src_stride[1]`，`src_stride[2]`。  |
| dst_stride   | If the image format is single channel mode, just configure `dst_stride[0]` If the image format is dual channel mode, configuration is required `dst_stride[0]`，`dst_stride[1]` If the image format is three-channel mode, configuration is required `dst_stride[0]`，`dst_stride[1]`，`dst_stride[2]`。 |
| work_mode    | Working mode, which can be either bound or unbound.                                                                                                                                                                               |
| pixel_format | Image format.                                                                                                                                                                                                               |

Notes

- None.

Related data types and interfaces

- [kd_mpi_dma_set_chn_attr](#215-kd_mpi_dma_set_chn_attr)
- [kd_mpi_dma_get_chn_attr](#216-kd_mpi_dma_get_chn_attr)

### 3.3 Sdma channel data types {#33-sdma-通道数据类型}

This module has the following data types

- [SDMA_MAX_CHN_NUMS](#331-sdma_max_chn_nums)
- [k_sdma_data_mode_e](#332-k_sdma_data_mode_e)
- [k_sdma_chn_attr_t](#333-k_sdma_chn_attr_t)

#### 3.3.1 SDMA_MAX_CHN_NUMS

Description

SDMA Maximum Channel Number

Definition

```c
#define SDMA_MAX_CHN_NUMS (4)
```

Notes

No

Related data types and interfaces

No

#### 3.3.2 k_sdma_data_mode_e

Description

Define the mode of data transfer over sdma channels

Definition

```c
typedef enum
{
    DIMENSION1,
    DIMENSION2,
} k_sdma_data_mode_e;
```

Members

| Member name   | Description              |
|------------|-------------------|
| DIMENSION1 | One-dimensional dma transmission mode |
| DIMENSION1 | Two-dimensional dma transmission mode |

Notes

No

Related data types and interfaces

[k_sdma_chn_attr_t](#333-k_sdma_chn_attr_t)

#### 3.3.3 k_sdma_chn_attr_t

Description

Define the sdma channel property.

Definition

```c
typedef struct
{
    k_u8 buffer_num;
    k_u32 line_size;
    k_u16 line_num;
    k_u16 line_space;
    k_sdma_data_mode_e data_mode;
    k_dma_mode_e work_mode;
} k_sdma_chn_attr_t;
```

Members

| Member name   | Description                                                                       |
|------------|----------------------------------------------------------------------------|
| buffer_num | The number of sdma channel buffers, at least 1.                                      |
| line_size  | For 1d mode, the total length of the transmitted data; for 2d mode, the length of the single line of data. |
| line_num   | For 1d mode, this member is invalid; for 2d mode, it is the number of lines transmitted.         |
| line_space | For 1d mode, this member is invalid; for 2d mode, it is the row-to-row spacing.       |
| data_mode  | sdma Modes of data transmission, including 1d mode and 2d mode.                              |
| work_mode  | Working mode, which can be either bound or unbound.                                 |

Notes

No

Related data types and interfaces

[k_dma_chn_attr_u](#315-k_dma_chn_attr_u)

## 4. Error code {#4-错误码}

### 4.1 dma error code {#41-dma-错误码}

Table 41

| Error code    | Macro definition                  | Description                         |
|-------------|-------------------------|------------------------------|
| 0xa00148001 | K_ERR_DMA_INVALID_DEVID | Invalid device number                 |
| 0xa00148002 | K_ERR_DMA_INVALID_CHNID | Invalid channel number                 |
| 0xa00148003 | K_ERR_DMA_ILLEGAL_PARAM | Parameter error                     |
| 0xa00148004 | K_ERR_DMA_EXIST         | DMA device already exists             |
| 0xa00148005 | K_ERR_DMA_UNEXIST       | DMA device does not exist               |
| 0xa00148006 | K_ERR_DMA_NULL_PTR      | Empty pointer error                   |
| 0xa00148007 | K_ERR_DMA_NOT_CONFIG    | DMA not yet configured                 |
| 0xa00148008 | K_ERR_DMA_NOT_SUPPORT   | Not supported features                 |
| 0xa00148009 | K_ERR_DMA_NOT_PERM      | Operation not allowed                   |
| 0xa0014800c | K_ERR_DMA_NOMEM         | Memory allocation failure, such as system memory shortage |
| 0xa0014800d | K_ERR_DMA_NOBUF         | BUFF insufficient                    |
| 0xa0014800e | K_ERR_DMA_BUF_EMPTY     | BUFF is empty                    |
| 0xa0014800f | K_ERR_DMA_BUF_FULL      | BUFF is full                    |
| 0xa00148010 | K_ERR_DMA_NOTREADY      | Equipment not ready                   |
| 0xa00148011 | K_ERR_DMA_BADADDR       | Incorrect address                   |
| 0xa00148012 | K_ERR_DMA_BUSY          | DMA Location and Busy Status               |

## 5. Debugging information {#5-调试信息}

### 5.1. Overview {#51-概述}

Debugging information is used in the proc file system, which reflects the current operational status of the system in real time and records information that can be used for problem identification and analysis

index of documents

/proc/

List of documents

| File name  | Description                        |
|-----------|-----------------------------|
| umap/dma  | Record the current usage of the dma module |

### 5.2 System binding {#52-系统绑定}

#### 5.2.1 System Binding Debugging Information {#521-系统绑定调试信息}

Debugging Information

```shell
msh /\>cat /proc/umap/dma
-------------------------------dma dev attr info---------------------------------
DevId burst_len outstanding ckg_bypass
0 0 0 0

-------------------------------dma chn 0\~3 attr info-------------------------------
ChnId rotation x_mirror y_mirror width height work_mode
0 0 false false 0 0 BIND
1 0 false false 0 0 BIND
2 0 false false 0 0 BIND
3 0 false false 0 0 BIND

-------------------------------dma chn 4\~7 attr info-------------------------------
ChnId line_size line_num line_space data_mode work_mode
4 0 0 0 1 DIMENSION BIND
5 0 0 0 1 DIMENSION BIND
6 0 0 0 1 DIMENSION BIND
7 0 0 0 1 DIMENSION BIND
```

Debugging information analysis

Record the current usage of the dma module

Equipment parameters

| Parameters        | **Description**         |
|-------------|------------------|
| DevId       | Equipment No.           |
| burst_len   | dma burst length |
| outstanding | dma outstanding  |

Gdma Channel Parameters

| Parameters      | **Description**               |
|-----------|------------------------|
| ChnId     | Channel number                 |
| rotation  | Degrees of rotation               |
| x_mirror  | Horizontal mirroring     |
| y_mirror  | Vertical mirroring     |
| width     | Image width, in pixels |
| height    | Image height in pixels |
| work_mode | Working mode               |

Sdma Channel Parameters

| Parameters       | **Description**                                                                   |
|------------|----------------------------------------------------------------------------|
| ChnId      | Channel number                                                                     |
| line_size  | For 1d mode, the total length of the transmitted data; for 2d mode, the length of the single line of data. |
| ine_num    | For 1d mode, this member is invalid; for 2d mode, it is the number of lines transmitted.         |
| line_space | For 1d mode, this member is invalid; for 2d mode, it is the row-to-row spacing.       |
| data_mode  | sdma Modes of data transmission, including 1d mode and 2d mode                                |
| work_mode  | Working mode, which can be either bound or unbound.                                 |

## 6. demo description {#6-demo-描述}

### 6.1 Non-binding mode demo {#61-非绑定模式-demo}

The demo is located at /bin/sample_dma.elf, implemented/bin/sample_dma.elf The cycle is then started and ended by pressing e + return.

The following functions are implemented in demo:

- Handling resolution of 1920 using channel 0\*1080, 8bit, YUV400 single channel image, output after gdma rotation 90 degrees;
- Handling resolution of 1280 using channel 1\*720, 8bit, YUV420 dual channel image, output after gdma rotation 180 degrees;
- Handling resolution of 1280 using channel 2\*720, 10bit, YUV420 three-channel image, gdma for horizontal and vertical mirroring after output;
- Data handling using channel 4, sdma handling using 1d mode;
- Channel 5 is used to transport data, and sdma uses 2d mode to transport data.

### 6.2 Binding mode demo {#62-绑定模式-demo}

The demo is located at /bin/sample_dma_bind.elf, implemented/bin/sample_dma_bind.elf The cycle is then started and ended by pressing e + return.

The following functions are implemented in demo:

- Testing the binding functionality with the vvi module as analog input for the gsdma pre-binding;
- 640 input resolution for each of the two channels\*320, 8bit, YUV400 single channel image, gdma rotates output by 90 degrees and 180 degrees respectively.
