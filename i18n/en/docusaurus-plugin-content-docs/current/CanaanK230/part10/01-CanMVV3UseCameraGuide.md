---
sidebar_position: 1
exclude_boards: [AIMaix]
boards: [CanMV_V3]
---
# Camera capture

## 1. Objective {#1实验目的}

Learn how to use the camera on the K230.

## 2. Experimental hardware {#2实验硬件}

We currently offer the following cameras: `GC2093` Lens parameters are:

- Light-sensitive component: GC2093
- Maximum resolution: 1920x1080
- Maximum frame rate: 60fps
- Sensitivity:1/2.9

GC2093 camera mechanical dimensions and pin definition:

![image-20260722144037985](../../../../../../docs/CanaanK230/part10/images/image-20260722144037985.png)



## 3. How it works {#3实验原理}

The board provides three camera interfaces, CSI2 is 22p-0.5mm FPC interface, CSI0 and CSI1 are two-in-one interface, this subsection we first explain the use of CSI2.

In the DshanPI-K230-CanMV development board, the Sensor module is responsible for acquiring image data. It converts optical signals into digital signals for use in subsequent image processing algorithms.

The Sensor module API of the K230 provides the bottom-level control of these hardware modules, which are responsible for image acquisition and data processing. The module provides a set of advanced APIs that developers can use to easily access images of different formats and sizes without having to know the specific implementation of the underlying hardware.

![image-20250422111738948](../../../../../../docs/CanaanK230/part10/${images}/image-20250422111738948.png)

K230 Platform Supported Most **Three-way image sensor 0/1/2）** Simultaneous access, each sensor can independently perform image acquisition and signal conversion. These sensors can be installed at different locations to capture images from different angles or regions, for example:

- Automated driving scenes: three-way cameras in front, rear and inside the vehicle;
- Security surveillance: coverage of multiple regions;
- Industrial detection: multifaceted or multi-angle image acquisition.

Each image sensor can be flexibly mapped to any **Camera Device（Camera Device 0/1/2）** The Camera Device is the core unit of image data processing, responsible for image acquisition, format conversion and pre-processing. Multi-to-multi mapping between Sensor and Camera Device is supported, providing greater configuration flexibility.

Available for each Camera Device **Output Channel 0/1/2）**, which supports parallel output of image data in different formats and resolution, which can be used for:

- Real-time display;
- AI algorithmic inference;
- Video storage or playback.

The K230 also supports combining into a 4-lane interface through CSI0+CSI1, connecting high-resolution cameras and expanding single-lane bandwidth to meet higher image quality requirements.



## 4. Code walkthrough {#4代码解析}

### Import the module {#导入模块}

```
import time, os, sys

from media.sensor import *
from media.display import *
from media.media import *
```

Introduction `time`, `os`, `sys` For general functions such as time control, system interfaces;

`media.sensor`, `media.display`, `media.media` The camera, display and media asset management modules that are inherent in the K230 platform.



###  Save image function {#保存图像函数}

```
def save_img(img, chn):
    if img.format() == image.YUV420:
        suffix = "yuv420sp"
    elif img.format() == image.RGB888:
        suffix = "rgb888"
    elif img.format() == image.RGBP888:
        suffix = "rgb888p"
    else:
        suffix = "unkown"
```

Determine the image format and select the appropriate file extension.

```
    filename = f"/sdcard/camera_chn_{chn:02d}_{img.width()}x{img.height()}.{suffix}"
    print("save capture image to file:", filename)
    img.save(filename)
```

Build path to save image file, e.g. `/sdcard/camera_chn_00_1920x1080.yuv420sp`

Use `img.save()` Save the raw image data to an SD card.

### Camera initialization and configuration {#摄像头初始化和配置}

```
try:
    print("camera_test")
    sensor = Sensor()           # Create Sensor object, using sensor0 by default
    sensor.reset()              # Reset sensor, load default configuration
```

###  Set default channel output parameters {#设置默认通道输出参数}

```
    sensor.set_framesize(Sensor.FHD)        # Set the resolution to Full HD 1920x1080
    sensor.set_pixformat(Sensor.YUV420SP)   # Set the output image format to YUV420SP
```

### Camera channels bound to display layer {#摄像头通道绑定到显示层}

```
    bind_info = sensor.bind_info()
    Display.bind_layer(**bind_info, layer = Display.LAYER_VIDEO1)
```

`bind_info()` Get binding information (e.g. buffer, width, height, etc.)

`Display.bind_layer()` Displays the channel 0 image to the video layer VIDEO1 (usually used for HDMI display)

### Set the output format of the channel {#设置通道的输出格式}

```
    sensor.set_framesize(width = 640, height = 480, chn = CAM_CHN_ID_1)
    sensor.set_pixformat(Sensor.RGB888, chn = CAM_CHN_ID_1)

    sensor.set_framesize(width = 640, height = 480, chn = CAM_CHN_ID_2)
    sensor.set_pixformat(Sensor.RGBP888, chn = CAM_CHN_ID_2)
```

Channel 1 and channel 2 are configured for VGA resolution (640x480) in RGB888 and RGB888P (Planar) formats respectively.

### Initialized display module + media manager {#初始化显示模块媒体管理器}

```
    Display.init(Display.VIRT, sensor.width(), sensor.height(), to_ide = True)
    MediaManager.init()
```

Display initialization, setting the display area to virtual display (VIRT) and output to IDE (usually HDMI screen);

Media manager initialization, application of internal buffer, video resource unified management.

### Start camera capture {#启动摄像头采集}

```
    sensor.run()  # Start running the camera
```

### Discard first 100 frames of image {#丢弃前100帧图像}

```
    for i in range(100):
        sensor.snapshot()
```

Use for preheating and shaking.

### Capture images and save to SD card {#抓拍图像并保存到sd卡}

```
    img = sensor.snapshot(chn = CAM_CHN_ID_0)
    save_img(img, 0)

    img = sensor.snapshot(chn = CAM_CHN_ID_1)
    save_img(img, 1)

    img = sensor.snapshot(chn = CAM_CHN_ID_2)
    save_img(img, 2)
```

Grab and save images from three channels separately.

### Error handling {#异常处理}

```
except KeyboardInterrupt as e:
    print(f"user stop")
except BaseException as e:
    print(f"Exception '{e}'")
```

Capture interrupts (Ctrl+C) and other exceptions to prevent program crashes.

###  Resource cleansing {#资源清理}

```
finally:
    if isinstance(sensor, Sensor):
        sensor.stop()               # Stop the camera.
    Display.deinit()                # Turn off the display
    os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)  # Sleep allowed
    time.sleep_ms(100)             # Delay for a while, wait for hardware to stabilize
    MediaManager.deinit()          # Freeing up media resources
```

Ensure resources are released correctly to avoid system crashes or next initialization failures.

## 5. Example code {#5示例代码}

### 5.1 Default CSI0 camera example {#51-默认csi0摄像头示例}

The following code stores camera image data:

```
'''
本程序遵循GPL V3协议, 请遵循协议
实验平台: DshanPI CanMV
开发板文档站点	: https://eai.100ask.net/
百问网学习平台   : https://www.100ask.net
百问网官方B站    : https://space.bilibili.com/275908810
百问网官方淘宝   : https://100ask.taobao.com
'''
import time, os, sys

from media.sensor import *
from media.display import *
from media.media import *

# save image raw data, use 7yuv to preview

def save_img(img, chn):
    if img.format() == image.YUV420:
        suffix = "yuv420sp"
    elif img.format() == image.RGB888:
        suffix = "rgb888"
    elif img.format() == image.RGBP888:
        suffix = "rgb888p"
    else:
        suffix = "unkown"

    filename = f"/sdcard/camera_chn_{chn:02d}_{img.width()}x{img.height()}.{suffix}"
    print("save capture image to file:", filename)
    img.save(filename)

try:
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
    sensor.set_pixformat(Sensor.RGBP888, chn = CAM_CHN_ID_2)

    # use hdmi as display output
    Display.init(Display.VIRT, sensor.width(), sensor.height(), to_ide = True)
    # init media manager
    MediaManager.init()
    # sensor start run
    sensor.run()

    # drop 100 frames
    for i in range(100):
        sensor.snapshot()

    # snapshot and save
    img = sensor.snapshot(chn = CAM_CHN_ID_0)
    save_img(img, 0)

    img = sensor.snapshot(chn = CAM_CHN_ID_1)
    save_img(img, 1)

    img = sensor.snapshot(chn = CAM_CHN_ID_2)
    save_img(img, 2)

except KeyboardInterrupt as e:
    print(f"user stop")
except BaseException as e:
    print(f"Exception '{e}'")
finally:
    # sensor stop run
    if isinstance(sensor, Sensor):
        sensor.stop()
    # deinit display
    Display.deinit()

    os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)
    time.sleep_ms(100)

    # release media buffer
    MediaManager.deinit()
```

### 5.2 Default CSI2 camera examples {#52-默认csi2摄像头示例}

The following code stores camera image data:

```
'''
本程序遵循GPL V3协议, 请遵循协议
实验平台: DshanPI CanMV
开发板文档站点	: https://eai.100ask.net/
百问网学习平台   : https://www.100ask.net
百问网官方B站    : https://space.bilibili.com/275908810
百问网官方淘宝   : https://100ask.taobao.com
'''
import time, os, sys

from media.sensor import *
from media.display import *
from media.media import *

# save image raw data, use 7yuv to preview

def save_img(img, chn):
    if img.format() == image.YUV420:
        suffix = "yuv420sp"
    elif img.format() == image.RGB888:
        suffix = "rgb888"
    elif img.format() == image.RGBP888:
        suffix = "rgb888p"
    else:
        suffix = "unkown"

    filename = f"/sdcard/camera_chn_{chn:02d}_{img.width()}x{img.height()}.{suffix}"
    print("save capture image to file:", filename)
    img.save(filename)

try:
    print("camera_test")
    # construct a Sensor object with default configure
    sensor = Sensor(id=2)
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
    sensor.set_pixformat(Sensor.RGBP888, chn = CAM_CHN_ID_2)

    # use hdmi as display output
    Display.init(Display.VIRT, sensor.width(), sensor.height(), to_ide = True)
    # init media manager
    MediaManager.init()
    # sensor start run
    sensor.run()

    # drop 100 frames
    for i in range(100):
        sensor.snapshot()

    # snapshot and save
    img = sensor.snapshot(chn = CAM_CHN_ID_0)
    save_img(img, 0)

    img = sensor.snapshot(chn = CAM_CHN_ID_1)
    save_img(img, 1)

    img = sensor.snapshot(chn = CAM_CHN_ID_2)
    save_img(img, 2)

except KeyboardInterrupt as e:
    print(f"user stop")
except BaseException as e:
    print(f"Exception '{e}'")
finally:
    # sensor stop run
    if isinstance(sensor, Sensor):
        sensor.stop()
    # deinit display
    Display.deinit()

    os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)
    time.sleep_ms(100)

    # release media buffer
    MediaManager.deinit()
```



## 6. Expected results {#6实验结果}

Connect the camera in advance before powering the development board.

Example of CSI0 connected camera:

![image-20260722145757230](../../../../../../docs/CanaanK230/part10/images/image-20260722145757230.png)

Example of CSI0 camera connection:

![image-20260722145909949](../../../../../../docs/CanaanK230/part10/images/image-20260722145909949.png)

After connecting power run the above example code, will call the camera, take pictures, and take photos after finishing saved in the sdcard directory:

![image-20250422114348930](../../../../../../docs/CanaanK230/part10/${images}/image-20250422114348930.png)