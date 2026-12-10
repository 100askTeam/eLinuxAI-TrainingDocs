---
boards: [CanMV_V3]
---
# Edge detection

## How it works {#实验原理}

This experiment uses the edge detection interface provided by cv_lite to extract images collected from the camera in real time and displays them directly. The bottom of this experiment achieves the Canny edge test based on OpenCV, which is entered through `to_numpy_ref()` Zero copies acquired `ulab.numpy.ndarray`: Grayscale Map Call `cv_lite.grayscale_find_edges` Color chart call. `cv_lite.rgb888_find_edges` Both output a grayscale edge map.

### What is the Edge {#什么是边缘}

Edges are the places in an image where pixel grayscale changes dramatically. The boundaries of objects, texture mutations, etc. can form distinct steps or slopes in grayscale, so the essence of edge detection is to find the magnitude of the gradient of the image and mark it as an edge at the greater gradient location.

### Canny Edge Detection {#canny-边缘检测}

The cv_lite baseline call is for OpenCV `Canny` Operator, which is a multi-stage classic edge detection algorithm, comprising mainly the following steps:

1. **Gaussian filter**: first Gaussian smoothing of the image to suppress noise and avoid noise being mistaken for edges;
2. **Calculating gradients**: Calculate gradients in horizontal and vertical directions using the Sobel operator $G_x$、$G_y$The gradient amplitude and direction are obtained from:

$$
G = \sqrt{G_x^2 + G_y^2}, \quad \theta = \arctan\left(\frac{G_y}{G_x}\right)
$$

3. **Non-maximum suppression**: Comparing gradient amplitude values for each pixel along the gradient direction, retaining only local extremes, thus refining the rough edges to thin lines of one pixel width;
4. **Dual threshold detection**: Use high threshold `threshold2` and low threshold `threshold1` And divide the pixels into three categories --
   - Gradient ≥ `threshold2`: strong margins, must be retained;
   - Gradient &#60; `threshold1`: non-edge, discarded;
   - In between: the weak edge, which is retained only when it is connected to the strong edge;
5. **Delayed connection**: Connectivity judgement, connecting the weak edge that is truly connected to the strong edge to an integral boundary and excluding isolated weak edge responses.

where `threshold1`(low threshold) and `threshold2`(High threshold) is the only two adjustable parameters, usually about 2-3 times the low threshold. The higher the threshold, the fewer but more reliable edges are detected; the lower the threshold, the more complete the edges but more noise.

### Installation and data flow of cv_lite {#cv_lite-的封装与数据流}

Edge detection interface for cv_lite `ulab.numpy.ndarray` The returned value is a grayscale edge map with light edge and dark background.

- using `img.to_numpy_ref()` The ndarray reference of the input image is obtained in zero copy, grayscale is single channel, color is RGB888 three channel;
- Grayscale maps are directly input to Canny; RGB888 maps are converted to grayscale in the base layer before being detected (Canny relies on single-channel gradients);
- Output `edge_np` The greyscale border map is a greyscale border map of the same size as the original. `image.Image(..., image.GRAYSCALE, alloc=image.ALLOC_REF, data=edge_np)` Zero copy packaging `image` Object Delivery `Display.show_image()` Show.

Since both input and output share the same memory with image, the entire "capture -&#62; detect -&#62; display" link does not need to be copied, thus giving a significant speed advantage over native openmv programs (see speed comparison in cv_lite overview).
## Code walkthrough {#代码解析}
The processing process for the two examples (greyscale and color) is basically the same, with the only difference being the pixel format and the detection function called.

### Import the module {#导入模块}

```
import cv_lite               # cv_lite extension module (including edge detection)
import ulab.numpy as np      # NumPy-like ndarray for MicroPython
from media.sensor import *   # Camera interface
from media.display import *  # Display interface
from media.media import *    # Media Resource Manager
```

- **`cv_lite`**: Available `grayscale_find_edges` / `rgb888_find_edges` etc. Acceleration interface based on OpenCV Canny;
- **`ulab.numpy`** NumPy library under MicroPython. `to_numpy_ref()` The returned ndarray is of that type, as input to cv_lite;
- `media.sensor` / `media.display` / `media.media` OpenMV: openmv-style camera, display and media management interface for capture and display.

### Initializing Camera and Display {#初始化摄像头与显示}

```
image_shape = [480, 640]  # Height x width
sensor = Sensor(id=2, width=1280, height=720, fps=90)
sensor.reset()
sensor.set_framesize(width=image_shape[1], height=image_shape[0])
sensor.set_pixformat(Sensor.GRAYSCALE)   # Grayscale example
# sensor.set_pixformat(Sensor.RGB888)    # Color examples

Display.init(Display.ST7701, width=image_shape[1], height=image_shape[0], to_ide=True, quality=100)
sensor.run()
```

- **`image_shape = [480, 640]`**: Processing the image with height × width of 480×640, which is then used both for setting frame size and as input to the cv_lite detection function;
- **`Sensor(...)`**: Create camera object, `set_framesize` Set the output frame to 640×480, `set_pixformat` Set pixel format -- grayscale example `Sensor.GRAYSCALE` Colored examples. `Sensor.RGB888`；
- **`Display.init(Display.ST7701, ...)`**: initialized 3.5-inch LCD, `to_ide=True` And then it's going back to the IDE. `quality` Compression quality for JPEG;
- **`sensor.run()`**: Start camera capture.

### Edge detection parameters {#边缘检测参数}

```
threshold1 = 50  # Low threshold
threshold2 = 80  # High threshold
```

These two parameters are Canny's double thresholds (see "Experimental principles" for more details): `threshold2` For high thresholds, determine which pixels are to be retained as the strong margins; `threshold1` For a low threshold, pixels below that value are discarded directly. In real scenarios, the edge strength can be adjusted -- two thresholds higher for cleaner, fewer edges; lower for more detail, but with more noise response.

### Get image ndarray reference (zero copies) {#获取图像-ndarray-引用零拷贝}

```
img = sensor.snapshot()
img_np = img.to_numpy_ref()
```

- **`sensor.snapshot()`**: Capture a frame and return an OpenMV `image` (a) The target group;
- **`img.to_numpy_ref()`**: returns a zero copy of the reference to the same sensor buffer `ulab.numpy.ndarray`(Grayscale is single-channel, color is RGB888) as input for the cv_lite detection function. This step is extremely time-saving because pixel data is not duplicated.

### Calling cv_lite for edge detection {#调用-cv_lite-边缘检测}

```
# Grayscale map
edge_np = cv_lite.grayscale_find_edges(image_shape, img_np, threshold1, threshold2)
# Color chart
edge_np = cv_lite.rgb888_find_edges(image_shape, img_np, threshold1, threshold2)
```

- First parameter `image_shape` Gives the height and width of the image, `img_np` For input ndarray, followed by Canny's low and high thresholds;
- Grayscale Map Call `grayscale_find_edges` RGB888 graph call `rgb888_find_edges`(The bottom layer will be grayscaled before Canny);
- Return value `edge_np` A grayscale edge map ndarray (light edge, dark background) of the same size as the original.

### The package edge is image and displayed {#包装边缘图为-image-并显示}

```
img_out = image.Image(image_shape[1], image_shape[0], image.GRAYSCALE,
                      alloc=image.ALLOC_REF, data=edge_np)
Display.show_image(img_out)
```

- **`image.Image(..., image.GRAYSCALE, alloc=image.ALLOC_REF, data=edge_np)`**: by `ALLOC_REF` Direct reference `edge_np` Memory builds a grayscale `image` Object, no pixel data duplicated (zero copies). Note that the image type must match the data -- here the edge map is single channel grayscale, so use `image.GRAYSCALE`；
- Unlike the "block/circle detection" overlay on the original drawing, the output of the edge detection is an image itself, so here a new one is created `img_out` As a display object;
- **`Display.show_image(img_out)`**: Outputs the edge map to LCD and IDE.

### Display and frame rate {#显示与帧率}

```
gc.collect()
print("edges:", clock.fps())
```

- **`gc.collect()`**: Reclaim memory per frame, avoiding memory fragmentation over long runs;
- **`clock.fps()`**: Prints real-time frame rates to help observe the speed increase of cv_lite relative to openmv native edge programs.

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
# MicroPython grayscale edge detection test code (using cv_lite extension)
# Grayscale Edge Detection (Canny) Test using cv_lite extension
# ============================================================

import time, os, sys, gc
from machine import Pin
from media.sensor import *   # Camera interface
from media.display import *  # Display interface
from media.media import *    # Media Manager
import _thread
import cv_lite               # cv_lite extension module (including edge detection)
import ulab.numpy as np      # NumPy-like ndarray for MicroPython

# -------------------------------
# Image resolution
# -------------------------------
image_shape = [480, 640]  # Height x Width

# -------------------------------
# Initialize camera
# -------------------------------
sensor = Sensor(id=2, width=1280, height=720,fps=90)
sensor.reset()
sensor.set_framesize(width=image_shape[1], height=image_shape[0])
sensor.set_pixformat(Sensor.GRAYSCALE)  # Set to grayscale image output / Grayscale mode

# --------------------------------------
# Initialized Display Module (IDE Virtual Display Mode)
# Initialize display (IDE virtual mode)
# --------------------------------------
#Display.init(Display.VIRT, width=image_shape[1], height=image_shape[0],to_ide=True, quality=50)
Display.init(Display.ST7701, width=image_shape[1], height=image_shape[0], to_ide=True, quality=100)

# -------------------------------
# Init media manager
# -------------------------------

sensor.run()

# -------------------------------
# Start FPS timer
# -------------------------------
clock = time.clock()

# -------------------------------
# Canny edge detection thresholds
# -------------------------------
threshold1 = 50  # Lower threshold
threshold2 = 80  # Upper threshold

# -------------------------------
# Main loop
# -------------------------------
while True:
    clock.tick()

    # Capture a frame
    img = sensor.snapshot()
    img_np = img.to_numpy_ref()  # Get ndarray reference

    # Call cv_lite extension Perform edge detection
    # Returns edge image ndarray
    edge_np = cv_lite.grayscale_find_edges(
        image_shape, img_np, threshold1, threshold2)

    # Wrap ndarray as image for display
    img_out = image.Image(image_shape[1], image_shape[0], image.GRAYSCALE,
                          alloc=image.ALLOC_REF, data=edge_np)

    # Show edge image
    Display.show_image(img_out)

    # Cleanup and print FPS
    gc.collect()
    print("edges:", clock.fps())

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
# MicroPython RGB888 Edge Detection Test Code Based on cv_lite
# RGB888 Edge Detection Test using cv_lite extension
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
sensor = Sensor(id=2, width=1280, height=720,fps=90)
sensor.reset()
sensor.set_framesize(width=image_shape[1], height=image_shape[0])
sensor.set_pixformat(Sensor.RGB888)  # Set RGB888 pixel format

# -------------------------------
# Initialize display (IDE virtual output)
# -------------------------------
#Display.init(Display.VIRT, width=image_shape[1], height=image_shape[0], to_ide=True, quality=50)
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
# Edge detection parameters (Canny thresholds)
# -------------------------------
threshold1 = 50   # Lower threshold for Canny
threshold2 = 80   # Higher threshold for Canny

# -------------------------------
# Main loop
# -------------------------------
while True:
    clock.tick()

    # Capture a frame
    img = sensor.snapshot()
    img_np = img.to_numpy_ref()  # Get RGB888 ndarray reference

    # Calls the edge detection function of the cv_lite extension, returning a grayscale edge map ndarray
    edge_np = cv_lite.rgb888_find_edges(image_shape, img_np, threshold1, threshold2)

    # Building grayscale image objects for display
    img_out = image.Image(image_shape[1], image_shape[0], image.GRAYSCALE, alloc=image.ALLOC_REF, data=edge_np)

    # Display of edge detection results
    Display.show_image(img_out)

    # Garbage collect
    gc.collect()

    # Print current frame rate / Print FPS
    print("edges:", clock.fps())

# -------------------------------
# Cleanup on exit
# -------------------------------
sensor.stop()
Display.deinit()
os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)
time.sleep_ms(100)
```



## Expected results {#实验结果}
Run the sample code in the CanMV IDE, and the LCD and IDE will display the Canny edge detection results - sharp grayscale changes in the original drawing are highlighted with bright colors and dark backgrounds, while the serial port prints the real-time frame rate. The output of both grayscale and color graph examples is a grayscale edge graph (color input will first switch to grayscale and then detect). If there are too many edges and noise, you can enlarge appropriately. `threshold1`、`threshold2` If the edge is too small and the contour is discontinuous, the threshold is reduced, usually to a high threshold of about 2-3 times the low threshold.
