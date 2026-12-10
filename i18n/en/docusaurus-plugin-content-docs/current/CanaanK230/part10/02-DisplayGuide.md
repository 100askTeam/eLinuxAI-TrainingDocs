---
sidebar_position: 2

exclude_boards: [AIMaix,CanMV_V3]
---
# Display an image

## 1. Learning objective {#1学习目的}

Learn how to display images on a display.

## 2. Experimental hardware {#2实验硬件}

The K230 platform integrates a MIPI-DSI interface (4-lane) that can be used to drive MIPI screens or connect HDMI displays via external converter chips. In addition, the platform provides virtual displays (VDS) for the K230. `VIRT` Output options allow users to preview and debug images via CanMV-IDE without a physical screen.

In many display modes, virtual display using the frame buffer of the IDE is a low-cost and easy-to-configure solution. This mode transfers image data via USB to PC and is suitable for visualization needs in debugging and development phases. Note that due to limitations of USB bandwidth, it is difficult to balance frame rate and image quality, but it is still stable and practical enough for basic use scenarios.

For actual deployment or portable project development, the use of an external 3.1-inch MIPI screen (800×480 resolution) with MIPI interface is recommended. The program is not only easy to install (it can be fixed directly to the development board via copper rods), but it also supports saving scripts to TF cards for offline operation. The display mode supports real-time screen preview and interaction, suitable for independent operation in mobile or embedded projects.

In addition, the MIPI interface can be used with the MIPI to HDMI extension card to connect common HDMI displays. The solution supports resolutions up to 1080p, providing excellent display performance and is ideal for home or laboratory scenarios. Compared to virtual displays and small screens, the solution achieves a good balance between cost and experience.



## 3. How it works {#3实验原理}

The K230 platform supports multiple display output options, allowing users to choose flexibly for different application scenarios. Its MicroPython framework allows for `Display` The modules are unified abstraction, the bottom layer by drivers call system framebuffer or controller register for image output. Mainly supported three ways: VIRT, LT9611, ST7701.

`VIRT` Virtual displays:

- Use `Display.init(Display.VIRT, ...)` Initialize virtual display.
- Image output is not through a real physical screen but is transferred via USB data to a PC.
- CanMV-IDE receives frame buffer data and renders it in real time to display in the interface.
- The system is in the process of being reconfigured. **Virtual frame buffer** Similar `/dev/fb0`。

`ST7701` Controller (MIPI display)

- `ST7701` A common small-size TFT-LCD display controller, typically used to drive 3.1-inch MIPI displays (e.g., 800×480).
- The MIPI-DSI interface of the K230 outputs image data directly to the ST7701 screen without intermediate conversion.
- Use `Display.init(Display.ST7701, ...)` Perform initialization configuration.

`LT9611` Interface chip (HDMI display)

- `LT9611` It is a MIPI-DSI to HDMI chip that supports converting internal MIPI display signals to HDMI standard output.
- The K230 connects to the LT9611 via the internal MIPI-DSI interface, and then outputs to the display via the HDMI interface.
- Use `Display.init(Display.LT9611, ...)` Initialization.

## 4. Code walkthrough {#4代码解析}

### Import the module {#导入模块}

```
import time, os, sys
from media.sensor import *
from media.display import *
from media.media import *
```

 **Import System Modules** for prolongation (`time` Exit Point Management `os.exitpoint()`(), standard input output processing, etc.

**Import three core modules of K230 MicroPython**：

- `sensor`: Camera sensor interface (e.g. image acquisition, channel setting, etc.)
- `display` Display module interface (supports VIRT, HDMI, MIPI, etc. output)
- `media` Media Manager (for pool, buffer management)

### Create a camera object {#创建摄像头对象}

```
sensor = None
try:
    print("camera_test")
    sensor = Sensor()
```

Define a global variable `sensor`, for subsequent preservation of sensor objects, easily `finally` Release in the sentence.

Start. `try...except` Exception capture structures prevent operational interruptions leading to unreleased resources; output testing start marks.

Create a webcam `Sensor` Object, default use CSI2.

### Reset camera configuration {#重置摄像头配置}

```
	sensor.reset()
```

**Initialize and reset camera configuration**(Like a soft reset), restored to default state.

### Set Camera Properties {#设置摄像头属性}

```
	sensor.set_framesize(width=800,height=480)
```

 Set the resolution of the camera output image to `800x480` It is also available. `Sensor.FHD` 1920x1080.

- The default is set to channel 0 (`CAM_CHN_ID_0`）。

```
    sensor.set_pixformat(Sensor.YUV420SP)
```

The pixel format of the image is set to YUV420SP (half-plane format, suitable for video rendering).

### Binding inputs and outputs {#绑定输入输出}

```
    bind_info = sensor.bind_info()
    Display.bind_layer(**bind_info, layer = Display.LAYER_VIDEO1)
```

 Obtaining binding information for camera image channels and binding it to **Video layer 1 of the display** Up.

This means that the camera captured images will automatically appear on this layer without manual call `Display.show_image()`。

###  Initialization monitor {#初始化显示器}

```
	Display.init(Display.ST7701, width = 800, height = 480, to_ide=True)
```

- Currently enabled **ST7701 MIPI display (3.1 inches, 800x480)**。
- Parameters `to_ide=True` Indicates that the image will also be sent synchronously to the IDE virtual display (for easy debugging).
- If using virtual display, enable the comment line above `Display.VIRT`。

### Start the camera {#启动摄像头}

```
    sensor.run()
```

 Activation of the camera sensors and official start of image acquisition.

### Monitoring exit command {#监听退出指令}

```
    while True:
        os.exitpoint()
```

Nothing was done in the main loop, only one remained. `exitpoint()`。

- The IDE listens to exit commands through this interface, thus enabling safe stop.
- The display of the image is done automatically (through the layers bound in advance) and does not require manual refresh.

```
except KeyboardInterrupt as e:
    print("user stop: ", e)
```

Capture interrupted behavior when users press Ctrl+C or click the Stop button in the IDE.

```
except BaseException as e:
    print(f"Exception {e}")
```

 Capture all other types of exceptions (e.g. drive errors, display initialization failures, etc.).

### Stop camera capture {#停止摄像头采集}

```
finally:
    if isinstance(sensor, Sensor):
        sensor.stop()
```

Ensure that the procedure ends **Stop camera capture** Freeing up hardware resources.

### Cancel display module {#注销显示模块}

```
    Display.deinit()
```

Deactivate display module and shut down all layer output.

### Exit Point Notification IDE {#退出点通知-ide}

```
    os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)
    time.sleep_ms(100)
```

 The exit point notifies the IDE, which can then enter sleep or exit.

- `time.sleep_ms(100)` Short delay to ensure that data is written completely.

### Freeing up media resources {#释放媒体资源}

```
    MediaManager.deinit()
```

Finally, media resources are released (e.g. image buffers, DMA channels, etc.).

## 5. Example code {#5示例代码}

### 5.1 IDE frame buffer display {#51-ide帧缓冲区显示}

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

sensor = None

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
    #sensor.set_framesize(width=800,height=480)
    # set chn0 output format
    sensor.set_pixformat(Sensor.YUV420SP)
    # bind sensor chn0 to display layer video 1
    bind_info = sensor.bind_info()
    Display.bind_layer(**bind_info, layer = Display.LAYER_VIDEO1)

    # use lcd as display output
    Display.init(Display.VIRT, sensor.width(), sensor.height())
    #Display.init(Display.ST7701, width = 800, height = 480, to_ide=True)
    # init media manager
    MediaManager.init()
    # sensor start run
    sensor.run()

    while True:
        os.exitpoint()
except KeyboardInterrupt as e:
    print("user stop: ", e)
except BaseException as e:
    print(f"Exception {e}")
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



### 5.2 MIPI screen display {#52-mipi屏显示}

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

sensor = None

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
    #sensor.set_framesize(Sensor.FHD)
    sensor.set_framesize(width=800,height=480)
    # set chn0 output format
    sensor.set_pixformat(Sensor.YUV420SP)
    # bind sensor chn0 to display layer video 1
    bind_info = sensor.bind_info()
    Display.bind_layer(**bind_info, layer = Display.LAYER_VIDEO1)

    # use lcd as display output
    #Display.init(Display.VIRT, sensor.width(), sensor.height())
    Display.init(Display.ST7701, width = 800, height = 480, to_ide=True)
    # init media manager
    MediaManager.init()
    # sensor start run
    sensor.run()

    while True:
        os.exitpoint()
except KeyboardInterrupt as e:
    print("user stop: ", e)
except BaseException as e:
    print(f"Exception {e}")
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



### 5.3 HDMI Display Display {#53-hdmi显示器显示}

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

sensor = None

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
    #sensor.set_framesize(width=800,height=480)
    # set chn0 output format
    sensor.set_pixformat(Sensor.YUV420SP)
    # bind sensor chn0 to display layer video 1
    bind_info = sensor.bind_info()
    Display.bind_layer(**bind_info, layer = Display.LAYER_VIDEO1)

    # use lcd as display output
    Display.init(Display.LT9611, sensor.width(), sensor.height())
    #Display.init(Display.ST7701, width = 800, height = 480, to_ide=True)
    # init media manager
    MediaManager.init()
    # sensor start run
    sensor.run()

    while True:
        os.exitpoint()
except KeyboardInterrupt as e:
    print("user stop: ", e)
except BaseException as e:
    print(f"Exception {e}")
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

### 6.1 IDE frame buffer display {#61-ide帧缓冲区显示}

After executing the code, a real-time preview of the camera image can be viewed in the frame buffer of the IDE.

![image-20250422143417558](../../../../../../docs/CanaanK230/part10/${images}/image-20250422143417558.png)

### 6.2 MIPI screen display {#62-mipi屏显示}

Before the power is turned on, please use the wiring to connect the MIPI screen to the development board.

![image-20250422144050554](../../../../../../docs/CanaanK230/part10/${images}/image-20250422144050554.png)

After the code is executed, the camera image can be previewed in real time on the MIPI screen.

### 6.3 HDMI Display Display {#63-hdmi显示器显示}

Before powering, use the wiring diagram below to connect the DSI interface of the development board to the interface of the HDMI adapter board.

![image-20250422143242436](../../../../../../docs/CanaanK230/part10/${images}/image-20250422143242436.png)

After the code is executed, the camera can be previewed in real time on the HDMI display.

