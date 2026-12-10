---
sidebar_position: 2
exclude_boards: [AIMaix,CanMV_V3]
---
# Line segment detection

## 1. Objective {#1实验目的}

The K230 detects line segments in the image.

## 2. How it works {#2实验原理}

### 2.1 Principle analysis {#21-原理解析}

The core principle of segment detection is **Hough transform** It is a classic image processing algorithm widely used for detecting geometric shapes (such as straight lines, circles, ellipses, etc.) in images.

We use the oblique section . `y = kx + b` Denotes a straight line, but when the straight line is vertical `k=∞` It is not easy.

So in the Hough transform, we use **Polar coordinate notation**：

```
cpp


复制编辑
ρ = x * cos(θ) + y * sin(θ)
```

Of which:

- `ρ`: distance in a straight line to the image origin (distance)
- `θ`: angle between a straight line and a horizontal line

**Hough transformation core ideas**

It can be understood as a voting mechanism:

1. **Edge detection**
    First, the edge points in the image are extracted using an edge detection algorithm (such as Sobel, Canny).

2. **Vote all possible straight lines for each edge point**
    For each edge point in the image `(x, y)` We can calculate it to correspond to a series of straight lines (each different `θ` The formula is used to calculate the corresponding `ρ`。

   Per pair `(θ, ρ)` Describes a straight line.

3. **Accumulator statistics**
    In the two-dimensional space (θ-ρ), each edge point votes on the straight line it may belong to (i.e., in the aggregator). `acc[θ][ρ] += 1`）。

4. **Find the peak**
    Points with higher votes in the accumulator (local extremes) indicate corresponding images `θ` and `ρ` The straight line.

------

**Merge and filter**

The Hough test may detect multiple very similar straight lines, so:

- `theta_margin` and `rho_margin` Control **Combining Similar Lines**
- `threshold` The threshold of the number of votes used to filter out the “false lines” produced by the weak margin

### 2.2 API

`find_lines` The function is used to detect straight lines in an image. This function is used to find long straight lines in an image.

- Syntax

```
lines = img.find_lines(threshold=1000, theta_margin=20, rho_margin=20)
```



- Parameters

  - threshold: The minimum length of the straight line. The detected straight line must exceed this length. The default value is `1000`。
  - theta_margin: Tolerance of angle. Unit is degrees. Default is `20`。
  - rho_margin: Tolerance of distance. Unit is pixels. Default is `20`。

- Return value

  Returns a list of the lines that contain the information. Each line is a `Line` The object, which contains the starting point, end point, length and angle of a straight line.



## 3. Code walkthrough {#3代码解析}

### Take a picture {#采集一张图片}

```
img = sensor.snapshot()
```

 A frame of image is captured from the camera in RGB565 format (i.e., each pixel takes up 16 bits of data, including three channels of red, green and blue). `img` The object contains the captured image data.

###  Linear detection {#直线检测}

```
for l in img.find_lines(threshold=1000, theta_margin=25, rho_margin=25):
```

`img.find_lines(...)` Using the Hough transform for straight detection returns a list of objects containing all detected straights.

- `threshold=1000`: Controls the sensitivity of detection, smaller values detect more fine lines, and larger values exclude weak border lines.
- `theta_margin=25, rho_margin=25` If the two lines are parallel, then the `theta` and `rho` Difference between values less than the set tolerance (`theta_margin` and `rho_margin`), then the two lines will be merged into one.

### Angle filtering and drawing segments {#角度过滤与绘制线段}

```
if (min_degree <= l.theta()) and (l.theta() <= max_degree):  # Angle filtering
    img.draw_line([v for v in l.line()], color=(255, 0, 0))  # Drawing a Red Straight Line
    print(l)  # Print line parameter information (theta, rho, coordinates, etc.)
```

`l.theta()` Returns the angle of a straight line relative to a horizontal line (in degrees). `min_degree` and `max_degree` The angle range of the effective straight line is defined. Only straight lines within the angle range are drawn.

`img.draw_line(...)` Draw a straight line on the image. The coordinates of the straight line are `l.line()` The method returns the coordinates of the two end points of the straight line.

- `color=(255, 0, 0)`: Draw a red straight line.

`print(l)` Prints the parameters of the current straight line (e.g. angle, distance and endpoint coordinates) for debugging and viewing detected straight line information.

### Displaying images {#显示图像}

```
Display.show_image(img)  # Displaying the resulting image in the IDE
img = None  # Release image references
```

`Display.show_image(img)` The processed image is displayed in the IDE to facilitate the user &apos; s view of the test results.

`img = None` Release image references to help avoid memory leaks or unnecessary memory occupancy.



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

import time, os, gc, sys

from media.sensor import *
from media.display import *
from media.media import *

# Set resolution of image acquisition (width up to 16 times, compatible with underlying hardware)
DETECT_WIDTH = ALIGN_UP(800, 16)
DETECT_HEIGHT = 480

# Set angle filter range (only detect straight lines with angles within this range)
min_degree = 0
max_degree = 179

# All line objects provide the following methods:
# - `theta()`：Get the angle of the straight line relative to the horizontal (degrees)
# - `x1(), y1(), x2(), y2()`：Get the coordinates of two endpoints of a straight line
# - `line()`：Returns a subset of the form [x1, y1, x2, y2] for plotting

# Notes on negative rho values:
# If a line is represented by [theta+0, -rho], it is equivalent to [theta+180, +rho]

sensor = None  # Global Camera Object

# Camera initialization function
def camera_init():
    global sensor

    # Create Sensor object and set image resolution
    sensor = Sensor(width=DETECT_WIDTH, height=DETECT_HEIGHT)
    sensor.reset()  # Repositioning sensor

    # Horizontal/vertical mirroring can be turned on if required
    # sensor.set_hmirror(False)
    # sensor.set_vflip(False)

    sensor.set_framesize(width=DETECT_WIDTH, height=DETECT_HEIGHT)  # Set Output Resolution
    sensor.set_pixformat(Sensor.RGB565)  # Set image format to RGB565 color
    Display.init(Display.ST7701, width=DETECT_WIDTH, height=DETECT_HEIGHT, fps=60, to_ide=True)  # Initialized Virtual Display (IDE Output)
    MediaManager.init()  # Media Resource Manager
    sensor.run()  # Start camera capture

# Camera Resource Release Function
def camera_deinit():
    global sensor
    sensor.stop()  # Stop collection
    Display.deinit()  # Release display equipment
    os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)  # IDE Mode Sleep Marker
    time.sleep_ms(100)  # Delays ensure exit stability
    MediaManager.deinit()  # Release media resources (cache pool)

# Image acquisition and segment detection main loop
def capture_picture():
    fps = time.clock()  # Used for frame rate statistics

    while True:
        fps.tick()  # This frame starts timing

        try:
            os.exitpoint()  # IDE interrupt control support
            global sensor
            img = sensor.snapshot()  # Capture one frame image (RGB565 color)

            # Starts line detection, returns to line object list
            # Parameter description:
            # - threshold: threshold, which determines which straight lines are considered to be "effective straight lines"
            #   Smaller thresholds will detect more fine lines, larger values exclude weak edge lines
            # - theta_margin/rho_margin: controls the tolerance of similar straight lines, in units of angle/pixel respectively

            for l in img.find_lines(threshold=1000, theta_margin=25, rho_margin=25):
                if (min_degree <= l.theta()) and (l.theta() <= max_degree):  # Angle filtering
                    img.draw_line([v for v in l.line()], color=(255, 0, 0))  # Drawing a Red Straight Line
                    print(l)  # Print line parameter information (theta, rho, coordinates, etc.)

            Display.show_image(img)  # Displaying the resulting image in the IDE
            img = None  # Release image references

            gc.collect()  # Implement garbage collection to avoid memory pile-up
            print(fps.fps())  # Output current frame rate
        except KeyboardInterrupt as e:
            print("用户中断运行：", e)
            break
        except BaseException as e:
            print(f"运行异常：{e}")
            break

# Main function
def main():
    os.exitpoint(os.EXITPOINT_ENABLE)  # Enable IDE interrupt control
    camera_is_init = False  # Mark variables to avoid uninitialized direct release of resources

    try:
        print("摄像头初始化中...")
        camera_init()
        camera_is_init = True
        print("开始图像采集与线段检测...")
        capture_picture()
    except Exception as e:
        print(f"主程序异常：{e}")
    finally:
        if camera_is_init:
            print("释放摄像头资源...")
            camera_deinit()

# Program entry point
if __name__ == "__main__":
    main()
```



## 5. Expected results {#5实验结果}

After executing the code, the results of the linear detection can be seen on the display screen.

![image-20250422161733177](../../../../../../docs/CanaanK230/part11/${images}/image-20250422161733177.png)