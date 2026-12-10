---
boards: [CanMV_V3]
---
# Estimate distance to a rectangle with PnP

## How it works {#实验原理}

The experiment was based on the detection of rectangular corner points, and PnP distance measurement was performed using 4 detected true corner points. `cv_lite.rgb888_pnp_distance_from_corners` The first step is to complete the "rectangle + corner point detection -&#62; PnP distance measurement".

### Why use corner points {#为什么用角点}

Color block measurement uses the 4 axial alignment angles of the external rectangle as 2D corresponding points, and when the target is inclined or there is perspective deformation, the axial alignment of the external rectangle does not overlap with the real projection, which introduces errors. Rectangular corner point detection directly gives 4 real vertices fitted to the quadrangle, which are the real projections of the plane rectangle in the image, and PnP corresponding is more accurate with these 4 points.

### PnP rangefinder {#pnp-测距}

Consistent with the color block distance measurement principle: corresponds to 4 image corner points `obj_width_real × obj_height_real` 4 3D corner points of a true rectangle, combined with camera inset `camera_matrix` and distortion `dist_coeffs` by `solvePnP` The solution of the position, displacement vector $Z$ The component is distance. The basic relationship remains the needlehole model:

$$
Z = \frac{f \cdot W}{w}
$$

PnP introduces a complete internal participation distortion correction on this basis, and uses true corner points as corresponding points instead of externally connected right angles, thus making the target more robust for perspective deformation.

### Installation and data flow of cv_lite {#cv_lite-的封装与数据流}

- `rgb888_pnp_distance_from_corners` It `image_shape`、`img_np` The inputs are the internal, distortion, true width and height, and the internally completed rectangle and corner detection and PnP solution;
- Return `res = [distance, rect, corners]`：`distance` for distance (0 or negative when failure is detected), `rect` For the outside rectangle `[x, y, w, h]`、`corners` Four corner coordinates;
- When successful, the image is converted to RGB565 and rectangles, corners and distance text are drawn and displayed, and within the rectangles flood fill and block splitting are further performed to mark the content area.
## Code walkthrough {#代码解析}
This example is for RGB888 rectangle corner points + PnP distance measurement, and is analyzed below by key steps.

### Import the module {#导入模块}

```
import cv_lite               # cv_lite extension module
import ulab.numpy as np      # MicroPython NumPy Library
from media.sensor import *
from media.display import *
from media.media import *
```

- **`cv_lite`**: Available `rgb888_pnp_distance_from_corners` Interface (internally completed rectangle/corner point detection and PnP resolution);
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
- **`Sensor(...)` / `set_framesize` / `set_pixformat(Sensor.RGB888)`**: Create a camera and set the output frame to RGB888 with 640×480;
- **`Display.init(Display.ST7701, ...)`**: initialized 3.5-inch LCD, `to_ide=True` Simultaneous return to IDE;
- **`sensor.run()`**: Start camera capture.

### Camera parameters and target size {#相机参数与目标尺寸}

```
camera_matrix = [789.12, 0.0, 308.82, 0.0, 784.64, 220.81, 0.0, 0.0, 1.0]  # 3x3 Insert (row extension)
dist_coeffs = [...]   # 5 distortion coefficients
dist_len = len(dist_coeffs)

obj_width_real = 20.1    # Target true width (approx. A4 paper width)
obj_height_real = 28.9   # Target True Height (approx. A4 paper height)
```

- **`camera_matrix`**: Camera internal matrix (3×3 line-wide), obtained by calibration; a separate set of annotations is kept in the code `lushanpi` Calibration parameters, switchable to the actual development board;
- **`dist_coeffs` / `dist_len`**: lens distortion coefficient and its length;
- **`obj_width_real` / `obj_height_real`**: The actual size of the target rectangle (in cm), the example is approximately A4 paper size, to be filled in according to the actual target measurement.

### Auxiliary functions and color settings {#辅助函数与颜色设置}

```
green_rgb = (0, 255, 0)
green_lab_min = (0, -128, 0)
green_lab_max = (100, 0, 127)

def mid_point_rect(x0, y0, wid, heigh):
    x_mid = x0 + wid // 2
    y_mid = y0 + heigh // 2
    return (x_mid, y_mid)
```

- `green_rgb` / `green_lab_*`(a) Colors and thresholds used for the detection of follow-up flood fill and green blocks;
- **`mid_point_rect`**: Calculate the coordinates of the centre of the rectangle to be used as seed points for flooding.

### Get image ndarray reference (zero copies) {#获取图像-ndarray-引用零拷贝}

```
img = sensor.snapshot()
img_np = img.to_numpy_ref()
```

- **`sensor.snapshot()`**: captures one frame of image;
- **`img.to_numpy_ref()`**: Zero copy gets RGB888 ndarray reference for PnP range measurement.

### Calling cv_lite Corner PnP distance measurement {#调用-cv_lite-角点-pnp-测距}

```
res = cv_lite.rgb888_pnp_distance_from_corners(
    image_shape, img_np,
    camera_matrix, dist_coeffs, dist_len,
    obj_width_real, obj_height_real
)
distance = res[0]
rect = res[1]
corners = res[2]

if distance > 0:
    ...
else:
    img.draw_string_advanced(10, 10, 32, "No Rect Found", color=(255, 0, 0))
```

- **`rgb888_pnp_distance_from_corners`**: by `image_shape`、`img_np` The inputs are the internal, distortion, true width and height, and the internally completed rectangle and corner detection and PnP solution with 4 true corners;
- Return `res` Trio: `distance`(distance, cm), `rect`(Outwardly connected rectangle `[x, y, w, h]`）、`corners`(4 vertices coordinates);
- `distance > 0` Indicates successful detection; otherwise prompt `No Rect Found`。

### Visualization of results (flood fill + plotting) {#结果可视化泛洪填充--绘制}

```
if distance > 0:
    img565 = img.to_rgb565()
    x, y, w, h = rect[0], rect[1], rect[2], rect[3]

    # Take the center of the rectangle 60% area as a flood fill seed area
    inner_x = x + int(w * 0.2); inner_y = y + int(h * 0.2)
    inner_w = int(w * 0.6);     inner_h = int(h * 0.6)
    seed_x, seed_y = mid_point_rect(inner_x, inner_y, inner_w, inner_h)

    img565.flood_fill(int(seed_x), int(seed_y), seed_threshold=0.1, floating_thresholds=0.05,
                      color=green_rgb, invert=False, clear_background=False)

    # Detecting non-green areas within the ROI rectangle (invert=True)
    green_blobs = img565.find_blobs([(0, 80, -128, 90, -128, 29)], invert=True,
                                    roi=(int(x), int(y), int(w), int(h)), ...)
    ...
    # Drawing rectangles, 4-point crosses, distance and size text
    img565.draw_string_advanced(10, 10, 32, "Dist: %.2fcm" % distance, color=(255, 255, 255))
    img565.draw_rectangle(x, y, w, h, color=(255, 0, 0), thickness=2)
    img565.draw_cross(corners[0][0], corners[0][1], ...)
    ...
```

- **`img.to_rgb565()`** Convert RGB888 image to RGB565 for openmv `flood_fill`、`find_blobs` Mapping and detection interfaces;
- **Rectangle + corner point**：`rect` Given the outgoing rectangle, `corners` Given 4 real angles, each with `draw_rectangle` and `draw_cross` (a) Mapping;
- **Flood fill**(a) Fill the surrounding area with green, using the centre area of the rectangle as a seed point, and color the background inside the rectangle green;
- **Content separation**：`find_blobs(..., invert=True, roi=矩形)` Areas not matching the green threshold are detected within the rectangle, the largest area is plotted and its size displayed `Tgt: WxH` For further positioning/measurement of internal targets on calibration cards;
- Letters `Dist`、`Rect`、`Tgt` Displays distance, rectangle size and internal target size separately.

### Display and frame rate {#显示与帧率}

```
if img565 is not None:
    Display.show_image(img565)
else:
    Display.show_image(img)
print("contour_pnp:", clock.fps())
gc.collect()
```

- Displayed with markings when successfully detected `img565` Otherwise show original figure `img`；
- **`print(...)`**: Printing real-time frame rate;
- **`gc.collect()`**: Reclaims memory per frame.

The end of the example `sensor.stop()`、`Display.deinit()` The code for releasing resources is used to recover camera and display resources when scripts stop.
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
# MicroPython Contour Detection + PnP Distance Estimation Test (cv_lite extension)
# Contour Detection + PnP Distance Estimation via cv_lite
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
sensor.set_framesize(w=image_shape[1], h=image_shape[0],chn=CAM_CHN_ID_0)
sensor.set_pixformat(Sensor.RGB888)

# -------------------------------
# Virtual Display Output
# -------------------------------
#Display.init(Display.ST7701,to_ide=True, quality=50)
Display.init(Display.ST7701, width=image_shape[1], height=image_shape[0], to_ide=True, quality=50)

# -------------------------------
# Launch Media Manager
# -------------------------------

sensor.run()

# -------------------------------
# Camera parameters
# -------------------------------
# lushanpi
# camera_matrix = [
#     797.6684357000107,0.0,342.96392945469194,
#     0.0,794.0425843669741,283.9207126582295,
#     0.0,0.0,1.0
# ]
# dist_coeffs = [0.002973393824577376,1.893431891543599,0.013494792164987314,0.016771512519744052,-12.501761300350461]
# dist_len = len(dist_coeffs)

# 01studio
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
obj_width_real = 20.1
obj_height_real = 28.9

# -------------------------------
# Frame rate monitoring
# -------------------------------
clock = time.clock()

green_rgb = (0, 255, 0)  # Green RGB value of flooding
# Modifying the HSV threshold format
green_lab_min = (0, -128, 0)
green_lab_max = (100, 0, 127)

def mid_point_rect(x0, y0, wid, heigh):
    x_mid = x0 + wid // 2
    y_mid = y0 + heigh // 2
    return (x_mid, y_mid)

# -------------------------------
# Main circuit
# -------------------------------
while True:
    clock.tick()

    img565 = None
    img = sensor.snapshot()
    img_np = img.to_numpy_ref()

    # Distance estimation (by contour + PnP)
    res = cv_lite.rgb888_pnp_distance_from_corners(
        image_shape, img_np,
        camera_matrix, dist_coeffs, dist_len,
        obj_width_real, obj_height_real
    )
    distance=res[0]
    rect=res[1]
    corners=res[2]

    # If distance estimate is successful
    if distance > 0:
        img565 = img.to_rgb565()

        # Get A4 paper area information
        x, y, w, h = rect[0], rect[1], rect[2], rect[3]

        # Data Centre Area
        inner_x = x + int(w * 0.2)
        inner_y = y + int(h * 0.2)
        inner_w = int(w * 0.6)
        inner_h = int(h * 0.6)

        seed_x, seed_y = mid_point_rect(inner_x, inner_y, inner_w, inner_h)
        img565.flood_fill(int(seed_x), int(seed_y), seed_threshold=0.1, floating_thresholds=0.05,
                    color=green_rgb, invert=False, clear_background=False)

        # Detection of the intermediate region
        green_blobs = img565.find_blobs(
            [(0, 80, -128, 90, -128, 29)], # green
            invert=True,
            roi=(int(x), int(y), int(w), int(h)),
            x_stride=1,
            y_stride=1,
            pixels_threshold=1000,
            area_threshold=1000,
            merge=True,
            margin=False
        )

        # Drawing Green Area Borders
        if green_blobs:
            largest_green = max(green_blobs, key=lambda b: b.area())

            img565.draw_rectangle(
                int(largest_green.x()), int(largest_green.y()),
                int(largest_green.w()), int(largest_green.h()),
                color=(0, 0, 255), thickness=2, fill=False
            )

            info = f"Tgt: {largest_green.w()}x{largest_green.h()}"
            img565.draw_string_advanced(10, 10 + 32 + 32, 32, info, color=(255, 255, 255))

        rect_info = f"Rect: {w}x{h}"
        img565.draw_string_advanced(10, 10 + 32, 32, rect_info, color=(255, 255, 255))

        # Draw all detected rectangles and corners for visual feedback
        img565.draw_string_advanced(10, 10, 32, "Dist: %.2fcm" % distance, color=(255, 255, 255))
        img565.draw_rectangle(x,y,w,h, color=(255, 0, 0), thickness=2)
        img565.draw_cross(corners[0][0],corners[0][1],color=(255,255,255),size=5,thickness=2)
        img565.draw_cross(corners[1][0],corners[1][1],color=(255,255,255),size=5,thickness=2)
        img565.draw_cross(corners[2][0],corners[2][1],color=(255,255,255),size=5,thickness=2)
        img565.draw_cross(corners[3][0],corners[3][1],color=(255,255,255),size=5,thickness=2)
    else:
        img.draw_string_advanced(10, 10, 32, "No Rect Found", color=(255, 0, 0))

    # Displaying images
    if img565 is not None:
        Display.show_image(img565)
    else:
        Display.show_image(img)

    print("contour_pnp:", clock.fps())
#    print("Distance:", distance)
    gc.collect()

# -------------------------------
# Release of resources
# -------------------------------
sensor.stop()
Display.deinit()
os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)
time.sleep_ms(100)

```



## Expected results {#实验结果}
Run the example code in CanMV IDE, when a size-compliant rectangle (such as A4 paper) is detected in the image, a rectangle box, 4 corner crosses and distance text (cm) are drawn on it, and the rectangle size is displayed, while the area of annotation content is detected within the rectangle by flood fill and color block detection; prompt when not detected `No Rect Found` The distance measurement accuracy depends on the camera calibration parameters and the true size of the target (`obj_width_real`、`obj_height_real` Example: approximately A4-size paper) The actual value needs to be replaced before use; the target should be as flat and positive as possible to the camera in order to reduce the error of perspective. This method uses a real angle rather than an outer rectangle angle, which is more accurate for tilt/forming targets than the PnP block range.
