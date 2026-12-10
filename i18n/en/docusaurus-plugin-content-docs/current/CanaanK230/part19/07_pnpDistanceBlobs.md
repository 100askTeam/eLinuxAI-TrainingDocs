---
boards: [CanMV_V3]
---
# Estimate distance to a color blob with PnP

## How it works {#实验原理}

The experiment is based on block detection, and the distance of the block to the camera is determined by PnP, in combination with the actual size of the target involved in the camera. `cv_lite.rgb888_find_blobs` Detects the color block, takes its outer rectangle as a 2D projection, and calls it again `cv_lite.rgb888_pnp_distance` Estimate the distance.

### Monocular rangefinder and needlehole model {#单目测距与针孔模型}

The monocular camera cannot directly obtain depth, but if the true size of the target is known, the distance can be reversed using a needlehole imaging model. $f$(pixels), target true width = $W$The projection width in the image is $w$The distance from the target to the camera is approximated as:

$$
Z = \frac{f \cdot W}{w}
$$

The larger the target in the image ($w$ The greater the distance, the closer the distance. This is the most intuitive relationship in monocular distance measurement.

### PnP position solution {#pnp-位姿求解}

PnP (Perspective-n-Point) is a stricter version of the above idea: given a number of 2D image points and their corresponding 3D object coordinates, the camera's relative position (rotation) to the object is determined by combining the camera's internal matrix and distortion coefficient. $R$ and shift $t$In this experiment:

- The four corners of the rectangle connecting the color blocks are used as 2D image points;
- Put the target in real size `obj_width_real × obj_height_real` The rectangular squares formed as the corresponding 3D object points (placed in $Z=0$ Plane);
- `camera_matrix`(3×3 internal, including focal length and main point) and `dist_coeffs`(Distortion coefficient) provides camera parameters, distorting the image points before solving;
- By `solvePnP` Solving the shift vector $t$, its $Z$ The weight is the distance of the color block to the camera.

### Installation and data flow of cv_lite {#cv_lite-的封装与数据流}

- `rgb888_find_blobs` Return `[x, y, w, h, ...]` Take the outer rectangle of the first color block. `roi`；
- `rgb888_pnp_distance` It `image_shape`、`img_np`、`roi`, indent, distortion, true width and height as inputs, return distance (units corresponding to true size, cm in the example);
- Distance value passed `img.draw_string_advanced()` Overlays are displayed above the color blocks.
## Code walkthrough {#代码解析}
This example is for RGB888 block + PnP range measurement, and is analyzed below by key steps.

### Import the module {#导入模块}

```
import cv_lite               # cv_lite extension module
import ulab.numpy as np      # MicroPython NumPy Library
from media.sensor import *
from media.display import *
from media.media import *
```

- **`cv_lite`**: Available `rgb888_find_blobs` and `rgb888_pnp_distance` Interfaces;
- **`ulab.numpy`**：`to_numpy_ref()` The ndarray type returned, as input to cv_lite;
- `media.*` Camera, display and media management interface.

### Initializing Camera and Display {#初始化摄像头与显示}

```
image_shape = [480, 640]
sensor = Sensor(id=0, fps=90)
sensor.reset()
sensor.set_framesize(w=image_shape[1], h=image_shape[0], chn=CAM_CHN_ID_0)
sensor.set_pixformat(Sensor.RGB888)
Display.init(Display.ST7701, width=image_shape[1], height=image_shape[0], to_ide=True, quality=50)
sensor.run()
```

- **`image_shape = [480, 640]`**: Processing image height x width 480 x 640;
- **`Sensor(...)` / `set_framesize` / `set_pixformat(Sensor.RGB888)`**: Create a camera and set the output frame to RGB888 with 640×480 (color blocks are required for range measurement);
- **`Display.init(Display.ST7701, ...)`**: initialized 3.5-inch LCD, `to_ide=True` Simultaneous return to IDE;
- **`sensor.run()`**: Start camera capture.

### Color block detection parameters {#色块检测参数}

```
threshold = [120, 255, 0, 50, 0, 50]  # Red RGB threshold [Rmin, Rmax, Gmin, Gmax, Bmin, Bmax]
min_area = 10                         # Minimum detection area
kernel_size = 1                       # Corrosion expansion core size
```

- **`threshold`**: color threshold, 6 element list, default red; code also gives green and blue preset in comment form, when switching target color, de-notice the line;
- **`min_area`**: Minimum block area, filtering small noise;
- **`kernel_size`**: Morphological core size for masking noise reduction.

### Camera parameters and target size {#相机参数与目标尺寸}

```
camera_matrix = [789.12, 0.0, 308.82, 0.0, 784.64, 220.81, 0.0, 0.0, 1.0]  # 3x3 Insert (row extension)
dist_coeffs = [...]   # 5 distortion coefficients
dist_len = len(dist_coeffs)

obj_width_real = 3.0    # Block width 3cm
obj_height_real = 3.0   # Block height 3cm
```

- **`camera_matrix`** Camera intramatrix (3×3, 9 elements in a row), containing focal length and main point coordinates, obtained by camera calibration;
- **`dist_coeffs` / `dist_len`**: Lens distortion coefficient and its length, used to distort the image points;
- **`obj_width_real` / `obj_height_real`**: The actual size of the target color block (in cm) to be filled in as measured by the color block actually used, at a distance corresponding to one unit of the result.

### Get image ndarray reference (zero copies) {#获取图像-ndarray-引用零拷贝}

```
img = sensor.snapshot()
img_np = img.to_numpy_ref()
```

- **`sensor.snapshot()`**: captures one frame of image;
- **`img.to_numpy_ref()`**: Zero copy gets the RGB888 ndarray reference, shared with PnP rangefinder for block detection.

### Color block detection + PnP distance measurement {#色块检测--pnp-测距}

```
blobs = cv_lite.rgb888_find_blobs(image_shape, img_np, threshold, min_area, kernel_size)

if len(blobs) > 0:
    roi = [blobs[0], blobs[1], blobs[2], blobs[3]]           # Outer rectangle of the first color block
    distance = cv_lite.rgb888_pnp_distance(
        image_shape, img_np, roi,
        camera_matrix, dist_coeffs, dist_len,
        obj_width_real, obj_height_real
    )
    img.draw_rectangle(roi[0], roi[1], roi[2], roi[3], color=(255, 0, 0), thickness=2)
    img.draw_string_advanced(roi[0], roi[1] - 40, 30, str("%.2f" % distance) + ' cm', color=(255, 0, 0))
else:
    img.draw_string_advanced(10, 10, 32, "No Blob Found", color=(255, 0, 0))
```

- **`rgb888_find_blobs`**: detected color block, return `[x, y, w, h, ...]`；
- **`roi`**: Take the outer rectangle of the first color block `[x, y, w, h]` 2D projection as PnP;
- **`rgb888_pnp_distance`**: by `image_shape`、`img_np`、`roi`, introspection, malformation, real width, input, internal by `solvePnP` Distance to calculate and return (cm);
- Draws a red rectangle box when a color block is detected and displays distance text above it; prompts when not detected `No Blob Found`。

### Display and frame rate {#显示与帧率}

```
img.draw_string_advanced(0, 0, 30, 'FPS: ' + str("%.3f" % clock.fps()), color=(255, 255, 255))
Display.show_image(img)
print("blob_pnp:", clock.fps())
gc.collect()
```

- **`img.draw_string_advanced(...)`**: FPS text overlaid in the upper left corner;
- **`Display.show_image(img)`**: output an annotation image to LCD and IDE;
- **`gc.collect()`**: Reclaims memory per frame.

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
# MicroPython block detection + PnP distance estimation test (cv_lite extension)
# Color Blob Detection + PnP Distance Estimation via cv_lite
# ============================================================

import time, os, gc
from machine import Pin
from media.sensor import *
from media.display import *
from media.media import *
import _thread
import cv_lite               # Requires implementation of corresponding native C interface
import ulab.numpy as np

# -------------------------------
# Image size 1000x1000
# -------------------------------
image_shape = [480, 640]

# -------------------------------
# Camera initialization
# -------------------------------
sensor = Sensor(id=0, fps=90)
sensor.reset()
sensor_width = sensor.width(None)
sensor_height = sensor.height(None)
# Set the resolution of the captured image
sensor.set_framesize(w=image_shape[1], h=image_shape[0], chn=CAM_CHN_ID_0)
sensor.set_pixformat(Sensor.RGB888)

# -------------------------------
# Virtual Display Output
# -------------------------------
#Display.init(Display.VIRT, width=image_shape[1], height=image_shape[0], to_ide=True, quality=50)
Display.init(Display.ST7701, width=image_shape[1], height=image_shape[0], to_ide=True, quality=50)

# -------------------------------
# Launch Media Manager
# -------------------------------
sensor.run()

# -------------------------------
# Color blob detection parameters
# -------------------------------
threshold = [120, 255, 0, 50, 0, 50]  # Red RGB threshold [Rmin, Rmax, Gmin, Gmax, Bmin, Bmax]
#threshold = [0, 50, 120, 255, 0, 50] #Green
#threshold = [0, 50, 0, 50, 120, 255] #Blue
min_area = 10                       # Minimum valid blob area
kernel_size = 1                      # Morphological kernel size

# -------------------------------
# Camera parameters
# -------------------------------
camera_matrix = [
    789.1207591978101,0.0,308.8211709453399,
    0.0,784.6402477892891,220.80604393744628,
    0.0,0.0,1.0
]
dist_coeffs = [-0.0032975761115662697,-0.009984467065645562,-0.01301691382446514,-0.00805834837844004,-1.063818733754765]
dist_len = len(dist_coeffs)

# -------------------------------
# Target actual size (cm)
# -------------------------------
# The actual size of the color blocks, which must be measured according to the actual color blocks you use
obj_width_real = 3.0    # Block width 3cm
obj_height_real = 3.0   # Block height 3cm

# -------------------------------
# Frame rate monitoring
# -------------------------------
clock = time.clock()

# -------------------------------
# Main circuit
# -------------------------------
while True:
    clock.tick()

    img = sensor.snapshot()
    img_np = img.to_numpy_ref()

    # Detect color blobs
    blobs = cv_lite.rgb888_find_blobs(image_shape, img_np, threshold, min_area, kernel_size)

    if len(blobs) > 0:
        # Fetch the first piece ROI (Rect) / Get first blob's building box
        roi = [blobs[0], blobs[1], blobs[2], blobs[3]]

        # Estimate distance via PnP
        distance = cv_lite.rgb888_pnp_distance(
            image_shape, img_np, roi,
            camera_matrix, dist_coeffs, dist_len,
            obj_width_real, obj_height_real
        )

        # Draw bounding box and distance text
        img.draw_rectangle(roi[0], roi[1], roi[2], roi[3], color=(255, 0, 0), thickness=2)
        img.draw_string_advanced(roi[0], roi[1] - 40, 30, str("%.2f" % distance) + ' cm', color=(255, 0, 0))
    else:
        img.draw_string_advanced(10, 10, 32, "No Blob Found", color=(255, 0, 0))

    # Display FPS
    img.draw_string_advanced(0, 0, 30, 'FPS: '+str("%.3f"%(clock.fps())), color = (255, 255, 255))

    # Displaying images
    Display.show_image(img)

    print("blob_pnp:", clock.fps())
    gc.collect()

# -------------------------------
# Release of resources
# -------------------------------
sensor.stop()
Display.deinit()
os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)
time.sleep_ms(100)
MediaManager.deinit()
```



## Expected results {#实验结果}
Run the example code in CanMV IDE, the screen will display a red rectangle with detected color blocks, above which the estimated distance (in cm) is displayed, and the FPS is displayed in the upper left corner; prompt if no color blocks are detected `No Blob Found` The distance measurement accuracy depends on the camera calibration parameters (`camera_matrix`、`dist_coeffs` and target true size (`obj_width_real`、`obj_height_real`(1) The color blocks should be replaced with the actual camera and color block size before use; color blocks should be as close to the camera as possible, tilting or deformation will increase error.
