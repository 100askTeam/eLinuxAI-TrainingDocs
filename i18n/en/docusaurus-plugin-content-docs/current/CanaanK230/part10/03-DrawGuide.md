---
sidebar_position: 3

exclude_boards: [AIMaix,CanMV_V3]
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

###  Import the module {#导入模块}

```
import time
import os
import sys

from media.sensor import Sensor, CAM_CHN_ID_0
from media.display import Display
from media.media import MediaManager
```

`time`: Provides delay, time functions (e.g. `sleep_ms()`）。

`os`: system functions, e.g. `exitpoint()` Used for IDE stop button detection.

`sys`: Not currently used, can be used for path modifications, exceptions, etc.

`media.sensor`: Camera Sensor Interface, `CAM_CHN_ID_0` Indicates channel 0.

`media.display`: Responsible for image in LCD/HDMI/VIRT Display the output.

`media.media` Media Buffer Manager: Media buffer manager, controls the cache life cycle of image frames.

### Display mode configuration {#显示模式配置}

```
DISPLAY_MODE = "LCD"
```

Three models: `VIRT`(Virtual USB display), `LCD`(3.1-inch MIPI screen), `HDMI`(Transfer board output).

```
DISPLAY_CONFIG = {
    "VIRT": {"width": 1920, "height": 1080, "driver": Display.VIRT},
    "LCD":  {"width": 800,  "height": 480,  "driver": Display.ST7701},
    "HDMI": {"width": 1920, "height": 1080, "driver": Display.LT9611}
}
```

Dictionary definitions of resolution and drive types under the three modes facilitate expansion and switching.

```
if DISPLAY_MODE not in DISPLAY_CONFIG:
    raise ValueError("不支持的 DISPLAY_MODE，请使用 'VIRT'、'LCD' 或 'HDMI'")
```

Prevent illegal input patterns.

```
config = DISPLAY_CONFIG[DISPLAY_MODE]
DISPLAY_WIDTH = config["width"]
DISPLAY_HEIGHT = config["height"]
DISPLAY_DRIVER = config["driver"]
```

Unpack the dictionary configuration, get the current display width and height and drive.

### Initialization and Operation {#初始化与运行}

```
sensor = None
```

Pre-define the sensor variable to free up resources in finally.

###  Camera initialization {#摄像头初始化}

```
sensor = Sensor(id=2)
sensor.reset()
```

- Initializes a camera object with sensor ID 2.
- `reset()` The register is reset to its default state.

```
sensor.set_framesize(width=DISPLAY_WIDTH, height=DISPLAY_HEIGHT, chn=CAM_CHN_ID_0)
sensor.set_pixformat(Sensor.RGB888, chn=CAM_CHN_ID_0)
```

Set output resolution and color format (RGB888, 24-bit true color).

The camera is specified **Channel 0**。

### Initialization Display Module {#初始化显示模块}

```
Display.init(
    DISPLAY_DRIVER,
    width=DISPLAY_WIDTH,
    height=DISPLAY_HEIGHT,
    fps=60,
    to_ide=True
)
```

Initialized display equipment (MIPI/HDMI/VIRT）。

`to_ide=True` Indicates that even physical screens allow images to be seen on the IDE side (for preview during development).

### Media Buffer System {#启动媒体缓冲系统}

```
MediaManager.init()
```

Internal initialization DMA, BufferPool, etc., used to manage image frame transfer and release.

### Start image acquisition {#启动图像采集}

```
sensor.run()
print("[INFO] 摄像头已启动，分辨率: {}x{}".format(DISPLAY_WIDTH, DISPLAY_HEIGHT))
```

The acquisition thread is initiated and real-time image capture begins.

### Image Acquisition and Mapping {#图像采集与绘图}

```
while True:
    os.exitpoint()  # IDE Stop Button Monitoring
```

K230 IDE Provided `exitpoint()` The "stop" button is used to check whether the application is being stopped.

```
    img = sensor.snapshot(chn=CAM_CHN_ID_0)
```

Capture a frame image on channel 0 (the data structure is an image object, containing a buffer internally).

### Image drawing {#图像绘制}

```
    img.draw_rectangle(30, 30, 100, 50, color=(0, 255, 0), thickness=5)
```

Draw a green rectangle (start points 30,30, width 100, height 50, line width 5).

```
    img.draw_circle(200, 350, 50, color=(255, 0, 0), thickness=3)
```

Draw a red circle, centered on (200, 350) and radius 50.

```
    img.draw_line(300, 350, 400, 200, color=(0, 0, 255), thickness=2)
```

Draw a straight line with starting points (300, 350) and ending points (400, 200), color blue, line width 2.

```
img.draw_string_advanced(50, 100, 32, "你好, 东山派K230-CanMV开发板!",
                         color=(255, 255, 0), scale=2)
```

Draw text, position (50, 100), font size 32, color yellow, magnified twice.

```
img.draw_cross(400, 340, color=(255, 255, 255), size=20, thickness=2)
```

Draw a cross-star, position (400, 340), color white, cross-line length 20, (half the length of the center extending to both sides), so total length is 40 pixels, pixel width is 2.

### Display an image {#图像显示}

```
Display.show_image(img)
```

The image will be modified `img` Sends to the display module, which displays on the screen or in the IDE view.

### Program termination and cleanup {#程序结束与清理}

```
except KeyboardInterrupt:
    print("[INFO] 用户中断退出")
except Exception as e:
    print("[ERROR] 运行异常：", e)
```

Capture interrupt signals (e.g. Ctrl+C) or other exceptions and process them.

### Clearing resources {#清理资源}

```
if isinstance(sensor, Sensor):
    sensor.stop()
```

Shut down the camera capture thread and release its DMA or cache resources.

```
Display.deinit()
os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)
time.sleep_ms(100)
```

- Stop the display
- Notify IDE to Hibernate (Safe Exit)
- A little delay.

```
MediaManager.deinit()
```

Release media buffer

Finally print exit message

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
    "LCD":  {"width": 800,  "height": 480,  "driver": Display.ST7701},
    "HDMI": {"width": 1920, "height": 1080, "driver": Display.LT9611}
}

# Get current display configuration
if DISPLAY_MODE not in DISPLAY_CONFIG:
    raise ValueError("不支持的 DISPLAY_MODE，请使用 'VIRT'、'LCD' 或 'HDMI'")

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
    sensor = Sensor(id=2)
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
        img.draw_circle(200, 350, 50, color=(255, 0, 0), thickness=3)                      # Red Circle
        img.draw_line(300, 350, 400, 200, color=(0, 0, 255), thickness=2)                  # Blue Line
        img.draw_string_advanced(50, 100, 32, "你好, 东山派K230-CanMV开发板!",
                                 color=(255, 255, 0), scale=2)                              # Yellow string
        img.draw_cross(400, 340, color=(255, 255, 255), size=20, thickness=2)              # White Cross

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

![image-20250422151455950](../../../../../../docs/CanaanK230/part10/${images}/image-20250422151455950.png)
