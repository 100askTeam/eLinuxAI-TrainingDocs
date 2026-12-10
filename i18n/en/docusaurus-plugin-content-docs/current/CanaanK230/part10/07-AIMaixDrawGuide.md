---
sidebar_position: 3

boards: [AIMaix]
---
# Draw on an image

## 1. Objective {#1实验目的}

Learn how to add graphics or text to images.

## 2. How it works {#2实验原理}

### 2.1. Overview {#21-概述}

OpenMV is a small embedded machine vision module widely used for rapidly developing computer vision applications. OpenMV's image drawing method can be used to draw various shapes and text on images for visual feedback and debugging.

### 2.2 Common functions {#22-常用函数}

### 2.1 draw_string_advanced

`draw_string_advanced` The function uses freetype to render text, supports Chinese, and the user can specify fonts

- Syntax

```
image.draw_string_advanced(x,y,char_size,str,[color, font])
```



- Parameters
  - `x, y` Starting point coordinates.
  - `char_size` Font size:
  - `str` The Chinese character is drawn
  - `color` The color of the text.
  - `font`: Path to font file
- Example

```
img.draw_string_advanced(10, 10, 32, "你好世界", color=(255, 0, 0))  # 绘制红色线
```



### 2.2 draw_line

`draw_line` The function can be implemented to draw a line on the image.

- Syntax

```
image.draw_line(x0, y0, x1, y1, color)
```



- Parameters
  - `x0, y0`: Starting point coordinates.
  - `x1, y1`: End coordinates.
  - `color`: Color of the line.
- Example

```
img.draw_line(10, 10, 100, 100, color=(255, 0, 0))  # Drawing the Red Line
```



### 2.3 draw_rectangle

`draw_rectangle` The function can be implemented to draw a rectangle on the image.

- Syntax

```
image.draw_rectangle(x, y, w, h, color, thickness=1)
```



- Parameters
  - `x, y`: Coordinates of the upper left corner of the rectangle.
  - `w, h`: Width and height of the rectangle.
  - `color`: Color of the rectangle.
  - `thickness`: The thickness of the rectangle border (default is 1).
- Example

```
img.draw_rectangle(20, 20, 50, 30, color=(0, 255, 0), thickness=2)  # Drawing a Green Rectangle
```



### 2.4 draw_circle

`draw_circle` The function can be implemented to draw a circle on the image.

- Syntax

```
image.draw_circle(x, y, r, color, thickness=1)
```



- Parameters
  - `x, y`: Circular coordinates.
  - `r`: Radius of the circle.
  - `color`: Color of the round.
  - `thickness`: The thickness of the rounded border (default 1).
- Example

```
    img.draw_circle(60, 60, 30, color=(0, 0, 255), thickness=3)  # Drawing a blue circle
```



### 2.5 draw_cross

`draw_cross` The function can be implemented to draw a cross crossing on the image.

- Syntax

```
image.draw_cross(x, y, color, size=5, thickness=1)
```



- Parameters
  - `x, y`: Intersection coordinates.
  - `color`: Crossing colors.
  - `size`: The size of the cross (default 5).
  - `thickness`: The thickness of the cross-section line (default 1).
- Example

```
    img.draw_cross(40, 40, color=(255, 255, 0), size=10, thickness=2)  # Drawing yellow crosses
```



### 2.6 draw_arrow

`draw_arrow` The function can be implemented to draw an arrow line on the image.

- Syntax

```
image.draw_arrow(x0, y0, x1, y1, color, thickness=1)
```



- Parameters
  - `x0, y0`: Starting point coordinates.
  - `x1, y1`: End coordinates.
  - `color`: The color of the arrows.
  - `thickness`: The thickness of the arrow line (default is 1).
- Example

```
img.draw_arrow(10, 10, 100, 100, color=(255, 0, 0), thickness=2)  # Drawing Red Arrows
```



### 2.7 draw_ellipse

`draw_ellipse` The function can be implemented to draw an ellipse on the image.

- Syntax

```
image.draw_ellipse(cx, cy, rx, ry, color, thickness=1)
```



- Parameters
  - `cx, cy`: Coordinates of the center of the ellipse.
  - `rx, ry`: Radius of the ellipse (x and y directions).
  - `color`: Color of the oval.
  - `thickness` The width of the oval border (default is 1).
- Example

```
img.draw_ellipse(60, 60, 30, 20, color=(0, 0, 255), thickness=3)  # Draw a blue oval
```



### 2.8 draw_image

`draw_image` The function can be implemented to draw another image on the current image.

- Syntax

```
image.draw_image(img, x, y, alpha=128, scale=1.0)
```



- Parameters
  - `img`: The image object to be drawn.
  - `x, y`: Draw the coordinates of the upper left corner of the location.
  - `alpha` Transparency (0-256).
  - `scale`: Scale ratio (default 1.0).
- Example

```
  overlay = image.Image("overlay.bmp")
  img.draw_image(overlay, 10, 10, alpha=128, scale=1.0)  # Draw overlay.bmp at (10, 10) position
```



### 2.9 draw_keypoints

`draw_keypoints` The function implements the drawing of key points on the image.

- Syntax

```
image.draw_keypoints(keypoints, size=10, color, thickness=1)
```



- Parameters
  - `keypoints`: List of critical points, each critical point being a (x, y) subset.
  - `size`: The size of the key points (default 10).
  - `color`: The color of the key points.
  - `thickness`: The thickness of the keypoint border (default 1).
- Example

```
keypoints = [(30, 30), (50, 50), (70, 70)]
img.draw_keypoints(keypoints, size=10, color=(255, 255, 0), thickness=2)  # Drawing Yellow Key Points
```



### 2.10 flood_fill

`flood_fill` The function implements a flood fill algorithm on an image, filling it with a specified color from a specified starting point.

- Syntax

```
image.flood_fill(x, y, color, threshold, invert=False, clear_background=False)
```



- Parameters
  - `x, y`: Starting point coordinates.
  - `color`: The color of the fill.
  - `threshold`: Fill threshold, indicating the permissible range of differences in color between the starting pixel and the neighbouring pixels.
  - `invert`: Boolean value, if True, reverses the fill condition.
  - `clear_background`: Boolean value, if True, clears the background outside the fill area.
- Example

```
img.flood_fill(30, 30, color=(255, 0, 0), threshold=30, invert=False, clear_background=False)  # Fill in red starting from (30, 30)
```



### 2.11 draw_string

`draw_string` The function can be implemented to draw strings on the image.

- Syntax

```
image.draw_string(x, y, text, color, scale=1)
```



- Parameters
  - `x, y` The first column of the string is the first column of the string.
  - `text` The string content to be plotted.
  - `color` The color of the string.
  - `scale` The default value is 1.
- Example

```
img.draw_string(10, 10, "Hello OpenMV", color=(255, 255, 255), scale=2)  # 绘制白色字符串
```

## 3. Code walkthrough {#3代码解析}

### Import the module {#导入模块}

```python
import time
import os
import sys

from media.sensor import Sensor, CAM_CHN_ID_0
from media.display import Display
from media.media import MediaManager
```

- **`time`**: Provides a delay function (e.g. `sleep_ms`）。
- **`os`**: for exit point management (`exitpoint()` Support for security interruption.
- **`sys`**: Used to print exception messages.
- **`media.sensor`**: Camera sensor interface, `Sensor` Types for controlling cameras, `CAM_CHN_ID_0` Indicates channel 0.
- **`media.display`**: Display module interface, `Display` Classes are used to initialize screens and display images.
- **`media.media`** Media Manager: Media manager, responsible for pool and buffer management.

---

### Parameter Configuration Area {#参数配置区}

```python
# -------------------------------
# Parameter Configuration Area
# -------------------------------

# Display mode selection: 'VIRT' virtual display, 'LCD' MIPI display, 'HDMI' HDMI switchboard
DISPLAY_MODE = "LCD"

# Set the display width and height according to the display mode
DISPLAY_CONFIG = {
    "VIRT": {"width": 1920, "height": 1080, "driver": Display.VIRT},
    "LCD":  {"width": 480,  "height": 360,  "driver": Display.AML020T},
}

# Get current display configuration
if DISPLAY_MODE not in DISPLAY_CONFIG:
    raise ValueError("不支持的 DISPLAY_MODE，请使用 'VIRT'、'LCD'")

config = DISPLAY_CONFIG[DISPLAY_MODE]
DISPLAY_WIDTH = config["width"]
DISPLAY_HEIGHT = config["height"]
DISPLAY_DRIVER = config["driver"]
```

- **Display mode selection**: By modifying variables `DISPLAY_MODE` Switchable output targets (virtual screen / LCD / HDMI).
- **Displaying the Configuration Dictionary**: Predefined resolutions and drive types for different display modes.
  - `VIRT`: Virtual display, resolution 1920x1080, for IDE preview.
  - `LCD`: MIPI screen, resolution 480x360, driver `AML020T`。
- **Parameter extraction**: Automatically obtains width, height and drive constants according to the selected mode.

---

### Main Program Entrance {#主程序入口}

```python
sensor = None
```

- Statement `sensor` Variable and initialized as `None`, for use in `finally` The security of the resources.

#### Exception protection and initialization {#异常保护与初始化}

```python
try:
    print("[INFO] 启动摄像头测试程序")

    # Initialization camera
    sensor = Sensor()
    sensor.reset()
```

- Use `try` Blocks capture possible anomalies (such as camera opening failures, memory shortages, etc.) and ensure that resources are released correctly.
- `Sensor()` Create a camera object.
- `reset()`: Reposition the camera, returning it to its default parameters.

#### Set Camera Properties {#设置摄像头属性}

```python
    # Set image output format and resolution
    sensor.set_framesize(width=DISPLAY_WIDTH, height=DISPLAY_HEIGHT, chn=CAM_CHN_ID_0)
    sensor.set_pixformat(Sensor.RGB888, chn=CAM_CHN_ID_0)
```

- `set_framesize`: Set the output image size to match the display resolution.
- `set_pixformat`: Set pixel format to RGB888 (24-bit true color).
- `chn=CAM_CHN_ID_0`: The specified configuration should be used for channel 0 (usually only one camera).

#### Initialization monitor {#初始化显示器}

```python
    # Initialization monitor
    Display.init(
        DISPLAY_DRIVER,
        width=DISPLAY_WIDTH,
        height=DISPLAY_HEIGHT,
        fps=60,
        to_ide=True  # Even physical screens can be synced to preview in the IDE
    )
```

- `Display.init`: Initializes the screen according to the display mode.
  - `DISPLAY_DRIVER`: specific drivers (e.g. `Display.AML020T`）。
  - `width` / `height`: Display resolution.
  - `fps=60`: Set display refresh rate (virtual screen valid).
  - `to_ide=True`: Sends the image to the IDE preview window at the same time for easy debugging.

#### Launch Media Manager {#启动媒体管理器}

```python
    # Launch Media Cache Manager
    MediaManager.init()
```

- Initialized media bottom-level resources (such as DMA buffers, display pools) must be called before display and camera capture.

#### Start the camera {#启动摄像头}

```python
    # Start camera capture
    sensor.run()
    print("[INFO] 摄像头已启动，分辨率: {}x{}".format(DISPLAY_WIDTH, DISPLAY_HEIGHT))
```

- `sensor.run()`: image data acquisition started, followed by `snapshot()` Get the frame.

---

### Main cycle: image acquisition and graph drawing {#主循环采集图像并绘制图形}

```python
    # Main cycle: image acquisition and graph drawing
    while True:
        os.exitpoint()  # Listening to IDE stop commands

        # Capture a frame of image
        img = sensor.snapshot(chn=CAM_CHN_ID_0)
```

- **Infinite loop**: Continuous acquisition and display.
- `os.exitpoint()`: Check exit signs (e.g. clicking the stop button in the IDE) to support safe exit.
- `sensor.snapshot()`: Capture a frame from camera channel 0, return `image` Subject.

#### Drawing graphics on images {#在图像上绘制图形}

```python
        # Image drawing content
        img.draw_rectangle(30, 30, 100, 50, color=(0, 255, 0), thickness=5)                 # Green Rectangle
        img.draw_circle(200, 250, 50, color=(255, 0, 0), thickness=3)                      # Red Circle
        img.draw_line(300, 250, 400, 200, color=(0, 0, 255), thickness=2)                  # Blue Line
        img.draw_string_advanced(50, 100, 32, "你好, DshanPI-AIMaix!",
                                 color=(255, 255, 0), scale=2)                              # Yellow string
        img.draw_cross(350, 300, color=(255, 255, 255), size=20, thickness=2)              # White Cross
```

- Various graphics are superimposed on the captured images:
  - **Rectangle**: upper left corner (30,30), width 100, height 50, green, line width 5.
  - **Circular**: Center (200, 250), radius 50, red, line width 3.
  - **Line segment**: Starting point (300,250) to end point (400,200), blue, line width 2.
  - **String**: position (50,100), font size 32, yellow, zoom 2x, support Chinese.
  - **Cross line**: Centre (350,300), white, size 20, line width 2.

#### Displaying images {#显示图像}

```python
        # Displaying images
        Display.show_image(img)
```

- Output the drawn image to the screen (according to `DISPLAY_MODE` (Set).

---

### Exceptional capture and resource release {#异常捕获与资源释放}

```python
except KeyboardInterrupt:
    print("[INFO] 用户中断退出")
except Exception as e:
    print("[ERROR] 运行异常：", e)
finally:
    print("[INFO] 正在清理资源...")
    if isinstance(sensor, Sensor):
        sensor.stop()
    Display.deinit()
    os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)
    time.sleep_ms(100)
    MediaManager.deinit()
    print("[INFO] 清理完成，程序退出")
```

- **`KeyboardInterrupt`**: Capture Ctrl+C interrupt, print friendly prompt.
- **`Exception`**: Capture all other exceptions and print error messages.
- **`finally`**: Resource release will be executed regardless of exceptions:
  - `sensor.stop()`: Stop camera acquisition.
  - `Display.deinit()`: Turn off the display device and release pins and memory.
  - `os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)`: Re-enable the system to enter sleep mode.
  - `time.sleep_ms(100)`: Ensure that the release operation is completed.
  - `MediaManager.deinit()`: Release the Media Manager buffer.

## 4. Example code {#4示例代码}

```
'''
本程序遵循GPL V3协议, 请遵循协议
实验平台: DshanPI CanMV
开发板文档站点	: https://eai.100ask.net/
百问网学习平台   : https://www.100ask.net
百问网官方B站    : https://space.bilibili.com/275908810
百问网官方淘宝   : https://100ask.taobao.com
'''
import time
import os
import sys

from media.sensor import Sensor, CAM_CHN_ID_0
from media.display import Display
from media.media import MediaManager

# -------------------------------
# Parameter Configuration Area
# -------------------------------

# Display mode selection: 'VIRT' virtual display, 'LCD' MIPI display, 'HDMI' HDMI switchboard
DISPLAY_MODE = "LCD"

# Set the display width and height according to the display mode
DISPLAY_CONFIG = {
    "VIRT": {"width": 1920, "height": 1080, "driver": Display.VIRT},
    "LCD":  {"width": 480,  "height": 360,  "driver": Display.AML020T},
}

# Get current display configuration
if DISPLAY_MODE not in DISPLAY_CONFIG:
    raise ValueError("不支持的 DISPLAY_MODE，请使用 'VIRT'、'LCD'")

config = DISPLAY_CONFIG[DISPLAY_MODE]
DISPLAY_WIDTH = config["width"]
DISPLAY_HEIGHT = config["height"]
DISPLAY_DRIVER = config["driver"]

# -------------------------------
# Main procedure
# -------------------------------

sensor = None

try:
    print("[INFO] 启动摄像头测试程序")

    # Initialization camera
    sensor = Sensor()
    sensor.reset()

    # Set image output format and resolution
    sensor.set_framesize(width=DISPLAY_WIDTH, height=DISPLAY_HEIGHT, chn=CAM_CHN_ID_0)
    sensor.set_pixformat(Sensor.RGB888, chn=CAM_CHN_ID_0)

    # Initialization monitor
    Display.init(
        DISPLAY_DRIVER,
        width=DISPLAY_WIDTH,
        height=DISPLAY_HEIGHT,
        fps=60,
        to_ide=True  # Even physical screens can be synced to preview in the IDE
    )

    # Launch Media Cache Manager
    MediaManager.init()

    # Start camera capture
    sensor.run()
    print("[INFO] 摄像头已启动，分辨率: {}x{}".format(DISPLAY_WIDTH, DISPLAY_HEIGHT))

    # Main cycle: image acquisition and graph drawing
    while True:
        os.exitpoint()  # Listening to IDE stop commands

        # Capture a frame of image
        img = sensor.snapshot(chn=CAM_CHN_ID_0)

        # Image drawing content
        img.draw_rectangle(30, 30, 100, 50, color=(0, 255, 0), thickness=5)                 # Green Rectangle
        img.draw_circle(200, 250, 50, color=(255, 0, 0), thickness=3)                      # Red Circle
        img.draw_line(300, 250, 400, 200, color=(0, 0, 255), thickness=2)                  # Blue Line
        img.draw_string_advanced(50, 100, 32, "你好, DshanPI-AIMaix!",
                                 color=(255, 255, 0), scale=2)                              # Yellow string
        img.draw_cross(350, 300, color=(255, 255, 255), size=20, thickness=2)              # White Cross

        # Displaying images
        Display.show_image(img)

except KeyboardInterrupt:
    print("[INFO] 用户中断退出")
except Exception as e:
    print("[ERROR] 运行异常：", e)
finally:
    print("[INFO] 正在清理资源...")
    if isinstance(sensor, Sensor):
        sensor.stop()
    Display.deinit()
    os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)
    time.sleep_ms(100)
    MediaManager.deinit()
    print("[INFO] 清理完成，程序退出")
```

## 5. Expected results {#5实验结果}

After the code is executed, the drawn shapes and texts can be seen on the display screen, as shown in the figure below.

![image-20260605105830391](../../../../../../docs/CanaanK230/part10/images/image-20260605105830391.png)
