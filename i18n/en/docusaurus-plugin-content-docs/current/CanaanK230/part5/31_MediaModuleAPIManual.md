---
sidebar_position: 31
---
# 3.8 Media API

## Introduction {#前言}

### Overview {#概述}

This document mainly describes the K230 CanMV platform media module API usage instructions and application examples.

### Audience {#读者对象}

This guide is intended for:

- Technical support engineers
- Software developers

### Abbreviations {#缩略词定义}

| Abbreviations | Description |
| ---- | ---- |
|      |      |

### Revision history {#修订记录}

| Document version number | Note on amendment | Modifiers | Date       |
| ---------- | -------- | ------ | ---------- |
| V1.0       | First edition     | Wang Chenggen | 2023-09-25 |
| V2.0       | Rebuild API  | xel    | 2024-06-11 |

## 1. Overview {#1-概述}

 The K230 CanMV platform media module is a software abstraction module, mainly for the encapsulation of the K230 CanMV platform media data link and media buffer related operations.

## 2. API Description {#2-api描述}

The K230 CanMV platform media module provides the MediaManager static class, which provides the methods described in the following sections.

### 2.1 init

Description

Users [Configuration](https://www.kendryte.com/k230_canmv/main/zh/api/mpp/K230_CanMV_Media模块API手册.html#config) Completed `buffer` After that, call `init` Initialization, must be called at the end

Syntax

```
MediaManager.init()
```



Parameters

| Parameter name | Description | Input/output |
| -------- | ---- | --------- |
| No       |      |           |

Return value

| Return value | Description |
| ------ | ---- |
| No     |      |

Notes

Example

No

Related topics

No

### 2.2 deinit

Description

Destruction of all applications `buffer`

Syntax

```
MediaManager.deinit()
```



Parameters

| Parameter name | Description | Input/output |
| -------- | ---- | --------- |
| No       |      |           |

Return value

| Return value | Description |
| ------ | ---- |
| No     |      |

Notes

Example

No

Related topics

No

### 2.3 _config

Description

Configuring Media Buffer

Syntax

```
MediaManager._config(config)
```



Parameters

| Parameter name | Description               | Input/output |
| -------- | ------------------ | --------- |
| config   | Media Buffer Configuration Parameters | Input      |

Return value

| Return value | Description                 |
| ------ | -------------------- |
| 0      | Success.               |
| Nonzero   | Failed with value &#91;error code&#93; |

This method is only available for internal use when installing the module interface of the media submodules (e.g. camera, video encoder, etc.) of the K230 CanMV platform.

Example

No

Related topics

No

### 2.4 link

Description

Connection for different module channels, data flows automatically without manual user action

```
Display`可使用`bind_layer`自动创建`link
```

Syntax

```
MediaManager.link(src=(mod,dev,chn), dst = (mod,dev,chn))
```



Parameters

| Parameter name | Description | Input/output |
| -------- | ---- | --------- |
| No       |      |           |

Return value

| Return value                  | Description |
| ----------------------- | ---- |
| `MediaManager.linker` Class |      |

This method is only available for internal use when installing the module interface of the media submodules (e.g. camera, video encoder, etc.) of the K230 CanMV platform.

Example

No

Related topics

No

### 2.5 Buffer management {#25-buffer-管理}

#### 2.5.1 get

Description

Users in [_config](https://www.kendryte.com/k230_canmv/main/zh/api/mpp/K230_CanMV_Media模块API手册.html#config) After that, it may be adopted `MediaManager.Buffer.get` Acquisition `buffer`

**Must be in [init](https://www.kendryte.com/k230_canmv/main/zh/api/mpp/K230_CanMV_Media模块API手册.html#init) Execution is required to obtain**

Syntax

```
MediaManager.Buffer.get(size)
```



Parameters

| Parameter name | Description                                              | Input/output |
| -------- | ------------------------------------------------- | --------- |
| size     | Want to get `buffer` Size, not exceeding `_config` Configured in | Input      |

Return value

| Return value                   | Description |
| ------------------------ | ---- |
| `MediaManager.Buffer` Class | Success |

Example

No

Related topics

No

#### 2.5.2 Freeing up memory {#252-释放内存}

Description

User manually releases acquired `buffer`

Syntax

```
buffer.__del__()
```



Parameters

| Parameter name | Description | Input/output |
| -------- | ---- | --------- |
| No       |      |           |

Return value

| Return value | Description |
| ------ | ---- |
| No     |      |

Example

No

Related topics

No

## 3. Data structure description {#3-数据结构描述}

The Meida module for the K230 CanMV platform contains the data definitions described below.

### 3.1 Media module ID {#31-媒体模块id}

Description

The K230 CanMV platform currently defines the individual media module IDs, which users need to set when creating media links.

Definition

```
# K230 CanMV meida module define
AUDIO_IN_MOD_ID = K_ID_AI          # audio in device module
AUDIO_OUT_MOD_ID = K_ID_AO         # audio out device module
AUDIO_ENCODE_MOD_ID = K_ID_AENC    # audio encode device module
AUDIO_DECODE_MOD_ID = K_ID_ADEC    # audio decode device module
CAMERA_MOD_ID = K_ID_VI            # camera cdevice module
DISPLAY_MOD_ID = K_ID_VO           # display device module
DMA_MOD_ID = K_ID_DMA              # DMA device module
DPU_MOD_ID = K_ID_DPU              # DPU device module
VIDEO_ENCODE_MOD_ID = K_ID_VENC    # video encode device module
VIDEO_DECODE_MOD_ID = K_ID_VDEC    # video decode device module
```



Notes

No

Related data types and interfaces

### 3.2 Media device ID {#32-媒体设备id}

Description

The K230 CanMV platform currently defines each media device ID, and users need to set the corresponding device ID when creating media links.

Definition

```
# audio device id definition
# TODO

# camera device id definition
CAM_DEV_ID_0 = VICAP_DEV_ID_0
CAM_DEV_ID_1 = VICAP_DEV_ID_1
CAM_DEV_ID_2 = VICAP_DEV_ID_2
CAM_DEV_ID_MAX = VICAP_DEV_ID_MAX

# display device id definition
DISPLAY_DEV_ID = K_VO_DISPLAY_DEV_ID

# DMA device id definition
# TODO

# DPU device id definition
# TODO

# video encode device id definition
# TODO

# video decode device id definition
# TODO
```



Notes

No

Related data types and interfaces

### 3.3 Media device channel ID {#33-媒体设备通道id}

Description

The K230 CanMV platform currently defines each media device channel ID, and users must set the corresponding device channel ID when creating media links.

Definition

```
# audio channel id definition
# TODO

# camera channel id definition
CAM_CHN_ID_0 = VICAP_CHN_ID_0
CAM_CHN_ID_1 = VICAP_CHN_ID_1
CAM_CHN_ID_2 = VICAP_CHN_ID_2
CAM_CHN_ID_MAX = VICAP_CHN_ID_MAX

# display channel id definition
DISPLAY_CHN_ID_0 = K_VO_DISPLAY_CHN_ID0
DISPLAY_CHN_ID_1 = K_VO_DISPLAY_CHN_ID1
DISPLAY_CHN_ID_2 = K_VO_DISPLAY_CHN_ID2
DISPLAY_CHN_ID_3 = K_VO_DISPLAY_CHN_ID3
DISPLAY_CHN_ID_4 = K_VO_DISPLAY_CHN_ID4
DISPLAY_CHN_ID_5 = K_VO_DISPLAY_CHN_ID5
DISPLAY_CHN_ID_6 = K_VO_DISPLAY_CHN_ID6

# DMA channel id definition
# TODO

# DPU channel id definition
# TODO

# video encode channel id definition
# TODO

# video decode channel id definition
# TODO
```



Notes

No

Related data types and interfaces

No

## 4. Model procedures {#4-示例程序}

### Routine {#例程}

```
from media.media import *

config = k_vb_config()
config.max_pool_cnt = 1
config.comm_pool[0].blk_size = 1024
config.comm_pool[0].blk_cnt = 1
config.comm_pool[0].mode = VB_REMAP_MODE_NOCACHE

ret = MediaManager._config(config)
if not ret:
    raise RuntimeError(f"configure buffer failed.")

MediaManager.init()

buffer = MediaManager.Buffer.get(1024)

print(buffer)

buffer.__del__()

MediaManager.deinit()

'''
buffer pool :  1
MediaManager.Buffer: handle 0, size 1024, poolId 0, phyAddr 268439552, virtAddr 100424000
'''
```