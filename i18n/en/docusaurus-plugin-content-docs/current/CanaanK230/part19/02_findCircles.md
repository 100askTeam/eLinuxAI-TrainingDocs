---
boards: [CanMV_V3]
---
# Circle detection

## How it works {#实验原理}

This experiment uses the Hof round detection interface provided by cv_lite to detect circles in real time on images collected by cameras and to draw detected circles using an openmv mapping interface. The bottom of this experiment achieves a Hough Circle Transform based on OpenCV, which is entered to pass `to_numpy_ref()` Zero copies acquired `ulab.numpy.ndarray`: Grayscale Map Call `cv_lite.grayscale_find_circles` Color chart call. `cv_lite.rgb888_find_circles`。

### Hofmann ring transform {#霍夫圆变换基本原理}

A circle in an image can be described by three parameters: the centre coordinates and the radius.

$$
(x - x_c)^2 + (y - y_c)^2 = r^2
$$

So detecting a circle is essentially in the three-dimensional parameter space $(x_c, y_c, r)$ The classic Hof transform is a method of finding the most "voting" combinations in the image. The classic Hof transform is a method of finding the most "voting" combinations in the image. $(x_c, y_c, r)$ The local maximum value in the statistical aggregator is the detected circle. This poorly calculated vote is large, and therefore practically achieves the generalization of gradient-based improvements.

### OpenCV Two-stage method (HOUGH_GRADIENT) {#opencv-的两阶段法hough_gradient}

The cv_lite baseline call is for OpenCV `HoughCircles` Defaults `HOUGH_GRADIENT` Methodology, divided into two phases:

1. **Detection of the centre of the circle**: First calculate the gradient of the image with the Sobel operator to get the edge points and their gradient direction; then let each edge point be in the two-dimensional aggregator along its gradient direction $(x_c, y_c)$ The response value in the accumulator exceeds the threshold `param2` The local maximum value of the candidates is the candidate centre. Using gradient direction voting significantly reduces the computational effort.

2. **Estimated radius**: For each candidate centre, examine gradient information of the edge points around it, in `[minRadius, maxRadius]` Select the radius with the highest support within the range as the radius of the circle.

The meaning of each parameter is as follows:

- `dp`: ratio of accumulator resolution to image resolution (inverse), `dp=1` (a) Expressed at the same resolution as the original;
- `minDist`: The minimum distance between two centres of the circle to avoid the same circle being detected twice;
- `param1`: the high threshold (half of the low threshold) of the internal Canny edge detection, which determines which pixels participate in the vote;
- `param2`: Threshold of the circular accumulator, the smaller the easier the detection of circles (and more errors), the larger the stricter;
- `minRadius` / `maxRadius`: Limits the radius range of the detection circle, which can be used to filter out excessive or insufficient interference.

### Installation and data flow of cv_lite {#cv_lite-的封装与数据流}

The circle detection interface of cv_lite does not directly handle openmv's RGB565 `image` object, but receiver `ulab.numpy.ndarray`：

- using `img.to_numpy_ref()` The ndarray reference of the image buffer is obtained in zero copy mode, grayscale is single channel, color is RGB888 three channel;
- Grayscale maps are directly entered into Hof detection; RGB888 maps are converted to grayscale in the base layer before being detected (circle detection depends on grayscale gradients);
- The function returns a flat circular list of parameters `[x1, y1, r1, x2, y2, r2, ...]`, each of which describes a circle (centre x, y and radius r) for every 3 elements;
- The result is a 100% secure connection. `img.draw_circle()` Drawn on the original map, then by `Display.show_image()` Show.

Since ndarray shares the same memory as image, the entire capture -&#62; detection -&#62; drawing -&#62; display link does not need to be copied, thus it is more efficient than the native openmv link. `find_circles` There is a clear speed advantage (see speed comparison in the cv_lite overview).

## Code walkthrough {#代码解析}

The processing process for the two examples (greyscale and color) is basically the same, with only differences in pixel format, detection function called, and drawing color. The key steps are discussed below.

### Import the module {#导入模块}

```
import cv_lite               # cv_lite extension module (including circle detection function)
import ulab.numpy as np      # NumPy-like ndarray for MicroPython
from media.sensor import *   # Camera interface
from media.display import *  # Display interface
from media.media import *    # Media Resource Manager
```

- **`cv_lite`**: Available `grayscale_find_circles` / `rgb888_find_circles` etc. based on OpenCV acceleration interface;
- **`ulab.numpy`** NumPy library under MicroPython. `to_numpy_ref()` The returned ndarray is of that type, as input to cv_lite;
- `media.sensor` / `media.display` / `media.media` OpenMV: openmv-style camera, display and media management interface for capture and display.

### Initializing Camera and Display {#初始化摄像头与显示}

```
image_shape = [480, 640]  # Height x width
sensor = Sensor(id=0, width=1280, height=720, fps=90)
sensor.reset()
sensor.set_framesize(width=image_shape[1], height=image_shape[0])
sensor.set_pixformat(Sensor.GRAYSCALE)   # Grayscale example
# sensor.set_pixformat(Sensor.RGB888)    # Color examples

Display.init(Display.ST7701, width=image_shape[1], height=image_shape[0], to_ide=True, quality=50)
sensor.run()
```

- **`image_shape = [480, 640]`**: Processing the image with height × width of 480×640, which is then used both for setting frame size and as input to the cv_lite detection function;
- **`Sensor(...)`**: Create camera object, `set_framesize` Set the output frame to 640×480, `set_pixformat` Set pixel format - grayscale example `Sensor.GRAYSCALE` Colored examples. `Sensor.RGB888`；
- **`Display.init(Display.ST7701, ...)`**: initialized 3.5-inch LCD, `to_ide=True` And then it's going back to the IDE. `quality` Compression quality for JPEG;
- **`sensor.run()`**: Start camera capture.

### Hof Circle Detection Parameters {#霍夫圆检测参数}

```
dp = 1            # Accumulator resolution ratio
minDist = 20      # Minimum distance to the center
param1 = 80       # Canny High Threshold
param2 = 20       # Accumulator threshold
minRadius = 10    # Radius of the smallest circle
maxRadius = 50    # Maximum radius of circle
```

These 6 parameters correspond to OpenCV `HoughCircles` The following parameters are used to determine the thermal conductivity of the material: `dp` Control accumulator resolution, `minDist` Prevent repeated inspection of the same circle, `param1`/`param2` The edge extraction and the center determination, respectively, `minRadius`/`maxRadius` Limit radius range. In real scenarios adjustable to the size and number of circles, e.g. increase `minRadius` Small area interference can be filtered.

### Get image ndarray reference (zero copies) {#获取图像-ndarray-引用零拷贝}

```
img = sensor.snapshot()
img_np = img.to_numpy_ref()
```

- **`sensor.snapshot()`**: Capture a frame and return an OpenMV `image` (a) The target group;
- **`img.to_numpy_ref()`**: returns a zero copy of the reference to the same sensor buffer `ulab.numpy.ndarray`(Grayscale is single-channel, color is RGB888) as input for the cv_lite detection function. This step is extremely time-saving because pixel data is not duplicated.

### Calling cv_lite circle detection {#调用-cv_lite-圆检测}

```
# Grayscale map
circles = cv_lite.grayscale_find_circles(
    image_shape, img_np, dp, minDist, param1, param2, minRadius, maxRadius
)
# Color chart
circles = cv_lite.rgb888_find_circles(
    image_shape, img_np, dp, minDist, param1, param2, minRadius, maxRadius
)
```

- First parameter `image_shape` Gives the height and width of the image, `img_np` For input ndarray, followed by the 6 parameters of the Hof Circle;
- Grayscale Map Call `grayscale_find_circles` RGB888 graph call `rgb888_find_circles`(The bottom layer will be grayscaled before Hof test);
- Return value `circles` A flat list in the format `[x1, y1, r1, x2, y2, r2, ...]` Each of the three elements describes a circle (centre x, y and radius r).

### Go around and draw a circle {#遍历并绘制圆}

```
for i in range(0, len(circles), 3):
    x = circles[i]
    y = circles[i + 1]
    r = circles[i + 2]
    img.draw_circle(x, y, r, color=(255, 255, 0), thickness=2)  # Grayscale example: Yellow
    # img.draw_circle(x, y, r, color=(255, 0, 0), thickness=2)  # Color example: Red
```

- Since the return list is a circle for every 3 elements, the loop is removed in steps of 3 `x, y, r`；
- **`img.draw_circle(x, y, r, ...)`** The circle is drawn on the original graph using the OpenMV drawing interface, grayscale examples are yellow, color examples are red, `thickness` Line width;
- Drawing operations in the original `image` On object (shares memory with ndarray), so the detection results are reflected directly in the display.

### Display and frame rate {#显示与帧率}

```
Display.show_image(img)
gc.collect()
print("findcircles:", clock.fps())
```

- **`Display.show_image(img)`**: outputs the image with the rounded frame to LCD and IDE;
- **`gc.collect()`**: Reclaim memory per frame, avoiding memory fragmentation over long runs;
- **`clock.fps()`**: Prints real-time frame rate, for easy observation of cv_lite relative to openmv native `find_circles` The speed of the light.

The end of the example `sensor.stop()`、`Display.deinit()` The code for releasing resources is used to recover camera and display resources when scripts stop.

## Reference code {#参考代码}

### Gray map detection {#灰图检测}

```
'''
本程序遵循GPL V3协议, 请遵循协议
实验平台: DshanPI CanMV
开发板文档站点	: https://eai.100ask.net/
百问网学习平台   : https://www.100ask.net
百问网官方B站    : https://space.bilibili.com/275908810
百问网官方淘宝   : https://100ask.taobao.com
'''
# ============================================================
# MicroPython Hof Circle Detection Test Code (using cv_lite extension)
# Hough Circle Detection Test using cv_lite extension
# ============================================================

import time, os, sys, gc
from machine import Pin
from media.sensor import *   # Camera interface
from media.display import *  # Display interface
from media.media import *    # Media Manager
import _thread
import cv_lite               # cv_lite extension module (including circle detection function)
import ulab.numpy as np      # NumPy-like ndarray for MicroPython

'''
本程序遵循GPL V3协议, 请遵循协议
实验平台: DshanPI CanMV
开发板文档站点	: https://eai.100ask.net/
百问网学习平台   : https://www.100ask.net
百问网官方B站    : https://space.bilibili.com/275908810
百问网官方淘宝   : https://100ask.taobao.com
'''
# -------------------------------
# Image resolution
# -------------------------------
image_shape = [480, 640]  # Height x Width

# -------------------------------
# Initialize camera
# -------------------------------
sensor = Sensor(id=0, width=1280, height=720,fps=90)
sensor.reset()
sensor.set_framesize(width=image_shape[1], height=image_shape[0])
sensor.set_pixformat(Sensor.GRAYSCALE)  # Set to grayscale image output / Grayscale mode

# --------------------------------------
# Initialized Display Module (IDE Virtual Display Mode)
# Initialize display (IDE virtual mode)
# --------------------------------------
#Display.init(Display.VIRT, width=image_shape[1], height=image_shape[0], to_ide=True, quality=50)
Display.init(Display.ST7701, width=image_shape[1], height=image_shape[0], to_ide=True, quality=50)

# -------------------------------
# Init media manager
# -------------------------------

sensor.run()

# -------------------------------
# Start FPS timer
# -------------------------------
clock = time.clock()

# -------------------------------
# Hough circle detection parameters
# -------------------------------
dp = 1            # Inverse ratio of resolution
minDist = 20      # Minimum distance between centers
param1 = 80       # Upper threshold for Canny edge detector
param2 = 20       # Accumulator threshold for center detection
minRadius = 10    # Minimum radius to detect
maxRadius = 50    # Maximum radius to detect

# -------------------------------
# Main loop
# -------------------------------
while True:
    clock.tick()

    # Capture a frame
    img = sensor.snapshot()
    img_np = img.to_numpy_ref()  # Get image data reference

    # Detect circles using Hough Transform
    # Returns in the format: [x1, y1, r1, x2, y2, r2, ...]
    circles = cv_lite.grayscale_find_circles(
        image_shape, img_np,
        dp, minDist,
        param1, param2,
        minRadius, maxRadius
    )

    # Draw each detected circle
    for i in range(0, len(circles), 3):
        x = circles[i]
        y = circles[i + 1]
        r = circles[i + 2]
        img.draw_circle(x, y, r, color=(255, 255, 0), thickness=2)  # Yellow circle

    # Show processed image
    Display.show_image(img)

    # Cleanup and print FPS
    gc.collect()
    print("findcircles:", clock.fps())

# -------------------------------
# Cleanup on exit
# -------------------------------
sensor.stop()
Display.deinit()
os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)
time.sleep_ms(100)
```



### Color image detection {#彩图检测}

```
'''
本程序遵循GPL V3协议, 请遵循协议
实验平台: DshanPI CanMV
开发板文档站点	: https://eai.100ask.net/
百问网学习平台   : https://www.100ask.net
百问网官方B站    : https://space.bilibili.com/275908810
百问网官方淘宝   : https://100ask.taobao.com
'''
# ============================================================
# MicroPython test code for RGB888 Hofman Circle detection based on cv_lite
# RGB888 Hough Circle Detection Test using cv_lite extension
# ============================================================

import time, os, sys, gc
from machine import Pin
from media.sensor import *    # Camera interface / Camera interface
from media.display import *   # Display interface / Display interface
from media.media import *     # Media Manager / Media Manager
import _thread
import cv_lite                # cv_lite extension
import ulab.numpy as np       # MicroPython Class NumPy Library

# -------------------------------
# Image resolution
# -------------------------------
image_shape = [480, 640]  # Height x Width

# -------------------------------
# Initialize camera (RGB888 format)
# -------------------------------
sensor = Sensor(id=0, width=1280, height=720,fps=90)
sensor.reset()
sensor.set_framesize(width=image_shape[1], height=image_shape[0])
sensor.set_pixformat(Sensor.RGB888)  # Set RGB888 pixel format

# -------------------------------
# Initialize display (IDE virtual output)
# -------------------------------
#Display.init(Display.VIRT, width=image_shape[1], height=image_shape[0], to_ide=True, quality=100)
Display.init(Display.ST7701, width=image_shape[1], height=image_shape[0], to_ide=True, quality=100)

# -------------------------------
# Initialize media manager
# -------------------------------

sensor.run()

# -------------------------------
# Start FPS timer
# -------------------------------
clock = time.clock()

# -------------------------------
# Hough Circle parameters
# -------------------------------
dp = 1           # Inverse ratio of accumulator resolution
minDist = 30     # Minimum distance between detected centers
param1 = 80      # Higher threshold for Canny edge detection
param2 = 20      # Threshold for center detection in accumulator
minRadius = 10   # Minimum circle radius
maxRadius = 50   # Maximum circle radius

# -------------------------------
# Main loop
# -------------------------------
while True:
    clock.tick()

    # Capture a frame
    img = sensor.snapshot()
    img_np = img.to_numpy_ref()  # Get RGB888 ndarray reference

    # Calls the Hof circle detection function with the cv_lite extension, returning a list of circle parameters [x, y, r, ...]
    circles = cv_lite.rgb888_find_circles(
        image_shape, img_np, dp, minDist, param1, param2, minRadius, maxRadius
    )

    # Go through the detected circles and draw a circular box
    for i in range(0, len(circles), 3):
        x = circles[i]
        y = circles[i + 1]
        r = circles[i + 2]
        img.draw_circle(x, y, r, color=(255, 0, 0), thickness=2)  # Red Circle

    # Display image with circles drawn
    Display.show_image(img)

    # Garbage collect
    gc.collect()

    # Print Frame Rate / Print FPS
    print("findcircles:", clock.fps())

# -------------------------------
# Cleanup on exit
# -------------------------------
sensor.stop()
Display.deinit()
os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)
time.sleep_ms(100)
```



## Expected results {#实验结果}

Runs the example code in CanMV IDE, and a circle (with a greyscale and a red colour sample) is marked on the images collected by the camera, while a real-time frame rate is printed at the serial. If there is an error or a leak check, the log round parameters can be adjusted to the actual scene: `minRadius` Filtering small area interference, enlarging `param2` Increase the accuracy of the center determination to reduce errors and reduce the detection of blurred circles, `minDist` Used to avoid the same circle being detected twice.

