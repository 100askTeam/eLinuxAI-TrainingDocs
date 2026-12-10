---
sidebar_position: 28
---
# 3.1 Sensor API

## Introduction {#前言}

### Overview {#概述}

**`该模块在固件版本V0.6之后有较大改变，若使用V0.6之前固件请参考旧版本的文档`**

This document mainly describes the K230 CanMV platform Sensor module API usage instructions and application examples.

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
| V1.0       | First edition     | Zhao Zhongxiang | 2024-04-24 |
| V2.0       | Rebuild API  | xel    | 2024-06-11 |

## 1. Overview {#1-概述}

The K230 CanMV platform sensor module is responsible for image acquisition processing tasks. This module provides a series of High Level APIs, allowing application developers to obtain images of different formats and sizes without having to worry about the hardware details.

The K230 CanMV platform sensor module consists of three independent sensor devices with identical capabilities, each of which can independently complete image data acquisition and capture processing and output three image data streams simultaneously. As shown in the following figure:

![cover](https://www.kendryte.com/k230_canmv/main/_images/k230-canmv-camera-top.png)

sensor 0, sensor 1, sensor 2 represent three image sensors; Camera Device 0, Camera Device 1, Camera Device 2 represent three sensor devices; output channel 0, output channel 1, output channel 2 represent three output channels of the sensor device. The three image sensors can be mapped to different sensor devices by software configuration.

## 2. API Description {#2-api描述}

### Constructive function {#构造函数}

Description

Based on `csi id` and camera type build `Sensor` Object

Users need to build first `Sensor` Objects and continue operations

The automatic detection of cameras is now implemented, and users can select the maximum resolution and frame rate of the output image, as per the reference [List of cameras](https://www.kendryte.com/k230_canmv/main/zh/api/mpp/K230_CanMV_Sensor模块API手册.html#id9)

After the user sets the target resolution and frame rate, the best configuration is automatically matched if the underlying driver does not support the setting

The specific configuration used can be referred to in the log, e.g. `use sensor 23, output 640x480@90`

Syntax

```
sensor = Sensor(id, [width, height, fps])
```



Parameters

| Parameter name | Description                     | Input/output | Description             |
| -------- | ------------------------ | --------- | ---------------- |
| id       | `csi` Ports, Support `0-2`    | Input      | Required             |
| width    | `sensor` Maximum output image width | Input      | Optional, default `1920` |
| height   | `sensor` Maximum output image height | Input      | Optional, default `1080` |
| fps      | `sensor` Maximum output image frame rate | Input      | Optional, default `30`   |

Return value

| Return value      | Description |
| ----------- | ---- |
| Sensor object |      |

Example

```
sensor = Sensor(id = 0)
sensor = Sensor(id = 0, witdh = 1280, height = 720, fps = 60)
sensor = Sensor(id = 0, witdh = 640, height = 480)
```



Related topics

No

### 2.1 sensor.reset

Description

Repositioning `sensor`

In construction `Sensor` After the object, this function must be called before proceeding with other operations

Syntax

```
sensor.reset()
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

```
# Initialization of sensor device 0 and sensor OV5647
sensor.reset()
```



Related topics

No

### 2.2 sensor.set_framesize

Description

Set the output image size for a specified channel

Available to users `framesize` Or by designation `width`&`height` To set the output image size

***Width will automatically align to 16 pixels wide***

Syntax

```
sensor.set_framesize(framesize = FRAME_SIZE_INVAILD, chn = CAM_CHN_ID_0, alignment=0, **kwargs)
```



Parameters

| Parameter name  | Description                                                         | Input/output |
| --------- | ------------------------------------------------------------ | --------- |
| framesize | sensor[Output image size](https://www.kendryte.com/k230_canmv/main/zh/api/mpp/K230_CanMV_Sensor模块API手册.html#frame-size) | Input      |
| chn       | Sensor output [Channel number](https://www.kendryte.com/k230_canmv/main/zh/api/mpp/K230_CanMV_Sensor模块API手册.html#channel) | Input      |
| width     | Output image width, *kw_arg*                                        | Input      |
| height    | Output image height, *kw_arg*                                        | Input      |

Return value

| Return value | Description |
| ------ | ---- |
| No     |      |

Notes

The output image size cannot exceed the actual output of the camera.

The maximum output image size for different output channels is limited by hardware.

Example

```
# Configuration sensor device 0, output channel 0, output chart size 640x480
sensor.set_framesize(chn = CAM_CHN_ID_0, width = 640, height = 480)

# Configuration sensor device 0, output channel 1, output chart size is 320x240
sensor.set_framesize(chn = CAM_CHN_ID_1, width = 320, height = 240)
```



Related topics

No

### 2.3 sensor.set_pixformat

Description

Set the output image format for the specified sensor device and channel

Syntax

```
sensor.set_pixformat(pix_format, chn = CAM_CHN_ID_0)
```



Parameters

| Parameter name   | Description                                                         | Input/output |
| ---------- | ------------------------------------------------------------ | --------- |
| pix_format | [Output image format](https://www.kendryte.com/k230_canmv/main/zh/api/mpp/K230_CanMV_Sensor模块API手册.html#pixel-format) | Input      |
| chn_num    | Sensor output [Channel number](https://www.kendryte.com/k230_canmv/main/zh/api/mpp/K230_CanMV_Sensor模块API手册.html#channel) | Input      |

Return value

| Return value | Description |
| ------ | ---- |
| No     |      |

Example

```
# Configuration sensor device 0, output channel 0, output NV12 format
sensor.set_pixformat(sensor.YUV420SP, chn = CAM_CHN_ID_0)

# Configuration sensor device 0, output channel 1, output RGB888 format
sensor.set_pixformat(sensor.RGB888, chn =  CAM_CHN_ID_1)
```



Related topics

No

### 2.4 sensor.set_hmirror

Description

Set horizontal mirroring of the camera

Syntax

```
sensor.set_hmirror(enable)
```



Parameters

| Parameter name | Description                                            | Input/output |
| -------- | ----------------------------------------------- | --------- |
| enable   | `True` Indicates that the horizontal image is open `False` Indicates closed horizontal image | Input      |

Return value

| Return value | Description |
| ------ | ---- |
| No     |      |

Notes

Example

```
sensor.set_hmirror(True)
```



Related topics

No

### 2.5 sensor.set_vflip

Description

Set the camera to flip vertically

Syntax

```
sensor.set_vflip(enable)
```



Parameters

| Parameter name | Description                                             | Input/output |
| -------- | ------------------------------------------------ | --------- |
| enable   | `True` Indicates on vertical flip `False` Indicates off vertical flip | Input      |

Return value

| Return value | Description |
| ------ | ---- |
| No     |      |

Notes

Example

```
sensor.set_vflip(True)
```



Related topics

No

### 2.6 sensor.run

Description

Camera starts output

**`必须在MediaManager.init()之前调用`**

Syntax

```
sensor.run()
```



Parameters

Return value

| Return value | Description |
| ------ | ---- |
| No     |      |

Notes

If multiple cameras are used simultaneously (up to 3), only one of them is required to perform `run` That's it.

Example

```
# Start sensor device output data stream
sensor.run()
```



Related topics

No

### 2.7 sensor.stop

Description

Stop sensor output

**`必须在MediaManager.deinit()之前调用`**

Syntax

```
sensor.stop()
```



Parameters

Return value

| Return value | Description |
| ------ | ---- |
| No     |      |

Notes

If multiple cameras are used simultaneously (up to 3), **Need to implement each one `stop`**

Example

```
# Stop sensor device 0 output data stream
sensor.stop()
```



Related topics

No

### 2.8 sensor.snapshot

Description

Capture a frame of image data from the supported output channel of the specified sensor device

Syntax

```
sensor.snapshot(chn = CAM_CHN_ID_0)
```



Parameters

| Parameter name | Description                                                         | Input/output |
| -------- | ------------------------------------------------------------ | --------- |
| chn_num  | Sensor output [Channel number](https://www.kendryte.com/k230_canmv/main/zh/api/mpp/K230_CanMV_Sensor模块API手册.html#channel) |           |

Return value

| Return value    | Description |
| --------- | ---- |
| image object | Success |
| Other      | Failure |

Notes

Example

```
# Capture one frame of image data from the channel 0 output of sensor device 0
sensor.snapshot()
```



Related topics

No

### 2.9 sensor.bind_info

Description

in `Display.bind_layer` When used, obtain binding information

Syntax

```
sensor.bind_info(x = 0, y = 0, chn = CAM_CHN_ID_0)
```



Parameters

| Parameter name | Description                                                         | Input/output |
| -------- | ------------------------------------------------------------ | --------- |
| x        | set `sensor` Specify the channel output image is bound to `Display` or `Venc` Specify coordinates of the module |           |
| y        | set `sensor` Specify the channel output image is bound to `Display` or `Venc` Specify coordinates of the module |           |
| chn_num  | Sensor output [Channel number](https://www.kendryte.com/k230_canmv/main/zh/api/mpp/K230_CanMV_Sensor模块API手册.html#channel) |           |

Return value

| Return value | Description |
| ------ | ---- |
| No     |      |

Notes

Example

```

```



Related topics

No

## 3. Data structure description {#3-数据结构描述}

### 3.1 frame_size

| Image frame size | Resolution    |
| ---------- | --------- |
| QQCIF      | 88x72     |
| QCIF       | 176x144   |
| CIF        | 352x288   |
| QSIF       | 176x120   |
| SIF        | 352x240   |
| QQVGA      | 160x120   |
| QVGA       | 320x240   |
| VGA        | 640x480   |
| HQQVGA     | 120x80    |
| HQVGA      | 240x160   |
| HVGA       | 480x320   |
| B64X64     | 64x64     |
| B128X64    | 128x64    |
| B128X128   | 128x128   |
| B160X160   | 160x160   |
| B320X320   | 320x320   |
| QQVGA2     | 128x160   |
| WVGA       | 720x480   |
| WVGA2      | 752x480   |
| SVGA       | 800x600   |
| XGA        | 1024x768  |
| WXGA       | 1280x768  |
| SXGA       | 1280x1024 |
| SXGAM      | 1280x960  |
| UXGA       | 1600x1200 |
| HD         | 1280x720  |
| FHD        | 1920x1080 |
| QHD        | 2560x1440 |
| QXGA       | 2048x1536 |
| WQXGA      | 2560x1600 |
| WQXGA2     | 2592x1944 |

### 3.2 pixel_format

| Pixel format  |      |
| --------- | ---- |
| RGB565    |      |
| RGB888    |      |
| RGBP888   |      |
| YUV420SP  | NV12 |
| GRAYSCALE |      |

### 3.3 channel

| Channel number         |          |
| -------------- | -------- |
| CAM_CHN_ID_0   | Channel 0    |
| CAM_CHN_ID_1   | Channel 1    |
| CAM_CHN_ID_2   | Channel 2    |
| CAM_CHN_ID_MAX | Illegal channels |

## 4. List of cameras {#4-摄像头列表}

| Camera model | Resolution Width x Height | Frame rate |
| ---------- | --------------------- | ---- |
| OV5647     | 1920x1080             | 30   |
|            | 1280x960              | 60   |
|            | 1280x720              | 60   |
|            | 640x480               | 90   |

## 5. Model procedures {#5-示例程序}

### Routine {#例程}

```
# Camera Example
import time, os, sys

from media.sensor import *
from media.display import *
from media.media import *

def camera_test():
    print("camera_test")

    # construct a Sensor object with default configure
    sensor = Sensor()
    # sensor reset
    sensor.reset()
    # set hmirror
    # sensor.set_hmirror(False)
    # sensor vflip
    # sensor.set_vflip(False)

    # set chn0 output size, 1920x1080
    sensor.set_framesize(Sensor.FHD)
    # set chn0 output format
    sensor.set_pixformat(Sensor.YUV420SP)
    # bind sensor chn0 to display layer video 1
    bind_info = sensor.bind_info()
    Display.bind_layer(**bind_info, layer = Display.LAYER_VIDEO1)

    # set chn1 output format
    sensor.set_framesize(width = 640, height = 480, chn = CAM_CHN_ID_1)
    sensor.set_pixformat(Sensor.RGB888, chn = CAM_CHN_ID_1)

    # set chn2 output format
    sensor.set_framesize(width = 640, height = 480, chn = CAM_CHN_ID_2)
    sensor.set_pixformat(Sensor.RGB565, chn = CAM_CHN_ID_2)

    # use hdmi as display output
    Display.init(Display.LT9611, to_ide = True, osd_num = 2)
    # init media manager
    MediaManager.init()
    # sensor start run
    sensor.run()

    try:
        while True:
            os.exitpoint()

            img = sensor.snapshot(chn = CAM_CHN_ID_1)
            Display.show_image(img, alpha = 128)

            img = sensor.snapshot(chn = CAM_CHN_ID_2)
            Display.show_image(img, x = 1920 - 640, layer = Display.LAYER_OSD1)

    except KeyboardInterrupt as e:
        print("user stop: ", e)
    except BaseException as e:
        print(f"Exception {e}")
    # sensor stop run
    sensor.stop()
    # deinit display
    Display.deinit()
    os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)
    time.sleep_ms(100)
    # release media buffer
    MediaManager.deinit()

if __name__ == "__main__":
    os.exitpoint(os.EXITPOINT_ENABLE)
    camera_test()
```