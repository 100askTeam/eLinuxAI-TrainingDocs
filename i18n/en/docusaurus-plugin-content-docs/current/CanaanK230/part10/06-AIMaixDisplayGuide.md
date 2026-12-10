---
sidebar_position: 2

boards: [AIMaix]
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

The K230 platform supports multiple display output options, allowing users to choose flexibly for different application scenarios. Its MicroPython framework allows for `Display` The module is used for unified abstraction, and the driver calls the system framebuffer or controller register for image output. Mainly supports the following three ways: VIRT, LT9611, ST7701, AML020T.

`VIRT` Virtual displays:

- Use `Display.init(Display.VIRT, ...)` Initialize virtual display.
- Image output is not through a real physical screen but is transferred via USB data to a PC.
- CanMV-IDE receives frame buffer data and renders it in real time to display in the interface.
- The system is in the process of being reconfigured. **Virtual frame buffer** Similar `/dev/fb0`。

`AML020T` Controller (MIPI display)

- `AML020T` A common small-size TFT-LCD display controller, typically used to drive 2.4-inch MIPI displays (e.g., 480×360).
- The MIPI-DSI interface of the K230 outputs image data directly to the AML020T screen without intermediate conversion.
- Use `Display.init(Display.AML020T, ...)` Perform initialization configuration.

## 4. Display text code parsing {#4显示文本代码解析}

### Import the module {#导入模块}

```python
import time, os, urandom, sys
from media.display import *
from media.media import *
```

- **`time`**: Provides a delay function (e.g. `sleep`、`sleep_ms`）。
- **`os`**: for exit point management (`exitpoint()`(1) Supports safe interruption procedures.
- **`urandom`**: Random number generation, used for random position, color, font size.
- **`sys`**: Used to print exception messages.
- **`media.display`** Display module, providing output interfaces such as LCD, HDMI, virtual display.
- **`media.media`** Media Manager: Media manager, responsible for pool and buffer management.

---

### Definition of constants {#常量定义}

```python
DISPLAY_WIDTH = 480    # Display width (pixels)
DISPLAY_HEIGHT = 360   # Display height (pixels)
```

- Define display resolution width `480` Pixels, high `360` Pixels, matching the LCD screen parameters used.

---

### Display Test Function {#显示测试函数}

```python
def display_test():
    """显示测试主函数：在屏幕上随机位置绘制彩色文本"""
```

- Test logic is encapsulated for ease of master program call.

#### Printing Startup Information {#打印启动信息}

```python
print("显示测试开始")
```

- The serial terminal output prompts that the identification procedure has been initiated.

#### Create an image object {#创建图像对象}

```python
img = image.Image(DISPLAY_WIDTH, DISPLAY_HEIGHT, image.ARGB8888)
```

- Create an empty image with the size `480x360` The color format is `ARGB8888`(32-bit true color, supporting transparent channels).
- This image will serve as a canvas on which text will be drawn.

#### Initializing Display Output {#初始化显示输出}

```python
Display.init(Display.AML020T, width=DISPLAY_WIDTH, height=DISPLAY_HEIGHT, to_ide=True)
```

- Initialized LCD display, specifying driver model as `AML020T`。
- Set the display resolution to `480x360`。
- `to_ide=True`: Outputs the image simultaneously to the preview window of the IDE (if using CanMV IDE).

#### Initialized Media Manager {#初始化媒体管理器}

```python
MediaManager.init()
```

- Initialized multimedia underlying resources (such as DMA buffers, display pools) must be called before display functionality is used.

---

### Main loop: randomly draw colored text {#主循环随机绘制彩色文字}

```python
try:
    while True:
        img.clear()
        for i in range(10):
            x = (urandom.getrandbits(11) % img.width())
            y = (urandom.getrandbits(11) % img.height())
            r = (urandom.getrandbits(8))
            g = (urandom.getrandbits(8))
            b = (urandom.getrandbits(8))
            size = (urandom.getrandbits(30) % 64) + 32
            img.draw_string_advanced(x, y, size, "Hello World!，你好世界！！！", color=(r, g, b))
        Display.show_image(img)
        time.sleep(1)
        os.exitpoint()
```

- **Empty image**：`img.clear()` Fill the canvas with black to avoid the remains of the previous frame.
- **Random drawing of 10 lines of text**：
  - `x, y`: Random coordinates (using 11-bit random number model width/height, range 0~width-1/height-1).
  - `r, g, b` The color code is 0 to 255, which is the number of colors per character.
  - `size`: Random font size (32-95 pixels).
  - `draw_string_advanced`: Draw strings, support Chinese English blending and rotation, no rotation here.
- **Displaying images**：`Display.show_image(img)` Refreshes the canvas content to the LCD screen.
- **Delay 1 second** Control refresh rate to avoid flicker too fast.
- **Check the exit point**：`os.exitpoint()` Allows safe exit of loop by Ctrl+C or otherwise.

---

### Exceptional capture and resource release {#异常捕获与资源释放}

```python
except KeyboardInterrupt as e:
    print("用户中断: ", e)
except BaseException as e:
    import sys
    sys.print_exception(e)
```

- **`KeyboardInterrupt`** Capture the exit signal generated by the user by Ctrl+C and print friendly messages.
- **`BaseException`** Capture all other exceptions (including system exceptions) and print the complete error stack for debugging.

```python
Display.deinit()
os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)
time.sleep_ms(100)
MediaManager.deinit()
```

- **Freeing up display resources**：`Display.deinit()` Shut down the display device and release the associated pins and memory.
- **Re-enable exit point sleep mode**: Allows the system to enter low power consumption when idle.
- **Short extension**: Ensure that resource release operations are completed.
- **Release Media Manager**：`MediaManager.deinit()` Clear media buffers and restore system status.

---

### Program entry {#程序入口}

```python
if __name__ == "__main__":
    os.exitpoint(os.EXITPOINT_ENABLE)   # Enable exit point check
    display_test()
```

- **Enable exit point check**: Allowed for use in cycles `os.exitpoint()` Safe exit.
- **Calling Test Function**: Performs the display test master logic.

## 5. Display text sample code {#5显示文本示例代码}

```
'''
  Copyright (C) 2008-2023 深圳百问网科技有限公司
  All rights reserved

 免责声明: 百问网编写的程序, 用于商业用途请遵循GPL许可, 百问网不承担任何后果！

 本程序遵循GPL V3协议, 请遵循协议
 百问网学习平台   : https://www.100ask.net
 百问网交流社区   : https://forums.100ask.net
 百问网官方B站    : https://space.bilibili.com/275908810
 本程序所用开发板 : DshanPI-CanMV开发板
 开发板文档站点	 ： https://eai.100ask.net/
 百问网官方淘宝   : https://100ask.taobao.com
 联系我们(E-mail) : weidongshan@100ask.net
'''
import time, os, urandom, sys

from media.display import *
from media.media import *

DISPLAY_WIDTH = 480    # Display width (pixels)
DISPLAY_HEIGHT = 360   # Display height (pixels)

def display_test():
    """显示测试主函数：在屏幕上随机位置绘制彩色文本"""
    print("显示测试开始")

    # Create an image for drawing in the ARGB8888 format
    img = image.Image(DISPLAY_WIDTH, DISPLAY_HEIGHT, image.ARGB8888)

    # Initializes LCD display as output device and allows simultaneous image output to IDE
    Display.init(Display.AML020T, width=DISPLAY_WIDTH, height=DISPLAY_HEIGHT, to_ide=True)
    # Initializing Media Manager
    MediaManager.init()

    try:
        while True:
            # Blank image (filled in black)
            img.clear()
            # Random drawing of 10 lines of text
            for i in range(10):
                x = (urandom.getrandbits(11) % img.width())      # Random X coordinates
                y = (urandom.getrandbits(11) % img.height())     # Random Y coordinates
                r = (urandom.getrandbits(8))                     # Red Component (0-255)
                g = (urandom.getrandbits(8))                     # Green component
                b = (urandom.getrandbits(8))                     # Blue Component
                size = (urandom.getrandbits(30) % 64) + 32       # Font size (32-95)

                # Drawing specified text in random location, supports Chinese English mixed, color random
                img.draw_string_advanced(x, y, size, "Hello World!，你好世界！！！", color=(r, g, b))

            # Display the drawn image on the screen
            Display.show_image(img)

            time.sleep(1)          # Refreshes every second
            os.exitpoint()         # Check exit flag (supports Ctrl+C or program exit)
    except KeyboardInterrupt as e:
        print("用户中断: ", e)
    except BaseException as e:
        import sys
        sys.print_exception(e)

    # Freeing up display resources
    Display.deinit()
    os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)
    time.sleep_ms(100)
    # Release multimedia buffer
    MediaManager.deinit()

if __name__ == "__main__":
    os.exitpoint(os.EXITPOINT_ENABLE)   # Enable exit point check
    display_test()
```

Experimental effects:

The following image will be displayed on the display screen:

![image-20260605103957632](../../../../../../docs/CanaanK230/part10/images/image-20260605103957632.png)

## 6. Display camera image code analysis {#6显示摄像头画面代码解析}

### Import the module {#导入模块-1}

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
	Display.init(Display.AML020T, width = 480, height = 360, to_ide=True)
```

- Currently enabled **AML020TMIPI Display (2 &quot; 480x360)**。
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

## 6. Display camera image sample code {#6显示摄像头画面示例代码}

MIPI display:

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

    # set chn0 output size, 480x360
    sensor.set_framesize(width=480,height=352)
    # set chn0 output format
    sensor.set_pixformat(Sensor.YUV420SP)
    # bind sensor chn0 to display layer video 1
    bind_info = sensor.bind_info()
    Display.bind_layer(**bind_info, layer = Display.LAYER_VIDEO1)

    # use lcd as display output
    Display.init(Display.AML020T, width = 480, height = 360, to_ide=True)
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

### 6.1 MIPI screen display {#61-mipi屏显示}

Before the power is turned on, please use the wiring to connect the MIPI screen to the development board.

![image-20260605104102185](../../../../../../docs/CanaanK230/part10/images/image-20260605104102185.png)

After the code is executed, the camera image can be previewed in real time on the MIPI screen.



