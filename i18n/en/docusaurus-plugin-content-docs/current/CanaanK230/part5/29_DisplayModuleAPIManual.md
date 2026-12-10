---
sidebar_position: 29
---
# 3.2 Display API

## Introduction {#前言}

### Overview {#概述}

This document describes the CanMV Display module, which guides developers on how to call the MicroPython API to implement image display functionality.

### Audience {#读者对象}

This guide is intended for:

- Technical support engineers
- Software developers

### Abbreviations {#缩略词定义}

| Abbreviations | Description                     |
| ---- | ------------------------ |
| VO   | Video Output             |
| DSI  | Display Serial Interface |

### Revision history {#修订记录}

| Document version number | Note on amendment | Modifiers | Date       |
| ---------- | -------- | ------ | ---------- |
| V1.0       | First edition     | Monarchy   | 2023-09-15 |
| V2.0       | Rebuild API  | xel    | 2024-06-11 |

## 1. Overview {#1-概述}

**`该模块在固件版本V0.6之后有较大改变，若使用V0.6之前固件请参考旧版本的文档`**

This document describes the CanMV Display module, which guides developers on how to call the Micro Python API to implement image display functionality.

## 2. API Description {#2-api描述}

### 2.1 init

Description

Initialization of the entire display circuit, including VO module, DSI module,LCD/HDMI

**`必须在MediaManager.init()之前调用`**

Syntax

```
def init(type = None, width = None, height = None, osd_num = 1, to_ide = False, fps = None)
```



Parameters

| Parameter name | Description                                                         | Input/output | Description                 |
| -------- | ------------------------------------------------------------ | --------- | -------------------- |
| type     | [Display device type](https://www.kendryte.com/k230_canmv/main/zh/api/mpp/K230_CanMV_Display模块API手册.html#type) | Input      | Required                 |
| width    | Resolution width                                                   | Input      | Based on default value `type` Decision |
| height   | Resolution height                                                   | Input      | Based on default value `type` Decision |
| osd_num  | in [show_image](https://www.kendryte.com/k230_canmv/main/zh/api/mpp/K230_CanMV_Display模块API手册.html#show-image) Number of layers supported | Input      | The larger the memory is used     |
| to_ide   | Whether to transfer screen display to IDE display                                  | Input      | On uses more memory   |
| fps      | Display frame rate                                                     | Input      | Support only `VIRT` Type     |

Return value

| Return value | Description |
| ------ | ---- |
| No     |      |

Notes

No

Example

No

Related topics

No

### 2.2 show_image

Description

Displaying images on the screen

Syntax

```
def show_image(img, x = 0, y = 0, layer = None, alpha = 255, flag = 0)
```



Parameters

| Parameter name | Description                                                         | Input/output | Description                                                         |
| -------- | ------------------------------------------------------------ | --------- | ------------------------------------------------------------ |
| img      | Images displayed                                                   | Input      |                                                              |
| x        | x value of the initial coordinate                                                | Input      |                                                              |
| y        | y value of the initial coordinate                                                | Input      |                                                              |
| layer    | Shown to [Designated layer](https://www.kendryte.com/k230_canmv/main/zh/api/mpp/K230_CanMV_Display模块API手册.html#layer) | Input      | Support only `OSD` Layers If you need multiple layers, please set [init](https://www.kendryte.com/k230_canmv/main/zh/api/mpp/K230_CanMV_Display模块API手册.html#init) In the parameters `osd_num` |
| alpha    | Layer Blend Alpha                                                | Input      |                                                              |
| flag     | Display [Sign](https://www.kendryte.com/k230_canmv/main/zh/api/mpp/K230_CanMV_Display模块API手册.html#flag) | Input      |                                                              |

Return value

| Return value | Description |
| ------ | ---- |
| No     |      |

Notes

No

Example

No

Related topics

No

### 2.3 deinit

Description

The deinit method shuts down the entire Display path, including the VO module, DSI module, and the display.LCD/HDMI

**`必须在MediaManager.deinit()之前调用`** **`必须在sensor.stop()之后调用`**

Syntax

```
def deinit()
```



Return value

| Return value | Description |
| ------ | ---- |
| No     |      |

Notes

No

Example

No

Related topics

No

### 2.4 bind_layer

Description

Binding `sensor` or `vdec` Module output to screen display Continuous display of images on the screen without manual user intervention

**`必须在init之前调用`**

Syntax

```
def bind_layer(src=(mod, dev, layer), dstlayer, rect = (x, y, w, h), pix_format, alpha, flag)
```



Parameters

| Parameter name   | Description                                                         | Input/output | Description                           |
| ---------- | ------------------------------------------------------------ | --------- | ------------------------------ |
| src        | `sensor` or `vdec` Output information                                    | Input      | Passable `sensor.bind_info()` Acquisition |
| dstlayer   | Linked to Display [Display layer](https://www.kendryte.com/k230_canmv/main/zh/api/mpp/K230_CanMV_Display模块API手册.html#layer) | Input      | Can be bound to `video` or `osd` Layer       |
| rect       | Display Area                                                     | Input      | Passable `sensor.bind_info()` Acquisition |
| pix_format | Image pixel format                                                 | Input      | Passable `sensor.bind_info()` Acquisition |
| alpha      | Layer Blend Alpha                                                | Input      |                                |
| flag       | Display [Sign](https://www.kendryte.com/k230_canmv/main/zh/api/mpp/K230_CanMV_Display模块API手册.html#flag) | Input      | `LAYER_VIDEO1` No support           |

Return value

| Return value | Description |
| ------ | ---- |
| No     |      |

Notes

No

Example

No

Related topics

No

## 3. Data structure description {#3-数据结构描述}

### 3.1 type

| Type   | Resolution (width x height @ fps) | Notes                                                         |
| ------ | ----------------------------- | ------------------------------------------------------------ |
| LT9611 | 1920x1080@30                  | *Default value*                                                     |
|        | 1280x720@30                   |                                                              |
|        | 640x480@60                    |                                                              |
| HX8377 | 1080x1920@30                  | *Default value*                                                     |
| ST7701 | 800x480@30                    | *Default value* Can be set to portrait 480x800                                 |
|        | 854x480@30                    | Can be set to portrait 480x854                                          |
| VIRT   | 640x480@90                    | *Default value*                                                     |
|        |                               | `IDE` Debugging only, no display of content on external screen User can customize resolution (64x64)-(4096x4096) and frame rate (1-200) |

### 3.2 layer

| Display layer       | Description | Notes                                                         |
| ------------ | ---- | ------------------------------------------------------------ |
| LAYER_VIDEO1 |      | Only [bind_layer](https://www.kendryte.com/k230_canmv/main/zh/api/mpp/K230_CanMV_Display模块API手册.html#bind-layer) Available |
| LAYER_VIDEO2 |      | Only [bind_layer](https://www.kendryte.com/k230_canmv/main/zh/api/mpp/K230_CanMV_Display模块API手册.html#bind-layer) Available |
| LAYER_OSD0   |      | Support [show_image](https://www.kendryte.com/k230_canmv/main/zh/api/mpp/K230_CanMV_Display模块API手册.html#show-image) and [bind_layer](https://www.kendryte.com/k230_canmv/main/zh/api/mpp/K230_CanMV_Display模块API手册.html#bind-layer) Use |
| LAYER_OSD1   |      | Support [show_image](https://www.kendryte.com/k230_canmv/main/zh/api/mpp/K230_CanMV_Display模块API手册.html#show-image) and [bind_layer](https://www.kendryte.com/k230_canmv/main/zh/api/mpp/K230_CanMV_Display模块API手册.html#bind-layer) Use |
| LAYER_OSD2   |      | Support [show_image](https://www.kendryte.com/k230_canmv/main/zh/api/mpp/K230_CanMV_Display模块API手册.html#show-image) and [bind_layer](https://www.kendryte.com/k230_canmv/main/zh/api/mpp/K230_CanMV_Display模块API手册.html#bind-layer) Use |
| LAYER_OSD3   |      | Support [show_image](https://www.kendryte.com/k230_canmv/main/zh/api/mpp/K230_CanMV_Display模块API手册.html#show-image) and [bind_layer](https://www.kendryte.com/k230_canmv/main/zh/api/mpp/K230_CanMV_Display模块API手册.html#bind-layer) Use |

### 3.3 flag

| Sign              | Description           | Notes |
| ----------------- | -------------- | ---- |
| FLAG_ROTATION_0   | Rotation `0` Degree      |      |
| FLAG_ROTATION_90  | Rotation `90` Degree     |      |
| FLAG_ROTATION_180 | Rotation `180` Degree    |      |
| FLAG_ROTATION_270 | Rotation `270` Degree    |      |
| FLAG_MIRROR_NONE  | Non-image         |      |
| FLAG_MIRROR_HOR   | Horizontal image       |      |
| FLAG_MIRROR_VER   | Vertical image       |      |
| FLAG_MIRROR_BOTH  | Horizontal and vertical image |      |

## 4. Model procedures {#4-示例程序}

Routine

```
from media.display import * #Import display modules, using display-related interfaces
from media.media import * #Import display modules, using display-related interfaces
import os, time, image #Import image modules, using image-related interfaces

# use lcd as display output
Display.init(Display.ST7701, width = 800, height = 480, to_ide = True)
# init media manager
MediaManager.init()

# create image for drawing
img = image.Image(800, 480, image.RGB565)
img.clear()
img.draw_string_advanced(0,0,32, "Hello World!，你好世界！！！", color = (255, 0, 0))

Display.show_image(img)

try:
    while True:
        time.sleep(1)
        os.exitpoint()
except KeyboardInterrupt as e:
    print("user stop: ", e)
except BaseException as e:
    print(f"Exception {e}")

Display.deinit()
MediaManager.deinit()
```