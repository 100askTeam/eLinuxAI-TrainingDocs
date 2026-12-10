---
sidebar_position: 2
---

# K230 system control MAPI

## 1. Overview {#1-概述}

### 1.1. Overview {#11-概述}

The system control module resets and initializes K230 hardware, establishes communication between the MPP (Media Process Platform) cores, and initializes or shuts down multimedia memory management.

### 1.2 Functional description {#12-功能描述}

Applications on either K230 core can call the same MAPI functions across operating systems.

For specifics on binding and memory management in MAPI, refer to the K230 System Control API Reference V1.0 document.

## 2. API reference {#2-api参考}

The function module provides the following APIs:

- [1. Overview](#1-概述)
  - [1.1. Overview](#11-概述)
  - [1.2 Functional description](#12-功能描述)
- [2. API reference](#2-api参考)
  - [2.1 kd\_mapi\_sys\_init](#21-kd_mapi_sys_init)
  - [2.2 kd\_mapi\_sys\_deinit](#22-kd_mapi_sys_deinit)
  - [2.3 kd\_mapi\_media\_init](#23-kd_mapi_media_init)
  - [2.4 kd\_mapi\_media\_deinit](#24-kd_mapi_media_deinit)
  - [2.5 kd\_mapi\_alloc\_buffer](#25-kd_mapi_alloc_buffer)
  - [2.6 kd\_mapi\_free\_buffer](#26-kd_mapi_free_buffer)
  - [2.7 kd\_mapi\_sys\_get\_vb\_block](#27-kd_mapi_sys_get_vb_block)
  - [2.8 kd\_mapi\_sys\_release\_vb\_block](#28-kd_mapi_sys_release_vb_block)
- [3. Data types](#3-数据类型)
  - [3.1 k\_mapi\_mod\_id\_e](#31-k_mapi_mod_id_e)
  - [3.2 k\_mapi\_media\_config\_t](#32-k_mapi_media_config_t)
  - [3.3 k\_mapi\_media\_attr\_t](#33-k_mapi_media_attr_t)
- [4. Error code](#4-错误码)

### 2.1 kd_mapi_sys_init

Description

Initializing system resources, establishing a pipeline for message communication between two kernels. To establish a bi-kernel connection, services running on each operating system need to call this interface during initialization to establish a connection before inter-kernel communication can take place.

Syntax

k_s32 kd_mapi_sys_init(void );

Parameters

No

Return value

| **Return value** | **Description**                            |
|--------|---------------------------------|
| 0      | Success                            |
| Nonzero    | Failure. See [Error code](#4-错误码) |

Chip-specific differences

None.

Requirements

- Header files: mapi_sys_api.h
- Library: libmapi.a

Notes

This function must be called before calling kd_mapi_media_init

Example

No

Related topics

No

### 2.2 kd_mapi_sys_deinit

Description

Deinitialization of system resources, disconnecting the message communication pipeline between the two kernels.

Syntax

k_s32 kd_mapi_sys_deinit(void );

Parameters

No

Return value

| **Return value** | **Description**                            |
|--------|---------------------------------|
| 0      | Success                            |
| Nonzero    | Failure. See [Error code](#4-错误码) |

Chip-specific differences

None.

Requirements

- Header files: mapi_sys_api.h
- Library: libmapi.a

Notes

When kd_mapi_sys_init is not called, the call to this mapi returns success.

Example

No

Related topics

No

### 2.3 kd_mapi_media_init

Description

Initialize multimedia related resources. Mainly configure the number and size of vb

Syntax

k_s32 kd_mapi_media_init(const [k_mapi_media_attr_t](#33-k_mapi_media_attr_t) *media_attr);

Parameters

| **Parameter name**   | **Description**         | **Input/output** |
|------------|--------------|-----------|
| media_attr | Media Property Index | Input      |

Return value

| **Return value** | **Description**                            |
|--------|---------------------------------|
| 0      | Success                            |
| Nonzero    | Failure. See [Error code](#4-错误码) |

Chip-specific differences

None.

Requirements

- Header files: mapi_sys_api.h
- Library: libmapi.a

Notes

No

Example

No

Related topics

No

### 2.4 kd_mapi_media_deinit

Description

Deinitialize multimedia-related resources.

Syntax

k_s32 kd_mapi_media_deinit(void);

Parameters

No

Return value

| **Return value** | **Description**                            |
|--------|---------------------------------|
| 0      | Success                            |
| Nonzero    | Failure. See [Error code](#4-错误码) |

Chip-specific differences

None.

Requirements

- Header files: mapi_sys_api.h
- Library: libmapi.a

Notes

No

Example

No

Related topics

No

### 2.5 kd_mapi_alloc_buffer

Description

Allocating memory for MMZ in user state (with cache)

Syntax

k_s32 kd_mapi_alloc_buffer(k_u64 *phys_addr, void **virt_addr, k_u32 len, const k_char \*name);

Parameters

| **Parameter name**  | **Description**             | **Input/output** |
|-----------|------------------|-----------|
| phys_addr | Physical address of the buffer | Output      |
| virt_addr | Virtual Address of the buffer | Output      |
| len       | The length of the buffer     | Input      |
| name      | Name of the buffer     | Input      |

Return value

| **Return value** | **Description**                            |
|--------|---------------------------------|
| 0      | Success                            |
| Nonzero    | Failure. See [Error code](#4-错误码) |

Chip-specific differences

None.

Requirements

- Header files: mapi_sys_api.h
- Library: libmapi.a

Notes

- Virtual address and physical address of the buffer have been mapped
- After allocating memory, run msh on the big core end by using cat /proc/umap/media-mem Check if the buffer is allocated successfully.

Example

No

Related topics

No

### 2.6 kd_mapi_free_buffer

Description

Frees up memory in the MMZ in user mode.

Syntax

k_s32 kd_mapi_free_buffer(k_u64 phys_addr, void *virt_addr, k_u32 len);

Parameters

| **Parameter name**  | **Description**             | **Input/output** |
|-----------|------------------|-----------|
| phys_addr | Physical address of the buffer | Input      |
| virt_addr | Virtual Address of the buffer | Input      |
| len       | The length of the buffer     | Input      |

Return value

| **Return value** | **Description**                            |
|--------|---------------------------------|
| 0      | Success                            |
| Nonzero    | Failure. See [Error code](#4-错误码) |

Chip-specific differences

None.

Requirements

- Header files: mapi_sys_api.h
- Library: libmapi.a

Notes

After freeing up memory, run msh on the big core end via cat /proc/umap/media-mem Check if the buffer has been released successfully.

Example

No

Related topics

No

### 2.7 kd_mapi_sys_get_vb_block

Description

Gets a cache block in user state.

Syntax

k_s32 kd_mapi_sys_get_vb_block(k_u32 \*pool_id, k_u64 \*phys_addr, k_u64 blk_size, const char\* mmz_name);

Parameters

| **Parameter name**  | **Description**                   | **Input/output** |
|-----------|------------------------|-----------|
| pool_id   | The cache pool ID of the cache block | Output      |
| phys_addr | Physical address of cache block       | Output      |
| blk_size  | The size of the cache block           | Input      |
| mmz_name  | The name of the cache pool ddr  | Input      |

Return value

| **Return value** | **Description**                            |
|--------|---------------------------------|
| 0      | Success                            |
| Nonzero    | Failure. See [Error code](#4-错误码) |

Chip-specific differences

None.

Requirements

- Header files: mapi_sys_api.h
- Library: libmapi.a

Notes

- If the user needs to get a cache block of a specified size from any public cache pool, set the second parameter blk_size to the required cache block size and specify the public cache pool on which DDR to get the cache block from. If there is no public cache pool on the specified DDR, then the cache block will not be obtained. If mmz_name is NULL, it means that the cache block is obtained from a public cache pool on an unnamed DDR.
- When media is initialized, if VB creates a cache pool in an unnamed DDR, it will get a cache block of the specified size from any public cache pool, mmz_name set to NULL

Example

No

Related topics

No

### 2.8 kd_mapi_sys_release_vb_block

Description

Releases a cache block in user state.

Syntax

k_s32 kd_mapi_sys_release_vb_block(k_u64 phys_addr, k_u64 blk_size);

Parameters

| **Parameter name**  | **Description**             | **Input/output** |
|-----------|------------------|-----------|
| phys_addr | Physical address of cache block | Output      |
| blk_size  | The size of the cache block     | Input      |

Return value

| **Return value** | **Description**                            |
|--------|---------------------------------|
| 0      | Success                            |
| Nonzero    | Failure. See [Error code](#4-错误码) |

Chip-specific differences

None.

Requirements

- Header files: mapi_sys_api.h
- Library: libmapi.a

Notes

When the cache blocks are used, this interface should be called to release the cache blocks.

Example

No

Related topics

No

## 3. Data types {#3-数据类型}

### 3.1 k_mapi_mod_id_e

Description

Define MAPI module ID

Definition

```C

typedef enum

{

K_MAPI_MOD_SYS = 0,

K_MAPI_MOD_VI,

K_MAPI_MOD_VPROC,

K_MAPI_MOD_VENC,

K_MAPI_MOD_VDEC,

K_MAPI_MOD_VREC,

K_MAPI_MOD_VO,

K_MAPI_MOD_AI,

K_MAPI_MOD_AENC,

K_MAPI_MOD_ADEC,

K_MAPI_MOD_AREC,

K_MAPI_MOD_AO,

K_MAPI_MOD_VVI,

K_MAPI_MOD_VVO,

K_MAPI_MOD_DPU,

K_MAPI_MOD_VICAP,

K_MAPI_MOD_SENSOR,

K_MAPI_MOD_ISP,

K_MAPI_MOD_BUTT,

} k_mapi_mod_id_e;
```

Members

No

Notes

No

Related data types and interfaces

No

### 3.2 k_mapi_media_config_t

Description

Define Media Configuration Property Structure

Definition

```C

typedef struct {

k_vb_supplement_config vb_supp;

k_vb_config vb_config;

} k_mapi_media_config_t;
```

Members

| **Member name** | **Description**                                            |
|--------------|-----------------------------------------------------|
| vb_supp      | VB Additional Information Structure, see K230 System Control API Reference    |
| vb_config    | Video cache pool property structure, see K230 System Control API Reference |

Notes

No

Related data types and interfaces

No

### 3.3 k_mapi_media_attr_t

Description

Define the media initialization attribute structure

Definition

```C

typedef struct {

k_mapi_media_config_t media_config;

} k_mapi_media_attr_t;
```

Members

| **Member name** | **Description**           |
|--------------|--------------------|
| media_config | Media Configuration Attribute Structure |

Notes

No

Related data types and interfaces

No

## 4. Error code {#4-错误码}

Table 41

| Error code   | Macro definition                       | **Description**                         |
|------------|------------------------------|------------------------------|
| 0xb0008003 | K_MAPI_ERR_SYS_ILLEGAL_PARAM | Parameter error                     |
| 0xb0008006 | K_MAPI_ERR_SYS_NULL_PTR      | Empty pointer error                   |
| 0xb0008009 | K_MAPI_ERR_SYS_NOT_PERM      | Operation not allowed                   |
| 0xb0008010 | K_MAPI_ERR_SYS_NOTREADY      | Equipment not ready                   |
| 0xb0008012 | K_MAPI_ERR_SYS_BUSY          | System busy                       |
| 0xb000800c | K_MAPI_ERR_SYS_NOMEM         | Memory allocation failure, such as system memory shortage |
