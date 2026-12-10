---
boards: [CanMV_V3]
---
# Rectangle detection

## How it works {#实验原理}

The experiment uses the rectangle detection interface provided by cv_lite to detect rectangles in real time on the camera captured image and draw the detected rectangle box using the drawing interface of openmv. The underlying implementation follows the classic OpenCV "polygon fit + angle constraint" rectangle detection idea, input as through `to_numpy_ref()` Zero copies acquired `ulab.numpy.ndarray`: Grayscale Map Call `cv_lite.grayscale_find_rectangles` Color chart call. `cv_lite.rgb888_find_rectangles`。

### Basic ideas {#基本思路}

The rectangle is a special polygon that is "quad and all four corners are close to right angles", so the detection rectangle can be converted to: first extract the closed contour from the image, then approximate the contour to polygon, and finally filter out those polygons that have "number of vertices 4, area sufficiently large, and each inner corner close to 90 °". The specific process is as follows:

1. **Pre-treatment and Edge Extraction**: Gaussian blurring first (nuclear size) `gaussian_blur_size` Noise, then use Canny. `canny_thresh1` / `canny_thresh2` The color maps are gradient-combined on multiple channels to make full use of color information;
2. **Contour extraction**: The edge map `findContours`, obtaining all closed profiles;
3. **Polygonal fit**: Douglas-Peucker algorithm for each profile (`approxPolyDP` The fold line is closer, the accuracy is closer. `epsilon = 轮廓周长 × approx_epsilon`。`approx_epsilon` The smaller, the more finely fitted and the more detailed vertices are retained; the larger, the easier it is to simplify to a less verticial polygon;
4. **Geometric screening**: Retention of outlines that meet the following conditions --
   - The number of vertices after adjustment is 4;
   - Area greater than `area_min_ratio × 图像总面积` filtering out noise blocks that are too small;
   - Calculate the cosine of two adjacent side angles and take the maximum value if its absolute value is less than `max_angle_cos` The four corners are considered to be close to right angles and are determined to be rectangles. `max_angle_cos` The smaller, the stricter the requirement (the closer to the standard rectangle);
5. **Output**: Each detected rectangle connects to its external rectangle `[x, y, w, h]` Returns (left upper corner coordinates and width height), all rectangles flattened to `[x0, y0, w0, h0, x1, y1, w1, h1, ...]`。

### Angle cosine discrimination {#角度余弦判别}

The key to determining whether a quadrangle is a rectangle is whether the internal angles are 90°. $\vec{a}$、$\vec{b}$The remaining strings are:

$$
\cos\theta = \frac{\vec{a} \cdot \vec{b}}{|\vec{a}|\,|\vec{b}|}
$$

when $\theta = 90°$ Time $\cos\theta = 0$The algorithm therefore calculates the cosine at each vertex and takes its maximum absolute value, as long as it is less than the threshold. `max_angle_cos` The four corners are close enough to each other to form a right angle. `max_angle_cos` The smaller the size, the smaller the allowable angle deviation and the more accurate the detection.

### Installation and data flow of cv_lite {#cv_lite-的封装与数据流}

Rectangular detection interface for cv_lite `ulab.numpy.ndarray` returns a flat rectangular list of parameters:

- using `img.to_numpy_ref()` The ndarray reference of the input image is obtained in zero copy, grayscale is single channel, color is RGB888 three channel;
- Grayscale maps are directly input into the inspection process; RGB888 maps are gradient-based on multichannels to use color information;
- Return value `rects` as `[x, y, w, h, ...]`, each 4 elements describes a rectangle with an openmv `img.draw_rectangle()` Drawn on the original drawing and then displayed.

Since ndarray shares the same memory as image, the entire capture -&#62; detection -&#62; drawing -&#62; display link does not need to be copied, thus being native compared to openmv `find_rectangles` There is a clear speed advantage (see speed comparison in the cv_lite overview).
## Code walkthrough {#代码解析}
The processing process for the two examples (greyscale and color) is basically the same, but differs in the pixel format, the detection function called, the drawing color and the default values of individual parameters.

### Import the module {#导入模块}

```
import cv_lite                 # cv_lite extension module
import ulab.numpy as np        # MicroPython NumPy Library
from media.sensor import *     # Camera interface
from media.display import *    # Display interface
from media.media import *      # Media Resource Manager
```

- **`cv_lite`**: Available `grayscale_find_rectangles` / `rgb888_find_rectangles` etc. based on OpenCV acceleration interface;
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
sensor.again(20.0)                        # Optional: adjusted gain (greyscale example)

Display.init(Display.ST7701, width=image_shape[1], height=image_shape[0], to_ide=True, quality=100)
sensor.run()
```

- **`image_shape = [480, 640]`**: Processing the image with height × width of 480×640, which is then used both for setting frame size and as input to the cv_lite detection function;
- **`Sensor(...)`**: Create camera object, `set_framesize` Set the output frame to 640×480, `set_pixformat` Set pixel format -- grayscale example `Sensor.GRAYSCALE` Colored examples. `Sensor.RGB888`；
- **`sensor.again(20.0)`**: Optional analog gain setting for adjusting the image brightness/contrast (used in grayscale example, adjusted as required);
- **`Display.init(Display.ST7701, ...)`**: initialized 3.5-inch LCD, `to_ide=True` And then it's going back to the IDE. `quality` Compression quality for JPEG;
- **`sensor.run()`**: Start camera capture.

### Rectangular detection parameters {#矩形检测参数}

```
canny_thresh1      = 50        # Canny Edge Detection Low Threshold
canny_thresh2      = 150       # Canny Edge Detection High Threshold
approx_epsilon     = 0.04      # Polygon Fit Accuracy Ratio
area_min_ratio     = 0.001     # Minimum area ratio (to total image area)
max_angle_cos      = 0.3       # Maximum angle cosine (the smaller the closer to the rectangle)
gaussian_blur_size = 5         # Gaussian fuzzy nucleus size (odd)
```

These 7 parameters correspond to the steps in the rectangular detection process (for meaning see "Experimental principles"):

- `canny_thresh1` / `canny_thresh2` Canny double threshold, controlling the strength and weakness of edge extraction;
- `gaussian_blur_size`: Gaussian blur core size (odd) for denoise before edge extraction;
- `approx_epsilon`: polygonal fit accuracy, `epsilon = 轮廓周长 × approx_epsilon` The smaller the finer;
- `area_min_ratio`: Minimum area as a proportion of the total image area, filtering out noise blocks that are too small;
- `max_angle_cos`: Maximum allowable value of the cosine of adjacent sides, the smaller the requirement the closer to the standard rectangle. Note that 0.3 is used for grayscale examples and 0.5 for color examples, which can be loosely adjusted to suit the scenario.

During actual debugging, the Canny threshold can be reduced and increased appropriately if leakage is high `max_angle_cos` If the errors are numerous, reverse adjustment is made and the `area_min_ratio` Filter the pieces.

### Get image ndarray reference (zero copies) {#获取图像-ndarray-引用零拷贝}

```
img = sensor.snapshot()
img_np = img.to_numpy_ref()
```

- **`sensor.snapshot()`**: Capture a frame and return an OpenMV `image` (a) The target group;
- **`img.to_numpy_ref()`**: returns a zero copy of the reference to the same sensor buffer `ulab.numpy.ndarray`(Grayscale is single-channel, color is RGB888) as input for the cv_lite detection function. This step is extremely time-saving because pixel data is not duplicated.

### Calling cv_lite Rectangle Detection {#调用-cv_lite-矩形检测}

```
# Grayscale map
rects = cv_lite.grayscale_find_rectangles(
    image_shape, img_np,
    canny_thresh1, canny_thresh2, approx_epsilon,
    area_min_ratio, max_angle_cos, gaussian_blur_size
)
# Color chart
rects = cv_lite.rgb888_find_rectangles(
    image_shape, img_np,
    canny_thresh1, canny_thresh2, approx_epsilon,
    area_min_ratio, max_angle_cos, gaussian_blur_size
)
```

- First parameter `image_shape` Gives the height and width of the image, `img_np` For input ndarray, followed by 7 test parameters in sequence;
- Grayscale Map Call `grayscale_find_rectangles` RGB888 graph call `rgb888_find_rectangles`；
- Return value `rects` A flat list in the format `[x0, y0, w0, h0, x1, y1, w1, h1, ...]` Each of the 4 elements describes a rectangle (left upper corner x, y and width w, height h).

### Go through and draw rectangles {#遍历并绘制矩形}

```
for i in range(0, len(rects), 4):
    x = rects[i]
    y = rects[i + 1]
    w = rects[i + 2]
    h = rects[i + 3]
    img.draw_rectangle(x, y, w, h, color=(255, 255, 255), thickness=2)  # Grayscale example: white
    # img.draw_rectangle(x, y, w, h, color=(255, 0, 0), thickness=2)    # Color example: Red
```

- Since the return list is a rectangle for every 4 elements, the loop is removed in steps of 4 `x, y, w, h`；
- **`img.draw_rectangle(x, y, w, h, ...)`** The rectangular boxes are drawn on the original drawing using the openmv drawing interface, with white for grayscale examples and red for color examples. `thickness` Line width;
- Drawing operations in the original `image` On object (shares memory with ndarray), so the detection results are reflected directly in the display.

### Display and frame rate {#显示与帧率}

```
Display.show_image(img)
gc.collect()
print("fps:", clock.fps(), "rects:", len(rects) // 4)   # 灰度示例同时打印矩形数量
```

- **`Display.show_image(img)`**: outputs the image with the rectangle box to LCD and IDE;
- **`gc.collect()`**: Reclaim memory per frame, avoiding long run memory fragmentation (color samples are also executed before reclaim) `del img_np`、`del img` Active release references);
- **`print(...)`**: Print real-time frame rate, grayscale sample additional printing number of rectangles detected `len(rects) // 4` The cv_lite is a simple and easy to use tool. `find_rectangles` The speed of the light.

The end of the example `sensor.stop()`、`Display.deinit()` The code for releasing resources is used to recover camera and display resources when scripts stop.
## Example code {#示例代码}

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
# MicroPython grayscale map rectangle detection test code (using cv_lite extension)
# Grayscale Rectangle Detection Test using cv_lite extension
# ============================================================

import time, os, sys, gc
from machine import Pin
from media.sensor import *     # Camera interface
from media.display import *    # Display interface
from media.media import *      # Media Manager
import _thread
import cv_lite                 # cv_lite extension (C bindings)
import ulab.numpy as np        # MicroPython NumPy library

# -------------------------------
# Image resolution
# -------------------------------
image_shape = [480, 640]  # Height x Width

# -------------------------------
# Initialize camera (grayscale mode)
# -------------------------------
sensor = Sensor(id=0, width=1280, height=720,fps=90)
sensor.reset()
sensor.set_framesize(width=image_shape[1], height=image_shape[0])
sensor.set_pixformat(Sensor.GRAYSCALE)  # Grayscale format

# -------------------------------
# Initialize display (IDE virtual output)
# -------------------------------
#Display.init(Display.VIRT, width=image_shape[1], height=image_shape[0], to_ide=True, quality=50)
Display.init(Display.ST7701, width=image_shape[1], height=image_shape[0], to_ide=True, quality=100)

# -------------------------------
# Initialize media system
# -------------------------------

sensor.run()

# -------------------------------
# Optional sensor gain setting
# -------------------------------
sensor.again(20.0)

# -------------------------------
# Start FPS timer
# -------------------------------
clock = time.clock()

# -------------------------------
# Adjustable rectangle detection parameters
# -------------------------------
canny_thresh1      = 50        # Canny low threshold
canny_thresh2      = 150       # Canny high threshold
approx_epsilon     = 0.04      # Polygon approximation accuracy
area_min_ratio     = 0.001     # Min area ratio
max_angle_cos      = 0.3       # Max cosine of angle between edges
gaussian_blur_size = 5         # Gaussian blur kernel size

# -------------------------------
# Main loop
# -------------------------------
while True:
    clock.tick()

    # Capture a frame
    img = sensor.snapshot()
    img_np = img.to_numpy_ref()

    # Calling the bottom-level rectangle detection function
    # Return format: [x0, y0, w0, h0, x1, y1, w1, h1, ...]
    rects = cv_lite.grayscale_find_rectangles(
        image_shape, img_np,
        canny_thresh1, canny_thresh2,
        approx_epsilon,
        area_min_ratio,
        max_angle_cos,
        gaussian_blur_size
    )

    # Runs through detected rectangles and plots
    for i in range(0, len(rects), 4):
        x = rects[i]
        y = rects[i + 1]
        w = rects[i + 2]
        h = rects[i + 3]
        img.draw_rectangle(x, y, w, h, color=(255, 255, 255), thickness=2)

    # Show image
    Display.show_image(img)

    # Garbage collect and print FPS & rectangles count
    gc.collect()
    print("fps:", clock.fps(), "rects:", len(rects) // 4)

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
# MicroPython test code for detecting RGB888 rectangles based on cv_lite
# RGB888 Rectangle Detection Test using cv_lite extension
# ============================================================

import time, os, sys, gc
from machine import Pin
from media.sensor import *     # Camera interface
from media.display import *    # Display interface
from media.media import *      # Media Manager
import _thread
import cv_lite                 # cv_lite extension module
import ulab.numpy as np

# -------------------------------
# Image size [Height, Width]
# -------------------------------
image_shape = [480, 640]

# -------------------------------
# Initialize camera (RGB888 format)
# -------------------------------
sensor = Sensor(id=0, width=1280, height=720,fps=90)
sensor.reset()
sensor.set_framesize(width=image_shape[1], height=image_shape[0])
sensor.set_pixformat(Sensor.RGB888)

# -------------------------------
# Initialize display (IDE virtual output)
# -------------------------------
Display.init(Display.ST7701, width=image_shape[1], height=image_shape[0], to_ide=True, quality=100)

# -------------------------------
# Init media manager and start camera
# -------------------------------

sensor.run()

# -------------------------------
# Start FPS timer
# -------------------------------
clock = time.clock()

# -------------------------------
# Adjustable parameters (recommended for tuning)
# -------------------------------
canny_thresh1       = 50        # Canny edge low threshold
canny_thresh2       = 150       # Canny edge high threshold
approx_epsilon      = 0.04      # Polygon approximation precision (ratio)
area_min_ratio      = 0.001     # Minimum area ratio (0~1)
max_angle_cos       = 0.5       # Max cosine of angle (smaller closer to rectangle)
gaussian_blur_size  = 5         # Gaussian blur kernel size (odd number)

# -------------------------------
# Main loop
# -------------------------------
while True:
    clock.tick()

    # Capture current frame
    img = sensor.snapshot()
    img_np = img.to_numpy_ref()  # Get RGB888 ndarray reference

    # Calls the bottom rectangle detection function, returning a list of rectangles [x0, y0, w0, h0, x1, y1, w1, h1, ...]
    # Call underlying rectangle detection function, returns list of rectangles [x, y, w, h, ...]
    rects = cv_lite.rgb888_find_rectangles(
        image_shape, img_np,
        canny_thresh1, canny_thresh2,
        approx_epsilon,
        area_min_ratio,
        max_angle_cos,
        gaussian_blur_size
    )

    # Iterate detected rectangles and draw bounding boxes
    for i in range(0, len(rects), 4):
        x = rects[i]
        y = rects[i + 1]
        w = rects[i + 2]
        h = rects[i + 3]
        img.draw_rectangle(x, y, w, h, color=(255, 0, 0), thickness=2)

    # Display image with rectangles drawn
    Display.show_image(img)

    # Free temporary variables memory
    del img_np
    del img

    # Perform garbage collection
    gc.collect()

    # Print current FPS and number of detected rectangles
    print("fps:", clock.fps())

# -------------------------------
# Cleanup on exit
# -------------------------------
sensor.stop()
Display.deinit()
os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)
time.sleep_ms(100)

```



## Expected results {#实验结果}
Run the example code in the CanMV IDE, and the detected rectangles will be marked with a rectangle box on the camera captured image (greyscale examples are white, color examples are red), while the serial port prints the real-time frame rate (greyscale examples also print the number of detected rectangles). If there is a missing or misdetection, the parameters can be adjusted according to the scene: Reduce `canny_thresh1` / `canny_thresh2` Weak edge can be detected, reduced `max_angle_cos` Reduces the misperception of non-rectangles, enlarges `area_min_ratio` Small-area interference can be filtered; `approx_epsilon` The Assembly has mistakenly combined rounded corners or curved contours into quadrangles, which must be scaled to the target size.
