---
boards: [CanMV_V3]
---
# Rectangle corner detection

## How it works {#实验原理}

The experiment uses the "with corners" rectangle detection interface provided by cv_lite, and outputs 4 corner coordinates of each rectangle at the same time as the rectangle is detected, so that perspective correction, position estimation (such as PnP distance measurement), etc. can be done later. The base layer implementation is consistent with the rectangle detection, following the OpenCV "polygon fit + angle constraint" idea, but with the difference that the quadrangle vertex obtained from the fit is returned additionally. `to_numpy_ref()` Zero copies acquired `ulab.numpy.ndarray`: Grayscale Map Call `cv_lite.grayscale_find_rectangles_with_corners` Color chart call. `cv_lite.rgb888_find_rectangles_with_corners`。

### Testing process {#检测流程}

The test process is the same as for the rectangular test:

1. Gaussian fuzzy (`gaussian_blur_size` Noise Cancelling + Canny `canny_thresh1` / `canny_thresh2` Extraction of the edge;
2. `findContours` Extraction of closed profiles;
3. `approxPolyDP` It `epsilon = 轮廓周长 × approx_epsilon` Polygonal fit;
4. The number of vertices is 4, the area is greater than `area_min_ratio × 图像总面积` The absolute value of the cosine is less than `max_angle_cos` The polygon of the circle is determined to be a rectangle.

### Corner point output {#角点输出}

With Rectangle Detection only returns external rectangles `[x, y, w, h]` Differently, the corner version returns an additional 4 vertices of the fitted quadrangle. These vertices are true fitted corners on the contour, and for rectangles with perspective variation (incline, near-infinite size), they are closer to the true corner position than the squares of axially aligned externally connected rectangles, and therefore more suitable for subsequent perspective transformation or PnP posture estimation.

`[x, y, w, h, c1.x, c1.y, c2.x, c2.y, c3.x, c3.y, c4.x, c4.y]`

where `[x, y, w, h]` is an outwardly connected rectangle, `c1~c4` For 4 corner coordinates, all rectangles are returned in list form: `[[...], [...], ...]`。

### Installation and data flow of cv_lite {#cv_lite-的封装与数据流}

- using `img.to_numpy_ref()` Get the ndarray reference of the input image in zero copy;
- Grayscale Map Call `grayscale_find_rectangles_with_corners` RGB888 graph call `rgb888_find_rectangles_with_corners` Parameters are fully consistent with the rectangular test;
- Returns a nested list, each element containing an outgoing rectangle with 4 corners; use openmv `img.draw_rectangle()` Draw a rectangular box, `img.draw_cross()` Note 4 corner points before displaying.
## Code walkthrough {#代码解析}
The two examples (greyscale and color map) have the same processing process, differing only in the pixel format and the detection function called.

### Import the module {#导入模块}

```
import cv_lite                 # cv_lite extension module
import ulab.numpy as np        # MicroPython NumPy Library
from media.sensor import *     # Camera interface
from media.display import *    # Display interface
from media.media import *      # Media Resource Manager
```

- **`cv_lite`**: Available `grayscale_find_rectangles_with_corners` / `rgb888_find_rectangles_with_corners` etc. based on OpenCV acceleration interface;
- **`ulab.numpy`** NumPy library under MicroPython. `to_numpy_ref()` The returned ndarray is of that type, as input to cv_lite;
- `media.sensor` / `media.display` / `media.media` OpenMV: openmv-style camera, display and media management interface for capture and display.

### Initializing Camera and Display {#初始化摄像头与显示}

```
image_shape = [480, 640]
sensor = Sensor(id=0, fps=90)
sensor.reset()
sensor.set_framesize(width=image_shape[1], height=image_shape[0])
sensor.set_pixformat(Sensor.GRAYSCALE)   # Grayscale example
# sensor.set_pixformat(Sensor.RGB888)    # Color examples
sensor.again(20.0)                        # Optional: adjusted gains
Display.init(Display.ST7701, width=image_shape[1], height=image_shape[0], to_ide=True, quality=50)
sensor.run()
```

- **`image_shape = [480, 640]`**: Processing the image with height × width of 480×640, which is then used both for setting frame size and as input to the cv_lite detection function;
- **`Sensor(...)` / `set_pixformat`** Create a camera object and set the output frame to 640×480, grayscale example `Sensor.GRAYSCALE` Color examples `Sensor.RGB888`；
- **`sensor.again(20.0)`**: Optional analog gain setting for adjusting image brightness/contrast;
- **`Display.init(Display.ST7701, ...)`**: initialized 3.5-inch LCD, `to_ide=True` The image is simultaneously returned to the IDE;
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

These 7 parameters are fully consistent with the rectangular detection: `canny_thresh1` / `canny_thresh2` Control edge extraction, `gaussian_blur_size` Control of pre-treatment opacity, `approx_epsilon` Control polygon fitting accuracy, `area_min_ratio` Filter small area, `max_angle_cos` The right angle is the angle between two points.

### Get image ndarray reference (zero copies) {#获取图像-ndarray-引用零拷贝}

```
img = sensor.snapshot()
img_np = img.to_numpy_ref()
```

- **`sensor.snapshot()`**: Capture a frame and return an OpenMV `image` (a) The target group;
- **`img.to_numpy_ref()`**: returns a zero copy of the reference to the same sensor buffer `ulab.numpy.ndarray` This is a very low-time-consuming input to the cv_lite detection function.

### Calling cv_lite with corner point rectangle detection {#调用-cv_lite-带角点矩形检测}

```
# Grayscale map
rects = cv_lite.grayscale_find_rectangles_with_corners(
    image_shape, img_np,
    canny_thresh1, canny_thresh2, approx_epsilon,
    area_min_ratio, max_angle_cos, gaussian_blur_size
)
# Color chart
rects = cv_lite.rgb888_find_rectangles_with_corners(
    image_shape, img_np,
    canny_thresh1, canny_thresh2, approx_epsilon,
    area_min_ratio, max_angle_cos, gaussian_blur_size
)
```

- Parameters are identical to those of the rectangular detection, with the difference in the function name band `_with_corners`；
- Return value `rects` is **Nested lists** Each element is `[x, y, w, h, c1.x, c1.y, c2.x, c2.y, c3.x, c3.y, c4.x, c4.y]`-- the first 4 are outgoing rectangles, the last 8 are 4 corner coordinates.

### Run and draw rectangles and corner points {#遍历并绘制矩形与角点}

```
for i in range(len(rects)):
    r = rects[i]
    img.draw_rectangle(r[0], r[1], r[2], r[3], color=(255, 255, 255), thickness=2)
    img.draw_cross(r[4], r[5], color=(255, 255, 255), size=5, thickness=2)
    img.draw_cross(r[6], r[7], color=(255, 255, 255), size=5, thickness=2)
    img.draw_cross(r[8], r[9], color=(255, 255, 255), size=5, thickness=2)
    img.draw_cross(r[10], r[11], color=(255, 255, 255), size=5, thickness=2)
```

- `len(rects)` For the number of rectangles detected, take each one `r`；
- **`img.draw_rectangle(r[0..3])`**: draw an outer rectangle in white box;
- **`img.draw_cross(r[4..11])`**: at 4 corners `(c1~c4)` Drawing a white cross mark at the border `size` Control the cross size, `thickness` Control line width;
- Drawing role in the original `image` On the object (shared memory with ndarray), directly reflected to the display.

### Display and frame rate {#显示与帧率}

```
Display.show_image(img)
gc.collect()
print("fps:", clock.fps())
```

- **`Display.show_image(img)`**: outputs the image with rectangle and corner point markings to LCD and IDE;
- **`gc.collect()`**: Reclaim memory per frame, avoiding memory fragmentation over long runs;
- **`print("fps:", ...)`** Print the real-time frame rate.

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
# MicroPython grayscale map rectangle detection test code (using cv_lite extension), with corner points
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
sensor = Sensor(id=0, fps = 90)
sensor.reset()

sensor_width = sensor.width(None)
sensor_height = sensor.height(None)
sensor.set_framesize(width=image_shape[1], height=image_shape[0])
sensor.set_pixformat(Sensor.GRAYSCALE)  # Grayscale format

# -------------------------------
# Initialize display (IDE virtual output)
# -------------------------------
#Display.init(Display.VIRT, width=image_shape[1], height=image_shape[0], to_ide=True, quality=50)
Display.init(Display.ST7701, width=image_shape[1], height=image_shape[0], to_ide=True, quality=50)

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
    # Return format: [[x0, y0, w0, h0, c1.x, c1.y, c2.x, c2.y, c3.x, c3.y, c4,x, c4.y], [x1, y1, w1, h1,c1.x, c1.y, c2.x, c2.y, c3.x, c3.y, c4,x, c4.y], ...]
    rects = cv_lite.grayscale_find_rectangles_with_corners(
        image_shape, img_np,
        canny_thresh1, canny_thresh2,
        approx_epsilon,
        area_min_ratio,
        max_angle_cos,
        gaussian_blur_size
    )
    # Runs through detected rectangles and draws rectangular boxes and corner points
    for i in range(len(rects)):
        r = rects[i]
        img.draw_rectangle(r[0],r[1], r[2], r[3], color=(255, 255, 255), thickness=2)
        img.draw_cross(r[4],r[5],color=(255,255,255),size=5,thickness=2)
        img.draw_cross(r[6],r[7],color=(255,255,255),size=5,thickness=2)
        img.draw_cross(r[8],r[9],color=(255,255,255),size=5,thickness=2)
        img.draw_cross(r[10],r[11],color=(255,255,255),size=5,thickness=2)

    # Show image
    Display.show_image(img)

    # Garbage collect and print FPS
    gc.collect()
    print("fps:", clock.fps())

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
# MicroPython RGB888 Rectangle Detection Test Code (using cv_lite extension), with corner points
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
# Initialize camera (rgb888 mode)
# -------------------------------
sensor = Sensor(id=0, fps = 90)
sensor.reset()
sensor_width = sensor.width(None)
sensor_height = sensor.height(None)
sensor.set_framesize(width=image_shape[1], height=image_shape[0])
sensor.set_pixformat(Sensor.RGB888)  # RGB888 format

# -------------------------------
# Initialize display (IDE virtual output)
# -------------------------------
#Display.init(Display.VIRT, width=image_shape[1], height=image_shape[0], to_ide=True, quality=50)
Display.init(Display.ST7701, width=image_shape[1], height=image_shape[0], to_ide=True, quality=50)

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
    # Return format: [[x0, y0, w0, h0, c1.x, c1.y, c2.x, c2.y, c3.x, c3.y, c4,x, c4.y], [x1, y1, w1, h1,c1.x, c1.y, c2.x, c2.y, c3.x, c3.y, c4,x, c4.y], ...]
    rects = cv_lite.rgb888_find_rectangles_with_corners(
        image_shape, img_np,
        canny_thresh1, canny_thresh2,
        approx_epsilon,
        area_min_ratio,
        max_angle_cos,
        gaussian_blur_size
    )
    # Runs through detected rectangles and draws rectangular boxes and corner points
    for i in range(len(rects)):
        r = rects[i]
        img.draw_rectangle(r[0],r[1], r[2], r[3], color=(255, 255, 255), thickness=2)
        img.draw_cross(r[4],r[5],color=(255,255,255),size=5,thickness=2)
        img.draw_cross(r[6],r[7],color=(255,255,255),size=5,thickness=2)
        img.draw_cross(r[8],r[9],color=(255,255,255),size=5,thickness=2)
        img.draw_cross(r[10],r[11],color=(255,255,255),size=5,thickness=2)

    # Show image
    Display.show_image(img)

    # Garbage collect and print FPS
    gc.collect()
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
Run the example code in the CanMV IDE, and the detected rectangle will be marked with a white rectangle box on the screen, and cross-marked at its four corners, while the serial port prints the real-time frame rate. The corners are the true vertex of the quadrilateral fit, which can be used with subsequent PnP distance measurement or perspective correction. If missing or misdetection occurs, the adjustment method is consistent with the rectangle detection: Adjust `canny_thresh1` / `canny_thresh2`、`max_angle_cos`、`area_min_ratio`、`approx_epsilon` Wait.
