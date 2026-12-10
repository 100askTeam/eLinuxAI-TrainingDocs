---
sidebar_position: 5
---

# K230 DPU API

## 1. Overview {#1-概述}

### 1.1. Overview {#11-概述}

The DPU is responsible for the depth computations of 3D structured light, providing depth information for 3D face recognition.

### 1.2 Functional description {#12-功能描述}

#### 1.2.1 Binding mode call process {#121-绑定模式调用流程}

![Icons, diagrams Description generated automatically](../../../../../../../docs/CanaanK230/part2/part3/images/b85b814d3911bf8b3802ba97751ff941.png)

#### 1.2.2 Non-binding mode call process {#122-非绑定模式调用流程}

![The description has been automatically generated](../../../../../../../docs/CanaanK230/part2/part3/images/dca3cfa887a526c493abced31b59afd2.png)

## 2. API references {#2-api-参考}

### 2.1 DPU use {#21-dpu-使用}

The function module provides the following APIs:

- [kd_mpi_dpu_init](#211-kd_mpi_dpu_init)
- [kd_mpi_dpu_delete](#212-kd_mpi_dpu_delete)
- [kd_mpi_dpu_parse_file](#213-kd_mpi_dpu_parse_file)
- [kd_mpi_dpu_set_dev_attr](#214-kd_mpi_dpu_set_dev_attr)
- [kd_mpi_dpu_get_dev_attr](#215-kd_mpi_dpu_get_dev_attr)
- [kd_mpi_dpu_set_ref_image](#216-kd_mpi_dpu_set_ref_image)
- [kd_mpi_dpu_set_processed_ref_image](#217-kd_mpi_dpu_set_processed_ref_image)
- [kd_mpi_dpu_set_template_image](#218-kd_mpi_dpu_set_template_image)
- [kd_mpi_dpu_start_dev](#219-kd_mpi_dpu_start_dev)
- [kd_mpi_dpu_set_chn_attr](#2110-kd_mpi_dpu_set_chn_attr)
- [kd_mpi_dpu_get_chn_attr](#2111-kd_mpi_dpu_get_chn_attr)
- [kd_mpi_dpu_start_chn](#2112-kd_mpi_dpu_start_chn)
- [kd_mpi_dpu_stop_chn](#2113-kd_mpi_dpu_stop_chn)
- [kd_mpi_dpu_send_frame](#2114-kd_mpi_dpu_send_frame)
- [kd_mpi_dpu_get_frame](#2115-kd_mpi_dpu_get_frame)
- [kd_mpi_dpu_release_frame](#2116-kd_mpi_dpu_release_frame)

#### 2.1.1 kd_mpi_dpu_init

Description

Initializing dpu devices

Syntax

k_s32 kd_mpi_dpu_init(k_dpu_init_t \*init);

Parameters

| Parameter name | Description                           | Input/output |
|----------|--------------------------------|-----------|
| init     | Initializes the structure pointer of the dpu device.  | Input      |

Return value

| Return value | Description                 |
|--------|----------------------|
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

Chip-specific differences

None.

Requirements

- Header files: mpi_dpu_api.h
- Library: libdpu.a

Notes

No

Example

No

Related topics

[k_dpu_init_t](#311-k_dpu_init_t)

#### 2.1.2 kd_mpi_dpu_delete

Description

Remove the initialized dpu device.

Syntax

k_s32 kd_mpi_dpu_delete();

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

- Header files: mpi_dpu_api.h
- Library: libdpu.a

Notes

You need to initialize the dpu device before you can call this delete dpu function.

Example

No

Related topics

No

#### 2.1.3 kd_mpi_dpu_parse_file

Description

Parse the dpu configuration parameters from the dpu profile file.

Syntax

k_s32 kd_mpi_dpu_parse_file(const k_char \*param_path, k_dpu_dev_param_t \*param, k_dpu_lcn_param_t \*lcn_param, k_dpu_ir_param_t \*ir_param, k_dpu_user_space_t \*g_temp_space);

Parameters

| Parameter name     | Description                                                                       | Input/output |
|--------------|----------------------------------------------------------------------------|-----------|
| param_path   | Path to the profile file                                                             | Input      |
| param        | dpu Structure pointer for device parameters, where device parameters parsed from the configuration file are stored   | Output      |
| lcn_param    | lcn The structure pointer to the channel parameters, which store the channel parameters parsed from the configuration file. | Output      |
| ir_param     | The structure pointer to the ir channel parameters, where the channel parameters parsed from the configuration file are stored.  | Output      |
| g_temp_space | The template structure pointer, which stores the template header addresses parsed from the configuration file.     | Output      |

Return value

| Return value | Description                 |
|--------|----------------------|
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

Chip-specific differences

No

Requirements

- Header files: mpi_dpu_api.h
- Library: libdpu.a

Notes

- dpu device parameters include long cycle parameters and short cycle parameters.
- The lcn_param and ir_param channel parameters are subsets of the dpu device parameters, and can be ignored if the dpu device parameters have already been configured. If you need to change parameters in these two channel parameter structures, you can either change the channel parameters and call kd_mpi_dpu_set_chn_attr to make the change effective, or change the device parameters and call kd_mpi_dpu_set_dev_attr to make the change effective. If only the channel parameters are changed, then calling kd_mpi_dpu_set_chn_attr is more efficient.
- The template structure contains the virtual and physical addresses of the template, as interpreted from the profile file, and the size of the template.

Example

No

Related topics

[k_dpu_dev_param_t](#312-k_dpu_dev_param_t)

#### 2.1.4 kd_mpi_dpu_set_dev_attr

Description

Configure the dpu device properties.

Syntax

k_s32 kd_mpi_dpu_set_dev_attr(k_dpu_dev_attr_t \*attr);

Parameters

| Parameter name | Description         | Input/output |
|----------|--------------|-----------|
| attr     | dpu device properties | Input      |

Return value

| Return value | Description                 |
|--------|----------------------|
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

Chip-specific differences

No

Requirements

- Header files: mpi_dpu_api.h
- Library: libdpu.a

Notes

- This function can be called to configure the dpu device properties only after initializing the dpu device.
- When first configuring the dpu device properties, tytz_temp_recfg and align_depth_recfg in attr should be set to K_TRUE so that the dpu loads the corresponding parameters. When later changing the dpu device properties, setting these two members to K_FALSE saves the dpu time to reload the long-cycle parameters if the corresponding long-cycle parameters have not changed.

Example

No

Related topics

[k_dpu_dev_attr_t](#316-k_dpu_dev_attr_t)

#### 2.1.5 kd_mpi_dpu_get_dev_attr

Description

Gets the dpu device properties.

Syntax

k_s32 kd_mpi_dpu_set_dev_attr(k_dpu_dev_attr_t \*attr);

Parameters

| Parameter name | Description         | Input/output |
|----------|--------------|-----------|
| attr     | dpu device properties | Output      |

Return value

| Return value | Description                 |
|--------|----------------------|
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

Chip-specific differences

No

Requirements

- Header files: mpi_dpu_api.h
- Library: libdpu.a

Notes

No

Example

No

Related topics

[k_dpu_dev_attr_t](#316-k_dpu_dev_attr_t)

#### 2.1.6 kd_mpi_dpu_set_ref_image

Description

Configure the dpu reference map.

Syntax

k_s32 kd_mpi_dpu_set_ref_image(const k_char \*ref_path);

Parameters

| Parameter name | Description       | Input/output |
|----------|------------|-----------|
| ref_path | Reference map path | Input      |

Return value

| Return value | Description                 |
|--------|----------------------|
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

Chip-specific differences

No

Requirements

- Header files: mpi_dpu_api.h
- Library: libdpu.a

Notes

- You need to configure the dpu device property before calling this function to configure the reference diagram.

Example

No

Related topics

No

#### 2.1.7 kd_mpi_dpu_set_processed_ref_image

Description

Configure the dpu reference map after offline processing.

Syntax

k_s32 kd_mpi_dpu_set_processed_ref_image(const k_char \*ref_path);

Parameters

| Parameter name | Description               | Input/output |
|----------|--------------------|-----------|
| ref_path | Processed reference map path | Input      |

Return value

| Return value | Description                 |
|--------|----------------------|
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

Chip-specific differences

No

Requirements

- Header files: mpi_dpu_api.h
- Library: libdpu.a

Notes

- The dpu device property is the dpu device property that is used to configure the dpu device. The dpu device property is the dpu device property that is used to configure the dpu device. [kd_mpi_dpu_set_ref_image](#216-kd_mpi_dpu_set_ref_image) Saves about 70ms of time.

Example

No

Related topics

No

#### 2.1.8 kd_mpi_dpu_set_template_image

Description

Configuring dpu templates

Syntax

k_s32 kd_mpi_dpu_set_template_image(k_dpu_user_space_t \*temp_space);

Parameters

| Parameter name   | Description           | Input/output |
|------------|----------------|-----------|
| temp_space | Template diagram structure. | Input      |

Return value

| Return value | Description                 |
|--------|----------------------|
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

Chip-specific differences

No

Requirements

- Header files: mpi_dpu_api.h
- Library: libdpu.a

Notes

- You need to configure the dpu device property before calling this function to configure the reference diagram.
- temp_space is required in [kd_mpi_dpu_parse_file](#213-kd_mpi_dpu_parse_file) The template is passed as a parameter to retrieve template information from the profile file.

Example

No

Related topics

[k_dpu_user_space_t](#315-k_dpu_user_space_t)
[kd_mpi_dpu_parse_file](#213-kd_mpi_dpu_parse_file)

#### 2.1.9 kd_mpi_dpu_start_dev

Description

Starting the dpu device

Syntax

k_s32 kd_mpi_dpu_start_dev();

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

- Header files: mpi_dpu_api.h
- Library: libdpu.a

Notes

No

Example

No

Related topics

No

#### 2.1.10 kd_mpi_dpu_set_chn_attr

Description

Configure dpu channel properties

Syntax

k_s32 kd_mpi_dpu_set_chn_attr(k_dpu_chn_lcn_attr_t \*lcn_attr, k_dpu_chn_ir_attr_t \*ir_attr);

Parameters

| Parameter name | Description             | Input/output |
|----------|------------------|-----------|
| lcn_attr | Scatter map channel properties. | Input      |
| ir_attr  | Infrared map channel properties. | Input      |

Return value

| Return value | Description                 |
|--------|----------------------|
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

Chip-specific differences

No

Requirements

- Header files: mpi_dpu_api.h
- Library: libdpu.a

Notes

- The current dpu device has two channels: 0 and 1. Specify the respective I/O channels for the scatter map and infrared image by configuring lcn_attr-&#92;&#62;chn_num and ir_attr-&#92;&#62;chn_num (if infrared channel is enabled).
- On the first start of the dpu device [kd_mpi_dpu_start_dev](#219-kd_mpi_dpu_start_dev) Later, this function should be called to configure the channel property, where the scatter map channel must be configured, and the infrared channel can be unconfigured if not enabled (configured to NULL).
- If only one channel's properties are to be changed during the run, only the structure parameters for that channel can be passed, and the parameters for the other channel can be NULL. It is also possible to pass the parameters for both channels at the same time. If both channels have NULL parameters, the configuration does not take effect.

Example

No

Related topics

[k_dpu_chn_lcn_attr_t](#317-k_dpu_chn_lcn_attr_t)
[k_dpu_chn_ir_attr_t](#318-k_dpu_chn_ir_attr_t)

#### 2.1.11 kd_mpi_dpu_get_chn_attr

Description

Gets the dpu channel property.

Syntax

k_s32 kd_mpi_dpu_get_chn_attr(k_dpu_chn_lcn_attr_t \*lcn_attr, k_dpu_chn_ir_attr_t \*ir_attr);

Parameters

| Parameter name | Description             | Input/output |
|----------|------------------|-----------|
| lcn_attr | Scatter map channel properties. | Output      |
| ir_attr  | Infrared map channel properties. | Output      |

Return value

| Return value | Description                 |
|--------|----------------------|
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

Chip-specific differences

No

Requirements

- Header files: mpi_dpu_api.h
- Library: libdpu.a

Notes

No

Example

No

Related topics

[k_dpu_chn_lcn_attr_t](#317-k_dpu_chn_lcn_attr_t)
[k_dpu_chn_ir_attr_t](#318-k_dpu_chn_ir_attr_t)

#### 2.1.12 kd_mpi_dpu_start_chn

Description

Starting the dpu channel

Syntax

k_s32 kd_mpi_dpu_start_chn(k_u32 chn_num);

Parameters

| Parameter name | Description   | Input/output |
|----------|--------|-----------|
| chn_num  | Channel number | Input      |

Return value

| Return value | Description                 |
|--------|----------------------|
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

Chip-specific differences

No

Requirements

- Header files: mpi_dpu_api.h
- Library: libdpu.a

Notes

- The channel number should be 0 or 1.

Example

No

Related topics

No

#### 2.1.13 kd_mpi_dpu_stop_chn

Description

Stop dpu channel

Syntax

k_s32 kd_mpi_dpu_stop_chn(k_u32 chn_num);

Parameters

| Parameter name | Description   | Input/output |
|----------|--------|-----------|
| chn_num  | Channel number | Input      |

Return value

| Return value | Description                 |
|--------|----------------------|
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

Chip-specific differences

No

Requirements

- Header files: mpi_dpu_api.h
- Library: libdpu.a

Notes

- The channel number should be 0 or 1.

Example

No

Related topics

No

#### 2.1.14 kd_mpi_dpu_send_frame

Description

In non-binding mode, a frame of data is sent to the dpu.

Syntax

k_s32 kd_mpi_dpu_send_frame(k_u32 chn_num, k_u64 addr, k_s32 s32_millisec);

Parameters

| Parameter name     | Description                                                                                                                                                                                        | Input/output |
|--------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------|
| chn_num      | Channel number                                                                                                                                                                                      | Input      |
| addr         | Physical address of the data sent                                                                                                                                                                          | Input      |
| s32_millisec | Wait time. When this parameter is set to -1, block mode, returns until successful sending; When this parameter is set to 0, non-block mode, returns zero immediately on successful sending, returns other values immediately on failed sending, see failure information [Error code](#41-dpu-错误码)； | Input      |

Return value

| Return value | Description                 |
|--------|----------------------|
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

Chip-specific differences

No

Requirements

- Header files: mpi_dpu_api.h
- Library: libdpu.a

Notes

- If the scatter map and infrared channel are opened simultaneously, strict cross-input of infrared and scatter maps is required.

Example

No

Related topics

No

#### 2.1.15 kd_mpi_dpu_get_frame

Description

Gets a frame of data from the dpu.

Syntax

k_s32 kd_mpi_dpu_get_frame(k_u32 chn_num, k_dpu_chn_result_u \*result, k_s32 s32_millisec);

Parameters

| Parameter name     | Description                                                                                                                                                                                                     | Input/output |
|--------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------|
| chn_num      | Channel number                                                                                                                                                                                                   | Input      |
| result       | dpu output result consortium, whose member variables are k_dpu_chn_lcn_result_t and k_dpu_chn_ir_result_t respectively. The user chooses which member to output the result for the channel based on the following criteria: [kd_mpi_dpu_set_chn_attr](#2110-kd_mpi_dpu_set_chn_attr) The configuration is yours to decide. | Output      |
| s32_millisec | Wait time. When this parameter is set to -1, block mode, returns until success is obtained; When this parameter is set to 0, non-block mode, success returns zero immediately, failure returns other values immediately, see failure information [Error code](#41-dpu-错误码)；              | Input      |

Return value

| Return value | Description                 |
|--------|----------------------|
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

Chip-specific differences

No

Requirements

- Header files: mpi_dpu_api.h
- Library: libdpu.a

Notes

- If both infrared and scattered images are opened, be careful to remove the output of both channels in time, otherwise the results in the buffer will overflow and you will not be able to continue inputting.

Example

No

Related topics

[k_dpu_chn_result_u](#319-k_dpu_chn_result_u)
[k_dpu_chn_lcn_result_t](#3110-k_dpu_chn_lcn_result_t)
[k_dpu_chn_ir_result_t](#3111-k_dpu_chn_ir_result_t)
[k_dpu_disp_out_t](#3112-k_dpu_disp_out_t)
[k_dpu_depth_out_t](#3113-k_dpu_depth_out_t)
[k_dpu_ir_out_t](#3114-k_dpu_ir_out_t)
[k_dpu_qlt_out_t](#3115-k_dpu_qlt_out_t)

#### 2.1.16 kd_mpi_dpu_release_frame

Description

In the non-binding model, release of the results already obtained.

Syntax

k_s32 kd_mpi_dpu_release_frame();

Parameters

No

Return value

| Return value | Description                 |
|--------|----------------------|
| 0      | Success                 |
| Nonzero    | Failure. See the error code. |

Chip-specific differences

No

Requirements

- Header files: mpi_dpu_api.h
- Library: libdpu.a

Notes

- This function will release data in the buffer in order, the first result generated being released first. Currently dpu buffer is set to 3, and it is used up. [kd_mpi_dpu_get_frame](#2115-kd_mpi_dpu_get_frame) After obtaining the results please release as soon as possible.

Example

No

Related topics

No

## 3. Data types {#3-数据类型}

### 3.1 Public data types {#31-公共数据类型}

The module has the following data types:

- [k_dpu_init_t](#311-k_dpu_init_t)
- [k_dpu_dev_param_t](#312-k_dpu_dev_param_t)
- [k_dpu_lcn_param_t](#313-k_dpu_lcn_param_t)
- [k_dpu_ir_param_t](#314-k_dpu_ir_param_t)
- [k_dpu_user_space_t](#315-k_dpu_user_space_t)
- [k_dpu_dev_attr_t](#316-k_dpu_dev_attr_t)
- [k_dpu_chn_lcn_attr_t](#317-k_dpu_chn_lcn_attr_t)
- [k_dpu_chn_ir_attr_t](#318-k_dpu_chn_ir_attr_t)
- [k_dpu_chn_result_u](#319-k_dpu_chn_result_u)
- [k_dpu_chn_lcn_result_t](#3110-k_dpu_chn_lcn_result_t)
- [k_dpu_chn_ir_result_t](#3111-k_dpu_chn_ir_result_t)
- [k_dpu_disp_out_t](#3112-k_dpu_disp_out_t)
- [k_dpu_depth_out_t](#3113-k_dpu_depth_out_t)
- [k_dpu_ir_out_t](#3114-k_dpu_ir_out_t)
- [k_dpu_qlt_out_t](#3115-k_dpu_qlt_out_t)

#### 3.1.1 k_dpu_init_t

Description

dpu Device Initialization Structure

Definition

```c
typedef struct {
    k_u32 start_num;
    k_u32 buffer_num;
} k_dpu_init_t;
```

Members

| Member name  | Description                                                |
|-----------|-----------------------------------------------------|
| start_num | dpu The device's initial frame number (i.e. the frame number of the first frame calculated by dpu).   |
| buffer_num| dpu The number of cache buffers, at least 1                    |

Notes

No

Related data types and interfaces

[kd_mpi_dpu_init](#211-kd_mpi_dpu_init)

#### 3.1.2 k_dpu_dev_param_t

Description

dpu Device parameter structure.

Definition

```c
typedef struct
{
    k_dpu_long_parameter_t lpp;
    k_dpu_short_parameter_t spp;
} k_dpu_dev_param_t;
```

Members

| Member name | Description                 |
|----------|----------------------|
| lpp      | dpu Long Cycle Parametric Structure |
| spp      | dpu Short-cycle parameter structure |

Notes

- When the user needs to change the value in the long cycle parameter, the virtual address member variable should be used.

Related data types and interfaces

[k_dpu_long_parameter_t](#321-k_dpu_long_parameter_t)
[kd_mpi_dpu_parse_file](#213-kd_mpi_dpu_parse_file)

#### 3.1.3 k_dpu_lcn_param_t

Description

Scatter map channel parameter structure.

Definition

```c
typedef struct {
    k_u8 matching_length_left_p0;
    k_u8 matching_length_right_p0;

    float image_check_match_threshold;
    float depth_p1;
    float depth_p2;
    float depth_precision;
} k_dpu_lcn_param_t;
```

Members
| Member name                    | Description                                                                 |
|-----------------------------|---------------------------------------------------------------------|
| matching_length_left_p0     | Rough search: parallax calculates the left search range, values: 0~256, integer                        |
| matching_length_right_p0    | Rough search: parallax calculates the right search range, values: 0~256, integer                        |
| image_check_match_threshold | Scatter map quality assessment: template matching threshold, range: 0.0~1.0, floating point type: 0.01 accuracy       |
| depth_p1                    | Parabolic depth: depth value calculation coefficient p1, value range: 0.0~50000.0, floating point type: 0.01 accuracy |
| depth_p2                    | Parabolic depth: depth value calculation coefficient p2, range: -5.0 to 100.0, floating-point type: 0.01 accuracy  |
| depth_precision             | Parabolic depth: depth numerical accuracy (multiple), range: 0.0~100.0, floating-point type: 0.1 accuracy  |

Notes

- This channel structure parameter is a subset of the device structure parameter, which can be left unconfigured if the device parameter has already been configured and the channel parameter is the same as the device parameter.

Related data types and interfaces

[kd_mpi_dpu_parse_file](#213-kd_mpi_dpu_parse_file)

#### 3.1.4 k_dpu_ir_param_t

Description

Infrared channel parameter structure.

Definition

```c
typedef struct {
    float depth_k1;
    float depth_k2;
    float tz;
} k_dpu_ir_param_t;
```

Members
| Member name | Description |
|---|---|
| depth_k1 | Directly and completely corresponding to one register. Three-graph alignment: depth value calculation coefficient k1, value range: 2e-4~1e-2, floating-point type: 1e-5 accuracy |
| depth_k2 | Directly and completely corresponding to a register. Three-diagram alignment: depth value calculation coefficient k2, value range: 0.5~1.5, floating-point type: 0.001 accuracy |
| tz | Directly and completely corresponding to a register. Three-figure alignment: projector z-directional offset (mm), range: -5.0 to 5.0, floating-point type: 0.001 accuracy |

Notes

- This channel structure parameter is a subset of the device structure parameter, which can be left unconfigured if the device parameter has already been configured and the channel parameter is the same as the device parameter.

Related data types and interfaces

[kd_mpi_dpu_parse_file](#213-kd_mpi_dpu_parse_file)

#### 3.1.5 k_dpu_user_space_t

Description

Users get the template diagram structure parameters.

Definition

```c
typedef struct {
    k_bool used;
    k_u32 size;
    k_u64 phys_addr;
    void *virt_addr;
} k_dpu_user_space_t;
```

Members

| Member name  | Description                   |
|-----------|------------------------|
| used      | Users do not need to pay attention         |
| size      | Size of templates that users get |
| phys_addr | Physical address of the template map       |
| virt_addr | Virtual address of template map       |

Notes

No

Related data types and interfaces

[kd_mpi_dpu_parse_file](#213-kd_mpi_dpu_parse_file)

#### 3.1.6 k_dpu_dev_attr_t

Description

Configure the dpu device property array.

Definition

```c
typedef struct {
    k_dpu_mode_e mode;
    k_bool tytz_temp_recfg;
    k_bool align_depth_recfg;
    k_bool ir_never_open;
    k_u32 param_valid;
    k_dpu_dev_param_t dev_param;
} k_dpu_dev_attr_t;
```

Members

| Member name          | Description                                                                                                                     |
|-------------------|--------------------------------------------------------------------------------------------------------------------------|
| mode              | dpu Operating mode, including bound and unbound.                                                                                 |
| tytz_temp_recfg   | Whether to update the loaded SAD temperature compensation parameters and TyTz line compensation calculation. When this flag bit is K_FALSE, no update is indicated, when this flag bit is K_TRUE, update is indicated. |
| align_depth_recfg | Whether to update the loaded three-map alignment/rotation depth calculation parameter. When this flag bit is K_FALSE, no update is indicated, and when this flag bit is K_TRUE, update is indicated.                 |
| ir_never_open     | The vb pool is configured when the dpu device is started and is released when the dpu device is suspended. Its size is initialized at the start-up of the device, so that space is reserved at the start-up of the device for five parts: depth/parameter map, infrared output, quality control, coarse column parameter, initial matrix variance. Users can choose whether to enable tri-alignment during the use cycle via dev_param.spp.flag_align. If there is no output of infrared images throughout the life cycle, space for infrared images is not required. Configuration as K_TRUE indicates that no space is required for infrared output, and configuration as K_FALSE indicates that space is required for infrared output. |
| param_valid       | When the user configures the dpu device property, this member is set to an arbitrary non-zero value, which is returned in the output of the corresponding frame when the device property takes effect.    |
| dev_param         | dpu Device parameter structure.                                                                                                     |

Notes

- When first configuring the dpu device properties, tytz_temp_recfg and align_depth_recfg should be set to K_TRUE so that dpu loads the corresponding parameters.

Related data types and interfaces

[k_dpu_dev_param_t](#312-k_dpu_dev_param_t)
[kd_mpi_dpu_set_dev_attr](#214-kd_mpi_dpu_set_dev_attr)

#### 3.1.7 k_dpu_chn_lcn_attr_t

Description

Configuring the Scatter Map Channel Property Structure

Definition

```c
typedef struct {
    k_u8 param_valid;
    k_s32 chn_num;
    k_dpu_lcn_param_t lcn_param;
} k_dpu_chn_lcn_attr_t;
```

Members

| Member name    | Description                                                                                                                                                         |
|-------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|
| param_valid | When the user configures a scatter map channel property, this member is set to an arbitrary non-zero value, which is returned in the output of the corresponding frame when the device property takes effect.                                       |
| chn_num     | Channel number. The current dpu device has two channels, and the user can set this channel number to 0 or 1, so that the scattergram channel will input and output in the corresponding channel. If the infrared channel is enabled, this channel number should be different from the infrared channel number. |
| lcn_param   | Scatter map channel parameters.                                                                                                                                             |

Notes

No

Related data types and interfaces

[kd_mpi_dpu_set_chn_attr](#2110-kd_mpi_dpu_set_chn_attr)

#### 3.1.8 k_dpu_chn_ir_attr_t

Description

Configuring Infrared Map Channel Property Structure

Definition

```c
typedef struct {
    k_u8 param_valid;
    k_s32 chn_num;
    k_dpu_ir_param_t ir_param;
} k_dpu_chn_ir_attr_t;
```

Members

| Member name    | Description                                                                                                                                   |
|-------------|----------------------------------------------------------------------------------------------------------------------------------------|
| param_valid | When the user configures a scatter map channel property, this member is set to an arbitrary non-zero value, which is returned in the output of the corresponding frame when the device property takes effect.                 |
| chn_num     | Channel number. The current dpu device has two channels, and the user can set this channel number to 0 or 1, so that the infrared channel will input and output in the corresponding channel. This channel number should be different from the scattered channel number. |
| ir_param    | Infrared channel parameters.                                                                                                                       |

Notes

No

Related data types and interfaces

[kd_mpi_dpu_set_chn_attr](#2110-kd_mpi_dpu_set_chn_attr)

#### 3.1.9 k_dpu_chn_result_u

Description

Aggregate for obtaining dpu output results

Definition

```c
typedef union {
    k_dpu_chn_lcn_result_t lcn_result;
    k_dpu_chn_ir_result_t ir_result;
} k_dpu_chn_result_u;
```

Members

| Member name   | Description                                                                        |
|------------|-----------------------------------------------------------------------------|
| lcn_result | Scatter map channel outputs the result structure. [k_dpu_chn_lcn_result_t](#3110-k_dpu_chn_lcn_result_t) |
| ir_result  | Infrared channel output results structure. [k_dpu_chn_ir_result_t](#3111-k_dpu_chn_ir_result_t)   |

Notes

- The user selects which member to output, based on the user's own configuration. In [kd_mpi_dpu_set_chn_attr](#2110-kd_mpi_dpu_set_chn_attr) The user has configured the corresponding channel number and channel type.

Related data types and interfaces

[k_dpu_chn_lcn_result_t](#3110-k_dpu_chn_lcn_result_t)
[k_dpu_chn_ir_result_t](#3111-k_dpu_chn_ir_result_t)
[kd_mpi_dpu_get_frame](#2115-kd_mpi_dpu_get_frame)

#### 3.1.10 k_dpu_chn_lcn_result_t

Description

dpu Structure of the scatter map channel output result

Definition

```c
typedef struct {
    k_u32 time_ref;
    k_u64 pts;
    k_dpu_disp_out_t disp_out;
    k_dpu_depth_out_t depth_out;
    k_dpu_qlt_out_t qlt_out;
    k_dpu_param_flag_t flag;
} k_dpu_chn_lcn_result_t;
```

Members

| Member name  | Description                                                                                                                                                                                                                   |
|-----------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| pts       | Time stamp, valid under binding mode.                                                                                                                                                                                               |
| disp_out  | The parametric outputs the resulting structure.                                                                                                                                                                                                 |
| depth_out | Depth map outputs the resulting structure.                                                                                                                                                                                                 |
| qlt_out   | Quality inspection output results structure. Includes quality inspection results, rough_column variance (initial resolution) results, initial matrix variance results.                                                                                                                            |
| flag      | This structure is used to mark which frame the user configuration parameters take effect on. [k_dpu_dev_attr_t](#316-k_dpu_dev_attr_t)、[k_dpu_chn_lcn_attr_t](#317-k_dpu_chn_lcn_attr_t)、[k_dpu_chn_ir_attr_t](#318-k_dpu_chn_ir_attr_t) The param_valid variable in the |

Notes

No

Related data types and interfaces

[k_dpu_disp_out_t](#3112-k_dpu_disp_out_t)
[k_dpu_depth_out_t](#3113-k_dpu_depth_out_t)
[k_dpu_qlt_out_t](#3115-k_dpu_qlt_out_t)
[kd_mpi_dpu_get_frame](#2115-kd_mpi_dpu_get_frame)

#### 3.1.11 k_dpu_chn_ir_result_t

Description

dpu Infrared Channel Output Results Structure

Definition

```c
typedef struct {
    k_u32 time_ref;
    k_u64 pts;
    k_dpu_ir_out_t ir_out;
    k_dpu_param_flag_t flag;
} k_dpu_chn_ir_result_t;
```

Members

| Member name | Description                                                                                                                                                                                                                   |
|----------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| pts      | Time stamp, valid under binding mode.                                                                                                                                                                                               |
| ir_out   | Infrared image output result structure.                                                                                                                                                                                                 |
| flag     | This structure is used to mark which frame the user configuration parameters take effect on. [k_dpu_dev_attr_t](#316-k_dpu_dev_attr_t)、[k_dpu_chn_lcn_attr_t](#317-k_dpu_chn_lcn_attr_t)、[k_dpu_chn_ir_attr_t](#318-k_dpu_chn_ir_attr_t) The param_valid variable in the |

Notes

No

Related data types and interfaces

[k_dpu_ir_out_t](#3114-k_dpu_ir_out_t)
[kd_mpi_dpu_get_frame](#2115-kd_mpi_dpu_get_frame)

#### 3.1.12 k_dpu_disp_out_t

Description

Structure of the output results of the parametric diagram

Definition

```c
typedef struct {
    k_bool valid;
    k_u32 length;
    k_u64 disp_phys_addr;
    k_u64 disp_virt_addr;
} k_dpu_disp_out_t;
```

Members

| Member name       | Description                                                   |
|----------------|--------------------------------------------------------|
| valid          | K_TRUE: indicates that the output is valid; K_FALSE: indicates that the output is invalid. |
| length         | The length of the output result.                                         |
| disp_phys_addr | The parametric outputs the resulting physical address.                               |
| disp_virt_addr | The parallaxe outputs the resulting virtual address.                               |

Notes

No

Related data types and interfaces

[k_dpu_chn_lcn_result_t](#3110-k_dpu_chn_lcn_result_t)
[kd_mpi_dpu_get_frame](#2115-kd_mpi_dpu_get_frame)

#### 3.1.13 k_dpu_depth_out_t

Description

Structure of the depth map output results

Definition

```c
typedef struct {
    k_bool valid;
    k_u32 length;
    k_u64 depth_phys_addr;
    k_u64 depth_virt_addr;
} k_dpu_depth_out_t;
```

Members

| Member name        | Description                                                   |
|-----------------|--------------------------------------------------------|
| valid           | K_TRUE: indicates that the output is valid; K_FALSE: indicates that the output is invalid. |
| length          | The length of the output result.                                         |
| depth_phys_addr | Depth map outputs the resulting physical address.                               |
| depth_virt_addr | The depth map outputs the resulting virtual address.                               |

Notes

No

Related data types and interfaces

[k_dpu_chn_lcn_result_t](#3110-k_dpu_chn_lcn_result_t)
[kd_mpi_dpu_get_frame](#2115-kd_mpi_dpu_get_frame)

#### 3.1.14 k_dpu_ir_out_t

Description

Structure of the infrared output result

Definition

```c
typedef struct {
    k_bool valid;
    k_u32 length;
    k_u64 ir_phys_addr;
    k_u64 ir_virt_addr;
} k_dpu_ir_out_t;
```

Members

| Member name     | Description                                                   |
|--------------|--------------------------------------------------------|
| valid        | K_TRUE: indicates that the output is valid; K_FALSE: indicates that the output is invalid. |
| length       | The length of the output result.                                         |
| ir_phys_addr | The infrared map outputs the resulting physical address.                               |
| ir_virt_addr | The infrared map outputs the result virtual address.                               |

Notes

No

Related data types and interfaces

[k_dpu_chn_ir_result_t](#3111-k_dpu_chn_ir_result_t)
[kd_mpi_dpu_get_frame](#2115-kd_mpi_dpu_get_frame)

#### 3.1.15 k_dpu_qlt_out_t

Description

Structure of quality inspection output results

Definition

```c
typedef struct {
    k_bool valid;
    k_u32 qlt_length;
    k_u32 sad_disp_length;
    k_u32 init_sad_disp_length;
    k_u64 qlt_phys_addr;
    k_u64 qlt_virt_addr;
    k_u64 sad_disp_phys_addr;
    k_u64 sad_disp_virt_addr;
    k_u64 init_sad_disp_phys_addr;
    k_u64 init_sad_disp_virt_addr;
} k_dpu_qlt_out_t;
```

Members

| Member name                | Description                                                   |
|-------------------------|--------------------------------------------------------|
| valid                   | K_TRUE: indicates that the output is valid; K_FALSE: indicates that the output is invalid. |
| qlt_length              | Quality inspection output results length.                                 |
| sad_disp_length         | The length of the result output from the rough column parallax (initial resolution).                 |
| init_sad_disp_length    | The initial array difference outputs the result length.                             |
| qlt_phys_addr           | Physical address of the quality inspection output result.                             |
| qlt_virt_addr           | Virtual address of the quality test output result.                             |
| sad_disp_phys_addr      | The rough column parallax (initial resolution) outputs the resulting physical address.             |
| sad_disp_virt_addr      | The virtual address of the result output is the column parallax (initial resolution).             |
| init_sad_disp_phys_addr | The initial array difference outputs the resulting physical address.                         |
| init_sad_disp_virt_addr | The initial array difference outputs the resulting virtual address.                         |

Notes

No

Related data types and interfaces

[k_dpu_chn_lcn_result_t](#3110-k_dpu_chn_lcn_result_t)
[kd_mpi_dpu_get_frame](#2115-kd_mpi_dpu_get_frame)

### 3.2 Long- and short-cycle parameter types {#32-长短周期参数类型}

The module has the following data types:

- [k_dpu_long_parameter_t](#321-k_dpu_long_parameter_t)
- [k_dpu_short_parameter_t](#322-k_dpu_short_parameter_t)

#### 3.2.1 k_dpu_long_parameter_t

Description

dpu Long Cycle Parametric Structure

Definition

```c
typedef struct
{
    /* virtual address */
    float* row_start_p0;            /**<  Rough search: TyTz row deviation compensated starting row sequence number pointer, array maximum length: 1920, value range: 0.0-1920.0, floating point type: 0.02 accuracy */
    float* row_end_p0;              /**<  Rough search: TyTz row deviation compensated end-of-row serial number pointer, maximum array length: 1920, value range: 0.0-1920.0, floating-point type: 0.02 accuracy */
    float* row_start_p1;            /**<  Advanced search: TyTz row deviation compensated starting row serial number pointer, array maximum length: 1920, value range: 0.0-1920.0, floating point type: 0.02 accuracy */
    float* row_end_p1;              /**<  Advanced search: TyTz row deviation compensated end-of-row serial number pointer, maximum array length: 1920, value range: 0.0-1920.0, floating-point type: 0.02 accuracy */
    k_u8 *row_start;                /**<  TyTz line deviation compensated initial row sequence number pointer, maximum array length: 1920, value range: 0-1920, whole type */
    k_u8 *row_end;                  /**<  End-of-row serial number pointer after line deviation compensation TyTz, maximum array length: 1920, value range: 0-1920, whole type */
    float *row_offset;              /**<  Temperature line deviation compensation indicator, maximum array length: 1920, value range: -32.0~32.0, floating point type: 0.02 accuracy */
    float *col_offset;              /**<  Temperature column deviation compensation indicator, maximum array length: 1280, value range: -32.0 to 32.0, floating-point type: 0.02 accuracy */

    k_u8 *row_start_disp;           /**< Parametric alignment calculated with the pointer of the initial row number of each block, maximum array length: 1920, range of values: 0-1920, whole type */
    k_u8 *row_end_disp;             /**< Parametric alignment calculated with a row end sequence pointer for each block, maximum array length: 1920, range: 0-1920, whole type */
    k_u8 *row_start_ir;             /**< In infrared map alignment calculation, starting row sequence pointer for each block, maximum array length: 1920, range: 0-1920, whole type */
    k_u8 *row_end_ir;               /**< In infrared map alignment calculation, row end sequence pointer for each block, maximum array length: 1920, range: 0-1920, whole type */
    float *depth_K;                 /**< K pointer, maximum array length: 1280, value range: 500.0~1500000.0, floating point type: 0.1 accuracy */
    float *align_A;                 /**< Parallax alignment parameter A pointer, maximum array length: 1280, value range: -10.0~10.0, floating-point type: 0.001 accuracy */
    float *align_B;                 /**< Parallax alignment parameter B pointer, maximum array length: 1280, value range: -10.0~10.0, floating-point type: 0.001 accuracy */
    float *align_C;                 /**< C pointer, maximum array length: 1280, value range: -10.0~10.0, floating-point type: 0.001 accuracy */
    float *align_D;                 /**< D pointer, maximum array length: 1280, value range: -10.0~10.0, floating-point type: 0.001 accuracy */
    float *align_E;                 /**< Parabolic alignment parameter E pointer, maximum array length: 1280, value range: -10.0~10.0, floating-point type: 0.001 accuracy */
    float *align_F;                 /**< F pointer, maximum array length: 1280, value range: -10.0~10.0, floating-point type: 0.001 accuracy */
    float *depth_P;                 /**< Depth value calculation parameters P pointer, maximum array length: 1280, value range: 5e-7 ~ 2e-3, floating point type: 1e-8 accuracy */
    k_u16* block_row_start_ir;      /**< Three-image alignment: when infrared image alignment, each subblock starts with a row sequence pointer, maximum array length: 1920, range of values: 0-1920, whole type */
    k_u16* block_row_end_ir;        /**< Three-image alignment: when infrared image alignment, row sequence pointer at the end of each subblock, maximum array length: 1920, range of values: 0-1920, whole type */
    k_u16* block_row_start_disp;    /**< Three-graph alignment: when the parallaxe is aligned, the pointer of the sequence number at the beginning of each subblock, maximum array length: 1920, range of values: 0-1920, whole type */
    k_u16* block_row_end_disp;      /**< Three-graph alignment: when the parallaxe is aligned, a row end sequence pointer for each subblock, maximum array length: 1920, range of values: 0-1920, whole type */
    float mat_R[3];                 /**< Three-figure alignment: infrared camera relative to color camera rotation matrix, 3*1 array, range of values: -1.0~1.0, floating point type: 0.01 accuracy */
    float mat_T[3];                 /**< Three-image alignment: infrared camera relative to color camera shift matrix, 3*1 array, range: -250.0~250.0, floating point type: 0.01 accuracy */

    /* physical address */
    k_u64 row_start_p0_phys;        /**<  Rough search: TyTz row deviation compensated starting row sequence number pointer, array maximum length: 1920, value range: 0.0-1920.0, floating point type: 0.02 accuracy */
    k_u64 row_end_p0_phys;          /**<  Rough search: TyTz row deviation compensated end-of-row serial number pointer, maximum array length: 1920, value range: 0.0-1920.0, floating-point type: 0.02 accuracy */
    k_u64 row_start_p1_phys;        /**<  Advanced search: TyTz row deviation compensated starting row serial number pointer, array maximum length: 1920, value range: 0.0-1920.0, floating point type: 0.02 accuracy */
    k_u64 row_end_p1_phys;          /**<  Advanced search: TyTz row deviation compensated end-of-row serial number pointer, maximum array length: 1920, value range: 0.0-1920.0, floating-point type: 0.02 accuracy */
    k_u64 row_start_phys;           /**<  TyTz line deviation compensated initial row sequence number pointer, maximum array length: 1920, value range: 0-1920, whole type */
    k_u64 row_end_phys;             /**<  End-of-row serial number pointer after line deviation compensation TyTz, maximum array length: 1920, value range: 0-1920, whole type */
    k_u64 row_offset_phys;          /**<  Temperature line deviation compensation indicator, maximum array length: 1920, value range: -32.0~32.0, floating point type: 0.02 accuracy */
    k_u64 col_offset_phys;          /**<  Temperature column deviation compensation indicator, maximum array length: 1280, value range: -32.0 to 32.0, floating-point type: 0.02 accuracy */

    k_u64 row_start_disp_phys;      /**< Parametric alignment calculated with the pointer of the initial row number of each block, maximum array length: 1920, range of values: 0-1920, whole type */
    k_u64 row_end_disp_phys;        /**< Parametric alignment calculated with a row end sequence pointer for each block, maximum array length: 1920, range: 0-1920, whole type */
    k_u64 row_start_ir_phys;        /**< In infrared map alignment calculation, starting row sequence pointer for each block, maximum array length: 1920, range: 0-1920, whole type */
    k_u64 row_end_ir_phys;          /**< In infrared map alignment calculation, row end sequence pointer for each block, maximum array length: 1920, range: 0-1920, whole type */
    k_u64 depth_K_phys;             /**< K pointer, maximum array length: 1280, value range: 500.0~1500000.0, floating point type: 0.1 accuracy */
    k_u64 align_A_phys;             /**< Parallax alignment parameter A pointer, maximum array length: 1280, value range: -10.0~10.0, floating-point type: 0.001 accuracy */
    k_u64 align_B_phys;             /**< Parallax alignment parameter B pointer, maximum array length: 1280, value range: -10.0~10.0, floating-point type: 0.001 accuracy */
    k_u64 align_C_phys;             /**< C pointer, maximum array length: 1280, value range: -10.0~10.0, floating-point type: 0.001 accuracy */
    k_u64 align_D_phys;             /**< D pointer, maximum array length: 1280, value range: -10.0~10.0, floating-point type: 0.001 accuracy */
    k_u64 align_E_phys;             /**< Parabolic alignment parameter E pointer, maximum array length: 1280, value range: -10.0~10.0, floating-point type: 0.001 accuracy */
    k_u64 align_F_phys;             /**< F pointer, maximum array length: 1280, value range: -10.0~10.0, floating-point type: 0.001 accuracy */
    k_u64 depth_P_phys;             /**< Depth value calculation parameters P pointer, maximum array length: 1280, value range: 5e-7 ~ 2e-3, floating point type: 1e-8 accuracy */
    k_u64 block_row_start_ir_phys;  /**< Three-image alignment: when infrared image alignment, each subblock starts with a row sequence pointer, maximum array length: 1920, range of values: 0-1920, whole type */
    k_u64 block_row_end_ir_phys;    /**< Three-image alignment: when infrared image alignment, row sequence pointer at the end of each subblock, maximum array length: 1920, range of values: 0-1920, whole type */
    k_u64 block_row_start_disp_phys;/**< Three-graph alignment: when the parallaxe is aligned, the pointer of the sequence number at the beginning of each subblock, maximum array length: 1920, range of values: 0-1920, whole type */
    k_u64 block_row_end_disp_phys;  /**< Three-graph alignment: when the parallaxe is aligned, a row end sequence pointer for each subblock, maximum array length: 1920, range of values: 0-1920, whole type */
    k_u64 mat_R_phys;               /**< Three-figure alignment: infrared camera relative to color camera rotation matrix, 3*1 array, range of values: -1.0~1.0, floating point type: 0.01 accuracy */
    k_u64 mat_T_phys;               /**< Three-image alignment: infrared camera relative to color camera shift matrix, 3*1 array, range: -250.0~250.0, floating point type: 0.01 accuracy */
} k_dpu_long_parameter_t;
```

Notes

- When the user needs to change the value in the long cycle parameter, the virtual address member variable should be used.

Related data types and interfaces

[k_dpu_dev_param_t](#312-k_dpu_dev_param_t)
[kd_mpi_dpu_parse_file](#213-kd_mpi_dpu_parse_file)
[kd_mpi_dpu_set_dev_attr](#214-kd_mpi_dpu_set_dev_attr)

#### 3.2.2 k_dpu_short_parameter_t

Description

dpu Short-cycle parameter structure

Definition

There are too many short-period parameter members not shown here, see the structure k_dpu_short_parameter_t in k_dpu_comm.h in the K230_SDK.

Notes

No

Related data types and interfaces

[k_dpu_dev_param_t](#312-k_dpu_dev_param_t)
[kd_mpi_dpu_set_dev_attr](#214-kd_mpi_dpu_set_dev_attr)
[kd_mpi_dpu_get_dev_attr](#215-kd_mpi_dpu_get_dev_attr)

## 4. Error code {#4-错误码}

### 4.1 dpu error code {#41-dpu-错误码}

Table 41

| Error code    | Macro definition                  | Description                         |
|-------------|-------------------------|------------------------------|
| 0xa00118001 | K_ERR_DPU_INVALID_DEVID | Invalid device number                 |
| 0xa00118002 | K_ERR_DPU_INVALID_CHNID | Invalid channel number                 |
| 0xa00118003 | K_ERR_DPU_ILLEGAL_PARAM | Parameter error                     |
| 0xa00118004 | K_ERR_DPU_EXIST         | DPU device already exists             |
| 0xa00118005 | K_ERR_DPU_UNEXIST       | DPU device does not exist               |
| 0xa00118006 | K_ERR_DPU_NULL_PTR      | Empty pointer error                   |
| 0xa00118007 | K_ERR_DPU_NOT_CONFIG    | DPU not yet configured                 |
| 0xa00118008 | K_ERR_DPU_NOT_SUPPORT   | Not supported features                 |
| 0xa00118009 | K_ERR_DPU_NOT_PERM      | Operation not allowed                   |
| 0xa0011800c | K_ERR_DPU_NOMEM         | Memory allocation failure, such as system memory shortage |
| 0xa0011800d | K_ERR_DPU_NOBUF         | BUFF insufficient                    |
| 0xa0011800e | K_ERR_DPU_BUF_EMPTY     | BUFF is empty                    |
| 0xa0011800f | K_ERR_DPU_BUF_FULL      | BUFF is full                    |
| 0xa00118010 | K_ERR_DPU_NOTREADY      | Equipment not ready                   |
| 0xa00118011 | K_ERR_DPU_BADADDR       | Incorrect address                   |
| 0xa00118012 | K_ERR_DPU_BUSY          | DPU Location and Busy Status               |

## 5. Debugging information {#5-调试信息}

### 5.1. Overview {#51-概述}

Debugging information is used in the proc file system, which reflects the current operational status of the system in real time and records information that can be used for problem identification and analysis

index of documents

/proc/

List of documents

| File name  | Description                        |
|-----------|-----------------------------|
| umap/dpu  | Logging some information about the current dpu module |

### 5.2 Debugging information {#52-调试信息}

Debugging Information

```shell
----------------------DPU Device Information----------------------
--------------------Pathway Switch Information--------------------
downScale: false align: false
align_ir: false align_rgbCoord: false
depthout: false denoise: false
median_p0: false median_denoise: false
median_post: false median_ir: false
check: false

----------------------Image Size Information----------------------
width_speckle: 0 height_speckle: 0
width_color: 0 height_color: 0
width_output: 0 height_output: 0

---------------------Result Length Information--------------------
sad_disp_x: 0 init_sad_disp_xy: 0
quanlity_check: 0 ir: 0
disp/depth: 0

----------------------------Frame Count---------------------------
from open to close, dpu has send 0 frames
```

Information about the route selection

| Parameters           | **Description**                              |
|----------------|---------------------------------------|
| downScale      | Whether rough searches reduce resolution                    |
| align          | The three of us                          |
| align_ir       | Whether the infrared map is aligned                        |
| align_rgbCoord | Whether the parametric value is aligned to the color chart coordinate system        |
| depthout       | Whether to output depth map                        |
| denoise        | Whether the parallax is denoise                        |
| median_p0      | Whether to search for rough value filter                    |
| median_denoise | Whether the internal middle value filter is parallactic or noise-detected              |
| median_post    | Whether the value filter in the parametric diagram is post-processed/tri-aligned |
| median_ir      | The three-figure alignment of the infrared filter values            |
| check          | Whether object scatter map quality inspection and initial search      |

Image Size Information

| Parameters           | **Description**                           |
|----------------|------------------------------------|
| width_speckle  | Pixels of raw scatter/infrared image width        |
| height_speckle | Pixels of original scatter/infrared image height        |
| width_color    | Number of pixels in the original color graphic width               |
| height_color   | Number of pixels in original color chart height               |
| width_output   | Output parallactic chart/depth chart/infrared chart width pixels |
| height_output  | Output parallax/depth/infrared height pixels |

The result is the following:

| Parameters             | **Description**                         |
|------------------|----------------------------------|
| sad_disp_x       | Length of the resulting rough column parallax (initial resolution) |
| init_sad_disp_xy | Initial array parallax output result length         |
| quanlity_check   | Length of quality test results                 |
| ir               | Infrared chart result length                   |
| disp/depth       | Parabolic chart/depth chart result length            |

The survey information is needed to be viewed during the dpu run, and after the dpu ends, all current information is reset to zero.

## 6. demo description {#6-demo-描述}

### 6.1 dpu demo {#61-dpu-demo-简介}

dpu demo implements both binding and non-binding modes. Type / in mshbin/sample_dpu.elf Executes in unbound mode, finishes after 10 frames; type / in mshbin/sample_dpu.elf BOUND executes the binding mode, with vvi as the simulated parent continuously inputting data to dpu, and dpu displaying information after the calculation is complete.

### 6.2 Feature description {#62-feature-说明}

Demo includes initializing and removing dpu, parsing parameters from configuration files, configuring device properties, configuring channel properties, starting and pausing devices, starting and pausing channels, input and output data, pipeline bindings, and other functions.

#### 6.2.1 Non-binding mode {#621-非绑定模式}

Initialization of dpu device is completed by calling the API, parsing parameters from the configuration file, configuring device properties according to the parsing parameters, calling the API to set reference map and template map, starting dpu device, configuring scatter map and infrared channel properties, starting channel, looping ten frames and stopping after matching results, stopping channel, stopping device, and deleting device.

#### 6.2.2 Binding mode {#622-绑定模式}

Initialize the dpu device by calling the API, parse parameters from the configuration file, bind vvi and dpu channels, configure device properties based on the parsed parameters, call the API to set reference maps and template maps, start the dpu device, configure scatter and infrared channel properties, start the dpu channel, start the vvi channel, and vvi as an analog parent data input data to the dpu. User input e stops the channel and device afterwards.

#### 6.2.3 Compilation and implementation {#623-编译和执行}

For compilation and execution, refer to the K230 SDK Demo User Guide.
