---
boards: [CanMV_V3]
---
# Color blob detection

## How it works {#实验原理}

The experiment uses the block detection interface provided by cv_lite to detect blocks of specified colors in real time on the RGB888 image captured by the camera, and uses the drawing interface of openmv to draw the rectangle of the detected blocks. `to_numpy_ref()` Zero copies acquired `ulab.numpy.ndarray` Call. `cv_lite.rgb888_find_blobs`。

### Color threshold split {#颜色阈值分割}

The first step in block detection is to separate the "target color" from the background.Threshold lists 6 elements `[Rmin, Rmax, Gmin, Gmax, Bmin, Bmax]` Given that for each pixel of an RGB888 image, if its R, G, and B components fall simultaneously within the respective &#91;min, max&#93; range, it is judged to be a target color pixel, otherwise it is a background pixel. Pixel-by-pixel judgment results in a two-valued mask (target is foreground, the rest is background). For example, `[120, 255, 0, 50, 0, 50]` It indicates R high, G and B low, i.e. red.

### Morphological preprocessing {#形态学预处理}

The mask obtained by threshold separation is affected by light and noise and often contains fine noise or voids within the target. `kernel_size` Specify the size of the morphological core, and apply corrosion/expansion (open operation) to the mask: first, corrode to remove scattered spots, then expand back to the target edge, thus suppressing noise and making the block more compact and continuous.

### Connected domain analysis and area filtering {#连通域分析与面积过滤}

The pre-processed mask is marked with a connecting domain, which combines the connected foreground pixels into a single color block. `min_area` Filter - blocks with an area smaller than this value are treated as noise discarded. Finally, each effective block is connected to its outer rectangle `[x, y, w, h]`(left upper corner coordinates and width height) returns, all color blocks flattened to `[x0, y0, w0, h0, x1, y1, w1, h1, ...]`。

### Installation and data flow of cv_lite {#cv_lite-的封装与数据流}

- using `img.to_numpy_ref()` Get the ndarray reference of the RGB888 image in zero copy;
- Threshold `threshold` Minimum area `min_area` Morphological nucleus `kernel_size` Imported as parameter `rgb888_find_blobs`；
- Return value `blobs` as `[x, y, w, h, ...]` The 4-element color blocks are described by the openmv `img.draw_rectangle()` Drawn on the original drawing and then displayed.

Since ndarray shares the same memory as image, the entire capture -&#62; detection -&#62; drawing -&#62; display link does not need to be copied, thus being native compared to openmv `find_blobs` There is a clear speed advantage on color charts (see speed comparison in the cv_lite overview).
## Code walkthrough {#代码解析}
This example is for RGB888 color block detection, and the key steps are discussed below.

### Import the module {#导入模块}

```
import cv_lite              # cv_lite extension module
import ulab.numpy as np     # MicroPython NumPy Library
from media.sensor import *  # Camera interface
from media.display import * # Display interface
from media.media import *   # Media Resource Manager
```

- **`cv_lite`**: Available `rgb888_find_blobs` etc. based on OpenCV acceleration interface;
- **`ulab.numpy`** NumPy library under MicroPython. `to_numpy_ref()` The returned ndarray is of that type, as input to cv_lite;
- `media.sensor` / `media.display` / `media.media` OpenMV: openmv-style camera, display and media management interface for capture and display.

### Initializing Camera and Display {#初始化摄像头与显示}

```
image_shape = [480, 640]  # Height x width
sensor = Sensor(id=0, fps=90)
sensor.reset()
sensor.set_framesize(width=image_shape[1], height=image_shape[0])
sensor.set_pixformat(Sensor.RGB888)  # Color block detection requires color information
Display.init(Display.ST7701, width=image_shape[1], height=image_shape[0], to_ide=True, quality=50)
MediaManager.init()
sensor.run()
```

- **`image_shape = [480, 640]`**: Processing the image with height × width of 480×640, which is then used both for setting frame size and as input to the cv_lite detection function;
- **`Sensor(...)` / `set_pixformat(Sensor.RGB888)`**: creates a camera object and sets the output frame to RGB888 format with 640×480 (block detection depends on color information, so must be color);
- **`Display.init(Display.ST7701, ...)`**: initialized 3.5-inch LCD, `to_ide=True` And then it's going back to the IDE. `quality` Compression quality for JPEG;
- **`MediaManager.init()`**: Initializing media resource manager, managing buffered resources such as images;
- **`sensor.run()`**: Start camera capture.

### Threshold and parameters for color block detection {#色块检测阈值与参数}

```
# Format: [Rmin, Rmax, Gmin, Gmax, Bmin, Bmax]
threshold = [120, 255, 0, 50, 0, 50] #Red
#threshold = [0, 50, 120, 255, 0, 50] #Green
#threshold = [0, 50, 0, 50, 120, 255] #Yellow

min_area = 100    # Minimum block area
kernel_size = 1   # Corrosion expansion core size (for pretreatment)
```

- **`threshold`**: color threshold, 6 list of elements `[Rmin, Rmax, Gmin, Gmax, Bmin, Bmax]` Pixels. R/G/B Three measures must fall simultaneously within their respective ranges to be judged as target color. Default `[120,255,0,50,0,50]` Red (R high, R low)G/B Low); the code also provides a preset for green, yellow and other colors in the form of an annotation, which can be deleted when switching to the target color and fine-tuned to the actual light exposure;
- **`min_area`**: The minimum area of the color block (number of pixels), connected domains less than this value are considered as noise-thrown;
- **`kernel_size`**: The size of the core of morphological corrosion/expansion, used for masking noise and hole-filling before connective domain analysis.

In actual debugging, if target block leakage is detected, the threshold range can be adequately relaxed and reduced `min_area` If the background error is high, the threshold range is tightened and enlarged `min_area` or `kernel_size`。

### Get image ndarray reference (zero copies) {#获取图像-ndarray-引用零拷贝}

```
img = sensor.snapshot()
img_np = img.to_numpy_ref()
```

- **`sensor.snapshot()`**: Capture a frame and return an OpenMV `image` (a) The target group;
- **`img.to_numpy_ref()`**: returns a zero copy of the reference to the same sensor buffer `ulab.numpy.ndarray`(RGB888 three-channel) as input for the cv_lite detection function. This step is extremely time-saving because pixel data is not duplicated.

### Calling cv_lite color block detection {#调用-cv_lite-色块检测}

```
blobs = cv_lite.rgb888_find_blobs(image_shape, img_np, threshold, min_area, kernel_size)
```

- First parameter `image_shape` Gives the height and width of the image, `img_np` For input ndarray, followed by color threshold `threshold` Minimum area `min_area` Morphological nucleus `kernel_size`；
- "Threshold separation -&#62; Morphological preprocessing -&#62; Connected domain analysis -&#62; Area filtering" is performed in the function;
- Return value `blobs` A flat list in the format `[x0, y0, w0, h0, x1, y1, w1, h1, ...]` Each of the four elements describes a color block (left upper corner x, y and width w, height h).

### Go through and draw color blocks {#遍历并绘制色块}

```
for i in range(len(blobs) // 4):
    x = blobs[4*i]
    y = blobs[4*i + 1]
    w = blobs[4*i + 2]
    h = blobs[4*i + 3]
    img.draw_rectangle(x, y, w, h, color=(255, 0, 0), thickness=2)  # Red box
```

- Since the return list is a color block for every 4 elements, `len(blobs) // 4` Number of coloured blocks, cycle by cycle `x, y, w, h`；
- **`img.draw_rectangle(x, y, w, h, ...)`** The 1990s were a time of great change for the world. `thickness` Line width;
- Drawing operations in the original `image` On object (shares memory with ndarray), so the detection results are reflected directly in the display.

### Display and frame rate {#显示与帧率}

```
Display.show_image(img)
print("findblobs:", clock.fps())
gc.collect()
```

- **`Display.show_image(img)`**: outputs the image of the color block box to the LCD and IDE;
- **`print("findblobs:", clock.fps())`**: Prints real-time frame rate, for easy observation of cv_lite relative to openmv native `find_blobs` (a) Increased speed of delivery;
- **`gc.collect()`**: Reclaims memory per frame, avoiding memory fragmentation over long runs.

The end of the example `sensor.stop()`、`Display.deinit()`、`MediaManager.deinit()` The resource release code is used to recover camera, display, and media resources when scripts stop.
## Example code {#示例代码}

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
# MicroPython RGB888 color block detection test code (using cv_lite extension module)
# RGB888 Color Blob Detection Test using cv_lite extension
# ============================================================

import time, os, sys, gc
from machine import Pin
from media.sensor import *  # Camera interface / Camera interface
from media.display import * # Display interface / Display interface
from media.media import *   # Media Manager / Media Manager
import _thread
import cv_lite              # cv_lite extension module
import ulab.numpy as np     # MicroPython NumPy Library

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
# Initialize media manager
# -------------------------------
MediaManager.init()
sensor.run()

# -------------------------------
# Blob detection thresholds
# Format: [Rmin, Rmax, Gmin, Gmax, Bmin, Bmax]
threshold = [120, 255, 0, 50, 0, 50] #Red
#threshold = [0, 50, 120, 255, 0, 50] #Green
#threshold = [0, 50, 0, 50, 120, 255] #Yellow

min_area = 100    # Minimum blob area
kernel_size = 1   # Kernel size for morphological ops

# -------------------------------
# Start FPS timer
# -------------------------------
clock = time.clock()

# -------------------------------
# Main loop
# -------------------------------
while True:
    clock.tick()

    # Capture a frame
    img = sensor.snapshot()
    img_np = img.to_numpy_ref()  # Get RGB888 ndarray reference

    # Calls the cv_lite extension for block detection, returning a list of [x, y, w, h, ...]
    blobs = cv_lite.rgb888_find_blobs(image_shape, img_np, threshold, min_area, kernel_size)

    # Go through detected color blocks and draw a rectangular box
    for i in range(len(blobs) // 4):   # Amendment to integer division
        x = blobs[4*i]
        y = blobs[4*i + 1]
        w = blobs[4*i + 2]
        h = blobs[4*i + 3]
        img.draw_rectangle(x, y, w, h, color=(255, 0, 0), thickness=2)  # Red box

    # Show image with blobs
    Display.show_image(img)

    # Print Frame Rate / Print FPS
    print("findblobs:", clock.fps())

    # Garbage collect
    gc.collect()

# -------------------------------
# Cleanup on exit
# -------------------------------
sensor.stop()
Display.deinit()
os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)
time.sleep_ms(100)
MediaManager.deinit()
```



## Expected results {#实验结果}
Run the example code in the CanMV IDE, and the camera captured image will display a red rectangle box with the detected target color block (default is red) and the serial prints the real-time frame rate. To detect other colors, modify `threshold` RGB range for corresponding color (pre-set green, yellow, etc. in code) and fine-tune threshold range to actual exposure; loosen or reduce threshold range for leak detection `min_area` If the test is wrong, tighten or enlarge the threshold range `min_area` / `kernel_size`。
