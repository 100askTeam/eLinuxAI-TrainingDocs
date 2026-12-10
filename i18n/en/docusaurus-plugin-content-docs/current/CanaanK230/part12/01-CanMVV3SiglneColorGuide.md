---
sidebar_position: 1
boards: [CanMV_V3]
---
# Single-color detection

## 1. Objective {#1实验目的}

Learn K230 to recognize specified colors in the picture.

## 2. How it works {#2实验原理}

Each pixel of the image is judged: whether it meets a certain color range (threshold)—which is considered to be the target color.

```
blobs = img.find_blobs([thresholds], area_threshold=area_threshold, pixels_threshold=pixels_threshold, merge=True, margin=0)
```

**Parameters**

- thresholds: This is a list of color ranges used to define the color range of the spot to be searched for. Usually a subset of two or three elements. For example, `(100, 200, -64, 127, -128, 127)` Denotes the range in the HSV color space, where the first and second values are Hue, the third and fourth values are Saturation, and the last two values are Value.
- area_threshold: The area threshold of the spot. Only spots with an area greater than this value are returned. The default value is 0.
- pixels_threshold: The pixels threshold of the spot. Only spots containing more pixels than this value are returned. The default value is 0.
- merge: Whether to merge adjacent spots. Set to `True` The adjacent spots will be combined into one large spot; set to `False` The default value is `True`。
- margin: The margin used when merging spots. Set to a positive integer, indicating the maximum distance when merging spots. Default is 0.

**Return value**

`find_blobs` The function returns a list of spots containing information. Each spot is a `Blob` An object, usually containing the following attributes:

- `cx` and `cy`: Central coordinates of the spot.
- `x` and `y`: Coordinates of the upper left corner of the spot.
- `w` and `h`: Width and height of the spot.
- `area`: Area of the spot (number of pixels).

## 3. Code walkthrough {#3代码解析}

### Color Threshold Definition {#颜色阈值定义}

```
thresholds = [
    (30, 100, 15, 127, 15, 127),  # Red
    (30, 100, -64, -8, 50, 70),   # Green
    (0, 40, 0, 90, -128, -20)     # Blue
]
```

Define the threshold for color recognition, formatted under the Lab color space `(L_min, L_max, A_min, A_max, B_min, B_max)`。

Each subset represents a color range, `find_blobs()` It is used to extract the blob in the image that satisfies this range.

### Camera initialization {#摄像头初始化}

```
sensor = Sensor(width=DETECT_WIDTH, height=DETECT_HEIGHT)
sensor.reset()
sensor.set_framesize(width=DETECT_WIDTH, height=DETECT_HEIGHT)
sensor.set_pixformat(Sensor.RGB565)
```

- (a) Inspect camera objects and specify output resolution;
- `reset()`: reset camera, load default configuration;
- `set_framesize()`: Set the output image resolution;
- `set_pixformat()`: Set the output format to RGB565 (suitable for display and processing).

### Display device initialization {#显示设备初始化}

```
Display.init(Display.ST7701, to_ide=True)
```

Initialized LCD display (using ST7701 driver) outputs to IDE buffer area for debugging.

```
MediaManager.init()
```

Initializing the media resource manager, handling bottom-level resources such as image caches, memory pools.

### Start image acquisition {#启动图像采集}

```
sensor.run()
```

### Get the current image frame {#获取当前图像帧}

```
    img = sensor.snapshot()
```

### Find the color {#查找颜色}

```
    blobs = img.find_blobs([thresholds[0], thresholds[1], thresholds[2]])
    #blobs = img.find_blobs([thresholds[0]]) #Detect red
    #blobs = img.find_blobs([thresholds[1]]) #Detect Green
    #blobs = img.find_blobs([thresholds[2]]) #Detect blue
```

Search in images **Red Green Blue** Blob of three colors;

You can also identify only one color by annoting/unannoting.

```
    if blobs:
        for b in blobs:
            img.draw_rectangle(b[0:4], thickness=4)
            img.draw_cross(b[5], b[6], thickness=2)
```

If a blob is found, draw a rectangle and a cross-centered marker;

`b[0:4]` It's rectangular. `x, y, w, h`；

`b[5], b[6]` The blob is a static object. `cx, cy`。

### Displaying results {#显示结果}

```
 Display.show_image(img)
```

Draws the image onto the LCD screen.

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
import time, os, sys

from media.sensor import *  # Import Camera-Related Interfaces
from media.display import *  # Import Display Related Interface
from media.media import *  # Import media resources related interface

DETECT_WIDTH = 640  # Set the width of the detection image
DETECT_HEIGHT = 480  # Set the height of the detection image

# Colour recognition threshold (L minimum, L maximum, A minimum, A maximum, B minimum, B maximum)
# The following threshold subset is used to identify red, green, and blue. You can adjust these thresholds as needed to improve the recognition effect.
thresholds = [
    (30, 100, 15, 127, 15, 127),  # Red threshold
    (30, 100, -64, -8, 50, 70),   # Green threshold
    (0, 40, 0, 90, -128, -20)     # Blue threshold
]

sensor = None  # Camera object

try:
    # Create and initialize camera objects
    sensor = Sensor(width=DETECT_WIDTH, height=DETECT_HEIGHT)
    sensor.reset()  # Reset camera settings
    sensor.set_framesize(width=DETECT_WIDTH, height=DETECT_HEIGHT)  # Set Frame Size
    sensor.set_pixformat(Sensor.RGB565)  # Set image format to RGB565

    # Initialized display equipment, using LCD monitors
    Display.init(Display.ST7701, width=DETECT_WIDTH, height=DETECT_HEIGHT, to_ide=True)

    # Media Resource Manager
    MediaManager.init()

    # Start camera capture
    sensor.run()

    # Initialization frame rate timer
    clock = time.clock()

    while True:
        clock.tick()  # Timing at the start of each frame

        # Get the current image frame
        img = sensor.snapshot()

        # Find blobs that meet the color threshold, detecting red, green and blue respectively
        blobs = img.find_blobs([thresholds[0], thresholds[1], thresholds[2]])
        #blobs = img.find_blobs([thresholds[0]]) #Detect red
        #blobs = img.find_blobs([thresholds[1]]) #Detect Green
        #blobs = img.find_blobs([thresholds[2]]) #Detect blue

        # Draw rectangles and cross lines if blobs are detected
        if blobs:
            for b in blobs:
                img.draw_rectangle(b[0:4], thickness=4)  # Drawing a Rectangle Box
                img.draw_cross(b[5], b[6], thickness=2)  # Drawing cross line markers

        # FPS displayed in the upper left corner of the image
        img.draw_string_advanced(0, 0, 30, 'FPS: ' + str("%.3f" % (clock.fps())), color=(255, 255, 255))

        # Displaying images to screen
        Display.show_image(img)

        # Print current FPS
        print(clock.fps())

except KeyboardInterrupt as e:
    print(f"用户停止")
except BaseException as e:
    print(f"异常发生：'{e}'")
finally:
    # Stop camera capture
    if isinstance(sensor, Sensor):
        sensor.stop()

    # Turn off the display
    Display.deinit()

    # Freeing up media resources
    MediaManager.deinit()
```



## 5. Expected results {#5实验结果}

After executing the code, the detected color blocks can be seen on the display screen.

![image-20250422172113072](../../../../../../docs/CanaanK230/part12/${images}/image-20250422172113072.png)