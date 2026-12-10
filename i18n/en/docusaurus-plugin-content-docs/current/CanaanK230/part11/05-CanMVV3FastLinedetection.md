---
sidebar_position: 5
exclude_boards: [AIMaix]
boards: [CanMV_V3]
---
# Fast linear regression

## 1. Objective {#1实验目的}

Implements linear return of straight lines in the image with K230.



## 2. How it works {#2实验原理}

### 2.1 Principle analysis {#21-原理解析}

The principle of fast linear regression is based on **Least Squares Method** The core ideas are:

> Find a line in a group of two-dimensional planes **Straight line** y=ax+by = ax + by=ax+b, which minimizes the "square and vertical distances" of all points to the line.

This method is also commonly used in image processing, for example in CanMV. `get_regression()` It's going to be on the image. **Non-zero pixel** In the set, find a straight line that fits optimally.

In the image, we're looking at **All non-zero pixels**(or pixels meeting the threshold) to the position (x,y)(x,y)(x,y) by applying the least-squares method, i.e.:

- (a) Treating each eligible pixel as a point;
- An optimal linear model is then developed for these points;
- The result returns the segment coordinates, the slope angle θ, the polar coordinate form rho, and the **Fit Quality Indicators** `magnitude`。



### 2.2 API

`get_regression` The function is used to detect return lines, i.e. straight lines that fit data points, from an image. It is usually used to mark trends or directions in data.

- Syntax

```
line = img.get_regression(threshold=1000, min_length=10, max_distance=5)
```

- Parameters

  - threshold: The minimum length of the straight line. `1000`。
  - min_length: The minimum length of the fit line. The default is `10`。
  - max_distance: The maximum distance allowed between the data point and the return line. The default value is `5`。

- Return value

  Returns a return line information `Line` The object, representing the straight line fitted.



## 3. Code walkthrough {#3代码解析}

### Get the current image frame {#获取当前图像帧}

```
            img = sensor.snapshot()
```

### Binaryization {#进行二值化}

```
            if BINARY_VISIBLE:
                img = img.binary([THRESHOLD])
```

### Linear Regression Testing {#线性回归检测}

```
            line = img.get_regression([(255, 255)] if BINARY_VISIBLE else [THRESHOLD])
```

### Drawing a gray straight line {#绘制灰色直线}

```
            if line:
                img.draw_line(line.line(), color=127)
```

### Displaying image results {#显示图像结果}

```
          Display.show_image(img)
```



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

from media.sensor import *   # Camera interface
from media.display import *  # Image display interface
from media.media import *    # Media asset management interface

# Set the size of the detection image (must be 16-byte aligned)
DETECT_WIDTH = ALIGN_UP(480, 16)
DETECT_HEIGHT = 640

# Set threshold range for grayscale image binarization (detection of dark areas)
THRESHOLD = (0, 100)

# Whether binary image is displayed (for easy observation of return line detection basis)
BINARY_VISIBLE = True

sensor = None  # Camera object (global variable)

# Camera initialization function
def camera_init():
    global sensor

    # Create camera objects and set image sizes
    sensor = Sensor(width=DETECT_WIDTH, height=DETECT_HEIGHT)
    sensor.reset()  # Reposition Camera Configuration

    # Optional configuration: image mirroring and reversing (depending on actual installation orientation)
    # sensor.set_hmirror(False)
    # sensor.set_vflip(False)

    # Set camera output image format and size
    sensor.set_framesize(width=DETECT_WIDTH, height=DETECT_HEIGHT)
    sensor.set_pixformat(Sensor.GRAYSCALE)  # Set image format to grayscale

    # Using virtual displays (e.g. IDE windows) for image display
    Display.init(Display.ST7701, width=DETECT_WIDTH, height=DETECT_HEIGHT, fps=100, to_ide=True)

    # Initialization media manager, image resources
    MediaManager.init()

    # Start the camera
    sensor.run()

# Camera Resource Release Function
def camera_deinit():
    global sensor

    sensor.stop()  # Stop camera image capture
    Display.deinit()  # Turn off the display
    os.exitpoint(os.EXITPOINT_ENABLE_SLEEP)  # Allow the system to enter a hibernation point
    time.sleep_ms(100)  # Waiting for hardware processing to complete
    MediaManager.deinit()  # Freeing up media resources

# Image acquisition and linear return detection
def capture_picture():
    fps = time.clock()  # Initialization frame rate timer

    while True:
        fps.tick()  # Start Timing Each Frame

        try:
            os.exitpoint()  # Checking if the system requests exit

            global sensor
            img = sensor.snapshot()  # Get the current image frame

            # Binomialization based on threshold (for linear regression identification)
            if BINARY_VISIBLE:
                img = img.binary([THRESHOLD])

            # Perform linear return testing (return a best-fit segment)
            # Returns objects with x1/y1, x2/y2 (coordinates of the segment ends), theta/rho (polar coordinate form), length(), magnitude() and other methods
            # magnitude() Indicates the return line fit, the greater the value the more accurate
            line = img.get_regression([(255, 255)] if BINARY_VISIBLE else [THRESHOLD])

            # If there are valid segments, they are drawn on the image
            if line:
                img.draw_line(line.line(), color=127)  # Drawing a gray straight line

            # Print frame rate and linear fit quality (magnitude)
            print("FPS %f, mag = %s" % (fps.fps(), str(line.magnitude()) if line else "N/A"))

            # Display image results in IDE or on screen
            Display.show_image(img)

            # Delete images, manually recover memory
            del img
            gc.collect()

        except KeyboardInterrupt as e:
            # User actively interrupts the program
            print("用户中止程序：", e)
            break

        except BaseException as e:
            # Capture other exceptions
            print(f"发生异常：{e}")
            break

# Main Program Entrance
def main():
    os.exitpoint(os.EXITPOINT_ENABLE)  # Enable System Exit Detection
    camera_is_init = False

    try:
        print("初始化摄像头")
        camera_init()
        camera_is_init = True
        print("开始图像采集和线性回归")
        capture_picture()
    except Exception as e:
        print(f"发生异常：{e}")
    finally:
        if camera_is_init:
            print("释放摄像头资源")
            camera_deinit()

# Main entry of the program
if __name__ == "__main__":
    main()
```



## 5. Expected results {#5实验结果}

After executing the code with a IQ click, the results of the fast linear return can be seen on the display screen.

![image-20250422171236051](../../../../../../docs/CanaanK230/part11/${images}/image-20250422171236051.png)

